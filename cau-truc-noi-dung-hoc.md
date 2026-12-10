# Cấu trúc nội dung học

### Cách tổ chức nội dung

LMS Đông Đô tổ chức nội dung theo **chủ đề** và **lộ trình**.

* **Lộ trình học tập (cập nhật FRS 09/12/2026):** Lộ trình chuẩn gồm các **Khóa học** xếp theo thứ tự (thay cho danh sách bài học lẻ). Học viên có thể theo nhiều lộ trình cùng lúc — hoàn thành 1 khóa học được tính cho tất cả các lộ trình có chứa khóa đó. Muốn lưu gợi ý thành **lộ trình cá nhân** thì bắt buộc làm bài kiểm tra trình độ trước; lộ trình cá nhân không cấp chứng nhận hay huy hiệu riêng (chỉ cấp theo từng khóa học).

### Khám phá theo chủ đề

Nội dung trong thư viện được tổ chức theo cấu trúc **Khóa học / Module → Chương (Chapter) → Bài học (Lesson)**. Khóa học có thể gắn **Khóa nền** ở cấp Khóa học (tối đa 2 khóa, chỉ mang tính gợi ý, không chặn vào học) và **Điểm yêu cầu** tối thiểu để mở khóa.

### Metadata và học liệu (cập nhật FRS 09/12/2026)

* **Metadata chính thức:** Chuẩn hóa còn **31 thông tin chính thức** (bỏ bài viết riêng ở bài học, bỏ khóa nền ở cấp bài học/chương, bổ sung phần Tài liệu và Quiz vào trang Chương).
* **Bài đọc & Tài liệu PDF:** Bỏ bài viết (`Article`) riêng ở từng bài học (chỉ giữ phần tóm tắt ý chính). Mỗi khóa học có **1 file PDF dùng chung** cho cả khóa (đọc tự chọn, không bắt buộc).
* **Vị trí Quiz:** Chuyển Quiz từ cấp Bài học lên **cấp Chương (Chapter)**. Mỗi chương có 1 bài Quiz bắt buộc; ngân hàng câu hỏi ít nhất gấp đôi số câu ra đề.

### Độ khó, thời lượng và tiến độ (cập nhật FRS 09/12/2026)

* **Difficulty:** Lesson được phân loại thủ công Beginner / Intermediate / Advanced (1 / 2 / 3), tổng hợp lên Chapter và Khóa học/Module.
* **Estimated Duration:** **Bỏ hoàn toàn thời gian dự phòng (buffer)** ở Video, Quiz, Chương và Khóa học. Thời lượng bài học = **độ dài thật của Video**; thời lượng chương = **tổng thời lượng bài học + thời lượng Quiz của chương**.
* **Actual Duration:** **Bỏ nút "Bắt đầu chương"**. Thời gian học thực tế được **tự động tính** từ lúc học viên mở bài học đầu tiên bất kỳ trong chương cho đến khi hoàn thành chương (tính cả lúc nghỉ).
* **Progress:** Tiến độ được đếm theo bước: **mỗi bài học = 1 bước**, **mỗi Quiz chương = 1 bước**. Bài học xong khi xem hết Video **95%**; chương xong khi xong hết bài học và đạt Quiz chương từ **80 điểm** trở lên. Mở chương tuần tự (xong chương trước mới mở chương sau).
* **Phạm vi tính:** File PDF dùng chung của khóa là học liệu đọc tự chọn, không chặn hoàn thành. Live Sessions và Trading Challenges nằm ngoài Points Gain và Progress Tracking.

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
