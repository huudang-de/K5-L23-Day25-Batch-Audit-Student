# Báo cáo cá nhân Day 25 · P4

Bạch Đăng Ngọc Tuấn · MSSV 2A202603314 · DTH · L2B

| Phần | Kết quả và bằng chứng | Việc còn lại |
| --- | --- | --- |
| T1 · s01f11 | Báo cáo nhóm ghi công sửa 1,8 so với 14 nếu vẽ mới. Model bỏ sót 1 Bus. | Thêm nhận xét cá nhân. |
| T4 vòng 1 · lo6 | Dấu hiệu L-Z gồm 135 cảnh báo E2. Chênh đáy trung vị +0,518 m cho Car, +0,555 m cho Cyclist và +0,873 m cho Pedestrian. | P1 xác minh góc nhìn bên trước khi chốt phép dịch. |
| T4 vòng 2 · lo5 | TK-5 ghi 5 lượt mở: 1 Car đối chứng và 4 box ma. Bản sửa và task CVAT 56 đều có 178 box, giảm từ 182. Bốn pp_id bị xóa là 338, 487, 634 và 885. | Đã khôi phục đủ 5 dòng và mức lỗi gốc. Ba mã FP Pedestrian chờ xác nhận. |
| T4 vòng 3 · lo3, lo4 | Tỷ lệ Cyclist có dấu hiệu quay ngược ở lo3 giảm từ 7/17 xuống 3/17. Cờ E3 của Car ở lo4 giảm từ 48 xuống 1. | Đối chiếu JSON: đúng phép xoay trên 38/38 Cyclist, đúng hệ số và giữ đáy trên 135/135 Car. Chờ xác minh hai box khác mỗi lô trong CVAT. |
| Cảnh báo có thể nhầm | lo5 gắn L-Z/L-SIZE cho Pedestrian khi có 10 box. TK-5 ghi 3 trong số đó là box ma. | So sánh với bản cuối và ghi ảnh hưởng của cỡ mẫu nhỏ. |
| Box cần xem lại | lo5/s01f18/p9, pp_id=338 là Car có score 0,92. TK-5 ghi 0 điểm LiDAR và xác nhận box ma. | Thêm nhận xét cá nhân về quyết định ban đầu. |

Sau T7, bổ sung điều mình bỏ sót, bằng chứng mới và lý do giữ hay đổi quyết định.

## Exit ticket

1. Lỗi cả lô lặp cùng kiểu trên nhiều box trong cùng phạm vi. L-SIZE ở lo4 ảnh hưởng đến 135 Car với kích thước trung vị 3,54 × 1,49 × 1,27 m trước sửa. lo5/s01f18/p9 là một lỗi E6 riêng lẻ.
2. Giữ phép sửa khi chỉ số lỗi giảm và các box khác cũng khớp vật. Ở lo4, hệ số 1,1765 kèm giữ đáy làm cờ E3 giảm từ 48 xuống 1 trong 135 Car. Kiểm tra pp_id 419 và 499 trên bản sửa, đối chiếu hông, nóc và đáy với cụm điểm. Hoàn tác nếu phép sửa làm lô xấu hơn.
3. Nếu còn 7 box đủ điều kiện trong 50 m, kiểm cả 7, chọn Hold và ghi qc_shortfall cho lô đó trong ket-qua/diagnosis.json. Bù mẫu từ các lô khác nếu có thể.
