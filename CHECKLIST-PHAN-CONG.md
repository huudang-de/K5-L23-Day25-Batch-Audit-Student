# Checklist chia việc nhóm 4 người · Day 25

Phân công theo các chặng của [lab Day 25](ngay-25/lab-25.md). Dùng mã P1–P4 trong nhật ký, QC và phiếu lỗi.

## Thành viên và vai trò

| Mã vai | Thành viên | MSSV | Phụ trách chính |
| --- | --- | --- | --- |
| P1 | Nguyễn Hữu Đăng | 2A202603300 | Điều phối, kế hoạch, T1, tổng hợp quyết định |
| P2 | hungnv0903 | Bổ sung | Script batch và phép sửa |
| P3 | Vũ Hữu Hưng | 2A202603306 | Nhật ký audit/fix, báo cáo lỗi model, phiếu lỗi |
| P4 | Bạch Đăng Ngọc Tuấn | 2A202603314 | QC, quyết định 6 lô, slide và hồ sơ nộp |

Vai trò chính theo dõi tiến độ và gom đầu ra; cả nhóm cùng xem bằng chứng, audit và duyệt quyết định. Điền MSSV còn thiếu và cập nhật [TEAM.md](TEAM.md).

## Trước lab

- [ ] Cả nhóm: clone fork, cài requirements, chạy python check_setup.py.
- [x] P1: xác nhận mã nhóm/lớp DTH/L2B và cập nhật TEAM.md; MSSV ba thành viên còn lại chưa có.
- [ ] P1 + P4: chia task CVAT và máy giữ từng lô; thống nhất máy chung có đủ dữ liệu 6 lô.
- [ ] P2: xác nhận đủ 6 lô và chạy được src/batch_checks.py.
- [x] P3: tạo ket-qua/tickets/ và local/; chép các mẫu cần dùng vào ket-qua/.
- [ ] Cả nhóm: không commit LiDAR, ảnh, calibration, pre-label gốc, gói .enc hoặc mật khẩu.

## Checklist theo chặng

| Chặng | Người chính | Việc cần hoàn tất |
| --- | --- | --- |
| T1 · Đo mốc (14:10–14:40) | P1, P3 ghi chép | [x] Chọn frame s01f11 phần L1 Day 24; chép ref_L1.csv thành local/day24_v1.csv.<br>[x] Tạo pre-label và task CVAT 83; rà 10 box đầu: giữ 8, sửa pp_id=1, xóa pp_id=8; thêm Bus bị bỏ sót.<br>[x] Chạy 3 phép cost; hoàn thành ket-qua/prelabel_report.md.<br>[x] T1 dùng frame Day 24, không mở box thuộc 6 lô D25 nên không tiêu ngân sách 40. |
| T2 · Kế hoạch (14:40–15:00) | P1, cả nhóm duyệt | [x] Viết giả thuyết có thể bác bỏ, chỉ số, cách chọn box và điều kiện dừng.<br>[x] Phân bổ tối đa 40 lượt soi: 36 theo lô, 4 dự phòng chung.<br>[x] Checkpoint plan đạt; commit/push ket-qua/audit_plan.md (fb49c81).<br>[x] Cập nhật mã nhóm DTH và lớp L2B trong TEAM.md. |
| T3 · Script (15:00–15:50) | P2, P1/P3 rà soát | [ ] Hoàn thiện quy tắc theo class: kích thước/Bảng 4.3, độ cao đáy/mặt đất, tâm box/điểm LiDAR, dấu hiệu Cyclist quay ngược, cảnh báo E.<br>[ ] Chạy đủ 6 lô; lưu batch_report.json và flags.csv nếu có.<br>[ ] Ghi chỗ bỏ sót/cảnh báo nhầm trong script_note.md; chạy checkpoint script. |
| T4 · Audit, sửa, xác minh (15:50–16:45) | Cả nhóm; P3 giữ nhật ký | [ ] Theo vòng luân chuyển bên dưới; mỗi lần mở box ghi opened=Y, mã reviewer, lô và lý do vào audit_log.csv (tổng không quá 40).<br>[ ] Ghi phép sửa, phạm vi, lý do, số liệu trước/sau và box xác minh vào fix_log.csv.<br>[ ] Sau sửa, mở ít nhất 2 box khác để xác minh; chuyển JSON đã sửa về máy chung.<br>[ ] P2 chạy batch sau sửa; P3 tổng hợp audit; chạy checkpoint audit. |
| T5 · Báo cáo lỗi model (16:45–17:10) | P3, P1 rà soát | [ ] Hoàn thành model_defect_report.md với số liệu class × khoảng cách × lô, nguyên nhân gốc và đối chiếu Day 24.<br>[ ] Tạo ít nhất 3 phiếu tickets/TK-*.md, mỗi phiếu có số liệu và ví dụ frame/box.<br>[ ] Dùng mã vai, không ghi tên thật trong mô tả lỗi. |
| T6 · QC và khóa bài (17:10–17:25) | P4, cả nhóm duyệt | [ ] QC mẫu ít nhất 60 box, tối thiểu 8 mỗi lô nếu đủ dữ liệu; ghi reviewer, mã lỗi và mức độ.<br>[ ] Hoàn thành qc.csv; nếu thiếu box, ghi qc_shortfall và chọn Hold theo hướng dẫn.<br>[ ] Điền decision.md và diagnosis.json đủ 6 lô; Hold/Rework phải có root_cause hợp lệ.<br>[ ] Chạy checkpoint lock; commit, tag và **push lock-d25 lúc 17:25**. |
| T7 · Công bố đáp án (17:25–17:40) | P1 điều phối | [ ] Mỗi người ghi “điều tôi bỏ sót” và bằng chứng mới; cập nhật slide 4, không sửa hồ sơ đã khóa. |
| T8 · Phản biện và nộp (17:40–18:00) | P4 gom slide; P1/P3 rà soát | [ ] Hoàn thiện present.pdf đúng 5 slide, có số liệu và lý do giữ/đổi quyết định.<br>[ ] Nếu đổi quyết định, điền verdict_revised.json; Hold/Rework cần root_cause.<br>[ ] Hoàn thành báo cáo nhóm và báo cáo từng người trong report/team/, kèm phần việc và 3 câu exit ticket.<br>[ ] Chạy checkpoint submit; commit, tag, push submit-d25. Mỗi người nộp URL fork lên LMS. |

## Luân chuyển lô T4

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

Đến lượt thì sang máy đang giữ task của lô, không tạo task mới. Người nhận ghi mã vai của mình vào nhật ký.

## Nhật ký công việc P1

| Ngày | Việc đã làm | Kết quả |
| --- | --- | --- |
| 2026-12-11 | Cập nhật TEAM.md từ thông tin nhóm Day 24 và lập kế hoạch kiểm định. | Nhóm DTH/L2B; checkpoint plan đạt; đã push commit fb49c81. P3 đã bổ sung thông tin; còn thiếu MSSV của P2 (hungnv0903) và P4 (Tuan-Bach). |
| 2026-12-11 | T1 trên frame s01f11 với cấu hình PointPillars Day 14; tạo task CVAT D25-DTH-T1-s01f11 (ID 83) và xử lý 10 box đầu theo CSV tham chiếu. | Giữ 8, sửa 1, xóa 1, thêm Bus 1. Cost pre-label → bản sửa 1,8; pre-label → tham chiếu 3,2; bản sửa → tham chiếu 1,4. Thời gian lao động không được đo. |
| 2026-12-11 | Chạy checks.py Day 24 trên pre-label. | 5 cờ: E1 tại p4, p5, p8, p11; E3 tại p6. CSV tham chiếu có Bus mà pre-label bỏ sót. |

## Phần việc P1 đang chờ đầu vào

| Việc P1 | Đang chờ |
| --- | --- |
| Chia task CVAT và máy giữ từng lô cùng P4 | P4 xác nhận máy và cách chia máy của nhóm. |
| Rà soát script batch ở T3 | P2 hoàn tất script và báo cáo batch. |
| Thực hiện các lượt T4 cho lo1, lo2, lo6, lo5 | Kết quả script T3 và các lượt bàn giao trong nhóm. |
| Rà soát báo cáo lỗi model ở T5 | P3 hoàn tất báo cáo và phiếu lỗi. |
| Duyệt quyết định T6 | P4 hoàn tất QC, cùng số liệu sửa sau T4. |
| Điều phối T7 và rà soát T8 | Coach công bố đáp án; P3/P4 hoàn thiện báo cáo và slide. |
| Hoàn tất báo cáo cá nhân/exit ticket | Bằng chứng T4 và thông tin công bố ở T7 để trả lời bằng số liệu thực tế. |

## Trước mỗi lần push

- [ ] TEAM.md có thành viên, MSSV, mã vai và phân công.
- [ ] Kiểm tra git status và git diff --cached; không stage data/, local/, ảnh hay dữ liệu CVAT.
- [ ] Chạy checkpoint tương ứng: plan, script, audit, lock hoặc submit.
- [ ] Push lên fork origin; từng thành viên tự nộp URL fork lên LMS.
