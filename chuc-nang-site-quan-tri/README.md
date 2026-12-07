# Chức năng site quản trị

### Vận hành LMS Core v1.0

F17 yêu cầu phân loại Lesson, duyệt trước xuất bản, rà soát nội dung phụ thuộc khi sửa Article, giám sát chốt tháng và ghi audit khi thu hồi chứng nhận/huy hiệu do gian lận. Quy trình quản trị bên dưới là mô tả site hiện có.

### Các màn hình quản trị

| Nhóm menu     | Màn hình                     | Quyền truy cập                          | Chức năng và quy tắc                                                                                                                                                                                                                                                |
| ------------- | ---------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tổng quan** | **Việc cần làm**             | Mọi vai trò quản trị                    | Tổng hợp hỏi đáp chờ duyệt, thưởng chờ duyệt, yêu cầu của học viên, webinar cần đăng bản ghi và câu hỏi webinar chưa trả lời. Danh sách được lọc theo quyền của người đang đăng nhập.                                                                               |
| **Tổng quan** | **Báo cáo và phân tích**     | `reports`                               | Mục 4 liệt kê sáu tab **Tổng quan**, **Phễu học tập**, **Chất lượng bài kiểm tra**, **Webinar**, **Thưởng** và **Hiệu quả kinh doanh**. Mục 10 mô tả thêm tab **Hoạt động học**.                                                                                    |
| **Nội dung**  | **Khóa học**                 | `content`                               | Xem danh sách, tạo khóa, chỉnh sửa thông tin, đề cương, điều kiện ghi danh và hạn truy cập, sau đó xuất bản. Khi sửa khóa đã có học viên, hệ thống hỏi áp dụng phiên bản mới cho **học viên mới** hay **tất cả học viên**. Tiến độ được giữ cho các bài có cùng mã. |
| **Nội dung**  | **Thư viện và danh mục**     | `content`                               | Quản lý video, trạng thái xử lý, các bản dựng **360p/720p/1080p** và danh sách khóa đang dùng tài nguyên. Quản lý danh mục phẳng.                                                                                                                                   |
| **Nội dung**  | **Kho câu hỏi**              | `questions`                             | Quản lý năm loại câu hỏi `single`, `multi`, `tf`, `match`, `num`, kèm thẻ, độ khó, điểm, giải thích và thống kê đúng sai. Hỗ trợ nhập CSV, sửa và ngừng sử dụng câu hỏi.                                                                                            |
| **Nội dung**  | **Hỏi đáp chờ duyệt**        | `content`                               | Duyệt hoặc từ chối bình luận của học viên dưới bài học.                                                                                                                                                                                                             |
| **Học viên**  | **Học viên và yêu cầu**      | `students`                              | Xem danh sách, hồ sơ chi tiết và tiến độ theo khóa. Ghi danh hộ, cấp ngoại lệ và duyệt hoặc từ chối yêu cầu xét thủ công cần `students.manage`. Xuất CSV cần `export`.                                                                                              |
| **Webinar**   | **Webinar**                  | `webinar`                               | Tạo, chỉnh sửa và vận hành buổi học trực tuyến. Xem trang **Webinar** để tra cứu quy tắc mở phòng, đăng ký, tham dự và bản ghi.                                                                                                                                     |
| **Thưởng**    | **Gamification và thưởng**   | `rewards.approve` hoặc `rewards.config` | Có bốn tab **Chờ duyệt**, **Tất cả khoản thưởng**, **Rule thưởng** và **Sự kiện đầu vào**. Xem trang **Gamification và quy tắc thưởng** để tra cứu quyền của từng thao tác.                                                                                         |
| **Hệ thống**  | **Người dùng và phân quyền** | `users`                                 | Quản lý tài khoản quản trị, gán vai trò và xem ma trận quyền.                                                                                                                                                                                                       |
| **Hệ thống**  | **Nhật ký thao tác**         | `audit`                                 | Xem, lọc và xuất danh sách sự kiện đã ghi nhận.                                                                                                                                                                                                                     |
| **Hệ thống**  | **Tích hợp**                 | `integrations`                          | Bật hoặc tắt từng kết nối và xem nhật ký tích hợp tương ứng.                                                                                                                                                                                                        |

### Quy tắc vận hành

* **Quyền sửa khóa học** — Giảng viên chỉ được sửa khóa do mình sở hữu. Máy chủ kiểm tra chủ sở hữu khóa dựa trên tài khoản đang đăng nhập.
* **Trạng thái khóa học** — Có ba trạng thái **Nháp**, **Xuất bản** và **Ẩn**. Mỗi lần chuyển giữa **Xuất bản** và **Ẩn**, hệ thống ghi nhật ký.
* **Yêu cầu của học viên** — Gồm xét ghi danh thủ công, xuất dữ liệu cá nhân và xóa dữ liệu cá nhân. Cả ba xuất hiện trong **Việc cần làm** của vai trò có `students.manage`. Theo mục 9, phía học viên đã bỏ luồng gửi yêu cầu xét ghi danh thủ công. Phía quản trị vẫn xử lý được yêu cầu cũ và ghi danh hộ.
* **Nhật ký và lý do** — Thao tác thay đổi dữ liệu ghi nhận người thực hiện, thời điểm và hành động. Khi ghi danh hộ, cấp ngoại lệ hoặc duyệt thưởng, người thao tác phải nhập lý do và hệ thống lưu lý do vào nhật ký.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **4. Chức năng site quản trị**. Đối chiếu thêm mục **9** về xử lý yêu cầu ghi danh thủ công và mục **10** về tab **Hoạt động học**.
