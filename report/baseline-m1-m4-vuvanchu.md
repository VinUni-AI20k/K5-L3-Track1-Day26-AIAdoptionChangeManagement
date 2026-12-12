# Kiểm hồi cứu M1 và M4 · Day 23–25

**Ngày kiểm:** 12/12/2026 · Codex thực hiện theo yêu cầu của Vũ Văn Chủ; Chủ và Vũ Đức Anh cần xem và kiểm chéo. Đây chưa phải xác nhận của Anh và chưa phải kết quả pilot luồng mới.

Chủ xác nhận ba link đã nộp: [Day 23 cá nhân](https://github.com/chur04/K5-Track1-Day23-2A202603873-VuVanChu-AI-Product-Roadmap), [Day 24 cá nhân](https://github.com/chur04/K5-Track1-Day24-2A202603873-VuVanChu-AI-Product-Economics), [Day 25 nhóm](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management). Chưa xác định được commit chính xác tại lúc nộp. Dashboard định nghĩa baseline nhóm Day 23–24 theo repo Huy; các repo cá nhân được giữ riêng, không tự thay vào mẫu nhóm.

## Phần đã rà

| Lab | 20 mục thăm dò | Kiểm số bản cuối, giới hạn | Chi tiết |
|---|---|---|---|
| Day 23 | 20 dòng rút từ 90 dòng có số; không phải toàn bộ nhận định, có dòng gộp nhiều ý | Tính lại tám nhóm số ở bản nhóm và kiểm riêng tám nhóm ở commit cá nhân hiện thấy; chưa thấy sai số học trọng yếu trong các phạm vi đó, chưa kết luận cả bài | [Biên bản Day 23](baseline-day23-vuvanchu.md) |
| Day 24 | 20 nhận định rút từ 40 nhận định có số/luật trong slide; theo quy ước kiểm thử 13 đạt, 7 không đạt hoặc thiếu căn cứ | Hai ngưỡng làm tròn có thể thấp hơn giá trị mô hình: cần nhóm xác định cách làm tròn và mức trọng yếu; không khẳng định thiệt hại thực tế | [Biên bản Day 24](baseline-day24-vuvanchu.md) |
| Day 25 | 20 đoạn rút từ 56 đoạn của bốn bài nhóm; 8 đạt, 1 không đạt, 11 chưa kiểm theo phạm vi thăm dò | Bốn bộ điểm Team Health tính và chép khớp; chưa đại diện mọi số trọng yếu của bài | [Biên bản Day 25](baseline-day25-vuvanchu.md) |

Mỗi biên bản ghi khung mẫu, quy tắc rút cố định, danh sách ID, nguồn và giới hạn. Ba tập mẫu có đơn vị và phạm vi khác nhau, **không cộng thành tỷ lệ 60 nhận định đạt**. Nhận định chưa có nguồn trong phép đo M1 hợp lệ phải được tính là không đạt theo dashboard; các bảng thăm dò ghi riêng trường hợp chưa kiểm để người rà phân biệt với kết luận đã chứng minh sai.

## Trạng thái chỉ số và việc còn lại

- **M1 chính thức: Chưa đo.** Chủ cho biết không có bản AI nguyên trạng. Các commit nháp có thể đã qua người kiểm, còn ba tập thăm dò chưa tạo khung toàn bộ nhận định nguyên tử; do đó không thể dùng chúng làm tỷ lệ của đầu ra AI thô. Nhóm có thể thống nhất dùng nháp commit như chỉ số thay thế, nhưng phải đổi mô tả, lập lại khung và mẫu, và không so nó như cùng phép đo AI thô ở các kỳ sau.
- **M4 chính thức: Chưa chốt.** Đã kiểm một số phép tính nhưng chưa rà hết số trọng yếu, chưa biết chính xác commit khi nộp và chưa có nhận xét người chấm. Không có báo lỗi không chứng minh M4 = 0. Riêng hai ngưỡng Day 24 là sai lệch so với giá trị mô hình, cần xác định mức trọng yếu và điều kiện áp dụng trước khi tính là lỗi M4.
- **Anh kiểm chéo:** chưa có bằng chứng Anh đã chọn và kiểm 10 dòng. Khi nhóm chốt tập đo, Anh rút 10 dòng độc lập, ghi kết quả đối chiếu và xử lý bất đồng.
- **Quyết định:** vẫn là **SỬA** theo memo; M1/M4 thiếu dữ liệu không được coi là đạt. Không chuyển ngưỡng dừng dựa trên mẫu thăm dò này.

Ở Day 23, 83.960.000 đồng là phép cộng theo đầu vào 4,4 triệu đã làm tròn trong hướng dẫn; dùng 270 đồng × 180 yêu cầu × 90 ngày cho hạ tầng và mô hình thì tổng là 83.934.000 đồng. Cả hai xấp xỉ 84 triệu và cùng dựa trên giả định của bài.
