# BÀI 4: XÂY DỰNG YÊU CẦU PHI CHỨC NĂNG (NFR)

## Prompt đề xuất cho Antigravity

**Vai trò (Role):**
Bạn là Solution Architect và System Analyst có kinh nghiệm thiết kế hệ thống Spring Boot, MySQL và JWT cho các hệ thống thương mại điện tử quy mô lớn.

**Mục tiêu (Goal):**
Xây dựng phần Non-Functional Requirements (NFR) cho hệ thống Guai-api nhằm đáp ứng yêu cầu về hiệu năng, khả năng mở rộng và bảo mật khi phục vụ lượng truy cập lớn.

**Ngữ cảnh (Context):**
Guai-api là hệ thống backend của Shop AI, sử dụng Spring Boot, MySQL, JWT Authentication và RBAC Authorization. Hệ thống cần sẵn sàng cho các đợt traffic cao và phải đảm bảo hiệu năng ổn định.

**Ràng buộc (Constraints):**

1. Đưa ra chỉ tiêu cụ thể về thời gian phản hồi (Response Time) cho các endpoint tra cứu sản phẩm.
2. Phân tích hiệu suất cơ sở dữ liệu MySQL và đề xuất chiến lược Indexing phù hợp.
3. Phân tích độ trễ và mức độ an toàn của quá trình cấp phát, xác thực JWT.
4. Mỗi yêu cầu NFR phải có chỉ số đo lường (Metric) rõ ràng.
5. Đề xuất các giải pháp kỹ thuật để đáp ứng các chỉ tiêu trên.

**Định dạng (Format):**

### NFR-01: Response Time

* Mô tả yêu cầu.
* Chỉ tiêu kỹ thuật.
* Cách đo lường.

### NFR-02: Database Performance & Indexing

* Mô tả yêu cầu.
* Chiến lược Indexing đề xuất.
* Chỉ tiêu kỹ thuật.
* Cách đo lường.

### NFR-03: JWT Security & Latency

* Mô tả yêu cầu.
* Chỉ tiêu độ trễ xác thực.
* Yêu cầu bảo mật JWT.
* Cách đo lường.

### Acceptance Criteria

* Danh sách tiêu chí nghiệm thu cho từng NFR.

**Yêu cầu đầu ra:**
Xuất tài liệu NFR hoàn chỉnh theo chuẩn SRS, có các chỉ số kỹ thuật cụ thể cho Response Time, Database Performance (Indexing) và JWT Security.

Prompt trên đảm bảo AI phải phân tích và đưa ra các chỉ tiêu kỹ thuật cho cả **Response Time**, **MySQL Indexing** và **JWT Security/Latency**, đúng theo yêu cầu đề bài.
