# Báo cáo cá nhân · Nguyễn Hữu Đăng (P1)

## Công việc và bằng chứng

| Phần | Kết luận của tôi | Dấu hiệu | Cần xem thêm / việc tiếp theo |
| --- | --- | --- | --- |
| T1 · Frame đo mốc | Pre-label tiết kiệm công so với vẽ tay trên frame Day 24 `s01f11`; tôi chỉnh `p1`, xóa `p8`, thêm Bus bị bỏ sót. | `prelabel_report.md`: công sửa 1,8 so với 14 vẽ từ đầu; tiết kiệm 87,1%. Task 83. | Thời gian lao động tay không được đo. |
| T4 vòng 1 · lo1/lo2 | Cờ script là tín hiệu để mở box; không kết luận từ cờ riêng lẻ. | lo1 sau sửa còn `L-Z` Cyclist `0,314 m` và `L-YAW` `9/35=25,7%`; lo2 có `L-SIZE` Cyclist `8/30=26,7% E3`. | T4 vòng 1 của P1 là rà batch report, không phải mở CVAT. |
| T4 · lo5 pass 3 | Mở lại hai Pedestrian FP trong CVAT và so camera/point cloud; xác nhận không có người tương ứng, mã E6 và box đã bị xóa khỏi `lo5_fixed.json`. | Ghi thêm hai lượt pass 3 vào `audit_log.csv`; dùng 2 lượt dự phòng chung. Box `s05f19:p7` vẫn dựa trên ghi nhận gốc P4 vì không thể tái định danh trên task hiện tại. | T4 tổng 26/40; còn lượt audit lo6 và một phần xác minh vòng 3 chưa hoàn tất. |
| T4 · lo6 | Dùng ứng viên `lo6_fixed.json` với `dz=-0,58 m`; batch bỏ L-Z nhưng còn L-YAW 10/27 (37%). QC trực quan 11 box sau sửa đã làm, nhưng không tính là audit T4. | Đã giữ lo6 ở Rework và ghi phép sửa vào `fix_log.csv`. | Cần thêm audit T4 và xử lý yaw Cyclist còn lại trước khi có thể Release. |
| T4 · bằng chứng còn thiếu | Nhật ký lo5 đã khôi phục 5 lượt của P4; P1 mở lại và xác nhận E6 cho hai Pedestrian FP. Box `s05f19:p7` chưa thể tái định danh trên task CVAT hiện tại. | `audit_log.csv` có 26/40 lượt; QC 60 box riêng biệt không tính thay lượt audit. | Còn thiếu audit lo6 và một phần xác minh vòng 3. |
| Cảnh báo script nghi nhầm | `lo2/Car` có `49,2%` ngoài Bảng 4.3 nhưng `E3=1,6%`; không nên xem hai tỷ lệ là cùng một kiểu lỗi. | `batch_report.json`, ghi chú T3 của P1. | Cần dùng CVAT/QC để kiểm box đại diện trước khi chốt. |
| Box tôi định giữ nhưng cuối cùng sửa | `s01f11/p1` Car cần chỉnh vị trí/hướng/kích thước trước khi giữ; `s01f11/p8` bị xóa và Bus bị thiếu thì phải thêm. | `prelabel_report.md` ghi thao tác trong task 83 và cost. | Bài học là xem vị trí/hướng trước khi quyết định giữ box. |

## Một điều tôi đổi hoặc còn phân vân

Tôi từng xem kết quả batch là bằng chứng mạnh, nhưng cờ có thể nhầm khi mẫu nhỏ hoặc quy tắc dùng chỉ số khác nhau. P1 đã rà lại bản T5 và sửa tổng box thành 1.060 trong 50 m, 1.092 toàn bộ; TK-2 trước sửa 7/17 ngược, 3/17 cùng hướng; sau sửa 3/17 ngược, 7/17 cùng hướng. Tôi đã mở lại CVAT xác nhận hai FP lo5; lo6 có 11 box được xem ở vòng QC nhưng audit T4 vẫn thiếu.

## Exit ticket

1. Lỗi cả lô lặp cùng một dạng trên nhiều box; ví dụ lo6 có 135 cờ E2 trên 192 box và trung vị `base-ground_z` từ `+0,518` đến `+0,873 m` theo ba class. Một box lẻ E2 chưa đủ để kết luận cả lô.
2. Sau phép `dyaw=+π` cho lo3, tỷ lệ lệch `>135°` giảm `7/17 (41,2%)` xuống `3/17 (17,6%)`, cùng hướng `<45°` tăng `3/17` lên `7/17`. Cần kiểm trên hai box khác và camera trước khi khóa.
3. Nếu chỉ có 7 box đủ điều kiện QC, chọn Hold, ghi `qc_shortfall` vào `diagnosis.json`, giữ Hold tới lúc có bằng chứng bổ sung.

Ghi chú: phiên làm việc không có đáp án Coach; nhóm tự phản biện theo dữ liệu trong repo và không khẳng định đã so sánh với Coach.
