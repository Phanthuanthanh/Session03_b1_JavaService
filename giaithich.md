### 1. Khái niệm Web Service và ví dụ thực tế:
* **Khái niệm:** Web Service là một tập hợp các công nghệ cho phép các ứng dụng phần mềm khác nhau kết nối, trao đổi dữ liệu và tương tác với nhau qua mạng Internet mà không phụ thuộc vào ngôn ngữ lập trình hay hệ điều hành của hệ thống đó.
* **Ví dụ thực tế:** Cổng thanh toán **VNPAY** hoặc **Momo** trên các website bán hàng. Khi người dùng bấm thanh toán, website bán hàng sẽ gọi đến Web Service của VNPAY/Momo để xử lý giao dịch trừ tiền và nhận lại phản hồi kết quả thành công hay thất bại.

---

### 2. Bảng so sánh giữa SOAP và REST:

| Tiêu chí | SOAP (Simple Object Access Protocol) | REST (Representational State Transfer) |
| :--- | :--- | :--- |
| **Giao thức truyền tải** | Nhiều giao thức (HTTP, HTTPS, SMTP, FTP, JMS...). | Chủ yếu sử dụng duy nhất **HTTP / HTTPS**. |
| **Định dạng dữ liệu chính** | Chỉ chấp nhận định dạng **XML**. | Đa dạng định dạng: **JSON** (chính), XML, Text... |
| **Trạng thái (stateful/stateless)** | Có thể cấu hình **Stateful** hoặc **Stateless**. | Hoàn toàn không lưu trạng thái (**Stateless**). |
| **Tính dễ dàng triển khai** | Phức tạp, ràng buộc chặt chẽ qua file cấu trúc WSDL. | Dễ dàng, gọn nhẹ, lập trình viên tiếp cận rất nhanh. |

---

### 3. Ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service:
* **Dung lượng nhẹ và tốc độ nhanh hơn:** JSON sử dụng cấu trúc key-value tối giản, không lặp lại các cặp thẻ đóng/mở rườm rà như XML (`<name></name>` so với `"name":`), giúp dung lượng file nén gọn hơn đáng kể, tối ưu hóa băng thông đường truyền.
* **Dễ đọc và phân tích dữ liệu (Parse):** Định dạng JSON tương thích tự nhiên với Javascript và hầu hết các ngôn ngữ lập trình Backend hiện đại. Client có thể dùng trực tiếp dữ liệu mà không cần chạy các bộ lọc XML (XML Parsers) phức tạp, giúp tiết kiệm tài nguyên CPU và tăng tốc độ xử lý.
### 4. Chuyển đổi dữ liệu mẫu từ JSON sang XML tương ứng:

```json
<?xml version="1.0" encoding="UTF-8"?>
<student>
    <id>1</id>
    <name>Phan Thuận Thành</name>
    <major>Information Technology</major>
    <age>20</age>
</student>


