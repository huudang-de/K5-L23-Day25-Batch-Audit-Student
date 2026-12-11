# TK-5 · Lỗi model sinh box ma điểm tin cậy cao (E6) và kích thước lệch lẻ ở lo5, lo2

- **Mã:** TK-5
- **Batch:** lo5 (và hiện tượng nền tương tự ở lo2, T1)
- **Mức:** chinh
- **Trạng thái:** bằng chứng audit đã khôi phục và bổ sung; Coach chưa phản hồi
- **Kiểu:** E6
- **Hiện tượng:** Model sinh box ma `lo5/s01f18:p9` với `score=0,92` nhưng `0` điểm LiDAR; P4 ghi nhận ba Pedestrian FP. Audit gốc đã được khôi phục; P1 mở lại CVAT và xác nhận hai Pedestrian box (`s01f18:p21`, `s01f40:p29`) không có người tương ứng. Box `s05f19:p7` được giữ theo ghi nhận FP của P4, nhưng không thể định danh lại trong task CVAT hiện tại. Các cờ Pedestrian lẻ không chứng minh lỗi cả lô.
- **Bằng chứng:** `ket-qua/flags.csv` (`lo5`: `10` cờ `E6` ở Car, `7` cờ `E2` và `3` cờ `E3` trên `10` Pedestrian; `lo2`: `8/30 = 26,7%` cờ `E3` ở Cyclist); `ket-qua/audit_log.csv` hiện lưu lại 5 lượt P4 lo5 và 2 lượt xác minh P1 vòng 3. Hai lượt P1 xác nhận E6 cho `p21`/`p29`; dòng `p7` giữ mã E6 theo ghi chú gốc P4 nhưng chưa xem lại được trên task hiện tại.
- **Ví dụ:** `lo5 / s01f18`, `p9` (`pp_id=338`, Car `28,0 m`, `score=0,92`, `0 pts`, box ma `E6`); `lo5 / s01f18`, `p21` (`pp_id=487`, Pedestrian `14,2 m`, FP); `lo5 / s01f40`, `p29` (`pp_id=634`, Pedestrian `7,0 m`, FP); `lo2 / s01f44`, `p6` (Cyclist, `l=1,46 m`, `h=0,92 m`, lỗi lẻ `E3`).
- **Tác động:** Dù không làm hỏng cả lô như các lỗi `L-*`, các box ma `E6` có `score` cao (tới `0,92`) và FP trên class ít mẫu (`Pedestrian`) vừa tăng công xóa tay, vừa dễ gây báo động nhầm lỗi cả lô khi kiểm định tự động nếu không đối chiếu ảnh camera.
- **Đề nghị:** Đội model bổ sung bộ lọc hậu xử lý loại bỏ dự đoán có `0` điểm LiDAR (hoặc gắn cờ cảnh báo khi `< 5` điểm dù `score` cao), hiệu chỉnh lại confidence calibration cho `Car`/`Pedestrian`, và tăng cường mẫu khó cho `Pedestrian`, `Cyclist`, `Bus`.
- **Đã làm:** P2 đã xuất `ket-qua/lo5_fixed.json` đúng lot JSON; batch sau sửa ghi `lo5=L-NONE`, và `fix_log.csv` ghi xóa 4 box. Audit gốc đã khôi phục; hai Pedestrian FP được P1 mở lại và xác nhận E6. P1 không thể tái định danh box p7 trong task hiện tại, nên dòng đó dựa trên ghi nhận gốc P4. P2 giữ nguyên bản gốc `lo2` vì chỉ còn lỗi E3 lẻ, không đồng nhất.
