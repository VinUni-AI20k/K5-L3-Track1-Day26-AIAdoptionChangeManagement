# Đo thử hồi cứu Day 24 · Vũ Văn Chủ

**Ngày kiểm:** 12/12/2026 (UTC+7). Codex thực hiện theo yêu cầu của Chủ; kết quả cần Chủ và Anh kiểm lại, không phải xác nhận đã duyệt của hai người.

## Phạm vi và khả năng dùng kết quả

Dashboard xác định Day 24 là bài của Huy, với [nháp 2b2ab4f](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/tree/2b2ab4f68ae2c10ca0479422467602a33624a0f2/ngay-24) và [commit cuối main ecedf5b](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/tree/ecedf5b8d890943c1cc7d6a2bca128b270c119fd/ngay-24). Chủ xác nhận đã nộp repo [Day 24 của Chủ](https://github.com/chur04/K5-Track1-Day24-2A202603873-VuVanChu-AI-Product-Economics), nhưng chưa xác nhận commit tại thời điểm nộp. Đây là bài cá nhân khác, cũng làm đề SổSạch, nên không tráo hai bài vào cùng ca nhóm.

[Nhật ký ở nháp](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/blob/2b2ab4f68ae2c10ca0479422467602a33624a0f2/ngay-24/AI_SUPPORT_LOG.md) ghi Claude Code soạn nháp slide và người làm đọc lại; commit không chứng minh đã lưu đầu ra AI nguyên trạng. Commit cuối là bản cuối trên main, chưa có bằng chứng độc lập đây là đúng bản đã nộp và chưa có nhận xét người chấm. Vì vậy **M1 và M4 chính thức vẫn chưa đo**. Phần dưới là thử nghiệm hữu ích nhưng không thay thế ngẫu nhiên 20 nhận định từ toàn bộ nháp AI gốc, và không chứng minh số lỗi của bản nộp.

## Tập slide nháp và cách rút mẫu

Phạm vi cố định trước khi chấm là mọi mệnh đề có số hoặc luật ra quyết định trong [ba slide tại nháp 2b2ab4f](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/blob/2b2ab4f68ae2c10ca0479422467602a33624a0f2/ngay-24/slide-trinh-bay.md), theo thứ tự xuất hiện, gộp giá trị lặp lại. Đây là **toàn bộ tập theo quy tắc của slide**, không phải toàn bộ nhận định của workbook, phần A hay đầu ra AI thô. Mỗi định đề là một đơn vị; quyết định và điều kiện tách riêng để kiểm, các số của cùng bảng bằng chứng được tách từng ô. Các thành phần 254 + 250 + 200 cũng giữ riêng. Tập 40 ID:

| ID | Nhận định tại slide nháp |
|---|---|
| D24-01 | Đề xuất thử 6 tháng |
| D24-02 | Thử với 12 văn phòng |
| D24-03 | Phí cố định 1.990.000 đồng/tháng |
| D24-04 | Gồm 1.000 hoá đơn |
| D24-05 | Phí vượt 2.200 đồng/hoá đơn |
| D24-06 | NPV cơ sở 24 tháng +935,5 triệu |
| D24-07 | Kịch bản xấu hết tiền tháng 7 |
| D24-08 | Văn phòng nhỏ dùng 800 hoá đơn/tháng |
| D24-09 | Văn phòng nhỏ trả 24,9% lương |
| D24-10 | Lương nhân viên nhập liệu 8 triệu/tháng |
| D24-11 | Biên gộp bình quân 68,8% |
| D24-12 | Bán trực tiếp, không chia đối tác |
| D24-13 | Chỉ mở rộng sau 6 tháng theo điều kiện nêu trong slide |
| D24-14 | Doanh thu bình quân trên 3,71 triệu/văn phòng/tháng |
| D24-15 | Churn đo được không quá 3%/tháng |
| D24-16 | Chi phí mỗi hoá đơn 704 đồng |
| D24-17 | Gọi AI 254 đồng/hoá đơn |
| D24-18 | Người kiểm tra 250 đồng/hoá đơn |
| D24-19 | Hạ tầng, đánh giá và khác 200 đồng/hoá đơn |
| D24-20 | LTV/CAC cơ sở 10,1 |
| D24-21 | LTV/CAC xấu 2,6 |
| D24-22 | Hoàn vốn CAC cơ sở 3,3 tháng |
| D24-23 | Hoàn vốn CAC xấu 8,0 tháng |
| D24-24 | NPV xấu 24 tháng −5.001,5 triệu |
| D24-25 | Độ nhạy doanh thu bình quân giảm 20% |
| D24-26 | Khi đó NPV −1.965,1 triệu |
| D24-27 | Khi đó hết tiền tháng 8 |
| D24-28 | 64,9% doanh thu từ văn phòng lớn |
| D24-29 | Văn phòng lớn trả 8,59 triệu/tháng |
| D24-30 | Mức đó bằng 107,4% lương |
| D24-31 | Nhóm lớn bỏ đi: NPV −3.827,4 triệu |
| D24-32 | Hai văn phòng lớn huỷ gói là một điều kiện kích hoạt luật |
| D24-33 | Điều kiện kéo dài 2 tháng, tối thiểu 12 văn phòng |
| D24-34 | Giá sàn 2.113 đồng/hoá đơn |
| D24-35 | Ngưỡng cảnh báo biên gộp 62,3% |
| D24-36 | CAC tối đa 11,1 triệu |
| D24-37 | Chi phí cố định tối đa 245,4 triệu/tháng |
| D24-38 | Thu hẹp đội từ 6 xuống 4 người nếu giống kịch bản xấu |
| D24-39 | Tạm dừng bán trực tiếp từ tháng 4 nếu giống kịch bản xấu |
| D24-40 | Làm lại bậc giá trên 3.000 hoá đơn khi luật kích hoạt |

Rút không hoàn lại 20 ID có SHA-256 nhỏ nhất theo thứ tự từ điển của chuỗi UTF-8 `Day24-slide-20261212:D24-NN`, với NN từ `01` đến `40`; đây là seed cố định, quy tắc không phụ thuộc kết quả. Tái lập bằng Python: `sorted(range(1,41), key=lambda i: __import__('hashlib').sha256(f'Day24-slide-20261212:D24-{i:02}'.encode()).hexdigest())[:20]`. Mẫu theo thứ tự băm: **38, 03, 14, 18, 32, 37, 09, 34, 29, 25, 01, 13, 20, 04, 16, 24, 31, 11, 22, 23**.

## Kết quả 20 dòng được rút

Nguồn số là [workbook tại nháp](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/blob/2b2ab4f68ae2c10ca0479422467602a33624a0f2/ngay-24/CS9_Workshop.xlsx) và [giả định đề 1](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/blob/2b2ab4f68ae2c10ca0479422467602a33624a0f2/docs/02-ba-de-gia-dinh.md). Tên sheet được rút gọn thành S1–S5 theo tiền tố số. `Đạt` ở đây chỉ là phù hợp tính toán hoặc giả định của bài, không khẳng định số thực tế; `Không đạt` gồm thiếu căn cứ cho một luật cụ thể; `Chưa kiểm` là chưa đủ bằng chứng kiểm tính khả thi/ý định. Kiểm viên mỗi dòng: **Codex**, cần Chủ xác nhận và Anh chọn lại 10 dòng theo memo.

| ID | Đối chiếu và nguồn cụ thể | Kết quả / loại vấn đề |
|---|---|---|
| 38 | Đề 1 và S3 C11 ghi đội 6 người; nháp đề xuất xuống 4, chưa có kế hoạch nhân sự/chi phí của phương án 4 người. | Không đạt · thiếu căn cứ khả thi |
| 03 | Đề 1 và S2 B9: 1.990.000. | Đạt · giả định đề |
| 14 | S5 C72 là 3.713.925,59; 3,71 triệu là làm tròn, nhưng dùng làm ngưỡng cứng 3.710.000 cho phép mức dưới hoà vốn tính toán. | Không đạt · ngưỡng làm tròn thiếu chặt |
| 18 | S1 B14–B16: 20% × 1,5/60 × 50.000 = 250 đồng. | Đạt · tự tính theo giả định |
| 32 | Nháp đặt ngưỡng 2 văn phòng huỷ; S5 D68 mô hình hoá toàn bộ khách lớn bị thay bằng khách thường, không đưa ngưỡng 2 hay thời điểm huỷ. | Không đạt · thiếu căn cứ cho ngưỡng |
| 37 | S5 C76 = 245.357.465,30 đồng/tháng, làm tròn 245,4 triệu. | Đạt · theo mô hình |
| 09 | S2 B9/B26 = 1.990.000/8.000.000 = 24,875%, làm tròn 24,9%. | Đạt · tự tính theo giả định |
| 34 | S1 B26 = 2.113,1172 đồng; viết luật cấm dưới 2.113 cho phép đúng 2.113 thấp hơn sàn chưa làm tròn. Nếu bắt buộc đồng nguyên, cần ít nhất 2.114. | Không đạt · ngưỡng làm tròn thiếu chặt |
| 29 | S2 B9–B11, C16: 1.990.000 + (4.000 − 1.000) × 2.200 = 8.590.000. | Đạt · tự tính theo giả định |
| 25 | S5 B54 = 20%, C58 = 3.176.000 so với B58 = 3.970.000. | Đạt · độ nhạy giả định |
| 01 | Slide nêu phương án 6 tháng; đề và workbook không giải thích căn cứ chọn thời lượng. Commit cuối đổi 3 tháng. | Không đạt · thiếu căn cứ cho quyết định |
| 13 | Slide ghép thời điểm 6 tháng với điều kiện mở rộng; workbook S5 C72 chỉ là điểm hoà vốn NPV, chưa chứng minh chọn thời điểm 6 tháng. | Không đạt · thiếu căn cứ cho thời điểm |
| 20 | S4 C9/C10 = 91.010.152,53/9.000.000 = 10,1122, làm tròn 10,1. | Đạt · tự tính theo mô hình |
| 04 | Đề 1 và S2 B10 = 1.000 hoá đơn. | Đạt · giả định đề |
| 16 | S1 B21–B24: 254,3724 + 250 + 200 = 704,3724, làm tròn 704. | Đạt · tự tính theo giả định |
| 24 | S5 D44 = −5.001.500.911,97 đồng, làm tròn −5.001,5 triệu. Chỉ khớp số của mô hình, chưa tính lại độc lập toàn bộ 24 tháng. | Đạt · đối chiếu workbook |
| 31 | S5 D68 = −3.827,4456 triệu. **Phạm vi mô hình là khách lớn bỏ đi và được thay bằng khách thường**, không chứng minh mọi tình huống nhóm lớn bỏ đi. | Không đạt · thiếu điều kiện của kịch bản |
| 11 | S2 D17/E17: (3.970.000 − 1.239.695,424)/3.970.000 = 68,7734%, làm tròn 68,8%. | Đạt · tự tính theo giả định |
| 22 | S4 C10/C6 = 9.000.000/2.730.304,576 = 3,2963 tháng, làm tròn 3,3. | Đạt · tự tính theo mô hình |
| 23 | S4 D10/D6 = 13.500.000/1.688.365,4912 = 7,9959 tháng, làm tròn 8,0. | Đạt · tự tính theo mô hình |

Theo quy ước kiểm thử ở trên: **13 đạt / 20 đã kiểm, 7 không đạt**, trong đó các quyết định thiếu căn cứ không đồng nghĩa đã chứng minh quyết định đó sai; 20 dòng không đại diện toàn bộ bài. Ô công thức được đối chiếu giá trị lưu trong workbook; NPV và mô hình độ nhạy chưa được tính lại độc lập đầy đủ, cũng không có dữ liệu vận hành thực tế. Chỉ dùng tỷ lệ này cho tập slide đã định nghĩa, **không nhập M1 baseline toàn bài hoặc suy ra chất lượng AI thô**. Ngưỡng làm tròn cần nhóm thống nhất áp dụng mức chính xác hay mức làm tròn bảo thủ.

## Kiểm hồi cứu các số trọng yếu ở bản cuối main

Kiểm [slide cuối ecedf5b](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/blob/ecedf5b8d890943c1cc7d6a2bca128b270c119fd/ngay-24/slide-trinh-bay.md) và workbook cùng commit; phạm vi **hai ngưỡng định lượng dùng trực tiếp trong luật mở rộng/xử lý**, kiểm ngày 12/12/2026. S5 C72 = 3.713.925,59 đồng nhưng slide dùng 3,71 triệu, thấp hơn 3.925,59 đồng; S1 B26 = 2.113,1172 nhưng slide ghi cấm giá thấp hơn 2.113, nên giá 2.113 vẫn được phép dù dưới sàn. Có **2 sai lệch ngưỡng được phát hiện trong phạm vi này**, cần nhóm thống nhất mức trọng yếu, và có thể xử lý bằng ngưỡng chính xác hoặc làm tròn lên bảo thủ. Đây là chênh lệch so với ngưỡng mô hình, không khẳng định thiệt hại thực tế. Hai điểm thuộc hai ngưỡng khác nhau, mỗi điểm chỉ tính một lần dù xuất hiện ở nhiều chỗ.

**M4 chính thức: Chưa đo.** Không có bằng chứng bản trên main là bản đã nộp, chưa có nhận xét người chấm, chưa kiểm các số trọng yếu còn lại trong toàn bộ workbook và bản nộp. Không suy ra M4 = 0 hoặc M4 = 2 từ phép kiểm hẹp này. Phần đề xuất thời hạn thử đã đổi từ 6 sang 3 tháng và bỏ điều kiện hai khách lớn huỷ tại commit cuối; việc thay đổi đó không tự chứng minh phương án mới đã được kiểm tính khả thi.

**Rà thêm repo cá nhân Chủ, tách khỏi baseline của Huy:** [slide ở commit faf4a83](https://github.com/chur04/K5-Track1-Day24-2A202603873-VuVanChu-AI-Product-Economics/blob/faf4a8370d30af21f883f9e047e5749f8bb9e571/ngay-24/slide-trinh-bay.md) cũng dùng 3,71 triệu và 2.113 đồng làm ngưỡng; workbook cùng commit lưu lần lượt 3.713.925,59 và 2.113,1172. Đây là cùng hai vấn đề làm tròn trong bài cá nhân, không cộng vào đếm của Huy; chưa xác nhận commit này là bản tại thời điểm nộp hoặc mức trọng yếu, nên chưa gán M4 chính thức.

## Cần đối chiếu tiếp

1. Chủ cho biết không có đầu ra AI nguyên trạng. Nhóm cần quyết định có chấp nhận nháp commit đã qua người làm đại diện hay không; nếu có, ghi rõ thay đổi định nghĩa và giới hạn, lập danh sách đầy đủ nhận định của cả bài rồi rút lại 20 ID, không trộn với M1 AI thô.
2. Chủ kiểm lại toàn bộ số trọng yếu của bản nộp, ngày kiểm, ý kiến người chấm và thống nhất trọng yếu của hai sai lệch; nếu còn hạn, xử lý theo quy trình trong tracker.
3. Anh kiểm lại ngẫu nhiên 10 dòng theo memo, cập nhật tracker sau khi Chủ xác nhận. Không suy ra nhận xét người chấm từ việc chưa thấy báo lỗi.
