# TK-4 · Lô lo6 bị đẩy cao độ đáy box toàn lô (+0,52 đến +0,87 m so với mặt đất)

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 3 class trong `lo6` có đáy box bay cao hơn mặt đất quanh box từ `+0,518 m` đến `+0,873 m` (`Car`: `median_base=-1,23 m`, `median_ground_diff=+0,518 m`, `91/128` box dính `E2`; `Cyclist`: `+0,555 m`, `40/59` dính `E2`; `Pedestrian`: `+0,873 m`, `4/5` dính `E2`), xảy ra ngay ở tầm gần `< 15 m` (`29/32` Car và `9/9` Cyclist bị `E2`).
- **Bằng chứng:** `ket-qua/batch_report.json` (mục `lo6 / L-Z`: `median_ground_diff_car = +0,518 m` (`n=117`), `median_ground_diff_cyclist = +0,555 m` (`n=56`), `median_ground_diff_pedestrian = +0,873 m` (`n=5`), so với `0,049–0,143 m` ở `Car` của `lo1`–`lo5`); `ket-qua/flags.csv` (`135` cờ `E2` trên tổng `192` box của `lo6`, tương đương `70,3%`). *Ghi chú trạng thái kiểm chứng:* P1 chưa mở CVAT vòng 2 cho `lo6` tại mốc 17:05, cần xác minh góc nhìn bên trên CVAT trước khi chốt hệ số `--dz`.
- **Ví dụ:** `s05f41`, `p5` (`pp_id=311`, Car `10,3 m`, `base=-0,222 m`, `gdiff=+1,515 m`, cờ `E2`); `s01f43`, `p33` (`pp_id=439`, Car `14,0 m`, `base=-0,728 m`, `gdiff=+1,146 m`, cờ `E2`); `s01f43`, `p15` (`pp_id=780`, Cyclist `13,1 m`, `base=-0,500 m`, `gdiff=+1,367 m`, cờ `E2`); `s01f43`, `p1` (`pp_id=578`, Pedestrian `18,2 m`, `base=-0,736 m`, `gdiff=+0,873 m`, cờ `E2`).
- **Tác động:** Ảnh hưởng đồng loạt cả `192` box (`128` Car, `59` Cyclist, `5` Pedestrian) trong `lo6`. Nếu Release không sửa, hộp 3D bị bay khỏi mặt đường `> 0,5 m` (`E2`), cắt hụt phần bánh/thân dưới vật thể và làm hỏng nhãn 3D toàn bộ lô.
- **Đề nghị:** Kiểm tra lại tham số hiệu chuẩn cao độ cảm biến LiDAR / mặt phẳng nền (`z`-offset) của chuỗi frame `lo6` trước khi chạy PointPillars, và bổ sung bước kiểm tra `median(base - ground_z)` ở cổng xuất lô (ngưỡng `±0,30 m`).
- **Đã làm:** Đã phát hiện và định lượng qua `batch_report.json` và `flags.csv`; chưa tạo `lo6_fixed.json` vì đang chờ P1 mở xác minh góc nhìn bên trên CVAT vòng 2 rồi áp `scripts/fix_lot.py --dz` (dự kiến khoảng `-0,52 m`, đối chiếu kỹ trên CVAT trước khi chốt).
