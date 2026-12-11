# Kế hoạch kiểm định · Nhóm DTH

## 1. Giả thuyết và cách bác bỏ

- **H1 · L-Z:** Có ít nhất một cặp lô/class có từ 5 box trở lên mà trung vị đáy box lệch quá 0,25 m so với mốc tham chiếu trong README. Bác bỏ nếu mọi cặp đủ mẫu đều lệch không quá 0,25 m.
- **H2 · L-SIZE:** Có ít nhất một lô/class có từ 10 box trở lên mà hơn 20% box nằm ngoài khoảng kích thước hợp lý ở Bảng 4.3. Bác bỏ nếu mọi cặp đủ mẫu có tỷ lệ không quá 20%; class ít box chỉ ghi nhận, không kết luận từ mẫu nhỏ.
- **H3 · L-XY:** Có ít nhất một lô/class có từ 10 box trở lên mà trung vị khoảng cách giữa tâm box và trọng tâm điểm LiDAR bên trong box vượt 0,3 m. Bác bỏ nếu mọi cặp đủ mẫu có trung vị không quá 0,3 m; loại box có dưới 5 điểm khỏi phép đo và ghi riêng cảnh báo E6.
- **H4 · L-YAW:** Trong một lô, hơn 20% cyclist có xe Car gần nhất trong 8 m quay lệch trên 135°. Bác bỏ nếu tỷ lệ không quá 20%; đây chỉ là dấu hiệu, cần xem camera ở ít nhất 2 frame trước khi kết luận.

Các ngưỡng là quy tắc sàng lọc đã định trước; kết luận lỗi cả lô còn cần box mở xác nhận và so sánh với các lô khác của cùng model.

## 2. Thống kê sẽ tính

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (z − h/2) | Mỗi lô và class có n ≥ 5 | Mốc đáy trong README | Lệch tuyệt đối > 0,25 m |
| Trung vị dài/rộng/cao; tỷ lệ box trong Bảng 4.3 | Mỗi lô và class | Bảng 4.3 trong README | > 20% ngoài bảng, chỉ kết luận khi n ≥ 10 |
| Trung vị chênh đáy box với mặt đất quanh box | Mỗi lô và class | ground_z từ vòng điểm LiDAR | > 0,30 m |
| Trung vị khoảng cách tâm box đến tâm điểm trong box | Mỗi lô và class | 0 m; đối chiếu điểm LiDAR | > 0,30 m, với box có ≥ 5 điểm |
| Tỷ lệ Cyclist quay ngược so với Car gần nhất trong 8 m | Mỗi lô | Các Cyclist đủ điều kiện | > 20%; yaw lệch > 135°, xác minh camera ≥ 2 frame |
| Tỷ lệ cảnh báo từng mã E1–E8 | Mỗi lô và class | Các lô còn lại | Điều tra khi tập trung bất thường ở một lô/class; không tự kết luận lỗi cả lô |

## 3. Ngân sách 40 lần mở box

Hiện chưa mở box nào thuộc sáu lô này. T1 dùng một frame Day 24 riêng; nếu phát sinh mở box thuộc lo1–lo6 thì cập nhật cột T1 trước khi bắt đầu T4.

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng tối đa |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 4 | 2 | 0 | 6 |
| lo2 | 0 | 4 | 2 | 0 | 6 |
| lo3 | 0 | 4 | 2 | 0 | 6 |
| lo4 | 0 | 4 | 2 | 0 | 6 |
| lo5 | 0 | 4 | 2 | 0 | 6 |
| lo6 | 0 | 4 | 2 | 0 | 6 |
| Dự phòng chung | 0 | 0 | 0 | 4 | 4 |
| **Cộng** | **0** | **24** | **12** | **4** | **40** |

**Cách chọn:** mỗi lô mở tối đa 4 box vòng 2: tối đa 2 box có cảnh báo mạnh, ưu tiên khác frame/class nếu có; phần còn lại chọn ngẫu nhiên có seed và phân tầng theo class. Sau khi sửa, mở ít nhất 2 box khác để xác minh. Giữ 4 lượt dự phòng chung để xác nhận tối đa 3 box bổ sung cho lô nghi lỗi hàng loạt; chỉ dùng khi có lý do và ghi vào nhật ký. Không vượt tổng 40 lượt.

## 4. Điều kiện dừng và kết luận

- Khi script cảnh báo, mở 4 box theo kế hoạch. Nếu ít nhất 3 box trong cùng class có cùng lỗi lặp lại, có thể dùng tối đa 3 lượt dự phòng để xác nhận; phải xem góc nhìn bên/camera khi phù hợp.
- Không kết luận lỗi cả lô chỉ từ cảnh báo script hoặc vài box. Cần chỉ số vượt ngưỡng, lỗi lặp trên cùng class và độ lệch rõ so với các lô khác; nếu không đủ bằng chứng thì chọn Hold.
- Nếu không có cảnh báo cả lô, vẫn xem các box ngẫu nhiên đã phân bổ; ghi lỗi lẻ thành phiếu lỗi, không nâng thành lỗi cả lô.
- Sau phép sửa, chạy lại script và xác minh bằng hai box khác. Nếu lỗi lặp vẫn còn và có bằng chứng định lượng, cân nhắc Rework; nếu sửa đạt thì Release, lỗi chung của model ghi vào báo cáo model.

## 5. Thay đổi sau khóa

- 16:14 · Rà soát P1 trên `47e4cb6`: ghi nhận code T3 hiện khác một số ngưỡng/cách đo trong kế hoạch gốc; đây là ghi nhận sai khác, **chưa được xem là cả nhóm đã duyệt sửa giả thuyết**. Xem chi tiết và việc cần P2/P3 xác nhận trong `script_note.md`. Trước checkpoint `script`, P2 cần xác nhận giữ các thay đổi này hay chỉnh code để khớp kế hoạch; nếu giữ, cả nhóm cần chốt lý do và đánh giá tác động trước khi diễn giải cờ batch.
- thay đổi 16:36: giữ bộ lọc điều chỉnh trong `src/batch_checks.py` (vẫn ghi đầy đủ số đo gốc `h1_ref_diff`, `out_table43_ratio`, `median_xy_dist` vào `evidence`) vì thực nghiệm chạy ngưỡng H1/H2/H3 nguyên văn tạo cảnh báo nhầm diện rộng: (1) `L-Z` ưu tiên `|median(base - ground_z)| > 0,30 m` (có sẵn ở Bảng 2) thay vì chỉ `REF_BASE > 0,25 m` vì địa hình dốc làm `lo1/lo3/lo4` báo nhầm trong khi `ground_diff` chỉ `0,005–0,213 m`, và `REF_BASE` bỏ sót `lo5/Pedestrian` (`ground_diff=0,494 m`); (2) `L-SIZE` dùng `e3_ratio > 20%` hoặc `out_table43_ratio > 80%` vì ngưỡng thô `> 20%` ngoài Bảng 4.3 bật cờ `Car` ở cả 6/6 lô (`30,9%–49,2%`) do model dự đoán `Car` hơi gọn (`~4,0 m`) trong khi `E3` ở 5/6 lô chỉ `0%–1,6%`; (3) `L-XY` giữ ngưỡng `0,30 m` cho `Cyclist`/`Pedestrian` nhưng lọc `Car`/`Truck`/`Bus` bằng `|median_dv| > 0,30 m` hoặc `median_xy_dist > 1,35 m` vì 6/6 lô đều có `median_xy_dist_car = 0,88–1,23 m` do LiDAR chỉ quét mặt gần thân xe; (4) `L-YAW` thêm ngưỡng mẫu tối thiểu `n_cyclist_near_car >= 5` để tránh kết luận trên mẫu quá nhỏ (như `lo2` chỉ có `n=3`).
