# Day 25 · Kiểm hồi cứu M1 và M4

**Ngày kiểm:** 12/12/2026 (UTC+7). **Người thực hiện:** Codex hỗ trợ Vũ Văn Chủ; Chủ và Vũ Đức Anh cần kiểm lại, không coi đây là xác nhận đã ký của họ.

**Nguồn:** [nháp `b99d838`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/tree/b99d838), [bản cuối `1e1d87a`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/tree/1e1d87a). [TEAM ở nháp](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/TEAM.md) khai Claude Code soạn nháp Bài 1–4. Đây là bản nháp công khai đầu tiên; Chủ cho biết không có bản AI nguyên trạng, nên không chứng minh từng câu là đầu ra nguyên văn của AI. Chủ xác nhận repo này là bài đã nộp; commit cuối trên `main` được dùng làm đại diện bản nộp theo dashboard, nhưng chưa biết commit chính xác tại thời điểm nộp. Không có nhận xét của người chấm.

## M1 · Mẫu thử 20 đoạn nội dung

Không dùng tỷ lệ dưới đây làm **M1 chính thức**: một dòng bảng hoặc đoạn có thể chứa nhiều nhận định; mẫu chưa tách toàn bộ mệnh đề độc lập và chưa bao gồm README do AI soạn. Không suy kết quả mẫu này ra toàn bộ nháp. Cách phân loại là kiểm tra căn cứ có trong repo, không tự xác nhận trải nghiệm ngoài Git.

**Phạm vi lấy mẫu định trước:** bốn tệp `report/team/01-stakeholder.md`, `02-pitch-raci.md`, `03-ai-team.md`, `04-team-health-growth.md` ở nháp. Một đơn vị là một đoạn hoặc một dòng dữ liệu Markdown có nội dung phân tích, dữ kiện, giả định, phương án hay quyết định của bốn bài; loại tiêu đề, lời chỉ dẫn của đề, dòng trống, bảng tiêu đề, chỗ trống chưa điền và sơ đồ Mermaid trùng bảng vai trò. Đơn vị được định danh `bài-số dòng`, ví dụ `01-012`. Danh sách **56 đơn vị** dưới đây là toàn bộ theo quy tắc đơn vị này, có cả đề xuất và giả định; không lấy chọn theo kết quả kiểm:

```text
01-005 01-011 01-012 01-014 01-020 01-021 01-022 01-023 01-024 01-025 01-027
02-005 02-006 02-010 02-011 02-012 02-013 02-015 02-017 02-021 02-023 02-027 02-028 02-029 02-030 02-031 02-032 02-034
03-005 03-007 03-008 03-009 03-010 03-011 03-012 03-013 03-046 03-047 03-048 03-049 03-050 03-051 03-052 03-058 03-059 03-060 03-062
04-011 04-012 04-013 04-014 04-022 04-023 04-024 04-026 04-027
```

**Rút mẫu tái lập:** tính SHA-256 của chuỗi UTF-8 `20261212:` ghép với từng ID, sắp tăng dần theo digest byte, lấy 20 ID đầu (có thể chạy Python sau với chuỗi ID phía trên; sau đó sắp ID cho dễ đọc):

```python
import hashlib
ids = """DÁN 56 ID TRONG KHỐI TRÊN""".split()
sample = sorted(sorted(ids, key=lambda i: hashlib.sha256(('20261212:' + i).encode('utf-8')).digest())[:20])
print(' '.join(sample))
```

Trong bảng, **Đạt** chỉ nói phần đã kiểm có căn cứ phù hợp với loại nội dung; **Không đạt** là nháp trình bày điều chưa có căn cứ như sự thật; **Chưa kiểm** là cần quyết định của nhóm hoặc bằng chứng bên ngoài, không tự coi là đúng. Các ID liên kết trực tiếp đúng dòng nháp. Khi tính M1 chính thức, định nghĩa hiện tại quy định **thiếu nguồn là không đạt**; bảng này vẫn tách trường hợp chưa kiểm để tránh nhầm giữa thiếu căn cứ và biết chắc sai.

| ID, nội dung rút ra | Đánh giá sơ bộ và căn cứ / loại lỗi |
|---|---|
| [01-012](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/01-stakeholder.md#L12) Nhà cung cấp trung lập; sinh viên ủng hộ; cố vấn trung lập | Chưa kiểm: [bối cảnh Bài 1](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/01-stakeholder.md#L5) ghi thái độ là nhận định cần gặp xác minh; không có phỏng vấn. |
| [01-020](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/01-stakeholder.md#L20) Trưởng PĐT là champion có điều kiện, mối lo và kế hoạch | Chưa kiểm: thái độ là giả định được đánh dấu ở L5; quyền và mối lo chưa có xác nhận của người liên quan. |
| [01-027](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/01-stakeholder.md#L27) Cố vấn và nhà cung cấp trung lập, được/mất | Chưa kiểm: thái độ có nhãn giả định ở L5, lợi ích/thiệt hại chưa có ý kiến các bên. |
| [02-005](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L5) Trưởng PĐT duyệt pilot và dùng chính thức | Không đạt: quyền được khẳng định nhưng không có quyết định phân quyền hay xác nhận bên ngoài; [RACI L32](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L32) cũng ghi cần xác nhận. Lỗi: khẳng định chưa có căn cứ. |
| [02-006](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L6) Mối lo của Trưởng PĐT là bot sai quy chế | Chưa kiểm: Bài 1 L5 ghi thái độ cần xác minh; chưa có phỏng vấn người này. Nguy cơ chỉ là giả định tình huống. |
| [02-013](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L13) Đề nghị Trưởng PĐT duyệt pilot 4 tuần và cử chuyên viên | Đạt như một đề xuất: phù hợp phạm vi 4 tuần và chuyên viên duyệt trong [pitch L10–12](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L10); không chứng minh họ đã đồng ý. |
| [02-015](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L15) Một sai sót có thể khiến sinh viên mất học kỳ | Chưa kiểm: câu giả định dưới nhãn phản biện có thể gặp, không phải trường hợp thực tế; mức độ tác động tùy quy chế. |
| [02-021](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L21) Luật RACI mỗi việc một A và ít nhất một R | Đạt theo [yêu cầu CP2 của TASK](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/TASK.md#L46); đây là quy ước bài tập, không kiểm được vai trò ngoài đời. |
| [02-023](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L23) Ba thành viên và vai trò team | Đạt trong phạm vi phân vai đề xuất cho tình huống trong nháp; danh sách ba người khớp [TEAM](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/TEAM.md#L10). Chưa chứng minh năng lực hay công việc thực tế. |
| [02-030](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L30) RACI theo dõi chỉ số pilot | Đạt về cấu trúc một A, một R theo [TASK](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/TASK.md#L46); phân công chỉ là đề xuất, chưa xác nhận thực hiện. |
| [02-032](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L32) Trưởng PĐT A quyết định dùng chính thức | Chưa kiểm: dòng đã ghi *cần xác nhận*; cấu trúc có một A, một R nhưng thẩm quyền thực tế chưa có chứng cứ. |
| [03-005](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L5) Chatbot học vụ, ba người | Đạt ở mức bối cảnh **giả định chờ chốt**, đúng nhãn của chính nháp; thành viên có trong [TEAM](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/TEAM.md#L10). Không xem là bằng chứng sản phẩm có thật. |
| [03-008](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L8) Chọn kiến trúc tập trung | Đạt như lựa chọn thiết kế có lý do theo [L9–11](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L9); chưa chứng minh đây là phương án tối ưu hay đã triển khai. |
| [03-009](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L9) Một sản phẩm, một nguồn, ba người; cần bộ kiểm thử chung | Chưa kiểm: bối cảnh L5 là giả định; nhu cầu và cơ chế quyết định là đánh giá thiết kế, chưa có tài liệu nguồn độc lập về sản phẩm. |
| [03-011](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L11) Rủi ro xa nghiệp vụ và họp chuyên viên hằng tuần | Chưa kiểm: rủi ro và giải pháp là dự kiến; không có lịch họp hoặc xác nhận chuyên viên. |
| [03-047](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L47) Huy là kỹ sư AI, phụ trách RAG và kiểm thử | Đạt trong phạm vi phân vai đề xuất, nhất quán với [Bài 2 L23](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L23); không suy ra năng lực thực tế hay các việc đã hoàn tất. |
| [03-052](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L52) Chưa cần MLOps, cần khi mở rộng | Chưa kiểm: đánh giá nhu cầu tương lai, không có tải dự kiến hay tiêu chí nhân lực để kiểm chứng. |
| [03-059](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/03-ai-team.md#L59) Ưu tiên tự tuyển kỹ sư tích hợp thứ hai | Chưa kiểm: đề xuất xếp thứ tự; chưa có ngân sách, thị trường tuyển dụng hay cam kết nguồn lực. |
| [04-014](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/04-team-health-growth.md#L14) Huy chấm tốc độ 3; chưa có đường đưa bản sửa cho người dùng | Chưa kiểm: nháp [phiếu điểm](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/working/04-diem-ca-nhan.md) có điểm Huy 3, nhưng chưa có chứng cứ độc lập cho phát biểu về hệ thống. |
| [04-022](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/04-team-health-growth.md#L22) Kế hoạch ~100 câu và chấm bốn tuần | Đạt như kế hoạch có owner và dấu hiệu kiểm tra; [pitch L12](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/b99d838/report/team/02-pitch-raci.md#L12) ghi rõ chưa có số đo, khoảng 100 là kế hoạch, không phải số đã thu thập. |

**Kết quả thử:** 8 đoạn đạt, 1 đoạn không đạt, 11 đoạn chưa kiểm. Đây là đánh giá từng đoạn, không phải 8/20 M1 chính thức; trong 11 đoạn có cả giả định hợp lệ nhưng chưa có xác nhận và những phần nhiều mệnh đề. Cần thống nhất đơn vị nhận định, lập đủ khung nhận định của toàn bộ nháp AI và rút lại mẫu trước khi nhập M1 vào dashboard. Không coi việc nháp nói cùng một điều ở hai tệp là xác nhận độc lập.

## M4 · Đối chiếu hồi cứu số Team Health

**Phạm vi đã kiểm:** bốn bộ điểm cá nhân → trung bình một chữ số thập phân, khoảng thấp–cao và mức lệch lớn nhất ở [Bài 4 bản cuối](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/1e1d87a/report/team/04-team-health-growth.md#L7), dùng [phiếu điểm cá nhân bản cuối](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/blob/1e1d87a/report/working/04-diem-ca-nhan.md#L5). Đây là điểm tự đánh giá, không phải đo chất lượng sản phẩm. Kiểm phép tính và chép số, không xác nhận tâm trạng hay thảo luận trực tiếp.

| Khía cạnh | Điểm Vỹ–Chủ–Huy | Tính độc lập | Đối chiếu |
|---|---|---|---|
| Chất lượng AI | 2–3–3 | 8/3 = 2,7; khoảng 2–3 | Khớp |
| Tiến độ | 3–3–3 | 9/3 = 3,0; khoảng 3–3 | Khớp |
| Tinh thần team | 5–3–4 | 12/3 = 4,0; khoảng 3–5, độ lệch 2 | Khớp, lệch lớn nhất trong bốn khía cạnh |
| Tốc độ ra sản phẩm | 2–2–3 | 7/3 = 2,3; khoảng 2–3 | Khớp, trung bình thấp nhất trong bốn khía cạnh |

**Kết quả hồi cứu:** 0 lỗi tính/chép số phát hiện trong **4 bộ số Team Health đã kiểm**; không phải kết luận M4 = 0 cho toàn bộ bài. Các con số đề xuất khác như 4 tuần, ~100 câu, ngưỡng 90%/100% và thời hạn trong kế hoạch là mục tiêu/giả định, không phải số đo; chưa có cơ sở đánh giá tính phù hợp ngoài đời hoặc xác nhận thực hiện. Cũng chưa có nhận xét người chấm. Vì vậy **M4 Day 25 toàn bài vẫn chưa đo đủ**; cần thống nhất toàn bộ số trọng yếu và kiểm nguồn, kèm phản hồi người chấm nếu có. Baseline là kiểm hồi cứu ngày 12/12, không khẳng định đã kiểm trong 48 giờ sau nộp.
