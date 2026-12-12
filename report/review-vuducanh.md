# Kết quả rà của Vũ Đức Anh · Workflow và đo lường

> **Cập nhật M3, 12/12/2026:** M3 hiện hành là **15–2–0**, tổng 17; số 11–2–0 và tổng 13 bên dưới là số lúc rà. M2 vẫn là 0/3.

> **Đính chính M5, 12/12/2026:** Day 23 còn commit cuối `8b74895` lúc 13:04:25, nên M5 là 116 phút (6.949 giây), không phải 115. Baseline hiện hành là **116–77–27 phút**, trung vị vẫn **77 phút**. Nội dung bên dưới giữ nguyên như lúc rà.

**Ngày:** 12/12/2026 · **Phạm vi:** dashboard mục 6–7, việc được giao ở memo mục 5. Codex hỗ trợ rà và tính toán; không ghi nhận đây là pilot hoặc người thật đã duyệt độc lập. Các sửa đổi nằm trên `huy/ra-cheo-lab26`.

**Cập nhật sau khi lấy phần của Vỹ:** MSSV của Anh là **2A202603714**, đã đối chiếu với README bài Lab 12 của chính Anh; bảng thành viên và cả bốn tiêu đề cá nhân đã đủ định dạng `HoVaTen-MSSV`. Phần kiểm phép tính 116–77–23 bên dưới là lượt rà ban đầu theo hướng dẫn. Baseline M5 hiện hành đã kiểm trực tiếp sáu commit gốc và hiệu chỉnh thành **115–77–27 phút**, xem phần bổ sung cuối tệp.

## Chạy W1–W3 trên giấy

Dùng chính tài liệu Lab 26 đang được rà làm đầu vào. Đây là mô phỏng cách áp dụng luồng mới lên bài có thật; lịch sử bản nháp đã vào `main` trước khi rà vẫn giữ nguyên, không đổi M2 của ca cũ thành đạt.

| Bước | Người giao → người nhận trong mô phỏng | Đầu ra và điều kiện chuyển |
|---|---|---|
| W1 | Huy soạn nháp → Anh nhận phần workflow/đo lường | Nhánh riêng, pull request, ba ý chính và bảng căn cứ. Huy phải ghi tên người dự phòng không soạn phần được rà; chưa ghi tên thì chưa bàn giao B1 |
| W2 | Anh → Huy khi có góp ý; Huy → Anh sau commit sửa | Kiểm lại công thức, mẫu số và các nhánh B1–B3. Ví dụ phát hiện B2 chưa nói ai rà bản sửa thì ghi `Chặn`; người soạn không tự đóng góp ý |
| W3 | Anh duyệt phần được giao → Huy nhận bản chốt | Trong pilot thật, chỉ người thật không soạn phần đó mới duyệt; phải kiểm lại commit cuối, hết `Chặn` mới gộp. AI hỗ trợ lượt này không thay chữ ký duyệt của Anh |

Luồng cũ thiếu tên người dự phòng và thiếu vòng W1 → W2 sau sửa. Đã bổ sung ở dashboard; việc chốt tên người dự phòng cụ thể của từng phần vẫn do Huy ghi trong pull request khi chạy thật.

## Hạn bàn giao

Giữ tạm 60 phút phản hồi và 45 phút sửa, thêm 30 phút rà lại; cần pilot để xác nhận sức làm thực tế. Gọi hạn nộp là D, bàn giao B1 muộn nhất D−240 phút. Ca có chuyển người dự phòng đi qua 60 + 30 + 45 + 30 + 15 = **180 phút**, vừa tới B3 ở D−60 phút. Một vòng sửa thêm sẽ vượt cửa sổ này, nên phải giao sớm hơn hoặc dùng bản đã duyệt gần nhất.

Đây là ngân sách thời gian chờ, không phải số phút lao động. Ngay cả ca không chuyển người cũng có trần 60 + 45 + 30 = **135 phút**, lớn hơn target M5 = 120 phút; không thể hứa đạt M5 chỉ vì đáp ứng hạn B1/B2. Có thể rà từng phần sớm và song song, nhưng hiệu quả phải đo ở pilot.

## Kiểm từng chỉ số

| Chỉ số | Đo được bằng gì, đánh giá ngưỡng | Xấu thì ai làm gì? |
|---|---|---|
| M1 | Lưu nháp AI gốc, rút 20 nhận định/lab, kiểm với nguồn; nhận định thiếu nguồn tính không đạt. Giữ ≥90% như mục tiêu đề xuất, chưa có baseline để chứng minh phù hợp. Gộp theo số dòng, tối thiểu 60 nhận định cho nhánh <80% | Chủ phân loại lỗi và chuyển loại lỗi chính về người làm; đủ mẫu và <80% thì áp dụng mục 9. Thiếu mẫu thì giữ Sửa và đo thêm |
| M2 | Lưu người duyệt, commit, thời điểm duyệt và mốc đủ phần lần đầu trên `main`. Giữ 100% vì là điều kiện bắt buộc của A1; 0/3 cũ chỉ nói chưa có dấu vết trong dữ liệu đang dùng | Vỹ kiểm dấu vết; Huy không gộp khi chưa duyệt. Nếu đã lỡ gộp thì rà bù trước nộp, không đổi lịch sử M2 |
| M3 | Đếm ID vấn đề thay đổi số/ngưỡng/phạm vi/luật sau mốc xong, không đếm lại khi sửa nhiều tệp. Giữ ≤2 ở từng lab; đây là target thử, không phải mức lỗi được phép bỏ qua | Anh truy góp ý về W2 và thêm checklist; chỉ diễn giải chất lượng khi M2 đạt. Lỗi trọng yếu vẫn xử lý qua M4 |
| M4 | Kiểm bản nộp trong 48 giờ và nhận xét người chấm, lưu phạm vi kiểm. Baseline lab cũ kiểm hồi cứu; chưa kiểm thì Chưa đo. Giữ 0 vì sai số làm đổi kết luận không được chấp nhận | Chủ sửa/ghi sổ lỗi, báo người chấm nếu còn hạn, ngừng giao loại số đó cho AI; Huy áp dụng điều kiện Dừng tại mục 9 nếu khớp |
| M5 | Lấy chênh lệch commit nháp đủ phần → bản cuối, cùng UTC+7; tính trung vị cả kỳ, lưu riêng phút rà thực. Giữ ≤120 phút để thử, chưa suy ra từ SLA | Anh tổng hợp; chia nháp nhỏ, ưu tiên rà kết luận và số trọng yếu nhưng vẫn kiểm đủ số trọng yếu, đóng mọi Chặn |

Tính lại: sắp **116, 77, 23 → 23, 77, 116**; giá trị giữa là **77 phút**, khớp dashboard. M3 có tổng **11 + 2 + 0 = 13**, trung vị **2**; M2 nhập lại **(0 + 0 + 0)/3 = 0/3** theo baseline hiện có. Đây là kiểm phép tính trên số của dashboard, không thay phần kiểm chứng commit gốc của Chủ/Vỹ.

Kiểm biên M1 trên 60 nhận định: 54/60 = 90% đạt target; 48/60 = 80% thuộc Sửa; 47/60 ≈ 78,33% thuộc Dừng một phần ở mốc xét theo mục 9. Với 19/20 = 95% nhưng chỉ một lab, chưa đủ mẫu để Tiếp tục thử. Nếu chưa đo M4 thì không coi là đã đạt cả năm chỉ số.

## Góp ý cần lưu ở Conversation của pull request

- **Chặn: Dashboard mục 6, B2.** Câu cũ: “Người rà → người phụ trách”, hạn “45 phút”. Chưa có người nhận bản sửa hoặc hạn kiểm lại. Đã sửa thành vòng người rà → người soạn → chính người rà, thêm tối đa 30 phút rà lại và link commit sửa.
- **Chặn: Dashboard mục 6, B3.** Câu cũ: “Nộp bản đã duyệt gần nhất, phần chưa duyệt ghi rõ ‘chưa rà chéo’”. Có thể hiểu là vẫn nộp phần chưa duyệt. Đã làm rõ loại phần chưa duyệt khỏi bản nộp, chỉ dùng bản đã duyệt và chuyển ngoại lệ cho nhóm trưởng.
- **Nên sửa: Dashboard mục 6, B1.** Câu cũ: “Chuyển sang thành viên thứ ba, thêm 30 phút”. Đã yêu cầu ghi tên người dự phòng không soạn phần đó và bắt đầu bàn giao ít nhất 4 giờ trước hạn nộp.
- **Chặn: Dashboard mục 7, M1.** Câu cũ: “< 80%: dừng giao số liệu cho AI”. Thiếu điều kiện ít nhất 60 nhận định của mục 9. Đã bổ sung điều kiện mẫu và lấy mẫu từ nháp gốc để không bỏ sót nhận định thiếu căn cứ.
- **Nên sửa: Dashboard mục 7, M5.** Câu cũ: “> 120 phút”. Đã ghi rõ so trung vị, đồng thời tách phút rà thật khỏi thời gian giữa hai commit trong bảng theo dõi.

Các lỗi tài liệu trên đã được sửa trong cùng đợt rà. Trạng thái sẵn sàng để người thật kiểm lại; chưa ghi nhận đã nhận đủ duyệt của nhóm hoặc đã bật bảo vệ nhánh.

## Tự kiểm để giải thích bài

1. A1 là thiếu cổng bàn giao, A2 là thiếu kiểm độc lập: cả hai là cơ chế làm nháp sai được coi là xong, không chỉ mô tả lỗi xuất hiện muộn.
2. Day 25 có M3 = 0 nhưng không có dấu vết rà trước mốc xong; ít lỗi được tìm thấy chưa chứng minh ít lỗi thực tế.
3. Dừng ngay khi có nội dung bịa trình bày như thật, lộ dữ liệu cá nhân hoặc M4 ≥1 ở hai lab cùng kỳ; M1 <80% trên ít nhất 60 nhận định dẫn tới Dừng một phần theo mục 9.
4. Nhanh hơn mà M3 xấu hoặc M4 có lỗi thì Sửa/Dừng theo mức rủi ro, không đổi chất lượng lấy tốc độ.

## Bổ sung: kiểm M5 từ commit gốc sau cập nhật của Vỹ

Dùng GitHub API đọc `committer.date` của từng cặp commit; chuyển UTC sang UTC+7, lấy chênh lệch đến giây rồi đổi ra phút. Giữ số chưa làm tròn để tính trung vị và so ngưỡng, chỉ làm tròn khi hiển thị.

| Lab | Commit nháp → cuối | Mốc nháp → cuối (UTC+7) | Chênh lệch chính xác | Phút hiển thị |
|---|---|---|---|---:|
| Day 23 | `ef741f1` → `9a5fab5` | 09/12/2026 11:08:36 → 13:03:48 | 6.912 giây = 115,20 phút | 115 |
| Day 24 | `2b2ab4f` → `ecedf5b` | 10/12/2026 10:00:27 → 11:17:10 | 4.603 giây = 76,7167 phút | 77 |
| Day 25 | `b99d838` → `1e1d87a` | 11/12/2026 18:24:36 → 18:51:17 | 1.601 giây = 26,6833 phút | 27 |

Day 23 sửa 116 thành 115 vì mốc gốc kết thúc lúc 13:03:48. Day 25 dùng commit cuối `1e1d87a` mà Vỹ phát hiện, thay `6b46cdd` khi vừa tích checklist; thay đổi câu chữ hồ sơ vẫn nằm trong thời gian hoàn thiện bản cuối. Trung vị mới là 76,7167 phút, hiển thị **77 phút**, nên không đổi target hoặc quyết định **SỬA**. Link sáu commit được giữ ở [bảng theo dõi](metric-tracker.md).

Đã đồng bộ bảng bằng chứng và baseline ở dashboard, cách đọc M5, memo, bảng theo dõi và mô tả phần việc của Anh trong TEAM. Các số của lượt rà đầu được giữ lại trong biên bản để thấy lý do hiệu chỉnh. Phần cá nhân/kết quả rà của Chủ vẫn cần chính Chủ xác nhận; baseline M1/M4 có kế hoạch đo trước 19/12 nên tiếp tục ghi Chưa đo.
