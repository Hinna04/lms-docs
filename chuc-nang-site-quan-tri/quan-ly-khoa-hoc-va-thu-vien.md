# Quản lý khóa học và thư viện

### Biên tập, điều kiện xuất bản và duyệt nội dung (cập nhật FRS 09/12/2026)

* Quản lý theo cấu trúc [Khóa học/Module → Chương → Bài học](../cau-truc-noi-dung-hoc.md). Biên tập nhập độ khó Lesson, Video và file PDF dùng chung của khóa. Các số liệu dẫn xuất (thời lượng, tiến độ, điểm) do hệ thống tính.
* **Điều kiện xuất bản khóa học:** Khóa học chỉ được xuất bản khi đã có **1 file PDF dùng chung**, có ít nhất **1 chương**, mỗi chương có ít nhất **1 bài học đầy đủ Video & Độ khó**, và có **Quiz chương đạt chuẩn ngân hàng câu hỏi** (ít nhất gấp đôi số câu ra đề).
* **Quy trình duyệt nội dung:** Người soạn bài **không được tự duyệt bài của mình**. Khi thay file PDF của khóa học đã xuất bản, người duyệt phải xác nhận đã rà soát lại Video, Quiz và phần giới thiệu liên quan. Thay đổi Estimated Duration không hồi tố Points đã cấp.

### Mục đích và quyền truy cập

Người có quyền `content` có thể mở màn hình **Khóa học** và **Thư viện và danh mục**. Giảng viên chỉ được sửa khóa học do mình sở hữu. Khi nhận yêu cầu chỉnh sửa, máy chủ kiểm tra chủ sở hữu khóa dựa trên tài khoản đang đăng nhập.

### Tạo và soạn khóa học

Từ danh sách **Khóa học**, người có quyền có thể tạo khóa mới và cấu hình thông tin khóa, đề cương, điều kiện ghi danh và thời hạn truy cập. Khi nội dung đã sẵn sàng, người có quyền có thể xuất bản khóa.

Khóa học có ba trạng thái **Nháp** (`draft`), **Xuất bản** (`published`) và **Ẩn** (`hidden`). Hệ thống ghi nhật ký mỗi lần chuyển giữa **Xuất bản** và **Ẩn**, kèm người thực hiện, thời điểm và hành động.

**Ví dụ minh họa.** Khi biên tập viên chuyển một khóa từ **Xuất bản** sang **Ẩn**, hệ thống cập nhật trạng thái khóa và ghi lại thao tác ẩn trong nhật ký.

### Cập nhật khóa đã có học viên (cập nhật FRS 09/12/2026)

* **Khi thêm hoặc bớt bài học của khóa đã xuất bản:** Bản mới mặc định **áp dụng sau 7 ngày** (có thể chỉnh số ngày).
  * **Người đã hoàn thành khóa trước đó:** Giữ nguyên 100% tiến độ, điểm và chứng nhận; bài mới thêm được gắn nhãn **"Mới"** (không bắt buộc học lại).
  * **Người đang học dở:** Được thông báo về nội dung mới và ngày áp dụng. Nếu hoàn thành trước ngày áp dụng thì vẫn được tính theo bản cũ; quá ngày áp dụng sẽ tính theo cấu trúc mới.
* **Khi thay đổi Video, file PDF hoặc câu hỏi Quiz:** Áp dụng **ngay khi được duyệt**. Nếu thay Video mới: người đã xem xong bài học vẫn giữ nguyên trạng thái hoàn thành, người đang xem dở xem lại từ đầu. Quiz chương đã mở không bị khóa lại nếu chương được chỉnh sửa sau đó.
* **Trên bản demo:** Khi sửa khóa đã có học viên, hệ thống cho chọn áp dụng cho **học viên mới** hoặc **tất cả học viên** và giữ tiến độ của các bài trùng mã.

| Lựa chọn            | Kết quả mong đợi                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Học viên mới**    | Học viên ghi danh sau lần cập nhật sử dụng phiên bản mới. Học viên đã ghi danh tiếp tục học theo phiên bản đang được áp dụng cho mình. |
| **Tất cả học viên** | Phiên bản mới áp dụng cả cho học viên đã ghi danh và ghi danh mới. Tiến độ các bài trùng mã được giữ.                                  |

**Ví dụ minh họa.** Một học viên đã hoàn thành bài `B01` ở phiên bản cũ. Biên tập nội dung chọn áp dụng phiên bản mới cho **tất cả học viên** và phiên bản mới vẫn có bài mang mã `B01`. Hệ thống giữ trạng thái hoàn thành của bài đó cho học viên.

### Thư viện video và danh mục

| Chức năng                       | Nội dung quản lý                                                           |
| ------------------------------- | -------------------------------------------------------------------------- |
| **Thư viện video**              | Theo dõi trạng thái xử lý và các bản dựng **360p**, **720p** và **1080p**. |
| **Khóa học sử dụng tài nguyên** | Xem những khóa học đang sử dụng từng tài nguyên trong thư viện.            |
| **Danh mục**                    | Quản lý danh mục phẳng theo đặc tả.                                        |

**Ví dụ minh họa.** Trước khi cập nhật một video, biên tập viên mở tài nguyên trong thư viện để xem các khóa học đang sử dụng video đó và kiểm tra trạng thái xử lý.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **4. Chức năng site quản trị**, các dòng **Khóa học**, **Thư viện và danh mục** và phần **Quy tắc vận hành quan trọng**.
