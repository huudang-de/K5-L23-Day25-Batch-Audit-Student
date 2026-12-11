# Ghi chú script · Nhóm DTH

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base` (`L-Z`): tính trung vị đáy box `z - h/2` và trung vị độ lệch so với mặt đất quanh box `base - ground_z` theo từng class có `n >= 5`. Cảnh báo khi `|median(base - ground_z)| > 0,30 m` (nếu `n_ground < 5` mới đối chiếu `|median_base - REF_BASE| > 0,25 m`).
     - Bắt được: **`lo6`** trên cả 3 class (`Car`: `+0,518 m`, `n=117`; `Cyclist`: `+0,555 m`, `n=56`; `Pedestrian`: `+0,873 m`, `n=5`) và **`lo5`** trên `Pedestrian` (`+0,494 m`, `n=10`, trong khi `Car` và `Cyclist` chỉ lệch `0,143 m` và `0,026 m`).
   - `batch_rule_size` (`L-SIZE`): tính trung vị dài × rộng × cao, tỷ lệ box ngoài Bảng 4.3 (`out_table43_ratio`) và tỷ lệ vi phạm `E3` (`±15%` ngoài Bảng 4.3, `e3_ratio`) theo từng class. Cảnh báo khi `n >= 10` và `e3_ratio > 0,20` hoặc `out_table43_ratio > 0,80`.
     - Bắt được nổi bật nhất: **`lo4` `Car`** (`n=135`, trung vị `3,54 × 1,486 × 1,274 m`, `100%` ngoài Bảng 4.3, `35,6%` vi phạm `E3`, 48 cờ `E3` trong `flags.csv` so với `0–1` ở các lô khác). Ngoài ra cảnh báo **`lo2` `Cyclist`** (`n=30`, trung vị cao `1,476 m`, `e3_ratio = 0,267`, 8 cờ `E3`) và **`lo5` `Pedestrian`** (`n=10`, trung vị dài `0,982 m`, `e3_ratio = 0,30`, 3 cờ `E3`).
   - `batch_rule_xy` (`L-XY`): tính trung vị khoảng cách XY và `(dx, dy, dv)` từ tâm box tới trọng tâm cụm điểm LiDAR bên trong box (`>= 5` điểm, class có `n >= 10`). Với `Cyclist`/`Pedestrian` dùng ngưỡng `median_xy_dist > 0,30 m`; với `Car`/`Truck`/`Bus` dùng ngưỡng lệch ngang `|median_dv| > 0,30 m` hoặc `median_xy_dist > 1,35 m`.
     - Bắt được: **`lo1`** (`Cyclist`: `n=65`, `median_xy_dist = 0,316 m`, `median_dx_dy = [-0,175, 0,226] m`; `Pedestrian` có `n=7` cũng lệch `0,352 m`, `median_dx_dy = [-0,199, 0,249] m`; trong khi `lo2`–`lo6` đối với `Cyclist`/`Pedestrian` chỉ `0,061–0,209 m`).
   - `batch_rule_yaw` (`L-YAW`): xét `Cyclist` có `Car` gần nhất trong `8 m` (`n_cyclist_near_car >= 5`), cảnh báo khi tỷ lệ lệch yaw `> 135°` vượt `20%`.
     - Đánh dấu dấu hiệu ở **`lo3`** (`7/17 = 41,2%`), **`lo6`** (`10/27 = 37,0%`) và **`lo1`** (`9/35 = 25,7%`).

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
   - Khi chạy theo ngưỡng thô ban đầu trong `audit_plan.md`, script đã cảnh báo nhầm hàng loạt:
     - `batch_rule_base` so `median_base` trực tiếp với `REF_BASE` cố định (`> 0,25 m`) nên cảnh báo nhầm **`lo1`**, **`lo3`**, **`lo4`** do địa hình cao/dốc hoặc nền đường thấp (thực tế `median_ground_diff` của `lo1` `Car=0,068 m`, `lo3` `Pedestrian=0,005 m`, `lo4` `Car=0,091 m`). Chuyển sang ưu tiên `base - ground_z` đã loại bỏ các cảnh báo nhầm này.
     - `batch_rule_size` dùng ngưỡng thô `> 20%` ngoài Bảng 4.3 đã cảnh báo nhầm **cả 6 lô** ở `Car` (`30,9%–49,2%` ngoài Bảng 4.3 ở `lo1, lo2, lo3, lo5, lo6`) vì PointPillars dự đoán `Car` hơi gọn (trung vị dài `~3,99–4,12 m`, sát mép dưới `3,8 m` của Bảng 4.3) trong khi `E3` chỉ `0%–1,6%`.
     - `batch_rule_xy` dùng ngưỡng thô `median_xy_dist > 0,30 m` cho `Car` đã cảnh báo nhầm **cả 6 lô** (`0,877–1,234 m`) vì tia LiDAR chỉ quét mặt gần của xe dài `~4,4 m`, kéo trọng tâm điểm lệch dọc trục `du ≈ -0,2` đến `-0,62 m` ngay cả ở box chuẩn.
   - Các cảnh báo hiện tại cần kiểm chứng thêm vì vẫn có khả năng là cảnh báo nhầm trong thực tế: **`L-YAW` ở `lo1, lo3, lo6`** (xe đạp/xe máy có thể đi ngược chiều làn xe ô tô ở giao thông đô thị, không nhất thiết do model quay ngược), và **`lo5` `Pedestrian`** (`n=10`, vừa sát ngưỡng mẫu tối thiểu).

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - **`E1` (ngược hướng) ở xe đứng một mình hoặc cả `Car` lẫn `Cyclist` cùng quay ngược:** `batch_rule_yaw` chỉ so tương đối `Cyclist` với `Car` lân cận; nếu `Car` bị ngược đầu–đuôi hoặc không có `Car` trong `8 m` thì script bỏ sót.
   - **`E4` (sai class), `E5` (thiếu box cho vật thật), `E8` (đánh dấu bị che sai):** script chỉ kiểm tra hình học và số điểm trên các box đã dự đoán, không nhìn được ảnh camera hay đối tượng chưa có box.
   - **`E7` (lệch tâm khi ít điểm / bị che):** không kiểm tin cậy được cho box ít hơn 5 điểm hoặc vật thể chỉ quét được một góc.
   - **Cách bù ở T4:** mỗi lô phân bổ 4 lượt mở box vòng 2 + 2 lượt vòng 3 (kèm dự phòng khi cần) để soi cả **điểm LiDAR + 7 ảnh camera + góc nhìn bên** trên CVAT cho các lô có cờ lẫn các lô sạch (`lo2`, `lo3`, `lo5`, v.v.) nhằm xác nhận `L-YAW`, kiểm tra lỗi lẻ `E4/E5/E8` và tránh bỏ sót lỗi không có trong script.
