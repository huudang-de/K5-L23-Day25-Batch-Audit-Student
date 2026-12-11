# Quyết định ban đầu cho 6 lô · Nhóm DTH

Seed QC: `random.seed("DTH")` · mẫu 60 box (10/lô, lo5 13 và lo6 11 theo worklist đã rút; các lô được lấy đủ số box đã chọn). Đánh giá trên các tệp cuối liệt kê trong `diagnosis.json`.

| Batch | Quyết định | Tín hiệu sau sửa | Lỗi chính trong mẫu | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---|---|
| lo1 | Rework | L-Z và L-YAW còn bật | 5 E6 nặng/10; thêm 2 E3 nhẹ | quy trình | Batch còn Cyclist `ground_diff=0.314 m`, yaw ngược `9/35=25.7%`; QC `E6=5/10`. Phép XY giảm E6 `18→5`, nhưng không xử lý các tín hiệu còn lại. |
| lo2 | Rework | L-SIZE còn bật | 4 E6 nặng + 2 E3 chính + 1 E3 nặng/8 | model | Cờ tập trung ở Cyclist: E3 `8/30=26.7%`; mẫu QC có `E6=4/8`, `E3=3/8`. Không áp sửa cả lô khi chưa có phép biến đổi nhất quán. |
| lo3 | Rework | Batch sau sửa L-NONE | 6 E6 nặng/10 | model | Sửa yaw toàn bộ Cyclist đưa batch từ L-YAW về L-NONE, nhưng QC trên file cuối cho `E6=6/10`; đây là lỗi box còn lại, chưa đủ cơ sở phát hành theo luật QC. |
| lo4 | Rework | Batch sau sửa L-NONE | 4 E6 nặng/8; 1 E2 nhẹ/8 | model | Phóng Car `1.1765×` giảm E3 `48→1` và batch về L-NONE; QC vẫn có `E6=4/8`, vượt ngưỡng lặp 30%. |
| lo5 | Release | L-NONE | 1 E2 chính/13 | model | Đã bỏ 4 box FP/E6; batch sạch. QC còn một lỗi E2 chính, không lặp thành lỗi lô. |
| lo6 | Rework | L-YAW còn bật; L-Z đã hết | 3 E1 chính/11 và 3 E2 nhẹ/11 | quy trình | Dịch Z `-0.58 m` gỡ 135 cờ E2 batch, nhưng yaw còn `10/27=37.0%`; QC thấy 3/5 Cyclist có E1 trên các frame đã xem, gồm hai mẫu lệch khoảng 175°. Giữ lại để xử lý yaw theo lớp thay vì phát hành. |

## Luật quyết định

Dùng quy tắc QC trong `scripts/qc_sample.py`: giữ Hold nếu thiếu 8 mẫu/lô; Rework khi một mã lỗi nặng/chính lặp trên hơn 30% mẫu; Release trong trường hợp còn lại. Với lo6, áp dụng Rework vì cờ L-YAW batch vượt 20% và QC xác nhận lỗi trên nhiều frame; đây là quyết định có giải thích khác với gợi ý máy (3/11 tổng mẫu). Cờ batch là tín hiệu sàng lọc, quyết định dựa thêm vào mẫu QC. Mẫu được chấm trên đúng hình học có SHA trong `qc.csv`.

Đây là quyết định ban đầu tại T6. Không có đáp án Coach trong hồ sơ để đối chiếu; phần phản biện là tự rà độc lập, không tự nhận là kết quả Coach.
