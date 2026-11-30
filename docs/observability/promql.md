# PromQL

## Khái niệm

**PromQL** là ngôn ngữ truy vấn của Prometheus. Mọi panel trên Grafana, mọi alert rule đều là một câu PromQL.

```promql
http_server_request_duration_seconds_count{namespace="apps", status_code=~"5.."}   # selector: metric + label
rate(http_server_request_duration_seconds_count[5m])                             # [5m]: cửa sổ thời gian
sum by (route) (rate(http_server_request_duration_seconds_count[5m]))             # gộp theo label
```

- Lọc label bằng `=`, `!=`, `=~` (regex), `!~`.
- **Counter** (`*_total`, `*_count`) chỉ tăng, không đọc thẳng giá trị mà luôn bọc trong `rate()` (mỗi giây) hoặc `increase()` (tổng trong cửa sổ).
- **Gauge** (memory, số Pod, nhiệt độ) đọc thẳng giá trị.
- `sum by (label)` giữ lại label đó, gộp mọi label khác. Luôn `rate` trước rồi mới `sum`.
- Trên Grafana dùng `[$__rate_interval]` thay cho `[5m]` viết cứng (xem [Grafana](grafana.md#biến)).

## Nguồn dữ liệu phổ biến trong Kubernetes

| Nguồn                         | Metric tiêu biểu                                                                                                 | Trả lời câu hỏi                      |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| **Ứng dụng** (client library) | `http_server_request_duration_seconds_*`, `process_*`, `nodejs_*`                                                | Service có chạy tốt không?           |
| **cAdvisor** (trong kubelet)  | `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`                                        | Container dùng bao nhiêu tài nguyên? |
| **kube-state-metrics**        | `kube_pod_status_phase`, `kube_deployment_status_replicas_available`, `kube_pod_container_status_restarts_total` | Trạng thái object trong cluster?     |
| **node-exporter**             | `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_filesystem_avail_bytes`                        | Node còn khoẻ không?                 |
| **Prometheus**                | `up`, `scrape_duration_seconds`                                                                                  | Target có scrape được không?         |

## Query phổ biến

### Service (RED)

```promql
# Rate: request/giây theo route
sum by (route) (rate(http_server_request_duration_seconds_count[5m]))

# Errors: tỷ lệ 5xx
sum(rate(http_server_request_duration_seconds_count{status_code=~"5.."}[5m]))
  / sum(rate(http_server_request_duration_seconds_count[5m]))

# Duration: p95 latency (bắt buộc giữ label le)
histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket[5m])))

# Tổng số lỗi trong 1 giờ qua
sum(increase(http_server_request_duration_seconds_count{status_code=~"5.."}[1h]))
```

### Pod / container

```promql
# CPU (core) theo Pod
sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="apps", container!=""}[5m]))

# Memory theo Pod (working set là con số kubelet dùng để OOMKill)
sum by (pod) (container_memory_working_set_bytes{namespace="apps", container!=""})

# Memory so với limit
sum by (pod) (container_memory_working_set_bytes{container!=""})
  / sum by (pod) (kube_pod_container_resource_limits{resource="memory"})

# Pod restart trong 1 giờ qua
increase(kube_pod_container_status_restarts_total[1h]) > 0

# Pod không ở trạng thái Running/Succeeded
sum by (namespace, pod) (kube_pod_status_phase{phase=~"Pending|Failed|Unknown"}) > 0

# Deployment thiếu replica
kube_deployment_spec_replicas != kube_deployment_status_replicas_available
```

`container!=""` loại series tổng của cả Pod mà cAdvisor cũng xuất ra, tránh đếm gấp đôi.

### Node

```promql
# CPU usage %
1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))

# Memory usage %
1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Disk usage %
1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}

# Đĩa sẽ đầy trong 4 giờ tới?
predict_linear(node_filesystem_avail_bytes[6h], 4 * 3600) < 0
```

### Target / scrape

```promql
up == 0                         # target đang chết (so sánh là bộ lọc: chỉ trả series thoả điều kiện)
count by (job) (up == 1)        # số target sống theo job
absent(up{job="my-app"})        # job biến mất hoàn toàn khỏi service discovery
```

## Đặc điểm cần lưu ý

- **Không có dữ liệu khác với 0.** `up == 0` không trả gì khi job đã biến mất, nên cần thêm `absent()`. Thay "No data" bằng 0 với `... or vector(0)`.
- **Series mới không có điểm 0**: label như `status_code="503"` chỉ xuất hiện khi có request đầu tiên.
- **p95 từ histogram là ước lượng** trong phạm vi một bucket, và không vượt bucket hữu hạn lớn nhất.
- **Query nặng theo số series × độ dài cửa sổ.** Luôn lọc bằng `namespace`/`app` trước, tránh `[1d]` trên dashboard mặc định 7 ngày.

## Góc nhìn kiến trúc

- **Query dùng lặp lại nên thành recording rule** (ví dụ `job:http_requests:rate5m`): dashboard và alert đọc cùng một con số, nhanh hơn.
- **PromQL là chuẩn chung**: Thanos, Mimir, VictoriaMetrics, Grafana Cloud, Amazon/Google Managed Prometheus đều nhận.
- **Metrics trả lời câu hỏi tổng hợp**, không trả lời "request nào lỗi"; đó là việc của logs/traces, nối qua label chung (`namespace`, `pod`, `app`).
