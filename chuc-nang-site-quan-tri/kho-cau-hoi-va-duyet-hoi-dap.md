# Kho câu hỏi và duyệt hỏi đáp

### Cấu hình Quiz v1.0

Xem [bảy loại câu hỏi, điều kiện đạt và cách tính điểm](../chuc-nang-site-hoc-vien/hoc-bai-va-lam-bai-kiem-tra.md). Mọi câu cùng trọng số và F07 lưu riêng First Attempt/Best Score. PDF không áp dụng Question Metadata Standard §8.9. Danh sách năm loại và luồng nhập câu bên dưới mô tả kho câu hỏi của demo.

### Quyền truy cập

| Màn hình              | Quyền cần có | Phạm vi                                                |
| --------------------- | ------------ | ------------------------------------------------------ |
| **Kho câu hỏi**       | `questions`  | Quản lý câu hỏi dùng trong bài kiểm tra.               |
| **Hỏi đáp chờ duyệt** | `content`    | Duyệt hoặc từ chối nội dung học viên gửi dưới bài học. |

### Kho câu hỏi

Kho câu hỏi lưu nội dung, đáp án, thẻ chủ đề, độ khó, điểm và phần giải thích. Người có quyền có thể xem thống kê trả lời đúng hoặc sai của từng câu.

| Loại câu hỏi      | Mã       | Ví dụ minh họa                                          |
| ----------------- | -------- | ------------------------------------------------------- |
| Chọn một đáp án   | `single` | Chọn một định nghĩa đúng về hợp đồng tương lai.         |
| Chọn nhiều đáp án | `multi`  | Chọn các yếu tố có thể ảnh hưởng đến giá hàng hóa.      |
| Đúng hoặc sai     | `tf`     | Xác định một nhận định về ký quỹ là đúng hay sai.       |
| Ghép cặp          | `match`  | Ghép từng thuật ngữ giao dịch với định nghĩa tương ứng. |
| Nhập số           | `num`    | Nhập kết quả tính toán theo dữ liệu trong đề bài.       |

#### Nhập, chỉnh sửa, ngừng sử dụng và sử dụng lại câu hỏi

Người có quyền `questions` có thể **nhập câu hỏi từ CSV**, **chỉnh sửa** câu hỏi, **ngừng sử dụng** và **sử dụng lại** câu hỏi. Bài kiểm tra lấy câu từ kho theo **thẻ chủ đề** và **số lượng câu** được cấu hình trên từng bài.

**Ví dụ minh họa.** Biên tập nội dung gắn thẻ **Quản lý ký quỹ** cho các câu hỏi liên quan. Khi soạn bài kiểm tra, biên tập nội dung cấu hình lấy **5 câu** theo thẻ này. Bài kiểm tra dùng thẻ và số lượng đã cấu hình để lấy câu hỏi từ kho.

### Duyệt hỏi đáp dưới bài học

Khi học viên gửi câu hỏi dưới bài học, nội dung ở trạng thái **chờ duyệt** (`pending`). Người có quyền `content` mở **Hỏi đáp chờ duyệt** để duyệt hoặc từ chối.

| **Tình huống minh họa**                             | **Kết quả mong đợi**                                   |
| --------------------------------------------------- | ------------------------------------------------------ |
| Học viên vừa gửi câu hỏi và câu hỏi đang chờ duyệt. | Câu hỏi chưa hiển thị trong phần hỏi đáp dưới bài học. |
| Biên tập nội dung duyệt câu hỏi.                    | Câu hỏi hiển thị dưới bài học.                         |
| Biên tập nội dung từ chối câu hỏi.                  | Câu hỏi không được hiển thị dưới bài học.              |

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **4. Chức năng site quản trị**, các dòng **Kho câu hỏi** và **Hỏi đáp chờ duyệt**. Đối chiếu thêm mục **3. Chức năng site học viên** về cách lấy câu hỏi theo thẻ và mục **8. Mô hình dữ liệu** về trạng thái `pending`.
