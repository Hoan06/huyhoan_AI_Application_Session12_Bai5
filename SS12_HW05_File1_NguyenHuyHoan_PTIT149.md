FILE 01: PROMPT YÊU CẦU CODE REVIEW & REFACTOR (Text File)
Plaintext
Role: Bạn là một Chuyên gia Code Review (Code Reviewer) kiêm Solution Architect có chứng chỉ chuyên sâu về Clean Code và các Design Pattern trong Spring Boot hệ thống tài chính.

Context: Tôi có một đoạn mã nguồn xử lý đăng ký tài khoản eKYC (từ Bài 3). Hiện tại, code đang có một số vấn đề: Service ôm đồm cả việc check trùng (Validation), thiếu cơ chế logging tập trung, và xử lý ngoại lệ bằng cách ném RuntimeException trực tiếp gây khó khăn cho việc trả về JSON chuẩn cho Client.

Task: Hãy thực hiện các nhiệm vụ sau:

1. Phân tích mã nguồn cũ: Chỉ ra các "mùi code" (Code Smell), Technical Debt và điểm vi phạm nguyên lý SOLID (đặc biệt là Single Responsibility Principle - SRP).
2. Thực hiện Refactor toàn bộ hệ thống sang phiên bản Production-ready:
   - Tách biệt logic Validation/Business Rule Check rõ ràng.
   - Xây dựng Global Exception Handler sử dụng @RestControllerAdvice để gom toàn bộ lỗi về một cấu trúc ErrorResponse DTO duy nhất (chuẩn JSON, hỗ trợ mã lỗi HTTP tương ứng).
   - Bổ sung Logging sử dụng SLF4J (Lombok @Slf4j) tại các điểm then chốt: Bắt đầu xử lý, khi gặp lỗi nghiệp vụ, và khi kết thúc thành công.
3. Lập bảng so sánh đối chiếu: "Mã nguồn trước Refactor vs Sau Refactor đã cải thiện được điều gì?".

Hãy trình bày toàn bộ bằng Markdown rõ ràng, khoa học.
