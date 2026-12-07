# Quản lý khóa học và thư viện

### Biên tập và duyệt nội dung v1.0

Quản lý theo [Module → Chapter → Lesson và Lesson Library](../cau-truc-noi-dung-hoc.md). Biên tập nhập độ khó Lesson và nội dung nguồn. Các số liệu dẫn xuất do bộ tính cập nhật. Bản sửa chỉ xuất bản sau duyệt. Sửa Article cần rà soát Video, Quiz và Key Takeaways, tái tổng hợp Chapter Book và Module Textbook. Thay đổi Estimated Duration không hồi tố Points đã cấp.

### Mục đích và quyền truy cập

Người có quyền `content` có thể mở màn hình **Khóa học** và **Thư viện và danh mục**. Giảng viên chỉ được sửa khóa học do mình sở hữu. Khi nhận yêu cầu chỉnh sửa, máy chủ kiểm tra chủ sở hữu khóa dựa trên tài khoản đang đăng nhập.

### Tạo và soạn khóa học

Từ danh sách **Khóa học**, người có quyền có thể tạo khóa mới và cấu hình thông tin khóa, đề cương, điều kiện ghi danh và thời hạn truy cập. Khi nội dung đã sẵn sàng, người có quyền có thể xuất bản khóa.

Khóa học có ba trạng thái **Nháp** (`draft`), **Xuất bản** (`published`) và **Ẩn** (`hidden`). Hệ thống ghi nhật ký mỗi lần chuyển giữa **Xuất bản** và **Ẩn**, kèm người thực hiện, thời điểm và hành động.

**Ví dụ minh họa.** Khi biên tập viên chuyển một khóa từ **Xuất bản** sang **Ẩn**, hệ thống cập nhật trạng thái khóa và ghi lại thao tác ẩn trong nhật ký.

### Cập nhật khóa đã có học viên

Khi sửa một khóa đã có học viên, hệ thống hỏi áp dụng phiên bản mới cho **học viên mới** hay **tất cả học viên**. Khi học viên được chuyển sang phiên bản mới, hệ thống giữ tiến độ của các bài có cùng mã giữa hai phiên bản.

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
