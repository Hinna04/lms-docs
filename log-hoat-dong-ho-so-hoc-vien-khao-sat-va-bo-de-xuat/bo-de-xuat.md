# Bộ đề xuất

### Gợi ý học tập thông minh (cập nhật FRS 09/12/2026)

* **Số lượng & 4 mức ưu tiên:** Hệ thống gợi ý tối đa **3 khóa học** kèm lý do theo **4 mức ưu tiên**: `Lỗi giao dịch → Học dở → Muốn học → Lộ trình`. Mỗi gợi ý có nút **"Không quan tâm"** (ẩn trong **30 ngày**).
* **Đánh giá trình độ từng chương:** Dựa trên kết quả gần nhất của Quiz chương hoặc bài kiểm tra trình độ: từ **80 điểm trở lên** là *Đã vững*, **dưới 80** là *Còn yếu*, chưa làm là *Chưa biết*.
* **Xử lý khi phát hiện lỗi giao dịch ở chương đã vững:** Nếu phát hiện vấn đề từ dữ liệu giao dịch (chỉ đọc khi học viên đồng ý) ở một chương mà học viên đã học vững, hệ thống **không gợi ý học lại** mà **tạo 1 phiếu để bộ phận Chăm sóc khách hàng hỗ trợ**.
* **Ưu tiên Khóa nền:** Nếu khóa học được gợi ý có khóa nền mà học viên chưa vững, hệ thống ưu tiên **chèn khóa nền lên trước** rồi lấy tối đa **3 khóa học** hiển thị.
* **Lộ trình cá nhân:** Muốn lưu gợi ý thành lộ trình cá nhân thì bắt buộc làm bài kiểm tra trình độ trước.

### Cá nhân hóa theo F15 v1.0 (trước đây)

Theo chủ đề, dùng sở thích từ khảo sát để đề xuất Course/Path. Theo cấp độ, dùng bài kiểm tra kiến thức và kỳ vọng để đề xuất Path. Bảng trọng số bên dưới mô tả bộ đề xuất trên bản demo.

### Mục đích

Đề xuất khóa học và webinar phù hợp trên trang chủ học viên dựa trên hồ sơ, hoạt động học và điều kiện tham gia. Hệ thống thực hiện theo ba bước **lọc nội dung đủ điều kiện → chấm điểm → chọn nội dung hiển thị**.

### Bước 1. Lọc nội dung đủ điều kiện

| Nội dung     | Điều kiện để được đưa vào danh sách chấm điểm                                                     |
| ------------ | ------------------------------------------------------------------------------------------------- |
| **Khóa học** | Khóa đã xuất bản, học viên chưa có khóa và đạt cấp độ XP tối thiểu để ghi danh.                   |
| **Webinar**  | Buổi đang ở trạng thái `scheduled`, chưa diễn ra, còn chỗ, học viên đủ cấp độ XP và chưa đăng ký. |

**Ví dụ minh họa.** Một webinar đúng chủ đề học viên quan tâm nhưng đã hết chỗ. Hệ thống loại buổi này ngay ở bước lọc.

### Bước 2. Chấm điểm theo trọng số

Hệ thống mặc định dùng `level` làm thuộc tính mức độ và `topics` làm thuộc tính nhóm hàng quan tâm. Quản trị viên có thể chọn thuộc tính khác trong cấu hình bộ đề xuất.

| Tiêu chí                        | Trọng số mặc định trong demo | Cách tính                                                                                                                                                         |
| ------------------------------- | ---------------------------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mức độ phù hợp**              |                           30 | Đúng mức nhận 100% trọng số, cao hơn một bậc nhận 60%, thấp hơn một bậc nhận 30%, các trường hợp còn lại nhận 0%. Nếu hồ sơ chưa có mức độ, khóa Cơ bản nhận 40%. |
| **Nhóm hàng quan tâm**          |                           25 | Cộng điểm khi trùng với nhóm hàng quan tâm tổng hợp từ các nguồn hồ sơ.                                                                                           |
| **Chủ đề còn yếu**              |                           15 | Cộng điểm khi thẻ của khóa trùng với chủ đề học viên còn yếu.                                                                                                     |
| **Khóa kế tiếp**                |                           20 | Nối tiếp khóa đã hoàn thành nhận 100% trọng số. Nối tiếp khóa đang học nhận 50%.                                                                                  |
| **Liên quan đến khóa đang học** |                           15 | Cộng điểm nếu cùng danh mục hoặc là webinar bổ trợ cho khóa đang học.                                                                                             |
| **Webinar sắp diễn ra**         |                           20 | Điểm giảm dần theo thời gian chờ trong 7 ngày tới.                                                                                                                |
| **Đã chọn Không quan tâm**      |                          −40 | Trừ 40 điểm cho nội dung học viên đã bỏ qua.                                                                                                                      |

**Ví dụ theo cấu hình demo.** Một khóa học đủ điều kiện, đúng mức độ và trùng nhóm hàng quan tâm của học viên. Nếu chỉ hai tiêu chí này khớp, khóa được **30 + 25 = 55 điểm**.

### Bước 3. Chọn nội dung hiển thị

Hệ thống xếp nội dung theo điểm và hiển thị tối đa **4 khóa học** và **2 webinar** có điểm lớn hơn 0. Học viên chưa có tín hiệu hồ sơ hoặc hành vi chỉ nhận đề xuất khóa nền tảng và thấy lời nhắc làm khảo sát.

Hệ thống ghi nhật ký khi đề xuất được **hiển thị**, **bấm** hoặc **ẩn**. Lượt hiển thị chỉ được tính **một lần cho mỗi học viên, mỗi nội dung, mỗi ngày**.

**Ví dụ minh họa.** Một học viên mở trang chủ hai lần trong ngày và cùng một khóa học xuất hiện ở cả hai lần. Hệ thống chỉ tính một lượt hiển thị cho cặp học viên và khóa học đó trong ngày.

### Quản trị bộ đề xuất

Tài khoản có quyền `reco` có thể mở màn hình **Bộ đề xuất** để:

* Chỉnh trọng số và chọn thuộc tính hồ sơ dùng khi chấm điểm.
* Bật hoặc tắt nguồn dữ liệu hành vi và giao dịch.
* Chọn một học viên để xem thử điểm theo từng tiêu chí.
* Theo dõi tỷ lệ bấm theo khóa học và webinar.

Cấu hình có hiệu lực sau khi bấm **Lưu**. Hệ thống ghi thao tác vào nhật ký quản trị.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **10.4 Bộ đề xuất**. Đối chiếu mục **10.1 Log hoạt động** về cách xác định chủ đề còn yếu và mục **10.2 Hồ sơ học viên** về nguồn dữ liệu hồ sơ.
