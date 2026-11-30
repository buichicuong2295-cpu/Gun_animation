# Bàn giao Spine cho dev

## Dữ liệu runtime

- Kiểm tra phiên bản runtime của dự án nếu đã biết. Hai mẫu tham chiếu dùng Spine 4.2 và mỗi asset gồm JSON, atlas, PNG. Để atlas và trang PNG cạnh JSON. Kiểm tra tên vùng, kích thước vùng và path attachment đọc được sau khi đóng gói.
- Gói súng có animation, event `fire`, bone `muzzle` và các slot chớp sáng. Gói đạn có animation `fly` phát một lần và dọn instance khi kết thúc. Trong hướng dẫn tích hợp, ghi rõ trục bay cục bộ và cách lấy world transform của `muzzle` sau khi pose được cập nhật.
- Nếu track đạn đã chứa quỹ đạo, giữ node gốc tại transform lúc spawn. Vị trí bone đạn có thể dùng để bám hitbox khi game cần. Nếu game tự điều khiển quỹ đạo, thống nhất phần di chuyển do code hoặc do animation để tọa độ khớp nhau.
- Ghi rõ tốc độ đã được bake vào keyframe hay do playback speed. Khi nối một animation mở màn có phát đầu với vòng bắn, kiểm tra khoảng cách từ phát đầu tới phát thứ hai. Với event ở đầu vòng, gắn listener trước khi phát và kiểm tra điểm chuyển track để chỉ có một event mỗi phát. [Spine Runtime 4.2 API](https://esotericsoftware.com/spine-api-reference-4.2)
- Nếu atlas dùng straight alpha, ghi rõ `pma: false`. Với spine-unity, dùng đuôi `.atlas.txt` và thiết lập Straight Alpha tương ứng. [Hướng dẫn nhập asset Spine trong Unity](https://esotericsoftware.com/spine-unity-assets)

## Nối các track khi đổi súng

- Khi gói cần cả chuỗi, dùng `holster` cho súng cũ, `equip` cho súng mới và `fire_loop` cho vòng bắn. Phát `holster` và `equip` một lần. Game điều khiển khoảng nghỉ sau khi cất súng cũ. `equip` dài 0,8 giây, tiếp nối `fire_loop` ở đúng khung kết thúc.
- Nếu `fire_loop` có phát ngay khi bắt đầu, đặt event `fire` ở đầu vòng và giữ `equip` sạch event bắn. Khi nối đúng nhịp, tránh crossfade làm vòng bắt đầu sớm hoặc giữ lại event của track bắn cũ.
- Kiểm tra dấu mốc từ lúc gọi súng mới qua ít nhất các nhịp đầu của vòng bắn. Trong đoạn cất, nghỉ và giới thiệu súng, game chưa tạo phát mới. Phát đầu cách mốc gọi súng mới đúng 0,8 giây. Các phát sau lặp theo nhịp riêng của khẩu đang dùng.

## Preview và xác nhận

- Dựng lại một số khung từ đúng JSON và atlas đã đóng gói, đối chiếu đoạn xuất hiện, frame phát đạn, recoil và hồi với demo đã duyệt. Kiểm tra ZIP giải nén được và mỗi asset có đủ tệp.
- Khi xuất GIF 30 fps, độ trễ tính theo phần trăm giây. Làm tròn mốc thời gian tích lũy rồi lấy hiệu giữa hai mốc liền kề để tổng thời lượng đúng, ví dụ 4.000 ms cho GIF 4 giây. Mở lại GIF đã encode để đo tổng và xem vài thời điểm phát đạn.
- Nếu thiếu Spine Editor hoặc runtime đích, vẫn bàn giao phần đã tạo được và ghi đúng mức xác nhận, như kiểm tra dữ liệu và bản dựng thử. Chỉ báo đã lưu `.spine` hoặc đã chạy trong engine khi thực sự kiểm tra được.
