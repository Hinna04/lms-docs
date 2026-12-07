# Chống cấp trùng

### Chống cộng trùng Points v1.0

Base chỉ cấp một lần theo học viên và Lesson gốc. Khi cộng thưởng Chapter/Module, sổ cái chỉ ghi delta theo [Points và xếp hạng tháng](points-va-xep-hang-thang.md). Kiểm tra gửi lại sự kiện, xử lý đồng thời, học Lesson qua Path và chạy lại tác vụ chốt tháng. Các quy tắc `withdrawn` và `once` bên dưới mô tả phần thưởng của demo.

### Mục đích

Bảo đảm LMS chỉ tạo một khoản thưởng cho cùng một lần đủ điều kiện, kể cả khi hệ thống nhận lại sự kiện đã xử lý.

### Quy tắc xác định khoản thưởng trùng

| Trường hợp                  | Cách hệ thống kiểm tra                                                                                                                                         |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Quy tắc thông thường**    | Kiểm tra theo bộ ba **học viên + quy tắc thưởng + đối tượng gốc của sự kiện**. Đối tượng gốc có thể là mã khóa học (`courseId`) hoặc mã webinar (`webinarId`). |
| **Quy tắc bật `once`**      | Mỗi học viên chỉ được nhận một lần theo quy tắc đó, kể cả khi đối tượng gốc của sự kiện khác nhau.                                                             |
| **Khoản thưởng đã thu hồi** | Khoản ở trạng thái `withdrawn` được loại khỏi kiểm tra trùng. Khi xét lại, hệ thống vẫn kiểm tra các điều kiện còn lại của quy tắc.                            |

### Ví dụ minh họa

| Tình huống                                                                                                                      | Kết quả mong đợi                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Quy tắc `r5` đã tạo khoản thưởng cho học viên A khi tham dự trực tiếp webinar `W01`. Hệ thống nhận lại cùng sự kiện.            | Hệ thống nhận diện cùng học viên, cùng quy tắc và cùng webinar nên chặn tạo thêm khoản thưởng.                                          |
| Học viên A tiếp tục tham dự trực tiếp webinar `W02` và đáp ứng các điều kiện của `r5`.                                          | `W02` là một đối tượng khác, nên lần tham dự này có thể tạo khoản thưởng riêng.                                                         |
| Học viên A đã nhận thưởng theo quy tắc `r3` có bật `once` khi đạt mốc 3 webinar trong demo. Sau đó học viên tham dự buổi thứ 4. | Hệ thống chặn tạo thêm khoản thưởng theo `r3`, dù buổi mới có mã khác.                                                                  |
| Khoản thưởng theo một quy tắc đã bị thu hồi và hệ thống thực hiện một lượt xét mới.                                             | Khoản đã thu hồi được bỏ qua khi kiểm tra trùng. Kết quả xét mới phụ thuộc vào các điều kiện và giới hạn của quy tắc tại thời điểm xét. |

### Yêu cầu triển khai

Đối tượng `rewards` có trường `key` phục vụ kiểm tra trùng. Bản triển khai thật cần dùng **ràng buộc duy nhất (`unique index`)** ở cơ sở dữ liệu để bảo đảm hai lần xử lý đồng thời cùng một sự kiện chỉ tạo tối đa một khoản thưởng hợp lệ.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **6. Gamification và rule engine → Quy tắc chống cấp trùng**, mục **8. Mô hình dữ liệu** và mục **9. Khoảng cách giữa demo và bản thật**.
