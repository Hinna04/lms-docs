# Points và xếp hạng tháng

### Điểm học tập (cập nhật FRS 09/12/2026)

Points ghi nhận nỗ lực hoàn thành bài học và chương theo **Estimated Duration** tính bằng giây (**không nhân thêm thời gian dự phòng**). Hệ số Level Point lần lượt là **1,0 / 1,5 / 2,5** cho Beginner / Intermediate / Advanced.

* **Điểm Quiz chương:** Đạt **Quiz chương** (từ 80 điểm thực tế trở lên) lần đầu được **cộng thêm điểm Quiz vào điểm cơ bản của chương**.
* **Thưởng tốc độ khóa học:** Nếu tổng thời gian học thực tế của các chương không vượt quá tổng thời lượng dự kiến của khóa học, hệ thống sẽ **thưởng bù** sao cho tổng thưởng tốc độ đạt **10% tổng điểm cơ bản** (trừ đi phần thưởng tốc độ đã nhận ở từng chương).
* **Hiển thị điểm trên trang khóa học:** Hiển thị rõ **2 con số**: **Điểm cơ bản của khóa** và **Điểm bạn đã nhận**. Hồ sơ cá nhân chỉ hiện **tổng điểm**, không hiện bảng lịch sử cộng điểm.
* Mất Huy hiệu (khi thu hồi) **không bị trừ điểm đã nhận**.

| Cấp | Công thức | Điều kiện thưởng |
| --- | --- | --- |
| Lesson | `P_L = ROUND(Estimated_L × K_L)` | Cộng một lần khi xem hết Video **95%**. |
| Chapter | `B_C = Σ P_L + Điểm Quiz chương`, `P_C = ROUND(B_C × (1 + 0,10 × S_C + 0,10 × R_C))` | Speed +10%, hạng tháng +10% (đạt Quiz chương ≥ 80). |
| Module / Khóa | `B_M = Σ P_C`, `P_M = ROUND(B_M × (1 + 0,05 × S_M + 0,05 × R_M))` + thưởng bù tốc độ khóa đạt tổng 10% | Speed +5% + thưởng bù tốc độ khóa nếu tổng Actual ≤ tổng Estimated; hạng tháng +5%. |

Các cờ S và R nhận 0 hoặc 1. Sổ cái chỉ ghi **phần tăng thêm**. Quy tắc chống trùng và thay đổi Estimated Duration cần bảo toàn điểm đã nhận.

### Xếp hạng và chốt tháng

* **Chapter:** Xếp riêng từng Chapter cho học viên hoàn thành Chapter trong tháng dương lịch. Điểm xếp hạng tháng của chương dùng **điểm lần làm đầu tiên (First Attempt Score) của Quiz chương**. Xếp điểm giảm dần, rồi thời điểm hoàn thành sớm hơn, rồi Learner ID. Top 50 nhận +10% Chapter Base Points, hoặc tất cả nếu dưới 50 người đủ điều kiện. Mỗi người nhận tối đa một lần mỗi Chapter.
* **Module:** Xếp riêng từng Module theo Points trước khoản thưởng hạng Module đang xét. Top 50 nhận +5% Module Base Points và huy hiệu Top Performer. Chốt thưởng hạng cuối tháng.
- **Cần chốt trước khi nghiệm thu ranh giới:** PDF nêu tie-break cho Chapter. Với Module, cần xác nhận tie-break, múi giờ chốt tháng, thứ tự chốt Chapter/Module khi thưởng Chapter làm đổi Base Module và cách xử lý phần làm tròn hoặc delta phát sinh sau chốt.

### Ví dụ kiểm thử

- Lesson 600 giây cho 600 / 900 / 1.500 Points theo ba độ khó. Làm lại Quiz hoặc gửi lại sự kiện hoàn thành giữ nguyên khoản Base đã cấp.
- Estimated 1.000 giây, Actual 799 giây đạt Speed và 800 giây trượt Speed.
- First Attempt 100, 80, 60, 100 cho điểm Chapter 85, kể cả khi mọi Best Score đều là 100. Kiểm tra hòa điểm, ranh giới hạng 50/51 và chạy lại tác vụ chốt tháng.

**Nguồn:** DDP LMS Unified Docs v1.0, quy chuẩn 05 và 08, F10–F11, trang 5–8.
