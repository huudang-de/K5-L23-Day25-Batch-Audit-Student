# TK-5 · Lỗi model sinh box ma điểm tin cậy cao (E6) và kích thước lệch lẻ ở lo5, lo2

- **Mã:** TK-5
- **Batch:** lo5 (và hiện tượng nền tương tự ở lo2, T1)
- **Mức:** chinh
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E6
- **Hiện tượng:** Bản T5 của P3 ghi nhận model sinh box ma `lo5/s01f18:p9` với `score=0,92` nhưng `0` điểm LiDAR; P4 từng báo 3/10 box Pedestrian lo5 là FP. Cờ lặp trên Pedestrian (`L-Z`/`L-SIZE`) có thể do các FP lẻ, không nên xem là lỗi cả lô. Dòng audit CVAT lo5 hiện đã bị xóa; cần bằng chứng gốc để xác nhận lại.
- **Bằng chứng:** `ket-qua/flags.csv` (`lo5`: `10` cờ `E6` ở Car, `7` cờ `E2` và `3` cờ `E3` trên `10` Pedestrian; `lo2`: `8/30 = 26,7%` cờ `E3` ở Cyclist); `ket-qua/fix_log.csv` ghi P4 mở 5 box lo5 và P2 xóa 4 box FP. Tuy nhiên, 5 dòng CVAT tương ứng đã bị xóa khỏi `audit_log.csv` (`1823b95`); cần bản ghi gốc để kiểm chứng lại các mã E.
- **Ví dụ:** `lo5 / s01f18`, `p9` (`pp_id=338`, Car `28,0 m`, `score=0,92`, `0 pts`, box ma `E6`); `lo5 / s01f18`, `p21` (`pp_id=487`, Pedestrian `14,2 m`, FP); `lo5 / s01f40`, `p29` (`pp_id=634`, Pedestrian `7,0 m`, FP); `lo2 / s01f44`, `p6` (Cyclist, `l=1,46 m`, `h=0,92 m`, lỗi lẻ `E3`).
- **Tác động:** Dù không làm hỏng cả lô như các lỗi `L-*`, các box ma `E6` có `score` cao (tới `0,92`) và FP trên class ít mẫu (`Pedestrian`) vừa tăng công xóa tay, vừa dễ gây báo động nhầm lỗi cả lô khi kiểm định tự động nếu không đối chiếu ảnh camera.
- **Đề nghị:** Đội model bổ sung bộ lọc hậu xử lý loại bỏ dự đoán có `0` điểm LiDAR (hoặc gắn cờ cảnh báo khi `< 5` điểm dù `score` cao), hiệu chỉnh lại confidence calibration cho `Car`/`Pedestrian`, và tăng cường mẫu khó cho `Pedestrian`, `Cyclist`, `Bus`.
- **Đã làm:** P2 đã xuất `ket-qua/lo5_fixed.json` đúng lot JSON; batch sau sửa ghi `lo5=L-NONE`, và `fix_log.csv` ghi xóa 4 box FP. Cần khôi phục bằng chứng CVAT bị xóa khỏi `audit_log.csv` (`1823b95`) trước khi chốt các mã lỗi; P2 giữ nguyên bản gốc `lo2` vì chỉ còn lỗi lẻ của model.
