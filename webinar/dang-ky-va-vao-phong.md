# Đăng ký và vào phòng

### Mục đích

Mô tả cách học viên tìm webinar, đăng ký, hủy đăng ký và vào phòng trực tiếp.

### Xem danh sách và chi tiết

* Danh sách có ba tab **Sắp diễn ra**, **Đã diễn ra** và **Của tôi**. Tab **Của tôi** chỉ hiển thị sau khi đăng nhập. Người xem có thể tìm kiếm, lọc theo danh mục và xem tối đa **9 thẻ mỗi trang**.
* Trang chi tiết hiển thị diễn giả, thời gian, lịch trình, tài liệu, khóa học liên quan và nút thêm vào **Google Calendar**. Khu vực đăng ký thay đổi theo trạng thái của buổi.
* Học viên chưa đủ cấp XP vẫn thấy thẻ webinar và cấp độ yêu cầu. Hệ thống chặn đăng ký và vào phòng đối với học viên chưa đạt cấp đó.

### Đăng ký và hủy đăng ký

Để đăng ký một buổi **Đã lên lịch** (`scheduled`), học viên cần đăng nhập, đạt cấp độ XP tối thiểu của buổi và buổi còn chỗ. Khi học viên hủy đăng ký, hệ thống trả lại chỗ đã giữ. Hệ thống tự động nhắc người đã đăng ký trước **24 giờ**.

| Tình huống minh họa                                                                   | Kết quả mong đợi                                                   |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Khách chưa đăng nhập mở chi tiết webinar và chọn đăng ký.                             | Khách xem được thông tin buổi. Thao tác đăng ký yêu cầu đăng nhập. |
| Học viên đã đăng nhập và đủ cấp XP, nhưng buổi đã hết chỗ.                            | Hệ thống chặn đăng ký.                                             |
| Một người hủy đăng ký. Sau đó, học viên đủ điều kiện đăng ký khi chỗ vừa trả vẫn còn. | Học viên có thể đăng ký vào chỗ còn trống.                         |

### Vào phòng trực tiếp

Học viên đủ cấp XP có thể vào phòng khi buổi ở trạng thái **Đang diễn ra** (`live`) và kết nối với nền tảng webinar đang bật. Nếu học viên vào phòng mà chưa đăng ký trước, hệ thống đánh dấu lượt vào là `walk-in`.

Trong phòng, học viên có thể xem sân khấu, lịch trình có đánh dấu nội dung đang diễn ra và danh sách người xem. Học viên có thể gửi câu hỏi trước hoặc trong buổi.

| Tình huống minh họa                                                                    | Kết quả mong đợi                                      |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Học viên đủ cấp XP chưa đăng ký trước và mở một buổi đang `live` khi kết nối đang bật. | Học viên vào được phòng. Hệ thống đánh dấu `walk-in`. |
| Học viên đã đăng ký nhưng buổi vẫn ở trạng thái `scheduled`.                           | Học viên chưa thể vào phòng trực tiếp.                |

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **5. Webinar**, phần **Vòng đời trạng thái** và **Phía học viên**.
