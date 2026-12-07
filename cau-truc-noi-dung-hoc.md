# Cấu trúc nội dung học

### Cách tổ chức nội dung

LMS Đông Đô tổ chức nội dung theo **chủ đề** và **lộ trình**. Cả hai tham chiếu cùng Lesson ID trong thư viện dùng chung. Bốn lộ trình gồm **Beginner**, **Intermediate**, **Advanced** và **Personalized**. Lesson đã hoàn thành ở Module được công nhận khi xét hoàn thành lộ trình.

### Khám phá theo chủ đề

Nội dung trong thư viện được tổ chức theo cấu trúc **Module → Chapter → Lesson**.

### 34 trường metadata theo thứ tự hiển thị

| # | Module | Chapter | Lesson |
| --- | --- | --- | --- |
| 1 | Name | Name | Name |
| 2 | ID | ID | ID |
| 3 | Overview | Overview | Overview |
| 4 | Expected outcomes | Expected outcomes | Module |
| 5 | Numbers of Chapters | Prerequisites | Chapter |
| 6 | Difficulty | Difficulty | Difficulty |
| 7 | Duration | Number of lessons | Learning outcomes |
| 8 | Certificate / Badge | Duration | Prerequisites |
| 9 | Points gain | Points gain | Duration |
| 10 | Progress tracking bar | Progress tracking bar | Keywords |
| 11 | — | Resources | Article |
| 12 | — | — | Video |
| 13 | — | — | Quiz |

Tên trường bằng tiếng Anh, giá trị nội dung bằng tiếng Việt. Mã theo mẫu `M1`, `M1C1`, `M1C1L1`. Số Chapter/Lesson, độ khó cấp cha, Duration, Points, Progress và Cert/Badge do hệ thống tính. Lesson có đúng 13 trường hiển thị, Points Lesson và điểm Quiz được lưu cho bộ tính nội bộ.

### Độ khó, thời lượng và tiến độ

- **Difficulty:** Lesson được phân loại thủ công B/I/A = 1/2/3. Chapter làm tròn trung bình độ khó Lesson. Module làm tròn trung bình độ khó Chapter đã tính, mỗi Chapter có trọng số bằng nhau. Mốc 1,5 lên Intermediate, 2,5 lên Advanced. Chapter/Module rỗng có Difficulty `NULL`. Cần xác nhận cách xử lý Module chứa cả Chapter rỗng lẫn Chapter đã phân loại.
- **Estimated Duration:** Tính bằng giây nguyên, hiển thị giờ và phút. `Video = ROUND(thời lượng Video đề xuất × 1,20)`, `Quiz = ROUND(tổng thời gian cơ sở của câu hỏi × 1,20)`, `Lesson = Video + Quiz`, `Chapter = ROUND(1,10 × tổng Lesson)`, `Module = ROUND(1,05 × tổng Chapter)`. Buffer lũy kế trước sai số làm tròn là 20%, 32% và 38,6%. Ví dụ Video 240 giây và 5 Single Choice cho Lesson 468 giây. Hai Lesson như vậy cho Chapter 1.030 giây. Hai Chapter như vậy cho Module 2.163 giây.
- **Actual Duration:** Chapter lấy thời điểm hoàn thành trừ thời điểm bắt đầu, gồm thời gian nghỉ và thoát LMS. Module cộng Actual của từng Chapter, bỏ khoảng nghỉ giữa các Chapter. Actual theo quy chuẩn này phục vụ Speed Bonus ở Chapter/Module.
- **Progress:** 100 × số Lesson hoàn thành / tổng Lesson ở cấp tương ứng. Mọi Lesson có trọng số bằng nhau. Ví dụ hai Chapter đạt 1/2 và 3/3 cho Module 4/5 = 80%. Thanh tiến độ có số mốc bằng tổng Lesson và khởi tạo ở 0%.
- **Phạm vi tính:** Article là học liệu đọc tự chọn. Article, Resources, Live Sessions và Trading Challenges nằm ngoài Estimated Duration. Resources, Live Sessions và Trading Challenges nằm ngoài Points Gain và Progress Tracking.

### Quy chuẩn sản xuất học liệu

- **Article:** Nguồn kiến thức gốc của Lesson, tổng hợp lên Chapter Article/PDF Book và Module Textbook. Cấu trúc linh hoạt gồm tiêu đề, giới thiệu, kiến thức cốt lõi, ví dụ thực tế, lưu ý, 3–7 Key Takeaways và tài liệu tham chiếu. Key Takeaways trích từ Article để hiện dưới Video. Độ dài tham chiếu B/I/A là 600–1.000 / 1.000–1.800 / 1.500–2.500 từ. Dữ liệu thực tế ghi nguồn và thời điểm, nội dung phân loại Evergreen / Periodically Updated / Time-sensitive. Sửa Article cần rà soát Video, Quiz, Key Takeaways và tái tổng hợp học liệu cấp trên.
- **Video:** MP4, H.264, 1920×1080, 16:9, 25 hoặc 30 FPS. Audio AAC 48 kHz, mục tiêu −16 LUFS, True Peak ≤ −1 dBTP. Phụ đề tiếng Việt SRT hoặc WebVTT, thumbnail tối thiểu 1280×720. Lưu bản master và bản phân phối. Thời lượng định hướng B/I/A lần lượt 3–5 / 5–10 / 8–15 phút.
- **Resources:** Gắn với Chapter, vị trí UI cho Module Textbook còn chờ chốt. Bảy nhóm gồm giáo trình/sách chương, mô hình/máy tính, dữ liệu, bài tập, mẫu/checklist, nghiên cứu tình huống và tài liệu tham khảo. PDF sách dùng A4 dọc, lớp văn bản và mục lục liên kết. Dataset có từ điển dữ liệu, đơn vị, nguồn và quyền sử dụng. Mẫu tên `DDP_[ContentID]_[ResourceType]_[ShortName]_[Version].[Ext]`, ví dụ `DDP_M1_Textbook_v1.0.pdf` theo ví dụ rút gọn của PDF. Bản sửa nhỏ tăng phiên bản phụ, thay đổi lớn tăng phiên bản chính. Học viên nhận bản mới nhất đã duyệt. Khi đổi nội dung nguồn, cập nhật Lesson Article trước khi tái tổng hợp.

### Ví dụ trong danh mục bài học

* **Module** — Tổng quan thị trường hàng hóa phái sinh
* **Chapter** — Nhập môn thị trường hàng hóa
* **Lesson** — Hàng hóa và thị trường hàng hóa là gì?
* **Độ khó** — Beginner

### Nguồn

**DDP LMS Unified Docs v1.0**, quy chuẩn 01–04, 06–07, F01–F05, F09, F14–F15 và quy chuẩn sản xuất, trang 2–5, 7–10.

[Google Sheet](https://docs.google.com/spreadsheets/d/1iPpj3LEXQhL5Rk7p73oEVvrH5ZWYUArfqr2Rjfpk3WA/edit?gid=0#gid=0) **Hệ thống Content của LMS**, tab **Định hướng hệ thống** và **Course System**.
