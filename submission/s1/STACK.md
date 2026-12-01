# S1 · GPU Stack

## Chuỗi stack trên máy thực hành

Từ phần cứng đến code thực thi (theo `results/env.json`):

```text
Hardware:   NVIDIA GeForce RTX 3060 Laptop GPU (6144 MiB VRAM, Compute Capability 8.6 / Ampere)
    ↓
Driver:     NVIDIA Driver 610.74 (Windows 11, AMD64, 20 CPU threads)
    ↓
Runtime:    CUDA 12.4
    ↓
Library:    cuDNN 90100 (9.1.0)
    ↓
Framework:  PyTorch 2.6.0+cu124 (Python 3.12.10)
    ↓
App:        lab/s1/pipeline.py (ResNet-18 train & inference)
```

## Trả lời 2 câu hỏi

1. **Một wheel PyTorch build cho CUDA mới hơn mức driver hỗ trợ sẽ báo lỗi gì, và lỗi đó nằm ở tầng nào?**
   - Lỗi thường gặp: `CUDA driver version is insufficient for CUDA runtime version` (hoặc `torch.cuda.is_available()` trả về `False`).
   - Lỗi nằm ở **tầng giao tiếp giữa CUDA Runtime và NVIDIA Driver** (driver cũ hơn phiên bản tối thiểu mà CUDA runtime yêu cầu).

2. **Một image chỉ build cho `sm_90` chạy trên GPU của bạn (`sm_86`) sẽ ra sao?**
   - Sẽ **không chạy được kernel CUDA** và báo lỗi `CUDA error: no kernel image is available for execution on the device` (trừ khi image có kèm PTX để driver JIT biên dịch lại cho `sm_86`).
