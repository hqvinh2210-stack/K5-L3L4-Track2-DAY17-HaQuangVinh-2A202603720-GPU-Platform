# Phân tích cụm worker S2

## Matrix tám worker

Commit `02c3802` lưu số worker trước lần chạy matrix, nhưng cả chín trường dự đoán còn giá trị mẫu 0.0 và lý do để trống. Vì vậy không có dự đoán hợp lệ để tính sai số. File dự đoán được giữ nguyên sau lần đo.

| Workload | Threads | Processes | Async |
| --- | ---: | ---: | ---: |
| W1 · Python thuần | 1,01× | 3,02× | 1,00× |
| W2 · SHA-256 | 5,39× | 3,85× | 0,99× |
| W3 · gọi server IO | 8,99× | 6,75× | 8,62× |

W1 chủ yếu chạy mã Python dưới GIL, nên processes giúp nhiều hơn threads. W2 có phần băm chạy trong C và có thể nhả GIL, còn processes có chi phí khởi tạo và truyền việc. W3 dành thời gian chờ IO, nên cả threads và async đều có lợi. Hai cấu hình này chỉ chênh khoảng 30 ms trong lượt đo. Matrix dùng đường tuần tự cho cột async của W1 và W2. [Kết quả matrix](../../results/s2/matrix.json)

### Giả thuyết rút ra sau phép đo

Các giả thuyết dưới đây được ghi sau khi xem matrix để thiết kế lượt kiểm chứng tiếp theo. Dự đoán trước lần đo vẫn được lưu nguyên theo commit `02c3802`.

- **W1:** processes có lợi rõ nhất khi mỗi tác vụ Python đủ lớn để bù chi phí tạo pool và truyền dữ liệu. Có thể kiểm chứng bằng cách thay đổi kích thước mỗi tác vụ và giữ nguyên số worker.
- **W2:** threads có thể dẫn trước processes khi `hashlib` nhả GIL trong lúc băm dữ liệu. Có thể đo nhiều kích thước dữ liệu để xem lúc nào chi phí của pool bắt đầu lấn át phần tính toán.
- **W3:** threads và async cùng tận dụng thời gian chờ IO. Chênh lệch khoảng 30 ms cần được kiểm tra bằng nhiều lượt ở cùng mức đồng thời và cùng độ trễ server.

## Scaling và shard

Lượt đo W1 với 1, 2, 4, 8 process đạt lần lượt 2,75 s, 1,50 s, 0,92 s và 0,93 s. Fit bình phương tối thiểu trên `T(n)/T(1) = 1/n + s(1−1/n)` cho `s ≈ 0,17`. Đây là phần tuần tự hiệu dụng, có thể hấp thụ chi phí điều phối và khởi tạo. Cấu hình 4 process nhanh nhất ở lượt này. Hiệu suất tại 8 process còn 37%. [Kết quả scaling](../../results/s2/scale_w1_processes.json)

Shard dùng toàn bộ mã kiện và BLAKE2b để kết quả ổn định giữa process. Sau sửa, cả 6.000 kiện đều được xử lý đúng một lần. Không có kiện trùng hoặc mất. Imbalance giảm từ 2,41× xuống 1,03×. [Kết quả shard](../../results/s2/shard.json)

## Autoscale

Cùng trace 1604 và cold start khoảng 0,185 s, policy CPU có p95 chờ 119 s, 201 worker-giây và chi phí 18.386. Policy hàng đợi có p95 chờ 4 s, 300 worker-giây và chi phí 452,2. Tỷ lệ vượt mốc chờ 2 s giảm từ 92,0% xuống 37,3%. Policy hàng đợi dùng thêm 99 worker-giây, đổi lại chi phí mô phỏng giảm 97,5%. Kết quả vẫn còn nhiều tác vụ vượt SLO và chỉ phản ánh trace đã đo. [CPU](../../results/s2/autoscale_cpu_sim.json), [queue](../../results/s2/autoscale_queue_sim.json), [S2 tổng hợp](../../results/s2.json)
