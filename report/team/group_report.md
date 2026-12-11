# Báo cáo nhóm · Day 25 · DTH / L2B

Danh sách thành viên, MSSV, vai trò và task CVAT: [TEAM.md](../../TEAM.md). Kế hoạch, nhật ký mở/sửa, QC, quyết định và báo cáo lỗi được lưu trong [`ket-qua/`](../../ket-qua/).

## Kết quả theo chặng

**T1–T3.** Frame đối chiếu Day 24 `s01f11`: giữ 8, sửa 1, xóa 1 và thêm 1 Bus bị bỏ sót; chi phí sửa pre-label là 1,8 so với 14 khi vẽ từ đầu (tiết kiệm 87,1%). Batch script chạy 6 lô, tổng 1.092 box và 1.060 box trong bán kính 50 m. Công thức, thay đổi ngưỡng, số liệu gốc và giới hạn cảnh báo được ghi trong [prelabel report](../../ket-qua/prelabel_report.md), [script note](../../ket-qua/script_note.md) và [batch report](../../ket-qua/batch_report.json).

**T4.** `audit_log.csv` ghi 26 lượt mở trên ngân sách 40. Các phép sửa hiện có: lo1 dịch XY `(-0,35,+0,35) m`; lo3 xoay Cyclist `+π`; lo4 phóng Car `1,1765×` giữ đáy; lo5 bỏ 4 box FP/E6; lo6 dịch Z `-0,58 m`. Batch sau sửa còn `lo1:L-Z`, `lo1:L-YAW`, `lo2:L-SIZE`, `lo6:L-YAW`; lo3/lo4/lo5 là `L-NONE`. P1 mở lại CVAT và xác nhận E6 cho hai Pedestrian FP lo5 (2 lượt dùng dự phòng chung). QC đã quan sát 13 box lo5 và 11 box lo6 trên CVAT, nhưng QC thuộc T6 nên không cộng vào lượt audit. Các lượt audit dự kiến cho lo6 và một số xác minh độc lập vòng 3 vẫn thiếu; xem [audit log](../../ket-qua/audit_log.csv) và [fix log](../../ket-qua/fix_log.csv).

**T5.** [Báo cáo lỗi model](../../ket-qua/model_defect_report.md) và năm tickets tổng hợp bỏ sót đối tượng, lỗi kích thước/độ cao, lỗi yaw và lỗi box ma. Phân tích phân biệt tín hiệu cả lô với lỗi riêng box, và ghi các giới hạn của class/mẫu nhỏ.

**T6.** QC đủ 60 box trên hình học của các tệp cuối; mỗi lô có ít nhất 8 box. Kết quả tóm tắt (`nặng + chính`): lo1 `5/10`, lo2 `7/8`, lo3 `6/10`, lo4 `4/8`, lo5 `1/13`, lo6 `3/11`. Quyết định ban đầu: Rework lo1–lo4 và lo6; Release lo5. Lo6 được nâng từ gợi ý máy Release vì batch L-YAW còn `10/27=37%`, và 3/5 Cyclist trong QC có E1 trên nhiều frame. Chi tiết và root cause trong [decision.md](../../ket-qua/decision.md) và [diagnosis.json](../../ket-qua/diagnosis.json).

**T7–T8.** Không có đáp án Coach trong repo hoặc phiên làm việc; theo chỉ dẫn của người dùng, nhóm tự phản biện và không ghi nhận so sánh giả với đáp án. Ba điểm cần sửa trong vòng sau: giảm E6 lặp lại ở lo1–lo4; xử lý yaw Cyclist lo6 theo lớp; hoàn thành các lượt audit và xác minh T4 còn thiếu. Không có `verdict_revised.json` vì chưa có bằng chứng phản biện mới đủ để thay quyết định ban đầu. PDF 5 trang [present.pdf](../../ket-qua/present.pdf) trình bày số liệu và kết luận.

## Điều nhóm bỏ sót và giới hạn

- QC cho thấy batch L-NONE không bảo đảm chất lượng box riêng lẻ: lo3 và lo4 vẫn có E6 nặng lặp trong mẫu sau sửa.
- Phép dịch Z toàn lô lo6 cải thiện batch L-Z nhưng để lại lỗi yaw. Không được gộp hai dạng lỗi thành một phép sửa.
- `audit_log.csv` có 26/40 lượt; mẫu QC không thay thế audit, và các bước xác minh vòng 3 còn thiếu được giữ rõ là thiếu.
- Các quyết định là quyết định dựa trên bằng chứng có trong repo và mẫu CVAT đã xem; chưa có xác nhận cuối từ Coach.

## Báo cáo cá nhân

Bốn báo cáo cá nhân và exit ticket nằm trong `report/team/`, mỗi tệp mang MSSV tương ứng với [TEAM.md](../../TEAM.md).
