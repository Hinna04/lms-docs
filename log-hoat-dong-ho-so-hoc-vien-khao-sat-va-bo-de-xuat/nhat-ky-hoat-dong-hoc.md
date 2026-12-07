# Nhật ký hoạt động học

### Thời gian học và Actual Duration v1.0

Chỉ số thời gian học trong nhật ký và Actual Duration xét Speed Bonus có cách tính riêng. Actual Chapter là Completion TS trừ Start TS, gồm thời gian nghỉ và thoát LMS. Actual Module là tổng Actual Chapter, bỏ khoảng nghỉ giữa các Chapter.

### Mục đích

Ghi nhận hoạt động của học viên để tính thời gian học, đánh giá mức nắm vững theo chủ đề và hiển thị dữ liệu trong báo cáo quản trị.

### Các sự kiện được ghi nhận

| Sự kiện                                                    | Khi ghi nhận                                             | Dữ liệu chính                                                                     |
| ---------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `video.heartbeat`                                          | Mỗi 15 giây xem thực tế, khi tạm dừng và khi rời trang.  | Mã bài, mã khóa, số giây xem thực tế, vị trí và tốc độ phát.                      |
| `quiz.submitted`                                           | Khi học viên nộp bài kiểm tra.                           | Điểm, kết quả đạt hoặc chưa đạt, lần làm và thời gian làm.                        |
| `quiz.answer`                                              | Với từng câu đã trả lời khi nộp bài.                     | Mã câu, kết quả đúng hoặc sai và thẻ chủ đề.                                      |
| `course.enrolled`                                          | Khi học viên được ghi danh.                              | Hình thức ghi danh gồm tự ghi danh, ghi danh hộ, cấp ngoại lệ và qua phần thưởng. |
| `webinar.registered`, `webinar.joined`, `webinar.attended` | Khi học viên đăng ký, vào phòng hoặc đạt ngưỡng tham dự. | Hình thức trực tiếp hoặc xem lại và tỷ lệ có mặt, tùy sự kiện.                    |
| `page.view`                                                | Khi học viên chuyển trang.                               | Tên trang và mã đối tượng.                                                        |
| `survey.submitted`                                         | Khi học viên nộp khảo sát.                               | Phiên bản khảo sát và các thuộc tính hồ sơ đã cập nhật.                           |
| `reco.clicked`                                             | Khi học viên bấm vào một đề xuất trên trang chủ.         | Mã mục được bấm.                                                                  |

### Quy tắc lưu nhật ký

Hệ thống chỉ thêm bản ghi mới. Mỗi bản ghi có hai mốc thời gian gồm `at` là thời điểm hoạt động xảy ra và `rcv` là thời điểm hệ thống nhận sự kiện.

Demo giữ tối đa **4.000 bản ghi**. Hồ sơ học viên mẫu có lịch sử tạo sẵn. Khi người dùng thao tác bằng tài khoản demo, hệ thống ghi thêm các hoạt động phát sinh.

### Cách tính thời gian học và mức nắm vững

| Chỉ số                       | Quy tắc                                                                                                                                                    | Ví dụ minh họa                                                                                                              |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Thời gian học**            | Cộng số giây thực tế của các bản ghi có thời lượng.                                                                                                        | Ba bản ghi video lần lượt có **15**, **15** và **8 giây** xem thực tế. Hệ thống ghi nhận tổng cộng **38 giây**.             |
| **Mức nắm vững theo chủ đề** | Lấy số câu đúng chia cho số câu đã trả lời theo từng thẻ. Chỉ tính khi đã trả lời ít nhất **2 câu**. Kết quả dưới **70%** được đánh dấu là chủ đề còn yếu. | Học viên đúng **2/3 câu** có thẻ **Quản lý ký quỹ**, tương đương khoảng **66,7%**. Hệ thống đánh dấu chủ đề này là còn yếu. |
| **Chưa đủ dữ liệu**          | Chỉ đánh giá khi đạt số câu tối thiểu.                                                                                                                     | Học viên mới trả lời **1 câu** thuộc một chủ đề. Hệ thống chưa đánh giá mức nắm vững của chủ đề đó.                         |

### Hiển thị theo vai trò

* **Học viên** xem thẻ thời gian học trong **14 ngày** tại trang **Thành tích**.
* **Quản trị** xem tab **Hoạt động học** trong **Báo cáo và phân tích** và mục **Hồ sơ học tập** trên trang chi tiết từng học viên theo quyền được cấp. Vai trò **Giảng viên** không thấy mục **Hồ sơ học tập**.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **10.1 Log hoạt động**.
