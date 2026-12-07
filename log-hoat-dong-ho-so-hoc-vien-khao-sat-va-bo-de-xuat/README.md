# Log hoạt động, hồ sơ học viên, khảo sát và bộ đề xuất

### Tổng quan

LMS dùng dữ liệu hoạt động học và câu trả lời khảo sát để xây dựng hồ sơ học viên. Bộ đề xuất đọc hồ sơ này để chọn khóa học và webinar phù hợp.

* Quyền `surveys` dành cho **quản trị hệ thống** và **vận hành**.
* Quyền `reco` dành cho **quản trị hệ thống**.

### Log hoạt động học

| Sự kiện                                                    | Khi ghi nhận                                           | Dữ liệu chính                                                |
| ---------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| `video.heartbeat`                                          | Mỗi 15 giây xem thực tế, khi tạm dừng và khi rời trang | Mã bài, mã khóa, số giây xem thực tế, vị trí và tốc độ phát  |
| `quiz.submitted`                                           | Khi nộp bài kiểm tra                                   | Điểm, đạt hay chưa, lần làm và thời gian làm                 |
| `quiz.answer`                                              | Với từng câu khi nộp bài                               | Mã câu, đúng hoặc sai và thẻ chủ đề                          |
| `course.enrolled`                                          | Khi ghi danh                                           | Hình thức tự ghi danh, ghi danh hộ, ngoại lệ hoặc qua thưởng |
| `webinar.registered`, `webinar.joined`, `webinar.attended` | Khi đăng ký, vào phòng hoặc đạt ngưỡng tham dự         | Hình thức trực tiếp hoặc xem lại và tỷ lệ có mặt             |
| `page.view`                                                | Khi học viên chuyển trang                              | Tên trang và mã đối tượng                                    |
| `survey.submitted`                                         | Khi nộp khảo sát                                       | Phiên bản và các thuộc tính hồ sơ được cập nhật              |
| `reco.clicked`                                             | Khi bấm vào mục được đề xuất                           | Mã mục được bấm                                              |

* Log chỉ thêm bản ghi mới. `at` là thời điểm xảy ra sự kiện, `rcv` là thời điểm hệ thống nhận sự kiện.
* **Thời gian học** là tổng số giây thực tế từ các bản ghi có thời lượng.
* **Mức nắm vững theo chủ đề** bằng số câu đúng chia cho số câu đã trả lời theo từng thẻ. Chỉ tính khi có ít nhất **2 câu đã trả lời**. Kết quả dưới **70%** được đánh dấu là chủ đề còn yếu.
* Học viên xem thời gian học trong **14 ngày** tại trang **Thành tích**. Quản trị xem tab **Hoạt động học** trong **Báo cáo và phân tích** và mục **Hồ sơ học tập** trên trang từng học viên. Quyền xem mục **Hồ sơ học tập** loại trừ vai trò giảng viên.
* Demo giữ tối đa **4.000 bản ghi**. Học viên mẫu có lịch sử tạo sẵn, còn tài khoản sử dụng demo ghi thêm log khi phát sinh hoạt động.

### Hồ sơ học viên

Hệ thống quản lý giá trị thuộc tính theo từng nguồn và ưu tiên nguồn có độ tin cậy cao nhất khi đọc hồ sơ.

| Nguồn      | Độ tin cậy | Cách lấy dữ liệu                                                                             |
| ---------- | ---------: | -------------------------------------------------------------------------------------------- |
| `manual`   |       100% | CSKH nhập trực tiếp.                                                                         |
| `trading`  |        90% | Lấy từ hệ thống giao dịch khi khách hàng hiện hữu đã đồng ý và tích hợp đang bật.            |
| `behavior` |        70% | Suy ra từ mức cao nhất của khóa đã hoàn thành và nhóm hàng của khóa học hoặc webinar đã học. |
| `survey`   |        50% | Lấy từ câu trả lời khảo sát được ánh xạ vào thuộc tính hồ sơ.                                |

Khi các nguồn cho giá trị khác nhau, hệ thống gắn cờ **Lệch nguồn** để CSKH xác minh. Giá trị từ `trading` và `behavior` được tính khi đọc hồ sơ. Quản trị viên cấu hình danh mục thuộc tính tại **Khảo sát → Thuộc tính hồ sơ**. Demo có năm thuộc tính mẫu gồm `level`, `topics`, `exp_years`, `tools` và `chart_conf`.

### Khảo sát

| Nội dung                   | Quy tắc                                                                                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cấu hình câu hỏi**       | Hỗ trợ chọn một, chọn nhiều, thang điểm 1–5, nhập số và văn bản ngắn. Có thể đặt câu bắt buộc, điều kiện hiển thị dựa trên câu chọn một đứng trước và thuộc tính hồ sơ cần ghi. |
| **Ánh xạ lựa chọn**        | Có thể đặt giá trị riêng cho từng lựa chọn. Nếu để trống, hệ thống lấy chữ hiển thị.                                                                                            |
| **Trạng thái**             | Nháp, đang chạy và đã đóng. Khi mở hoặc đóng khảo sát, người thao tác nhập lý do và hệ thống ghi nhật ký.                                                                       |
| **Đối tượng và thời điểm** | Chọn theo nhóm khách hàng. Hiển thị khi vào hệ thống lần đầu, sau khi hoàn thành một khóa chỉ định hoặc lặp sau ít nhất **7 ngày**.                                             |
| **Phiên bản**              | Khi đã có lượt nộp, việc sửa câu hỏi hoặc lựa chọn tạo phiên bản mới. Câu trả lời cũ gắn với phiên bản đã nộp.                                                                  |
| **Phía học viên**          | Khảo sát xuất hiện dưới dạng banner ở trang chủ và được làm trên một trang. Nút **Để sau** ẩn khảo sát trong **3 ngày**. Khảo sát thu thập ý kiến và thông tin hồ sơ.           |
| **Khi nộp**                | Lưu lượt trả lời, cập nhật ngay thuộc tính hồ sơ từ nguồn `survey`, ghi log và phát `survey.submitted`. Quy tắc mẫu `r8` cộng **30 XP một lần**.                                |
| **Xem kết quả**            | Có ba tab **Kết quả từng câu**, **Từng người** và **Phân khúc hồ sơ**. Tab **Từng người** yêu cầu quyền xem học viên. Xuất CSV yêu cầu quyền `export` và ghi nhật ký.           |

Demo lưu cấu hình và câu hỏi theo phiên bản trong `surveys`, lưu lượt nộp hoặc bỏ qua trong `responses`. Tài liệu đề xuất bản thật lưu từng câu trả lời thành một dòng trong bảng `answers`. Nội dung khảo sát thật do bộ phận nghiệp vụ soạn.

### Bộ đề xuất

#### Lọc nội dung đủ điều kiện

| Nội dung     | Điều kiện                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| **Khóa học** | Đã xuất bản, học viên chưa có khóa và đủ cấp XP để tự ghi danh.                                         |
| **Webinar**  | Đang ở trạng thái `scheduled`, chưa diễn ra, học viên đủ cấp XP, buổi còn chỗ và học viên chưa đăng ký. |

#### Chấm điểm và hiển thị

| Tiêu chí                   | Trọng số mặc định | Cách tính                                                                                                                      |
| -------------------------- | ----------------: | ------------------------------------------------------------------------------------------------------------------------------ |
| Mức độ                     |                30 | Đúng mức nhận 100%, cao hơn một bậc nhận 60%, thấp hơn một bậc nhận 30%, còn lại 0%. Nếu chưa có mức độ, khóa Cơ bản nhận 40%. |
| Nhóm hàng                  |                25 | Trùng với nhóm hàng quan tâm tổng hợp từ các nguồn.                                                                            |
| Chủ đề còn yếu             |                15 | Thẻ của khóa trùng với chủ đề học viên còn yếu.                                                                                |
| Khóa kế tiếp               |                20 | Nối tiếp khóa đã hoàn thành nhận 100%, nối tiếp khóa đang học nhận 50%.                                                        |
| Liên quan khóa đang học    |                15 | Cùng danh mục hoặc là webinar bổ trợ khóa đang học.                                                                            |
| Webinar sắp diễn ra        |                20 | Điểm giảm dần theo thời gian chờ trong 7 ngày tới.                                                                             |
| Đã chọn **Không quan tâm** |               −40 | Trừ điểm đối với mục học viên đã bỏ qua.                                                                                       |

Hệ thống xếp theo điểm và lấy tối đa **4 khóa học và 2 webinar** có điểm lớn hơn 0. Học viên chưa có tín hiệu hồ sơ hoặc hành vi chỉ nhận đề xuất khóa nền tảng và thấy lời nhắc làm khảo sát.

Hệ thống ghi log khi đề xuất được hiển thị, được bấm hoặc bị ẩn. Lượt hiển thị được tính **một lần cho mỗi học viên, mỗi mục, mỗi ngày**. Người có quyền `reco` có thể chỉnh trọng số, chọn thuộc tính dùng để chấm điểm, bật hoặc tắt nguồn hành vi và giao dịch, xem thử điểm từng thành phần và xem tỷ lệ bấm. Cấu hình có hiệu lực sau khi bấm **Lưu** và được ghi nhật ký.

### Phạm vi chưa triển khai trong demo

* **Đề xuất** — Mô hình học máy, thử nghiệm A/B và ghim chiến dịch thủ công.
* **Khảo sát** — Gửi hoặc nhắc làm khảo sát, trả lời ẩn danh, xóa câu trả lời theo yêu cầu xóa dữ liệu và tổng hợp điểm nhiều câu để ghi vào một thuộc tính.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **10. Log hoạt động, hồ sơ học viên, khảo sát và bộ đề xuất**.
