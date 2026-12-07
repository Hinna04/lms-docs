# Học bài và làm bài kiểm tra

### Mục đích

Cho phép học viên theo dõi khóa đang học, xem bài giảng, sử dụng tài liệu kèm theo và làm bài kiểm tra theo cấu hình của khóa.

### Tiếp tục học từ trang chủ

Học viên cần đăng nhập để mở **Trang chủ học viên**. Trang hiển thị các khóa đang học, nội dung được đề xuất, webinar sắp diễn ra, điểm XP và chuỗi ngày học.

### Hoàn thành Lesson theo v1.0

Mỗi Lesson gồm Article đọc tự chọn, một Video bắt buộc và một Quiz bắt buộc. Trình học hiển thị Video, Difficulty, Duration, Key Takeaways trích từ Article, liên kết Article và Quiz. Hệ thống tự ghi nhận Video Completed sau khi xem hết. Tua tới cuối hoặc dừng sớm chưa đủ điều kiện và không có nút xác nhận thủ công.

`Lesson Completed = Video Completed AND Best Score ≥ 80`. Khi lần đầu đạt cả hai, hệ thống cộng Base Points một lần và tăng một mốc tiến độ Chapter/Module. Ví dụ Quiz 100 và Video chưa xong thì Lesson vẫn đang học. Video đã xong và Best Score đúng 80 thì hoàn thành dù Article chưa đọc.

### Quiz theo v1.0

Một Quiz mỗi Lesson, mặc định Beginner / Intermediate / Advanced có 5 / 10 / 15 câu và có thể chỉnh số câu. Điều kiện đạt là `100 × số câu đúng / tổng số câu ≥ 80`. Mọi câu đồng trọng số, đúng 1 điểm, sai hoặc bỏ trống 0 điểm. Multiple Answers chỉ đúng khi chọn đủ và chính xác toàn bộ đáp án. Với 7 câu cần đúng ít nhất 6 câu.

| Loại câu hỏi | Cấp hỗ trợ | Thời gian cơ sở |
| --- | --- | --- |
| True / False | B, I, A | 15 giây |
| Single Choice | B, I, A | 30 giây |
| Multiple Answers | B, I, A | 45 giây |
| Matching / Ordering | B, I, A | 60 giây |
| Calculation | B, I, A | 90 giây |
| Scenario Analysis | I, A | 120 giây |
| Complex Case Study | A | Xác định thủ công |

Thời gian Quiz ước tính áp dụng buffer 20% theo [quy chuẩn thời lượng](../cau-truc-noi-dung-hoc.md). Phân bổ Bloom tham chiếu theo cấp B (Nhận biết 60%, Hiểu 40%), I (Nhận biết 20%, Hiểu 40%, Vận dụng 30%, Phân tích 10%), A (Hiểu 20%, Vận dụng 40%, Phân tích/Đánh giá 40%). Lượt làm và thời gian làm không giới hạn. Xáo trộn câu hỏi và đáp án khi phù hợp, hiện đáp án kèm giải thích sau nộp. Quiz thuộc Lesson, Chapter tổng hợp điểm để xếp hạng.

First Attempt Score bất biến từ lần nộp đầu, Best Score là điểm cao nhất. Ví dụ lần đầu 60, lần sau 100 thì First = 60 và Best = 100. Xem [cách xếp hạng](../gamification-va-quy-tac-thuong/points-va-xep-hang-thang.md).

### Trình học và cấu hình bài kiểm tra trên demo

Trong **Trình học**, học viên chọn bài từ danh sách ở ngăn bên. Khi xem video, học viên có thể đổi tốc độ phát, bật phụ đề, đánh dấu thời điểm và ghi chú. Học viên cũng có thể mở tài liệu đính kèm và gửi câu hỏi dưới bài học. Câu hỏi hiển thị sau khi được duyệt.

Với **video bắt buộc**, hệ thống chỉ ghi nhận hoàn thành khi học viên đã xem đủ theo quy định của bài.

| Tình huống minh họa                              | Kết quả mong đợi                                                  |
| ------------------------------------------------ | ----------------------------------------------------------------- |
| Học viên rời bài khi chưa xem đủ video bắt buộc. | Bài chưa được ghi nhận hoàn thành.                                |
| Học viên gửi câu hỏi dưới bài học.               | Câu hỏi chờ duyệt. Sau khi được duyệt, câu hỏi hiển thị dưới bài. |

### Làm bài kiểm tra trên demo

Hệ thống lấy câu hỏi từ ngân hàng theo **thẻ chủ đề** và **số lượng câu** đã cấu hình. Mỗi bài kiểm tra có thể được thiết lập các thông số sau:

| Thiết lập                      | Ý nghĩa                                                 |
| ------------------------------ | ------------------------------------------------------- |
| **Điểm đạt tối thiểu**         | Dùng để xác định kết quả đạt hoặc chưa đạt.             |
| **Số lần làm tối đa**          | Giới hạn số lượt làm bài.                               |
| **Thời gian chờ giữa hai lần** | Xác định khi nào học viên có thể làm lại nếu còn lượt.  |
| **Thời điểm hiện đáp án**      | Hiển thị đáp án ngay hoặc sau, tùy cấu hình.            |
| **Bài kiểm tra cuối khóa**     | Đánh dấu bài kiểm tra ở cuối khóa học.                  |
| **Bài kiểm tra chặn**          | Bài tiếp theo chỉ mở khi học viên đạt bài kiểm tra này. |

**Ví dụ minh họa.** Một bài kiểm tra được cấu hình là **bài chặn**, với điểm đạt tối thiểu giả định là **80/100**.

| Kết quả bài làm | Hành vi mong đợi                                  |
| --------------- | ------------------------------------------------- |
| **79/100**      | Bài kiểm tra chưa đạt. Bài tiếp theo vẫn bị khóa. |
| **80/100**      | Bài kiểm tra đạt. Bài tiếp theo được mở.          |

### Tài liệu nguồn

**DDP LMS Unified Docs v1.0**, quy chuẩn 06–08, F06–F09, UAT-01–03, trang 4–5, 7–9.

**Đặc tả chức năng LMS Đông Đô.docx**, mục **3. Chức năng site học viên**, các dòng **Trang chủ học viên**, **Trình học** và **Bài kiểm tra**.
