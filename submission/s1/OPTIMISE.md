# Phân tích tối ưu S1

[Profile baseline](../../results/s1/profile_baseline_summary.json) ghi trung vị chờ dữ liệu 5,53 ms và chuyển dữ liệu cộng tính toán 35,45 ms mỗi step. Bảng profiler do học viên chạy cho thấy convolution backward chiếm 48,73% Self CUDA. Hai thời gian trung vị đến từ vòng profiling và không dùng để suy ra throughput benchmark.

[Baseline](../../results/s1/bench_baseline.json) đạt 407,28 ảnh/s khi train, loss cuối 1,851, inference 1.265,40 ảnh/s và p95 8,24 ms mỗi batch. Dưới đây là số đo từng lượt đối chiếu với mốc này.

- [channels_last](../../results/s1/bench_channels_last.json). Thử layout khác để giảm thời gian convolution. Train 405,64 ảnh/s, loss 1,880, inference 1.215,25 ảnh/s và p95 8,94 ms. Lượt đo chưa cho thấy mức tăng. Snapshot code của tag này chưa được xác minh, nên chưa thể quy chênh lệch cho layout.
- [pinned_transfer](../../results/s1/bench_pinned_transfer.json). Bật pinned memory cho train loader và copy bất đồng bộ để thử giảm chi phí truyền ảnh và nhãn. Train 400,36 ảnh/s, loss 1,872, inference 1.177,30 ảnh/s và p95 8,42 ms. Việc pin bộ nhớ cũng có chi phí, và vòng train vẫn đồng bộ để đọc loss từng step. Hai yếu tố này có thể giới hạn lợi ích. Thay đổi chỉ tác động trực tiếp tới train.
- [train_batch32](../../results/s1/bench_train_batch32.json). Tăng batch train để giảm số bước và thử cải thiện mức sử dụng GPU. Train 350,23 ảnh/s, loss 1,669, inference 1.028,32 ảnh/s và p95 9,84 ms. Lượt này chậm hơn 14% khi train. Loss đi kèm 313 bước cập nhật thay vì 625 bước của baseline. Cần profile thêm để xác định nguyên nhân giảm throughput.
- [inference_mode](../../results/s1/bench_inference_mode.json). Giảm overhead theo dõi tensor trong đoạn inference. Train 411,54 ảnh/s, loss 1,817, inference 1.207,17 ảnh/s và p95 8,72 ms. Kết quả một lượt đo chưa cho thấy lợi ích inference. Số tăng nhẹ ở train không có thay đổi tương ứng trong cấu hình train.
- [infer_batch32](../../results/s1/bench_infer_batch32.json). Tăng riêng batch inference từ 16 lên 32 để xử lý nhiều ảnh hơn mỗi lượt gọi. Train 411,00 ảnh/s, loss 1,871, inference 1.383,33 ảnh/s và p95 13,55 ms. Inference tăng 9,3% theo ảnh/s, với p95 xử lý mỗi batch tăng 5,31 ms.

Các lượt đạt agreement 100%. [Kết quả xuất](../../results/s1.json) chọn `infer_batch32` vì throughput inference cao nhất trong các lượt đã đo. P95 của benchmark chưa gồm thời gian request chờ gom batch. Các lượt đơn cũng chưa định lượng dao động giữa các lần chạy.

## Cấu hình theo thứ tự thử nghiệm

Ghi chú này được lập sau khi đo, từ cấu hình đã kiểm tra trong buổi làm lab, các tệp benchmark và lịch sử Git.

- `baseline`: cấu hình gốc trong `0e3f49c`, batch train 16, batch inference 16, `num_workers=0` và `torch.no_grad()` cho inference.
- `channels_last`: tag và số đo đã lưu. Cấu hình code tại thời điểm đo chưa xác minh được.
- `pinned_transfer`: batch 16/16. Train loader dùng `pin_memory=True` và ảnh, nhãn được chuyển với `non_blocking=True`.
- `train_batch32`: batch 32/16. Đã tắt pinned transfer trước khi chạy.
- `inference_mode`: batch 16/16. `infer_step` dùng `torch.inference_mode()`.
- `infer_batch32`: batch 16/32. `infer_step` trở về `torch.no_grad()`. Commit `c0a5217` lưu cấu hình cuối.

Git hiện có cấu hình gốc và cấu hình cuối. Các lượt ở giữa có tệp kết quả, nhưng thiếu commit lưu trạng thái code riêng của từng lượt.
