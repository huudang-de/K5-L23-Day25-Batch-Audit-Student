# Checklist chia việc nhóm 4 người · Day 25

Phân công theo các chặng của [lab Day 25](ngay-25/lab-25.md). Dùng mã P1–P4 trong nhật ký, QC và phiếu lỗi.

## Thành viên và vai trò

| Mã vai | Thành viên | MSSV | Phụ trách chính |
| --- | --- | --- | --- |
| P1 | Nguyễn Hữu Đăng | 2A202603300 | Điều phối, kế hoạch, T1, tổng hợp quyết định |
| P2 | hungnv0903 | 2A202603295 | Script batch và phép sửa |
| P3 | Vũ Hữu Hưng | 2A202603306 | Nhật ký audit/fix, báo cáo lỗi model, phiếu lỗi |
| P4 | Bạch Đăng Ngọc Tuấn | 2A202603314 | QC, quyết định 6 lô, slide và hồ sơ nộp |

Vai trò chính theo dõi tiến độ và gom đầu ra; cả nhóm cùng xem bằng chứng, audit và duyệt quyết định. Điền MSSV còn thiếu và cập nhật [TEAM.md](TEAM.md).

## Trước lab

- [x] Cả nhóm: clone fork, cài requirements, chạy python check_setup.py.
- [x] P1: xác nhận mã nhóm/lớp DTH/L2B và cập nhật TEAM.md; hiện đã có đủ MSSV bốn thành viên.
- [x] P1 + P4: chia task CVAT và máy giữ từng lô; thống nhất máy chung có đủ dữ liệu 6 lô.
- [x] P2: xác nhận đủ 6 lô và chạy được src/batch_checks.py.
- [x] P3: tạo ket-qua/tickets/ và local/; chép các mẫu cần dùng vào ket-qua/.
- [ ] Cả nhóm: không commit LiDAR, ảnh, calibration, pre-label gốc, gói .enc hoặc mật khẩu.

## Checklist theo chặng

| Chặng | Người chính | Việc cần hoàn tất |
| --- | --- | --- |
| T1 · Đo mốc (14:10–14:40) | P1, P3 ghi chép | [x] Chọn frame s01f11 phần L1 Day 24; chép ref_L1.csv thành local/day24_v1.csv.<br>[x] Tạo pre-label và task CVAT 83; rà 10 box đầu: giữ 8, sửa pp_id=1, xóa pp_id=8; thêm Bus bị bỏ sót.<br>[x] Chạy 3 phép cost; hoàn thành ket-qua/prelabel_report.md.<br>[x] T1 dùng frame Day 24, không mở box thuộc 6 lô D25 nên không tiêu ngân sách 40. |
| T2 · Kế hoạch (14:40–15:00) | P1, cả nhóm duyệt | [x] Viết giả thuyết có thể bác bỏ, chỉ số, cách chọn box và điều kiện dừng.<br>[x] Phân bổ tối đa 40 lượt soi: 36 theo lô, 4 dự phòng chung.<br>[x] Checkpoint plan đạt; commit/push ket-qua/audit_plan.md (fb49c81).<br>[x] Cập nhật mã nhóm DTH và lớp L2B trong TEAM.md. |
| T3 · Script (15:00–15:50) | hungnv0903 (P2) làm; Nguyễn Hữu Đăng (P1) và Vũ Hữu Hưng (P3) rà soát độc lập | [x] **P2 / hungnv0903:** triển khai các quy tắc còn thiếu trong `src/batch_checks.py`, chạy đủ 6 lô và lưu `batch_report.json`, `flags.csv`.<br>[x] **P1 / Nguyễn Hữu Đăng:** rà công thức/ngưỡng với README và kế hoạch trên commit `47e4cb6`; ghi các sai khác L-Z/L-SIZE/L-XY/L-YAW và lưu ý E6 vào `ket-qua/script_note.md` + nhật ký thay đổi kế hoạch.<br>[x] **P3 / Vũ Hữu Hưng:** rà bảng class × lô, ghi ví dụ cảnh báo đúng/nghi nhầm/bỏ sót trong `script_note.md` (commit `0e013f8`).<br>[x] **P2:** xử lý nhận xét, cập nhật số đo gốc và thay đổi kế hoạch, hoàn thiện `script_note.md`, chạy checkpoint `script` (commit `7a613ae`). |
| T4 · Audit, sửa, xác minh (15:50–16:45) | Cả nhóm theo vòng; Vũ Hữu Hưng (P3) giữ nhật ký | [x] **P1 / Nguyễn Hữu Đăng, vòng 1:** đọc báo cáo batch cho lo1/lo2; ghi tín hiệu cần kiểm tra và đối chiếu lượt lấy mẫu hiện có trong `ket-qua/script_note.md`.<br>[x] **P3 / Vũ Hữu Hưng, vòng 1–2:** đọc báo cáo `lo5` và bàn giao 4 box cho P4; mở 8 box CVAT cho `lo3`/`lo4`, xuất `lo3_fixed.json` (38 Cyclist) và `lo4_fixed.json` (135 Car) sạch `L-NONE`, ghi `audit_log.csv` + `fix_log.csv` và kiểm `checkpoint audit` đạt (commit `0e013f8`).<br>[ ] Theo vòng luân chuyển bên dưới; mỗi lần mở box ghi `opened=Y`, reviewer, lô và lý do vào `audit_log.csv` (tổng hiện `24/40` sau khi P4 khôi phục 5 dòng `lo5` ở `860d4d5`, còn thiếu lượt mở `lo6` và chốt mã `E4`/`E6` cho 3 dòng Pedestrian FP `lo5`). **P3 / Vũ Hữu Hưng** sở hữu file nhật ký.<br>[ ] Người mở/sửa từng box tự ghi phép sửa, phạm vi, lý do và số liệu trước/sau vào `fix_log.csv`; **P3** kiểm tra đủ trường và giữ tổng lượt mở ≤ 40.<br>[ ] **P3:** vòng 3 độc lập `lo1`/`lo2` (tạm bỏ qua để ưu tiên T5/T8; hai box `pass=3` Car do P2 mở là bằng chứng bổ sung); **P4:** xác minh hai box khác sau các sửa `lo3`/`lo4` của P3.<br>[ ] **P2 / hungnv0903:** đã xuất `lo5_fixed.json` đúng định dạng và batch sau sửa ghi `lo5=L-NONE` (commit `6eb3b14`), `fix_log.csv` chờ xác minh vòng 3.<br>[ ] **P2 / hungnv0903:** chạy batch sau sửa sau khi có `lo6_fixed.json`; **P1 / Nguyễn Hữu Đăng:** đối chiếu kết quả với ngưỡng/điều kiện dừng trong kế hoạch; **P3:** tổng hợp audit cuối và chạy checkpoint audit cùng nhóm. |
| T5 · Báo cáo lỗi model (16:45–17:10) | Vũ Hữu Hưng (P3) viết; Nguyễn Hữu Đăng (P1) rà số liệu | [x] **P3/P1:** hoàn thành `model_defect_report.md` và 5 tickets (`8777721`); P1 rà và chỉnh tổng box thành 1.060 trong 50 m (1.092 tổng) cùng tỷ lệ yaw `TK-2` (`4637fa9`). P4 đã khôi phục 5 dòng `lo5` vào `audit_log.csv` (`860d4d5`), chờ chốt mã `E4`/`E6` cho 3 dòng Pedestrian FP.<br>[ ] **P2:** chốt số batch và tickets cuối; **cả nhóm:** dùng mã vai trong phiếu lỗi. |
| T6 · QC và khóa bài (17:10–17:25) | Tuan-Bach (P4) sở hữu QC/quyết định; cả nhóm kiểm chéo theo phần dưới | [x] **P2 (lo1/lo2) & P3 (lo3/lo4) · chấm QC:** đã hoàn thành 36/60 box hợp lệ trong `ket-qua/qc.csv` (`lo1`: 10, `lo2`: 8, `lo3`: 10 gồm 4 OK/6 E6/0 E1, `lo4`: 8 gồm 3 OK/1 E2 nhẹ/4 E6/0 E3).<br>[ ] **P4 / Tuan-Bach & P1:** hoàn thiện 24 box QC còn lại (`lo5`: 13 box, `lo6`: 11 box), tổng hợp `qc.csv` đủ 60 box và tối thiểu 8 mỗi lô.<br>[ ] **P4:** nếu thiếu box, ghi `qc_shortfall`; điền `decision.md` và `diagnosis.json` cho 6 lô theo QC và quy tắc quyết định.<br>[ ] **P2:** xác nhận báo cáo batch cuối khớp các tệp `_fixed.json`; **P3:** kiểm tra nhật ký/QC và nguyên nhân gốc; **P1:** chủ trì duyệt quyết định theo tiêu chí Release/Hold/Rework.<br>[ ] **P4:** chạy checkpoint lock, commit/tag và push `lock-d25` sau khi cả nhóm xác nhận. |
| T7 · Công bố đáp án (17:25–17:40) | Nguyễn Hữu Đăng (P1) điều phối; Tuan-Bach (P4) cập nhật slide | [ ] **Mỗi thành viên** tự ghi “điều tôi bỏ sót” kèm bằng chứng mới sau khi Coach công bố; gửi cho P1.<br>[ ] **P1:** tổng hợp ý và số liệu lên slide 4; **P4:** cập nhật file slide, không sửa hồ sơ đã khóa. |
| T8 · Phản biện và nộp (17:40–18:00) | Tuan-Bach (P4) đóng gói; Nguyễn Hữu Đăng (P1) điều phối rà soát | [ ] **P4:** hoàn thiện `present.pdf` đúng 5 slide, đảm bảo có số liệu, quyết định và lý do giữ/đổi; chuẩn bị trình bày.<br>[ ] **P1:** kiểm nội dung/luận cứ và điều phối phản biện; nếu đổi quyết định, ghi vào `verdict_revised.json` (Hold/Rework phải có `root_cause`).<br>[x] **P3 / Vũ Hữu Hưng:** hoàn thành báo cáo cá nhân + 3 câu exit ticket (`report/team/2A202603306_VuHuuHung.md`) và soạn khung báo cáo nhóm phần T1–T5 (`report/team/group_report.md`, commit `26fed69`).<br>[ ] **Báo cáo cuối T8:** P3 ghép thêm kết quả QC/quyết định T6 và phần sau phản biện T7–T8 vào `report/team/group_report.md` (đã đủ báo cáo cá nhân + exit ticket của cả 4 thành viên P1–P4).<br>[ ] **P4:** chạy checkpoint submit, commit/tag/push `submit-d25`; **mỗi người tự nộp URL fork lên LMS**. |

## Luân chuyển lô T4

| Vòng | Nguyễn Hữu Đăng (P1) | hungnv0903 (P2) | Vũ Hữu Hưng (P3) | Tuan-Bach (P4) |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

Đến lượt thì sang máy đang giữ task của lô, không tạo task mới. Người nhận ghi mã vai của mình vào nhật ký và tự ghi kết quả cho lô mình vừa kiểm tra/sửa.

## Nhật ký công việc P1

| Ngày | Việc đã làm | Kết quả |
| --- | --- | --- |
| 2026-12-11 | Cập nhật TEAM.md từ thông tin nhóm Day 24 và lập kế hoạch kiểm định. | Nhóm DTH/L2B; checkpoint plan đạt; đã push commit fb49c81. P3 đã bổ sung thông tin; còn thiếu MSSV của P2 (hungnv0903) và P4 (Tuan-Bach). |
| 2026-12-11 | T1 trên frame s01f11 với cấu hình PointPillars Day 14; tạo task CVAT D25-DTH-T1-s01f11 (ID 83) và xử lý 10 box đầu theo CSV tham chiếu. | Giữ 8, sửa 1, xóa 1, thêm Bus 1. Cost pre-label → bản sửa 1,8; pre-label → tham chiếu 3,2; bản sửa → tham chiếu 1,4. Thời gian lao động không được đo. |
| 2026-12-11 | Chạy checks.py Day 24 trên pre-label. | 5 cờ: E1 tại p4, p5, p8, p11; E3 tại p6. CSV tham chiếu có Bus mà pre-label bỏ sót. |
| 2026-12-11 | Rà soát P1 T3 trên commit P2 `47e4cb6`. | Đối chiếu mã, báo cáo và cờ với README/kế hoạch; ghi sai khác ngưỡng L-Z/L-SIZE/L-XY/L-YAW, thiếu cờ E1 theo box và lưu ý diễn giải E6 vào `ket-qua/script_note.md`; ghi nhận thay đổi cần nhóm chốt trong `ket-qua/audit_plan.md`. Rà soát P1 xong; chưa chạy checkpoint. |
| 2026-12-11 | P1 đọc batch report lo1/lo2 (T4 vòng 1) trên commit `7a613ae`. | Ghi nhận lo1 còn L-YAW và có cờ L-Z Cyclist mới sau sửa; lo2 còn L-SIZE Cyclist. Ghi chú 5 lượt mở lo2 vượt mức tối đa 4 lượt vòng 2 và lượt `pass=3` lo1 ghi reviewer P2 trong khi bảng vòng giao P3. Task CVAT D25 chưa có nên chưa làm lượt mở lo6. |
| 2026-12-11 | P1 cập nhật phân công sau commit P3/P4 `0e013f8`–`79be35d`. | T3 đã đủ ba lượt rà soát; T4 hiện có log 24/40 lượt. P1 vẫn chờ task gốc lo6/lo5 trên CVAT để làm vòng 2/vòng 3; `lo5_fixed.json` đã bị xóa, cần xuất bản đúng định dạng. |
| 2026-12-11 | P1 rà báo cáo lỗi model và 5 tickets của P3 trên commit `8777721`. | Đối chiếu dữ liệu gốc: có 1.092 box toàn bộ và 1.060 box trong bán kính 50 m; bảng class × khoảng cách cộng thành 1.060, không phải 1.132 như phần tóm tắt. TK-2 nhầm 3/17 reversed với 7/17 aligned. Đã ghi phản hồi và yêu cầu P3 sửa; P4 cần sửa mã E1 không khớp mô tả FP ở 3 dòng lo5. |
| 2026-12-11 | P1 kiểm tra commit P2 `6eb3b14` và P4 `1823b95`. | Ghi nhận `lo5_fixed.json` đã xuất đúng định dạng, batch sau sửa báo `L-NONE`, nhưng `fix_log.csv` còn “cho xác minh”. Audit log giảm từ 24 xuống 19 lượt vì P4 xóa 5 dòng lo5; bằng chứng CVAT bị thiếu khỏi nhật ký, đã ghi yêu cầu P3/P4 khôi phục chính xác hoặc chỉnh các tài liệu đang viện dẫn. T5 còn chờ P3 sửa hai số liệu; P1 T4 vòng 2/3 vẫn chờ task/máy CVAT gốc. |

| 2026-12-11 | P1 tiếp tục hoàn thiện checkpoint. | Sửa hai sai số T5 trong báo cáo/TK-2; khắc phục parser MSSV có chữ trong `labkit/git_gate.py`; tạo task CVAT lo1–lo6 IDs 84–89 và đẩy nhãn pre-label; rút worklist QC 60 box và lưu `local/qc_worklist.csv`. Visual QC for lo5/lo6 is still pending; P1 files were pushed in commit `4637fa9`. |
| 2026-12-11 | P1 push recorded. | Commit `4637fa9` pushed to `origin/main` as huudang-de; includes checklist, TEAM, reports, script note, parser fix and P1 individual report. |

## Nhật ký công việc P3

| Ngày | Việc đã làm | Kết quả |
| --- | --- | --- |
| 2026-12-11 | Cập nhật thông tin P3 (`2A202603306`) trong `TEAM.md` & checklist; khởi tạo `ket-qua/tickets/`, `local/` và chép mẫu. | Đã push `c7ba0e3`; kiểm tra `check_setup.py --data data` đạt. |
| 2026-12-11 | Rà soát T3 theo bảng `class × lô`; thực hiện T4 vòng 1 (`lo5` bàn giao 4 box cho P4) và vòng 2 (`lo3`, `lo4`). | Mở 8 box CVAT (`4` box `lo3`, `4` box `lo4`); xuất `lo3_fixed.json` (`38` Cyclist, `--dyaw 3.1416`) và `lo4_fixed.json` (`135` Car, `--scale-l/w/h 1.1765 --keep-base`) sạch `L-NONE`; cập nhật `audit_log.csv`, `fix_log.csv`, `script_note.md` mục 7; `checkpoint audit` đạt (`0e013f8`). |
| 2026-12-11 | Hoàn thành T5 báo cáo lỗi model và 5 phiếu lỗi. | Đã push `ket-qua/model_defect_report.md` và `TK-1.md`–`TK-5.md` (`8777721`); P1 rà và chỉnh tổng `1.060/1.092` box cùng tỷ lệ `TK-2` (`4637fa9`). |
| 2026-12-11 | Soạn báo cáo cá nhân (kèm 3 câu exit ticket) và khung báo cáo nhóm phần T1–T5. | Đã push `report/team/2A202603306_VuHuuHung.md` và `report/team/group_report.md` (`26fed69`, đồng bộ `24/40` lượt sau commit `860d4d5` của P4). |
| 2026-12-11 | Chấm QC T6 cho 18 box của `lo3` (10 box) và `lo4` (8 box) trên bản sau sửa (`lo3_fixed.json`, `lo4_fixed.json`) bằng đối chiếu BEV + góc nhìn bên + camera. | Điền đủ 18 dòng `reviewer=P3` trong `ket-qua/qc.csv` (`lo3`: 4 OK, 6 E6, 0 E1; `lo4`: 3 OK, 1 E2 nhẹ, 4 E6, 0 E3); `qc_sample.py summary` xác nhận 36/36 dòng đã chấm hợp lệ (còn 24 box `lo5`/`lo6`). |

## Phần việc P1 đang chờ đầu vào

| Việc P1 | Đang chờ |
| --- | --- |
| Chia task CVAT và máy giữ từng lô cùng P4 | P4 xác nhận máy và cách chia máy của nhóm. |
| Rà soát script batch ở T3 | P1, P2 và P3 đều đã hoàn tất; P3 ghi rà soát class × lô ở commit `0e013f8`. |
| Thực hiện các lượt T4 cho lo1, lo2, lo6, lo5 | P1 đã tạo task CVAT còn thiếu trên máy DTH: lo1–lo6 là ID 84–89; lo5_fixed đã có. Chưa thể ghi kết quả mở box: Computer Use desktop không khởi tạo được native pipe, nên chưa xem point cloud/camera. Worklist QC 60 box đã rút và lưu cục bộ; cần mở CVAT và hoàn thành review trước khi nộp QC. |
| Rà soát báo cáo lỗi model ở T5 | P1 đã sửa tổng box và yaw TK-2, cập nhật dẫn chứng lo5; P4/P3 cần khôi phục dòng audit gốc trước khi chốt mã FP. |
| Duyệt quyết định T6 | P4 hoàn tất QC, cùng số liệu sửa sau T4. |
| Điều phối T7 và rà soát T8 | Coach công bố đáp án; P3/P4 hoàn thiện báo cáo và slide. |
| Hoàn tất báo cáo cá nhân/exit ticket | Bằng chứng T4 và thông tin công bố ở T7 để trả lời bằng số liệu thực tế. |

## Trước mỗi lần push

- [ ] TEAM.md có thành viên, MSSV, mã vai và phân công.
- [ ] Kiểm tra git status và git diff --cached; không stage data/, local/, ảnh hay dữ liệu CVAT.
- [ ] Chạy checkpoint tương ứng: plan, script, audit, lock hoặc submit.
- [ ] Push lên fork origin; từng thành viên tự nộp URL fork lên LMS.
