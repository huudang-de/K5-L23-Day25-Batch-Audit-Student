# Báo cáo lỗi model · Nhóm DTH

## 1. Tóm tắt

Trong 6 lô pre-label (`lo1`–`lo6`, tổng **1.060 box trong bán kính 50 m** trên 1.092 box toàn bộ), batch script và các lượt CVAT còn dấu vết nhận diện **4 lô có cờ lỗi cả lô** (`lo1`: `L-XY`; `lo3`: `L-YAW`; `lo4`: `L-SIZE`; `lo6`: `L-Z`). Batch sau sửa cho `lo3`, `lo4`, `lo5` là `L-NONE`; các dòng CVAT lo5 cũ P4 dùng để xác nhận FP đã bị xóa khỏi audit log (`1823b95`), nên cần phục hồi bằng chứng gốc trước khi chốt mã FP. Nhóm đã sửa thành công bằng `scripts/fix_lot.py` cho **`lo1`** (`dx=-0,35, dy=+0,35 m`, `E6` `18 → 5`, median XY Cyclist `0,316 → 0,108 m`), **`lo3`** (`--class Cyclist --dyaw +3,1416`, `L-NONE`, yaw ngược `41,2% → 17,6%`) và **`lo4`** (`--class Car --scale-l/w/h 1,1765 --keep-base`, `L-NONE`, cờ `E3` `48 → 1`). Lô **`lo6`** còn cờ `L-Z` (`135` cờ `E2`) và chưa có phép sửa `dz` hay xác minh CVAT.

## 2. Lỗi theo class × khoảng cách × batch

Số liệu dưới dạng `số box có cờ / tổng box (chi tiết mã cờ từ flags.csv)` trong bán kính ngang `≤ 50 m` trên bản pre-label gốc (tổng 516 dòng cờ `E2/E3/E6` trong `ket-qua/flags.csv`), kết hợp chỉ số cấp lô từ `ket-qua/batch_report.json` và xác nhận CVAT trong `ket-qua/audit_log.csv`.

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 (E2:9, E6:2) | 22/55 (E2:18, E3:1, E6:6) | 24/57 (E2:23, E6:4) | `flags.csv`, `batch_report.json` (`L-XY`), `audit_log.csv` d.2–5,11–12 |
| lo1 | Cyclist | 7/9 (E2:7) | 23/35 (E2:21, E6:2) | 8/25 (E2:7, E6:2) | `flags.csv`, `batch_report.json` (`med_xy=0,316 m`), `fix_log.csv` |
| lo1 | Pedestrian | 0/1 (-) | 2/3 (E2:2, E3:1, E6:1) | 4/5 (E2:3, E6:1) | `flags.csv`, `batch_report.json` (`med_xy=0,352 m`) |
| lo2 | Car | 1/17 (E2:1) | 3/17 (E2:3) | 4/27 (E2:3, E3:1) | `flags.csv`, `audit_log.csv` d.10 (Car OK) |
| lo2 | Cyclist | 0/3 (-) | 5/16 (E2:4, E3:4) | 4/11 (E2:1, E3:4) | `flags.csv`, `batch_report.json` (`e3=26,7%`), `audit_log.csv` d.6–8 |
| lo2 | Pedestrian | 1/3 (E2:1) | 0/5 (-) | 1/5 (E2:1, E6:1) | `flags.csv`, `batch_report.json` |
| lo2 | Truck | 0/3 (-) | 1/3 (E2:1) | 0/2 (-) | `flags.csv`, `audit_log.csv` d.9 (Truck OK) |
| lo2 | Bus | 0/0 (-) | 0/0 (-) | 1/2 (E3:1) | `flags.csv` (mẫu nhỏ `n=2`) |
| lo3 | Car | 4/31 (E2:3, E3:1) | 6/43 (E2:5, E6:2) | 23/64 (E2:22, E6:2) | `flags.csv`, `batch_report.json` |
| lo3 | Cyclist | 4/9 (E2:4) | 5/15 (E2:5) | 6/14 (E2:6) | `flags.csv`, `batch_report.json` (`L-YAW 7/17=41,2%`), `audit_log.csv` d.18–21 |
| lo3 | Pedestrian | 0/0 (-) | 1/3 (E2:1) | 2/4 (E2:1, E3:1) | `flags.csv` |
| lo4 | Car | 17/28 (E2:10, E3:15) | 24/51 (E2:14, E3:18, E6:4) | 24/56 (E2:12, E3:15, E6:5) | `flags.csv` (`48/135` E3), `batch_report.json` (`L-SIZE`), `audit_log.csv` d.22–24 |
| lo4 | Cyclist | 3/4 (E2:3) | 10/16 (E2:10) | 1/10 (E2:1) | `flags.csv` (`0` E3), `audit_log.csv` d.25 (đối chứng OK) |
| lo4 | Pedestrian | 0/0 (-) | 0/2 (-) | 2/3 (E2:2, E3:1) | `flags.csv` (mẫu nhỏ `n=5`) |
| lo5 | Car | 8/29 (E2:8) | 17/36 (E2:13, E6:8) | 16/58 (E2:15, E6:2) | `flags.csv`, `fix_log.csv`; các dòng audit CVAT lo5 không còn trong `audit_log.csv` sau commit `1823b95` |
| lo5 | Cyclist | 3/4 (E2:3) | 9/24 (E2:9) | 6/21 (E2:6) | `flags.csv`, `batch_report.json` (`med_gdiff=0,026 m`) |
| lo5 | Pedestrian | 2/2 (E2:2, E3:1) | 3/6 (E2:3, E3:1) | 2/2 (E2:2, E3:1) | `flags.csv`, `batch_report.json` (`n=10`); P4 từng ghi nhận 3 box FP nhưng các dòng CVAT lo5 đã bị xóa khỏi `audit_log.csv` (`1823b95`) |
| lo6 | Car | 29/32 (E2:29, E6:1) | 32/51 (E2:32, E6:3) | 32/45 (E2:30, E6:4) | `flags.csv` (`91/128` E2), `batch_report.json` (`L-Z +0,518 m`) |
| lo6 | Cyclist | 9/9 (E2:9) | 25/31 (E2:25) | 6/19 (E2:6) | `flags.csv` (`40/59` E2), `batch_report.json` (`L-Z +0,555 m`) |
| lo6 | Pedestrian | 0/0 (-) | 2/3 (E2:2) | 2/2 (E2:2) | `flags.csv` (`4/5` E2), `batch_report.json` (`L-Z +0,873 m`) |

**Nhận xét theo khoảng cách:**
- Ở các lô không có lỗi độ cao (`lo2`, `lo3`, `lo5`), tỷ lệ cờ `E2` và `E6` tăng rõ ở vùng xa **`30–50 m`** (ví dụ `lo3/Car`: `3/31 = 9,7%` ở `<15 m` tăng lên `22/64 = 34,4%` ở `30–50 m`) do điểm LiDAR thưa và mặt đất dốc khó ước lượng `ground_z`.
- Ngược lại, ở các lô có lỗi cả lô, bất thường xuất hiện **ngay từ tầm rất gần `< 15 m`**: `lo4/Car` dính `15/28 = 53,6%` cờ `E3` ngay ở `< 15 m`; `lo6/Car` dính `29/32 = 90,6%` và `lo6/Cyclist` dính `9/9 = 100%` cờ `E2` ngay ở `< 15 m`.

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | quy trình | Toàn bộ 220 box ở cả 3 class (`Car`, `Cyclist`, `Pedestrian`) cùng dịch hằng số theo mặt bằng XY (`dx=-0,35, dy=+0,35 m`); dịch ngược lại làm giảm `E6` từ `18 → 5`, tổng điểm trong box tăng `29.592 → 44.543` và `audit_log.csv` d.2–5,11–12 xác nhận lỗi hệ thống ở bước xuất/chuyển hệ tọa độ pre-label. |
| lo2 | model | Không có lỗi cả lô đồng nhất (`Car` `4,39 × 1,83 × 1,56 m`, `E3=1,6%`; `Truck` và `Car` kiểm chứng `OK` ở `audit_log.csv` d.9–10). Ba box `Cyclist` bị `E3` (`s01f05/p3, p5`, `s01f44/p6`) lệch kích thước không cùng chiều/tỷ lệ → sai số lẻ tự nhiên của model. |
| lo3 | quy trình | Chỉ riêng toàn bộ 38 box `Cyclist` bị đảo ngược yaw `+180°` (`7/17 = 41,2%` lệch `>135°` so với `Car` trong `8 m`), trong khi `Car` đúng hướng; `audit_log.csv` d.18–21 xác nhận 4/4 `Cyclist` quay ngược trên camera và phép `--dyaw +3,1416` đưa lô về `L-NONE` (`3/17 = 17,6%`). Đây là lỗi quy ước hướng / hậu xử lý riêng class `Cyclist` trong quy trình xuất lô. |
| lo4 | quy trình | Chỉ riêng toàn bộ 135 box `Car` bị co nhỏ đồng đều ~`0,85×` trên cả 3 chiều (`3,54 × 1,49 × 1,27 m`, `100%` ngoài Bảng 4.3, `48` cờ `E3`), trong khi đáy box vẫn sát mặt đất (`med(p05-bot)=-0,006 m`) và `Cyclist` hoàn toàn bình thường (`0` cờ `E3`, đối chứng `s02f06/p29` `OK` ở `audit_log.csv` d.25). Phép phóng `1,1765×` + `--keep-base` đưa `E3` từ `48 → 1` và nóc xe khớp LiDAR (`-0,100 m`). |
| lo5 | model | `Car` và `Cyclist` không lệch cả lô (`med_gdiff` `+0,143 m` và `+0,026 m`, `0` cờ `E3`). P4 từng ghi nhận các cờ `L-Z`/`L-SIZE` trên `Pedestrian` (`n=10`) và cờ `E6` ở `Car` (`s01f18/p9`, `score=0,92`, `0 pts`) là FP lẻ; `fix_log.csv` ghi xóa 4 box, nhưng các dòng CVAT làm bằng chứng đã bị xóa khỏi `audit_log.csv` (`1823b95`), nên chưa thể kiểm chứng độc lập từ repo hiện tại. |
| lo6 | cảm biến | Toàn bộ 3 class (`Car` `+0,518 m`, `Cyclist` `+0,555 m`, `Pedestrian` `+0,873 m`) bị nâng cao đồng loạt so với mặt đất ngay cả ở `< 15 m` (`29/32` Car và `9/9` Cyclist bị `E2`, tổng `135` cờ `E2` trong `flags.csv`), cho thấy sai lệch hiệu chuẩn cao độ `z` / mặt phẳng nền khi đồng bộ cảm biến (hoặc quy trình áp sai offset `z` cho cả lô). |

## 4. So với Day 24

Đối chiếu trực tiếp với mốc Day 24 và kết quả T1 trên frame `s01f11` (`ket-qua/prelabel_report.md`, đối chiếu `ref_L1.csv` và `checks.py` Day 24):

1. **Bỏ sót vật thật (`E5`) trên class hiếm (`Bus`, `Truck`):** Ở T1 (`s01f11`), nhãn chuẩn Day 24 có 1 `Bus` nhưng pre-label PointPillars Day 14 bỏ sót hoàn toàn (cost thêm box = `1,0`), và các luật chạy trên box sẵn có (`checks.py` Day 24 cũng như `batch_checks.py` Day 25) không tự bắt được vật bị bỏ sót. Sang 6 lô Day 25, điểm yếu tương tự lặp lại: `5/6` lô (`lo1, lo3, lo4, lo5, lo6`) có `0` box `Truck` và `0` box `Bus` (chỉ riêng `lo2` có `8` Truck và `2` Bus).
2. **Sai kích thước (`E3`) & ước lượng box ở vùng xa / điểm tin cậy thấp:** Ở T1 Day 24, `checks.py` bắt `s01f11/p6` (`Car`, dài `3,167 m` nhỏ hơn dải Bảng 4.3), đồng thời các box xa (`p10`, `p12`) và `Cyclist` điểm thấp (`p14`, `score=0,539`) là vùng khó tin cậy nhất. Ở Day 25, xu hướng nền của PointPillars dự đoán `Car` hơi ngắn sát mép dưới `3,8 m` lặp lại trên cả 6 lô (`30,9%–49,2%` ngoài Bảng 4.3 dù chưa vượt `±15%` E3 ở các lô sạch), còn các box ma `E6` (`lo5/s01f18:p9` dù `score=0,92`, 3 Pedestrian FP ở `lo5`) và cờ `E2` lẻ vẫn tập trung mạnh ở vùng trung bình–xa (`15–50 m`).
3. **Khác biệt bản chất giữa lỗi người gán Day 24 và lỗi cả lô Day 25:** Ở Day 24, lỗi người gán (lệch yaw `E1` ở `p4, p5, p8, p11`, lệch đáy `E2` lẻ hay sót box `E5`) xảy ra rải rác từng box do thao tác tay hoặc bị che khuất. Ngược lại, ở Day 25, 4 lô lỗi (`lo1`, `lo3`, `lo4`, `lo6`) xuất hiện **lỗi hệ thống lặp đồng loạt** trên hàng chục đến hàng trăm box theo cùng một phép biến đổi (dịch XY, lật yaw `+π`, co kích thước `0,85×`, nâng cao độ `z`), làm hỏng cả lô ngay từ khoảng cách `< 15 m` nhưng sửa nhanh được bằng 1 phép biến đổi hàng loạt.

## 5. Chưa xem

- **`lo6` (cả 3 class):** Batch report chỉ rõ `L-Z` (`135` cờ `E2`) và `L-YAW` (`10/27 = 37,0%`); P1 chưa xem góc nhìn bên trên CVAT và chưa áp `fix_lot.py --dz`. Task D25 lo6 đã tạo (ID 89), nhưng chưa có review box.
- **Xác minh vòng 3 độc lập:** P2 đã mở 2 box Car xác minh `lo1_fixed.json`, nhưng chưa kiểm Cyclist có cờ `L-Z` mới (`0,314 m`) và `L-YAW` (`25,7%`). `lo3_fixed.json`/`lo4_fixed.json` vẫn chờ P4 kiểm 2 box khác mỗi lô. `lo5_fixed.json` đã được P2 xuất lại đúng định dạng (`6eb3b14`), nhưng P1 chưa xác minh trực quan do Computer Use desktop không khởi tạo được; không thay review CVAT bằng kết quả suy đoán.
- **Vùng bị che khuất / lỗi `E5` (thiếu box) và `E8` (occluded) trên diện rộng:** Script chỉ đo trên box có sẵn và ngân sách 40 lượt soi không đủ rà toàn bộ vật bị bỏ sót trên cả 36 frame; phần này sẽ được kiểm tra bổ sung ở mẫu QC ngẫu nhiên `≥ 60` box (T6) trong bán kính `50 m`.
- **Các box ngoài bán kính `50 m` và class mẫu rất nhỏ (`lo2/Bus n=2`, `lo4/Pedestrian n=5`, `lo6/Pedestrian n=5`):** Ngoài phạm vi chấm chính (`≤ 50 m`) hoặc chưa đủ cỡ mẫu để kết luận lỗi cả lô.
