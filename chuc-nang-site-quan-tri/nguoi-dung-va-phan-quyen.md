# Người dùng và phân quyền

### Mục đích và quyền truy cập

Màn hình **Người dùng và phân quyền** dùng để quản lý tài khoản quản trị, gán vai trò và tra cứu ma trận quyền. Tài khoản cần quyền `users` để mở màn hình. Theo ma trận hiện tại, quyền này thuộc vai trò **Quản trị hệ thống**.

### Tài khoản, vai trò và ma trận quyền

| Chức năng                      | Nội dung                                                                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Quản lý tài khoản quản trị** | Xem và quản lý các tài khoản sử dụng site quản trị.                                                                                       |
| **Gán vai trò**                | Gán vai trò cho tài khoản quản trị theo phạm vi công việc, chẳng hạn **Biên tập nội dung**, **Vận hành / CSKH** hoặc **Chỉ xem báo cáo**. |
| **Xem ma trận quyền**          | Tra cứu các mã quyền của từng vai trò tại trang **Vai trò và phân quyền**.                                                                |

### Quy tắc kiểm tra quyền

* **Mở mục menu.** Mỗi mục menu quản trị có danh sách quyền được chấp nhận. Tài khoản có ít nhất một quyền khớp thì mở được mục đó. Mục ngoài quyền hiển thị mờ và bị khóa.
* **Thực hiện thao tác.** Máy chủ kiểm tra quyền trên từng API. Với thao tác sửa khóa học của giảng viên, máy chủ kiểm tra thêm tài khoản đang đăng nhập có sở hữu khóa học đó hay không.
* **Xem Việc cần làm.** Mọi vai trò quản trị đều mở được màn hình này. Danh sách chỉ hiển thị những việc thuộc phạm vi quyền của tài khoản.

### Ví dụ minh họa

| Tình huống                                                               | Kết quả mong đợi                                                                                                                          |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Quản trị hệ thống gán vai trò **Chỉ xem báo cáo** cho một tài khoản.     | Tài khoản có quyền `reports` để mở **Báo cáo và phân tích**. Mục **Người dùng và phân quyền** bị khóa vì vai trò này thiếu quyền `users`. |
| Giảng viên có quyền `content` yêu cầu sửa một khóa do người khác sở hữu. | Máy chủ từ chối thao tác dựa trên chủ sở hữu của khóa học.                                                                                |
| Nhân viên **Vận hành / CSKH** mở **Việc cần làm**.                       | Tài khoản có quyền `students.manage` nên thấy những yêu cầu của học viên cần xử lý khi có yêu cầu phát sinh.                              |

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **2. Vai trò và phân quyền** và mục **4. Chức năng site quản trị**, dòng **Người dùng và phân quyền** và phần **Quy tắc vận hành quan trọng**.
