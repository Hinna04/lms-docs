# Ghi danh khóa học

### Phạm vi cấp độ XP

Luồng bên dưới mô tả đặc tả ghi danh hiện có. v1.0 bổ sung Difficulty và Points học tập. Ngưỡng tự ghi danh theo các đại lượng mới chưa được PDF quy định.

#### Mục đích

Cho phép học viên tự ghi danh vào khóa học khi đạt cấp độ XP tối thiểu của khóa.

#### Luồng tự ghi danh

1. Người dùng mở trang chi tiết khóa học. Hệ thống hiển thị cấp độ XP tối thiểu cần có, kể cả khi người dùng chưa đăng nhập.
2. Nếu học viên đã đăng nhập nhưng chưa đủ cấp, hệ thống hiển thị thêm cấp độ hiện tại và tổng XP của học viên. Học viên chưa thể tự ghi danh.
3. Nếu học viên đã đăng nhập và đạt cấp độ yêu cầu, học viên có thể bấm **Ghi danh** và tham gia khóa học mà không cần người duyệt.

#### Khóa nền và Điểm yêu cầu vào khóa (cập nhật FRS 09/12/2026)

* **Khóa nền:** Được gắn ở **cấp Khóa học** (tối đa 2 khóa), chỉ mang tính gợi ý, **không chặn vào học**.
* **Điểm yêu cầu vào khóa:** Khóa học có thể đặt mức điểm tối thiểu để mở khóa (mặc định là `0`). Người đã trả phí hoặc được cấp quyền thì vào học thẳng. Học viên đã mở khóa trước đó sẽ **không bị khóa lại** nếu mức điểm yêu cầu thay đổi sau này.

#### Điều kiện về cấp độ XP

Cấp độ học viên được xác định theo tổng XP tại năm mốc **0, 200, 600, 1.200 và 2.500 XP** trong demo. Cấp độ XP tối thiểu của khóa là điều kiện nghiệp vụ duy nhất để học viên tự ghi danh. Mốc XP và cấp tối thiểu của từng khóa cần được xác nhận cho bản triển khai chính thức.

**Ví dụ theo cấu hình demo:** Một khóa học yêu cầu cấp **Nhà phân tích**, tương ứng từ **600 XP**. Hai học viên đã đăng nhập mở trang chi tiết của cùng khóa học.

| **Tình huống**               | **Kết quả mong đợi**                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| Học viên có **599 XP**.      | Chưa thể tự ghi danh. Trang hiển thị cấp yêu cầu, cấp hiện tại và **599 XP** của học viên. |
| Học viên có đúng **600 XP**. | Đạt cấp yêu cầu và có thể tự ghi danh mà không cần duyệt.                                  |

#### Ghi danh hộ

Nhân viên vận hành có thể ghi danh hộ cho học viên trong trường hợp ngoại lệ. Người thao tác phải nhập lý do và hệ thống lưu lý do vào nhật ký thao tác.

**Ví dụ:** Nhân viên vận hành ghi danh hộ cho một học viên chưa đạt cấp XP yêu cầu. Khi thao tác thành công, học viên được ghi danh và nhật ký lưu người thực hiện, thời điểm và lý do đã nhập.

#### Ghi danh qua phần thưởng

Khi học viên được cấp phần thưởng mở khóa học, hệ thống ghi danh trực tiếp cho học viên và miễn điều kiện cấp độ XP tối thiểu của khóa.

**Ví dụ:** Học viên có **599 XP** và được cấp phần thưởng mở một khóa yêu cầu **600 XP** theo cấu hình demo. Hệ thống vẫn ghi danh học viên vào khóa qua phần thưởng.

#### Thời hạn truy cập khóa học

Khóa học có thể cho phép truy cập **vĩnh viễn** hoặc **trong số ngày được cấu hình, tính từ thời điểm ghi danh**.

**Ví dụ minh họa:** Nếu khóa học được cấu hình thời hạn **30 ngày**, thời hạn của mỗi học viên được tính từ lúc người đó ghi danh. Hai học viên ghi danh ở hai thời điểm khác nhau sẽ có thời điểm hết hạn tương ứng.

#### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **3. Chức năng site học viên → Quy tắc ghi danh**. Tên cấp độ XP đối chiếu tại **mục 6**, các mốc cần xác nhận cho bản thật đối chiếu tại **mục 9**.
