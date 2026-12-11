# TK-4 · Lô lo6 bị đẩy cao độ đáy box toàn lô (+0,52 đến +0,87 m so với mặt đất)

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** nhóm đã sửa ứng viên; còn L-YAW và thiếu audit T4 độc lập (Coach chưa phản hồi)
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 3 class trong `lo6` có đáy box bay cao hơn mặt đất quanh box từ `+0,518 m` đến `+0,873 m` (`Car`: `median_base=-1,23 m`, `median_ground_diff=+0,518 m`, `91/128` box dính `E2`; `Cyclist`: `+0,555 m`, `40/59` dính `E2`; `Pedestrian`: `+0,873 m`, `4/5` dính `E2`), xảy ra ngay ở tầm gần `< 15 m` (`29/32` Car và `9/9` Cyclist bị `E2`).
- **Bằng chứng:** `ket-qua/batch_report.json` (mục `lo6 / L-Z`: `median_ground_diff_car = +0,518 m` (`n=117`), `median_ground_diff_cyclist = +0,555 m` (`n=56`), `median_ground_diff_pedestrian = +0,873 m` (`n=5`), so với `0,049–0,143 m` ở `Car` của `lo1`–`lo5`); `ket-qua/flags.csv` (`135` cờ `E2` trên tổng `192` box của `lo6`, tương đương `70,3%`). Ứng viên `lo6_fixed.json` dùng `dz=-0,58 m`; `batch_report_sau_sua.json` xác nhận L-Z đã hết nhưng L-YAW còn `10/27` (`37,0%`). P1 đã xem trực quan 11 mẫu QC sau sửa trong CVAT; việc này không thay cho audit T4/vòng 3.
- **Ví dụ:** `s05f41`, `p5` (`pp_id=311`, Car `10,3 m`, `base=-0,222 m`, `gdiff=+1,515 m`, cờ `E2`); `s01f43`, `p33` (`pp_id=439`, Car `14,0 m`, `base=-0,728 m`, `gdiff=+1,146 m`, cờ `E2`); `s01f43`, `p15` (`pp_id=780`, Cyclist `13,1 m`, `base=-0,500 m`, `gdiff=+1,367 m`, cờ `E2`); `s01f43`, `p1` (`pp_id=578`, Pedestrian `18,2 m`, `base=-0,736 m`, `gdiff=+0,873 m`, cờ `E2`).
- **Tác động:** Ảnh hưởng đồng loạt cả `192` box (`128` Car, `59` Cyclist, `5` Pedestrian) trong `lo6`. Nếu Release không sửa, hộp 3D bị bay khỏi mặt đường `> 0,5 m` (`E2`), cắt hụt phần bánh/thân dưới vật thể và làm hỏng nhãn 3D toàn bộ lô.
- **Đề nghị:** Kiểm tra lại tham số hiệu chuẩn cao độ cảm biến LiDAR / mặt phẳng nền (`z`-offset) của chuỗi frame `lo6` trước khi chạy PointPillars, và bổ sung bước kiểm tra `median(base - ground_z)` ở cổng xuất lô (ngưỡng `±0,30 m`).
- **Đã làm:** Đã tạo `ket-qua/lo6_fixed.json` bằng `dz=-0,58 m` và chạy lại batch. L-Z được loại bỏ; còn L-YAW `10/27` (`37,0%`), nên kết quả chưa đủ để Release. Cần audit T4 và xác minh độc lập bổ sung nếu còn thời gian.
