# Memo quyết định · Claude Code trong bài lab nhóm

**Ngày:** 12/12/2026 · **Người quyết định:** Đào Quang Huy (nhóm trưởng) · **Chi tiết:** [Dashboard v2](dashboard-v2.md)

> **Chốt sau lượt rà của Chủ:** M2 = 0/3 vì chỉ tính lượt rà có dấu vết. Chủ cho biết có góp ý trực tiếp ở Day 23 và Day 25 nhưng không nhớ nội dung, thời điểm; Vỹ cho biết Day 25 không có. M3 của Day 23 sửa từ 11 thành 15 vì lần đếm đầu bỏ sót 4 thay đổi bảng điểm. Xem [biên bản rà](review-vuvanchu.md).

## Quyết định: SỬA

Nhóm tiếp tục dùng Claude Code để soạn nháp, nhưng **không đưa bản nháp vào nhánh chính khi chưa có người thứ hai duyệt và tính lại các số trọng yếu**. Đây là đề xuất có điều kiện: hiện trạng đã đo trên 3 lab, còn luồng mới chưa chạy thử.

## 1. Triệu chứng và nguyên nhân

Khi làm phần bài chung, bản nháp do Claude Code soạn được coi là xong trước khi người khác đọc, rồi lỗi mới lộ ra ở bước rà chéo (W3). Có hai nguyên nhân gốc:

- **A1, workflow:** không có điểm bàn giao bắt buộc giữa "nháp" và "xong". AI soạn cả bài trong một lượt nên việc chia phần mất tác dụng.
- **A2, tin cậy:** thiếu kiểm độc lập các số trọng yếu. Ở Day 23, việc đối chiếu giữa các tệp và tự soi theo rubric vẫn bỏ sót tính lại chi phí theo giờ trực; đây là cách giải thích phù hợp với bằng chứng, chưa chứng minh toàn bộ nguyên nhân gốc.

## 2. Bằng chứng và framework

- Trong 3 lab gần nhất (Day 23–25, 09–11/12/2026), **0/3 lab** có dấu vết người thứ hai rà trước mốc "xong". Sau mốc đó phải sửa **17 điểm nội dung**, riêng Day 23 là 15.
- Day 23: chi phí đợt thử **16,5 triệu đồng** vẫn còn nguyên sau lần tự soi theo rubric. Người rà phát hiện cách tính bỏ sót giờ trực; số sửa lại là khoảng **84 triệu đồng**.
- Day 25: không có điểm sửa nào, nhưng Bài 1–3 được ghi "đã chốt" 4 phút sau bản nháp. Vì vậy không thể kết luận là không có lỗi.
- Chính bài Lab 26 này cũng vào `main` lúc 11:20 ngày 12/12, trước khi có người rà. Ca này ghi riêng, không cộng vào 3 lab trên. Nó cho thấy chỉ mở pull request là chưa đủ, phải bật bắt buộc duyệt.

Phân tích theo **Mollick** cho thấy việc chọn kết luận đang bị giao luôn cho AI, nên nhóm đưa việc này về cho người. **Chuỗi kiểm soát tin cậy** cho thấy lớp bị thiếu là tính lại độc lập, nên nhóm thêm bảng căn cứ.

Giới hạn: mẫu chỉ có 3 lab với cùng một người soạn chính, và git không ghi lại trao đổi ngoài repo.

## 3. Can thiệp chính

| Nguyên nhân | Thay đổi | Phụ trách | Xong khi |
|---|---|---|---|
| A1 | Người phụ trách tự chốt ý chính trước khi gọi AI; nháp ở nhánh riêng; cần 1 người khác duyệt mới vào `main` | Đào Quang Huy | `main` bắt buộc 1 lượt duyệt, có mẫu pull request |
| A2 | Nháp kèm bảng căn cứ; người rà tính lại số trọng yếu trước khi xem cách AI tính | Vũ Văn Chủ | 100% số trọng yếu có tên người tính lại |

## 4. Căn cứ quyết định

| Chỉ số | Hiện tại | Mục tiêu |
|---|---|---|
| M1 · Nhận định đúng căn cứ trong nháp AI | Chưa đo | ≥ 90% |
| M2 · Lab được rà chéo trước mốc "xong" | 0/3 | 100% |
| M3 · Điểm sửa nội dung sau mốc "xong" | 15 – 2 – 0 | ≤ 2 ở mọi lab |
| M4 · Lỗi trọng yếu lọt vào bản nộp | Chưa đo | 0 |
| M5 · Thời gian từ nháp đủ phần đến bản cuối | Trung vị 77 phút | Trung vị ≤ 120 phút |

**Không chọn Tiếp tục** vì M2 và M3 chưa đạt, M1 và M4 chưa có số. **Không chọn Dừng** vì chưa có bằng chứng lỗi trọng yếu lọt vào bản nộp, và ở Day 23 người rà đã chặn được lỗi. Tốc độ không làm đổi kết luận: Day 25 chỉ mất 27 phút đến commit cuối nhưng không có dấu vết rà trước. Sau đối chiếu thời gian commit gốc, baseline M5 sửa từ 116–77–23 thành 116–77–27 phút; trung vị hiển thị vẫn 77 phút.

**Nhóm sẽ đổi quyết định khi:**

- **Sang Dừng:** có nội dung bịa trình bày như thật, lộ dữ liệu cá nhân, hoặc M4 ≥ 1 ở 2 lab trong cùng kỳ. Khi đó người tự viết, và chỉ thử lại sau khi sửa kiểm soát.
- **Sang Dừng một phần:** M1 < 80% trên ít nhất 60 nhận định, xét ngày 12/02/2027 và 14/03/2027. Khi đó AI chỉ soạn chữ, người tính mọi số.
- **Sang Tiếp tục thử:** cả 5 chỉ số đạt mục tiêu trên ít nhất 3 lab, xét ngày 12/02/2027. Chỉ áp dụng cố định nếu ngày 14/03/2027 vẫn đạt.

## 5. Việc tiếp theo

| Việc | Ai | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Đo baseline M1, M4 trên 3 lab cũ, 20 nhận định mỗi lab | Vũ Văn Chủ | 19/12/2026 | Codex đã rà thử 20 mục/lab và một phần số trọng yếu; [tổng hợp](baseline-m1-m4-vuvanchu.md). Chủ cho biết không có bản AI nguyên trạng nên M1 chính thức chưa đo; M4 chưa chốt, Anh chưa kiểm lại ngẫu nhiên 10 dòng |
| Bật bắt buộc 1 lượt duyệt cho `main`. [Mẫu pull request kèm bảng căn cứ](../.github/pull_request_template.md) đã soạn ngày 12/12 | Đào Quang Huy | 19/12/2026 | Vỹ thử gộp khi chưa duyệt: phải bị chặn |
| [Bảng theo dõi M1–M5 và phút rà](metric-tracker.md) đã lập và nhập lại baseline ngày 12/12; bổ sung M1/M4 khi Chủ kiểm xong | Vũ Đức Anh | 19/12/2026 | Tái tính được M2 = 0/3, M3 = 15–2–0 và trung vị M5 77 phút; M1/M4 và phút rà cũ vẫn ghi "Chưa đo" |
| Chạy luồng mới trên 1 lab, họp quyết định lần đầu | Cả nhóm, Huy chủ trì | 13/01/2027 | M2 đạt, M4 = 0 |

## Sử dụng AI

- **Dùng vào việc gì:** Claude Code đọc đề, trích mốc thời gian và thay đổi từ lịch sử git cùng nhật ký AI của các lab cũ, đề xuất nguyên nhân, soạn nháp toàn bộ dashboard và memo.
- **Dữ liệu:** không tạo phỏng vấn, log hay kết quả thử. Số chưa có được ghi "Chưa đo". Ngưỡng và mục tiêu là đề xuất.
- **Kiểm lại:** số trong mục 2 được đối chiếu với commit gốc bằng lệnh git. Việc phân loại "điểm sửa nội dung" do AI đề xuất.
- **Phần Vũ Đức Anh, có AI hỗ trợ:** dùng Codex đọc mục 6–7, mô phỏng W1–W3 trên giấy với chính Lab 26, rà các nhánh thiếu người/thiếu nguồn và lập bảng theo dõi. Dùng Python tính lại bộ số 116, 77, 23 của hướng dẫn; sau đó truy xuất sáu commit gốc qua GitHub API, tính chênh lệch đến giây và hiệu chỉnh M5 thành 115–77–27 phút, trung vị hiển thị vẫn 77. Đây là rà tài liệu có AI hỗ trợ, chưa phải pilot hay xác nhận duyệt độc lập của một người; không suy đoán trải nghiệm cá nhân hoặc phút rà chưa có log.
- **Hiệu chỉnh M5 lần cuối:** Claude Code (Huy dùng) phát hiện Day 23 còn commit cuối `8b74895` lúc 13:04:25 mà bộ số 115–77–27 của Anh chưa tính. Đã kiểm bằng git và sửa thành 116–77–27 phút để cả ba lab dùng cùng quy tắc; trung vị và quyết định không đổi.
- **Phần Đỗ Hồng Vỹ, có AI hỗ trợ:** dùng Antigravity (Gemini) truy xuất lịch sử commit và diff Day 25 qua GitHub API, chạy thử 3 ca giả định của mục 9 và đối chiếu từng số liệu giữa memo với dashboard. Vỹ trực tiếp xác nhận thực tế ngoài GitHub của Day 25 (chưa đọc/góp ý trước 18:28 → giữ 0/3), xác nhận nhận phần việc M2/hạn 19/12 và kiểm lại toàn bộ sửa đổi; chưa thay thế lượt duyệt độc lập trên pull request.
- **Phần Vũ Văn Chủ, có AI hỗ trợ:** Codex đối chiếu nhật ký Day 23, commit và nội dung ô trong bảng tính Day 24, tính lại chi phí từ giả định giờ trực, đơn giá và hạ tầng; ghi nguồn, phép tính và giới hạn tại [biên bản rà](review-vuvanchu.md). Codex rà thử 20 mục mỗi lab và một phần số trọng yếu; các tỷ lệ và M4 chính thức chưa chốt, chi tiết ở [tổng hợp](baseline-m1-m4-vuvanchu.md). Chủ cho biết đã góp ý ngoài Git ở cả Day 23 và 25 trước khi lên nhánh chính, nhưng không nhớ nội dung và thời điểm cụ thể; điều này chưa khớp với lời Vỹ về Day 25. Chưa thay cho lượt duyệt độc lập của người thật.
- **Chốt M2 và M3:** Claude Code đối chiếu góp ý của Chủ với nhật ký Day 23, nơi 9 góp ý và 4 thay đổi bảng điểm được ghi riêng, rồi đề xuất M2 = 0/3 và M3 = 15–2–0. Huy quyết định chốt theo đề xuất này.
- **Rà chéo của nhóm (bắt buộc trước khi nộp, theo chính can thiệp A1).** Bản nháp đã vào `main` trước khi rà, nên đây là rà bù theo hành động của M2. Đào Quang Huy là người soạn nên không tính là người rà:

| Người rà | Phần rà | Kết quả, đã giữ hoặc sửa gì |
|---|---|---|
| Vũ Văn Chủ | Mục 2, số 13 điểm sửa, nguyên nhân A2 | Codex đã đối chiếu nhật ký, commit và ô bảng tính gốc, tính lại 83,96 triệu đồng; giữ cách đếm 2 điểm Day 24 với giới hạn đã nêu và sửa cách diễn đạt A2. Chủ cho biết có góp ý ngoài Git trước khi Day 23 và Day 25 lên nhánh chính nhưng không nhớ chi tiết; đề nghị kiểm lại M2 và 11 điểm Day 23/tổng 13. Sau đó nhóm trưởng chốt M2 = 0/3, M3 = 15–2–0 (tổng 17); [chi tiết](review-vuvanchu.md), Chủ đã đồng ý, theo Huy ghi lại ngày 12/12. |
| Vũ Đức Anh | Workflow, bàn giao, ngưỡng M1–M5 | Đã mô phỏng W1–W3 với Codex, sửa B1/B2/B3, làm rõ mẫu M1 và lập [bảng theo dõi](metric-tracker.md); giữ target và tạm giữ hạn phản hồi 60 phút, sửa 45 phút để thử. Đã đối chiếu sáu commit gốc, hiệu chỉnh M5 thành 115–77–27 phút (trung vị hiển thị 77), hoàn thiện MSSV/tiêu đề cá nhân trong TEAM và đồng bộ tài liệu sau cập nhật của Vỹ; [biên bản rà](review-vuducanh.md) không thay cho người thật duyệt pull request. |
| Đỗ Hồng Vỹ | Bằng chứng Day 25, lộ trình, luật quyết định, memo khớp dashboard | Đã kiểm bằng chứng Day 25, mục 8–9 và đối chiếu memo–dashboard bằng cách đọc diff `b99d838...6b46cdd` (cùng commit cuối `1e1d87a`), xác nhận không có góp ý ngoài GitHub trước 18:28 và thử 3 ca giả định (khớp 3/3). Giữ M2 = 0/3, 0 điểm sửa nội dung Day 25, trung vị 77 phút, quyết định SỬA và nhận phần việc M2/hạn 19/12. Đã sửa điều kiện qua Ngày 60 đủ 5 chỉ số, vá lỗ hổng biên `M4 ≥ 1` và trung vị M5 ở mục 9 dòng 3, ghi rõ mốc Tết 06/02/2027 và đồng bộ M5 ở memo; đề nghị bổ sung cột MSSV vào `TEAM.md` theo `SUBMISSION.md`, chi tiết tại [biên bản rà](review-dohongvy.md); chưa thay cho lượt duyệt pull request. |
