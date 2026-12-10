# Khảo sát

### Mục đích và quyền truy cập

Khảo sát giúp LMS thu thập thông tin từ học viên và cập nhật các thuộc tính hồ sơ đã cấu hình. Phía quản trị, quyền `surveys` được cấp cho vai trò **Quản trị hệ thống** và **Vận hành / CSKH**.

### Cấu hình câu hỏi

| Thiết lập              | Quy tắc                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Loại câu hỏi**       | Chọn một, chọn nhiều, thang điểm 1–5, nhập số hoặc văn bản ngắn.                                           |
| **Bắt buộc**           | Có thể đặt từng câu là bắt buộc hoặc tùy chọn.                                                             |
| **Điều kiện hiển thị** | Có thể hiển thị câu hỏi dựa trên đáp án của một câu chọn một đứng trước.                                   |
| **Thuộc tính hồ sơ**   | Có thể chọn thuộc tính cần cập nhật từ câu trả lời, chẳng hạn `level` hoặc `exp_years`.                    |
| **Ánh xạ lựa chọn**    | Mỗi lựa chọn có thể có giá trị lưu riêng. Nếu để trống giá trị này, hệ thống dùng chính nội dung hiển thị. |

**Ví dụ minh họa.** Câu hỏi về mức độ kiến thức có lựa chọn hiển thị **Cơ bản**, được ánh xạ thành giá trị `beginner` cho thuộc tính `level`. Khi học viên chọn **Cơ bản** và nộp khảo sát, hệ thống cập nhật `level = beginner` ở nguồn `survey`. Giá trị dùng khi đọc hồ sơ tuân theo quy tắc ưu tiên tại trang **Hồ sơ học viên**.

### Trạng thái, đối tượng và lịch hiển thị

* Khảo sát có ba trạng thái **Nháp**, **Đang chạy** và **Đã đóng**. Khi mở hoặc đóng khảo sát, người thao tác phải nhập lý do và hệ thống ghi nhật ký.
* Đối tượng nhận khảo sát được cấu hình theo **nhóm khách hàng**.
* Khảo sát có thể xuất hiện khi học viên **vào hệ thống lần đầu**, **hoàn thành một khóa học được chỉ định** hoặc theo lịch **lặp lại sau ít nhất 7 ngày**.

### Luồng trả lời của học viên (cập nhật FRS 09/12/2026)

1. Khảo sát là **hoàn toàn tùy chọn**: học viên mới vào có thể bỏ qua mà **không bị chặn học**; chỉ dùng các lựa chọn có sẵn để phục vụ gợi ý khóa học phù hợp.
2. Học viên mở khảo sát từ banner trên trang chủ và trả lời trên một trang.
3. Nếu chọn **Để sau**, banner khảo sát được ẩn trong **3 ngày**.
4. Khi học viên nộp, hệ thống lưu lượt trả lời theo phiên bản khảo sát, cập nhật ngay các thuộc tính đã ánh xạ, ghi nhật ký hoạt động và phát sự kiện `survey.submitted`.
5. Mọi thao tác **xem câu trả lời khảo sát / hồ sơ của học viên khác** từ phía quản trị đều được ghi nhận nhật ký thao tác (audit).

Khảo sát thu thập thông tin và ý kiến. Câu trả lời không được chấm đúng hoặc sai.

**Ví dụ theo cấu hình demo.** Sự kiện `survey.submitted` có thể kích hoạt quy tắc mẫu `r8`. Khi đủ điều kiện, học viên được cộng **30 XP một lần**.

### Phiên bản và kết quả

Khi khảo sát đã có lượt nộp, việc sửa câu hỏi hoặc lựa chọn tạo phiên bản mới. Các câu trả lời đã nộp vẫn gắn với phiên bản mà học viên đã trả lời.

**Ví dụ minh họa.** Học viên A nộp khảo sát ở phiên bản 1. Sau đó, quản trị viên sửa một lựa chọn và hệ thống tạo phiên bản 2. Khi tra cứu, lượt nộp của A vẫn thuộc phiên bản 1.

| Chức năng            | Nội dung và quyền                                          |
| -------------------- | ---------------------------------------------------------- |
| **Kết quả từng câu** | Xem kết quả tổng hợp theo câu hỏi.                         |
| **Từng người**       | Xem câu trả lời theo học viên. Yêu cầu quyền xem học viên. |
| **Phân khúc hồ sơ**  | Xem kết quả theo phân khúc hồ sơ.                          |
| **Xuất CSV**         | Yêu cầu quyền `export`. Hệ thống ghi nhật ký khi xuất.     |

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **10.3 Công cụ khảo sát**. Đối chiếu mục **10.2 Hồ sơ học viên** về nguồn `survey` và mức độ ưu tiên của dữ liệu hồ sơ.
