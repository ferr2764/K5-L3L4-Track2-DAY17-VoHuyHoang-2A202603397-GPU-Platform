# S3 · Thiết kế hệ thống LogiX-VN Parcel Image Classifier (100×)

## 1. Ứng dụng & Tải
- **Ứng dụng:** Phân loại ảnh kiện hàng theo thời gian thực tại 100 trạm phân loại trên toàn quốc (mô hình ResNet-18).
- **Tải giả định:** `peak_rps = 50,000 req/s` (100× so với mức 500 req/s ban đầu), `peak_to_avg = 3.0` (tải trung bình ~16,667 req/s), **SLO:** `p95 <= 100 ms`.

## 2. Nút thắt ở tải 100×
- Ở tầng **Gateway/Router** (IO-bound): nếu dùng blocking sync worker sẽ nghẽn socket/thread; cần `async` I/O (như kết quả S2 `w3/async` đạt `8.06×`).
- Ở tầng **GPU Classifier** (GPU-bound): nếu dùng `fp32` + resize trên CPU như baseline S1 (`2,750 img/s`, `p95 3.97 ms`), cần tới $\lceil 50000 / (2750 \times 0.7) \rceil = 26$ GPU. Sau khi tối ưu (`gpu_preproc` + `amp` ở S1), 1 GPU đạt **14,800 img/s**, giảm xuống còn **5 GPU**.

## 3. Sizing & Định luật Little ($L = \lambda W$)
- **Tầng 1 (`gateway-router`, IO-bound):**
  - $X = 10,000\text{ req/s}$, $\rho = 0.7 \Rightarrow \text{replicas\_peak} = \lceil 50000 / (10000 \times 0.7) \rceil = 8$ (min: 3).
  - $L = \lambda W = 50,000 \times 0.005 = 250$ request đang xử lý đồng thời.
- **Tầng 2 (`gpu-classifier`, GPU-bound):**
  - $X = 14,800\text{ img/s}$ (từ `results/s1.json`), $\rho = 0.7 \Rightarrow \text{replicas\_peak} = \lceil 50000 / (14800 \times 0.7) \rceil = 5$ (min: 2).
  - $L = \lambda W = 50,000 \times 0.010 = 500$ ảnh đang xử lý đồng thời.
  - Headroom cho cold start: $\lambda \cdot T_{\text{cold}} = 50,000 \times 0.1 = 5,000$ ảnh trong 0.1s (nhỏ, nhưng vẫn giữ `minReplicas = 2` và scale-down chậm 30s).

## 4. Kiến trúc & Lựa chọn GPU
- **Kiến trúc 2 tầng:** `API Gateway (async)` → `Redis/Queue` → `GPU Classifier Deployment` (batch 128, FP16 AMP, GPU preprocessing).
- **Lựa chọn GPU:** `NVIDIA T4` (16 GB VRAM, `dedicated` 1 GPU/replica) vì ResNet-18 FP16 + batch 128 chỉ tốn < 1 GB VRAM, không cần GPU lớn như A100/H100.

## 5. Tín hiệu Autoscale
- Dùng `queue_depth` (HPA custom metric) thay vì `cpu`. Theo kết quả S2 (`results/s2.json`), `policy_cpu` có `p95 wait = 180.0s` do CPU chỉ ~15% khi chờ IO, trong khi `policy_queue` giảm `p95 wait` xuống **4.0s**.

## 6. Readiness & Cold Start
- `T_cold = 0.1s` (đo ở S1). Tuy nhiên trong Kubernetes cần `readinessProbe` (`/readyz`) chỉ trả `200 OK` sau khi model đã load vào VRAM và chạy xong 1 batch warmup, tránh gửi traffic vào pod đang khởi tạo.

## 7. Chi phí & Đánh đổi
- Giá tham chiếu T4: `$0.526 / GPU-giờ`.
- Tối thiểu (`2 GPU × 24h`): `48 GPU-giờ/ngày` (~`$25.25/ngày`).
- Đỉnh (`5 GPU × 24h`): `120 GPU-giờ/ngày` (~`$63.12/ngày`).
- Với ~1.44 tỷ request/ngày (trung bình `16,667 req/s`), chi phí khoảng `$0.000025 / 1k requests`.

## 8. Failure Modes (3 kịch bản)
1. **Burst vượt ngưỡng:** Detect qua `queue_depth > 2000` / `p95 > 50 ms`; Respond bằng tăng `maxReplicas = 8` và bật HTTP 429 backpressure.
2. **GPU OOM / XID error:** Detect qua `readinessProbe` fail + DCGM; Respond bằng cordon node lỗi và reschedule pod.
3. **Pod nhận traffic trước khi load model:** Detect qua `/readyz` trả 503; Respond bằng giữ pod ngoài Service endpoints cho đến khi warmup xong.
