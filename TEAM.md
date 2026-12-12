# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** ZuKa
- **Nhóm trưởng:** Đào Quang Huy

## Thành viên

| STT | Họ và tên | Vai trò | Phân công |
|---:|---|---|---|
| 1 | Đào Quang Huy | Nhóm trưởng · Điều phối và quyết định | Khóa phạm vi, can thiệp A1, chốt memo, nộp link fork |
| 2 | Vũ Văn Chủ | Bằng chứng và QA | Kiểm bằng chứng Day 23–25, nguyên nhân A2, chỉ số M1 và M4 |
| 3 | Vũ Đức Anh | Workflow và đo lường | Rà AS-IS/TO-BE, bàn giao, chỉ số M3 và M5 |
| 4 | Đỗ Hồng Vỹ | Lộ trình và quyết định | Kiểm bằng chứng Day 25, chỉ số M2, lộ trình, luật quyết định, memo khớp dashboard |

Theo quyết định của nhóm trưởng, bảng này không ghi MSSV.

## INDIVIDUAL — Đóng góp của từng thành viên

### DaoQuangHuy

- **Công việc đã làm:** Điều phối nhóm và giữ repo chung. Cung cấp repo và nhật ký AI của Day 23–25 làm bằng chứng. Dùng Claude Code để soạn nháp dashboard, memo và mẫu pull request kèm bảng căn cứ (can thiệp A1). Vì là người soạn nên không tính là người rà chéo của bài này.
- **Minh chứng:** [dashboard-v2.md](report/dashboard-v2.md), [decision-memo.md](report/decision-memo.md), [mẫu pull request](.github/pull_request_template.md)
- **Điều đã học:** Các tệp khớp số với nhau chưa có nghĩa là số đúng. Ở Day 23, con số 16,5 triệu đồng khớp ở mọi tệp nhưng sai từ giả định, và chỉ lộ ra khi có người khác đọc. Vì vậy từ nay cần chốt ý chính trước khi gọi AI và để người khác tính lại số quan trọng trước khi coi bài là xong.

### VuVanChu

- **Công việc đã làm:** Ngày 12/12/2026, yêu cầu Codex rà bằng chứng Day 23–24, gồm so sánh ô trong bảng tính Day 24, tính lại chi phí trực và đối chiếu nguyên nhân A2. Cung cấp và xác nhận ba link repo đã nộp, cho biết không có bản AI nguyên trạng; Codex rà thử 20 mục mỗi lab và kiểm một phần số trọng yếu. Cho biết đã góp ý ngoài Git trước khi Day 23 và Day 25 lên nhánh chính nhưng không nhớ nội dung, thời điểm cụ thể; cần đối chiếu với Vỹ. M3 cần làm rõ bốn thay đổi bảng điểm; M1/M4 chưa chốt và việc rà có AI hỗ trợ chưa thay cho Chủ trực tiếp duyệt PR.
- **Minh chứng:** [Biên bản rà và nguồn gốc](report/review-vuvanchu.md), [kiểm Day 23](report/baseline-day23-vuvanchu.md), [Day 24](report/baseline-day24-vuvanchu.md), [Day 25](report/baseline-day25-vuvanchu.md), [kết quả trong memo](report/decision-memo.md#sử-dụng-ai).
- **Điều đã học:** Số khớp giữa các tệp vẫn có thể sai nếu cùng bỏ sót giờ trực; tính lại từ giả định cho thấy chi phí Day 23 khoảng 84 triệu đồng. Khi đếm điểm sửa phải xác định đơn vị và kiểm tra trùng lặp, nhất là bốn thay đổi bảng điểm ghi riêng trong nhật ký.

### VuDucAnh

- **Công việc đã làm:** Ngày 12/12/2026, dùng Codex hỗ trợ rà dashboard mục 6–7, mô phỏng W1–W3 trên giấy với Lab 26; bổ sung tên người nhận/dự phòng, lượt rà lại sau sửa và đường lui chỉ dùng bản đã duyệt. Tính lại trung vị 116, 77, 23 trong hướng dẫn được 77 phút; lập bảng M1–M5/phút rà. Sau khi lấy cập nhật của Vỹ, đối chiếu sáu commit gốc của Day 23–25, sửa baseline thời gian thành 115–77–27 phút (trung vị vẫn 77), đồng bộ dashboard/memo/bảng theo dõi và hoàn thiện MSSV, tiêu đề cá nhân. Đây là phần rà có AI hỗ trợ, chưa phải pilot hoặc lượt duyệt độc lập của người thật.
- **Minh chứng:** [Dashboard mục 6–7](report/dashboard-v2.md#6-workflow-trước-và-sau), [biên bản rà và kiểm từng chỉ số](report/review-vuducanh.md), [bảng theo dõi M1–M5 và phút rà](report/metric-tracker.md), [kết quả rà trong memo](report/decision-memo.md#sử-dụng-ai).
- **Điều đã học:** Từ B2, sửa xong chưa đủ để chốt: phải trả lại người nêu góp ý để tính lại và đóng `Chặn`. M5 = 77 phút là thời gian trôi qua giữa hai commit, không phải 77 phút công sức rà; vì vậy bảng theo dõi phải giữ riêng cột phút rà và không điền 0 khi chưa đo.

### DoHongVy

- **Công việc đã làm:** Ngày 12/12/2026, trực tiếp xác nhận thực tế ngoài GitHub của Day 25 (chưa đọc/góp ý trước 18:28 nên giữ M2 = 0/3) và xác nhận nhận vai trò Owner M2 cùng việc thử gộp PR chưa duyệt trước 19/12/2026. Dùng Antigravity (Gemini) hỗ trợ kiểm diff `b99d838...6b46cdd` và commit cuối `1e1d87a` trong `report/team/` của Day 25, thử 3 ca giả định mục 9, rà lộ trình 30–60–90 ngày và đối chiếu memo–dashboard. Đã sửa đồng bộ điều kiện qua Ngày 60 đủ 5 chỉ số, vá lỗ hổng biên `M4 ≥ 1` ở mục 9 dòng 3, bổ sung lưu ý lịch Tết 06/02/2027 và nêu góp ý bổ sung cột MSSV theo `SUBMISSION.md`.
- **Minh chứng:** [Dashboard mục 2, 8, 9](report/dashboard-v2.md#8-lộ-trình-306090-ngày), [biên bản rà của Vỹ](report/review-dohongvy.md), [kết quả rà trong memo](report/decision-memo.md#sử-dụng-ai), [góp ý trên PR #2](https://github.com/DaoHuyPJ/K5-L3-Track1-DAY26-ZuKa-AIAdoptionChangeManagement/pull/2), nhánh `vy/ra-cheo-lab26`.
- **Điều đã học:** Từ đối chiếu Day 25 và mục 8–9, 0 điểm sửa nội dung không đồng nghĩa bài đã được kiểm kỹ khi Bài 1–3 được chốt chỉ 4 phút sau bản nháp mà chưa có người thứ hai rà (M2 = 0/3). Ngoài ra, luật quyết định chỉ vận hành nhất quán khi điều kiện qua từng mốc lộ trình khớp đúng bảng ưu tiên và không để hở biên như `M4 = 1` ở một lab.
