# S1 · Quá trình tối ưu (`lab/s1/pipeline.py`)

## 1. Chẩn đoán Baseline (trước khi sửa)

- Chạy `python run.py s1 profile --tag baseline`:
  - `waiting for data`: **15.4 ms** (~31% thời gian mỗi step)
  - `move+compute`: **33.8 ms** (~69% thời gian mỗi step)
- Chạy `python run.py s1 bench --tag baseline`:
  - **Train:** `1074 img/s` (`epoch 9.3s`)
  - **Infer:** `2750 img/s`, `p50 2.34 ms`, `p95 3.97 ms`, `cold 0.1s`, `agreement 1.000`
- **Nút thắt ban đầu:**
  1. `BATCH_SIZE = 16` và `INFER_BATCH = 16` quá nhỏ so với 6 GB VRAM của RTX 3060, gây overhead launch kernel và DataLoader lặp lại nhiều lần.
  2. Tiền xử lý ảnh (`PIL.Image.resize` + `ToTensor` + `Normalize`) chạy từng ảnh bằng CPU trong `ParcelImages.__getitem__`.
  3. Tính toán dùng `fp32`, chưa tận dụng Tensor Core (FP16) của kiến trúc Ampere (`sm_86`).

---

## 2. Các lượt tối ưu (mỗi lượt sửa 1 yếu tố)

### Lượt 1: `batch128`
- **Nút thắt thấy:** GPU bị thiếu việc do batch nhỏ (16), nhiều bước lặp trong 1 epoch.
- **Thay đổi:** Tăng `BATCH_SIZE = 128`, `INFER_BATCH = 128`.
- **Số đo trước → sau:**
  - Train: `1074 → 2388 img/s` (**2.22×**, `epoch 9.3s → 4.2s`)
  - Infer: `2750 → 4442 img/s` (**1.62×**, `p95 3.97 ms → 11.28 ms`, `cold 0.1s`, `agreement 1.000`)
- **Giải thích:** Giảm số lần gọi kernel CUDA và đồng bộ DataLoader trên mỗi epoch. Đánh đổi: `p95` latency mỗi batch tăng từ 3.97 ms lên 11.28 ms vì mỗi batch xử lý nhiều ảnh hơn.

### Lượt 2: `workers4` *(thay đổi không giúp ích)*
- **Nút thắt thấy:** `waiting for data` ở baseline là 15.4 ms/step, thử song song hóa DataLoader trên CPU.
- **Thay đổi:** Tăng `NUM_WORKERS` từ `0 → 4` (giữ `batch128`).
- **Số đo trước → sau:**
  - Train: `2388 → 601 img/s` (**0.56×** so với baseline, `epoch 16.6s`)
  - Infer: `4442 → 146 img/s` (**0.05×** so với baseline, `p95 241.46 ms`, `cold 13.0s`)
- **Giải thích:** Trên Windows, `DataLoader` dùng cơ chế `spawn` để tạo 4 worker process mới, mỗi worker phải import lại PyTorch và load lại file `cifar10k.npz` từ đầu. Với dataset nhỏ (34 MB), overhead khởi tạo `spawn` và IPC vượt xa lợi ích đọc song song. Đã trả `NUM_WORKERS = 0` ở lượt sau.

### Lượt 3: `amp`
- **Nút thắt thấy:** `move+compute` chiếm 69% thời gian step; RTX 3060 hỗ trợ FP16 Tensor Core.
- **Thay đổi:** Trả `NUM_WORKERS = 0`, bật `torch.amp.autocast("cuda")` + `torch.amp.GradScaler("cuda")` trong `train_one_epoch` và `torch.amp.autocast("cuda")` trong `infer_step`.
- **Số đo trước → sau (so với `batch128`):**
  - Train: `2388 → 2728 img/s` (**2.54×** baseline, `epoch 3.7s`)
  - Infer: `4442 → 4758 img/s` (**1.73×** baseline, `p95 11.28 ms → 8.08 ms`, `cold 0.2s`, `agreement 0.998`)
- **Giải thích:** Phép tính tích chập và ma trận chạy ở FP16 trên Tensor Core nhanh hơn FP32 và giảm băng thông bộ nhớ, vẫn giữ `agreement = 0.998` (≥ 0.98).

### Lượt 4: `gpu_preproc` *(tốt nhất — đã export ra `results/s1.json`)*
- **Nút thắt thấy:** CPU vẫn phải chạy `PIL.Image.fromarray().resize()` và `ToTensor` + `Normalize` cho từng ảnh, đồng thời truyền tensor `float32` qua PCIe.
- **Thay đổi:** `ParcelImages.__getitem__` trả thẳng tensor `uint8` `(3, 32, 32)`; chuyển `F.interpolate(..., size=(64, 64), mode="bilinear")` và normalize lên GPU trong `_preprocess()`.
- **Số đo trước → sau (so với `amp`):**
  - Train: `2728 → 4149 img/s` (**3.86×** baseline, `epoch 2.4s`)
  - Infer: `4758 → 14800 img/s` (**5.38×** baseline, `p50 6.08 ms`, `p95 9.22 ms`, `cold 0.1s`, `agreement 0.997`)
- **Giải thích:** Loại bỏ hoàn toàn bottleneck PIL trên CPU và giảm 4× lượng dữ liệu truyền từ RAM sang VRAM (`uint8` so với `float32`), giúp GPU không còn phải chờ CPU chuẩn bị batch.
