# Pre-label có tiết kiệm công không · Nhóm DTH

Frame Day 24 đã đo: `s01f11` · CSV đối chiếu: `local/day24_v1.csv` (chép từ Day 24 `local/ref_L1.csv`) · model: Day 14, cấu hình `best_config.json` của MSSV 2A202603300.

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản nhóm sửa trên CVAT | 12 | 1 | 1 | 1 | 1,8 |
| pre-label → Day 24 v1 | 8 | 2 | 4 | 1 | 3,2 |
| bản nhóm sửa → Day 24 v1 | 10 | 1 | 3 | 0 | 1,4 |

Trong 10 box đầu: giữ 8, sửa 1, xóa 1; thêm 1 Bus bị bỏ sót. Chi phí cho lượt xử lý là 1,8. Vẽ mới toàn bộ 14 box tốn 14; chi phí pre-label → bản nhóm sửa là 1,8 (tiết kiệm 87,1%). So với CSV Day 24 v1, pre-label có chi phí 3,2 (tiết kiệm 70,9%). Thời gian lao động thực tế không được ghi trong phiên này.

## Dấu hiệu từ script và ảnh tổng hợp

- Một cảnh báo cụ thể: `E3` tại `s01f11/p6` (Car), chiều dài dự đoán 3,167 m, thấp hơn dải Car ở Bảng 4.3; cần đối chiếu box trong CVAT trước khi sửa.
- Một lỗi script có thể bỏ sót: CSV tham chiếu có một Bus ở `s01f11`, nhưng pre-label không có box Bus tương ứng. Các luật chạy trên box có sẵn không tự phát hiện vật bị bỏ sót.

## 3 box tạm tin từ ảnh tổng hợp

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---:|---|
| s01f11 | p1 | Car | 0,9565 | Xe gần, hình xe và cuboid trùng nhau trên camera. |
| s01f11 | p2 | Car | 0,9414 | Xe trong làn nhìn thấy rõ, hướng và vị trí khớp ảnh. |
| s01f11 | p4 | Car | 0,9199 | Xe gần nhìn thấy rõ trên camera; cần kiểm lại kích thước trong CVAT. |

## 3 box cần kiểm kỹ

| Frame | box_id | Class | pp_score | Vì sao chưa tin |
|---|---|---|---:|---|
| s01f11 | p10 | Car | 0,6455 | Điểm thấp hơn các xe gần; cần xác nhận vật thể và kích thước trên camera. |
| s01f11 | p12 | Car | 0,5804 | Xe rất xa, box nhỏ trên ảnh; dễ nhầm nền hoặc bỏ sót vật. |
| s01f11 | p14 | Cyclist | 0,5392 | Điểm thấp nhất; chưa nhìn rõ người/xe đạp trên ảnh tổng hợp. |

Tạm tin xe gần có hình dạng rõ; chưa tin các box xa hoặc điểm thấp cho đến khi xem camera và góc nhìn bên trong CVAT.

## Còn thiếu để khóa T1

Đã tạo task CVAT `D25-DTH-T1-s01f11` (ID 83 trên CVAT máy cá nhân), nạp 14 pre-label và cập nhật annotation: giữ 8 box đầu, sửa hướng/kích thước/vị trí của `pp_id=1`, xóa box sai `pp_id=8`, thêm Bus bị bỏ sót. Đã xuất job 83 và chạy ba phép tính cost. Các sửa trong phiên này được đối chiếu với CSV tham chiếu Day 24 của L1; thời gian lao động tay không được đo.
