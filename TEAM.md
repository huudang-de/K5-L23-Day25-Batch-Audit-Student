# TEAM · Day 25

- Mã nhóm: DTH
- Lớp: L2B

Mỗi người có một mã vai `P1` … `P4`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 2A202603300 | Nguyễn Hữu Đăng | P1 | Điều phối; T1/T2; T3 rà công thức, ngưỡng và kết quả so với README/kế hoạch; T4 rà tiêu chí; T5 rà số liệu; T6 duyệt quyết định; T7 tổng hợp slide 4; T8 rà nội dung và điều phối nộp |
| 2A202603295 | hungnv0903 | P2 | Chủ sở hữu `src/batch_checks.py`, `scripts/fix_lot.py` và báo cáo batch; triển khai/chạy script T3, xử lý phản hồi rà soát; chạy batch sau sửa T4 và xác nhận tệp cuối ở T6 |
| 2A202603306 | Vũ Hữu Hưng | P3 | Chủ sở hữu `audit_log.csv`, `fix_log.csv`, ngân sách audit; T3 rà bảng class × lô và ghi ví dụ cảnh báo bỏ sót/nhầm; T5 viết báo cáo lỗi model và tickets; T6 kiểm tra nhật ký/QC; T8 viết báo cáo nhóm |
| 2A202603314 | Bạch Đăng Ngọc Tuấn | P4 | Chủ sở hữu phân công task/máy cùng P1; T6 rút mẫu và tổng hợp QC, `decision.md`, `diagnosis.json`; T7 cập nhật slide; T8 đóng gói slide/hồ sơ và chạy checkpoint nộp |

## Task CVAT trên máy DTH

| Phần | Task CVAT |
| --- | --- |
| T1, frame `s01f11` | 83 (`D25-DTH-T1-s01f11`) |
| lo1 | 84 (`D25-DTH-lo1`) |
| lo2 | 85 (`D25-DTH-lo2`) |
| lo3 | 86 (`D25-DTH-lo3`) |
| lo4 | 87 (`D25-DTH-lo4`) |
| lo5 | 88 (`D25-DTH-lo5`) |
| lo6 | 89 (`D25-DTH-lo6`) |

## Chia vòng nhóm 4 người

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md`; slide và hồ sơ nộp | P4 |

## Chia đầu việc T3 (không gộp chung mục “rà soát”)

| Người | Việc cụ thể | Đầu ra / bàn giao |
|---|---|---|
| hungnv0903 (P2) | Bổ sung các quy tắc còn thiếu vào `src/batch_checks.py`; chạy đủ 6 lô; nhận và xử lý nhận xét của P1/P3; hoàn thiện ghi chú và checkpoint. | `src/batch_checks.py`, `ket-qua/batch_report.json`, `ket-qua/flags.csv`, `ket-qua/script_note.md`; kết quả `python -m labkit --checkpoint script`. |
| Nguyễn Hữu Đăng (P1) | Đối chiếu công thức/ngưỡng của script với `README.md` và `ket-qua/audit_plan.md`; kiểm tra kết luận có vượt quá bằng chứng không; ghi từng lỗi cần sửa kèm file/dòng hoặc lô/class. | Danh sách nhận xét cụ thể gửi P2; xác nhận sau khi nhận bản cập nhật. |
| Vũ Hữu Hưng (P3) | Soát bảng batch theo class × lô; tìm cảnh báo có vẻ bỏ sót hoặc nhầm và chọn ví dụ cụ thể để kiểm tra; ghi rõ frame/box và mã E. | Các ví dụ có bằng chứng trong `ket-qua/script_note.md`, bàn giao P2/P1 trước khi chốt checkpoint. |

Nguyên tắc bàn giao: P2 là người sửa mã và chịu trách nhiệm chạy checkpoint; P1/P3 là hai lượt rà soát riêng với phạm vi trên. P1/P3 không cùng ghi một nhận xét chung chung kiểu “đã review”; mỗi nhận xét phải chỉ rõ chỉ số hoặc ví dụ cần sửa/giải thích.

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
