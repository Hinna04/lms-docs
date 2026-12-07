# Khoảng cách giữa demo và bản thật

### Tiêu chí nghiệm thu LMS Core v1.0

Xem [bảng đối chiếu và các quyết định cần xác nhận](doi-chieu-lms-core-v1.md) cho thay đổi về Quiz, Video, tiến độ, Points và xếp hạng tháng.

### Hạng mục triển khai

| Hạng mục                      | Demo hiện tại                                                  | Bản thật cần triển khai                                                                                   |
| ----------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Lưu trữ và phân quyền**     | Lưu dữ liệu trong `localStorage` dưới một đối tượng `S`.       | Cơ sở dữ liệu quan hệ, API và kiểm tra quyền ở máy chủ.                                                   |
| **Xác thực**                  | Chọn hồ sơ người dùng mẫu.                                     | SSO qua OAuth2/OIDC, OTP và quản lý phiên, thiết bị.                                                      |
| **Xét thưởng**                | Xử lý sự kiện và xét thưởng trong trình duyệt.                 | Worker phía máy chủ, hàng đợi sự kiện và ràng buộc duy nhất trong cơ sở dữ liệu để chống cấp trùng.       |
| **Tác vụ định kỳ**            | Dùng nút **Qua ngày** để mô phỏng thời gian.                   | Lập lịch nhắc webinar, nhắc học dở, xử lý hết hạn và tự đóng webinar.                                     |
| **Video**                     | Mô phỏng phát video bằng cảnh và bộ đếm giây.                  | Kho video, chuyển mã **360p/720p/1080p**, phụ đề và theo dõi tiến độ xem thực tế.                         |
| **Webinar**                   | Dùng phòng giả lập, mỗi giây thực tương ứng một phút mô phỏng. | Tích hợp nền tảng webinar để lấy thời gian có mặt, liên kết phòng và bản ghi. Cho phép tải tài liệu thật. |
| **Dữ liệu giao dịch**         | Dùng dữ liệu mẫu theo hồ sơ người dùng.                        | Đồng bộ định kỳ khi học viên đồng ý. Tần suất cập nhật cần được xác nhận.                                 |
| **Email và push**             | Ghi nhật ký gửi.                                               | Kết nối nhà cung cấp, thiết lập mẫu thông báo và hỗ trợ hủy đăng ký nhận tin.                             |
| **Quà, voucher và quyền lợi** | Đánh dấu khoản thưởng là đã cấp.                               | Thiết lập quy trình giao nhận hoặc thực hiện quyền lợi với bộ phận giao dịch hoặc CSKH.                   |
| **Dữ liệu cá nhân**           | Mô phỏng yêu cầu xuất và xóa dữ liệu.                          | Triển khai quy trình xuất và xóa dữ liệu cá nhân theo quy định áp dụng.                                   |
| **Dữ liệu mẫu**               | Dùng diễn giả, webinar và học viên giả định.                   | Thay bằng dữ liệu thật.                                                                                   |

### Các quyết định nghiệp vụ cần xác nhận

| Nội dung                            | Cấu hình trong demo                                                                                             | Cần chốt cho bản thật                                                                                                 |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Ngưỡng tham dự webinar**          | **70%** thời lượng trực tiếp hoặc **80%** bản ghi.                                                              | Ngưỡng áp dụng cho từng hình thức tham dự.                                                                            |
| **Thưởng theo webinar**             | **3 buổi** mở khóa học, **5 buổi** giảm phí **5.000.000 ₫**, **50 XP** mỗi buổi trực tiếp.                      | Mốc, điều kiện và mức thưởng chính thức.                                                                              |
| **Cấp độ XP và điều kiện tham gia** | Tự ghi danh khóa học và tham gia webinar dựa trên cấp độ XP. Các mốc mẫu là **0, 200, 600, 1.200 và 2.500 XP**. | Mốc XP chính thức, cấp tối thiểu của từng khóa hoặc buổi, cách xác định cấp khởi điểm cho khách hàng cũ và nhân viên. |

**Xử lý ghi danh thủ công:** Luồng gửi yêu cầu xét thủ công phía học viên đã được bỏ khỏi demo. Phía quản trị vẫn có thể xử lý các yêu cầu cũ và ghi danh hộ.

### Cách chạy thử trên demo

* **Kiểm tra phân quyền:** Đổi vai trò trên site quản trị và kiểm tra các màn hình được phép mở.
* **Kiểm tra chuỗi webinar và thưởng:** Trong phòng webinar, dùng nút **tua nhanh 10 phút** để chạy qua các bước ghi nhận tham dự, cấp thưởng và mở khóa học.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **9. Khoảng cách giữa demo và bản thật**.
