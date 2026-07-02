FILE 04: BÁO CÁO TÓM TẮT QUÁ TRÌNH CẢI TIẾN HỆ THỐNG (Improvement Summary)
Bảng So Sánh Chi Tiết Trước và Sau Khi Tiến Hành Refactor
Tiêu chí so sánh
Mã nguồn cũ (Trước Refactor)
Mã nguồn mới (Sau Refactor)
Lợi ích đạt được (Cải tiến)
Tính tuân thủ SOLID
Vi phạm nguyên lý SRP. Lớp Service vừa thực hiện thuật toán lưu trữ, vừa lo kiểm tra lỗi logic dữ liệu trùng lặp.
Đạt chuẩn SRP. Tách biệt hoàn toàn nhiệm vụ kiểm tra logic sang lớp AccountValidator.
Code trở nên cực kỳ sáng sủa, dễ đọc, dễ viết Unit Test độc lập cho từng phần mà không lo bị chồng chéo.
Xử lý Ngoại lệ (Exception Handling)
Sử dụng RuntimeException đại trà, quăng lỗi rải rác. Khi xảy ra lỗi, hệ thống trả về mã lỗi 500 kèm Stacktrace thô làm lộ thông tin hệ thống.
Quy tụ toàn bộ lỗi về lớp tập trung GlobalExceptionHandler (@RestControllerAdvice). Sử dụng Custom Exception riêng biệt.
Bảo mật thông tin hệ thống, trả về cấu trúc JSON đẹp mắt, đồng bộ giúp Mobile App/Client dễ dàng bóc tách hiển thị thông báo.
Nhật ký hệ thống (Logging/Trace)
Hoàn toàn "mù thông tin" (Không có dòng log nào). Khi API chạy lỗi trên server, lập trình viên không biết lỗi từ bước nào.
Tích hợp thư viện SLF4J thông qua @Slf4j ở tất cả các lớp, ghi lại tường tận dòng thời gian xử lý: INFO, W
