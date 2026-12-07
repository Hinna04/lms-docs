# Hồ sơ học viên

### Mục đích

Hồ sơ học viên tổng hợp thông tin từ CSKH, hệ thống giao dịch, hoạt động học và khảo sát. Hệ thống dùng hồ sơ để chọn nội dung đề xuất phù hợp và giúp CSKH phát hiện thông tin khác nhau giữa các nguồn.

### Nguồn dữ liệu và độ ưu tiên

| Nguồn                            | Độ tin cậy | Cách lấy dữ liệu                                                                                    |
| -------------------------------- | ---------: | --------------------------------------------------------------------------------------------------- |
| **Nhập thủ công** (`manual`)     |       100% | CSKH nhập trực tiếp.                                                                                |
| **Giao dịch** (`trading`)        |        90% | Lấy từ hệ thống giao dịch đối với khách hàng hiện hữu đã đồng ý, khi kết nối tích hợp đang bật.     |
| **Hành vi học tập** (`behavior`) |        70% | Suy ra từ mức độ cao nhất của khóa đã hoàn thành và nhóm hàng của các khóa học hoặc webinar đã học. |
| **Khảo sát** (`survey`)          |        50% | Lấy từ câu trả lời đã được ánh xạ vào thuộc tính hồ sơ.                                             |

Giá trị từ `trading` và `behavior` được tính khi hệ thống đọc hồ sơ.

### Chọn giá trị và xử lý lệch nguồn

Với mỗi thuộc tính, hệ thống đối chiếu giá trị từ các nguồn hiện có và chọn giá trị của nguồn có độ tin cậy cao nhất. Nếu các nguồn cho giá trị khác nhau, hệ thống gắn cờ **Lệch nguồn** để CSKH xác minh. Các giá trị theo từng nguồn được giữ để đối chiếu.

| Tình huống minh họa                                                | Kết quả mong đợi                                                                              |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| CSKH ghi `level` là **Trung cấp**, còn khảo sát trả về **Cơ bản**. | Hệ thống chọn **Trung cấp** vì nguồn `manual` có độ tin cậy cao hơn và gắn cờ **Lệch nguồn**. |
| Thuộc tính `level` chỉ có giá trị **Cơ bản** từ khảo sát.          | Hệ thống sử dụng **Cơ bản** từ nguồn `survey`.                                                |

### Danh mục thuộc tính hồ sơ

Quản trị viên cấu hình danh mục tại **Khảo sát → Thuộc tính hồ sơ**. Demo có năm thuộc tính mẫu:

| Thuộc tính   | Ý nghĩa                         |
| ------------ | ------------------------------- |
| `level`      | Mức độ kiến thức của học viên.  |
| `topics`     | Nhóm hàng hoặc chủ đề quan tâm. |
| `exp_years`  | Số năm kinh nghiệm.             |
| `tools`      | Công cụ học viên sử dụng.       |
| `chart_conf` | Mức độ tự tin khi đọc biểu đồ.  |

Xem trang **Khảo sát** để tra cứu cách ánh xạ câu trả lời vào thuộc tính. Xem trang **Bộ đề xuất** để biết cách hệ thống sử dụng `level` và `topics` khi chấm điểm nội dung.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **10.2 Hồ sơ học viên**. Đối chiếu mục **10.3 Công cụ khảo sát** về ánh xạ câu trả lời và mục **10.4 Bộ đề xuất** về thuộc tính dùng để chấm điểm.
