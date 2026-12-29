# Product A — Backlog và báo cáo tiến độ (LAB-5)

- **Tên dự án:** Hệ thống hỗ trợ vận hành chợ bán buôn thủy sản (Product A, khách hàng hư cấu)
- **Mã học viên:** phutq-3606 (tên tài khoản GitHub của học viên)
- **Đề:** Product A — sàn đấu giá thủy sản

Toàn bộ nội dung ở đây là bài thực hành. Khách hàng, số liệu, người phụ trách và sprint đều là giả lập. Repo chỉ chứa nội dung tự viết: tài liệu khách chỉ được nhắc bằng mã tham chiếu, không chép lại.

## Tổng quan

- **Backlog chia từ bản thiết kế nào:** bộ thiết kế LAB-4 hoàn thành ngày 2026-12-28 (13 màn hình có spec, 7 detail design, 10 ADR, 18 thay đổi database Δ-01 đến Δ-18, 24 chỗ prototype khác thiết kế G-01 đến G-24). Ngày nộp LAB-4: ✍ _(học viên điền)_
- **PREMISE.md:** có thay đổi so với LAB-4, xem [PREMISE.md](PREMISE.md). Bộ spec LAB-4 không được nộp lại ở repo này.
- **Quy mô:** 12 epic, 76 issue được ước lượng (trong đó 12 là sub-issue của 4 issue cha), tổng 367 SWP, khoảng 1284.5 giờ.
- **Sprint giả lập đã chạy:** Sprint 1, từ 2026-12-14 đến 2026-12-27. Kế hoạch 61 SWP, xong 39 SWP. Sprint 2 (2026-12-28 đến 2027-01-10) mới lập kế hoạch.

## Link

| Nội dung | Link |
|---|---|
| Repo | https://github.com/phutq-3606/product-a-backlog |
| GitHub Project | https://github.com/users/phutq-3606/projects/1 |
| Báo cáo HTML của skill chấm SWP | [swp-report/report.html](swp-report/report.html) |

Kiểm tra truy cập: xem mục "Kiểm tra truy cập công khai" trong [AI-report.md](AI-report.md). Học viên mở lại hai link bằng cửa sổ ẩn danh trước khi nộp: ✍ _(học viên điền)_

## Cấu trúc repo

| File / thư mục | Nội dung |
|---|---|
| [README.md](README.md) | File này: tổng quan, link, bảng spec → epic |
| [PREMISE.md](PREMISE.md) | Thay đổi thiết kế, giả định và quyết định so với LAB-4 |
| [task-breakdown.md](task-breakdown.md) | Nguyên tắc chia, bảng spec → epic → issue, phần tách riêng cho 完納奨励金, chỗ hở của spec |
| [estimate.md](estimate.md) | Điểm SWP của skill, cách quy ra giờ, tổng theo epic, so với LAB-1 |
| [progress-report.md](progress-report.md) | Báo cáo tiến độ Sprint 1 giả lập: trạng thái, burndown, rủi ro |
| [AI-report.md](AI-report.md) | Cách dùng AI, cách kiểm, điểm được và chưa được |
| [swp-report/](swp-report/) | Báo cáo HTML do skill chấm SWP sinh ra, không sửa tay |
| [.gitignore](.gitignore) | Bỏ thư mục làm việc của công cụ và file log |

Không có thư mục `skills/`: bài này không viết hay chỉnh skill nào.

## Spec → epic

| Spec (mã / file LAB-4, hoặc dòng PREMISE) | Epic trên Project | Ghi chú |
|---|---|---|
| PA_PLATFORM_DESIGN; ADR-001, ADR-002, ADR-010 | #3 — Nền tảng, bảo mật và khung kiểm thử | Những phần dùng chung mà các epic nghiệp vụ dựa vào: migration, môi trường kiểm thử hàm PostgreSQL, nhật ký sự kiện bảo mật, MFA, giao diện tiếng Nhật, ma trận phê duyệt. |
| PA_PARTY_BASIS_SPEC (S06); BASIS_TRANSITION_TECH; ADR-003, ADR-004 | #4 — Tư cách bên tham gia (許可・承認) | Ràng buộc đặc thù: 4 loại bên có 2 cấp căn cứ pháp lý khác nhau, nên gỡ tạm dừng và cấp lại hiệu lực phải rẽ nhánh theo loại căn cứ. Prototype đang xử lý 許可 và 承認 như nhau. |
| PA_LOT_INTAKE_SPEC (S08, S09); PA_LOT_JUDGE_SPEC (S10); ADR-005 | #5 — Tiếp nhận và đánh giá lô | Ràng buộc đặc thù: đánh giá độ tươi do người làm bằng mắt, hệ thống chỉ ghi kết quả và người đánh giá, không tự chấm. |
| PA_AITAI_ENTRY_SPEC (S12, S13); PA_SERI_RESULT_SPEC (S15); TRADE_CONFIRM_TECH; ADR-005 | #6 — Giao dịch 相対取引 và せり | Ràng buộc đặc thù: 相対取引 là luồng chính về giá trị, せり chỉ là một phần. Hai cách giao dịch dùng chung một bước xác nhận để không bán vượt lô. |
| PA_DELIVERY_RECORD_SPEC (S17 đến S19); DELIVERY_RECORD_TECH; ADR-009 | #7 — Giao nhận | Giao nhiều lần, ngoại lệ thiếu hoặc thừa, và kiểm lại tư cách bên mua lúc giao. |
| PA_DAY_LOCK_SPEC (S21, S22); DAY_LOCK_TECH; ADR-006 | #8 — Khóa ngày và 精算 | Khóa ngày là một chiều. Sau khóa không sửa trực tiếp, chỉ điều chỉnh bằng bản ghi bù trừ. |
| PA_CORRECTION_REQUEST_SPEC (S25, S26); PA_CORRECTION_APPROVAL_SPEC (S26, S27); CORRECTION_DECIDE_TECH; ADR-006 | #9 — Điều chỉnh sau khóa | Yêu cầu, phê duyệt và bù trừ; tệp chứng cứ lưu 3 năm trực tuyến. |
| PA_INCENTIVE_RESULT_SPEC (S28, S29); PA_PAYMENT_DATE_SPEC (S30); INCENTIVE_RUN_TECH; ADR-007 | #10 — 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Ràng buộc đặc thù: quy tắc tính có nhiều biến (hạn thanh toán, ngưỡng, phiên bản tỷ lệ, thuế và làm tròn, chênh lệch từ điều chỉnh, điều kiện được tính kỳ). Mỗi biến là một issue riêng có tình huống kiểm thử riêng, không gộp thành một task "tính thưởng". |
| PA_RATE_VERSION_SPEC (S31, S32); PA_RATE_APPROVAL_SPEC (S33); RATE_DECIDE_TECH; ADR-008 | #11 — Phiên bản tỷ lệ | Tỷ lệ là dữ liệu có phiên bản và ngày hiệu lực, có giới hạn số lần đổi trong năm. |
| PA_PLATFORM_DESIGN mục 5 (EV1 đến EV5); G-24 | #12 — Tích hợp và chạy nền | Mới thiết kế ở mức kiến trúc. Phần lớn issue ở đây chờ câu trả lời của khách trước khi làm. |
| PREMISE của LAB-4 (P-01 đến P-10, Q-26 đến Q-28); danh sách câu hỏi LAB-1 | #1 — Làm rõ với khách và thiết kế còn thiếu | Issue làm rõ có đầu ra là câu trả lời được ghi lại và spec được cập nhật, không phải code. |
| PA_PLATFORM_DESIGN mục 8, 9, 10 | #13 — Kiểm thử chấp nhận và phát hành | Kịch bản chấp nhận AC1 đến AC8, kiểm thử tải và kế hoạch triển khai, hoàn nguyên. |
