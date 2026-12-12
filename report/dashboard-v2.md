# Dashboard Hành Động v2 · Claude Code trong việc làm bài lab nhóm

> **Quyết định hiện tại: SỬA.** Giữ Claude Code để soạn nháp, nhưng không bản nháp nào được coi là bản chốt khi chưa có người thứ hai rà. Đây là đề xuất có điều kiện: luồng mới chưa chạy thử. Bản tóm tắt cho người quyết định: [decision-memo.md](decision-memo.md).

> **Chốt M2 và M3 sau lượt rà của Chủ, 12/12/2026:** nhóm trưởng chốt **M2 = 0/3** và **M3 = 15–2–0**. M2 chỉ tính lượt rà có dấu vết trước mốc "xong". Chủ cho biết có góp ý trực tiếp ngoài Git ở Day 23 và Day 25 nhưng không nhớ nội dung hay thời điểm; Vỹ cho biết Day 25 không có. Hai lời kể chưa khớp và không kiểm chứng được, nên ghi lại ở đây chứ không tính vào M2. M3 của Day 23 sửa từ 11 thành 15 vì lần đếm đầu bỏ sót 4 thay đổi bảng điểm. Xem [biên bản rà của Chủ](review-vuvanchu.md).

> **M1/M4, kiểm hồi cứu 12/12:** Đã rà thử 20 mục mỗi lab và một phần số trọng yếu. Chủ cho biết không có bản AI nguyên trạng; M1 chính thức chưa đo và M4 chưa chốt. Xem [tổng hợp và giới hạn](baseline-m1-m4-vuvanchu.md).

**Cách đọc số trong bài.** `Đã đo` là số lấy lại được từ lịch sử git hoặc nhật ký AI của các lab cũ. `Chưa đo` là chưa có số, kèm kế hoạch đo. `Mục tiêu` là mức mong muốn, không phải kết quả.

## 1. Phạm vi

| Mục | Nội dung |
|---|---|
| Công cụ AI | **Claude Code** (trợ lý chạy trong IDE), chức năng đọc đề, rubric và repo cũ để soạn nháp tài liệu Markdown, slide, bảng tính |
| Nhóm người dùng | **Sinh viên làm bài lab theo nhóm 2–4 người** ở Track 1, trực tiếp dùng Claude Code để soạn phần bài chung |
| Vai khác | Người rà: thành viên không soạn phần đó. Người chốt: nhóm trưởng. Người nhận đầu ra: giảng viên, trợ giảng chấm bài |
| Mục tiêu công việc | Bài nhóm đúng đề, mỗi con số có căn cứ, mọi thành viên giải thích được kết luận. "Dùng AI nhiều hơn" không phải mục tiêu |
| Dữ liệu dùng để chẩn đoán | 3 lab gần nhất có phần làm chung hoặc chốt chung với nhóm: **Day 23, Day 24, Day 25** (09–11/12/2026). Nguồn: lịch sử git, `AI_SUPPORT_LOG.md`, `TASK.md`, hướng dẫn bàn giao |

### Ba workflow

| Trường | W1 · Soạn nháp phần bài chung | W2 · Kiểm căn cứ của số liệu và nhận định | W3 · Rà chéo và chốt bản nộp |
|---|---|---|---|
| Điểm bắt đầu | Nhóm nhận đề; người soạn nhận đầu tiên | Trong nháp có một con số hoặc nhận định ảnh hưởng tới kết luận | Người rà nhận bản nháp đủ phần |
| Đầu vào | Đề, rubric, bài lab cũ của nhóm | Nguồn gốc, giả định, công thức | Bản nháp, rubric, bảng căn cứ |
| Các bước hiện tại | Người soạn giao đề; Claude Code soạn trọn gói các phần; người soạn đọc lại | Claude Code tự đối chiếu số giữa các tệp, chạy script; người soạn duyệt | Gửi link, người rà góp ý, người soạn cùng Claude Code sửa |
| Đầu ra, điểm kết thúc | Nháp đủ phần được commit | Mỗi nhận định: có nguồn, ghi là ước lượng, hoặc bị bỏ | Mọi góp ý được đóng (nhận, hoặc từ chối có lý do), bản cuối nằm trên `main` |
| Ngoài phạm vi | Phần cá nhân bắt buộc tự viết | Dữ liệu có thông tin cá nhân: không đưa vào AI | Khiếu nại điểm, gia hạn: hỏi giảng viên |

### Triệu chứng

**Ở bước cuối của W1, nhóm đưa bản nháp do Claude Code soạn lên nhánh chính như bản đã xong, rồi mới phát hiện lỗi nội dung ở W3.** Trong cả 3 lab, không có dấu vết người thứ hai rà trước mốc đó (0/3). Sau mốc đó có 17 điểm nội dung phải sửa: Day 23 có 15, Day 24 có 2, Day 25 có 0.

**Đơn vị quan sát:** một ca là một bài lab có phần làm chung hoặc chốt chung giữa ít nhất 2 người và có dùng Claude Code.

- **Mốc "xong"**: lần đầu bản có đủ các phần đề yêu cầu xuất hiện trên nhánh chính. Dùng cùng một mốc cho trước và sau can thiệp.
- **Một điểm sửa nội dung**: một thay đổi về số, ngưỡng, phạm vi hoặc luật quyết định. Một góp ý được nhận tính là 1, dù phải sửa ở nhiều tệp.
- **Không tính**: lỗi chính tả, đổi tên tệp, điền MSSV hoặc điểm cá nhân còn chờ, tích checklist, xuất lại PDF.
- **Loại khỏi mẫu**: Day 21, 22 vì là bài cá nhân.

## 2. Bằng chứng đã đo

| Lab | Nháp đủ phần | Bản cuối | Khoảng cách | Điểm sửa nội dung sau mốc "xong" | Căn cứ |
|---|---|---|---:|---:|---|
| Day 23 | 09/12, 11:08:36 | 13:04:25 | **116 phút** (115,82 trước làm tròn) | **15** = 2 do tự soi + 9 góp ý của người rà + 4 thay đổi bảng điểm được nhận | Commit [`ef741f1`](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/ef741f1), [`bf1032b`](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/bf1032b), [`9a5fab5`](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/9a5fab5), [`8b74895`](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/8b74895) và nhật ký AI |
| Day 24 | 10/12, 10:00:27 | 11:17:10 | **77 phút** (76,72 trước làm tròn) | **2** = thời gian thử 6 → 3 tháng; viết lại luật xử lý | Commit [`2b2ab4f`](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/commit/2b2ab4f), [`ecedf5b`](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/commit/ecedf5b) |
| Day 25 | 11/12, 18:24:36 | 18:51:17 | **27 phút** (26,68 trước làm tròn) | **0** | Commit [`b99d838`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/b99d838), [`b94c47e`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/b94c47e), [`1e1d87a`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/1e1d87a) |

**Hiệu chỉnh M5 sau đối chiếu commit gốc ngày 12/12:** dùng `committer.date`, đổi sang UTC+7, lấy chênh lệch đến giây rồi làm tròn đến phút gần nhất. Mọi lab đều lấy commit cuối trên nhánh chính, kể cả commit chỉ hoàn thiện hồ sơ: Day 23 là `8b74895` (xuất lại slide PDF), Day 25 là `1e1d87a` thay cho mốc tích checklist `6b46cdd` (23 phút). Baseline hiện hành là **116–77–27**, trung vị vẫn **77 phút**. Các bộ 116–77–23 và 115–77–27 trong biên bản rà là số trước hiệu chỉnh.

**Ca rõ nhất, Day 23.** Bản nháp ghi lỗ tối đa của đợt thử là **16,5 triệu đồng**. Số này đã được đối chiếu giữa slide và bảng lộ trình, rồi còn nguyên sau lần tự soi theo rubric lúc 11:15. Người rà chỉ ra nó chỉ tính phút duyệt, trong khi chính bài đó bố trí 2 người trực 17 giờ mỗi ngày. Sau khi giảm còn 1 người mỗi ca và tính theo giờ trực, số đúng là khoảng **84 triệu đồng**, gấp hơn 5 lần. Con số này nằm ngay trong ô kết luận của slide xin duyệt.

**Day 25 có 0 điểm sửa nhưng chưa chắc là tốt.** Bảng phân công giao 4 bài cho 3 người. Trên thực tế một người dùng Claude Code soạn nháp cả 4 bài trong một commit lúc 18:24, và Bài 1–3 được ghi "đã chốt" lúc 18:28. Commit đầu tiên của thành viên khác sau bản nháp là lúc 18:35. Trưởng nhóm Day 25 từng xác nhận trước 18:28 chưa có góp ý ngoài GitHub của Vỹ hoặc Chủ; Chủ lại nhớ là có trao đổi trực tiếp, nhưng không nhớ nội dung và thời điểm. Mốc M2 là nháp đủ phần lên `main` lúc **18:24:36**, sớm hơn mốc ghi "đã chốt"; góp ý trước 18:28 chưa đủ chứng minh xảy ra trước mốc M2. Diff `report/team/` đến bản cuối có 0 điểm sửa nội dung. Commit cuối trên `main` là [`1e1d87a`](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/1e1d87a) lúc 18:51:17, chỉ chỉnh câu chữ `TASK.md`/`TEAM.md`; M5 vẫn tính thời gian hoàn thiện hồ sơ nên dùng **27 phút**, không loại commit này vì ít thay đổi nội dung.

**Chính bài Lab 26 này lặp lại triệu chứng.** Ngày 12/12/2026, Claude Code soạn nháp trọn gói dashboard và memo (commit `434562f`, 11:16). Pull request #1 được gộp vào `main` lúc 11:20, khi những người rà chưa đọc và phần của họ còn để trống. Mở pull request mà không bắt buộc duyệt thì chưa chặn được lỗi, nên A1 phải gồm cả cài đặt bắt buộc 1 lượt duyệt. Ca này ghi riêng, **không cộng vào baseline** vì chưa có bản cuối để đếm M3 và M5; nếu chỉ tính M2 thì là 0/4.

Bản có phần rà của nhóm vào `main` lúc 21:01 cùng ngày qua pull request #4. Trước đó Chủ, Anh và Vỹ đã có biên bản rà, nhưng **chưa ai bấm duyệt trên GitHub** và `main` chưa bật bắt buộc duyệt. Vì vậy can thiệp A1 chưa được thực hiện đầy đủ ngay ở bài này; việc bật bắt buộc duyệt giao cho Huy, hạn 19/12/2026.

**Hạn chế của bằng chứng**

- Chỉ có 3 ca, cùng một người soạn chính. Không suy ra cho các nhóm khác.
- Git không ghi trao đổi miệng hay tin nhắn. "0/3" nghĩa là không có dấu vết, không phải chắc chắn không ai rà. Riêng Day 23 và Day 25, Chủ cho biết có trao đổi trực tiếp nhưng không xác định được nội dung và thời điểm.
- Số điểm sửa ở Day 23 do nhật ký tự khai. Ca này có người rà kỹ, nên số lỗi cao một phần vì tìm kỹ hơn.
- Bản nháp Day 25 vẫn chờ điểm cá nhân của hai thành viên ở Bài 4. Nhóm vẫn tính là đủ phần vì phần còn thiếu không phải nội dung do AI soạn.
- Day 20 là ca ngược: lab kéo dài nhiều ngày, hai người tự gắn riêng 30 nhãn và rà các chân dung trước bản cuối. Vì vậy vấn đề nằm ở cách tổ chức, không phải lúc nào dùng Claude Code cũng xảy ra.

## 3. Quét năm vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| Sẵn sàng | Nhóm có quyền dùng công cụ, có đề và rubric. Day 23 thiếu tệp kinh tế sản phẩm nên chi phí phải ước lượng | Mức truy cập công cụ của từng thành viên | Có tín hiệu, không phải điểm nghẽn chính |
| **Workflow** | Claude Code soạn trọn gói rồi mới tới người khác; 0/3 lab có dấu vết rà trước mốc "xong" | Trao đổi ngoài git | **Có tín hiệu → A1** |
| Con người | Người soạn và người rà ở các lab đã xem đều có dùng AI; người rà Day 23 góp ý kỹ và được nhận 9/9. Chưa thấy dấu hiệu không muốn làm | Mỗi người tự giải thích được bao nhiêu phần bài do AI soạn | Chưa đủ dữ liệu |
| **Tin cậy** | Số 16,5 triệu qua được cả đối chiếu chéo tệp lẫn tự soi. Day 22: một số con số AI nhớ sẵn không có trong nguồn, phải bỏ | Tỷ lệ nhận định sai trong nháp thô | **Có tín hiệu → A2** |
| Đo lường | Có nhật ký AI, nhưng ghi theo việc, không ghi số nhận định đã kiểm nên không có mẫu số | Công sức rà thật sự (phút làm việc) | Có tín hiệu, xử lý bằng Khối B |

## 4. Framework đã chọn

| Câu hỏi cần giải | Framework | Kết quả và thay đổi trong thiết kế |
|---|---|---|
| Bước nào AI làm, bước nào người phải giữ? (A1) | **Mollick** | Hiện cả việc chọn kết luận lẫn soạn chữ đều giao AI trong một lượt. Vì vậy thiết kế mới tách "chọn kết luận" về `Just Me` và cắt nháp theo từng phần có người phụ trách |
| Lỗi lọt qua lớp kiểm nào? (A2) | **Chuỗi kiểm soát tin cậy** | Day 23 có đối chiếu các tệp và tự soi theo rubric, nhưng vẫn bỏ sót tính lại độc lập chi phí theo giờ trực; một số sai có thể khớp ở mọi tệp. Bằng chứng phù hợp với giả thuyết thiếu lớp kiểm độc lập, chưa xác định nguyên nhân duy nhất. Vì vậy thêm bảng căn cứ và bước tính lại độc lập |

Không dùng ADKAR vì chưa có bằng chứng người dùng không muốn hoặc không biết dùng. Không dùng Readiness Check vì công cụ đã được dùng và use case đã rõ.

**Ranh giới theo Mollick**

| Bước | Mức | Lý do |
|---|---|---|
| Chọn kết luận chính và ngưỡng quyết định | `Just Me` | Nhóm phải bảo vệ được trước người chấm |
| Soạn câu chữ, dựng bảng, soạn bảng căn cứ | `Delegated` | AI nhanh, người phụ trách phần đó kiểm từng dòng |
| Tính lại số trọng yếu | `Just Me` (người rà) | Để AI tự kiểm số của mình là lớp đã thất bại ở Day 23 |
| Kiểm link hỏng, ô trống, giới hạn số chữ | `Automated` | Rủi ro thấp, có luật đúng/sai rõ; script lỗi thì kiểm tay theo checklist |
| Duyệt bản chốt | `Just Me` (nhóm trưởng) | Chịu trách nhiệm cuối; AI không được duyệt |

## 5. Khối A · Chẩn đoán và can thiệp

| Trường | A1 | A2 |
|---|---|---|
| Triệu chứng, vùng, workflow | Bản nháp thành "bản xong" trước khi người thứ hai đọc · **Workflow** · W1 → W3 | Số sai trong kết luận qua được bước tự kiểm · **Tin cậy** · W2 |
| Bằng chứng | 0/3 lab có dấu vết rà trước mốc "xong". Day 25: nháp cả 4 bài trong một commit, 4 phút sau ghi đã chốt Bài 1–3 | Day 23: 16,5 triệu còn nguyên sau lần tự soi, người rà sửa thành khoảng 84 triệu. Day 22: có số AI nhớ sẵn không nằm trong nguồn |
| **Nguyên nhân gốc** | **Luồng việc không có điểm bàn giao bắt buộc giữa "nháp" và "xong".** AI soạn nhanh cả bài nên việc chia phần mất tác dụng, và rà chéo bị đẩy xuống cuối | **Thiếu bước kiểm độc lập cho số trọng yếu.** Day 23 đã đối chiếu các tệp và tự soi rubric nhưng chưa tính lại chi phí từ giả định giờ trực; đây là giả thuyết giải thích phù hợp, cần kiểm thêm |
| Cách giải thích khác | Do sát hạn nộp. Kiểm lại: so lab có trên 24 giờ với lab trong ngày ở mốc ngày 60 | Do thiếu dữ liệu đầu vào. Kiểm lại: ghi loại lỗi (thiếu dữ liệu, sai giả định, sai phép tính) ở baseline M1 |
| Framework | Mollick | Chuỗi kiểm soát tin cậy |
| **Can thiệp chính** | Mỗi phần có người phụ trách tự chốt ý chính trước khi gọi Claude Code; nháp nằm trên nhánh riêng; chỉ vào `main` khi người khác đã duyệt pull request | Mỗi nháp kèm **bảng căn cứ**; người rà **tính lại từ đầu vào** mọi số trọng yếu trước khi xem cách AI tính |
| Owner | Đào Quang Huy | Vũ Văn Chủ |
| Dấu hiệu hoàn thành | Nhánh `main` bật chế độ bắt buộc 1 lượt duyệt; mẫu pull request có trong repo | Mẫu bảng căn cứ có trong repo; 100% số trọng yếu có dòng "người tính lại" |
| Chỉ số liên kết | **M2, M3, M5** | **M1, M4** |

**Số trọng yếu** là số mà nếu sai thì quyết định, ngưỡng hoặc mức tiền đề xuất phải đổi.

## 6. Workflow trước và sau

### W1 · Soạn nháp phần bài chung

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu, kết thúc | Nhận đề → nháp đủ phần nằm trên `main` | Nhận đề → nháp đủ phần nằm trên nhánh riêng, nhãn "Nháp" |
| Bước 1 | Một người giao cả đề cho Claude Code | Nhóm chia phần; **mỗi người phụ trách tự viết 3 gạch đầu dòng**: kết luận, căn cứ, điều chưa biết |
| Bước 2 | Claude Code soạn tất cả các phần | Claude Code soạn từng phần theo 3 gạch đầu dòng, **kèm bảng căn cứ** |
| Bước 3 | Người soạn đọc lại rồi commit lên `main` | Người phụ trách đọc từng dòng, mở pull request; ghi tên người soạn, người rà không soạn phần đó, người dự phòng và nhóm trưởng nhận bản chốt |
| Đường lui | Không quy định | Claude Code không truy cập được hoặc sai hai lần ở cùng một chỗ: người phụ trách tự viết phần đó |

### W2 · Kiểm căn cứ

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu, kết thúc | Nháp có số → số khớp giữa các tệp | Nháp có số → mỗi số có nguồn, ghi ước lượng, hoặc bị bỏ |
| Bước 1 | Claude Code đối chiếu số giữa các tệp | Người phụ trách đánh dấu số trọng yếu trong bảng căn cứ |
| Bước 2 | Chạy script định dạng | Script kiểm định dạng; **người rà tính lại số trọng yếu từ đầu vào**, rồi mới so với số của AI |
| Bước 3 | Người soạn duyệt | Lệch quá 5%, khác giả định, hoặc sai số làm đổi quyết định/ngưỡng dù không quá 5%: góp ý `Chặn`, trả về W1. Người soạn sửa xong phải gửi lại đúng người rà để tính lại và đóng góp ý. Không tìm được nguồn: ghi "ước lượng" và không dùng làm căn cứ chính |
| Đường lui | Không quy định | Người rà không tính lại được: bỏ số khỏi kết luận, nêu cách đo sau |

Mẫu bảng căn cứ, điền bằng ca thật của Day 23:

| Nhận định | Trọng yếu? | Đầu vào và giả định | Nguồn | Trạng thái | Người tính lại | Kết quả |
|---|---|---|---|---|---|---|
| Chi phí đợt thử 16,5 triệu đồng | Có | 1.020 đ × 180 yêu cầu × 90 ngày; chỉ trả lương cho phút duyệt | Bảng chi phí trong bài | Ước lượng | Người rà | **Không đạt**: người trực được trả theo ca, không theo phút |

### W3 · Rà chéo và chốt

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu, kết thúc | Gửi link sau khi bài đã ở `main` → sửa xong | Mở pull request → người rà duyệt, nhóm trưởng gộp vào `main` |
| Bước 1 | Người rà đọc cả bài, không có danh sách ưu tiên | Người rà xem kết luận và số trọng yếu trước, phần chữ sau |
| Bước 2 | Góp ý qua tin nhắn | Góp ý ngay trên dòng của pull request, gắn loại: `Chặn` hoặc `Nên sửa` |
| Bước 3 | Người soạn cùng Claude Code sửa, tự đóng góp ý | Người phụ trách sửa; **chỉ người nêu góp ý `Chặn` mới được đóng** |
| Đường lui | Không quy định | Tranh chấp quá 15 phút: nhóm trưởng quyết, ghi lý do vào pull request |

### Bàn giao

| Bàn giao | Khi nào | Người giao → người nhận | Thông tin tối thiểu | Hạn | Quá hạn thì |
|---|---|---|---|---|---|
| B1 · W1 → W2 | Nháp một phần xong, có bảng căn cứ và tên người rà | Người phụ trách → người rà của phần đó | Link pull request, bảng căn cứ, 1 câu kết luận, điều chưa chắc, tên người dự phòng không soạn phần đó | Giao muộn nhất 4 giờ trước hạn nộp; người rà phản hồi trong 60 phút, muộn nhất 3 giờ trước hạn nộp | Chuyển sang người dự phòng đã ghi tên, thêm tối đa 30 phút; không tự duyệt |
| B2 · W2 → W1 → W2 | Có số không đạt hoặc không có căn cứ | Người rà → người phụ trách → chính người rà | Dòng sai, cách tính lại, loại lỗi; link commit sửa và kết quả tính lại | Sửa trong 45 phút từ lúc nhận góp ý; người rà kiểm lại trong 30 phút từ commit sửa | Bỏ số chưa kiểm khỏi kết luận, ghi "chưa kiểm" ở bảng căn cứ và gửi lại người rà; góp ý `Chặn` chỉ đóng khi người nêu xác nhận |
| B3 · W3 → chốt | Hết góp ý `Chặn`, người rà đã duyệt bản sửa cuối | Người rà → nhóm trưởng | Trạng thái duyệt gắn với commit cuối, danh sách góp ý đã đóng | Muộn nhất 60 phút trước hạn nộp | Dùng bản đã duyệt gần nhất; loại phần chưa duyệt khỏi bản nộp và ghi trong bàn giao. Nếu chưa có bản được duyệt, nhóm trưởng xử lý theo quy định gia hạn của lớp |

**Ngân sách thời gian đề xuất, chưa đo pilot:** gọi hạn nộp là D. Từ D−240 đến D−60 có 180 phút: 60 phút phản hồi + 30 phút chuyển người dự phòng + 45 phút sửa + 30 phút rà lại + 15 phút xử lý tranh chấp. Một vòng sửa có thể nằm trong cửa sổ này; thêm vòng sửa thì phải giao sớm hơn hoặc dùng bản đã duyệt. Giữ tạm mức 60/45 phút để thử, chưa khẳng định phù hợp thực tế. Tổng thời gian chờ tối đa có thể vượt target M5 = 120 phút; M5 phải đo riêng, không suy ra từ hạn bàn giao. [Kết quả rà trên giấy của Anh](review-vuducanh.md).

### Ba ca thử trên giấy

| Ca | Đi qua luồng mới thế nào |
|---|---|
| Ca chuẩn | Ba gạch đầu dòng → nháp và bảng căn cứ → người rà tính lại khớp → duyệt → vào `main` |
| Thiếu dữ liệu | Bảng căn cứ ghi "chưa có nguồn" → người rà không tính lại được → ghi "chưa đo" kèm kế hoạch đo, không làm căn cứ chính |
| AI sai nghe hợp lý (16,5 triệu) | Người rà tính từ số giờ trực trước khi xem số của AI → lệch xa hơn 5% → góp ý `Chặn` → sửa trước khi vào `main` |

### Kiểm soát ở ba thời điểm

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | Chỉ đưa đề, rubric, bài của nhóm và dữ liệu đã ẩn danh; dùng bản đề mới nhất trên repo lớp. Thiếu đầu vào thì ghi "chưa biết", không yêu cầu AI tự điền | Người phụ trách phần | Pull request có ô "đầu vào đã dùng" |
| Khi có đầu ra AI | Không có bảng căn cứ thì không được mở rà. Số không có nguồn thì không vào kết luận | Người rà | M1, số dòng "không đạt" |
| Sau khi dùng đầu ra | Trong 48 giờ sau nộp, rút 20 nhận định để kiểm lại. Lỗi ghi vào sổ lỗi trong 24 giờ kể từ khi phát hiện. Cùng loại lỗi lặp lại ở 2 lab: ngừng giao việc đó cho Claude Code, người tự làm, đến khi 1 lab liền không còn lỗi đó | Vũ Văn Chủ | M4, số lỗi lặp |

## 7. Khối B · Đo lường và quyết định

| Trường | M1 · Nhận định đúng căn cứ trong nháp AI | M2 · Rà chéo trước mốc "xong" | M3 · Điểm sửa nội dung sau mốc "xong" | M4 · Lỗi trọng yếu lọt vào bản nộp | M5 · Thời gian từ nháp đủ phần đến bản cuối |
|---|---|---|---|---|---|
| **Cấp** | **Sản phẩm** (đầu ra AI thô) | **Workflow** | **Workflow** | **Workflow** (đầu ra đã qua người kiểm) | **Workflow** |
| Công thức, đơn vị | Số nhận định đúng và truy được căn cứ ÷ số nhận định được rút mẫu, % | Số lab có ít nhất 1 người không soạn duyệt, có dấu vết, trước mốc "xong" ÷ số lab trong kỳ | Số điểm sửa nội dung, đếm theo từng lab | Số lỗi ở số trọng yếu tìm thấy sau khi nộp, đếm theo từng lab | Chênh lệch `committer.date` giữa hai commit, tính theo giây rồi đổi ra phút; dùng trung vị và làm tròn đến phút gần nhất khi hiển thị |
| **Baseline** | **Chưa đo.** Đo ngược trên nháp gốc Day 23 (`ef741f1`), Day 24 (`2b2ab4f`), Day 25 (`b99d838`), 20 nhận định mỗi lab, xong trước 19/12/2026 | **0/3 lab** · Đã đo theo dấu vết, 09–11/12/2026 | **15 – 2 – 0** (trung vị 2, tổng 17, 3 lab) · Đã đo | **Chưa đo.** Đo ngược trên bản cuối của 3 lab trên, trước 19/12/2026 | **116 – 77 – 27 phút** (trung vị hiển thị 77, 3 lab) · Đã đối chiếu commit gốc |
| **Target** | ≥ 90% | 100% | ≤ 2 ở mọi lab | 0 | Trung vị ≤ 120 phút |
| Ngưỡng hành động | < 90%: sửa. < 80% trên ít nhất 60 nhận định: dừng giao số liệu cho AI theo mục 9; dưới 60 nhận định thì chưa đủ mẫu để đổi quyết định theo ngưỡng này | < 100% | > 2 ở bất kỳ lab nào | ≥ 1 | Trung vị > 120 phút |
| **Dữ liệu đo** | Rút ngẫu nhiên 20 nhận định từ nháp AI gốc đã lưu, dưới 20 thì lấy hết; đối chiếu bảng căn cứ và nguồn, tính cả nhận định thiếu nguồn là không đạt | Người duyệt, commit được duyệt và thời điểm duyệt pull request so với lần đầu nháp đủ phần vào `main` | Commit và góp ý sau mốc "xong" | Kiểm lại trong 48 giờ sau nộp và nhận xét của người chấm; baseline lab cũ là kiểm hồi cứu bản cuối, ghi riêng ngày kiểm | Thời gian commit nháp đủ phần đầu tiên và bản cuối; cùng múi giờ UTC+7 |
| Tần suất | Mỗi lab | Mỗi lab | Mỗi lab | Mỗi lab | Mỗi lab |
| **Owner** | Vũ Văn Chủ | Đỗ Hồng Vỹ | Vũ Đức Anh | Vũ Văn Chủ | Vũ Đức Anh |
| **Hành động khi xấu** | Phân loại lỗi; loại chiếm nhiều nhất thì chuyển về người tự làm ở lab sau | Không gộp vào `main`; rà bù trước khi nộp, thiếu người thì dùng thành viên thứ ba | Xem lại góp ý nào lẽ ra phải bắt ở W2, thêm vào danh sách kiểm của người rà | Sửa và báo người chấm nếu còn hạn; ngừng dùng AI cho loại số đó | Cắt phần phải rà còn kết luận và số trọng yếu; chia nháp nhỏ hơn |

**Đọc chỉ số cho đúng**

- M3 chỉ có nghĩa khi M2 đạt. Day 25 có M3 = 0 nhưng M2 không đạt, nên không được coi là chất lượng tốt.
- Lỗi người rà bắt được *trước* mốc "xong" ghi riêng, không tính vào M3. Bắt được nhiều là luồng đang hoạt động.
- M1 đo AI thô, M4 đo bài đã qua người. M1 thấp mà M4 = 0 nghĩa là người đang gánh lỗi cho AI.
- M5 là thời gian trôi qua, không phải công sức. Khi thử sẽ ghi thêm phút rà thật.
- Kỳ không có lab nhóm nào thì ghi "không có dữ liệu", không ghi 0%.
- Gộp M1 theo tổng số nhận định đạt ÷ tổng số được kiểm, không lấy trung bình các tỷ lệ khi mẫu khác nhau. Mẫu 0 dòng hoặc chưa kiểm thì ghi "Chưa đo"; thiếu dữ liệu M1/M4 không được coi là đạt. M4 = 0 chỉ được ghi sau khi đã kiểm, kèm phạm vi mẫu; không có báo lỗi chưa đủ để kết luận 0.
- M3 tính từng vấn đề một lần dù sửa nhiều tệp; không tính lỗi bắt trước mốc "xong". M5 sau hiệu chỉnh sắp 26,68; 76,72; 115,82 phút nên trung vị hiển thị là **77 phút**; với số lab chẵn lấy trung bình hai giá trị giữa. So ngưỡng bằng giá trị chưa làm tròn để không bỏ qua ca vừa quá 120 phút. Khi M5 xấu vẫn phải rà toàn bộ số trọng yếu và đóng mọi góp ý `Chặn`.
- Anh giữ [bảng theo dõi M1–M5 và phút rà](metric-tracker.md); Chủ xác nhận M1/M4, Vỹ xác nhận M2, Anh tổng hợp M3/M5. Dữ liệu Day 23–25 trong bảng là nhập lại baseline của mục 2, không phải kết quả luồng mới.

## 8. Lộ trình 30–60–90 ngày

Ngày 0 là **14/12/2026**. Nếu lab của khóa học kết thúc sớm, dùng các bài nhóm khác có cùng định nghĩa ca (có dùng Claude Code và ít nhất 2 người làm hoặc chốt chung).

| Mốc | Việc phải xong | Phụ trách | Dữ liệu xem | Điều kiện qua | Không qua thì |
|---|---|---|---|---|---|
| **Ngày 30** · 13/01/2027 | Đo baseline M1, M4 (trước 19/12). Có mẫu bảng căn cứ và mẫu pull request; bật bắt buộc 1 lượt duyệt. Thử luồng mới trên 1 lab | Chủ: baseline. Huy: [mẫu pull request kèm bảng căn cứ](../.github/pull_request_template.md) (đã soạn 12/12), quyền nhánh. Anh: [bảng theo dõi](metric-tracker.md) (đã lập 12/12). Vỹ: thử gộp PR chưa duyệt trước 19/12, kiểm M2 | 60 nhận định baseline; 1 lab thử | Đủ baseline; lab thử có M2 đạt và M4 = 0 | Chưa mở rộng; sửa mẫu hoặc bước bị bỏ qua rồi thử lại 1 lab |
| **Ngày 60** · 12/02/2027 | Chạy luồng mới trên tổng cộng ít nhất 3 lab, ưu tiên chốt trước kỳ nghỉ Tết Nguyên Đán (06/02/2027) hoặc dời mốc họp sang tuần sau Tết nếu chưa đủ mẫu. Ghi phút rà và loại lỗi | Huy: điều phối. Chủ: kiểm mẫu. Anh: tổng hợp số. Vỹ: kiểm M2, đối chiếu luật ở mục 9 | M1–M5 của ít nhất 3 lab, khoảng 60 nhận định | Cả 5 chỉ số đạt target trên ít nhất 3 lab (M1 ≥ 90%, M2 = 100%, M3 ≤ 2 ở mọi lab, M4 = 0, trung vị M5 ≤ 120 phút) | Theo luật ở mục 9; dưới 3 lab thì gia hạn, chưa kết luận |
| **Ngày 90** · 14/03/2027 | So trước và sau; chốt người giữ bảng căn cứ; quyết định dùng làm quy ước cố định | Huy quyết định, Chủ, Anh và Vỹ cùng xác nhận | M1–M5 của kỳ ngày 60–90, so với baseline | Cả 5 chỉ số đạt target, trên ít nhất 3 lab của kỳ này | Giữ ở mức thử và sửa, hoặc dừng theo mục 9 |

## 9. Luật quyết định

Xét từ trên xuống, dừng ở dòng đầu tiên khớp. **Chất lượng và rủi ro (M4, M1, M2) luôn đứng trước tốc độ (M5).**

| Ưu tiên | Quyết định | Kích hoạt bởi | Khi nào xét | Hành động | Người thực hiện | Kiểm lại |
|---:|---|---|---|---|---|---|
| 1 | **DỪNG ngay** | Có số liệu, phỏng vấn hoặc trích dẫn bịa trình bày như thật; hoặc lộ dữ liệu cá nhân; hoặc M4 ≥ 1 ở 2 lab trong cùng kỳ | Ngay khi phát hiện | Ngừng dùng Claude Code cho phần bài chung, người tự viết; gỡ nội dung sai, báo giảng viên | Huy dừng, Chủ tìm nguyên nhân | Chỉ thử lại sau khi sửa kiểm soát và qua 1 lab thử có M4 = 0 |
| 2 | **DỪNG một phần** | M1 < 80% trên ít nhất 60 nhận định | Ngày 60, ngày 90 | Claude Code chỉ còn soạn chữ; mọi số do người tính | Chủ | Đo lại M1 sau 2 lab |
| 3 | **SỬA** | M4 ≥ 1 ở một lab; hoặc M1 < 90% chưa kích hoạt dòng 2; hoặc M2 < 100%; hoặc có lab M3 > 2; hoặc trung vị M5 > 120 phút; hoặc chưa đủ mẫu | Sau mỗi lab và ở mỗi mốc | Làm theo dòng "Hành động khi xấu" của chỉ số đó | Owner của chỉ số | Lab kế tiếp |
| 4 | **TIẾP TỤC thử** | Cả 5 chỉ số đạt target, trên ít nhất 3 lab | Ngày 60 | Giữ nguyên luồng, chạy kỳ thứ hai | Huy | Ngày 90 |
| 5 | **Áp dụng cố định** | Dòng 4 đạt ở hai kỳ liên tiếp, có người giữ bảng căn cứ | Ngày 90 | Đưa vào quy ước nhóm cho mọi bài sau | Huy, cả nhóm xác nhận | Kiểm mẫu mỗi tháng |

**Khi chỉ số trái chiều:** nhanh hơn (M5 giảm) mà phải sửa nhiều hơn (M3 tăng) hoặc còn lỗi lọt (M4 ≥ 1) thì chọn **SỬA** hoặc **DỪNG**, không tiếp tục. Chậm hơn baseline 77 phút nhưng M1, M2, M4 đạt và M5 không quá 120 phút thì chấp nhận.

**Trạng thái ngày 12/12/2026:** M2 = 0/3 (Lab 26 cũng không đạt), có lab M3 = 15, M1 và M4 chưa đo → khớp dòng 3 → **SỬA**. Mẫu 60 nhận định vẫn nhỏ, nên kết quả gần ngưỡng 80% hoặc 90% phải đo thêm một lab trước khi đổi quyết định. [Biên bản rà Day 25, lộ trình và luật quyết định của Vỹ](review-dohongvy.md).
