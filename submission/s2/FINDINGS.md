# S2 · Kết quả & Phân tích cụm trên laptop

## 1. Dự đoán vs Đo thực tế (`matrix`, `n = 8`)

| Workload | Mode | Dự đoán | Thực tế | Thời gian | Giải thích |
|---|---|---:|---:|---:|---|
| `w1_route_cost` (Python CPU) | `threads` | 1.0× | **1.07×** | 1.45s | Khớp dự đoán: GIL chặn không cho 2 thread chạy bytecode Python song song. |
| `w1_route_cost` (Python CPU) | `processes` | 6.0× | **2.44×** | 0.64s | Thấp hơn dự đoán: vượt qua GIL nhưng trên Windows `spawn` + pickle/IPC tốn nhiều thời gian khởi tạo. |
| `w1_route_cost` (Python CPU) | `async` | 1.0× | **1.02×** | 1.52s | Khớp dự đoán: event loop đơn luồng, không có `await` IO nên chạy tuần tự. |
| `w2_checksum` (C nhả GIL) | `threads` | 6.0× | **7.43×** | 0.18s | Nhanh hơn dự đoán: hàm C nhả GIL nên 8 thread chạy song song tốt mà không tốn IPC. |
| `w2_checksum` (C nhả GIL) | `processes` | 5.5× | **2.70×** | 0.49s | Thấp hơn dự đoán: dù chạy song song nhưng overhead `spawn` + truyền dữ liệu qua pickle lớn hơn thời gian tính. |
| `w2_checksum` (C nhả GIL) | `async` | 1.0× | **1.00×** | 1.31s | Khớp dự đoán: chạy trên 1 event loop nên không song song hóa CPU. |
| `w3_remote_call` (IO-bound) | `threads` | 7.5× | **8.22×** | 0.76s | Khớp dự đoán: khi thread chờ IO, GIL được nhả cho thread khác gửi request. |
| `w3_remote_call` (IO-bound) | `processes` | 6.5× | **6.07×** | 1.03s | Khớp dự đoán: song song được nhưng chậm hơn threads/async vì tốn chi phí `spawn`. |
| `w3_remote_call` (IO-bound) | `async` | 8.0× | **8.06×** | 0.77s | Khớp dự đoán: nhiều coroutine chờ IO đồng thời trên 1 thread với overhead rất thấp. |

---

## 2. Scaling `w1_route_cost` theo số process (`1, 2, 4, 8`)

| `n` | Speed-up `S(n)` | Hiệu suất `S(n)/n` | Thời gian |
|---:|---:|---:|---:|
| 1 | 1.00× | 100% | 1.88s |
| 2 | 1.74× | 87% | 1.08s |
| 4 | 2.33× | 58% | 0.81s |
| 8 | 2.39× | 30% | 0.79s |

- Theo định luật Amdahl $S(n) = \frac{1}{s + \frac{1-s}{n}}$, với $n = 8, S(8) = 2.39$, suy ra phần tuần tự/overhead hiệu dụng:
  $$s = \frac{\frac{1}{S(n)} - \frac{1}{n}}{1 - \frac{1}{n}} = \frac{\frac{1}{2.39} - \frac{1}{8}}{1 - \frac{1}{8}} \approx 0.335 \text{ (~33.5%)}$$
- Từ `n = 4` lên `n = 8`, speed-up gần như bão hòa (`2.33× → 2.39×`, hiệu suất giảm xuống `30%`) do chi phí `spawn` 8 process và IPC chiếm phần lớn thời gian.

---

## 3. Chia dữ liệu (`shard`)

- Sửa `shard_key` trả về toàn bộ `parcel_id` (thay vì chỉ `depot`) và `shard_of` dùng `zlib.crc32` (thay vì `hash()` bị salted ngẫu nhiên giữa các process `spawn`).
- Kết quả trên 6000 kiện hàng / 4 process:
  - `processed once = 6000`, `duplicates = 0`, `missing = 0`
  - `imbalance = 1.02×` (đạt chuẩn $\le 1.25\times$).

---

## 4. So sánh Autoscaler: `policy_cpu` vs `policy_queue`

Cùng điều kiện tải (trace seed `1512`, `cold_s = 0.1s` từ `results/s1.json`):

| Policy | `p95 wait` | `worker-seconds` | Hành vi |
|---|---:|---:|---|
| `policy_cpu` | **180.0s** | **263** | CPU trung bình chỉ đạt ~15% (do workload IO-bound) nên không bao giờ vượt ngưỡng 60% để scale up; hàng đợi dồn lên 1491 task. |
| `policy_queue` | **4.0s** | **385** | Scale theo `waiting + running` chia cho năng lực mỗi chu kỳ (`capacity * DECIDE_EVERY`), tăng lên tối đa 7 worker khi burst và dọn sạch hàng đợi ở `t = 48s`, sau đó giữ cửa sổ trễ trước khi scale down. |

- **Đánh đổi:** `policy_queue` tốn thêm ~46% `worker-seconds` (`385` vs `263`) nhưng giảm `p95 wait` **45 lần** (`180.0s → 4.0s`).
