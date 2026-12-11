# Báo cáo cá nhân · Nguyễn Hữu Đăng (P1)

## Công việc và bằng chứng

| Phần | Kết luận của tôi | Dấu hiệu | Cần xem thêm / việc tiếp theo |
| --- | --- | --- | --- |
| T1 · Frame đo mốc | Pre-label tiết kiệm công so với vẽ tay trên frame Day 24 `s01f11`; tôi chỉnh `p1`, xóa `p8`, thêm Bus bị bỏ sót. | `prelabel_report.md`: công sửa 1,8 so với 14 vẽ từ đầu; tiết kiệm 87,1%. Task 83. | Thời gian lao động tay không được đo. |
| T4 vòng 1 · lo1/lo2 | Cờ script là tín hiệu để mở box; không kết luận từ cờ riêng lẻ. | lo1 sau sửa còn `L-Z` Cyclist `0,314 m` và `L-YAW` `9/35=25,7%`; lo2 có `L-SIZE` Cyclist `8/30=26,7% E3`. | T4 vòng 1 của P1 là rà batch report, không phải mở CVAT. |
| T4 vòng 2 · lo6 | Chưa xác minh trực quan. | Task `D25-DTH-lo6` ID 89 đã tạo và nạp 192 box pre-label; Computer Use desktop không kết nối nên tôi chưa xem camera/point cloud. | Cần mở task trên CVAT, xem box `L-Z`, chọn `dz` theo point cloud rồi ghi log trước khi sửa. |
| T4 vòng 3 · lo5 | Chưa xác minh trực quan sau sửa. | Task `D25-DTH-lo5` ID 88; `lo5_fixed.json` và batch report ghi `L-NONE`; năm dòng audit cũ bị xóa nên thiếu dấu vết các lượt P4. | Xem 2 box khác trên CVAT; P4/P3 cần khôi phục mã cho 3 Pedestrian FP từ bằng chứng thật. |
| Cảnh báo script nghi nhầm | `lo2/Car` có `49,2%` ngoài Bảng 4.3 nhưng `E3=1,6%`; không nên xem hai tỷ lệ là cùng một kiểu lỗi. | `batch_report.json`, ghi chú T3 của P1. | Cần dùng CVAT/QC để kiểm box đại diện trước khi chốt. |
| Box tôi định giữ nhưng cuối cùng sửa | `s01f11/p1` Car cần chỉnh vị trí/hướng/kích thước trước khi giữ; `s01f11/p8` bị xóa và Bus bị thiếu thì phải thêm. | `prelabel_report.md` ghi thao tác trong task 83 và cost. | Bài học là xem vị trí/hướng trước khi quyết định giữ box. |

## Một điều tôi đổi hoặc còn phân vân

Tôi từng xem kết quả batch là bằng chứng mạnh, nhưng cờ có thể nhầm khi mẫu nhỏ hoặc quy tắc dùng chỉ số khác nhau. P1 đã rà lại bản T5 và sửa tổng box thành 1.060 trong 50 m, 1.092 toàn bộ; TK-2 trước sửa 7/17 ngược, 3/17 cùng hướng; sau sửa 3/17 ngược, 7/17 cùng hướng. Tôi chưa thể xác nhận lo6/lo5 bằng hình ảnh trong phiên này.

## Exit ticket

1. Lỗi cả lô lặp cùng một dạng trên nhiều box; ví dụ lo6 có 135 cờ E2 trên 192 box và trung vị `base-ground_z` từ `+0,518` đến `+0,873 m` theo ba class. Một box lẻ E2 chưa đủ để kết luận cả lô.
2. Sau phép `dyaw=+π` cho lo3, tỷ lệ lệch `>135°` giảm `7/17 (41,2%)` xuống `3/17 (17,6%)`, cùng hướng `<45°` tăng `3/17` lên `7/17`. Cần kiểm trên hai box khác và camera trước khi khóa.
3. Nếu chỉ có 7 box đủ điều kiện QC, chọn Hold, ghi `qc_shortfall` vào `diagnosis.json`, giữ Hold tới lúc có bằng chứng bổ sung.

Ghi chú: phần tự kiểm tra sau T7 cần cập nhật sau khi Coach công bố đáp án.
