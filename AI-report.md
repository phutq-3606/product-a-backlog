# Ghi chép dùng AI ở LAB-5

Bài này do một trợ lý AI (Claude) làm phần lớn theo yêu cầu của học viên. File này ghi lại AI đã làm gì, phần nào đã được kiểm bằng máy, và phần nào **chưa có người kiểm**.

## 1. Skill và prompt cho từng việc

| Việc | Công cụ / skill | Cách làm |
|---|---|---|
| Chia task | Trợ lý AI, không dùng skill riêng | Yêu cầu: đọc bộ thiết kế LAB-4 (spec, detail design, danh sách G-xx, Δ-xx, câu hỏi còn mở) và chia thành epic, issue, sub-issue; mỗi issue là khoảng cách giữa prototype và thiết kế đích; tách riêng 完納奨励金 theo từng biến của quy tắc. Backlog được viết thành dữ liệu có cấu trúc (tiêu đề, bối cảnh, phạm vi, định nghĩa xong, phụ thuộc, tham chiếu), rồi một script tạo issue từ dữ liệu đó |
| Đưa lên GitHub | `gh` CLI và GraphQL API | Script tạo nhãn, 92 issue theo thứ tự phụ thuộc, nối sub-issue, thêm vào Project và đặt các trường. Script chạy lại được mà không tạo trùng |
| Chấm SWP | Skill chấm SWP `estimate-swp` | Skill đọc issue từ Project, chọn 76 issue lá và 16 issue cha, chia thành 5 lô. Mỗi lô do một agent con độc lập chấm: agent chỉ được đọc bảng tiêu chí của skill và lô issue của mình, chấm Scope và Complexity riêng, không thấy điểm của lô khác. Kết quả được skill kiểm định dạng, tra SWP từ bảng, chọn 5 issue đại diện và sinh báo cáo HTML |
| Ghi SWP lên Project | Agent, qua GraphQL API | Agent đọc điểm từ dữ liệu nhúng trong báo cáo HTML (không đọc từ ghi chép trung gian), rồi ghi vào trường "Point (SWP)" của từng issue lá bằng `updateProjectV2ItemFieldValue`. Epic và issue cha không được ghi điểm |
| Quy ra giờ | Trợ lý AI | Một hệ số cho mọi issue: SWP × 3.5. Ghi vào trường "Giờ ước lượng" cùng lượt với SWP |
| Báo cáo tiến độ | Trợ lý AI | Yêu cầu: giả lập một sprint 2 tuần với đội 5 người, có việc trễ và việc bị khách chặn, rồi viết báo cáo gửi được cho khách. Trạng thái và Iteration được đặt trên Project trước; các bảng trong báo cáo được sinh từ cùng dữ liệu đó. Bản nháp đầu đóng cả hai issue mà sản phẩm của chúng mâu thuẫn với tài liệu khác; đã mở lại (xem mục 2) |

Các file Markdown ở gốc repo được sinh bằng script từ dữ liệu backlog, số issue thật trên GitHub và dữ liệu trong báo cáo HTML, để số trong tài liệu khớp với Project.

## 2. Kiểm kết quả của AI

**Đã kiểm bằng máy.**

- Dữ liệu backlog: mọi issue có cha tồn tại, phụ thuộc trỏ tới issue có thật, không có vòng phụ thuộc.
- Kết quả của 5 agent chấm: đủ 76 issue, không thừa không thiếu; Scope và Complexity nằm trong thang cho phép; SWP khớp bảng tra. Skill kiểm lại lần nữa trước khi sinh báo cáo.
- Tổng SWP trong tài liệu (367) bằng tổng trong báo cáo HTML và bằng tổng các epic.
- Nội dung công khai được quét tìm thông tin cá nhân, khóa bí mật và tên tổ chức trước khi mở công khai.

**Con người kiểm ở bước nào.**

- Học viên quyết định mở công khai repo và Project, với điều kiện bỏ hết thông tin nhạy cảm.
- Học viên kiểm 5 issue đại diện do skill chọn, từng issue một, và sửa 2 trong 5 (#14 lên 2 điểm, #25 lên 12 điểm). Lần sinh báo cáo đầu tiên ở chế độ bỏ qua (364 SWP) đã được thay bằng bản đã hiệu chỉnh (367 SWP). 71 issue còn lại vẫn là điểm của AI.
- Chưa có người đọc duyệt backlog, [PREMISE.md](PREMISE.md) và báo cáo tiến độ. Phần tự review của học viên: ✍ _(học viên điền)_

**Vấn đề phát hiện và cách xử lý.**

| Vấn đề | Phát hiện thế nào | Xử lý |
|---|---|---|
| GitHub tự thêm sub-issue vào Project khi cha đã ở trong Project, nên lệnh thêm hàng loạt báo trùng và dừng giữa chừng | Lệnh trả lỗi "Content already exists" | Đổi script: đọc danh sách thật trên Project rồi chỉ thêm phần thiếu |
| Bản nháp đầu gộp cả kiểm thử vào issue viết hàm | Khi viết định nghĩa xong, thấy người viết hàm tự kiểm bài mình | Tách 7 issue kiểm thử riêng (PREMISE C-05) |
| Skill yêu cầu worker không có công cụ; môi trường chạy không tạo được loại đó | Đọc quy định của skill trước khi chạy | Dùng agent thường, giới hạn bằng chỉ dẫn; ghi sai khác này vào phần lưu ý của báo cáo HTML |
| Skill mặc định kiểm ước lượng đã có trên hệ thống đo KPI; lần chạy này không kết nối hệ thống đó | Đọc quy định của skill | Chạy ở chế độ "không kiểm được", ghi vào phần lưu ý của báo cáo |
| #83 bị chấm với độ tin cậy thấp | Skill tự đánh dấu và chọn làm issue đại diện | Học viên xem và giữ 6 điểm; giả định H-05 vẫn còn |
| Kịch bản sprint đầu tiên đóng #18 và #40, trong khi PREMISE và bảng chia việc vẫn coi hai câu hỏi đó còn mở | Rà chéo giữa kịch bản và tài liệu trước khi mở công khai | Mở lại hai issue, chuyển sang Sprint 2, sinh lại báo cáo tiến độ |
| Ngày đóng issue trên GitHub là ngày thật (2026-12-29), không phải ngày giả lập | Biết trước khi làm: GitHub không cho lùi ngày đóng | Burndown là bảng trong [progress-report.md](progress-report.md), ghi rõ là giả lập; biểu đồ tự động của GitHub không dùng được cho sprint này |

**Kiểm tra truy cập công khai.** Ngày 2026-12-29, sau khi mở công khai, repo, trang Project và file báo cáo HTML được tải thử bằng yêu cầu không kèm đăng nhập. Kết quả ghi ở cuối file này. Bước mở bằng cửa sổ ẩn danh trên máy học viên do học viên làm.

## 3. Điểm đặc biệt, chỗ được và chỗ chưa được

**Chỗ hiệu quả.**

- Giữ backlog ở dạng dữ liệu rồi sinh issue và tài liệu từ cùng một nguồn. Số issue, điểm và tổng trong tài liệu không lệch với Project, và sửa một chỗ thì chạy lại được.
- Chấm theo lô bằng agent độc lập: agent chấm không biết kế hoạch sprint hay tổng điểm mong muốn, nên điểm không bị kéo theo.
- Danh sách 24 chỗ prototype khác thiết kế của LAB-4 làm khung chia việc rất tốt: mỗi issue dẫn được tới một mã cụ thể.

**Chỗ chưa tốt.**

- Người mới kiểm 5 trên 76 issue. Hai điểm sửa không lan sang issue nào khác vì không issue nào cùng nhóm đặc điểm, nên việc kiểm 5 issue gần như không nói gì về 71 issue còn lại. 5 agent cũng có thể chấm lệch tay nhau giữa các lô.
- Hệ số 3.5 giờ trên SWP là giả định. Tổng giờ chỉ đáng tin sau khi có một sprint thật.
- Sprint giả lập do chính AI viết kịch bản, nên các rủi ro trong báo cáo là rủi ro AI nghĩ ra, không phải rủi ro đội thật gặp.
- AI chia việc từ thiết kế do chính nó viết ở LAB-4. Chỗ hở mà cả hai bước cùng không thấy thì vẫn còn đó; cần một người đọc độc lập.

**Số giờ thật của học viên cho bài này:** ✍ _(học viên điền)_

## Kết quả kiểm tra truy cập công khai

Kiểm ngày 2026-12-29, ngay sau khi mở công khai, không kèm thông tin đăng nhập:

| Đích | Cách thử | Kết quả |
|---|---|---|
| Trang repo | Yêu cầu HTTP không đăng nhập | 200 |
| Một trang issue (#10) | Yêu cầu HTTP không đăng nhập | 200 |
| Trang GitHub Project | Yêu cầu HTTP không đăng nhập, và mở bằng một trình duyệt chưa đăng nhập GitHub | 200; trình duyệt hiện đủ 12 epic cùng tiến độ sub-issue |
| File `swp-report/report.html` (bản raw) | Yêu cầu HTTP không đăng nhập | 200, đúng kích thước file trong repo |
| Clone repo | `git clone` với credential helper bị tắt | Thành công, đủ 6 file Markdown và thư mục `swp-report` |

**Chưa làm.**

- Project hiện chỉ có một view dạng bảng. View dạng board (cột theo Status) phải tạo bằng giao diện web của GitHub: mở Project, bấm "New view", chọn "Board". Bước này cần tài khoản của học viên.
- Học viên chưa mở lại bằng cửa sổ ẩn danh của chính mình.
