# Vận hành webinar

### Mục đích và quyền truy cập

Màn hình quản trị **Webinar** cho phép người có quyền `webinar` tạo buổi, quản lý đăng ký, điều khiển phòng trực tiếp và xử lý công việc sau khi buổi kết thúc.

### Tạo và lên lịch

Khi tạo hoặc sửa webinar, quản trị viên có thể cấu hình **tiêu đề, mô tả, diễn giả, thời gian, thời lượng, cấp độ XP tối thiểu, sức chứa, khóa học liên quan, danh mục, lịch trình, tài liệu, bản ghi và ngưỡng tham dự**.

Buổi ở trạng thái **Nháp** (`draft`) chỉ hiển thị phía quản trị. Khi quản trị viên bấm **Đăng lịch**, buổi chuyển sang `scheduled` và xuất hiện trong tab **Sắp diễn ra** phía học viên. Xem trang **Vòng đời webinar** để tra cứu các trạng thái còn lại.

### Theo dõi và điều khiển buổi

Màn hình giám sát có năm tab **Điều khiển**, **Đăng ký**, **Hỏi đáp**, **Bản ghi** và **Thông tin**. Quản trị viên có thể mở phòng, theo dõi số người đang có mặt theo thời gian thực và dừng buổi. Demo có thêm nút **Tua nhanh 10 phút** để chạy thử luồng tham dự.

| Tình huống minh họa                                                       | Kết quả mong đợi                                                                                                        |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Quản trị viên bấm **Mở phòng** khi kết nối với nền tảng webinar đang tắt. | Hệ thống chặn mở phòng và hiển thị lý do.                                                                               |
| Quản trị viên hủy một buổi đã lên lịch.                                   | Quản trị viên phải nhập lý do. Sau khi hủy thành công, buổi chuyển sang `cancelled` và người đã đăng ký nhận thông báo. |

### Quản lý đăng ký và nhắc lịch

Quản trị viên có thể theo dõi người đăng ký, người tham dự và xuất danh sách dưới dạng **CSV**. Hệ thống tự động nhắc người đã đăng ký trước **24 giờ**. Quản trị viên cũng có thể gửi nhắc thủ công tối đa **một lần mỗi 12 giờ**.

**Ví dụ minh họa.** Quản trị viên đã gửi nhắc thủ công lúc **09:00**. Nếu thử gửi lại cho cùng buổi lúc **15:00**, hệ thống chặn vì mới qua **6 giờ**.

### Xử lý hỏi đáp và bản ghi

* Quản trị viên có thể **trả lời** hoặc **bỏ qua** câu hỏi của học viên.
* Sau khi buổi kết thúc, quản trị viên có thể **đăng** hoặc **gỡ bản ghi**. Học viên đủ điều kiện có thể xem lại khi bản ghi đã được đăng.
* Hệ thống tạo mục **Việc cần làm** khi buổi đã kết thúc mà chưa đăng bản ghi hoặc vẫn còn câu hỏi chưa được trả lời.

**Ví dụ minh họa.** Một webinar đã kết thúc và bản ghi chưa được đăng. Quản trị viên có quyền phù hợp thấy việc **đăng bản ghi** trong danh sách **Việc cần làm**.

### Danh sách và báo cáo

Danh sách quản trị có **bốn ô số liệu**, hỗ trợ tìm kiếm, lọc theo trạng thái và phân trang **15 dòng**. Cột tham dự hiển thị số người và tỷ lệ tham dự.

Để xem tỷ lệ đăng ký, tỷ lệ tham dự và số lượt xem lại, mở **Báo cáo và phân tích → Webinar** bằng tài khoản có quyền `reports`.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **5. Webinar**, phần **Vòng đời trạng thái** và **Phía quản trị**. Đối chiếu thêm mục **7** về kết nối nền tảng webinar và **Việc cần làm**.
