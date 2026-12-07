# Gamification và quy tắc thưởng

### Gamification theo v1.0

Bốn trụ cột là Progress, Points, Badges và Certificates. Xem [Points và xếp hạng tháng](points-va-xep-hang-thang.md) và [Chứng nhận và huy hiệu](chung-nhan-va-huy-hieu-v1.md). Các quy tắc sự kiện và ví dụ XP bên dưới thuộc đặc tả hiện có của demo.

### Cách hệ thống xét thưởng

1. Hệ thống phát sự kiện khi học viên thực hiện một hoạt động đủ điều kiện ghi nhận.
2. Bộ xử lý quy tắc thưởng (_rule engine_) đánh giá các quy tắc đang bật có sự kiện kích hoạt tương ứng. Mỗi quy tắc có thể kết hợp nhiều điều kiện bằng `AND` hoặc `OR`, đồng thời giới hạn theo nhóm học viên, thời gian hiệu lực hoặc số suất còn lại.
3. Khi quy tắc thỏa điều kiện và vượt qua kiểm tra chống cấp trùng, hệ thống tạo khoản thưởng. Khoản thưởng được cấp ngay hoặc chuyển sang chờ duyệt tùy cấu hình.

| Sự kiện                                                                                    | Khi phát sinh                          | Dữ liệu dùng để xét thưởng                                                              |
| ------------------------------------------------------------------------------------------ | -------------------------------------- | --------------------------------------------------------------------------------------- |
| `course.completed`                                                                         | Học viên hoàn thành khóa học           | Điểm, số ngày, mã khóa, số khóa trong danh mục, nhóm học viên                           |
| `quiz.submitted`                                                                           | Học viên nộp bài kiểm tra              | Điểm, số lần làm, nhóm học viên                                                         |
| [`webinar`](https://the20-1.gitbook.io/the20-docs/eJnZNjsV0EV747KsvBvo/webinar)`.attended` | Học viên đạt điều kiện tham dự webinar | Tổng số buổi đã tham dự, tỷ lệ tham dự, hình thức trực tiếp hoặc xem lại, nhóm học viên |
| `streak.reached`                                                                           | Học viên đạt chuỗi ngày học liên tiếp  | Số ngày liên tiếp, nhóm học viên                                                        |

### Chế độ duyệt và trạng thái phần thưởng

| Chế độ      | Cách xử lý                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------ |
| `auto`      | Hệ thống tự cấp thưởng.                                                                                      |
| `manual`    | Khoản thưởng luôn chờ người có quyền duyệt.                                                                  |
| `threshold` | Hệ thống tự cấp khi chi phí không vượt ngưỡng cấu hình. Nếu vượt ngưỡng, khoản thưởng chuyển sang chờ duyệt. |

Các trạng thái trong đặc tả gồm `pending` (chờ duyệt), `approved` (đã duyệt), `granted` (đã cấp), `withdrawn` (đã thu hồi) và `expired` (hết hạn). Mỗi lần đổi trạng thái, hệ thống ghi lịch sử kèm người thực hiện và lý do.

### Các loại phần thưởng

| Loại                                                        | Kết quả                                                                                                                                                      |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **XP** (`xp`)                                               | Cộng điểm để xác định cấp độ tại các mốc **Tân binh 0 XP**, **Học viên 200 XP**, **Nhà phân tích 600 XP**, **Chuyên gia 1.200 XP** và **Bậc thầy 2.500 XP**. |
| **Huy hiệu** (`badge`)                                      | Hiển thị trên trang **Thành tích**.                                                                                                                          |
| **Mở khóa học** (`course`)                                  | Hệ thống ghi danh trực tiếp cho học viên và bỏ qua yêu cầu cấp độ XP tối thiểu của khóa.                                                                     |
| **Ưu đãi, quyền lợi, quà tặng** (`voucher`, `perk`, `gift`) | Bộ phận giao dịch hoặc CSKH thực hiện quyền lợi tương ứng ngoài LMS.                                                                                         |

### Quy tắc chống cấp trùng

* Hệ thống kiểm tra theo **học viên + quy tắc thưởng + đối tượng gốc của sự kiện**, chẳng hạn mã khóa học hoặc mã webinar.
* Nếu quy tắc bật `once`, mỗi học viên chỉ được nhận một lần theo quy tắc đó.
* Khoản thưởng đã thu hồi được loại khỏi kiểm tra trùng.
* Bản triển khai thật cần ràng buộc chống trùng ở cơ sở dữ liệu để xử lý trường hợp cùng một sự kiện được gửi lại.

### Quản trị phần thưởng

| Tab                     | Thao tác                                                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Chờ duyệt**           | Duyệt hoặc từ chối khoản thưởng. Yêu cầu quyền `rewards.approve`.                                                          |
| **Tất cả khoản thưởng** | Xem danh sách và thu hồi khoản thưởng.                                                                                     |
| **Rule thưởng**         | Tạo, sửa, bật hoặc tắt quy tắc với quyền `rewards.config`. Có thể chạy thử để xem học viên nào khớp quy tắc trước khi bật. |
| **Sự kiện đầu vào**     | Xem nhật ký sự kiện đã nhận từ các phân hệ.                                                                                |

### Quy tắc mẫu trong demo

| Mã    | Điều kiện mẫu                                               | Phần thưởng                                                                 |
| ----- | ----------------------------------------------------------- | --------------------------------------------------------------------------- |
| `r1`  | Hoàn thành khóa với điểm từ 80                              | 200 XP                                                                      |
| `r4`  | Đạt chuỗi ít nhất 7 ngày học                                | Huy hiệu                                                                    |
| `r3`  | Được ghi nhận tham dự ít nhất 3 webinar                     | Mở khóa **Chiến lược spread đồng nhôm** một lần                             |
| `r3b` | Khách hàng hiện hữu được ghi nhận tham dự ít nhất 5 webinar | Giảm phí giao dịch **5.000.000 ₫**, giới hạn **10 suất**, duyệt theo ngưỡng |
| `r5`  | Được ghi nhận tham dự webinar trực tiếp                     | 50 XP mỗi buổi                                                              |

**Cần xác nhận:** Các quy tắc thưởng theo webinar `r3`, `r3b` và `r5` là cấu hình demo. Nghiệp vụ cần xác nhận trước khi dùng làm tiêu chí nghiệm thu bản thật.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **6. Gamification và rule engine** và mục **9. Khoảng cách giữa demo và bản thật**.
