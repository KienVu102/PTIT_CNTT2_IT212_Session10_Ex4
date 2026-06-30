## Prompt thiết kế cho Antigravity

```text
# Vai trò (Role)
Bạn là một Senior Solution Architect kiêm System Analyst có kinh nghiệm thiết kế hệ thống quy mô lớn, tối ưu hiệu năng và xây dựng tài liệu Software Requirements Specification (SRS).

# Mục tiêu (Objective)
Phân tích hệ thống Guai-api và xây dựng tài liệu Non-Functional Requirements (NFR) nhằm đảm bảo hệ thống đáp ứng tốt các yêu cầu về hiệu năng, khả năng mở rộng và bảo mật trong các giai đoạn có lưu lượng truy cập lớn.

# Ngữ cảnh (Context)
- Dự án: Shop AI
- Backend: Guai-api (Spring Boot)
- Database: MySQL
- Authentication: JWT
- Authorization: RBAC
- Hệ thống phục vụ nhiều người dùng đồng thời và cần sẵn sàng cho các đợt traffic cao.

# Ràng buộc (Constraints)
Tài liệu phải phân tích và đưa ra các chỉ tiêu kỹ thuật cụ thể cho các nội dung sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các endpoint tra cứu sản phẩm.
- Xác định ngưỡng chấp nhận được khi tải bình thường và khi tải cao.

2. Database Performance
- Đề xuất chiến lược Indexing cho MySQL.
- Xác định các cột nên tạo Index.
- Đề xuất cách tối ưu truy vấn, giảm Full Table Scan và cải thiện hiệu năng.

3. JWT Security & Performance
- Đề xuất thời gian xử lý tối đa cho việc cấp phát và xác thực JWT.
- Đưa ra các yêu cầu bảo mật như thời gian hết hạn Token, xác thực chữ ký, xử lý Token hết hạn và từ chối Token không hợp lệ.

4. Mỗi yêu cầu phải có:
- ID
- Hạng mục
- Mô tả
- Chỉ tiêu kỹ thuật (Metric)
- Mức độ ưu tiên

# Định dạng đầu ra (Output Format)
Xuất kết quả dưới dạng bảng Markdown với các cột:
- ID
- Category
- Requirement
- Technical Metric
- Priority

Viết bằng tiếng Việt, sử dụng các chỉ số định lượng rõ ràng và phù hợp với hệ thống thực tế.
```

---

## Bảng tài liệu Non-Functional Requirements (NFR)

```text
| ID | Category | Requirement | Technical Metric | Priority |
|----|----------|-------------|------------------|----------|
| NFR-01 | Response Time | Endpoint tra cứu sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường. | Thời gian phản hồi ≤ 500 ms cho 95% số request. | High |
| NFR-02 | Response Time | Hệ thống vẫn đảm bảo hiệu năng khi lưu lượng truy cập tăng cao. | Thời gian phản hồi ≤ 1 giây cho 95% số request dưới tải cao. | High |
| NFR-03 | Database Performance | Tối ưu cơ sở dữ liệu bằng Index để tăng tốc truy vấn. | Tạo Index cho các cột thường xuyên tìm kiếm như product_id, category_id, user_id, email và các khóa ngoại. | High |
| NFR-04 | Database Performance | Giảm Full Table Scan và tối ưu truy vấn MySQL. | Các truy vấn chính sử dụng Index, hạn chế Full Table Scan và tối ưu kế hoạch thực thi (Execution Plan). | High |
| NFR-05 | JWT Security & Performance | Hệ thống phải cấp phát JWT nhanh và ổn định. | Thời gian sinh JWT ≤ 100 ms cho mỗi yêu cầu. | Medium |
| NFR-06 | JWT Security & Performance | Việc xác thực JWT phải có độ trễ thấp. | Thời gian xác thực JWT ≤ 50 ms cho mỗi request. | High |
| NFR-07 | JWT Security | JWT phải được ký bằng thuật toán an toàn và có thời gian hết hạn phù hợp. | Sử dụng thuật toán ký an toàn (ví dụ HS256 hoặc RS256), Access Token hết hạn sau khoảng 15–30 phút. | High |
| NFR-08 | JWT Security | Token hết hạn hoặc không hợp lệ phải bị từ chối ngay. | Trả về HTTP 401 Unauthorized và không cho phép truy cập tài nguyên. | High |
```
