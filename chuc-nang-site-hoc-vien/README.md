# Chức năng site học viên

### Học tập theo v1.0

Bảng chức năng bên dưới ghi nhận hành vi demo. Với Module/Chapter/Lesson, xem [hoàn thành Video và Quiz](hoc-bai-va-lam-bai-kiem-tra.md) và [chứng nhận, Points, huy hiệu](chung-chi-va-thanh-tich.md).

### Khám phá và truy cập

| Màn hình                       | Chức năng và quy tắc                                                                                                                                                                     | Yêu cầu đăng nhập                                    |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Trang giới thiệu (Landing)** | Hiển thị banner, số khóa học và webinar đã công bố, tính năng, câu hỏi thường gặp, gói dịch vụ và đánh giá. Banner theo trang khóa học hoặc webinar lấy dữ liệu thực tế.                 | Không cần.                                           |
| **Đăng nhập**                  | Hỗ trợ email và OTP, SSO qua tài khoản Đông Đô Partners và chức năng quên mật khẩu. Demo có thêm tùy chọn chọn hồ sơ người dùng mẫu.                                                     | Không cần.                                           |
| **Danh mục khóa học**          | Tìm kiếm, lọc theo danh mục và cấp độ. Thẻ khóa học hiển thị trạng thái ghi danh của người xem.                                                                                          | Không cần.                                           |
| **Chi tiết khóa học**          | Hiển thị mục tiêu, đối tượng, đề cương và kết quả đối chiếu điều kiện ghi danh kèm nguồn dữ liệu. Có nút **Ghi danh** và **Xem thử**. Học viên chưa đủ cấp thấy cấp độ và số XP hiện có. | Khách xem được chi tiết. Thao tác yêu cầu đăng nhập. |
| **Trang chủ học viên**         | Hiển thị khóa đang học, đề xuất nội dung tiếp theo, banner webinar sắp diễn ra, XP và chuỗi ngày học.                                                                                    | Có.                                                  |
| **Webinar**                    | Khách xem được danh sách và chi tiết. Xem trang **Webinar** để tra cứu điều kiện đăng ký, vào phòng và xem lại.                                                                          | Một phần.                                            |

### Học tập, kiểm tra và chứng chỉ

| Màn hình         | Chức năng và quy tắc                                                                                                                                                                                                                                                                     | Yêu cầu đăng nhập                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Trình học**    | Hiển thị danh sách bài học ở ngăn bên. Video hỗ trợ đổi tốc độ, phụ đề, đánh dấu thời điểm và ghi chú. Học viên có thể mở tài liệu đính kèm và gửi câu hỏi dưới bài. Câu hỏi cần được duyệt trước khi hiển thị. Video bắt buộc phải được xem đủ mới tính hoàn thành.                     | Có.                                                                    |
| **Bài kiểm tra** | Rút câu từ ngân hàng theo thẻ và số lượng đã cấu hình. Có điểm đạt tối thiểu, số lần làm tối đa, thời gian chờ giữa hai lần, chế độ hiện đáp án ngay hoặc sau và cờ xác định bài cuối khóa. Nếu bài kiểm tra được cấu hình là **bài chặn**, học viên phải đạt mới mở được bài tiếp theo. | Có.                                                                    |
| **Chứng chỉ**    | Cấp khi học viên hoàn thành khóa. Học viên có thể xem và gửi chứng chỉ qua email. Chứng chỉ có mã công khai để xác thực.                                                                                                                                                                 | Cần đăng nhập để xem và gửi chứng chỉ. Trang xác thực mã mở công khai. |
| **Thành tích**   | Hiển thị thanh XP, cấp độ, chuỗi ngày học trong 14 ngày gần nhất và huy hiệu. Có bảng xếp hạng tuần, tháng, toàn thời gian và tùy chọn ẩn danh trên bảng xếp hạng.                                                                                                                       | Có.                                                                    |

### Hồ sơ và thông báo

| Màn hình      | Chức năng và quy tắc                                                                                                                                                                                                                           | Yêu cầu đăng nhập |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| **Hồ sơ**     | Có sáu tab **Thông tin**, **Liên kết tài khoản giao dịch**, **Thiết bị và phiên**, **Đồng ý và quyền riêng tư**, **Chứng chỉ** và **Cài đặt thông báo**. Học viên có thể đăng xuất thiết bị khác và gửi yêu cầu xuất hoặc xóa dữ liệu cá nhân. | Có.               |
| **Thông báo** | Mở từ biểu tượng chuông. Học viên có thể đánh dấu đã đọc từng thông báo hoặc tất cả, đồng thời bật hoặc tắt riêng email và push theo từng loại.                                                                                                | Có.               |

### Quy tắc ghi danh

Cấp độ XP tối thiểu là điều kiện duy nhất để **tự ghi danh**. Dữ liệu XP lấy từ LMS. Giá trị `min = 0` nghĩa là mọi học viên đều đạt yêu cầu cấp độ. Xem trang **Ghi danh khóa học** để tra cứu các mốc XP, trường hợp ghi danh hộ, ghi danh qua phần thưởng và thời hạn truy cập.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **3. Chức năng site học viên**.
