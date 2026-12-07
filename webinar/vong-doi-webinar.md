# Vòng đời webinar

### Mục đích

Mô tả các trạng thái của một webinar từ khi tạo bản nháp đến khi kết thúc hoặc bị hủy, cùng điều kiện chuyển trạng thái và nội dung học viên nhìn thấy ở mỗi bước.

### Trạng thái và điều kiện chuyển

| Trạng thái                    | Học viên nhìn thấy gì                                                                                   | Điều kiện chuyển trạng thái                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Nháp** (`draft`)            | Buổi chỉ hiển thị ở phía quản trị.                                                                      | Quản trị viên bấm **Đăng lịch** để chuyển sang `scheduled`.                                                        |
| **Đã lên lịch** (`scheduled`) | Buổi xuất hiện trong tab **Sắp diễn ra**. Học viên có thể đăng ký nếu đủ điều kiện.                     | **Mở phòng** chuyển sang `live`. **Hủy buổi** chuyển sang `cancelled`. Buổi quá hạn có thể tự chuyển sang `ended`. |
| **Đang diễn ra** (`live`)     | Học viên đủ điều kiện có thể vào phòng trực tiếp.                                                       | Buổi chuyển sang `ended` khi hết thời lượng hoặc khi quản trị viên bấm **Dừng**.                                   |
| **Đã kết thúc** (`ended`)     | Buổi xuất hiện trong tab **Đã diễn ra**. Học viên đủ điều kiện có thể xem lại khi bản ghi đã được đăng. | Đăng hoặc gỡ bản ghi chỉ thay đổi khả năng xem lại. Trạng thái buổi vẫn là `ended`.                                |
| **Đã hủy** (`cancelled`)      | Người đã đăng ký nhận thông báo hủy buổi.                                                               | Khi hủy một buổi đã lên lịch, quản trị viên phải nhập lý do.                                                       |

### Ví dụ minh họa

| Tình huống                                                         | Kết quả mong đợi                                                                    |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Quản trị viên tạo webinar rồi bấm **Đăng lịch**.                   | Buổi chuyển từ `draft` sang `scheduled` và xuất hiện trong tab **Sắp diễn ra**.     |
| Quản trị viên mở phòng, sau đó bấm **Dừng** khi buổi đang diễn ra. | Buổi lần lượt chuyển từ `scheduled` sang `live`, rồi sang `ended`.                  |
| Quản trị viên hủy một webinar đã lên lịch và nhập lý do.           | Buổi chuyển sang `cancelled`. Hệ thống gửi thông báo cho những học viên đã đăng ký. |
| Quản trị viên đăng bản ghi sau khi buổi kết thúc.                  | Buổi vẫn ở trạng thái `ended`. Học viên đủ điều kiện có thể xem lại.                |

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **5. Webinar → Vòng đời trạng thái**.
