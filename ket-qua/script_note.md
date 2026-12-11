# Ghi chú script · Nhóm DTH

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base` (`L-Z`): tính trung vị đáy box `z - h/2` và trung vị độ lệch so với mặt đất quanh box `base - ground_z` theo từng class có `n >= 5`. Cảnh báo khi `|median(base - ground_z)| > 0,30 m` (nếu `n_ground < 5` mới đối chiếu `|median_base - REF_BASE| > 0,25 m`).
     - Bắt được: **`lo6`** trên cả 3 class (`Car`: `+0,518 m`, `n=117`; `Cyclist`: `+0,555 m`, `n=56`; `Pedestrian`: `+0,873 m`, `n=5`) và **`lo5`** trên `Pedestrian` (`+0,494 m`, `n=10`, trong khi `Car` và `Cyclist` chỉ lệch `0,143 m` và `0,026 m`).
   - `batch_rule_size` (`L-SIZE`): tính trung vị dài × rộng × cao, tỷ lệ box ngoài Bảng 4.3 (`out_table43_ratio`) và tỷ lệ vi phạm `E3` (`±15%` ngoài Bảng 4.3, `e3_ratio`) theo từng class. Cảnh báo khi `n >= 10` và `e3_ratio > 0,20` hoặc `out_table43_ratio > 0,80`.
     - Bắt được nổi bật nhất: **`lo4` `Car`** (`n=135`, trung vị `3,54 × 1,486 × 1,274 m`, `100%` ngoài Bảng 4.3, `35,6%` vi phạm `E3`, 48 cờ `E3` trong `flags.csv` so với `0–1` ở các lô khác). Ngoài ra cảnh báo **`lo2` `Cyclist`** (`n=30`, trung vị cao `1,476 m`, `e3_ratio = 0,267`, 8 cờ `E3`) và **`lo5` `Pedestrian`** (`n=10`, trung vị dài `0,982 m`, `e3_ratio = 0,30`, 3 cờ `E3`).
   - `batch_rule_xy` (`L-XY`): tính trung vị khoảng cách XY và `(dx, dy, dv)` từ tâm box tới trọng tâm cụm điểm LiDAR bên trong box (`>= 5` điểm, class có `n >= 10`). Với `Cyclist`/`Pedestrian` dùng ngưỡng `median_xy_dist > 0,30 m`; với `Car`/`Truck`/`Bus` dùng ngưỡng lệch ngang `|median_dv| > 0,30 m` hoặc `median_xy_dist > 1,35 m`.
     - Bắt được: **`lo1`** (`Cyclist`: `n=65`, `median_xy_dist = 0,316 m`, `median_dx_dy = [-0,175, 0,226] m`; `Pedestrian` có `n=7` cũng lệch `0,352 m`, `median_dx_dy = [-0,199, 0,249] m`; trong khi `lo2`–`lo6` đối với `Cyclist`/`Pedestrian` chỉ `0,061–0,209 m`).
   - `batch_rule_yaw` (`L-YAW`): xét `Cyclist` có `Car` gần nhất trong `8 m` (`n_cyclist_near_car >= 5`), cảnh báo khi tỷ lệ lệch yaw `> 135°` vượt `20%`.
     - Đánh dấu dấu hiệu ở **`lo3`** (`7/17 = 41,2%`), **`lo6`** (`10/27 = 37,0%`) và **`lo1`** (`9/35 = 25,7%`).

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
   - Khi chạy theo ngưỡng thô ban đầu trong `audit_plan.md`, script đã cảnh báo nhầm hàng loạt:
     - `batch_rule_base` so `median_base` trực tiếp với `REF_BASE` cố định (`> 0,25 m`) nên cảnh báo nhầm **`lo1`**, **`lo3`**, **`lo4`** do địa hình cao/dốc hoặc nền đường thấp (thực tế `median_ground_diff` của `lo1` `Car=0,068 m`, `lo3` `Pedestrian=0,005 m`, `lo4` `Car=0,091 m`). Chuyển sang ưu tiên `base - ground_z` đã loại bỏ các cảnh báo nhầm này.
     - `batch_rule_size` dùng ngưỡng thô `> 20%` ngoài Bảng 4.3 đã cảnh báo nhầm **cả 6 lô** ở `Car` (`30,9%–49,2%` ngoài Bảng 4.3 ở `lo1, lo2, lo3, lo5, lo6`) vì PointPillars dự đoán `Car` hơi gọn (trung vị dài `~3,99–4,12 m`, sát mép dưới `3,8 m` của Bảng 4.3) trong khi `E3` chỉ `0%–1,6%`.
     - `batch_rule_xy` dùng ngưỡng thô `median_xy_dist > 0,30 m` cho `Car` đã cảnh báo nhầm **cả 6 lô** (`0,877–1,234 m`) vì tia LiDAR chỉ quét mặt gần của xe dài `~4,4 m`, kéo trọng tâm điểm lệch dọc trục `du ≈ -0,2` đến `-0,62 m` ngay cả ở box chuẩn.
   - Các cảnh báo hiện tại cần kiểm chứng thêm vì vẫn có khả năng là cảnh báo nhầm trong thực tế: **`L-YAW` ở `lo1, lo3, lo6`** (xe đạp/xe máy có thể đi ngược chiều làn xe ô tô ở giao thông đô thị, không nhất thiết do model quay ngược), và **`lo5` `Pedestrian`** (`n=10`, vừa sát ngưỡng mẫu tối thiểu).

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - **`E1` (ngược hướng) ở xe đứng một mình hoặc cả `Car` lẫn `Cyclist` cùng quay ngược:** `batch_rule_yaw` chỉ so tương đối `Cyclist` với `Car` lân cận; nếu `Car` bị ngược đầu–đuôi hoặc không có `Car` trong `8 m` thì script bỏ sót.
   - **`E4` (sai class), `E5` (thiếu box cho vật thật), `E8` (đánh dấu bị che sai):** script chỉ kiểm tra hình học và số điểm trên các box đã dự đoán, không nhìn được ảnh camera hay đối tượng chưa có box.
   - **`E7` (lệch tâm khi ít điểm / bị che):** không kiểm tin cậy được cho box ít hơn 5 điểm hoặc vật thể chỉ quét được một góc.
   - **Cách bù ở T4:** mỗi lô phân bổ 4 lượt mở box vòng 2 + 2 lượt vòng 3 (kèm dự phòng khi cần) để soi cả **điểm LiDAR + 7 ảnh camera + góc nhìn bên** trên CVAT cho các lô có cờ lẫn các lô sạch (`lo2`, `lo3`, `lo5`, v.v.) nhằm xác nhận `L-YAW`, kiểm tra lỗi lẻ `E4/E5/E8` và tránh bỏ sót lỗi không có trong script.

## 4. Rà soát độc lập T3 của P1

Rà soát tĩnh `src/batch_checks.py`, `batch_report.json`, `batch_report_sau_sua.json` và `flags.csv` trong commit `47e4cb6` lúc 16:14 (+07). Chưa chạy checkpoint `script`; các sai khác dưới đây cần nhóm chốt trước khi dùng cờ batch làm kết luận. P1 không sửa code của P2.

- **L-Z khác giả thuyết H1:** kế hoạch khóa dùng trung vị đáy box so với `REF_BASE`, ngưỡng `> 0,25 m`; bảng chỉ số cũng liệt kê kiểm tra độ lệch với `ground_z` `> 0,30 m`. Code dùng `base - ground_z` khi có ít nhất 5 mẫu ground hợp lệ và chỉ quay về `REF_BASE` khi ground thưa. Cách này giảm ảnh hưởng địa hình nhưng không tương đương H1; ghi nhận vào mục thay đổi sau khóa trong `audit_plan.md`. P2 cần nêu rõ đây là thay H1 hay thêm một chỉ số độc lập.
- **L-SIZE khác H2:** H2 nói tỷ lệ ngoài Bảng 4.3 `> 20%`. Code bật cờ nếu `e3_ratio > 20%` (ngoài khoảng đã nới ±15%) **hoặc** `out_table43_ratio > 80%`. Vì vậy cờ như `lo2/Cyclist` (`e3=26,7%`, ngoài bảng gốc `46,7%`) không phải phép kiểm H2 đúng nguyên văn; cần P2 phân biệt phép đo H2 với phép đo E3 và ghi nhận sửa kế hoạch nếu giữ điều kiện mới.
- **L-XY khác H3:** H3 yêu cầu median khoảng cách XY `> 0,30 m` cho mọi class đủ `n >= 10`. Code chỉ dùng khoảng cách đó cho Cyclist/Pedestrian; Car/Truck/Bus dùng `|median_dv| > 0,30 m` hoặc khoảng cách XY `> 1,35 m`. Đây là ngưỡng giảm cảnh báo do điểm LiDAR thường chỉ phủ một mặt xe, nhưng không còn trực tiếp kiểm H3 với các class xe lớn. P2 cần báo cáo H3 theo ngưỡng đã khóa hoặc ghi rõ phép đo bổ sung/điều chỉnh.
- **L-YAW có điều kiện mẫu tối thiểu mới:** code yêu cầu `n_cyclist_near_car >= 5` trước khi cảnh báo; kế hoạch không nêu ngưỡng mẫu này. Đây là chốt hợp lý để tránh tỷ lệ trên mẫu quá nhỏ, nhưng cần ghi trong thay đổi sau khóa và trong diễn giải kết quả.
- **Chưa có cờ E1 theo từng box:** `src/batch_checks.py` không định nghĩa `rule_yaw`; `batch_rule_yaw` chỉ phát hiện dấu hiệu cả lô bằng so sánh Cyclist với Car gần nhất ở ngưỡng 135°. README định nghĩa E1 theo box ở ngưỡng lệch yaw >90°. Do đó `flags.csv` hiện không phải thống kê đủ E1–E8; ghi giới hạn này khi tổng hợp và không coi `L-YAW` thay thế E1.
- **E6 có thể bị gắn nhầm:** `rule_points` gắn mã E6 cho mọi box có dưới 5 điểm trong box, trong khi README định nghĩa E6 là box ma/không có vật. Comment trong code thừa nhận vật thật ở xa/bị che cũng có thể ít điểm. Vì vậy các dòng E6 là tín hiệu cần xem ảnh, không được tính như xác nhận E6 trước khi rà CVAT; P2 nên đổi mô tả cờ hoặc P3/P4 ghi rõ khi review.

**Bàn giao:** P2 trả lời/điều chỉnh các sai khác L-Z, L-SIZE, L-XY, L-YAW trước checkpoint; P3 rà lại các ví dụ và ghi cảnh báo bỏ sót/nhầm riêng. Việc rà T3 của P1 hoàn tất; T3 toàn chặng vẫn chưa xong đến khi P2 chốt script/checkpoint và P3 hoàn tất lượt rà của mình.

## 5. Phản hồi và chốt kỹ thuật của P2 sau rà soát P1

Cập nhật lúc 16:36 (+07) dựa trên rà soát của P1 ở mục 4:

1. **Giữ các ngưỡng lọc nhiễu và ghi cả số đo gốc vào `evidence` (đã ghi dòng `thay đổi 16:36` ở `ket-qua/audit_plan.md`):**
   - **L-Z (`batch_rule_base`):** Bổ sung `h1_ref_diff_<cls>` (so với `REF_BASE`) vào `evidence` bên cạnh `median_ground_diff_<cls>`. Lý do ưu tiên `|median(base - ground_z)| > 0,30 m` (có sẵn trong Bảng 2 kế hoạch): tránh báo nhầm do địa hình cao/dốc ở `lo1/lo3/lo4` (`ground_diff` chỉ `0,005–0,213 m`) và không bỏ sót `lo5/Pedestrian` (`+0,494 m`).
   - **L-SIZE (`batch_rule_size`):** Luôn xuất cả `out_table43_ratio_<cls>` (phép đo H2 gốc) và `e3_ratio_<cls>` (phép đo E3 ±15%). Nếu bật cờ theo H2 thô (`> 20%`), cả 6/6 lô bị cờ ở `Car` (`30,9%–49,2%`). Điều kiện kích hoạt mới (`e3_ratio > 20%` hoặc `out_table43_ratio > 80%`) tách biệt được `lo4/Car` (`100%` ngoài bảng, `35,6%` E3) khỏi nhiễu nền của model; lưu ý `lo2/Cyclist` (`e3=26,7%`, ngoài bảng `46,7%`) đã được kiểm chứng trên CVAT không phải lỗi cả lô đồng nhất.
   - **L-XY (`batch_rule_xy`):** Vẫn ghi `median_xy_dist_<cls>` gốc cho mọi class trong `evidence`, nhưng dùng `Cyclist`/`Pedestrian` (`> 0,30 m`) và độ lệch ngang `|median_dv| > 0,30 m` / `median_xy_dist > 1,35 m` cho `Car`/`Truck`/`Bus` để loại trừ sai lệch mặt trước LiDAR ở 6/6 lô (`0,88–1,23 m`). Thực tế đã bắt chính xác `lo1` (`dx=-0,35, dy=+0,35`) và xác minh 2 box `lo1_fixed.json` ôm khít 100%.
   - **L-YAW (`batch_rule_yaw`):** Chốt điều kiện `n_cyclist_near_car >= 5` để tránh báo động trên mẫu quá nhỏ (ví dụ `lo2` chỉ có `n=3`).
2. **Giới hạn của `flags.csv` về E1 và E6:**
   - **Không có `E1` theo từng box:** `src/batch_checks.py` chỉ chạy `rule_base` (`E2`), `rule_size` (`E3`), `rule_points` (`E6`). Không coi `L-YAW` hay `flags.csv` là thống kê đầy đủ `E1–E8`; `E1` chỉ kiểm tra qua camera/CVAT ở T4 và QC T6.
   - **Diễn giải cờ `E6` từ `rule_points`:** Mọi dòng `E6` trong `flags.csv` chỉ là **cảnh báo box ít hơn 5 điểm LiDAR** (có thể do vật ở xa hoặc bị che), **không phải xác nhận box ma** trước khi mở CVAT đối chiếu ảnh camera (ví dụ ở `lo1`, `13/18` cờ `E6` thực chất do box bị dịch XY chứ không phải box ma).

## 6. T4 vòng 1: P1 đọc báo cáo lo1/lo2

Rà báo cáo gốc và sau sửa của commit `7a613ae` lúc 16:42 (+07), theo phân công vòng 1. Đây là rà báo cáo, không phải lượt mở box CVAT.

- **lo1 trước sửa:** `L-XY` ở Cyclist (`median_xy_dist=0,316 m`, `n=65`) và `L-YAW` (`9/35=25,7%`). Sau dịch XY của P2, `L-XY` không còn trong báo cáo nhưng **xuất hiện `L-Z` ở Cyclist** (`median_ground_diff=0,314 m`, `n_ground=67`, chỉ hơn ngưỡng 0,30 m một chút); `L-YAW` vẫn còn `9/35`. Hai box kiểm tra sau sửa do P2 là Car, nên chưa xác minh được tín hiệu L-Z mới ở Cyclist.
- **lo2:** `L-SIZE` do Cyclist (`e3_ratio=8/30=26,7%`, ngoài Bảng 4.3 gốc `14/30=46,7%`). Car có `49,2%` ngoài bảng gốc nhưng `e3_ratio=1,6%`, nên không nên gộp hai chỉ số thành cùng loại lỗi; Truck/BUS có mẫu nhỏ (`n=8`, `n=2`) và không đủ ngưỡng kết luận batch. Nhật ký P2 ghi ba Cyclist được mở cùng một Car và một Truck đối chứng.
- **Ngân sách lo2:** kế hoạch cho tối đa 4 lượt mở ở vòng 2, nhưng `audit_log.csv` hiện có 5 box lo2 ở `pass=2` (đã vượt phần phân bổ vòng 2 một lượt). Tổng mở hiện là 11/40; lo2 còn thiếu hai lượt xác minh vòng 3 theo kế hoạch. Cần ghi/giải trình phần vượt phân bổ trước khi dùng thêm lượt.
- **Bàn giao xác minh lo1:** `audit_log.csv` ghi hai box `pass=3` do P2 mở; bảng luân chuyển giao vòng 3 lo1/lo2 cho P3. Coi hai box của P2 là bằng chứng bổ sung; P3 vẫn cần làm lượt độc lập theo đúng vòng được giao, đặc biệt kiểm tra lại Cyclist có cờ L-Z.
- **Khả năng tiếp tục của P1:** dữ liệu `data/lo6` có sẵn, nhưng danh sách task CVAT hiện chỉ có task 83 T1; chưa có task gốc cho lo1–lo6. Vì quy tắc nhóm yêu cầu một task gốc cho mỗi lô và một máy chung, P1 chưa tạo task trùng để mở lo6; chờ P4 xác nhận task/máy.

## 7. Rà soát T3 theo bảng `class × lô` và bàn giao T4 của P3

Cập nhật lúc 16:47 (+07) bởi P3 theo bảng `flags.csv` (516 cờ gốc) và `batch_report.json`:

1. **Tóm tắt phân bố cờ `class × lô` và ví dụ cảnh báo thật / nghi nhầm / bỏ sót:**
   - **Cảnh báo rõ (lỗi cả lô xác nhận ở T4):**
     - `lo4 / Car`: `48/135` box dính `E3` (`35,6%`), `100%` ngoài Bảng 4.3 (ví dụ `lo4 / s02f06 / p26 / pp_id=255`, `E3`, `3,02 × 1,41 × 1,24 m`; `lo4 / s03f52 / p15 / pp_id=31`, `3,55 × 1,55 × 1,28 m`), trong khi `lo4 / Cyclist` có `0/30` cờ `E3` (ví dụ `lo4 / s02f06 / p29 / pp_id=782`, sạch).
     - `lo3 / Cyclist`: `7/17` (`41,2%`) lệch `> 135°` so với Car gần nhất trong `8 m` (ví dụ `lo3 / s03f45 / p3 / pp_id=957` lệch `175,7°` và `lo3 / s03f14 / p25 / pp_id=787` lệch `177,3°`); đây là lô duy nhất trong 6 lô mà phép `+π` làm giảm mạnh tỷ lệ quay ngược (`41,2% → 17,6%`).
     - `lo6 / cả 3 class`: `91` cờ `E2` ở Car, `40` ở Cyclist, `4` ở Pedestrian (`median_ground_diff` `+0,518` đến `+0,873 m`).
   - **Cảnh báo nghi nhầm do mẫu nhỏ / FP lẻ (không phải lỗi cả lô):**
     - `lo5 / Pedestrian` (`n=10`): bị cờ `L-Z` (`+0,494 m`) và `L-SIZE` (`3/10` cờ `E3`), ví dụ `lo5 / s01f18 / p21 / pp_id=487` (`E2, E3`), `lo5 / s01f40 / p29 / pp_id=634` (`E2`), `lo5 / s05f19 / p7 / pp_id=885` (`E2, E3`). Kết quả mở CVAT vòng 2 của P4 xác nhận cả 3 box này đều là **FP (box ma / sai đối tượng)** chứ không phải lệch độ cao toàn lô; Car và Cyclist của `lo5` không bị lệch cả lô.
     - `lo1 / Cyclist` sau sửa XY xuất hiện cờ `L-Z` (`median_ground_diff = 0,314 m`, vừa vượt `0,30 m`): cần P3 kiểm chứng độc lập trên Cyclist ở vòng 3.
   - **Điểm script không tự phân biệt được (`E6` ít điểm vs box ma):**
     - Ví dụ `lo5 / s01f18 / p9 / pp_id=338` (`Car`, `score=0,92`, `0` điểm LiDAR, cờ `E2+E6`): script chỉ báo `< 5` điểm; P4 mở CVAT xác nhận là box ma `E6` thật và đã xóa.
2. **Lưu ý rà soát nhật ký `audit_log.csv` (P3 là chủ sở hữu nhật ký):**
   - P4 đã mở `5` box ở `lo5` (`s01f18:p21`, `s01f40:p29`, `s05f19:p7`, `s01f18:p4`, `s01f18:p9` — vượt 1 lượt so với định mức 4 box vòng 2, rút từ quỹ dự phòng chung); cần P4 xác nhận lại mã lỗi 3 dòng Pedestrian (`lo5` dòng 13–15 đang ghi `E1` trong khi mô tả là `khong phai Pedestrian (FP)`, đúng mã box ma là `E6` hoặc sai class `E4`).
   - P3 đã hoàn tất mở CVAT vòng 2 cho `lo3` (4 box) và `lo4` (4 box), chạy `fix_lot.py` xuất `ket-qua/lo3_fixed.json` (38 Cyclist) và `ket-qua/lo4_fixed.json` (135 Car) làm sạch cả 2 lô về `L-NONE` trong `batch_report_sau_sua.json`, và cập nhật `fix_log.csv`.
   - Tổng lượt mở hiện tại: `24/40` (`lo1`: 6, `lo2`: 5, `lo3`: 4, `lo4`: 4, `lo5`: 5 — còn `16` lượt cho `lo6` vòng 2+3, `lo3`/`lo4` vòng 3, `lo5` vòng 3 và kiểm tra độc lập `lo1`/`lo2` vòng 3).

## 8. P1 rà tiến độ sau các commit P3/P4 lúc 16:56

- T3: P3 đã hoàn tất lượt rà theo class × lô trong mục 7 (commit `0e013f8`); đủ ba lượt rà soát P1/P2/P3.
- Báo cáo sau sửa hiện tại cho `lo3`/`lo4` là `L-NONE`, nhưng `fix_log.csv` vẫn ghi chờ P4 mở hai box khác ở mỗi lô; chưa coi là hoàn tất xác minh.
- P4 từng upload `lo5_fixed.json` theo định dạng CVAT (`items`), không theo định dạng lot JSON mà script đọc (`frames`); commit `79be35d` đã xóa tệp đó. Hiện chưa có bản sửa lo5 ở định dạng dùng được cho batch, nên kết quả L-Z/L-SIZE của lo5 trong `batch_report_sau_sua.json` vẫn là trước sửa. P4/P2 cần xuất bản phù hợp rồi P2 chạy lại batch.
- `audit_log.csv` hiện có 24 lượt mở. `lo2` có 5 lượt ở pass 2 (mức kế hoạch là tối đa 4); P3 ghi P4 dùng quỹ dự phòng cho lượt thứ năm của `lo5`, nhưng cần bảo đảm lượt vượt phân bổ từng lô được giải trình rõ và tổng không vượt 40.
- Ba dòng Pedestrian lo5 của P4 hiện mang mã E1, trong khi ghi chú nói FP/sai đối tượng; P3 đã yêu cầu P4 sửa mã phù hợp (E4/E6) trước khi dùng các dòng này làm số liệu QC.
- P1 còn lượt mở lo6 ở vòng 2 và xác minh lo5 ở vòng 3. Kiểm tra CVAT bằng tài khoản P1 trong lượt rà này thấy 47 task tổng cộng, nhưng chỉ task 83 là task D25/T1; chưa có task gốc cho lo1–lo6. Chờ P4 bàn giao task/máy để tránh tạo task trùng.

## 9. P1 rà bản đầu T5 của P3 (`8777721`)

- **Tổng box trong tóm tắt sai:** đếm trực tiếp các `prelabel.json` cho 1.092 box toàn bộ và 1.060 box trong bán kính `≤ 50 m`. Tổng các mẫu số trong bảng class × khoảng cách cũng là 1.060. Báo cáo ghi `1.132` ở phần tóm tắt; P3 cần sửa về 1.060 hoặc nêu rõ một phạm vi khác và cách tính.
- **TK-2 đảo hai tỷ lệ sau sửa:** trước sửa `7/17` lệch `> 135°` (`41,2%`); sau sửa `3/17` còn lệch (`17,6%`) và `7/17` cùng hướng `< 45°` (`41,2%`). Câu “chỉ `3/17` cùng hướng `<45°`” cần đổi thành `7/17`.
- **Lo5 audit code:** ba dòng Pedestrian FP trong `audit_log.csv` mang `E1` (lỗi hướng), không khớp mô tả. P4 cần dựa vào ảnh CVAT xác nhận mỗi box là sai class `E4` hay box ma `E6`, sửa log và các phần báo cáo/ticket dùng mã lỗi đó.
- P1 đã đối chiếu headline tổng box và TK-2 với dữ liệu báo cáo; chưa xác nhận đầy đủ từng ô class × khoảng cách. T5 vẫn mở cho tới khi P3 sửa hai điểm số liệu, P4 chốt mã lo5 và P1 rà lại bản cập nhật.

## 10. P1 kiểm tra commit mới P2/P4 lúc 17:14

- P2 xuất `ket-qua/lo5_fixed.json` theo lot JSON và cập nhật `batch_report_sau_sua.json` ở commit `6eb3b14`; báo cáo sau sửa ghi `lo5 = L-NONE`, `Pedestrian n=7`. `fix_log.csv` ghi đã xóa 4 box FP (3 Pedestrian + 1 Car), từ 182 xuống 178 box, trạng thái vẫn là “cho xac minh”.
- Commit `1823b95` của P4 xóa cả 5 dòng lo5 khỏi `audit_log.csv` (3 Pedestrian FP, 1 Car E6, 1 Car đối chứng OK). Nhật ký hiện còn 19 lượt mở, nên các kết luận kiểm chứng CVAT của P4 không còn dấu vết trong audit log; báo cáo T5 và `fix_log.csv` vẫn đang viện dẫn bằng chứng đó. Cần P4/P3 phục hồi các dòng nhật ký chính xác từ bằng chứng CVAT hoặc cập nhật tài liệu để không viện dẫn nhật ký đã bị xóa; không tự suy mã lỗi để ghi lại.
- P1 chưa thể tự xác minh lo5 vòng 3 hay mở lo6 vòng 2: danh sách task CVAT đã kiểm tra trước đó chỉ có task D25/T1 số 83, chưa có task gốc sáu lô hoặc hướng dẫn máy đang giữ dữ liệu. Chờ P4 bàn giao task/máy, không tạo task trùng.
- Các nhận xét T5 ở mục 9 vẫn còn hiệu lực: tóm tắt báo 1.132 box trong khi dữ liệu có 1.092 box tổng/1.060 trong 50 m; TK-2 ghi nhầm 3/17 là cùng hướng trong khi số đúng là 7/17. P1 chờ P3 sửa rồi rà lại; đây là phần tiếp theo P1 có thể làm ngay khi có bản cập nhật.


## 11. P1 hoàn thiện phần tự làm sau khi nhận yêu cầu hoàn tất checkpoint

- P1 đã tính lại dữ liệu gốc: `lo1` 220 box (219 trong 50 m), `lo2` 145 (114), `lo3` 183, `lo4` 170, `lo5` 182, `lo6` 192; tổng `1.092`, trong 50 m `1.060`. P1 đã sửa con số tổng và tỷ lệ yaw TK-2 trong `model_defect_report.md`/`tickets/TK-2.md`; `tickets/TK-5.md` và báo cáo cũng ghi rõ audit CVAT lo5 bị xóa nên chưa đủ dấu vết kiểm chứng.
- P1 sửa lỗi validator `team_members`: MSSV của nhóm có chữ `A`, nên regex chỉ chấp nhận chữ/số thay vì chỉ chấp nhận số. `team_members(Path('.'))` hiện đọc đủ 4 MSSV.
- P1 tạo task CVAT D25 còn thiếu cho cả 6 lô, IDs `84`–`89`, và nạp pre-label: 220/145/183/170/182/192 box tương ứng. `check_setup.py --data data --cvat-url http://localhost:8080` thành công.
- P1 rút sẵn worklist QC có seed `DTH`, 60 box (lo1=10, lo2=8, lo3=10, lo4=8, lo5=13, lo6=11; mỗi lô tối thiểu 8), từ các tệp cuối hiện có; tệp cục bộ `local/qc_worklist.csv` còn trống cột reviewer/code/level/note. CVAT API có thể đăng nhập và liệt kê task, nhưng Computer Use native pipe không khởi tạo được nên P1 chưa xem trực quan, chưa ghi QC hay sửa lo6 theo suy đoán.
- Các checkpoint `plan`, `script`, `audit` đều qua khi chạy với `PYTHONIOENCODING=utf-8`. `lock`/`submit` chưa thể chốt: còn thiếu review QC thực, `qc.csv`, `decision.md`, `diagnosis.json`, slide/PDF và báo cáo cá nhân của các thành viên khác. P1 đã tạo báo cáo cá nhân mình; chưa push theo yêu cầu.
