# Day 23 · Kiểm hồi cứu M1/M4 của Vũ Văn Chủ

**Ngày rà:** 12/12/2026. Codex thực hiện theo yêu cầu của Chủ; Chủ và Anh cần đọc, xác nhận và kiểm chéo. **M1 chưa đo hợp lệ; M4 chưa chốt.** Đây là bằng chứng rà sơ bộ, chưa phải phép đo chính thức 20 nhận định AI thô.

## Nguồn và giới hạn

- Dashboard chọn [nháp nhóm ef741f1](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/ef741f1) và [bản cuối nhóm 8b74895](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/8b74895). [Nhật ký ở nháp](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/AI_SUPPORT_LOG.md) ghi Claude soạn và Huy duyệt, có bước đối chiếu, chạy script và điều chỉnh. Commit đủ phần là **nháp đã có can thiệp**, chưa xác minh được đầu ra AI thô của từng nhận định.
- Chủ xác nhận [repo cá nhân Day 23](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap) là link đã nộp. Commit cuối hiện có là [af564cc](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap/commit/af564cc04f0448b26fa5e0bc0b2f62ecc01a33ac), lúc 17:21 ngày 09/12, sau bản cuối nhóm lúc 13:04. Nội dung đã viết lại và khác bản nhóm; **chưa xác định được commit tại thời điểm nộp**. Phép rà dưới đây dùng mốc nhóm theo dashboard và không khẳng định đó là bản cá nhân đã nộp.
- Nguồn số quá khứ được đối chiếu với [Day 21: phân tích tại 4538ddd](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/4538ddd4842eca05caabc0b1ed3dcd9bde22f527/ngay-21/4-analysis.md) và [quyết định](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/4538ddd4842eca05caabc0b1ed3dcd9bde22f527/ngay-21/5-decision.md). Day 21 là báo cáo trong repo, không tự chứng minh dữ liệu vận hành thực.

## Rà thăm dò 20 dòng từ nháp nhóm

Để tránh chọn ví dụ theo kết quả, dùng tập **90 dòng có chữ số** trong sáu tệp Markdown bài làm `0-dau-vao.md` đến `5-slide-lanh-dao.md` tại `ef741f1`: loại dòng trống, dòng bắt đầu bằng `#`, `>`, `|---`; giữ các dòng còn lại có ít nhất một chữ số ASCII. Mã dòng = `tên-tệp:L<số-dòng-1-based>`. Xếp tăng dần SHA-256 của chuỗi UTF-8 `day23-l26|<mã dòng>`, lấy 20 đầu. Danh sách đầy đủ bên dưới giúp tái lập.

Cách chọn này **không tạo mẫu M1 hợp lệ**: tập bỏ nhận định không có số, lẫn chỉ dẫn và số thứ tự, có nhiều nhận định trong một dòng và lặp giữa các tệp. Mỗi dòng dưới đây chỉ kiểm điểm được nêu, không suy ra toàn bộ dòng đúng. Các trường hợp chưa có căn cứ được ghi rõ; không cộng thành tỷ lệ M1.

| ID được chọn | Điểm kiểm | Kết quả và căn cứ |
|---|---|---|
| [1-danh-sach-viec.md:L36](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L36) | Việc 5: Điều 9, 11 được nêu là nghĩa vụ bắt buộc | Chưa kiểm diễn giải luật và thời điểm hiệu lực; bản cuối chuyển thành yêu cầu người phụ trách xác minh. |
| [0-dau-vao.md:L25](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/0-dau-vao.md#L25) | Định nghĩa chỉ số thời gian phản hồi | Là định nghĩa theo dõi do nhóm đặt, không phải khẳng định thực nghiệm để kiểm đúng sai. |
| [0-dau-vao.md:L13](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/0-dau-vao.md#L13) | Chưa có CS9; chi phí là ước lượng | Chưa thể chứng minh không có CS9 ngoài repo; mức chi phí được ghi là ước lượng và chưa xác thực. |
| [2-muc-tu-dong.md:L35](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L35) | Công thức chi phí và biên | Phép tính phù hợp theo giả định phút duyệt và doanh thu dương; công thức không tính lương trực rỗi. |
| [1-danh-sach-viec.md:L33](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L33) | Việc 2: điểm 9,86; v2 có 4 ca regression | Điểm khớp 5 × 4 × 0,8 / 1 × 0,725 × 0,85; 4 ca khớp báo cáo Day 21. Chấm công sức là nhận định chủ quan chưa xác thực. |
| [2-muc-tu-dong.md:L44](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L44) | Mức 2: biên 65%; giá 1.000 đ thì 58% | Đúng số học: 1 − 420/1.200 = 65%; 1 − 420/1.000 = 58%. Mục tiêu biên 60% chưa chứng minh đủ bù chi phí cố định. |
| [5-slide-lanh-dao.md:L13](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/5-slide-lanh-dao.md#L13) | Ngày 30/60/90 và quyết định cổng | 13/01, 12/02, 14/03 khớp ngày 0 là 14/12/2026. Kế hoạch xét cổng ngày 60 khác phương án sửa cuối là ngày 75. |
| [3-lo-trinh-ba-tang.md:L13](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/3-lo-trinh-ba-tang.md#L13) | Kế hoạch 3 nhà xe, 200 rồi 500 ca, chào 10 nhà xe | Là kế hoạch, chưa có bằng chứng kết quả; không chấm như kết quả thực nghiệm. |
| [3-lo-trinh-ba-tang.md:L15](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/3-lo-trinh-ba-tang.md#L15) | Day 21: 66,7%, 94,0%, 4 lỗi/24 ca | Khớp bảng điểm báo cáo Day 21; các ngưỡng còn lại là mục tiêu, không phải kết quả đã đạt. |
| [2-muc-tu-dong.md:L17](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L17) | 0 lỗi trên 1.000 ca cho lỗi thật < 0,3% | Không đạt cách diễn giải: quy tắc ba cho cận trên 95% xấp xỉ, không đảm bảo tỷ lệ thực chắc chắn nhỏ hơn 0,3%; cần giả định lấy mẫu thích hợp. Bản cuối đã sửa. |
| [2-muc-tu-dong.md:L27](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L27) | Hạ tầng 150 đ/yêu cầu | Ghi là ước lượng trong mục B; chưa có hóa đơn hoặc CS9 xác nhận giá trị thật. |
| [1-danh-sach-viec.md:L28](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L28) | Quy ước thang điểm và tự tin 1 | Quy ước chấm chủ quan; căn cứ pháp lý bắt buộc chưa kiểm. |
| [2-muc-tu-dong.md:L42](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L42) | Mức 3: 5%, 308 đ, biên 74% | Theo đầu vào: 270 + 5% × 750 = 307,5 đ, làm tròn 308; biên 74,375% làm tròn 74%. |
| [2-muc-tu-dong.md:L28](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/2-muc-tu-dong.md#L28) | Một phút duyệt mỗi lần | Là ước lượng, chưa có đo thời gian thực. |
| [1-danh-sach-viec.md:L14](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L14) | Day 21 v1 66,7%; giả thuyết prompt v3 | 66,7% khớp 16/24 theo Day 21; hiệu quả prompt v3 là giả thuyết tương lai chưa kiểm. |
| [0-dau-vao.md:L18](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/0-dau-vao.md#L18) | Chưa có nhật ký vận hành từng lượt | Chưa kiểm được nguồn ngoài repo; đây là mô tả tình trạng do nhóm cung cấp. |
| [1-danh-sach-viec.md:L34](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L34) | Điểm việc 3 = 2,39; hạng 6 | Khớp phép tính 4 × 4 × 0,8 / 3 × 0,7 × 0,8 = 2,3893 và thứ hạng trong bảng. Đầu vào mang tính chủ quan. |
| [1-danh-sach-viec.md:L5](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/1-danh-sach-viec.md#L5) | Ngày 0 = 14/12/2026; 60 yêu cầu/nhà xe/ngày | Ngày 0 là quy ước; 60 là ước lượng được gắn nhãn, chưa có phép đo sản lượng. |
| [0-dau-vao.md:L23](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/0-dau-vao.md#L23) | Day 21 v1 field accuracy 94,0% trên 24 ca | Khớp Day 21: 158/168 = 94,0% trên 24 ca; ≥97% là mục tiêu. |
| [4-ra-soat.md:L23](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/ef741f1/ngay-23/4-ra-soat.md#L23) | Giả định dự án thất bại sau 12 tháng | Là chỉ dẫn bài tập khám nghiệm trước, không phải nhận định thực tế để chấm. |

**Giới hạn M1:** Chủ cho biết không có bản xuất AI nguyên trạng. Vì vậy không thể đo lại đúng M1 đầu ra AI thô từ các commit đã duyệt; nếu nhóm chấp nhận dùng nháp commit làm đại diện thì cần thống nhất lại định nghĩa và công bố giới hạn, lập danh sách toàn bộ nhận định nguyên tử rồi rút mẫu, không trộn với kết quả AI thô. Anh kiểm lại ngẫu nhiên 10 dòng sau khi Chủ và nhóm thống nhất mẫu.

### Danh sách đầy đủ của phép rà thăm dò

Dấu `*` đánh dấu dòng được chọn theo thứ tự băm; thứ tự chọn nằm trong bảng trên.

- `0-dau-vao.md`: L5, L13*, L14, L15, L16, L17, L18*, L22, L23*, L24, L25*.
- `1-danh-sach-viec.md`: L5*, L13, L14*, L15, L16, L17, L18, L19, L20, L21, L22, L26, L28*, L30, L32, L33*, L34*, L35, L36*, L37, L38, L39, L40, L41, L43.
- `2-muc-tu-dong.md`: L5, L7, L11, L15, L16, L17*, L18, L22, L24, L26, L27*, L28*, L29, L30, L31, L35*, L39, L40, L41, L42*, L44*.
- `3-lo-trinh-ba-tang.md`: L9, L11, L13*, L14, L15*, L16, L17, L18, L19, L20, L22, L23.
- `4-ra-soat.md`: L5, L9, L13, L14, L15, L16, L17, L18, L19, L23*, L27, L28, L29.
- `5-slide-lanh-dao.md`: L9, L10, L11, L12, L13*, L19, L25, L26.

## M4 · Rà phép tính bản cuối nhóm, phạm vi hẹp

Đối chiếu [mục chi phí bản cuối nhóm](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/8b74895/ngay-23/2-muc-tu-dong.md) và [bảng lộ trình](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/8b74895/ngay-23/3-lo-trinh-ba-tang.md). Đây là kiểm hồi cứu bản nhóm, chưa xác định commit của repo cá nhân tại thời điểm nộp và chưa có nhận xét người chấm. Các số đầu vào là giả định, chưa xác minh giá thực tế.

| Điểm trọng yếu đã tính lại | Kiểm tra độc lập | Kết quả |
|---|---|---|
| Chi phí bốn mức: 1.020; 758; 420; 308 đ/yêu cầu | 120 + 150 + tỷ lệ duyệt × 1/60 × 45.000 | Lần lượt 1.020; 757,5; 420; 307,5 đ, khớp khi làm tròn. |
| Biên bốn mức: 15%, 37%, 65%, 74% | 1 − chi phí chưa làm tròn / 1.200 | 15%; 36,875%; 65%; 74,375%, khớp khi làm tròn. Giá 1.200 đ là giả định. |
| 1.768 giờ nhân sự | 17 × (90 + 14) | Đúng theo giả định một người mỗi ca, thêm một người 14 ngày. |
| 79,6 triệu tiền trực | 1.768 × 45.000 | 79.560.000 đ, làm tròn 79,6 triệu. |
| 4,4 triệu mô hình và hạ tầng | 270 × 180 × 90 | 4.374.000 đ, làm tròn 4,4 triệu. |
| Tổng xấp xỉ 84 triệu | 79.560.000 + 4.374.000 | 83.934.000 đ, khoảng 84 triệu; chưa gồm lương kỹ sư và tích hợp. |
| 5.200 đ/yêu cầu | 83.934.000 / (180 × 90) | Khoảng 5.181 đ, làm tròn khoảng 5.200 đ. |
| 0 lỗi trên 500/1.000/3.000 ca | 3/n × 100% | 0,6% / 0,3% / 0,1% là cận trên 95% xấp xỉ dưới giả định mẫu thích hợp, không phải cam kết chắc chắn về tỷ lệ thật. |

Trong tám nhóm phép tính trên **chưa thấy sai số học trọng yếu**. Không kết luận M4 = 0 cho toàn bài: phạm vi chưa bao gồm mọi số trọng yếu, chưa xác định commit lúc nộp và chưa có nhận xét người chấm. Các giả định giá, số ca, chi phí nhân sự, pháp lý và tính khả thi chưa được chứng thực. M4 toàn bài vẫn **chưa chốt**.

Ước tính 83.960.000 đ trong biên bản cũ cộng chi phí 4,4 triệu đã làm tròn; nếu dùng đầu vào chưa làm tròn thì kết quả là **83.934.000 đ**. Cả hai đều xấp xỉ 84 triệu.

## M4 · Kiểm riêng repo cá nhân Chủ đã nộp

Chủ xác nhận link nộp là repo cá nhân. Các phép rà dưới đây được thực hiện trên commit cuối hiện thấy [af564cc](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap/commit/af564cc04f0448b26fa5e0bc0b2f62ecc01a33ac), **không biết commit này đã tồn tại hay là nội dung hiện hành tại lúc nộp**. Phạm vi gồm các số trong [mức tự động và chi phí](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap/blob/af564cc04f0448b26fa5e0bc0b2f62ecc01a33ac/ngay-23/2-muc-tu-dong.md), [lộ trình](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap/blob/af564cc04f0448b26fa5e0bc0b2f62ecc01a33ac/ngay-23/3-lo-trinh-ba-tang.md) và [slide Markdown](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap/blob/af564cc04f0448b26fa5e0bc0b2f62ecc01a33ac/ngay-23/5-slide-lanh-dao.md). Các ngưỡng, giá và sản lượng là mục tiêu hoặc ước lượng, không được coi là kết quả đo thực tế.

| Điểm kiểm trong bản cá nhân | Đối chiếu và kết quả |
|---|---|
| Day 21 v1 đạt 16/24 ca, 94,0% trường, 4 lỗi nghiêm trọng | Báo cáo Day 21 xác nhận 16/24 = 66,7%, 158/168 = 94,0%, 4 lỗi CF1; nguồn [4-analysis.md tại 4538ddd](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/4538ddd4842eca05caabc0b1ed3dcd9bde22f527/ngay-21/4-analysis.md). |
| Chi phí bốn mức 1.020, 758, 420, 308 đ | Dùng đầu vào trong chính bản cá nhân: 120 + 150 + tỷ lệ duyệt × 45.000/60; lần lượt 1.020, 757,5, 420, 307,5 đ; khớp khi làm tròn. |
| Biên bốn mức 15%, 37%, 65%, 74% | Với giá giả định 1.200 đ, giá trị trước làm tròn là 15%, 36,875%, 65%, 74,375%; khớp. Giá 1.000 đ ở Mức 2 cho 1 − 420/1.000 = 58%. |
| Chi phí thử 90 ngày | 17 × (90 + 14) = 1.768 giờ; × 45.000 = 79.560.000 đ. Mô hình và hạ tầng: 270 × 180 × 90 = 4.374.000 đ. Tổng 83.934.000 đ khớp các giá trị 79,56 triệu, khoảng 4,37 triệu và gần 84 triệu ghi trong bài; chưa gồm kỹ sư, tích hợp. |
| Quy tắc ba: 500, 1.000, 3.000 ca | 3/n lần lượt khoảng 0,6%, 0,3%, 0,1%; bản cá nhân gọi đây là cận trên 95% xấp xỉ và yêu cầu mẫu thích hợp, không khẳng định tỷ lệ thực chắc chắn bằng 0. |
| Tỷ lệ 65% duyệt ở Mức 1 | [Bộ đề Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/4538ddd4842eca05caabc0b1ed3dcd9bde22f527/ngay-21/2-dataset.csv) có 14 trạng thái kỳ vọng `complete` trong 24 ca đầu, khoảng 58%; 10% của 10/24 còn lại khoảng 4%. Phần cờ khoảng 3% là giả định chưa xác minh; mẫu dựng không đại diện lưu lượng thật. 65% là ước lượng từ các phần đã làm tròn, không phải tỷ lệ đo vận hành. |
| Mốc ngày 21, 45, 60, 70, 75, 90, 150 | Cộng tương ứng vào ngày 0 là 14/12/2026 được 04/01, 28/01, 12/02, 22/02, 27/02, 14/03, 13/05/2027; các ngày trong lộ trình khớp. Mốc là kế hoạch, không chứng minh đã thực hiện. |
| Slide Markdown: 84 triệu, 500 ca và ngày 75 | Khớp dự toán và điều kiện xét cổng ở hai tệp được dẫn. Kiểm tra này chưa đối chiếu hình ảnh PDF/HTML hoặc toàn bộ nội dung slide. |

**Kết luận riêng bản cá nhân:** trong tám nhóm đã kiểm chưa thấy sai số học trọng yếu. Đây là kiểm phạm vi hẹp của commit hiện thấy, không xác nhận trạng thái nộp tại thời điểm nộp, chưa kiểm toàn bộ bài hay nhận xét người chấm; do đó không ghi M4 toàn bài là 0.
