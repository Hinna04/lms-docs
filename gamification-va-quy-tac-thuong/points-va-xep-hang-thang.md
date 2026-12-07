# Points và xếp hạng tháng

### Điểm học tập

Points ghi nhận nỗ lực hoàn thành Lesson theo **Estimated Duration** tính bằng giây. Hệ số Level Point lần lượt là **1,0 / 1,5 / 2,5** cho Beginner / Intermediate / Advanced. Best Score quyết định đạt Quiz, First Attempt Score dùng để xếp hạng Chapter và xét Knowledge Mastery. Với cùng Lesson, Best Score 80 và 100 cho cùng mức Base Points.

| Cấp | Công thức | Điều kiện thưởng |
| --- | --- | --- |
| Lesson | `P_L = ROUND(Estimated_L × K_L)` | Cộng một lần khi xem hết Video và Best Score ≥ 80. |
| Chapter | `B_C = Σ P_L`, `P_C = ROUND(B_C × (1 + 0,10 × S_C + 0,10 × R_C))` | Speed +10%, hạng tháng +10%. |
| Module | `B_M = Σ P_C`, `P_M = ROUND(B_M × (1 + 0,05 × S_M + 0,05 × R_M))` | Speed +5%, hạng tháng +5%. Base gồm thưởng Chapter. |

Các cờ S và R nhận 0 hoặc 1. Từng khoản thưởng tính trên cùng Base ở cấp tương ứng. Làm tròn số nguyên gần nhất tại mỗi cấp. Speed chỉ xét khi hoàn thành hợp lệ và `Actual < 0,80 × Estimated`. Cách tính thời gian xem tại [Cấu trúc nội dung học](../cau-truc-noi-dung-hoc.md).

Sổ cái chỉ ghi **phần tăng thêm**. Với tổng Lesson 1.000 Points, Chapter nhận cả hai thưởng thành 1.200 và Module nhận cả hai thưởng thành 1.320, sổ cái ghi thêm 200 rồi 120. Mức 132% minh họa trường hợp mọi Chapter và Module đều đủ thưởng. Quy tắc chống trùng và thay đổi Estimated Duration cần bảo toàn điểm đã nhận.

### Xếp hạng và chốt tháng

- **Chapter:** Xếp riêng từng Chapter cho học viên hoàn thành Chapter trong tháng dương lịch. Điểm xếp hạng là trung bình cộng **First Attempt Score** của mọi Lesson trong Chapter. Xếp điểm giảm dần, rồi thời điểm hoàn thành sớm hơn, rồi Learner ID. Top 50 nhận +10% Chapter Base Points, hoặc tất cả nếu dưới 50 người đủ điều kiện. Mỗi người nhận tối đa một lần mỗi Chapter.
- **Module:** Xếp riêng từng Module theo Points trước khoản thưởng hạng Module đang xét. Top 50 nhận +5% Module Base Points và huy hiệu Top Performer. Chốt thưởng hạng cuối tháng.
- **Cần chốt trước khi nghiệm thu ranh giới:** PDF nêu tie-break cho Chapter. Với Module, cần xác nhận tie-break, múi giờ chốt tháng, thứ tự chốt Chapter/Module khi thưởng Chapter làm đổi Base Module và cách xử lý phần làm tròn hoặc delta phát sinh sau chốt.

### Ví dụ kiểm thử

- Lesson 600 giây cho 600 / 900 / 1.500 Points theo ba độ khó. Làm lại Quiz hoặc gửi lại sự kiện hoàn thành giữ nguyên khoản Base đã cấp.
- Estimated 1.000 giây, Actual 799 giây đạt Speed và 800 giây trượt Speed.
- First Attempt 100, 80, 60, 100 cho điểm Chapter 85, kể cả khi mọi Best Score đều là 100. Kiểm tra hòa điểm, ranh giới hạng 50/51 và chạy lại tác vụ chốt tháng.

**Nguồn:** DDP LMS Unified Docs v1.0, quy chuẩn 05 và 08, F10–F11, trang 5–8.
