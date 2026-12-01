# Phân loại ảnh kiện hàng tại kho

Thiết kế dùng kết quả đo S1 và S2. Các con số về tải, SLO, năng suất khi triển khai, thời gian khởi động pod và giá GPU là giả định. Codex hỗ trợ soạn và biên tập tài liệu.

## Tải và đường đi của một ảnh

Mỗi lần quét, trạm gửi một ảnh và chờ nhãn để chuyển kiện sang đúng tuyến. Khi mở rộng từ 1 lên 100 trạm, nếu mỗi trạm gửi tối đa 5 ảnh/giây thì hệ thống cần nhận 500 request/s ở giờ cao điểm. Thiết kế giả định tải trung bình là 250 request/s và đặt mục tiêu trả nhãn trong 200 ms ở p95.

```text
Trạm quét → API và tiền xử lý → hàng đợi có giới hạn → gom batch và GPU → trả nhãn
                       ↘ ảnh lỗi hoặc quá hạn → phân loại thủ công
```

Tầng tiền xử lý giải mã, kiểm tra và chuẩn hóa ảnh trên CPU. Với phần Python thuần, phép đo W1 ở S2 cho thấy 4 process đạt 2,98× và 8 process đạt 2,96× trong lượt scaling. Kết quả này gợi ý thử 4 process trước ở tầng tiền xử lý. Cần đo lại với thư viện giải mã và kích thước ảnh thực tế. Tầng ResNet-18 chạy inference trên GPU. S1 trên GTX 960 đạt 1.383,33 ảnh/s, p95 13,55 ms mỗi batch 32 và cold start của model 0,18455 s. Khi tính số GPU, tạm dùng 800 ảnh/s cho một replica để chừa công suất cho các batch chưa đầy. Cần kiểm tra lại mức này bằng phép đo đầu-cuối.

## Sizing và autoscaling

Cả hai tầng nhận toàn bộ tải, với mức sử dụng mục tiêu 70%. Tiền xử lý dùng giả định 200 request/s mỗi replica, cần ceil(500 / (200 × 0,7)) = 4 replica ở đỉnh và 2 ở mức trung bình. Inference cần ceil(500 / (800 × 0,7)) = 1 GPU ở đỉnh, giữ 1 GPU sẵn sàng liên tục. Một lỗi GPU có thể làm dịch vụ tạm gián đoạn. Nếu cần chịu được mất một GPU mà vẫn phục vụ ở đỉnh, giữ thêm một replica trên node khác và tính gấp đôi GPU-giờ khi cả hai chạy liên tục.

Theo định luật Little, với thời gian trung bình giả định 20 ms và 50 ms, hai tầng có lần lượt 10 và 25 request đang ở trong tầng tại tải đỉnh. Trong thời gian khởi động giả định 2 s của pod CPU và 5 s của pod GPU, tải đỉnh tạo lần lượt 1.000 và 2.500 request. Đó là tổng số request đến trong lúc pod khởi động. Số request phải chờ còn tùy vào công suất của các pod đang Ready. Riêng thời gian nạp model đo ở S1 tương ứng khoảng 93 request ở tải đỉnh. Nếu request đã vượt hạn 200 ms, trạm chuyển kiện sang luồng phân loại thủ công.

Tiền xử lý có thể scale theo CPU sau khi xác nhận CPU là nút thắt. Inference dùng độ sâu hàng đợi để scale và tuổi request cũ nhất để phát hiện nguy cơ vi phạm SLO. Trong S2, p95 chờ giảm từ 119 s xuống 4 s khi dùng hàng đợi thay cho CPU trên cùng trace. Kết quả mô phỏng giải thích vì sao chọn độ sâu hàng đợi làm tín hiệu scale. GPU nhận batch khi đủ 32 ảnh hoặc khi ảnh đầu tiên đã chờ 40 ms. Với 500 request/s đều, 31 ảnh tiếp theo mất khoảng 62 ms, nên cần benchmark cả batch chưa đầy và đo p95 đầu-cuối trước khi triển khai.

## GPU, manifest và khả năng phục hồi

Cấp một GPU NVIDIA riêng cho mỗi pod để tránh tranh VRAM và dao động độ trễ giữa workload. GTX 960 là máy đo S1. Khi chọn node sản xuất, phải đo lại GPU ứng viên với cùng model, cơ chế gom batch và tải đồng thời. Giả định một đội vận hành, nên chưa cần chia GPU giữa các đội. Nếu dùng chung cụm, cấp quota GPU riêng cho từng namespace hoặc LocalQueue.

Deployment khai báo pod inference và một GPU cho mỗi pod. Service chuyển lưu lượng đến các pod Ready. Tên image trong manifest là giá trị mẫu. Khi build image thật, ứng dụng cần nghe trên cổng 8080 và chỉ trả thành công ở `/readyz` sau khi nạp model và chạy warm-up. Cần tích hợp metric hàng đợi với bộ điều khiển autoscale khi triển khai.

- Lượng ảnh dồn bất thường làm tăng tuổi request cũ nhất và độ sâu hàng đợi. Tăng replica và chuyển kiện quá hạn sang tuyến thủ công.
- CUDA OOM làm tăng lỗi inference và khiến pod mất Ready. Service dừng điều phối vào pod, rồi vận hành giảm batch hoặc khôi phục phiên bản ổn định.
- Camera lỗi tạo ảnh không giải mã được. Theo dõi lỗi theo mã trạm, giới hạn trạm lỗi và yêu cầu quét lại.

## Chi phí GPU

Với một GPU hoạt động cả ngày, mức tối thiểu và mức đỉnh đều là 24 GPU-giờ/ngày. Giả định 0,40 USD/GPU-giờ cho chi phí 9,60 USD/ngày. Tải trung bình 250 request/s tương ứng 21,6 triệu request/ngày, tức khoảng 0,000444 USD/1.000 request tính riêng GPU. Với hai GPU luôn bật để dự phòng, mức này gấp đôi. Phương án rẻ hơn là tắt GPU trong ca nghỉ đã biết và khởi động theo lịch trước ca tiếp theo. Cách này chấp nhận gián đoạn nếu có yêu cầu ngoài lịch và cần thời gian warm-up trước khi nhận tải.
