# PREMISE — Thay đổi so với bộ thiết kế LAB-4

Bộ thiết kế LAB-4 chưa nhận góp ý review nào tính đến ngày lập backlog, nên mọi dòng dưới đây đều đến từ chỗ hở phát hiện khi chia issue. Các file spec LAB-4 chưa được sửa theo bảng này; việc sửa nằm trong issue được nêu ở cột cuối.

## 1. Thay đổi thiết kế

| Mã | Spec (mã / file) | Thêm / Bỏ / Sửa | Trước → sau | Vì sao | Issue bị ảnh hưởng |
|---|---|---|---|---|---|
| C-01 | INCENTIVE_RUN_TECH mục 5 | Sửa | Trước: "bản đích phải hiện cảnh báo" khi khoản không có tỷ lệ, không nói cảnh báo có chặn hay không. Sau: API trả số khoản không có tỷ lệ trước khi tính; người dùng phải xác nhận thì mới tính tiếp; không chặn | Chỗ hở phát hiện khi viết định nghĩa xong cho #67: câu "phải cảnh báo" không kiểm thử được nếu không biết sau cảnh báo thì hệ thống làm gì | #67, #73 |
| C-02 | PA_LOT_INTAKE_SPEC | Thêm | Trước: sửa thuộc tính lô chỉ có ở luồng điều chỉnh sau khóa (P-08 của LAB-4). Sau: thêm mục sửa thuộc tính khi ngày còn mở, nội dung do #40 viết | Chỗ hở khi đối chiếu feature list LAB-1 với spec: FT-03-04 thuộc phạm vi nhưng không có spec nào tả trường hợp ngày chưa khóa | #40, #87 |
| C-03 | PA_PLATFORM_DESIGN mục 5 | Thêm | Trước: EV1, EV2, EV3 và job lưu trữ tệp có lịch chạy nhưng không nêu chạy trên nền tảng nào. Sau: thêm một ADR chọn nền tảng lịch chạy nền, do #80 viết | Chỗ hở khi chia E10: bốn issue cùng phụ thuộc một lựa chọn chưa có trong 10 ADR | #80, #81, #82, #86, #89 |
| C-04 | PA_INCENTIVE_RESULT_SPEC, PA_RATE_VERSION_SPEC | Thêm | Trước: không có việc nào đưa bảng tỷ lệ và ngưỡng của khách vào hệ thống (G-18 chỉ ghi số hiện tại là số demo). Sau: thêm việc nạp thành phiên bản nháp rồi đi qua luồng duyệt bình thường, không thêm màn hình | Chỗ hở khi chia E8: mọi issue tính thưởng đều kiểm bằng dữ liệu demo, không issue nào đưa dữ liệu thật vào | #90 |
| C-05 | 7 file detail design (`*_TECH`), bảng kiểm thử tối thiểu | Sửa | Trước: bảng kiểm thử nằm cuối mỗi detail design, không nói ai viết và khi nào. Sau: mỗi bảng thành một issue kiểm thử riêng, giao cho QA-A, tách khỏi issue viết hàm | Chỗ hở khi viết định nghĩa xong: gộp kiểm thử vào issue viết hàm thì người viết hàm tự kiểm bài mình | #37, #48, #51, #56, #64, #75, #79 |

## 2. Giả định

Mỗi giả định chỉ lấp chỗ spec hoặc tài liệu khách để ngỏ. Không giả định nào ghi đè điều tài liệu khách đã nêu rõ.

| Mã | Giả định | Chỗ spec / tài liệu khách để ngỏ | Ảnh hưởng tới issue / estimate |
|---|---|---|---|
| H-01 | Đội giả lập 5 người: PL, BE-A, BE-B, FE-A, QA-A, sprint 2 tuần | Tài liệu khách không nêu đội hình. LAB-1 có đội hình theo tháng, không theo sprint | Cột người phụ trách và sức chứa sprint. Đổi đội hình thì đổi kế hoạch sprint, không đổi SWP |
| H-02 | 1 SWP ≈ 3.5 giờ, áp dụng như nhau cho mọi issue | Không có dữ liệu velocity thật | Toàn bộ cột giờ. Xem [estimate.md](estimate.md) mục 3 |
| H-03 | Các giả định P-03 đến P-10 của LAB-4 giữ nguyên cho đến khi issue làm rõ tương ứng ở E11 đóng. Trong Sprint 1 giả lập, các issue làm rõ đã đóng đều theo kịch bản khách xác nhận đúng giả định | LAB-4 đã ghi đây là giả định chờ khách trả lời | Câu trả lời khác giả định thì các issue trong cột "Phụ thuộc" của #2 đến #18 phải chấm lại |
| H-04 | Nơi lưu trữ lạnh cho tệp chứng cứ sẽ được chọn trong #89 | Thiết kế nêu lưu 3 năm trực tuyến rồi chuyển lưu trữ, không nêu nơi lưu | Điểm của #89 có thể đổi |
| H-05 | Định dạng tệp kế toán và danh sách nghiệp vụ cần chạy khi mất mạng chưa có. #83 và #84 được chấm theo phần thiết kế đã cố định | Hai câu hỏi còn mở ở #17 và #18 | #83 được skill chấm với độ tin cậy thấp. #84 chỉ là spike, chưa có issue phát triển |

## 3. Quyết định

| Mã | Vấn đề | Các phương án ở LAB-4 | Phương án chốt | Vì sao |
|---|---|---|---|---|
| D-01 | Điểm xuất phát của việc phát triển | ADR-001 ghi prototype dùng Next.js và hàm PostgreSQL, và để ngỏ việc bản chính thức viết lại hay làm tiếp | Làm tiếp trên code prototype. Mỗi issue là khoảng cách giữa prototype và thiết kế đích, cộng kiểm thử tự động | 24 chỗ khác G-01 đến G-24 đã liệt kê đủ để chia việc. Viết lại thì các issue ở đây không còn đúng và phải chia lại từ đầu |
| D-02 | Thứ tự làm 18 thay đổi database | PA_DATABASE_DB mục 5 liệt kê Δ-01 đến Δ-18 theo bảng, có ghi thứ tự phụ thuộc | Mỗi migration nằm trong issue của tính năng dùng nó. Riêng khung migration và môi trường kiểm thử là một issue đi trước (#20) | Một issue "làm hết 18 migration" sẽ quá lớn và không kiểm thử được theo tính năng |
| D-03 | 22 mã màn hình chưa có spec | LAB-4 ghi chưa chi tiết hóa vì thiếu câu trả lời của khách | Không tạo issue phát triển. Chỉ có một issue lập kế hoạch viết spec (#19) | Issue không có spec thì không chấm điểm được; chấm bừa sẽ làm tổng điểm trông đầy đủ hơn thực tế |
| D-04 | Cách chia hàm BASIS_TRANSITION | LAB-4 tả một hàm với nhiều nhánh | Một issue cha, 4 sub-issue theo nhánh: lập yêu cầu, quyết định, gỡ tạm dừng theo loại bên, gia hạn và cấp lại | Đây là chỗ 許可 và 承認 phải xử lý khác nhau. Tách nhánh để mỗi nhánh có kiểm thử riêng |
