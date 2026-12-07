# Loại thưởng và cấp độ XP

### Points và XP

[Points học tập v1.0](points-va-xep-hang-thang.md) dùng Duration và hệ số độ khó Lesson, sau đó cộng delta thưởng. Cấp độ XP demo dùng mốc tổng XP. PDF chưa quy định ánh xạ Points–XP, mốc cấp XP hay cách chuyển số dư.

### Mục đích

Mô tả các loại phần thưởng trong LMS, kết quả khi phần thưởng được cấp và cách tổng điểm XP xác định cấp độ của học viên.

### Các loại phần thưởng

| Loại thưởng                       | Mã        | Kết quả khi được cấp                                                                                             |
| --------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------- |
| **Điểm kinh nghiệm**              | `xp`      | Cộng XP vào tổng điểm của học viên. Hệ thống xác định cấp độ theo tổng XP sau khi cộng.                          |
| **Huy hiệu**                      | `badge`   | Huy hiệu xuất hiện trên trang **Thành tích** của học viên.                                                       |
| **Mở khóa học**                   | `course`  | Hệ thống ghi danh trực tiếp cho học viên vào khóa được thưởng và miễn điều kiện cấp độ XP tối thiểu của khóa đó. |
| **Ưu đãi phí**                    | `voucher` | Bộ phận giao dịch hoặc CSKH thực hiện ưu đãi tương ứng ngoài LMS.                                                |
| **Quyền lợi tài khoản giao dịch** | `perk`    | Bộ phận giao dịch hoặc CSKH thực hiện quyền lợi tương ứng ngoài LMS.                                             |
| **Quà vật chất**                  | `gift`    | Bộ phận phụ trách thực hiện giao nhận quà ngoài LMS.                                                             |

**Ví dụ minh họa.** Một học viên chưa đạt cấp độ XP tối thiểu của khóa nhưng được cấp phần thưởng `course` cho khóa đó. Hệ thống ghi danh học viên qua phần thưởng. Xem thêm trang **Ghi danh khóa học** để tra cứu luồng này.

### Cấp độ theo tổng XP

| Cấp độ trong demo | Tổng XP tối thiểu |
| ----------------- | ----------------: |
| **Tân binh**      |              0 XP |
| **Học viên**      |            200 XP |
| **Nhà phân tích** |            600 XP |
| **Chuyên gia**    |          1.200 XP |
| **Bậc thầy**      |          2.500 XP |

Hệ thống áp dụng cấp độ cao nhất có mốc XP mà học viên đã đạt. Học viên có thể xem tổng XP và cấp độ hiện tại tại trang **Thành tích**.

**Ví dụ theo cấu hình demo.** Học viên đang có **550 XP** và được cấp **50 XP**. Tổng điểm tăng lên **600 XP**, nên cấp độ chuyển từ **Học viên** lên **Nhà phân tích**.

**Cần xác nhận.** Các mốc trên là cấu hình demo. Bộ phận nghiệp vụ cần chốt mốc XP chính thức và cấp độ khởi điểm cho khách hàng cũ và nhân viên.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **6. Gamification và rule engine → Loại thưởng và trạng thái**. Đối chiếu mục **3** về ghi danh qua phần thưởng và mục **9** về các mốc XP cần xác nhận.
