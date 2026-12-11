# TK-5 · Lỗi model sinh box ma điểm tin cậy cao (E6) và kích thước lệch lẻ ở lo5, lo2

- **Mã:** TK-5
- **Batch:** lo5 (và hiện tượng nền tương tự ở lo2, T1)
- **Mức:** chinh
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E6
- **Hiện tượng:** Model PointPillars sinh box ma (false positive) ngay cả khi `score` rất cao (`lo5/s01f18:p9` Car `score=0,92` nhưng `0` điểm LiDAR) và `3/10` box `Pedestrian` ở `lo5` là FP không phải người đi bộ (độ lệch `gdiff` `+0,45` đến `+0,86 m`, kéo cả nhóm `Pedestrian` `n=10` bị cờ giả `L-Z`/`L-SIZE`), kèm lỗi lẻ `E3` trên `Cyclist` ở `lo2` (`3/5` box mở kiểm chứng).
- **Bằng chứng:** `ket-qua/flags.csv` (`lo5`: `10` cờ `E6` ở Car, `7` cờ `E2` và `3` cờ `E3` ở `10` Pedestrian; `lo2`: `8/30 = 26,7%` cờ `E3` ở Cyclist); `ket-qua/audit_log.csv` dòng 13–17 (`P4` mở 5 box `lo5` xác nhận `s01f18/p9` là box ma `E6`, `s01f18/p21`, `s01f40/p29`, `s05f19/p7` đều là FP không phải Pedestrian, trong khi `s01f18/p4` Car sạch `OK`) và dòng 6–10 (`P2` mở 5 box `lo2` xác nhận 3 Cyclist bị `E3` lệch lẻ, `Truck`/`Car` sạch `OK`); `ket-qua/prelabel_report.md` (T1 cũng ghi nhận model bỏ sót `1` Bus và dự đoán `Car` hơi gọn sát mép dưới Bảng 4.3).
- **Ví dụ:** `lo5 / s01f18`, `p9` (`pp_id=338`, Car `28,0 m`, `score=0,92`, `0 pts`, box ma `E6`); `lo5 / s01f18`, `p21` (`pp_id=487`, Pedestrian `14,2 m`, FP); `lo5 / s01f40`, `p29` (`pp_id=634`, Pedestrian `7,0 m`, FP); `lo2 / s01f44`, `p6` (Cyclist, `l=1,46 m`, `h=0,92 m`, lỗi lẻ `E3`).
- **Tác động:** Dù không làm hỏng cả lô như các lỗi `L-*`, các box ma `E6` có `score` cao (tới `0,92`) và FP trên class ít mẫu (`Pedestrian`) vừa tăng công xóa tay, vừa dễ gây báo động nhầm lỗi cả lô khi kiểm định tự động nếu không đối chiếu ảnh camera.
- **Đề nghị:** Đội model bổ sung bộ lọc hậu xử lý loại bỏ dự đoán có `0` điểm LiDAR (hoặc gắn cờ cảnh báo khi `< 5` điểm dù `score` cao), hiệu chỉnh lại confidence calibration cho `Car`/`Pedestrian`, và tăng cường mẫu khó cho `Pedestrian`, `Cyclist`, `Bus`.
- **Đã làm:** P4 đã xác nhận và xóa các box FP đã soi trên CVAT ở `lo5` (cần xuất lại `ket-qua/lo5_fixed.json` đúng định dạng khóa `frames` bằng `scripts/fix_lot.py --drop` hoặc `quality_3d.py --out-lot-json` và bổ sung dòng vào `fix_log.csv`); P2 giữ nguyên bản gốc `lo2` vì chỉ còn lỗi lẻ của model.
