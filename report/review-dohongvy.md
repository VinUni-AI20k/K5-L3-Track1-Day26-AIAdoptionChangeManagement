# Kết quả rà của Đỗ Hồng Vỹ · Day 25, lộ trình và quyết định

> **Cập nhật M3, 12/12/2026:** M3 hiện hành là **15–2–0**, tổng 17; số 11–2–0 và tổng 13 bên dưới là số lúc rà. M2 vẫn là 0/3.

> **Đính chính M5, 12/12/2026:** Day 23 còn commit cuối `8b74895` lúc 13:04:25, nên M5 là 116 phút (6.949 giây), không phải 115. Baseline hiện hành là **116–77–27 phút**, trung vị vẫn **77 phút**. Nội dung bên dưới giữ nguyên như lúc rà.

**Ngày:** 12/12/2026 · **Phạm vi:** [dashboard mục 2 (Day 25), mục 8, mục 9](dashboard-v2.md), đối chiếu [memo](decision-memo.md) với dashboard, việc giao cho Vỹ (memo mục 5, owner M2 ở dashboard mục 7) và hồ sơ nộp bài [SUBMISSION.md](../SUBMISSION.md). Antigravity (Gemini) hỗ trợ truy xuất lịch sử commit/diff Day 25 qua GitHub API, chạy thử 3 ca giả định và đối chiếu số liệu; Đỗ Hồng Vỹ trực tiếp xác nhận thực tế ngoài GitHub của Day 25 và xác nhận nhận việc. Tài liệu này nằm trên nhánh riêng `vy/ra-cheo-lab26` (mở pull request gộp vào `huy/ra-cheo-lab26`), không thay thế lượt **Approve** của người thật trên PR #2.

> Cập nhật tích hợp của Anh ngày 12/12: hai commit của Vỹ đã lấy vào nhánh chung. Anh đã bổ sung MSSV `2A202603714` và chuẩn hóa cả bốn tiêu đề cá nhân trong TEAM, giải quyết mục hồ sơ còn mở bên dưới. Sau đối chiếu sáu commit gốc, baseline M5 hiện hành là **115–77–27 phút**, trung vị hiển thị vẫn **77 phút**; các số 116/23 và nhận xét giữ mốc checklist trong biên bản dưới đây được giữ như kết quả lượt rà đầu, đã thay bằng cách tính trong [bổ sung của Anh](review-vuducanh.md#bổ-sung-kiểm-m5-từ-commit-gốc-sau-cập-nhật-của-vỹ).

## 1. Kiểm chứng bằng chứng Day 25 (Dashboard mục 2)

- **Xác nhận rà trước mốc 18:28 (11/12/2026):** Đỗ Hồng Vỹ (trưởng nhóm Day 25) xác nhận trước 18:28 không đọc bản nháp và không góp ý ngoài GitHub (tin nhắn hay nói miệng), cũng như không có trao đổi ngoài GitHub từ Vũ Văn Chủ trước mốc này. Do đó giữ nguyên **M2 = 0/3**.
- **Đối chiếu mốc git (UTC+7)** trên repo `Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management`:
  - `b99d838` (18:24:36): Đào Quang Huy commit nháp README, Bài 1–4, phần cá nhân Huy và checklist QA.
  - `b94c47e` (18:28:45): Huy cập nhật `TASK.md` ghi "đã chốt" đề tài và Bài 1–3 (sau bản nháp 4 phút).
  - `0e5f07f` (18:35:25): commit đầu tiên của thành viên khác sau bản nháp (Vũ Văn Chủ cập nhật phần cá nhân).
  - `6b46cdd` (18:47:53): Huy xác nhận việc 30 ngày của Chủ và tích checklist `SUBMISSION.md` (khoảng cách từ `b99d838` là **23 phút**).
  - `1e1d87a` (18:51:17): commit cuối thực tế trên `main` (Vỹ chỉnh câu chữ trạng thái `TASK.md` và mô tả đóng góp của Chủ trong `TEAM.md`, khoảng cách **27 phút**). Không làm thay đổi nội dung `report/team/`; giữ mốc **23 phút** theo `6b46cdd` và dù lấy 23 hay 27 phút thì trung vị M5 của 3 lab (23–77–116 hoặc 27–77–116) vẫn là **77 phút**.
- **Kiểm tra diff `b99d838...6b46cdd` (và đến `1e1d87a`) trên `report/team/`:**
  - `01-stakeholder.md`: 0 thay đổi.
  - `02-pitch-raci.md`: 0 thay đổi.
  - `03-ai-team.md`: chỉ sửa 1 dòng chú thích bối cảnh từ `(giả định, chờ trưởng nhóm chốt trong README)` sang `` `(theo README, liên kết ../../README.md trong repo Day 25)` ``; không đổi số liệu, ngưỡng, phạm vi hay kiến trúc team.
  - `04-team-health-growth.md`: chỉ bỏ ghi chú chờ điểm, điền điểm cá nhân của Vỹ và Chủ, tính trung bình (`2,7 / 3,0 / 4,0 / 2,3`), khoảng thấp–cao và câu nhận xét chỗ lệch lớn nhất (*Tinh thần team*, 3–5); không đổi kế hoạch 30 ngày, ngưỡng hay quyết định.
- **Kết luận:** xác nhận **0 điểm sửa nội dung** ở Day 25 theo đúng định nghĩa tại mục 1 dashboard.

## 2. Thử luật quyết định (Mục 9) và lỗi biên đã sửa

### Thử 3 ca giả định

| Ca giả định | M1 | M2 | M3 | M4 | M5 | Số lab | Kết quả theo luật mục 9 | Khớp đáp án? |
|---:|---|---:|---|---:|---:|---:|---|---|
| 1 | 85% trên 60 nhận định | 100% | 1 ở mỗi lab | 0 | 90 phút | 3 | **SỬA** (dòng 3: M1 từ 80% đến dưới 90%) | Khớp |
| 2 | 75% trên 60 nhận định | 100% | 1 ở mỗi lab | 0 | 50 phút | 3 | **DỪNG một phần** (dòng 2: M1 < 80% trên ≥ 60 nhận định; chất lượng đứng trước M5) | Khớp |
| 3 | 95% trên 40 nhận định | 100% | 0 ở mỗi lab | 0 | 60 phút | 2 | **SỬA** (dòng 3: mới có 2 lab, chưa đủ mẫu ≥ 3 lab) | Khớp |

### Lỗi biên phát hiện ở mục 9 dòng 3 (đã sửa)

| Vị trí | Câu cũ | Vấn đề | Đã sửa thành |
|---|---|---|---|
| Mục 9, dòng 3 (`SỬA`) | `M4 = 1 ở một lab` | Bị hở nếu 1 lab duy nhất có `M4 ≥ 2` (dòng 1 chỉ kích hoạt khi `M4 ≥ 1 ở 2 lab trong cùng kỳ`) | `M4 ≥ 1 ở một lab` |
| Mục 9, dòng 3 (`SỬA`) | `M1 từ 80% đến dưới 90%` | Chưa nói rõ ca `M1 < 80%` khi chưa đủ 60 nhận định (chưa kích hoạt dòng 2) | `M1 < 90% chưa kích hoạt dòng 2` |
| Mục 9, dòng 3 (`SỬA`) | `M5 > 120 phút` | Thiếu chữ `trung vị` so với mục 7 (có thể hiểu nhầm là từng lab) | `trung vị M5 > 120 phút` |

## 3. Rà lộ trình 30–60–90 ngày (Dashboard mục 8)

- **Chặn (đã sửa) · Điều kiện qua Ngày 60 (`12/02/2027`):** bản cũ chỉ ghi `M1 ≥ 90%, M2 = 100%, M4 = 0`, bỏ sót `M3 ≤ 2 ở mọi lab` và `trung vị M5 ≤ 120 phút` dù mục 9 dòng 4 và memo mục 4 yêu cầu **cả 5 chỉ số đạt mục tiêu trên ít nhất 3 lab**. Đã sửa khớp đủ cả 5 chỉ số.
- **Nên sửa (đã sửa) · Tính khả thi và lịch Tết 2027:** Mùng 1 Tết Nguyên Đán 2027 rơi vào **06/02/2027**, ngay sát mốc Ngày 60 (`12/02/2027` = Mùng 7 Tết). Nếu xếp việc sát mốc này nhóm khó đủ 3 lab. Đã sửa lộ trình theo hướng ưu tiên chốt 3 lab trước kỳ nghỉ Tết hoặc dời mốc họp sang tuần sau Tết nếu chưa đủ mẫu; đồng thời ghi rõ ở dòng mở đầu mục 8 rằng bài nhóm thay thế (nếu khóa học kết thúc sớm) phải đúng định nghĩa ca ở mục 1 (có dùng Claude Code và ≥ 2 người làm/chốt chung).
- **Đồng bộ Ngày 30 (`13/01/2027`):** cập nhật trạng thái [bảng theo dõi](metric-tracker.md) Anh đã lập ngày 12/12 và ghi rõ việc thử gộp PR chưa duyệt của Vỹ trước hạn `19/12/2026`.

## 4. Đối chiếu Memo ↔ Dashboard và hồ sơ `SUBMISSION.md`

### Đối chiếu số liệu

| Hạng mục | Trong `decision-memo.md` | Trong `dashboard-v2.md` | Kết quả |
|---|---|---|---|
| Kỳ mẫu baseline | 3 lab (Day 23–25, 09–11/12/2026) | 3 lab (Day 23–25, 09–11/12/2026) | Khớp |
| M2 hiện tại | 0/3 lab | 0/3 lab | Khớp |
| M3 hiện tại | 11 – 2 – 0 (tổng 13) | 11 – 2 – 0 (trung vị 2, tổng 13) | Khớp |
| Ca Day 23 | 16,5 triệu → ~84 triệu | 16,5 triệu → ~84 triệu | Khớp |
| Ca Day 25 | 0 điểm sửa; "đã chốt" sau 4 phút; mất 23 phút | 0 điểm sửa; 18:24 → 18:28 (4 phút), → 18:47 (23 phút) | Khớp |
| Ca Lab 26 | Vào `main` 11:20 ngày 12/12 trước khi rà; ghi riêng | Commit `434562f` (11:16), gộp PR #1 (11:20); ghi riêng | Khớp |
| M1, M4 hiện tại | Chưa đo | Chưa đo (đo 20 nhận định/lab trước 19/12/2026) | Khớp |
| M5 hiện tại và mục tiêu | Trung vị 77 phút · mục tiêu `≤ 120 phút` (cũ thiếu chữ `Trung vị`) | Trung vị 77 phút · target `Trung vị ≤ 120 phút` | Đã sửa memo |
| Nhánh đổi quyết định | Dừng / Dừng một phần (cũ thiếu mốc xét 12/02, 14/03) / Tiếp tục thử | Mục 9: Dừng / Dừng một phần (Ngày 60, 90) / Tiếp tục thử / Cố định | Đã sửa memo |
| Hạn việc tiếp theo | 19/12/2026 và 13/01/2027 | 19/12/2026 (Ngày 30), 13/01/2027, 12/02/2027, 14/03/2027 | Khớp |

### Góp ý còn mở ngoài phạm vi rà của Vỹ

- **Chặn (đã bổ sung khung trong PR #3, còn chờ thành viên điền nốt) · `TEAM.md` thiếu cột `MSSV` và định dạng `HoVaTen-MSSV`:** theo [SUBMISSION.md](../SUBMISSION.md#2-hồ-sơ-phải-có-trong-fork) và mẫu gốc của repo đề, bảng thành viên bắt buộc có cột `MSSV` và mục cá nhân theo mẫu `HoVaTen-MSSV`. Đã khôi phục cột `MSSV` (điền MSSV đã xác minh của Huy `2A202603642`, Chủ `2A202603873`, Vỹ `2A202604107`) và đổi mục của Vỹ thành `DoHongVy-2A202604107`; còn chờ Vũ Đức Anh điền `MSSV` và Huy, Chủ, Anh cập nhật tiêu đề `HoVaTen-MSSV`.

## 5. Xác nhận phần việc của Đỗ Hồng Vỹ

- Đồng ý nhận vai trò **Owner chỉ số M2** ở [dashboard mục 7](dashboard-v2.md#7-khối-b--đo-lường-và-quyết-định) (xác nhận dấu vết duyệt trên từng pull request trước khi gộp).
- Đồng ý việc kiểm lại can thiệp A1 ở [memo mục 5](decision-memo.md#5-việc-tiếp-theo): thử gộp một pull request khi chưa có người duyệt để xác nhận GitHub chặn lại, hạn **19/12/2026**.
- Đồng ý đầu việc tại các mốc **Ngày 30, 60, 90** ở [dashboard mục 8](dashboard-v2.md#8-lộ-trình-306090-ngày).
