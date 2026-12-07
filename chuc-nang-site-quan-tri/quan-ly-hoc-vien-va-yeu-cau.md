# Quản lý học viên và yêu cầu

### Dữ liệu học tập v1.0

Đối chiếu hoàn thành và tiến độ theo Lesson dùng chung, First Attempt/Best Score và tổng Points theo [mô hình dữ liệu](../mo-hinh-du-lieu.md). Quy định F17 không mặc định sửa tay Points hoặc Quiz. Các thao tác XP và ngoại lệ của site hiện có cần xác nhận phạm vi khi chuyển sang v1.0.

### Quyền truy cập

| Quyền             | Phạm vi                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `students`        | Mở màn hình **Học viên và yêu cầu**, xem danh sách, hồ sơ chi tiết và tiến độ theo khóa. |
| `students.manage` | Ghi danh hộ, cấp ngoại lệ và xử lý yêu cầu của học viên.                                 |
| `export`          | Xuất danh sách học viên dưới dạng CSV.                                                   |

### Xem hồ sơ và tiến độ học tập

Người có quyền truy cập có thể mở danh sách học viên, chọn một học viên để xem hồ sơ chi tiết và theo dõi tiến độ của từng khóa. Quyền xem mục **Hồ sơ học tập** loại trừ vai trò **Giảng viên**. Chi tiết về dữ liệu hồ sơ được trình bày tại trang **Hồ sơ học viên**.

**Ví dụ minh họa.** Nhân viên vận hành mở hồ sơ một học viên đang tham gia hai khóa để kiểm tra tiến độ của từng khóa trước khi hỗ trợ.

### Ghi danh hộ và cấp ngoại lệ

Người có quyền `students.manage` có thể ghi danh hộ hoặc cấp ngoại lệ cho học viên. Khi thực hiện, người thao tác phải nhập lý do. Hệ thống ghi nhật ký kèm người thực hiện, thời điểm, hành động và lý do đã nhập.

| Tình huống minh họa                                   | Kết quả mong đợi                                                                   |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Nhân viên vận hành ghi danh hộ và nhập lý do.         | Khi thao tác thành công, học viên được ghi danh và hệ thống lưu lý do vào nhật ký. |
| Nhân viên vận hành cấp ngoại lệ nhưng bỏ trống lý do. | Hệ thống yêu cầu nhập lý do trước khi hoàn tất thao tác.                           |

### Xử lý yêu cầu của học viên

Các yêu cầu dưới đây xuất hiện trong **Việc cần làm** của vai trò có quyền `students.manage`.

| Loại yêu cầu              | Cách xử lý theo đặc tả                                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Xét ghi danh thủ công** | Quản trị có thể duyệt hoặc từ chối các yêu cầu cũ. Luồng gửi yêu cầu mới từ phía học viên đã được bỏ khỏi demo. |
| **Xuất dữ liệu cá nhân**  | Tiếp nhận yêu cầu xuất dữ liệu do học viên gửi từ **Hồ sơ → Đồng ý và quyền riêng tư**.                         |
| **Xóa dữ liệu cá nhân**   | Tiếp nhận yêu cầu xóa dữ liệu từ cùng mục trong hồ sơ.                                                          |

**Ví dụ minh họa.** Khi học viên gửi yêu cầu xuất dữ liệu cá nhân, nhân viên có quyền `students.manage` thấy yêu cầu đó trong **Việc cần làm**. Trong demo, yêu cầu xuất và xóa dữ liệu được mô phỏng. Quy trình xử lý thực tế thuộc phạm vi triển khai bản thật.

### Xuất danh sách học viên

Người có quyền `export` có thể xuất danh sách học viên thành tệp **CSV** từ màn hình quản trị.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **4. Chức năng site quản trị**, mục **9. Khoảng cách giữa demo và bản thật** và mục **10.1 Log hoạt động**. Vị trí gửi yêu cầu phía học viên được mô tả tại mục **3. Chức năng site học viên**.
