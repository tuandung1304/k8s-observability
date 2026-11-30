# Grafana

## Khái niệm

**Grafana** là lớp hiển thị, **không lưu metrics**. Mỗi lần mở dashboard, Grafana gửi query tới **datasource** (Prometheus, Loki, Tempo, PostgreSQL...) rồi vẽ kết quả. Database riêng của Grafana (SQLite/PostgreSQL/MySQL) chỉ chứa user, quyền, dashboard, datasource, alert.

```text
Trình duyệt ──> Grafana ──PromQL (range query)──> Prometheus ──> TSDB
```

| Khái niệm        | Là gì                                                                             |
| ---------------- | --------------------------------------------------------------------------------- |
| **Datasource**   | Kết nối tới backend dữ liệu: URL, xác thực, tuỳ chọn riêng.                       |
| **Dashboard**    | Tài liệu JSON gồm panel, biến, khung thời gian. Định danh bằng `uid`.             |
| **Panel**        | Query + cách vẽ: time series, stat, gauge, table, heatmap...                      |
| **Variable**     | Dropdown đầu dashboard (`$namespace`, `$pod`), được thay vào query trước khi gửi. |
| **Provisioning** | Nạp datasource, dashboard, alert từ file lúc khởi động thay vì tạo tay trên UI.   |

## Cách hoạt động

### Grafana trong Kubernetes

Chạy như Deployment + Service. ConfigMap mount vào `/etc/grafana/provisioning/{datasources,dashboards}` và thư mục chứa dashboard JSON.

- Gọi Prometheus qua **DNS của Service** (`http://prometheus.<ns>.svc:9090`), không qua IP Pod.
- Database mặc định là **SQLite trên đĩa local** → chỉ **một replica**, strategy `Recreate` (hai Pod ghi chung một file SQLite sẽ hỏng dữ liệu). Muốn HA thì chuyển sang PostgreSQL/MySQL dùng chung.
- Không cần gọi Kubernetes API → tắt `automountServiceAccountToken`.
- Datasource nên để access mode `proxy` (backend Grafana gửi query, Prometheus không cần lộ ra ngoài). Mode `direct` (browser) đã deprecated.

### Provisioning

```yaml
# provisioning/datasources/*.yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    uid: prometheus # cố định, dashboard tham chiếu bằng uid này
    url: http://prometheus.observability.svc:9090
    access: proxy
    isDefault: true
    jsonData:
      timeInterval: 15s # bằng scrape_interval, dùng để tính $__rate_interval
---
# provisioning/dashboards/*.yaml
apiVersion: 1
providers:
  - name: default
    folder: Platform
    type: file
    updateIntervalSeconds: 30
    allowUiUpdates: false # true: sửa được trên UI nhưng mất khi file đổi
    options:
      path: /var/lib/grafana-dashboards
```

- **Datasource** chỉ đọc lúc khởi động → đổi xong phải restart Pod.
- **Dashboard** được provider quét lại mỗi `updateIntervalSeconds`; cộng với kubelet sync ConfigMap (~1 phút) là tự cập nhật.

### Đưa dashboard JSON vào Pod

```bash
kubectl create configmap grafana-dashboards -n observability \
  --from-file=dashboards/ --dry-run=client -o yaml \
  | kubectl apply --server-side -f -
```

- `--dry-run=client -o yaml | kubectl apply` biến `create` thành lệnh chạy lại được.
- `--server-side`: apply thường lưu object vào annotation `last-applied-configuration` giới hạn **256KiB**, vài dashboard lớn là vượt.
- ConfigMap giới hạn **1MiB**; mount **cả thư mục**, không `subPath`, để thay đổi tới được Pod.

Cách khác: Kustomize `configMapGenerator`, Helm chart, **sidecar** theo dõi ConfigMap có label `grafana_dashboard: "1"` (kube-prometheus-stack), Grafana Operator.

## Thiết kế dashboard

### Biến

- **`$__rate_interval`** = `max($__interval + scrape interval, 4 × scrape interval)`. Dùng cho mọi `rate()`/`increase()`. Viết cứng `[1m]` thì khung 7 ngày bỏ sót sample, scrape 1m thì graph trống. Cần `timeInterval` của datasource khai đúng.
- **`$__interval`**: khoảng giữa hai điểm trên graph. **`$__range`**: độ dài khung đang chọn (`increase(x[$__range])`).
- Template variable **cascading**: `app` lọc theo `$namespace`, `pod` lọc theo `$app` (`label_values(up{namespace="$namespace"}, app)`). Luôn kèm filter để không quét toàn TSDB.
- Biến **multi-value** thành regex `(a|b)` → dùng `=~`, không dùng `=`. Đặt custom all value `.*` để query ngắn và gồm cả Pod mới.

### Bố cục

```text
Overview (stat, ngưỡng màu)  Rate │ Error ratio │ p95 │ Targets up   "Có vấn đề không?"
Rate / Errors / Duration     by route, by status, heatmap            "Ở đâu?"
Saturation (per pod)         CPU, memory, GC, event loop             "Vì sao?"
```

- **RED** cho service, **USE** cho tài nguyên (xem [Metrics](metrics.md#nên-đo-gì-red-và-use)).
- Ngưỡng màu của stat nên trùng ngưỡng alert.
- **Heatmap** cho latency thấy được phân phối hai đỉnh mà đường quantile che mất.
- Mỗi panel có **description**; bật shared crosshair để so cùng thời điểm giữa các panel.
- Giữ metric ở đơn vị gốc (giây, byte, tỷ lệ 0–1), chọn `unit` (`s`, `bytes`, `reqps`, `percentunit`) để Grafana tự đổi thang.

## CLI phổ biến

```bash
kubectl port-forward -n <ns> svc/grafana 3000:80
curl -s -u admin:admin localhost:3000/api/datasources/uid/prometheus/health
curl -s -u admin:admin 'localhost:3000/api/search?type=dash-db' | jq '.[] | {uid, title}'
# Xuất dashboard sửa trên UI để lưu vào git
curl -s -u admin:admin localhost:3000/api/dashboards/uid/<uid> | jq '.dashboard | del(.id, .version)' > <uid>.json
kubectl logs -n <ns> deploy/grafana | grep -i provisioning
```

### Lỗi thường gặp

| Triệu chứng                                     | Nguyên nhân                                                                |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| `Datasource ... was not found`                  | Dashboard tham chiếu uid không tồn tại. Cố định `uid` khi provision.       |
| Health check lỗi `no such host`                 | Sai tên Service/namespace trong URL.                                       |
| Graph trống ở khung 7 ngày, có ở 1 giờ          | `rate(x[1m])` viết cứng; dùng `$__rate_interval`.                          |
| Graph trống mọi khung, query chạy trên Prom OK  | Biến multi-value dùng `=` thay vì `=~`, hoặc biến rỗng.                    |
| Sửa trên UI, vài phút sau mất                   | Dashboard được provision, file nguồn ghi đè.                               |
| Sửa ConfigMap, Grafana không đổi                | Mount bằng `subPath`, kubelet chưa sync, hoặc là datasource (cần restart). |
| `metadata.annotations: Too long`                | Vượt 256KiB annotation; dùng `--server-side`.                              |
| CrashLoop, `permission denied` /var/lib/grafana | Volume không thuộc UID 472; đặt `fsGroup: 472`.                            |

## Đặc điểm cần lưu ý

- **Grafana không phải nơi lưu sự thật.** Datasource, dashboard, alert nằm trong git và được provision; mất database cũng không sao.
- **Mỗi panel là một query mỗi lần refresh.** 30 panel × refresh 10s × 20 người ≈ 60 query/giây. Refresh 30s–1m là đủ.
- **Dashboard không phải alert.** Dashboard để chẩn đoán sau khi alert kêu; panel phải nhìn liên tục thì nên thành alert rule.
- **Quyền xem dashboard = quyền chạy query** trên datasource (qua Explore). Tách datasource/folder theo team nếu dữ liệu nhạy cảm.

## Góc nhìn kiến trúc

- **Dashboard as code**: JSON trong git, xa hơn là sinh bằng Grafonnet/Grafana Foundation SDK để mọi service có cùng bộ RED và ngưỡng.
- **Tự host vs managed**: tự host rẻ cho một team; Grafana Cloud, Amazon/Azure Managed Grafana gánh HA, SSO, nâng cấp nhưng tính tiền theo user.
- **Một Grafana cho nhiều cluster**: mỗi cluster một Prometheus, Grafana trung tâm nối nhiều datasource (hoặc Thanos/Mimir); biến `datasource` cho phép một dashboard xem mọi cluster.
- **Mặt tiền của observability**: correlation metrics → logs → traces chỉ hoạt động khi các tín hiệu dùng **chung label** (`namespace`, `pod`, `app`).
