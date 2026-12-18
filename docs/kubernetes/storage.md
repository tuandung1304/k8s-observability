# Storage: Volume, PV, PVC & StorageClass

## Khái niệm

Filesystem của container là **tạm thời**: container restart thì mất sạch. Kubernetes giải quyết bằng **volume**, một thư mục được gắn vào container và sống theo vòng đời khác với container.

Có hai nhóm:

- **Ephemeral volume**: sống và chết cùng Pod (`emptyDir`, `configMap`, `secret`, `projected`).
- **Persistent volume**: sống độc lập với Pod, Pod bị xoá thì dữ liệu vẫn còn.

Phần persistent tách làm ba object để tách **người dùng storage** khỏi **người cung cấp storage**:

| Object                          | Scope     | Ai tạo                         | Trả lời câu hỏi                          |
| ------------------------------- | --------- | ------------------------------ | ---------------------------------------- |
| **PersistentVolume (PV)**       | Cluster   | Admin, hoặc provisioner tự tạo | "Có một ổ đĩa thật cụ thể ở đâu?"        |
| **PersistentVolumeClaim (PVC)** | Namespace | Người deploy app               | "App tôi cần 10Gi, đọc ghi từ một node." |
| **StorageClass**                | Cluster   | Admin                          | "Khi có ai xin, tạo ổ loại gì, ở đâu?"   |

- **PV**: object đại diện cho một ổ thật (EBS volume, export NFS, thư mục trên node). Ghi lại dung lượng, access mode, vị trí ổ, `reclaimPolicy`. PV không chứa dữ liệu, chỉ trỏ tới ổ.
- **PVC**: yêu cầu storage của app (bao nhiêu, access mode nào, class nào), nằm cùng namespace với Pod. Pod chỉ tham chiếu PVC qua `claimName`.
- **StorageClass**: khuôn để tạo PV tự động: dùng driver nào, tham số gì, tạo lúc nào, xoá thì giữ hay bỏ.

Quan hệ: Pod dùng PVC, PVC bind 1-1 với PV, PV được StorageClass tạo ra (hoặc admin tạo sẵn).

```text
         (namespace)                              (cluster-scoped)
Pod ──claimName──▶ PVC ──storageClassName──▶ StorageClass
                    │                             │ provisioner tạo
                    │◀───────── bind 1-1 ────────▶ PV ──▶ ổ thật (vol-0abc, /var/local/...)
```

## Cách hoạt động

### Dynamic provisioning

```text
Pod ──ref──▶ PVC (10Gi, RWO, class=fast)
                │  không có PV phù hợp
                ▼
          StorageClass "fast" ──▶ provisioner (CSI driver)
                                      │ gọi API cloud / tạo thư mục
                                      ▼
                                 PV 10Gi ◀──bind 1-1──▶ PVC
```

1. Tạo PVC chỉ định `storageClassName` (bỏ trống thì dùng StorageClass có annotation `storageclass.kubernetes.io/is-default-class: "true"`).
2. Provisioner của class đó tạo ổ thật và object PV tương ứng.
3. PV và PVC **bind 1-1**: `pvc.spec.volumeName` trỏ tới PV, `pv.spec.claimRef` trỏ ngược lại PVC.
4. Kubelet attach ổ vào node, format nếu cần, rồi mount vào container tại `mountPath`.

Xoá Pod thì PVC, PV và dữ liệu vẫn còn: Pod mới cùng `claimName` thấy lại dữ liệu cũ. Xoá PVC thì PV xử lý theo `reclaimPolicy`.

Static provisioning: admin tạo sẵn PV, PVC tìm PV khớp về size, access mode, class.

### Manifest tối thiểu

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: my-ns
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: standard
  resources:
    requests:
      storage: 10Gi
---
# Pod spec
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data
containers:
  - name: my-app
    volumeMounts:
      - name: data
        mountPath: /var/lib/my-app
```

### StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: ebs.csi.aws.com # driver nào tạo ổ
parameters: { type: gp3 } # tham số riêng của driver
reclaimPolicy: Delete # Delete | Retain
volumeBindingMode: WaitForFirstConsumer # Immediate | WaitForFirstConsumer
allowVolumeExpansion: true
```

- **`volumeBindingMode: WaitForFirstConsumer`**: chỉ tạo ổ khi có Pod dùng PVC được schedule. Ổ được tạo đúng zone/node của Pod. Với `Immediate`, ổ có thể nằm ở zone A trong khi Pod chỉ chạy được ở zone B, khiến Pod bị kẹt ở `Pending`.
- **`allowVolumeExpansion`**: cho phép tăng `resources.requests.storage` của PVC, nhưng không thể giảm.

### Access mode

| Mode                      | Ý nghĩa                                                      |
| ------------------------- | ------------------------------------------------------------ |
| `ReadWriteOnce` (RWO)     | Đọc ghi từ **một node** (nhiều Pod cùng truy cập)            |
| `ReadWriteOncePod` (RWOP) | Đọc ghi từ **đúng một Pod** trong cả cluster                 |
| `ReadOnlyMany` (ROX)      | Nhiều node cùng đọc                                          |
| `ReadWriteMany` (RWX)     | Nhiều node cùng đọc ghi, cần storage mạng (NFS, CephFS, EFS) |

Access mode là **khả năng của driver**, block storage (EBS, Persistent Disk, local disk) gần như chỉ có RWO.

### Vòng đời PV và reclaim policy

| Phase       | Ý nghĩa                                         |
| ----------- | ----------------------------------------------- |
| `Available` | Chưa bind                                       |
| `Bound`     | Đã gắn với một PVC                              |
| `Released`  | PVC đã xoá, dữ liệu còn, **chưa bind lại được** |
| `Failed`    | Reclaim tự động thất bại                        |

Khi PVC bị xoá:

- **`Delete`** (mặc định của PV dynamic): xoá luôn ổ thật và dữ liệu.
- **`Retain`**: giữ PV ở `Released`. Muốn dùng lại phải xoá `spec.claimRef` của PV thủ công.

Finalizer `kubernetes.io/pvc-protection` ngăn xoá PVC khi còn Pod đang dùng: PVC đứng ở `Terminating` tới khi Pod biến mất.

## Ephemeral volume thường gặp

| Volume                           | Dùng cho                                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `emptyDir`                       | Cache, file tạm, chia sẻ file giữa các container trong Pod. `medium: Memory` dùng tmpfs, **tính vào memory limit** |
| `configMap`/`secret`/`projected` | Đưa cấu hình, cert, ServiceAccount token vào thành file                                                            |
| `hostPath`                       | Đọc file của node (agent giám sát, log collector). Gắn chặt với node, rủi ro bảo mật, bị PSA `baseline` chặn       |
| Generic ephemeral                | PVC tạo/xoá theo Pod, cần dung lượng lớn mà không cần giữ lại                                                      |

## Storage cho workload có trạng thái

- **Deployment + PVC RWO**: mọi replica dùng chung một PVC, pod ở node khác sẽ kẹt `Multi-Attach error` do ổ chỉ attach được vào 1 node. Dù replica cùng node và có thể truy cập thì nhiều process cùng ghi sẽ thường làm hỏng dữ liệu.
- **StatefulSet + `volumeClaimTemplates`**: mỗi Pod có **PVC riêng** theo tên ổn định (`data-db-0`, `data-db-1`). Pod `db-0` bị xoá thì Pod `db-0` mới gắn lại đúng PVC cũ. Đây là cách chạy database, queue, Prometheus nhiều replica.
- Scale down hoặc delete StatefulSet mặc định không xoá PVC. Có thể điều chỉnh bằng `persistentVolumeClaimRetentionPolicy`.

## CLI phổ biến

```bash
kubectl get sc                                   # StorageClass
kubectl get pvc -n my-ns                         # STATUS, VOLUME, CAPACITY
kubectl get pv                                   # RECLAIM POLICY, STATUS, CLAIM
kubectl describe pvc data -n my-ns               # Events
kubectl get pod -n my-ns -o jsonpath='{.spec.volumes}'

kubectl patch pvc data -n my-ns \
  -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'   # mở rộng dung lượng
kubectl patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'

kubectl exec -n my-ns <pod> -- df -h /var/lib/my-app             # xem dung lượng thực
```

### Lỗi thường gặp

| Triệu chứng                                    | Nguyên nhân hay gặp                                                 | Kiểm tra                           |
| ---------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------- |
| PVC `Pending`, không có Pod nào                | Class dùng `WaitForFirstConsumer`, đây là bình thường               | Tạo Pod dùng PVC                   |
| PVC `Pending` mãi                              | Sai/không có StorageClass, không có default class, provisioner chết | `describe pvc` → Events            |
| Pod `Pending`: `volume node affinity conflict` | PV nằm ở zone/node khác node Pod có thể chạy                        | `describe pv` → Node Affinity      |
| `Multi-Attach error`                           | PVC RWO được Pod ở node khác dùng                                   | Recreate strategy hoặc StatefulSet |
| `Permission denied` khi ghi                    | Container chạy non-root, thư mục mount thuộc root                   | `securityContext.fsGroup`          |
| PVC kẹt `Terminating`                          | Còn Pod đang mount                                                  | `describe pvc` → Used By           |
| Xoá PVC xong mất dữ liệu                       | `reclaimPolicy: Delete`                                             | `get pv` cột RECLAIM POLICY        |
| App báo `no space left on device`              | Ổ đầy hoặc hết inode                                                | `df -h`, `df -i`, mở rộng PVC      |

## Đặc điểm cần lưu ý

- **Mặc định là `Delete`.** Với dữ liệu quan trọng, dùng StorageClass `Retain` hoặc patch PV sang `Retain` ngay sau khi tạo. Xoá namespace là xoá mọi PVC, kéo theo ổ thật.
- **PV local gắn liền với node.** Provisioner kiểu local-path tạo thư mục trên node: node chết là dữ liệu mất và Pod cùng kẹt. Phù hợp cho lab và cluster dev.
- **`fsGroup` trên volume lớn làm Pod khởi động chậm** vì kubelet `chown` đệ quy.
- **Giám sát dung lượng trước khi đầy.** Kubelet expose `kubelet_volume_stats_used_bytes`, `kubelet_volume_stats_capacity_bytes`, `kubelet_volume_stats_inodes_used`. Cảnh báo theo tốc độ tăng (`predict_linear`) thay vì chỉ ngưỡng phần trăm.

## Góc nhìn kiến trúc

- **Ưu tiên stateless.** Mỗi workload có trạng thái là một thứ phải backup, phải nâng cấp cẩn thận, phải tính tới zone. Đẩy trạng thái ra ngoài (managed database, object storage) khi có thể, chỉ giữ trong cluster khi cần kiểm soát hoặc chi phí đòi hỏi.
- **Chọn storage theo access pattern**: database cần block storage RWO độ trễ thấp; file chia sẻ giữa nhiều Pod cần RWX; dữ liệu lớn ít truy cập (log, backup, block của Prometheus long-term) hợp với object storage (S3) hơn PV.
- **Storage quyết định topology.** Ổ block thường nằm trong một zone, nên Pod dùng nó cũng bị ghim vào zone đó. Thiết kế HA cho stateful app là replication ở tầng ứng dụng (primary/replica qua nhiều zone).
- **StorageClass là hợp đồng giữa platform và team app.** Platform định nghĩa vài class có tên theo ý nghĩa (`fast`, `standard`, `retain`), team app chỉ chọn tên, không cần biết driver bên dưới.
