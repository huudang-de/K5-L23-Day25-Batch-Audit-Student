# TK-2 · Lô lo3 quay ngược hướng 180° toàn bộ 38 box Cyclist

- **Mã:** TK-2
- **Batch:** lo3
- **Mức:** nang
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ `38` box `Cyclist` trong `lo3` bị đảo ngược góc `yaw` `180°` (`+π rad`): trước sửa `7/17` (`41,2%`) Cyclist có Car gần nhất trong `8 m` lệch `yaw > 135°`, chỉ `3/17` (`17,6%`) cùng hướng `< 45°`; sau sửa còn `3/17` (`17,6%`) lệch `> 135°` và `7/17` (`41,2%`) cùng hướng `< 45°`.
- **Bằng chứng:** `ket-qua/batch_report.json` (mục `lo3 / L-YAW`: `n_cyclist_near_car = 17`, `n_cyclist_reversed = 7`, `reversed_ratio = 0,412`); `ket-qua/audit_log.csv` dòng 18–21 (`P3` mở `4/4` box `Cyclist` trên 3 frame khác nhau ở CVAT, đối chiếu mũi tên cuboid với 7 ảnh camera xác nhận tất cả đều quay ngược `180°` so với đầu xe máy/xe đạp thật — mã `E1`); `ket-qua/fix_log.csv` dòng 3 và `ket-qua/batch_report_sau_sua.json` (`lo3` chuyển về `L-NONE`).
- **Ví dụ:** `s03f45`, `p3` (`pp_id=957`, Cyclist `22,7 m`, lệch `175,7°` so với Car `p39/pp_id=179`); `s03f14`, `p25` (`pp_id=787`, Cyclist `26,6 m`, lệch `177,3°` so với Car `p4/pp_id=355`); `s01f33`, `p23` (`pp_id=802`, Cyclist `18,9 m`, lệch `153,6°` so với Car `p7/pp_id=4`); `s03f45`, `p2` (`pp_id=277`, Cyclist `8,3 m`, `510 pts`, ngược hướng `180°` rõ trên camera).
- **Tác động:** Ảnh hưởng toàn bộ `38` box `Cyclist` của `lo3` (trong khi `138` `Car` vẫn đúng hướng). Nếu Release không sửa, 100% nhãn `Cyclist` của lô sẽ sai đầu–đuôi (`E1`), làm sai lệch dữ liệu huấn luyện hướng di chuyển và dự đoán quỹ đạo cho xe hai bánh.
- **Đề nghị:** Kiểm tra lại quy ước góc `yaw` và bước hậu xử lý đầu ra riêng cho class `Cyclist` trong pipeline xuất pre-label (tránh đảo dấu/cộng nhầm `π`), đồng thời bổ sung kiểm tra đối chiếu hướng `Cyclist` với luồng `Car` cùng làn kèm kiểm mẫu camera.
- **Đã làm:** P3 đã sửa toàn bộ `38` box `Cyclist` trong `ket-qua/lo3_fixed.json` bằng `scripts/fix_lot.py --class Cyclist --dyaw 3.1416`, kéo tỷ lệ lệch `> 135°` từ `7/17 (41,2%)` xuống `3/17 (17,6%)`, nâng tỷ lệ cùng hướng `< 45°` từ `3/17` lên `7/17`, xóa cờ `L-YAW` về `L-NONE` trong `ket-qua/batch_report_sau_sua.json`. Còn lại: chờ P4 mở xác minh 2 box khác ở vòng 3 trước khi khóa bài.
