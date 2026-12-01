# Stack GPU của lượt S1

`GeForce GTX 960 (2 GiB, Maxwell, sm_52) → driver NVIDIA 582.28 → CUDA runtime 11.8 → cuDNN 9.1.0 → PyTorch 2.7.1+cu118 → ResNet-18`.

Python 3.11.9 trên Windows x64. Thông tin lấy từ [check env](../../results/env.json). PyTorch nhận CUDA và các benchmark được lưu với thiết bị CUDA.

1. Nếu CUDA runtime trong wheel yêu cầu driver mới hơn driver đang cài, khởi tạo CUDA có thể báo *CUDA driver version is insufficient for CUDA runtime version* hoặc cảnh báo driver quá cũ. Đây là lỗi tương thích giữa driver và runtime đi kèm wheel.
2. GPU này có compute capability 5.2. Nếu image chỉ có mã máy cho `sm_90` và thiếu đường tương thích cho GPU này, khi gọi kernel sẽ gặp lỗi kiểu *no kernel image is available for execution on the device*. Lỗi thuộc tầng mã GPU mà image đóng gói.
