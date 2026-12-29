# Báo cáo tiến độ — Sprint 1 (giả lập)

> Sprint này là giả lập cho bài thực hành. Không có code nào được viết và không có khách thật trả lời. Trạng thái trên Project được đặt theo kịch bản dưới đây để minh họa cách báo cáo.

## 1. Kỳ báo cáo

- **Iteration:** Sprint 1
- **Khoảng thời gian giả lập:** 2026-12-14 đến 2026-12-27 (10 ngày làm việc)
- **Ngày lập báo cáo:** 2026-12-28, ngày đầu của Sprint 2
- **Đội giả lập:** PL, BE-A, BE-B, FE-A, QA-A

**Tóm tắt.** Sprint 1 xong 39 trên 61 SWP kế hoạch (63%). Nền tảng migration và môi trường kiểm thử đã có, nên các epic nghiệp vụ bắt đầu được từ Sprint 2. Ba câu hỏi gửi khách chưa có trả lời (#2, #17, #18) và đang chặn #29 cùng các issue thuế, hạn thanh toán của 完納奨励金.

## 2. Trạng thái issue của Sprint 1

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Done | 12 | 39 | Gồm khung migration (#20), nền tảng lịch chạy nền (#80), bảng tệp và API tải lên (#58), khung giao diện tiếng Nhật (#26) và 5 issue làm rõ |
| In Progress, chuyển sang Sprint 2 | 5 | 17 | #2, #17 và #18 đã gửi câu hỏi, chờ khách. #40 đã có đề xuất quy tắc, chưa cập nhật spec. #27 bắt đầu muộn vì #20 xong trễ một ngày |
| Todo, chuyển sang Sprint 2 | 1 | 5 | #52 chưa bắt đầu: BE-B dùng hết thời gian cho #80 |
| **Tổng kế hoạch Sprint 1** | **18** | **61** | |

**Số Sprint 1 đã được tính lại một lần.** #14 được sửa từ 1 thành 2 SWP ở bước kiểm của người ngày 2026-12-29, sau khi sprint giả lập đã kết thúc. Bản trước ghi kế hoạch 60, xong 38; bản này ghi 61 và 39. Xem mục 2 của [estimate.md](estimate.md).

Toàn backlog sau Sprint 1: 12 issue xong (39 SWP), 64 issue còn lại (328 SWP). Với tốc độ 39 SWP mỗi sprint, phần còn lại cần khoảng 9 sprint nữa. Con số này chỉ có một điểm dữ liệu, lại là giả lập, nên chưa dùng để cam kết ngày.

**Kế hoạch Sprint 2 (2026-12-28 đến 2027-01-10):** 9 issue, 42 SWP: 6 issue chuyển sang (22 SWP) và #41, #43, #24. 55 issue còn lại chưa xếp sprint.

**Kết quả giả lập của các issue đã đóng.** Các issue làm rõ #14, #15, #16 và #74 được đóng theo kịch bản "khách xác nhận đúng giả định của thiết kế", nên không issue nào phải chấm lại. #19 được đóng theo kịch bản "đã có kế hoạch viết spec". Sản phẩm của các issue đã đóng (câu trả lời của khách, ADR của #80, code và kiểm thử) không tồn tại thật; mỗi issue đã đóng có một bình luận ghi rõ điều này.

## 3. Burndown

SWP còn lại cuối mỗi ngày làm việc. Đường lý tưởng giảm đều 6 SWP mỗi ngày.

| Ngày | Ngày (giả lập) | Lý tưởng | Thực tế | Issue đóng trong ngày |
|---|---|---|---|---|
| 0 | đầu sprint | 61 | 61 | — |
| 1 | 2026-12-14 | 55 | 61 | — |
| 2 | 2026-12-15 | 49 | 58 | #14, #15 |
| 3 | 2026-12-16 | 43 | 55 | #19 |
| 4 | 2026-12-17 | 37 | 51 | #20 |
| 5 | 2026-12-18 | 30 | 48 | #16 |
| 6 | 2026-12-21 | 24 | 44 | #22, #74 |
| 7 | 2026-12-22 | 18 | 38 | #80 |
| 8 | 2026-12-23 | 12 | 31 | #28, #26 |
| 9 | 2026-12-24 | 6 | 27 | #23 |
| 10 | 2026-12-25 | 0 | 22 | #58 |

**Thực tế lệch kế hoạch ở đâu.**

- Ba ngày đầu gần như không giảm: chỉ các issue làm rõ nhỏ được đóng, còn #20 xong ở ngày 4 thay vì ngày 3. Mọi issue backend khác đều chờ nó, nên đường thực tế nằm trên đường lý tưởng suốt sprint.
- #80 (6 SWP) chiếm trọn BE-B đến ngày 7, do phải chạy thử job mẫu 3 ngày liên tiếp mới đóng được. Vì vậy #52 không kịp bắt đầu.
- Cuối sprint còn 22 SWP. Trong đó 9 SWP là ba issue chờ khách, đội không tự đóng được; 13 SWP là việc của đội bị trễ.
- Lệch do kế hoạch, không do ước lượng: Sprint 1 xếp 61 SWP mà không trừ thời gian chờ #20. Sprint 2 xếp 42 SWP, gần với tốc độ thật hơn.

## 4. Rủi ro trễ tiến độ

| Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Khách chưa trả lời danh mục điều kiện gỡ tạm dừng cho 仲卸 | #2, chặn #29 và cả nhánh #30 | Epic tư cách bên tham gia (#4) không bắt đầu được trong Sprint 2; kéo theo #49 | Gửi lại câu hỏi kèm đề xuất danh mục 3 điều kiện để khách chỉ cần sửa. Nếu đến 2027-01-04 chưa có trả lời thì làm #29 với danh mục đề xuất và ghi là giả định | PL, gửi ngày 2026-12-29; quyết định ngày 2027-01-04 |
| Khách chưa trả lời hạn thanh toán, bảng tỷ lệ, thuế | #17, chặn #65, #67, #72, #90, #54, #83 | Epic 完納奨励金 (#10) và phần thuế của 精算; đây là hạng mục khách quan tâm nhất | Tách câu hỏi làm ba phần để khách trả lời từng phần. Viết #65 với số ngày hạn là tham số cấu hình, để hàm không phải chờ con số của khách | PL, tách và gửi ngày 2026-12-29. BE-B bắt đầu #65 trong Sprint 3 |
| Tốc độ thật thấp hơn kế hoạch (xong 63% ở Sprint 1) | Toàn backlog, 328 SWP còn lại | Ngày xong phần đã thiết kế lùi khoảng 3 sprint so với kế hoạch 61 SWP mỗi sprint | Lập kế hoạch Sprint 2 theo tốc độ thật. Sau Sprint 2 tính lại hệ số giờ trên SWP và báo khách ngày dự kiến mới | PL, cuối Sprint 2 (2027-01-10) |
| Migration trạng thái giao dịch đụng view và hàm đang dùng | #43 (10 SWP), chặn #44, #45, #53 | Epic giao dịch (#6) và khóa ngày (#8) | Làm ngay đầu Sprint 2. Chạy thử trên bản sao dữ liệu mẫu trước khi gộp. Nếu quá 5 ngày chưa xong thì tách phần view thành sub-issue | BE-A, bắt đầu 2026-12-28; PL xem lại ngày 2027-01-04 |
| QA-A chưa có việc ở Sprint 1 và Sprint 2 vì issue kiểm thử đều chờ hàm | #37, #48, #75 | Kiểm thử dồn về cuối, lỗi quy tắc 完納奨励金 bị phát hiện muộn | QA-A lập trước bảng tính tay ba kỳ cho #75 và dữ liệu mẫu cho #37, không chờ hàm | QA-A, trong Sprint 2 |
