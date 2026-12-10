# Vai trò và phân quyền

### Nhóm học viên

LMS dùng nhóm khách hàng để phân khúc học viên, xác định đối tượng nhận thưởng và hiển thị khảo sát. Điều kiện **tự ghi danh khóa học** và **tham gia webinar** về cấp độ áp dụng theo **XP**, giống nhau giữa các nhóm. Webinar vẫn có các điều kiện vận hành như sức chứa và trạng thái buổi.

| Nhóm                     | Mã         | Đặc điểm                                                                                                                                                 |
| ------------------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Khách hàng hiện hữu**  | `existing` | Có tài khoản giao dịch. Có thể nhận phần thưởng dạng quyền lợi (`perk`). Hệ thống chỉ dùng dữ liệu giao dịch để đề xuất khóa học khi học viên đã đồng ý. |
| **Khách hàng tiềm năng** | `prospect` | Thành viên chưa liên kết tài khoản giao dịch.                                                                                                            |
| **Nhân viên / môi giới** | `staff`    | Nhân sự nội bộ có thể học các khóa nghiệp vụ và tích lũy XP như các học viên khác.                                                                       |

Khi khách chưa đăng nhập xem khóa học hoặc webinar, hệ thống dùng **cấp độ XP thấp nhất** để thể hiện điều kiện tiếp cận nội dung.

### Vai trò quản trị

| Vai trò               | Mã quyền                                                                                                                                                                        | Phạm vi                                                                                        |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Quản trị hệ thống** | `content`, `questions`, `students`, `students.manage`, `rewards.config`, `rewards.approve`, `reports`, `users`, `webinar`, `surveys`, `reco`, `integrations`, `audit`, `export` | Toàn bộ chức năng quản trị.                                                                    |
| **Biên tập nội dung** | `content`, `questions`                                                                                                                                                          | Khóa học, thư viện, kho câu hỏi và hỏi đáp chờ duyệt.                                          |
| **Giảng viên**        | `content`, `questions`, `students`                                                                                                                                              | Phạm vi khóa học giới hạn ở các khóa do giảng viên sở hữu.                                     |
| **Vận hành / CSKH**   | `students`, `students.manage`, `webinar`, `surveys`, `export`, `reports`                                                                                                        | Quản lý học viên, webinar, khảo sát, xuất dữ liệu và xem báo cáo. Có quyền xem email học viên. |
| **Duyệt thưởng**      | `rewards.approve`, `students`, `reports`                                                                                                                                        | Xử lý hàng chờ duyệt trong mục **Thưởng**.                                                     |
| **Chỉ xem báo cáo**   | `reports`                                                                                                                                                                       | Xem **Báo cáo và phân tích**.                                                                  |

### Quy tắc kiểm tra quyền và phân quyền linh hoạt (cập nhật FRS 09/12/2026)

* **Phân quyền linh hoạt theo đầu việc:** Hệ thống hỗ trợ gán quyền linh hoạt theo từng đầu việc cụ thể cho từng nhân sự (không bó buộc theo nhóm vai trò cố định), và luôn đảm bảo có **ít nhất 1 người giữ quyền quản lý phân quyền**.
* **Giám sát nhật ký (Audit):** Mọi thao tác chỉnh sửa nội dung, thu hồi chứng nhận hoặc **xem hồ sơ / câu trả lời khảo sát của học viên khác** đều được ghi nhận nhật ký để kiểm tra khi cần.
* Mỗi mục menu quản trị có danh sách quyền được chấp nhận. Người dùng có **ít nhất một quyền khớp** trong danh sách thì mở được mục đó. Mục ngoài quyền hiển thị mờ và bị khóa.
* **Việc cần làm** mở cho cả sáu vai trò quản trị. Mỗi người chỉ thấy các việc thuộc phạm vi quyền của mình.
* Máy chủ phải kiểm tra quyền trên **từng API**. Khi giảng viên sửa khóa học, máy chủ phải kiểm tra tài khoản đang đăng nhập có phải chủ sở hữu khóa hay không.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **2. Vai trò và phân quyền** và quy tắc sở hữu khóa học ở mục **4. Chức năng site quản trị**.
