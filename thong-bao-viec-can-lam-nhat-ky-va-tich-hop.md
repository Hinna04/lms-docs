# Thông báo, việc cần làm, nhật ký và tích hợp

### Thông báo

Mỗi thông báo có tiêu đề, nội dung, loại và trạng thái đã đọc. Các loại thông báo gồm **khóa học mới, nhắc học, kết quả bài thi,** [**phần thưởng**](https://the20-1.gitbook.io/the20-docs/eJnZNjsV0EV747KsvBvo/gamification-va-quy-tac-thuong) **và** [**webinar**](https://the20-1.gitbook.io/the20-docs/eJnZNjsV0EV747KsvBvo/webinar).

* Người dùng có thể bật hoặc tắt riêng kênh **email** và **push** theo từng loại thông báo.
* Với nhắc học dở và nhắc khóa học sắp hết hạn, demo chạy theo bộ đếm ngày. Bản triển khai thật cần tác vụ chạy định kỳ để gửi nhắc.

### Việc cần làm của quản trị

Hệ thống tổng hợp việc cần xử lý từ các phân hệ và lọc danh sách theo quyền của vai trò đang đăng nhập. Mỗi dòng hiển thị **thời điểm phát sinh, trạng thái và thời điểm xử lý**.

| Nguồn                    | Việc cần xử lý                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------- |
| **Hỏi đáp**              | Xử lý nội dung đang chờ duyệt.                                                      |
| **Phần thưởng**          | Xử lý khoản thưởng đang chờ duyệt.                                                  |
| **Yêu cầu của học viên** | Xử lý yêu cầu ghi danh thủ công, xuất hoặc xóa dữ liệu cá nhân theo quyền được cấp. |
| **Webinar**              | Đăng bản ghi cho buổi đã kết thúc hoặc xử lý câu hỏi chưa được trả lời.             |

### Nhật ký thao tác

Mỗi bản ghi có **hành động, chi tiết, người thực hiện và thời điểm**. Quản trị viên có thể tìm kiếm theo nội dung nhật ký.

| Phân hệ         | Thao tác được ghi nhận                                  |
| --------------- | ------------------------------------------------------- |
| **Khóa học**    | Xuất bản và ẩn khóa học.                                |
| **Ghi danh**    | Ghi danh hộ và cấp ngoại lệ.                            |
| **Phần thưởng** | Duyệt, thu hồi khoản thưởng và thay đổi quy tắc thưởng. |
| **Webinar**     | Đăng hoặc gỡ bản ghi, hủy buổi.                         |

Bản triển khai thật lưu nhật ký theo cơ chế **chỉ thêm bản ghi mới**. Các bản ghi đã lưu bị khóa chỉnh sửa và xóa.

### Tích hợp với hệ thống ngoài

Mỗi kết nối có công tắc bật hoặc tắt và nhật ký ghi **hướng gọi, nội dung và kết quả thành công hoặc lỗi**. Khi kết nối bị tắt, hệ thống chặn thao tác phụ thuộc vào kết nối đó và hiển thị lý do.

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th><th></th></tr></thead><tbody><tr><td>Kết nối</td><td>Hướng và giao thức</td><td>Phạm vi và hành vi khi tắt</td></tr><tr><td><strong>Tài khoản Đông Đô Partners (SSO)</strong></td><td>Đông Đô Partners → LMS. OAuth2 / OpenID Connect.</td><td>Dừng đăng nhập bằng SSO.</td></tr><tr><td><strong>Hệ thống giao dịch</strong></td><td>Hai chiều. Giao thức chưa chốt.</td><td>Phục vụ đồng bộ thông tin khách hàng và gợi ý khóa học. Điều kiện tự ghi danh do cấp độ XP quyết định.</td></tr><tr><td><strong>Nền tảng webinar</strong></td><td>Hai chiều. Giao thức chưa chốt.</td><td>Cung cấp thời gian người xem có mặt thực tế. Khi tắt, hệ thống chặn mở phòng.</td></tr><tr><td><strong>CRM</strong></td><td>Hai chiều. Giao thức chưa chốt.</td><td>Dừng gửi sự kiện ghi danh sang CRM.</td></tr><tr><td><strong>Email</strong></td><td>LMS → nhà cung cấp. Giao thức chưa chốt.</td><td>Dừng gửi email nhắc lịch, kết quả và phần thưởng.</td></tr><tr><td><strong>Kho video / CDN</strong></td><td>Hai chiều. Giao thức chưa chốt.</td><td>Hệ thống chặn phát video.</td></tr></tbody></table>

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **7. Thông báo, việc cần làm, nhật ký và tích hợp**. Các loại yêu cầu của học viên được mô tả tại mục **4. Chức năng site quản trị**.
