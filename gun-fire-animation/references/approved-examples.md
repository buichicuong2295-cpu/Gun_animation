# Ba mẫu đã làm

Các ví dụ ghi lại nhịp và hình dáng của các demo riêng. Dùng sườn gọi súng 0,8 giây trong SKILL.md khi dựng chuỗi đổi súng cho game.

## Phượng Hoàng

Pose chuẩn là `step_02`, hai cánh xòe. Khi bắn, thân giật xuống, hai cánh gập về `step_01` quanh vai, rồi hồi mềm và xòe lại. `head_slide` trượt dọc theo thân và chạm điểm giật thấp nhất trễ hai frame. Chân mũi vàng chồng lên thân ở cả đoạn recoil mạnh.

| Mốc gốc ở 30 fps | Diễn hoạt |
| --- | --- |
| Frame 0 | Pose xòe |
| Frame 4 | Event `fire`, đạn lửa rời `muzzle`, chớp vàng cam |
| Frame 6 | Thân ở điểm giật mạnh nhất |
| Frame 7–8 | Cánh đạt pose gập. Mũi xuống thấp nhất ở frame 8 |
| Frame 28 | Pose trùng frame 0 |

`flame_fx` bay lên và mờ dần trên bone riêng. Bản nhanh được duyệt chạy 2,5×. Bản runtime của mẫu này đã tính hệ số vào thời gian keyframe, nên dev phát ở tốc độ 1.

## Súng Càng Cua

Nhóm `step_ star` chỉ hiện body. Hai càng hiện ở pose khép `step_01`, mở quanh khớp về `step_02`, rồi bắn bằng lớp `Bullet` của PSD. Khi tên lớp bên phải khác cách gọi trong brief, chọn lớp nằm đúng nhóm pose và đối chiếu ảnh.

| Thời điểm | Diễn hoạt |
| --- | --- |
| 0,00 giây | Thân xuất hiện |
| 0,20 giây | Hai càng hiện đủ ở `step_01` |
| 0,40 giây | Hai càng vào `step_02` |
| 0,50 giây | Phát đầu. Chớp xanh trắng ở nòng và ngọc xanh cùng lóe |

Bản v2 thêm cú giật thân theo từng phát. Càng khép nhẹ trễ theo cú giật rồi bật về pose mở. Đoạn xuất hiện tăng 30% biên độ bung và tốc độ góc đỉnh, giữ thời điểm phát đầu. Nhịp bắn sau khi xuất hiện là một phát mỗi 0,50 giây.

Bản runtime v2 dùng `appear_fire` dài 1 giây, chứa đoạn xuất hiện và phát đầu. Sau đó nối `fire_loop` dài 0,50 giây với một event ở đầu mỗi vòng. Đạn `fly` phát một lần từ `muzzle`.

## Súng Rùa

Bản v3 xuất hiện ở `Step_01` với cánh mở. Hai cánh khép về `Step_02` trước phát đầu và giữ góc khép suốt vòng bắn. Cánh đi theo thân khi recoil. Lõi vàng và đầu nòng lóe theo event `fire`, đạn dùng lớp riêng trong PSD.
