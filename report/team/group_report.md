# Báo cáo nhóm · Day 25

- **Mã nhóm:** DTH
- **Lớp / Level:** L2B (`K5-L23-Day25`)
- **Phân công chi tiết:** Xem [TEAM.md](../../TEAM.md) và [CHECKLIST-PHAN-CONG.md](../../CHECKLIST-PHAN-CONG.md)

| Mã vai | Họ và tên | MSSV | Phụ trách chính |
| --- | --- | --- | --- |
| P1 | Nguyễn Hữu Đăng | 2A202603300 | Điều phối, T1/T2, rà công thức/ngưỡng T3, rà số liệu T5, duyệt quyết định T6, tổng hợp T7–T8 |
| P2 | hungnv0903 | 2A202603295 | Chủ sở hữu `src/batch_checks.py`, `scripts/fix_lot.py`, chạy batch trước/sau sửa và xác nhận tệp cuối |
| P3 | Vũ Hữu Hưng | 2A202603306 | Chủ sở hữu `audit_log.csv`, `fix_log.csv`, ngân sách audit; rà `class × lô` T3; T5 báo cáo lỗi model & tickets; báo cáo nhóm T8 |
| P4 | Bạch Đăng Ngọc Tuấn | 2A202603314 | Phân công task/máy cùng P1; rút mẫu & tổng hợp QC T6, `decision.md`, `diagnosis.json`; slide & đóng gói `lock-d25`/`submit-d25` |

---

## 1. Tóm tắt kết quả đo mốc T1 và kiểm soát ngân sách

- **T1 · Đo mốc đối chiếu (`s01f11`, Day 24):** Trên 10 box đầu của frame Day 24 (`task 83`, không tiêu ngân sách 40 lượt của 6 lô Day 25), nhóm giữ `8`, sửa `1` (`pp_id=1`), xóa `1` (`pp_id=8`) và thêm `1` `Bus` bị bỏ sót. Công sửa `pre-label → bản sửa` là **`1,8`** so với vẽ từ đầu `14` (**tiết kiệm `87,1%`**); so với nhãn chuẩn Day 24 v1 là `3,2` (trước sửa) và `1,4` (sau sửa). Chi tiết tại [prelabel_report.md](../../ket-qua/prelabel_report.md).
- **T2 · Kế hoạch & ngân sách:** [audit_plan.md](../../ket-qua/audit_plan.md) đã push trước mốc **15:00** (commit `fb49c81`), phân bổ tối đa **40 lượt soi** (`36` lượt cho 6 lô + `4` dự phòng chung); thay đổi ngưỡng lọc nhiễu T3 đã ghi mục *"Thay đổi sau khóa"* lúc `16:36`.
- **Ngân sách T4 hiện tại:** `audit_log.csv` đang ghi **`24/40` lượt mở** (`P2`: 11 lượt cho `lo1`/`lo2`; `P3`: 8 lượt cho `lo3`/`lo4`; `P4`: 5 lượt cho `lo5` đã được khôi phục ở commit `860d4d5`, còn 3 dòng Pedestrian FP để trống cột mã chờ xác nhận `E4`/`E6` từ ảnh CVAT). Hiện còn **`16` lượt** cho `lo6` và các lượt xác minh vòng 3.

---

## 2. Bảng tổng hợp 6 lô (`lo1`–`lo6`)

Tổng cộng **`1.060` box trong bán kính `≤ 50 m`** (`1.092` box toàn bộ) trên 6 lô pre-label gốc.

| Lô | Box (≤50 m) | Chẩn đoán ban đầu (`batch_report.json` + CVAT) | Phép sửa giữ lại & chỉ số trước → sau (`fix_log.csv` / `batch_report_sau_sua.json`) | Kết quả QC (T6) | Quyết định & nguyên nhân gốc |
| --- | ---: | --- | --- | --- | --- |
| **lo1** | 219 *(220 tổng)* | **`L-XY`** toàn lô (`Cyclist med_xy=0,316 m`, `Pedestrian=0,352 m`, `18` cờ `E6`; `P2` xác nhận 4 box `E7`) + tín hiệu `L-YAW` (`25,7%`). | `ket-qua/lo1_fixed.json` (`--dx -0.35 --dy 0.35`, 220 box): `E6` `18 → 5`, `Cyclist med_xy` `0,316 → 0,108 m`, `Pedestrian` `0,352 → 0,100 m`, tổng điểm `29.592 → 44.543`; `P2` xác minh 2 box Car `OK`. Sau sửa hết `L-XY`, còn `L-Z` sát ngưỡng ở Cyclist (`0,314 m`) và `L-YAW` (`25,7%`). | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `quy trình`]* |
| **lo2** | 114 *(145 tổng)* | **`L-NONE`** (không có lỗi cả lô; script cảnh báo `L-SIZE` trên `Cyclist` `e3=8/30=26,7%`, nhưng `P2` mở 5 box xác nhận chỉ lỗi lẻ `E3` không đồng nhất; `Car`/`Truck` `OK`). | Giữ nguyên bản gốc `data/lo2/prelabel.json` (không áp phép sửa cả lô). | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `model`]* |
| **lo3** | 183 | **`L-YAW`** toàn bộ 38 `Cyclist` (`7/17=41,2%` lệch `>135°`, chỉ `3/17=17,6%` cùng hướng `<45°`; `P3` mở 4/4 `Cyclist` xác nhận ngược `180°` trên camera). | `ket-qua/lo3_fixed.json` (`--class Cyclist --dyaw 3.1416`, 38 box): sạch về **`L-NONE`**; tỷ lệ lệch `>135°` giảm `41,2% → 17,6%`, cùng hướng `<45°` tăng `17,6% → 41,2%`. *(Chờ `P4` xác minh 2 box vòng 3.)* | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `quy trình`]* |
| **lo4** | 170 | **`L-SIZE`** toàn bộ 135 `Car` (`3,54 × 1,49 × 1,27 m`, `100%` ngoài Bảng 4.3, `48/135` cờ `E3`, điểm tràn nóc `+0,127 m`; `P3` xác nhận 3/3 `Car` co nhỏ ~`15%`, `Cyclist` `s02f06:p29` `OK`). | `ket-qua/lo4_fixed.json` (`--class Car --scale-l/w/h 1.1765 --keep-base`, 135 box): sạch về **`L-NONE`**; Car về `4,16 × 1,75 × 1,50 m`, trong Bảng 4.3 `0% → 64%`, `E3` `48 → 1`, `E6` `9 → 3`, `med(p98-top)` `+0,127 → -0,100 m`, đáy giữ `-1,70 m`. *(Chờ `P4` xác minh 2 box vòng 3.)* | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `quy trình`]* |
| **lo5** | 182 | **`L-NONE`** (`Car`/`Cyclist` sạch; cờ `L-Z`/`L-SIZE` trên `Pedestrian n=10` do FP lẻ; `s01f18:p9` `Car` `score=0,92`, `0 pts`). | `ket-qua/lo5_fixed.json` (`--drop` 4 box FP `s01f18:p9, p21`, `s01f40:p29`, `s05f19:p7`, commit `6eb3b14`): sạch về **`L-NONE`** (`182 → 178` box, `71 → 57` cờ). *(5 dòng `lo5` đã khôi phục ở `860d4d5`, chờ chốt mã `E4`/`E6` cho 3 dòng Pedestrian FP và chờ `P1` xác minh vòng 3.)* | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `model`]* |
| **lo6** | 192 | **`L-Z`** trên cả 3 class (`Car` `+0,518 m`, `91/128` E2; `Cyclist` `+0,555 m`, `40/59` E2; `Pedestrian` `+0,873 m`, `4/5` E2; tổng `135` cờ `E2` kể cả `<15 m`) + tín hiệu `L-YAW` (`37,0%`). | Chưa có tệp sửa `lo6_fixed.json` (chờ mở xác minh CVAT góc nhìn bên trên task `89` và áp `--dz`). | *[Chờ chốt `qc.csv` T6]* | *[Chờ chốt T6 — gốc: `cảm biến`]* |

---

## 3. Danh mục dẫn chứng trong thư mục bài nộp ([ket-qua/](../../ket-qua/))

- **T1 · Đo mốc:** [prelabel_report.md](../../ket-qua/prelabel_report.md)
- **T2 · Kế hoạch:** [audit_plan.md](../../ket-qua/audit_plan.md)
- **T3 · Script đo cả lô:** [src/batch_checks.py](../../src/batch_checks.py), [batch_report.json](../../ket-qua/batch_report.json), [flags.csv](../../ket-qua/flags.csv), [script_note.md](../../ket-qua/script_note.md)
- **T4 · Audit & sửa lô:** [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), [lo1_fixed.json](../../ket-qua/lo1_fixed.json), [lo3_fixed.json](../../ket-qua/lo3_fixed.json), [lo4_fixed.json](../../ket-qua/lo4_fixed.json), [lo5_fixed.json](../../ket-qua/lo5_fixed.json)
- **T5 · Báo cáo lỗi model & phiếu lỗi:** [model_defect_report.md](../../ket-qua/model_defect_report.md) và 5 phiếu [TK-1.md](../../ket-qua/tickets/TK-1.md), [TK-2.md](../../ket-qua/tickets/TK-2.md), [TK-3.md](../../ket-qua/tickets/TK-3.md), [TK-4.md](../../ket-qua/tickets/TK-4.md), [TK-5.md](../../ket-qua/tickets/TK-5.md)
- **T6 · QC & quyết định:** `ket-qua/qc.csv`, `ket-qua/decision.md`, `ket-qua/diagnosis.json` *(đang chờ hoàn tất và khóa ở `lock-d25`)*
- **T7–T8 · Slide & phản biện:** `ket-qua/present.pdf`, `ket-qua/verdict_revised.json` *(nếu có đổi quyết định sau phản biện)*

---

## 4. Kết luận sau phản biện và điều nhóm bỏ sót

### Điểm tự soát trước khi chốt khóa bài
1. **Ngưỡng thô gây báo động nhầm:** Ngưỡng `> 20%` ngoài Bảng 4.3 (cho `Car`) và `median_xy_dist > 0,30 m` (cho `Car`) ở bản kế hoạch đầu đã báo nhầm cả 6/6 lô do đặc trưng tự nhiên của PointPillars và quét LiDAR một phía; nhóm đã ghi nhận điều chỉnh vào `audit_plan.md` và `script_note.md` nhưng vẫn xuất đầy đủ số đo gốc trong `evidence`.
2. **Khoảng trống bằng chứng ở `lo5` và `lo6`:** Việc từng xóa nhầm 5 dòng `lo5` khỏi `audit_log.csv` (`1823b95`, đã được `P4` khôi phục ở `860d4d5` với 3 dòng Pedestrian FP chờ chốt mã `E4`/`E6`) cho thấy cần kiểm soát chặt lịch sử nhật ký; đồng thời nhóm chậm thống nhất máy giữ task CVAT khiến `lo6` và các lượt xác minh vòng 3 (`lo1/Cyclist`, `lo2`, `lo3`, `lo4`, `lo5`) chưa kịp hoàn tất trước hạn T4.
3. **Kiểm tra chéo số liệu trước khi công bố:** Quá trình rà T5 của `P1` phát hiện bản đầu ghi nhầm tổng box (`1.132` thay vì `1.060/1.092`) và diễn đạt dễ hiểu nhầm ở `TK-2`, cho thấy bước đối chiếu chéo số liệu giữa các vai là bắt buộc.

### Cập nhật sau công bố đáp án (T7) và phản biện (T8)
- **Điều nhóm bỏ sót so với đáp án Coach:** *[Cập nhật sau T7]*
- **Quyết định giữ nguyên / thay đổi sau phản biện:** *[Cập nhật sau T8, đối chiếu `ket-qua/diagnosis.json` và `ket-qua/verdict_revised.json` nếu có]*
