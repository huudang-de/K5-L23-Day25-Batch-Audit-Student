# Checklist chia việc nhóm 4 người · Day 25

Phân công theo các chặng của [lab Day 25](ngay-25/lab-25.md). Dùng mã P1–P4 trong nhật ký, QC và phiếu lỗi.

## Thành viên và vai trò

| Mã vai | Thành viên | MSSV | Phụ trách chính |
| --- | --- | --- | --- |
| P1 | Nguyễn Hữu Đăng | 2A202603300 | Điều phối, kế hoạch, T1, tổng hợp quyết định |
| P2 | hungnv0903 | Bổ sung | Script batch và phép sửa |
| P3 | Vũ Hữu Hưng | 2A202603306 | Nhật ký audit/fix, báo cáo lỗi model, phiếu lỗi |
| P4 | Tuan-Bach | Bổ sung | QC, quyết định 6 lô, slide và hồ sơ nộp |

Vai trò chính theo dõi tiến độ và gom đầu ra; cả nhóm cùng xem bằng chứng, audit và duyệt quyết định. Điền MSSV còn thiếu và cập nhật [TEAM.md](TEAM.md).

## Trước lab

- [ ] Cả nhóm: clone fork, cài requirements, chạy python check_setup.py.
- [ ] P1 + P4: chia task CVAT và máy giữ từng lô; thống nhất máy chung có đủ dữ liệu 6 lô.
- [ ] P2: xác nhận đủ 6 lô và chạy được src/batch_checks.py.
- [x] P3: tạo ket-qua/tickets/ và local/; chép các mẫu cần dùng vào ket-qua/.
- [ ] Cả nhóm: không commit LiDAR, ảnh, calibration, pre-label gốc, gói .enc hoặc mật khẩu.

## Checklist theo chặng

| Chặng | Người chính | Việc cần hoàn tất |
| --- | --- | --- |
| T1 · Đo mốc (14:10–14:40) | P1, P3 ghi chép | [ ] Chuẩn bị frame Day 24 và local/day24_v1.csv.<br>[ ] Tạo/nhận pre-label, xử lý 10 box đầu trên CVAT; ghi box giữ/sửa/xóa và vật bị bỏ sót.<br>[ ] Chạy 3 phép tính cost, hoàn thành ket-qua/prelabel_report.md.<br>[ ] Box nào thuộc 6 lô hôm nay phải ghi vào audit_log.csv, tính vào ngân sách 40. |
| T2 · Kế hoạch (14:40–15:00) | P1, cả nhóm duyệt | [ ] Viết giả thuyết có thể bác bỏ, chỉ số, cách chọn box và điều kiện dừng.<br>[ ] Phân bổ tối đa 40 lượt soi, tính cả T1.<br>[ ] Chạy checkpoint plan; commit và **push ket-qua/audit_plan.md trước 15:00**.<br>[ ] Thay đổi sau hạn phải ghi thời gian và lý do. |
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

## Trước mỗi lần push

- [ ] TEAM.md có thành viên, MSSV, mã vai và phân công.
- [ ] Kiểm tra git status và git diff --cached; không stage data/, local/, ảnh hay dữ liệu CVAT.
- [ ] Chạy checkpoint tương ứng: plan, script, audit, lock hoặc submit.
- [ ] Push lên fork origin; từng thành viên tự nộp URL fork lên LMS.
