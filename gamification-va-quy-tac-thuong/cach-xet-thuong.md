# Cách xét thưởng

### Xét Points v1.0

Hoàn thành Lesson hợp lệ kích hoạt Base Points. Thưởng tốc độ xét thời lượng và thưởng xếp hạng xét sau kỳ chốt tháng theo [công thức Points](points-va-xep-hang-thang.md). Webinar và khảo sát thuộc quy tắc XP hiện có, nằm ngoài phép tính Points học tập v1.0.

### Mục đích

Mô tả cách LMS dùng sự kiện học tập để kiểm tra điều kiện, xác định học viên đủ tiêu chí và tạo khoản thưởng theo quy tắc đã cấu hình.

### Sự kiện kích hoạt

| Sự kiện            | Khi phát sinh                           | Dữ liệu có thể dùng để xét thưởng                                                           |
| ------------------ | --------------------------------------- | ------------------------------------------------------------------------------------------- |
| `course.completed` | Học viên hoàn thành khóa học.           | Điểm, số ngày, mã khóa học, số khóa đã hoàn thành trong danh mục và nhóm học viên.          |
| `quiz.submitted`   | Học viên nộp bài kiểm tra.              | Điểm, số lần làm và nhóm học viên.                                                          |
| `webinar.attended` | Học viên được ghi nhận tham dự webinar. | Tổng số buổi đã tham dự, tỷ lệ tham dự, hình thức trực tiếp hoặc xem lại và nhóm học viên.  |
| `streak.reached`   | Học viên đạt chuỗi ngày học liên tiếp.  | Số ngày liên tiếp và nhóm học viên.                                                         |
| `survey.submitted` | Học viên nộp khảo sát.                  | Số câu đã trả lời, mức độ, số năm kinh nghiệm, mức tự tin khi đọc biểu đồ và nhóm học viên. |

### Luồng xét thưởng

1. Khi nhận sự kiện, hệ thống tìm các quy tắc **đang bật** có sự kiện kích hoạt tương ứng.
2. Với từng quy tắc, hệ thống kiểm tra **thời gian hiệu lực**, **nhóm học viên được nhận** và **số suất còn lại** nếu có cấu hình.
3. Hệ thống đối chiếu dữ liệu sự kiện với các điều kiện của quy tắc. Với `AND`, tất cả điều kiện phải thỏa. Với `OR`, chỉ cần ít nhất một điều kiện thỏa.
4. Nếu đủ điều kiện và vượt qua kiểm tra chống cấp trùng, hệ thống tạo khoản thưởng. Khoản thưởng được cấp ngay hoặc chuyển sang chờ duyệt tùy chế độ của quy tắc.

### Ví dụ theo cấu hình demo

Quy tắc `r5` xét sự kiện `webinar.attended` và yêu cầu hình thức tham dự là **trực tiếp** (`mode = live`). Phần thưởng mẫu là **50 XP mỗi buổi**.

| Tình huống                                                                          | Kết quả xét theo quy tắc `r5`                                                                                                      |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Học viên đạt ngưỡng tham dự trực tiếp. Sự kiện `webinar.attended` có `mode = live`. | Điều kiện về hình thức tham dự thỏa. Hệ thống tạo khoản thưởng 50 XP nếu các giới hạn của quy tắc và kiểm tra chống trùng đều đạt. |
| Học viên đạt ngưỡng qua bản ghi. Sự kiện `webinar.attended` có `mode = replay`.     | Điều kiện `mode = live` không thỏa nên hệ thống không tạo khoản thưởng theo `r5`.                                                  |
| Học viên có mặt trực tiếp nhưng dưới ngưỡng tham dự và được ghi nhận `partial`.     | Hệ thống chưa phát `webinar.attended` cho lượt này, nên quy tắc `r5` chưa được kích hoạt.                                          |

**Cần xác nhận.** Mức **50 XP mỗi buổi trực tiếp** là cấu hình demo. Bộ phận nghiệp vụ cần xác nhận mức thưởng áp dụng cho bản triển khai chính thức.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **6. Gamification và rule engine**. Đối chiếu thêm mục **5. Webinar** về sự kiện tham dự, mục **9** về mức thưởng cần xác nhận và mục **10.3 Công cụ khảo sát** về sự kiện `survey.submitted`.
