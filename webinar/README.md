# Webinar

### Phạm vi LMS Core v1.0

Live Sessions nằm ngoài Estimated Duration, Points Gain và Progress Tracking của LMS Core. Các quy tắc tham dự và XP demo bên dưới thuộc luồng webinar hiện có.

### Mục đích

Webinar là buổi học trực tuyến có diễn giả, lịch trình, tài liệu và phần hỏi đáp. Mỗi buổi gắn với một khóa học liên quan và các danh mục, có sức chứa và cấp độ XP tối thiểu để đăng ký.

### Vòng đời webinar

| Trạng thái                    | Hành vi của hệ thống                                                                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nháp (`draft`)**            | Chỉ phía quản trị nhìn thấy. Khi quản trị viên bấm **Đăng lịch**, buổi chuyển sang `scheduled`.                                                 |
| **Đã lên lịch (`scheduled`)** | Hiển thị trong tab **Sắp diễn ra**. Quản trị viên có thể mở phòng hoặc hủy buổi. Buổi có thể tự kết thúc khi quá hạn.                           |
| **Đang diễn ra (`live`)**     | Học viên đủ điều kiện có thể vào phòng khi kết nối nền tảng webinar đang bật. Buổi kết thúc khi hết thời lượng hoặc quản trị viên bấm **Dừng**. |
| **Đã kết thúc (`ended`)**     | Hiển thị trong tab **Đã diễn ra**. Học viên đủ điều kiện có thể xem lại khi bản ghi đã được đăng.                                               |
| **Đã hủy (`cancelled`)**      | Quản trị viên phải nhập lý do hủy. Hệ thống thông báo cho những người đã đăng ký.                                                               |

### Chức năng phía học viên

* **Xem danh sách** — Có ba tab **Sắp diễn ra**, **Đã diễn ra** và **Của tôi**. Tab **Của tôi** chỉ hiện với người đã đăng nhập. Danh sách hỗ trợ tìm kiếm, lọc danh mục và phân trang **9 thẻ mỗi trang**.
* **Xem chi tiết** — Hiển thị diễn giả, thời gian, lịch trình, tài liệu, khóa học liên quan và nút thêm vào Google Calendar. Khu vực đăng ký thay đổi theo trạng thái của buổi.
* **Đăng ký và hủy đăng ký** — Yêu cầu đăng nhập, đủ cấp XP và buổi còn chỗ. Hủy đăng ký sẽ trả lại chỗ. Hệ thống tự nhắc người đã đăng ký trước **24 giờ**.
* **Vào phòng trực tiếp** — Khi buổi đang `live` và nền tảng webinar đang kết nối, người đủ cấp XP vẫn có thể vào dù chưa đăng ký trước. Hệ thống đánh dấu trường hợp này là `walk-in`.
* **Hỏi đáp và xem lại** — Học viên có thể gửi câu hỏi trước và trong buổi. Khi có bản ghi, hệ thống lưu vị trí xem dở và tính tỷ lệ đã xem.
* **Chưa đủ cấp XP** — Học viên vẫn thấy thẻ webinar và mức cấp cần có. Các thao tác đăng ký, vào phòng và xem lại bị chặn.

### Quy tắc tính tham dự

| Trường hợp                                                               | Kết quả trong demo             |
| ------------------------------------------------------------------------ | ------------------------------ |
| Ở trong phòng trực tiếp đạt ngưỡng `minPct`, mặc định **70%** thời lượng | `attended`, hình thức `live`   |
| Xem ít nhất **80%** bản ghi                                              | `attended`, hình thức `replay` |
| Có tham gia hoặc xem lại nhưng dưới ngưỡng tương ứng                     | `partial`                      |
| Đã đăng ký nhưng không vào khi buổi kết thúc                             | `absent`                       |

Khi lượt đăng ký chuyển sang `attended`, hệ thống phát sự kiện `webinar.attended` cho bộ xử lý quy tắc thưởng. Mỗi học viên chỉ được tính tham dự **một lần cho mỗi buổi**.

### Chức năng phía quản trị

* **Tạo và sửa buổi** — Cấu hình tiêu đề, diễn giả, thời gian, thời lượng, cấp XP tối thiểu, sức chứa, khóa học liên quan, danh mục, lịch trình, tài liệu và ngưỡng tham dự.
* **Vận hành buổi** — Đăng lịch, mở phòng, dừng hoặc hủy buổi. Khi kết nối nền tảng webinar bị tắt, hệ thống chặn mở phòng.
* **Quản lý người tham dự** — Theo dõi đăng ký, gửi nhắc thủ công tối đa **một lần mỗi 12 giờ** và xuất danh sách đăng ký, tham dự dưới dạng CSV.
* **Xử lý sau buổi** — Trả lời hoặc bỏ qua câu hỏi, đăng hoặc gỡ bản ghi. Hệ thống tạo việc cần làm khi buổi đã kết thúc nhưng chưa có bản ghi hoặc còn câu hỏi chưa trả lời.
* **Xem báo cáo** — Theo dõi tỷ lệ đăng ký, tỷ lệ tham dự và số lượt xem lại.

### Các loại buổi học theo định hướng nội dung

| Loại buổi trong Google Sheet     | Mục đích                                             |
| -------------------------------- | ---------------------------------------------------- |
| **Foundation Sessions**          | Giải đáp và củng cố kiến thức nền.                   |
| **Market Outlook & Analysis**    | Phân tích dữ liệu, sự kiện và triển vọng thị trường. |
| **Trading Workshops**            | Thực hành phân tích, mô phỏng và quản trị rủi ro.    |
| **Expert Talks & Masterclasses** | Đào tạo chuyên sâu với chuyên gia.                   |
| **Office Hours & Q\&A Clinics**  | Giải đáp câu hỏi chuyên môn và tư vấn học tập.       |

### Cần xác nhận trước khi chốt đặc tả

* **Ngưỡng tham dự** — Nghiệp vụ cần xác nhận có áp dụng các mức **70% trực tiếp** và **80% xem lại** từ demo cho bản thật hay không.
* **Quy tắc thưởng** — Các mốc demo gồm **3 buổi mở khóa**, **5 buổi giảm phí 5 triệu** và **50 XP mỗi buổi trực tiếp**. Nghiệp vụ cần xác nhận trước khi dùng các mốc này làm tiêu chí nghiệm thu.

### Tài liệu nguồn

* **Đặc tả chức năng LMS Đông Đô.docx**, mục **5. Webinar** và mục **9. Khoảng cách giữa demo và bản thật**.
* Google Sheet **Hệ thống Content của LMS**, tab **Live SessionsWebinars**.
