# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Hà Quang Vinh
- MSSV: 2A202603720
- Lớp: L3/L4 · Track 2
- Email: 26ai.vinhhq@vinuni.edu.vn
- Link repo bài nộp: https://github.com/hqvinh2210-stack/K5-L3L4-Track2-DAY17-HaQuangVinh-2A202603720-GPU-Platform
- Ngày học Day17 theo lịch lớp: 01/12/2026
- Môi trường S1 và laptop S2: Windows x64, Python 3.11.9. S1 chạy trên GTX 960 với PyTorch 2.7.1+cu118. S2 chạy trên CPU local bằng start method spawn.
- Nguồn S1: Số đo từ GTX 960 trên máy local. PyTorch đã nhận CUDA và benchmark đã xác nhận thiết bị GPU. [Kết quả check env](../../results/env.json)

## 2. Tóm tắt cách làm

Đo baseline và profile GPU trước khi thử thay đổi layout, truyền dữ liệu và batch. Dùng kết quả S1 làm đầu vào cho mô phỏng autoscale ở S2. Đo threads, processes và async, kiểm tra cách chia kiện giữa các process, rồi so sánh hai policy. S3 dùng các phép đo này để thiết kế dịch vụ phân loại ảnh kiện hàng. Các sản phẩm chính của CP1–CP5 đã có. Phần so sánh với dự đoán ban đầu của CP3 chưa hoàn thành vì các ô dự đoán còn giá trị mẫu khi chạy matrix.

## 3. Kết quả và bằng chứng

### S1 — GPU

Baseline inference đạt 1.265,40 ảnh/s. Lượt xuất `infer_batch32` đạt 1.383,33 ảnh/s và agreement 100%, với p95 mỗi batch tăng từ 8,24 lên 13,55 ms. Bật pinned transfer làm train giảm từ 407,28 xuống 400,36 ảnh/s trong lượt đo. Phân tích chi tiết và các tệp đo theo tag được liên kết trong phần tối ưu. [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md), [baseline](../../results/s1/bench_baseline.json), [profile](../../results/s1/profile_baseline_summary.json), [s1.json](../../results/s1.json)

### S2 — Cụm worker

Commit `02c3802` lưu cấu hình 8 worker trước matrix. Chín ô speedup vẫn là 0,0 và ba lý do còn trống, nên không có cơ sở so dự đoán với phép đo. Bài kiểm tra spawn đã chạy thành công sau khi đặt phần khởi tạo pool dưới main guard. Matrix chạy đủ 12 ô. Trong lượt scaling W1, 4 process mất 0,92 s và 8 process mất 0,93 s. Shard xử lý đủ 6.000 kiện đúng một lần, imbalance 1,03×. Policy hàng đợi giảm p95 chờ từ 119 s xuống 4 s trên trace 1604. [Dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS.md](../../submission/s2/FINDINGS.md), [s2.json](../../results/s2.json)

### S3 — Thiết kế scale

Ứng dụng phân loại ảnh kiện hàng dự trù tải đỉnh 500 request/s và SLO p95 đầu-cuối 200 ms. Các mục trong bản thiết kế bao gồm tải, nút thắt, sizing, kiến trúc, GPU, manifest, tình huống lỗi và chi phí. Hai manifest đã qua checker. Image vẫn là tên mẫu và chưa được triển khai. [design.yaml](../../submission/s3/design.yaml), [DESIGN.md](../../submission/s3/DESIGN.md), [Deployment](../../submission/s3/manifests/inference-deployment.yaml), [Service](../../submission/s3/manifests/inference-service.yaml)

## 4. Quyết định kỹ thuật

Chọn xuất lượt batch inference 32 vì throughput tăng 9,3% theo ảnh/s trong harness S1. Đổi lại, p95 mỗi batch tăng 5,31 ms. Benchmark đo thời gian xử lý batch và chưa gồm chờ gom ảnh. Khi lượng request đến giảm, batch có thể cần chờ lâu hơn mới đầy hoặc được gửi sớm theo timeout. Hai ràng buộc này cần được đưa vào phép đo đầu-cuối của S3. [Baseline](../../results/s1/bench_baseline.json), [lượt batch 32](../../results/s1/bench_infer_batch32.json)

## 5. Khó khăn và cách xử lý

Tùy chọn `--only infer` báo thiếu checkpoint cho tag mới. Lượt chạy đầy đủ tạo checkpoint rồi mới đo inference thành công. Trong S2, lambda cục bộ gây lỗi pickle khi dùng spawn. Sau khi chuyển hàm xử lý sang cấp module và bổ sung executor async, matrix chạy đủ 12 ô. Shard dùng khóa toàn bộ mã kiện và hash ổn định giữa process để xử lý hết kiện mà không trùng. [Matrix](../../results/s2/matrix.json), [shard](../../results/s2/shard.json)

## 6. Tự đánh giá

`run.py status` đạt 14/14 mốc hiện diện. `run.py s3 check` đạt 19/19 kiểm tra. Điểm script ghi nhận là 60/67 và TA chưa chấm. Dự đoán S2 còn thiếu và cấu hình triển khai S3 cần được đo trên hệ thống thực. Đã dùng Codex hỗ trợ cấu hình môi trường, đọc lỗi, chỉnh code, phân tích và soạn tài liệu. Các phép đo S1 và S2 được chạy trực tiếp trên máy local.

## 7. Tài liệu tham khảo

- [README](../../README.md), [CHECKPOINTS](../../CHECKPOINTS.md) và [RUBRIC](../../RUBRIC.md) của repo Lab 17 dùng cho quy trình và tiêu chí.
- [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) là nguồn dữ liệu được tải qua torchvision.
- [PyTorch Previous Versions](https://pytorch.org/get-started/previous-versions/) là nguồn cấu hình cài wheel CUDA 11.8.
