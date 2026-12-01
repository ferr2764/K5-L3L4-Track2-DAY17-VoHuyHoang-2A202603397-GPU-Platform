# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Võ Huy Hoàng
- MSSV: 2A202603397
- Lớp: L3 - Track 2
- Email: 26ai.hoangvh4@vinuni.edu.vn
- Link repo bài nộp: https://github.com/ferr2764/K5-L3L4-Track2-DAY17-VoHuyHoang-2A202603397-GPU-Platform
- Ngày học Day17 theo lịch lớp: 2026-12-01
- Môi trường S1 và laptop S2: Windows 11, Python 3.12.10, NVIDIA GeForce RTX 3060 Laptop GPU (6144 MiB), Driver 610.74, CUDA 12.4, PyTorch 2.6.0+cu124.
- Nguồn S1: Số đo trực tiếp trên GPU local (`NVIDIA GeForce RTX 3060 Laptop GPU`), không dùng fixture dự phòng.

## 2. Tóm tắt cách làm

- **CP1 (Chuẩn bị):** Khai báo `submission/student.txt`, cài PyTorch CUDA trong `.venv`, kiểm tra `check env` (`results/env.json`) và `check local` (`results/local.json`).
- **CP2 (S1 — Một GPU):** Profile baseline phát hiện nút thắt ở `waiting for data` (15.4 ms) và `move+compute` (33.8 ms). Thực hiện 4 lượt thay đổi từng yếu tố (`batch128`, `workers4`, `amp`, `gpu_preproc`), export lượt tốt nhất `gpu_preproc` (Train `4149 img/s` — 3.86×, Infer `14800 img/s` — 5.38×).
- **CP3–CP4 (S2 — Cụm trên laptop):** Lưu và commit `predictions.yaml` trước khi đo `matrix`. Sửa `executors.py` (pickle + `run_async`) và `demo_spawn.py` (`if __name__ == "__main__":`), đo `matrix` 12/12 ô và `scale` 1/2/4/8 process. Sửa `shard.py` (`parcel_id` + `zlib.crc32`) đạt imbalance `1.02×` và viết `policy_queue` trong `policy.py` giảm `p95 wait` từ `180.0s → 4.0s`.
- **CP5 (S3 — Thiết kế scale 100×):** Thiết kế hệ thống phân loại ảnh kiện hàng LogiX-VN ở mức `50,000 req/s` dựa trên số liệu S1/S2, kiểm tra `s3 check` đạt `19/19`.

## 3. Kết quả và bằng chứng

### S1 — GPU

- Phân tích & kết quả: [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md) và [s1.json](../../results/s1.json).
- Các tag đã đo:
  - `baseline` ([bench_baseline.json](../../results/s1/bench_baseline.json)): Train `1074 img/s`, Infer `2750 img/s` (`p95 3.97 ms`, `cold 0.1s`).
  - `batch128` ([bench_batch128.json](../../results/s1/bench_batch128.json)): Train `2388 img/s` (2.22×), Infer `4442 img/s` (1.62×).
  - `workers4` ([bench_workers4.json](../../results/s1/bench_workers4.json)): Thay đổi không giúp ích — Train `601 img/s` (0.56×), Infer `146 img/s` (0.05×, `cold 13.0s`) do overhead `spawn` trên Windows.
  - `amp` ([bench_amp.json](../../results/s1/bench_amp.json)): Train `2728 img/s` (2.54×), Infer `4758 img/s` (1.73×, `agreement 0.998`).
  - `gpu_preproc` *(exported)* ([bench_gpu_preproc.json](../../results/s1/bench_gpu_preproc.json)): Train `4149 img/s` (3.86×), Infer `14800 img/s` (5.38×, `p95 9.22 ms`, `cold 0.1s`, `agreement 0.997`).

### S2 — Cụm worker

- Dự đoán & phân tích: [predictions.yaml](../../submission/s2/predictions.yaml) (commit `3693d22` trước khi chạy `matrix`), [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json).
- Bằng chứng:
  - `matrix` (12/12 ô): `w1/processes` 2.44×, `w2/threads` 7.43×, `w3/threads` 8.22×, `w3/async` 8.06×.
  - `scale` (`w1/processes`, n=1,2,4,8): `1.00× → 1.74× → 2.33× → 2.39×` (hệ số Amdahl $s \approx 0.335$).
  - `shard`: 6000 kiện hàng, `duplicates = 0`, `missing = 0`, `imbalance = 1.02×`.
  - `autoscale`: `policy_cpu` (`p95 wait = 180.0s`, `worker-seconds = 263`) vs `policy_queue` (`p95 wait = 4.0s`, `worker-seconds = 385`).

### S3 — Thiết kế scale

- Thiết kế: [DESIGN.md](../../submission/s3/DESIGN.md), [design.yaml](../../submission/s3/design.yaml).
- Manifests: [deployment.yaml](../../submission/s3/manifests/deployment.yaml), [hpa.yaml](../../submission/s3/manifests/hpa.yaml), [service.yaml](../../submission/s3/manifests/service.yaml).
- Ứng dụng: **LogiX-VN Parcel Image Classifier (100× Scale)** — trả lời đủ 8 câu hỏi trong `DESIGN.md`.

## 4. Quyết định kỹ thuật

- **Chuyển tiền xử lý ảnh lên GPU (`gpu_preproc`):** Loại bỏ PIL resize trên CPU và giảm 4× băng thông PCIe (`uint8` vs `float32`), giúp inference tăng từ `4758 → 14800 img/s`.
- **Autoscale theo `queue_depth` thay vì `cpu`:** Workload IO-bound chỉ dùng ~15% CPU nên `policy_cpu` không scale up; `policy_queue` giảm `p95 wait` 45 lần (`180.0s → 4.0s`).
- **Con số bảo vệ trong vấn đáp:** `replicas_peak = 5` cho tầng `gpu-classifier` — tính từ `ceil(50000 / (14800 * 0.7))`, trong đó `50,000 req/s` là tải đỉnh giả định 100×, `14,800 img/s` đo được từ S1 (`gpu_preproc`), và `0.7` là mức sử dụng mục tiêu. Nếu tăng `target_util` lên `0.85` thì giảm còn `4` GPU nhưng headroom ít hơn khi có burst.

## 5. Khó khăn và cách xử lý

- `pip install -r requirements.txt` ban đầu cài nhầm `torch 2.15.0+cpu` do `--extra-index-url` ưu tiên PyPI; đã gỡ và cài lại bằng `--index-url https://download.pytorch.org/whl/cu124` để PyTorch nhận RTX 3060.
- Trên Windows, `spawn` gây lỗi `AttributeError` với `lambda` trong `ProcessPoolExecutor` và làm `NUM_WORKERS=4` chậm đi 4×; đã sửa bằng `functools.partial` với hàm top-level và giữ `NUM_WORKERS=0` cho S1.

## 6. Tự đánh giá

- `python run.py status`: **14/14**
- `python run.py s3 check`: **19/19 checks pass**
- `python run.py grade`: **65/67 điểm script**
- **AI đã dùng:** Dùng trợ lý AI để hỗ trợ debug môi trường CUDA, gợi ý cấu trúc code `pipeline.py`, `executors.py`, `shard.py`, `policy.py` và rà soát cấu trúc `design.yaml`; mọi số đo đều được chạy và kiểm chứng trực tiếp trên máy cá nhân.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn trong repo (`README.md`, `docs/s1-gpu.md`, `docs/s2-cluster.md`, `docs/s3-design.md`).
