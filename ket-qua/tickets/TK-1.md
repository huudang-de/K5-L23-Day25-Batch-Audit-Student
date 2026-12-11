# TK-1 · Lô lo1 lệch ngang XY toàn bộ 220 box khỏi cụm điểm LiDAR

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box (3 class `Car`, `Cyclist`, `Pedestrian`) trong `lo1` bị dịch ngang hệ thống khỏi cụm điểm LiDAR khoảng `(+0,35 m, -0,35 m)`, làm `median_xy_dist` của `Cyclist` đạt `0,316 m` (`n=65`), `Pedestrian` đạt `0,352 m` (`n=7`) và phát sinh `18` cờ `E6` (`< 5` điểm LiDAR trong box).
- **Bằng chứng:** `ket-qua/batch_report.json` (mục `lo1 / L-XY`: `median_dx_dy_cyclist = [-0,175, +0,226] m`, `median_dx_dy_pedestrian = [-0,199, +0,249] m`, cao hơn rõ so với `0,061–0,209 m` ở `lo2`–`lo6`); `ket-qua/flags.csv` (`18` cờ `E6` ở `lo1`); `ket-qua/audit_log.csv` dòng 2–5 (`P2` mở 4 box xác nhận lỗi `E7` đồng loạt: hộp bị trống/chồng lấn xe kế cận `0,3–0,8 m`, cụm điểm nằm lệch ngoài box) và dòng 11–12 (`P2` mở 2 box sau sửa `s04f15/p1`, `s05f39/p15` xác nhận ôm khít cụm điểm `OK`); `ket-qua/fix_log.csv` dòng 2.
- **Ví dụ:** `s01f29`, `p26` (`pp_id=33`, Cyclist, lòng box trống và chồng vào Car `0,3–0,5 m`); `s01f29`, `p18` (`pp_id=960`, Car, cụm điểm nằm lệch phía trước `0,5–1,0 m`); `s03f49`, `p3` (`pp_id=231`, Cyclist, cụm điểm lệch ngoài `0,3–0,5 m`).
- **Tác động:** Ảnh hưởng toàn bộ `220` box (`141` Car, `69` Cyclist, `9` Pedestrian trong `50 m`). Nếu Release bản gốc, phần lớn box sẽ lệch tâm `> 0,3 m` (`E7`), IoU BEV với nhãn chuẩn sụt nghiêm trọng (đặc biệt trên `Cyclist` và `Pedestrian` kích thước nhỏ) và gây ra `13` cảnh báo `E6` giả.
- **Đề nghị:** Kiểm tra lại ma trận biến đổi ngoại tham số / quy trình chuyển hệ tọa độ khi xuất pre-label cho `lo1` để loại bỏ offset hằng số `XY`, đồng thời thêm kiểm tra tự động độ lệch tâm box ↔ tâm cụm điểm trên `Cyclist`/`Pedestrian` trước khi phát hành lô.
- **Đã làm:** P2 đã sửa cả 220 box trong `ket-qua/lo1_fixed.json` bằng `scripts/fix_lot.py --dx -0.35 --dy 0.35`, giúp `E6` giảm từ `18 → 5`, `median_xy_dist` của `Cyclist` giảm `0,316 → 0,108 m`, `Pedestrian` giảm `0,352 → 0,100 m` và tổng điểm LiDAR trong box tăng `29.592 → 44.543`; đã xác minh 2 box `Car` (`s04f15/p1`, `s05f39/p15` đạt `OK`). Còn lại cờ `L-Z` sát ngưỡng ở `Cyclist` (`0,314 m`) và `L-YAW` (`25,7%`) trong `batch_report_sau_sua.json`, cần xác minh thêm ở vòng 3/QC.
