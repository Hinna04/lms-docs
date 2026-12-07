# Duyệt, cấp và thu hồi thưởng

### Cấp tự động và thu hồi theo v1.0

[Chứng nhận và huy hiệu v1.0](chung-nhan-va-huy-hieu-v1.md) được cấp tự động khi đủ điều kiện, có thể thu hồi do gian lận và có audit. Quy trình duyệt khoản thưởng bên dưới áp dụng cho bộ quy tắc thưởng hiện có.

### Mục đích

Mô tả cách khoản thưởng được cấp tự động hoặc chuyển sang chờ duyệt, các thao tác của người duyệt và cách hệ thống lưu lịch sử thay đổi trạng thái.

### Chế độ duyệt và cấp thưởng

Sau khi học viên đủ điều kiện theo quy tắc thưởng, hệ thống xử lý khoản thưởng theo chế độ đã cấu hình.

| Chế độ                        | Cách xử lý                                                                                                                              |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Tự động** (`auto`)          | Hệ thống tự cấp khoản thưởng.                                                                                                           |
| **Thủ công** (`manual`)       | Khoản thưởng chuyển sang **Chờ duyệt** để người có quyền xử lý.                                                                         |
| **Theo ngưỡng** (`threshold`) | Hệ thống tự cấp nếu chi phí khoản thưởng **nhỏ hơn hoặc bằng ngưỡng**. Nếu chi phí vượt ngưỡng, khoản thưởng chuyển sang **Chờ duyệt**. |

**Ví dụ minh họa.** Giả sử quy tắc dùng chế độ `threshold` với ngưỡng **500.000 ₫**. Khi các điều kiện xét thưởng đều thỏa, khoản thưởng có chi phí đúng **500.000 ₫** được tự cấp. Khoản có chi phí **500.001 ₫** chuyển sang chờ duyệt. Các số tiền này dùng để minh họa cách so sánh tại ngưỡng.

### Duyệt hoặc từ chối khoản thưởng

Người có quyền `rewards.approve` mở tab **Chờ duyệt** để duyệt hoặc từ chối từng khoản. Khi duyệt, người thao tác phải nhập lý do và hệ thống lưu lý do vào nhật ký. Quyền `rewards.config` dùng để cấu hình quy tắc thưởng, bao gồm chế độ duyệt và ngưỡng chi phí.

**Ví dụ minh họa.** Một khoản thưởng theo chế độ `manual` xuất hiện trong tab **Chờ duyệt**. Khi người có quyền duyệt khoản thưởng và nhập lý do, hệ thống ghi nhận quyết định cùng người thực hiện và lý do đã nhập.

### Trạng thái khoản thưởng

| Trạng thái  | Ý nghĩa                      |
| ----------- | ---------------------------- |
| `pending`   | Khoản thưởng đang chờ duyệt. |
| `approved`  | Khoản thưởng đã được duyệt.  |
| `granted`   | Khoản thưởng đã được cấp.    |
| `withdrawn` | Khoản thưởng đã bị thu hồi.  |
| `expired`   | Khoản thưởng đã hết hạn.     |

Với **voucher, quyền lợi tài khoản giao dịch và quà vật chất**, demo ghi nhận trạng thái đã cấp trong LMS. Việc thực hiện ưu đãi, cấp quyền lợi hoặc giao quà thuộc quy trình của bộ phận phụ trách ngoài LMS.

### Thu hồi và tra cứu lịch sử

Thao tác **Thu hồi** nằm ở tab **Tất cả khoản thưởng**. Khi một khoản thưởng được thu hồi thành công, khoản đó chuyển sang `withdrawn`. Mỗi lần đổi trạng thái được lưu vào lịch sử kèm người thực hiện và lý do. Thao tác thu hồi cũng được ghi vào **Nhật ký thao tác**.

**Điểm cần làm rõ.** Tài liệu có thao tác **Từ chối** nhưng chưa nêu mã trạng thái sau khi từ chối. Khi viết test case cho thao tác này, đánh dấu mã trạng thái là **Cần xác nhận**.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **6. Gamification và rule engine**, mục **4** về lý do khi duyệt thưởng, mục **7** về nhật ký thao tác và mục **9** về quy trình cấp thưởng ngoài LMS.
