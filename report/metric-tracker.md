# Bảng theo dõi M1–M5 và phút rà

**Người giữ bảng:** Vũ Đức Anh · **Lập ngày:** 12/12/2026 · **Hạn bổ sung baseline M1/M4:** 19/12/2026. Định nghĩa và hành động xem [dashboard mục 7](dashboard-v2.md#7-khối-b--đo-lường-và-quyết-định).

## Baseline Day 23–25

> **Đã chốt M2 và M3, 12/12/2026:** M2 = 0/3 theo dấu vết; trao đổi trực tiếp mà Chủ nhớ ở Day 23 và Day 25 không xác định được nội dung, thời điểm nên không tính. M3 Day 23 = 15, gồm 2 điểm tự soi, 9 góp ý và 4 thay đổi bảng điểm; xem [biên bản rà](review-vuvanchu.md).

> **Rà M1/M4 ngày 12/12:** Codex đã rà thử 20 mục mỗi lab và một phần số trọng yếu; [tổng hợp và ba biên bản](baseline-m1-m4-vuvanchu.md). Chủ xác nhận không có bản AI nguyên trạng; mẫu thăm dò không đáp ứng toàn bộ định nghĩa M1, M4 chưa kiểm đủ và chưa xác định commit lúc nộp. Vì vậy bảng dưới chưa điền tỷ lệ M1 hay số M4 chính thức; Anh chưa kiểm chéo 10 dòng.

M2/M3 nhập lại từ dashboard mục 2/7; M5 đã đối chiếu trực tiếp `committer.date` của sáu commit gốc qua GitHub API ngày 12/12/2026. Không phải dữ liệu pilot mới hoặc kiểm chứng lại toàn bộ nội dung commit của Chủ/Vỹ. M2 = 0 theo bằng chứng rà trước mốc xong được dashboard mô tả; xác nhận của Vỹ về Day 25 đã được bổ sung trong [biên bản của Vỹ](review-dohongvy.md).

| Lab | M1 đạt / đã kiểm | M2 lab có dấu vết rà trước xong | M3 điểm sửa sau xong | M4 lỗi trọng yếu sau nộp | Nháp đủ phần (UTC+7) | Bản cuối (UTC+7) | M5 phút trôi qua | Phút rà thực | Nguồn |
|---|---|---:|---:|---|---|---|---:|---|---|
| Day 23 | Chưa đo | 0 | 15 | Chưa đo | 09/12/2026 11:08:36 | 09/12/2026 13:04:25 | 116 | Chưa đo | [Nháp ef741f1](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/ef741f1), [cuối 8b74895](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/8b74895) |
| Day 24 | Chưa đo | 0 | 2 | Chưa đo | 10/12/2026 10:00:27 | 10/12/2026 11:17:10 | 77 | Chưa đo | [Nháp 2b2ab4f](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/commit/2b2ab4f), [cuối ecedf5b](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/commit/ecedf5b) |
| Day 25 | Chưa đo | 0 | 0 | Chưa đo | 11/12/2026 18:24:36 | 11/12/2026 18:51:17 | 27 | Chưa đo | [Nháp b99d838](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/b99d838), [cuối 1e1d87a](https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management/commit/1e1d87a) |

Tổng hợp: **M1 Chưa đo; M2 = 0/3 = 0%; M3 = 15–2–0, tổng 17, trung vị 2; M4 Chưa đo; M5 = 116–77–27 phút, trung vị hiển thị 77 phút.** M5 chưa làm tròn là 115,8167; 76,7167; 26,6833 phút; trung vị chính xác 76,7167 phút. Số 116–77–23 ở lượt đầu đã được hiệu chỉnh; cả ba lab đều lấy commit cuối trên nhánh chính (Day 23 là `8b74895`, Day 25 là `1e1d87a`). Phút rà thực Chưa đo, không suy từ M5. Không cộng Lab 26 vào baseline ba lab này.

## Cách điền kỳ thử

Mỗi lab mới dùng một dòng theo bảng dưới; không tạo số liệu giả để điền trước. Chưa có lab nào chạy luồng mới tại ngày lập bảng.

| Lab / kỳ đo | Nháp gốc, bản nộp, mốc xong | M1 đạt / số kiểm, link dòng nguồn | M2 người duyệt, commit, giờ duyệt / giờ xong | M3 ID vấn đề sau xong, số điểm | M4 số lỗi, phạm vi và ngày kiểm sau nộp | M5 hai mốc commit, số phút | Phút rà thực, người rà | Hành động, owner, hạn, kết quả kiểm lại |
|---|---|---|---|---|---|---|---|---|

- **M1:** Chủ lưu nháp gốc và danh sách toàn bộ nhận định, rút ngẫu nhiên 20 nhận định/lab (ít hơn thì lấy hết), lưu ID đã chọn để tái kiểm. Mỗi dòng ghi nội dung, nguồn/giả định, đạt hay không, loại lỗi và người kiểm. Anh kiểm lại ngẫu nhiên 10 dòng baseline theo memo. Gộp bằng tổng đạt / tổng kiểm; không có mẫu thì Chưa đo.
- **M2:** Vỹ xác nhận dấu vết người không soạn duyệt đúng commit cuối trước mốc xong. Lab thiếu dấu vết ghi 0 theo quy ước; kỳ không có lab ghi Không có dữ liệu. Tự rà của người soạn hoặc đầu ra AI không phải lượt duyệt độc lập.
- **M3:** Anh ghi ID vấn đề, link góp ý/commit, lý do tính là nội dung và thời điểm so với mốc xong. Một vấn đề sửa nhiều tệp chỉ đếm một; lỗi trước mốc xong ghi riêng. Kiểm điều kiện ≤2 ở từng lab, không dùng trung vị để che lab vượt ngưỡng.
- **M4:** Chủ lưu link bản nộp, ngày kiểm, số nhận định/số trọng yếu đã kiểm và nhận xét người chấm. Đợt mới kiểm trong 48 giờ sau nộp; lab cũ ghi kiểm hồi cứu. Chỉ ghi 0 khi đã kiểm và nêu rõ phạm vi, không tuyên bố toàn bài không lỗi từ một mẫu nhỏ. Ghi sổ lỗi trong 24 giờ từ phát hiện.
- **M5:** Anh dùng `committer.date`, lấy chênh lệch nháp đủ phần đầu tiên → bản cuối đến giây rồi chia 60, hiển thị UTC+7. Sắp các giá trị chưa làm tròn để lấy trung vị, số phần tử chẵn lấy trung bình hai số giữa. So ngưỡng 120 phút bằng giá trị chưa làm tròn; chỉ làm tròn phút khi hiển thị. Giữ từng lab để tìm chậm trễ, không bỏ commit hoàn thiện hồ sơ chỉ vì không đổi nội dung chính.
- **Phút rà:** người rà ghi từng phiên bắt đầu/kết thúc, trừ giờ nghỉ và chờ. Tổng phút người của các phiên là công sức rà; hai người cùng rà 30 phút là 60 phút người. Không cộng thời gian chờ phản hồi vào công sức.
- **Tổng hợp kỳ:** Anh tính M1 theo mẫu gộp; M2 theo số lab; M3/M4 giữ từng lab; M5 dùng trung vị. Chỉ xét Tiếp tục khi cả năm đạt và đủ ít nhất ba lab; nhánh Dừng một phần còn cần ít nhất 60 nhận định theo mục 9. Dữ liệu thiếu không coi là đạt.

## Ai xử lý khi vượt ngưỡng

| Chỉ số | Ngưỡng | Owner và hành động |
|---|---|---|
| M1 | <90%; <80% trên ≥60 nhận định tại mốc xét | Chủ phân loại, chuyển loại lỗi chính về người làm; đủ điều kiện thì dừng giao số liệu cho AI |
| M2 | <100% | Vỹ kiểm dấu vết; Huy chặn gộp, rà bù nếu đã lỡ gộp |
| M3 | >2 ở bất kỳ lab | Anh truy lỗi về W2, bổ sung checklist ở lab kế tiếp |
| M4 | ≥1 | Chủ sửa/ghi sổ lỗi, báo người chấm nếu còn hạn, ngừng giao loại số đó cho AI; Huy xét Dừng theo mục 9 |
| M5 | Trung vị >120 phút | Anh chia nháp nhỏ, ưu tiên số trọng yếu; vẫn hoàn tất toàn bộ kiểm trọng yếu và các góp ý Chặn |
