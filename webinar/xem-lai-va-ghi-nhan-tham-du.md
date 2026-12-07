# Xem lại và ghi nhận tham dự

### Mục đích

Mô tả điều kiện xem lại bản ghi, cách hệ thống xác định kết quả tham dự và cách ghi nhận khi học viên vừa tham gia trực tiếp vừa xem lại cùng một buổi.

### Xem lại bản ghi

Khi webinar ở trạng thái **Đã kết thúc** (`ended`) và quản trị viên đã đăng bản ghi, học viên đủ cấp độ XP có thể xem lại. Trình phát hỗ trợ tua, lưu vị trí xem dở và tính tỷ lệ bản ghi đã xem.

| Tình huống minh họa                                          | Kết quả mong đợi                                       |
| ------------------------------------------------------------ | ------------------------------------------------------ |
| Webinar đã kết thúc và quản trị viên chưa đăng bản ghi.      | Học viên chưa thể xem lại.                             |
| Bản ghi đã được đăng và học viên chưa đạt cấp độ XP yêu cầu. | Hệ thống chặn thao tác xem lại.                        |
| Học viên đủ cấp XP quay lại bản ghi đã xem dở.               | Hệ thống lưu vị trí xem trước đó để học viên tiếp tục. |

### Quy tắc tính tham dự

| Trường hợp             | Điều kiện theo cấu hình demo                                                  | Kết quả                         |
| ---------------------- | ----------------------------------------------------------------------------- | ------------------------------- |
| **Tham gia trực tiếp** | Có mặt trong phòng đạt ngưỡng `minPct` của buổi, mặc định **70%** thời lượng. | `attended`, hình thức `live`.   |
| **Xem lại bản ghi**    | Xem ít nhất **80%** bản ghi.                                                  | `attended`, hình thức `replay`. |
| **Dưới ngưỡng**        | Có vào phòng hoặc xem lại nhưng chưa đạt ngưỡng tương ứng.                    | `partial`.                      |
| **Vắng mặt**           | Đã đăng ký nhưng chưa tham dự khi buổi kết thúc.                              | `absent`.                       |

**Ví dụ theo cấu hình demo.** Với webinar dài **60 phút** và ngưỡng trực tiếp **70%**, học viên có mặt đúng **42 phút** được ghi nhận `attended`. Nếu chỉ có mặt **41 phút**, kết quả là `partial`. Với bản ghi, học viên đạt điều kiện xem lại khi tỷ lệ đã xem đạt đúng **80%**.

### Ghi nhận sự kiện và tránh tính trùng

Khi lượt đăng ký chuyển sang `attended`, hệ thống phát sự kiện `webinar.attended` cho bộ xử lý quy tắc thưởng. Mỗi học viên chỉ được tính **một lượt tham dự cho mỗi webinar**.

**Ví dụ minh họa.** Học viên đã đạt ngưỡng tham dự trực tiếp, sau đó xem đủ **80%** bản ghi của cùng buổi. Buổi đó vẫn chỉ đóng góp **một lượt** vào tổng số webinar đã tham dự của học viên.

**Cần xác nhận.** Mức **70% trực tiếp** và **80% xem lại** là cấu hình demo. Bộ phận nghiệp vụ cần xác nhận ngưỡng áp dụng cho bản triển khai chính thức.

### Tài liệu nguồn

**Đặc tả chức năng LMS Đông Đô.docx**, mục **5. Webinar**, phần **Phía học viên** và **Quy tắc tính tham dự**, cùng mục **9. Khoảng cách giữa demo và bản thật**.
