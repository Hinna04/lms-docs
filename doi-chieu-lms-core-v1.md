# Đối chiếu LMS Core & Gamification v1.0

Nguồn đối chiếu là **DDP LMS Unified Docs v1.0**, 10 trang. Dùng v1.0 để nghiệm thu F01–F17 trong phạm vi LMS Core & Gamification. Các trang demo tiếp tục mô tả hành vi hiện có, phục vụ đối chiếu trước khi triển khai.

| Chủ đề | Tài liệu hiện có | Điểm mới hoặc khác theo PDF |
| --- | --- | --- |
| Nội dung và metadata | Cấu trúc ba cấp và ba mức lộ trình được mô tả sơ lược. Demo lưu khóa theo danh sách `items`. | F01–F03, F14 yêu cầu 34 trường đúng tên/thứ tự, Shared Lesson Library, bốn Path gồm Personalized và công nhận kết quả dùng chung. Article là nguồn gốc và đọc tự chọn. Resources ở Chapter. |
| Difficulty | Demo có cấp khóa và cấp XP của học viên. | F04 dùng 1/2/3 ở Lesson, làm tròn từ Lesson lên Chapter rồi từ Chapter lên Module. Cấp XP và Level Point 1,0/1,5/2,5 phục vụ mục đích riêng. |
| Duration | Demo lưu thời lượng video, thời gian bài kiểm tra và số phút học từ nhật ký. | F05 tính Estimated có buffer và làm tròn theo cấp. Actual Speed lấy thời gian liên tục trong Chapter, cộng các Chapter lên Module. Article, Resources, Live Sessions, Trading Challenges nằm ngoài Estimated. |
| Video và tiến độ | Trình học demo mô tả video bắt buộc theo ngưỡng xem đủ của bài. | F06, F08–F09 yêu cầu xem hết được ghi nhận tự động và kết hợp Best Quiz ≥ 80. Module tính trực tiếp theo tổng Lesson. Article và tài liệu bổ trợ không chặn hoàn thành. |
| Quiz | Demo có năm loại câu, điểm đạt cấu hình, giới hạn lượt, cooldown, bài chặn/cuối khóa và cách hiện đáp án tùy cấu hình. | F07 có bảy loại, 5/10/15 câu mặc định, đồng trọng số, multi đúng toàn bộ, đạt từ 80, làm lại và thời gian không giới hạn, hiện đáp án và giải thích sau nộp. First Attempt bất biến, Best để đạt. Chapter không có Quiz riêng. |
| Points và XP | Demo có quy tắc sự kiện, khoản XP cố định, năm ngưỡng cấp XP và thưởng ngoài học tập. | F10 tính Base theo Estimated và độ khó, thưởng theo tốc độ/hạng, chỉ ghi delta, không hồi tố. Live Sessions, Trading Challenges và Resources không cộng Points học tập. PDF chưa thiết lập quy đổi sang XP hoặc ngưỡng mở khóa theo Points. |
| Xếp hạng | Site hiện có bảng tuần/tháng/toàn thời gian. | F11 chốt tháng dương lịch theo từng Chapter/Module, Chapter dùng First Attempt trung bình, Module dùng Points trước thưởng hạng đang xét. Top 50 và thưởng tương ứng theo cấp. |
| Chứng nhận/huy hiệu và hồ sơ | Demo cấp chứng nhận khóa có mã công khai, hồ sơ có XP, chuỗi và huy hiệu. | F12–F14, F16 cấp chứng nhận tự động ở Module/Path đạt 100%, đủ chín trường với ID/QR, bốn huy hiệu Module phân hạng và một loại Path. Hồ sơ tổng hợp từ các engine. |
| Quản trị và cá nhân hóa | Demo có quản lý phiên bản, kho câu hỏi, ngoại lệ và bộ đề xuất có trọng số. | F15 đề xuất theo chủ đề hoặc cấp, đầu ra dùng Lesson ID gốc. F17 yêu cầu duyệt xuất bản, rà soát học liệu phụ thuộc, giám sát chốt tháng, audit thu hồi Cert/Badge và không mặc định sửa tay Points/Quiz. |

### Điểm cần xác nhận với Product/BA

- PDF đánh dấu các quyết định D01–D21 trong bảng FRS. Bản PDF không diễn giải đầy đủ từng quyết định. Cần chốt chuyển đổi ID, tiến độ và dữ liệu First Attempt từ demo, ánh xạ Points–XP và tương thích các luồng ghi danh, cấp ngoại lệ, webinar.
  - **D01–D21 & dữ liệu cũ:** Chi tiết các quyết định `D01–D21`, nhất là `D19`, ra sao? Dữ liệu demo sẽ reset hay migrate, và xử lý ID, tiến độ, First Attempt thế nào?
- Phân biệt tiêu chí **xem hết** với cách đo kỹ thuật. PDF không quy định dung sai heartbeat, phân đoạn được xem, xử lý phát lại/offline hoặc khôi phục phiên. Không dùng ngưỡng demo làm tiêu chí xem hết.
  - **Đo “xem hết” video:** Tiêu chí nào thay ngưỡng demo, gồm ngưỡng thời lượng, nhịp heartbeat và cách xử lý tua, bỏ đoạn, xem offline hoặc phát lại?
- Cần chốt thời điểm bắt đầu Chapter, tiến độ mẫu số 0, múi giờ chốt, tie-break Module và thứ tự chốt khi thưởng Chapter làm thay đổi Base Module.
  - **Points & XP:** Có quy đổi Points sang XP hoặc dùng Points làm mốc mở khóa không? Chốt theo thứ tự nào khi thưởng Chapter làm đổi Base Module?
  - **Chốt tháng & đồng hạng:** Kỳ tháng dương lịch chốt theo múi giờ và thời điểm nào? Khi Module có đồng điểm (`tie`), thứ hạng được xác định ra sao?
- PDF dùng ký hiệu `Q_C` cho điểm xếp hạng ở trang 5 và cờ thưởng ở trang 6. Công thức trong GitBook dùng `R_C` cho cờ thưởng để tránh nhầm.
- Ví dụ đặt tên file PDF có mẫu đầy đủ và ví dụ rút gọn thiếu ShortName. Màn hiển thị Module Textbook còn chờ UI/UX. Logic chọn bài cá nhân hóa chờ D19.
  - **UI & tên file:** Khi nào có thiết kế UI/UX cho màn Module Textbook? Tên file phải theo mẫu đầy đủ hay có thể rút gọn, bỏ `ShortName`?

### Kiểm thử liên chức năng

| Kịch bản | Kết quả đối chiếu |
| --- | --- |
| UAT-01 | Video đề xuất 240 giây, 5 Single Choice, Beginner. Xem hết và Quiz đúng 4/5, Article chưa đọc. Lesson hoàn thành, cộng đúng 468 Points một lần và tăng một mốc ở cả hai cấp. |
| UAT-02 | Lần đầu Quiz 60, lần sau 100. First = 60, Best = 100. Chỉ hoàn thành khi Video cũng đạt và làm lại không cộng Base lần hai. |
| UAT-03 | Bốn Lesson có First 100/80/60/100 và đều hoàn thành. Điểm hạng Chapter = 85. Chốt Top 50 cuối tháng, kể cả khi tất cả Best = 100. |
| UAT-04 | Module đạt 100% giữa tháng. Certificate và Completion Badge cấp ngay, Points không đổi bởi việc cấp, Top Performer xét sau chốt. |

Đối chiếu thêm mốc Difficulty 1,5/2,5, Speed 799/800 trên 1.000 giây, Mastery 89,99/90, tiến độ Module 4/5, xử lý lặp và Lesson dùng chung giữa Module và Path.
