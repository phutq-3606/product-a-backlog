# Chia việc từ thiết kế LAB-4

## 1. Nguyên tắc chia

**Độ hạt.** Một issue là một việc một người làm xong trong một sprint và kiểm được bằng tình huống cụ thể. Sau khi chấm, issue lớn nhất là 10 SWP (khoảng 35 giờ); không issue nào bị skill đề nghị tách thêm.

**Mỗi issue là một khoảng cách.** Việc phát triển làm tiếp trên code prototype (quyết định D-01 trong [PREMISE.md](PREMISE.md)). Mỗi issue tả phần còn thiếu giữa prototype và thiết kế đích, dẫn tới mã G-xx hoặc Δ-xx tương ứng của LAB-4.

**Khi nào tách sub-issue.** Khi một hàm hoặc một nhóm việc có nhiều nhánh mà mỗi nhánh có quy tắc và tình huống kiểm thử riêng. Có 4 issue cha: #21, #30, #42, #57. Issue cha không được chấm điểm riêng; điểm của nó là tổng các sub-issue.

**Kiểm thử là issue riêng.** Bảng kiểm thử tối thiểu của mỗi detail design thành một issue giao cho QA-A (thay đổi C-05).

**Issue làm rõ.** Việc cần khách trả lời có issue riêng, đầu ra là câu trả lời được ghi lại và spec được cập nhật. Issue phát triển phụ thuộc vào nó ghi rõ ở mục "Phụ thuộc".

**Định nghĩa xong.** Mỗi issue có mục "Định nghĩa xong" gồm các tình huống kiểm được. Ngoài ra, issue phát triển chỉ đóng khi: code đã được một người khác xem, kiểm thử tự động của issue chạy xanh trong CI, và spec LAB-4 liên quan đã được cập nhật nếu cách làm khác spec.

**Cách dùng trên Project.** Epic là một issue gắn nhãn `epic`. Issue và sub-issue nối với cha bằng quan hệ sub-issue của GitHub. Project có các trường: Status, Iteration, Cấp (Epic / Issue / Sub-issue), Người phụ trách (giả định), Point (SWP), Giờ ước lượng. Point và giờ chỉ ghi ở issue được chấm trực tiếp, để tổng không bị cộng hai lần.

## 2. Spec → epic → issue

| Spec | Epic | Issue / sub-issue |
|---|---|---|
| PA_PLATFORM_DESIGN mục 4, mục 10; ADR-002 | #3 Nền tảng, bảo mật và khung kiểm thử | Issue #20 — Khung migration và môi trường kiểm thử hàm PostgreSQL |
| PA_PLATFORM_DESIGN mục 7; ADR-002 | #3 Nền tảng, bảo mật và khung kiểm thử | Issue #21 — Nhật ký sự kiện bảo mật ở transaction riêng (issue cha) |
| PA_DATABASE_DB mục 5 | #3 Nền tảng, bảo mật và khung kiểm thử | Sub-issue #22 — Bảng security_events và hàm ghi ở transaction riêng |
| PA_PLATFORM_DESIGN mục 7 | #3 Nền tảng, bảo mật và khung kiểm thử | Sub-issue #23 — Ghi đăng nhập sai và thao tác bị từ chối quyền |
| PA_PLATFORM_DESIGN mục 7; API AUD-1 | #3 Nền tảng, bảo mật và khung kiểm thử | Sub-issue #24 — Ghi lần sửa bị chặn do ngày đã khóa và hiện ở tra cứu nhật ký |
| PA_PLATFORM_DESIGN mục 7; ADR-010 | #3 Nền tảng, bảo mật và khung kiểm thử | Issue #25 — MFA cho quản trị hệ thống và người duyệt |
| common-spec; wireframe của 13 màn hình | #3 Nền tảng, bảo mật và khung kiểm thử | Issue #26 — Khung giao diện tiếng Nhật và từ điển thuật ngữ |
| PA_DATABASE_DB mục 5; ADR-004 | #3 Nền tảng, bảo mật và khung kiểm thử | Issue #27 — Ma trận phê duyệt approval_rules và hàm tra người được duyệt |
| PA_DATABASE_DB mục 5; ADR-003 | #4 Tư cách bên tham gia (許可・承認) | Issue #28 — Ràng buộc mỗi bên một căn cứ tại một thời điểm |
| PA_DATABASE_DB mục 5; BASIS_TRANSITION_TECH | #4 Tư cách bên tham gia (許可・承認) | Issue #29 — Bảng yêu cầu chuyển trạng thái và danh mục điều kiện |
| BASIS_TRANSITION_TECH; state-transitions mục 1; ADR-004 | #4 Tư cách bên tham gia (許可・承認) | Issue #30 — Hàm BASIS_TRANSITION: chuyển trạng thái căn cứ qua yêu cầu và quyết định (issue cha) |
| BASIS_TRANSITION_TECH; API PTY-4 | #4 Tư cách bên tham gia (許可・承認) | Sub-issue #31 — Lập yêu cầu: chỉ đi theo cạnh cho phép, chặn yêu cầu trùng |
| BASIS_TRANSITION_TECH; API PTY-5 | #4 Tư cách bên tham gia (許可・承認) | Sub-issue #32 — Quyết định yêu cầu: 承認, 却下, 追加情報, người duyệt khác người lập |
| BASIS_TRANSITION_TECH; state-transitions mục 1; ADR-004 | #4 Tư cách bên tham gia (許可・承認) | Sub-issue #33 — Gỡ tạm dừng rẽ nhánh theo loại bên |
| BASIS_TRANSITION_TECH; state-transitions mục 1 | #4 Tư cách bên tham gia (許可・承認) | Sub-issue #34 — Gia hạn và cấp lại sau 失効 qua 再審査 |
| api-list (PTY-2, PTY-3); BASIS_TRANSITION_TECH | #4 Tư cách bên tham gia (許可・承認) | Issue #35 — Bỏ API sửa thẳng PTY-3; đăng ký bên mới sinh yêu cầu INITIAL |
| PA_PARTY_BASIS_SPEC (S06); API PTY-1, PTY-4, PTY-5, PTY-6 | #4 Tư cách bên tham gia (許可・承認) | Issue #36 — Màn hình PA_PARTY_BASIS: danh sách, lập yêu cầu, quyết định, lịch sử |
| PA_PLATFORM_DESIGN mục 5 (EV1) | #4 Tư cách bên tham gia (許可・承認) | Issue #86 — Batch EV1: chuyển căn cứ hết hạn sang 失効 |
| BASIS_TRANSITION_TECH, bảng kiểm thử tối thiểu | #4 Tư cách bên tham gia (許可・承認) | Issue #37 — Kiểm thử tự động 9 tình huống của BASIS_TRANSITION |
| PA_LOT_JUDGE_SPEC; API LOT-4; ADR-005 | #5 Tiếp nhận và đánh giá lô | Issue #38 — Tách 下見済 và 公開: trạng thái JUDGED và API công khai lô |
| PA_LOT_JUDGE_SPEC (S10) | #5 Tiếp nhận và đánh giá lô | Issue #39 — Màn hình PA_LOT_JUDGE theo spec |
| PA_LOT_INTAKE_SPEC (S08, S09); API LOT-1, LOT-2, FIL-1 | #5 Tiếp nhận và đánh giá lô | Issue #87 — Màn hình PA_LOT_INTAKE theo spec, kèm ảnh lô |
| PA_LOT_INTAKE_SPEC mục ghi chú; feature list LAB-1 (FT-03-04) | #5 Tiếp nhận và đánh giá lô | Issue #40 — Làm rõ FT-03-04: sửa thuộc tính lô khi ngày còn mở |
| TRADE_CONFIRM_TECH; PA_DATABASE_DB mục 5; ADR-005 | #6 Giao dịch 相対取引 và せり | Issue #41 — Bảng quy tắc cặp bên bán, bên mua có phiên bản |
| TRADE_CONFIRM_TECH; state-transitions; ADR-005 | #6 Giao dịch 相対取引 và せり | Issue #42 — Vòng đời giao dịch 下書き → 確認待ち → 確定 (issue cha) |
| PA_DATABASE_DB mục 5 (thứ tự migration) | #6 Giao dịch 相対取引 và せり | Sub-issue #43 — Migration trạng thái DRAFT, PENDING cùng view và hàm khóa ngày |
| API TRD-2; PA_AITAI_ENTRY_SPEC | #6 Giao dịch 相対取引 và せり | Sub-issue #44 — Lưu nháp và gửi chờ xác nhận, không giữ lượng của lô |
| TRADE_CONFIRM_TECH; API TRD-4, TRD-5 | #6 Giao dịch 相対取引 và せり | Sub-issue #45 — Xác nhận và từ chối: kiểm tư cách, cặp và lượng tại lúc xác nhận |
| PA_AITAI_ENTRY_SPEC (S12, S13) | #6 Giao dịch 相対取引 và せり | Issue #46 — Màn hình PA_AITAI_ENTRY theo spec |
| PA_SERI_RESULT_SPEC (S15) | #6 Giao dịch 相対取引 và せり | Issue #47 — Màn hình PA_SERI_RESULT theo spec |
| TRADE_CONFIRM_TECH, bảng kiểm thử tối thiểu | #6 Giao dịch 相対取引 và せり | Issue #48 — Kiểm thử tự động 5 tình huống của TRADE_CONFIRM |
| DELIVERY_RECORD_TECH; ADR-009 | #7 Giao nhận | Issue #49 — Kiểm lại tư cách bên mua lúc giao và giữ hàng |
| DELIVERY_RECORD_TECH; PA_DATABASE_DB mục 5 | #7 Giao nhận | Issue #50 — Chốt ngoại lệ giao thiếu, giao thừa để lô hoàn tất |
| PA_DELIVERY_RECORD_SPEC (S17 đến S19) | #7 Giao nhận | Issue #88 — Màn hình PA_DELIVERY_RECORD theo spec |
| DELIVERY_RECORD_TECH, bảng kiểm thử tối thiểu | #7 Giao nhận | Issue #51 — Kiểm thử tự động 5 tình huống của DELIVERY_RECORD |
| PA_DAY_LOCK_SPEC; API SET-5; DAY_LOCK_TECH | #8 Khóa ngày và 精算 | Issue #52 — Danh mục kiểm tra trước khóa và lưu kết quả kiểm |
| DAY_LOCK_TECH; PA_DAY_LOCK_SPEC mục Event | #8 Khóa ngày và 精算 | Issue #53 — Chặn khóa ngày khi còn giao dịch nháp hoặc chờ xác nhận |
| PA_DATABASE_DB mục 5; DAY_LOCK_TECH | #8 Khóa ngày và 精算 | Issue #54 — Thuế và trạng thái dòng 精算 |
| PA_DAY_LOCK_SPEC (S21, S22) | #8 Khóa ngày và 精算 | Issue #55 — Màn hình PA_DAY_LOCK theo spec |
| DAY_LOCK_TECH, bảng kiểm thử tối thiểu | #8 Khóa ngày và 精算 | Issue #56 — Kiểm thử tự động 5 tình huống của DAY_LOCK |
| PA_PLATFORM_DESIGN mục 3; ADR-006 | #9 Điều chỉnh sau khóa | Issue #57 — Kho tệp chứng cứ (issue cha) |
| API FIL-1; PA_DATABASE_DB mục 5 | #9 Điều chỉnh sau khóa | Sub-issue #58 — Bảng files và API tải tệp lên FIL-1 |
| PA_PLATFORM_DESIGN mục 3, mục 8 | #9 Điều chỉnh sau khóa | Sub-issue #89 — Lưu 3 năm trực tuyến rồi chuyển lưu trữ lạnh |
| PA_CORRECTION_REQUEST_SPEC; CORRECTION_DECIDE_TECH | #9 Điều chỉnh sau khóa | Issue #59 — Bắt buộc chứng cứ khi điều chỉnh ảnh hưởng 精算 hoặc giao nhận |
| CORRECTION_DECIDE_TECH; PA_DATABASE_DB mục 5 | #9 Điều chỉnh sau khóa | Issue #60 — Điều chỉnh thuộc tính cho lô và giao nhận |
| CORRECTION_DECIDE_TECH; PA_CORRECTION_APPROVAL_SPEC | #9 Điều chỉnh sau khóa | Issue #61 — Chỉ quyết định khi yêu cầu đang chờ duyệt |
| PA_CORRECTION_REQUEST_SPEC (S25, S26) | #9 Điều chỉnh sau khóa | Issue #62 — Màn hình PA_CORRECTION_REQUEST theo spec |
| PA_CORRECTION_APPROVAL_SPEC (S26, S27) | #9 Điều chỉnh sau khóa | Issue #63 — Màn hình PA_CORRECTION_APPROVAL theo spec |
| CORRECTION_DECIDE_TECH, bảng kiểm thử tối thiểu | #9 Điều chỉnh sau khóa | Issue #64 — Kiểm thử tự động 5 tình huống của CORRECTION_DECIDE |
| INCENTIVE_RUN_TECH mục 5; DAY_LOCK_TECH; ADR-007 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #65 — Hạn thanh toán theo cấu hình 業務規程 có ngày hiệu lực |
| INCENTIVE_RUN_TECH mục 4.3 bước 2 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #66 — Xác định khoản đúng hạn |
| INCENTIVE_RUN_TECH mục 4.3 bước 1, mục 5; ADR-008 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #67 — Chọn phiên bản tỷ lệ theo 業務日 của từng khoản và cảnh báo khoản không có tỷ lệ |
| INCENTIVE_RUN_TECH mục 4.3 bước 3, 4 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #68 — Ngưỡng theo bên và phiên bản tỷ lệ |
| INCENTIVE_RUN_TECH mục 4.3 bước 4 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #69 — Công thức, thuế và làm tròn |
| INCENTIVE_RUN_TECH mục 4.4; CORRECTION_DECIDE_TECH; ADR-007 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #70 — Dòng chênh lệch DELTA từ điều chỉnh đã duyệt |
| INCENTIVE_RUN_TECH mục 4.2 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #71 — Điều kiện được tính một kỳ và chống tính đồng thời |
| PA_PAYMENT_DATE_SPEC (S30); API SET-3, SET-4 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #72 — Nạp ngày thanh toán từ CSV và màn hình PA_PAYMENT_DATE |
| INCENTIVE_RUN_TECH mục 5; PA_RATE_VERSION_SPEC | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #90 — Nạp bảng tỷ lệ và ngưỡng do khách cung cấp |
| PA_INCENTIVE_RESULT_SPEC (S28, S29); API INC-1, INC-2 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #73 — Màn hình PA_INCENTIVE_RESULT: giải thích từng khoản |
| INCENTIVE_RUN_TECH mục 5 | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #74 — Làm rõ: bù trừ của kỳ gốc chưa từng tính thưởng, và cách xử lý khi sai tỷ lệ |
| INCENTIVE_RUN_TECH, bảng kiểm thử tối thiểu | #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | Issue #75 — Kiểm thử hồi quy 完納奨励金 trên bộ dữ liệu nhiều kỳ |
| RATE_DECIDE_TECH; PA_DATABASE_DB mục 5; ADR-008 | #11 Phiên bản tỷ lệ | Issue #76 — Chặn lần đổi tỷ lệ thứ 5 trong năm trước khi duyệt |
| PA_RATE_VERSION_SPEC (S31, S32) | #11 Phiên bản tỷ lệ | Issue #77 — Màn hình PA_RATE_VERSION theo spec |
| PA_RATE_APPROVAL_SPEC (S33) | #11 Phiên bản tỷ lệ | Issue #78 — Màn hình PA_RATE_APPROVAL theo spec |
| RATE_DECIDE_TECH, bảng kiểm thử tối thiểu | #11 Phiên bản tỷ lệ | Issue #79 — Kiểm thử RATE_DECIDE: 5 tình huống và duyệt qua giao diện |
| PA_PLATFORM_DESIGN mục 5, mục 10 (D4); ADR-001 | #12 Tích hợp và chạy nền | Issue #80 — Chọn và dựng nền tảng lịch chạy nền |
| PA_PLATFORM_DESIGN mục 5 (EV2), mục 8 (N4) | #12 Tích hợp và chạy nền | Issue #81 — EV2: báo cáo ngày sau khi khóa |
| PA_PLATFORM_DESIGN mục 5 (EV3) | #12 Tích hợp và chạy nền | Issue #82 — EV3: thông báo trong ứng dụng và email |
| PA_PLATFORM_DESIGN mục 5 (EV4); API ACC-1 | #12 Tích hợp và chạy nền | Issue #83 — EV4: xuất dữ liệu kế toán theo lô và số lần xuất |
| PA_PLATFORM_DESIGN mục 5 (EV5), mục 3 | #12 Tích hợp và chạy nền | Issue #84 — Spike EV5: hàng đợi trên tablet khi mất mạng |
| PREMISE LAB-4 Q-26; BASIS_TRANSITION_TECH | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #2 — Làm rõ Q-26: danh mục điều kiện gỡ tạm dừng cho 仲卸 |
| PREMISE LAB-4 Q-27; state-transitions mục 1 | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #14 — Làm rõ Q-27: 再審査 của 売買参加者 đang tạm dừng |
| PREMISE LAB-4 Q-28; DELIVERY_RECORD_TECH; DAY_LOCK_TECH | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #15 — Làm rõ Q-28: hàng bị giữ đến lúc khóa ngày |
| PREMISE LAB-4 P-03, P-05, P-06, P-09 | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #16 — Làm rõ Q-04: ma trận phê duyệt và tách người lập, người duyệt |
| PREMISE LAB-4; INCENTIVE_RUN_TECH mục 5; PA_PLATFORM_DESIGN mục 11 | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #17 — Làm rõ Q-06, Q-07, Q-08: hạn thanh toán, bảng tỷ lệ, thuế, tệp kế toán |
| PA_PLATFORM_DESIGN mục 5 (EV5), mục 11 | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #18 — Làm rõ Q-10, Q-16: nghiệp vụ khi mất mạng và luồng tranh chấp |
| Mục lục spec LAB-4 (S01 đến S05, S07, S11, S14, S16, S20, S23, S24, S34 đến S43) | #1 Làm rõ với khách và thiết kế còn thiếu | Issue #19 — Lập kế hoạch spec cho 22 mã màn hình chưa chi tiết hóa |
| PA_PLATFORM_DESIGN mục 9 | #13 Kiểm thử chấp nhận và phát hành | Issue #91 — Kịch bản chấp nhận AC1 đến AC8 chạy tự động |
| PA_PLATFORM_DESIGN mục 10; PA_DATABASE_DB mục 5 (thứ tự migration) | #13 Kiểm thử chấp nhận và phát hành | Issue #85 — Kế hoạch triển khai và hoàn nguyên |
| PA_PLATFORM_DESIGN mục 8 | #13 Kiểm thử chấp nhận và phát hành | Issue #92 — Kiểm thử tải theo yêu cầu phi chức năng |

### Phần spec chưa thành issue

| Phần spec | Vì sao chưa thành issue |
|---|---|
| 22 mã màn hình chưa chi tiết hóa (S01 đến S05, S07, S11, S14, S16, S20, S23, S24, S34 đến S43) | Chưa có spec nên không chia và không chấm được. Chỉ có #19 lập kế hoạch viết spec (quyết định D-03) |
| Wireframe của 13 màn hình | Không thành issue riêng. Mỗi issue màn hình dẫn tới spec, và wireframe là một phần của spec đó |
| ADR-001 đến ADR-010 | Là quyết định đã chốt, không phải việc. Riêng ADR còn thiếu về lịch chạy nền thành #80 |
| Di trú dữ liệu cũ, đào tạo, UAT với khách, vận hành sau phát hành | Thuộc phạm vi LAB-1 nhưng LAB-4 không thiết kế. Backlog này chỉ chia phần LAB-4 đã thiết kế |
| Báo cáo ngày ngoài EV2, báo cáo tháng, in chứng từ | Thuộc 22 mã màn hình ở dòng đầu |
| Luồng tranh chấp | Chờ #18; chưa có thiết kế |

## 3. Hạng mục tách riêng theo ràng buộc đặc thù: 完納奨励金

Tiền thưởng thanh toán đủ hạn là một epic riêng (#10), gồm 12 issue, tổng 49 SWP. Quy tắc tính có nhiều biến, nên mỗi biến là một issue có kiểm thử riêng. Một issue "tính tiền thưởng" duy nhất sẽ không cho biết biến nào sai khi kết quả lệch.

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| Biến hạn thanh toán | #65 — Hạn thanh toán theo cấu hình 業務規程 có ngày hiệu lực (5 SWP) | số ngày lấy theo phiên bản 業務規程 có ngày hiệu lực, không phải hằng số |
| Biến đúng hạn | #66 — Xác định khoản đúng hạn (1 SWP) | quy tắc so ngày trả với hạn, có trường hợp biên đúng ngày hết hạn |
| Biến tỷ lệ | #67 — Chọn phiên bản tỷ lệ theo 業務日 của từng khoản và cảnh báo khoản không có tỷ lệ (5 SWP) | tra theo 業務日 của từng khoản; một kỳ có thể dùng hai phiên bản |
| Biến ngưỡng | #68 — Ngưỡng theo bên và phiên bản tỷ lệ (1 SWP) | cộng theo bên và theo phiên bản tỷ lệ, không cộng cả kỳ |
| Biến thuế và làm tròn | #69 — Công thức, thuế và làm tròn (1 SWP) | làm tròn một lần ở cuối, sai chỗ làm tròn là sai tiền |
| Biến điều chỉnh | #70 — Dòng chênh lệch DELTA từ điều chỉnh đã duyệt (6 SWP) | bù trừ sau khóa sinh dòng chênh lệch ở kỳ sau, không tính lại kỳ cũ |
| Biến kỳ | #71 — Điều kiện được tính một kỳ và chống tính đồng thời (4 SWP) | 4 điều kiện từ chối và chống hai người tính cùng lúc |
| Nguồn của ngày trả | #72 — Nạp ngày thanh toán từ CSV và màn hình PA_PAYMENT_DATE (8 SWP) | nhập sai ngày là sai thưởng, nên nạp tệp phải kiểm cả tệp trước khi ghi |
| Nguồn của tỷ lệ và ngưỡng | #90 — Nạp bảng tỷ lệ và ngưỡng do khách cung cấp (5 SWP) | dữ liệu của khách thay số demo, đi qua luồng duyệt |
| Màn hình giải thích từng khoản | #73 — Màn hình PA_INCENTIVE_RESULT: giải thích từng khoản (4 SWP) | người dùng phải thấy vì sao một khoản được hay không được thưởng |
| Chỗ thiết kế để ngỏ | #74 — Làm rõ: bù trừ của kỳ gốc chưa từng tính thưởng, và cách xử lý khi sai tỷ lệ (1 SWP) | bù trừ của kỳ chưa từng tính thưởng và việc tính lại, cần khách trả lời trước khi chốt quy tắc |
| Các biến kết hợp | #75 — Kiểm thử hồi quy 完納奨励金 trên bộ dữ liệu nhiều kỳ (8 SWP) | kiểm qua ba kỳ liên tiếp, bằng bảng tính tay do người khác người viết hàm lập |

Ba ràng buộc đặc thù khác cũng được tách:

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| 許可 và 承認 gỡ tạm dừng khác nhau | #33 — Gỡ tạm dừng rẽ nhánh theo loại bên | Prototype đang xử lý hai loại như nhau (G-02). Đây là chỗ dễ áp nhầm một quy trình chung cho 4 loại bên |
| 相対取引 là luồng chính, dùng chung bước xác nhận với せり | #45 — Xác nhận và từ chối: kiểm tư cách, cặp và lượng tại lúc xác nhận | Hai cách giao dịch cùng trừ lượng của một lô; tách để kiểm việc không bán vượt lô |
| Đánh giá độ tươi do người làm | #38 — Tách 下見済 và 公開: trạng thái JUDGED và API công khai lô | Hệ thống chỉ ghi kết quả và người đánh giá, rồi mới cho công khai lô. Không có issue nào tự chấm độ tươi |

## 4. Chỗ hở và mâu thuẫn của spec

| Spec | Chỗ hở / mâu thuẫn | Xử lý |
|---|---|---|
| INCENTIVE_RUN_TECH mục 5 | "Phải cảnh báo" khoản không có tỷ lệ, không nói sau cảnh báo làm gì | Đã sửa thiết kế: [PREMISE.md](PREMISE.md) dòng C-01 |
| PA_LOT_INTAKE_SPEC | Không có spec sửa thuộc tính lô khi ngày còn mở | Đã sửa thiết kế: PREMISE dòng C-02 |
| PA_PLATFORM_DESIGN mục 5 | Không nêu nền tảng lịch chạy nền | Đã sửa thiết kế: PREMISE dòng C-03 |
| G-18 | Không có việc đưa bảng tỷ lệ của khách vào hệ thống | Đã sửa thiết kế: PREMISE dòng C-04 |
| 7 detail design | Bảng kiểm thử không có người làm | Đã sửa thiết kế: PREMISE dòng C-05 |
| ADR-001 | Để ngỏ viết lại hay làm tiếp trên prototype | Đã sửa thiết kế: PREMISE dòng D-01 |
| BASIS_TRANSITION_TECH | Có bảng danh mục điều kiện gỡ tạm dừng nhưng chưa có nội dung | Tạo issue làm rõ #2 |
| state-transitions mục 1 | Cạnh 一時停止 → 再審査 là giả định của LAB-4 | Tạo issue làm rõ #14 |
| DELIVERY_RECORD_TECH, DAY_LOCK_TECH | Hàng bị giữ đến lúc khóa ngày thì xử lý thế nào | Tạo issue làm rõ #15 |
| PREMISE LAB-4 (P-03, P-05, P-06, P-09) | Bốn giả định cùng phụ thuộc ma trận phê duyệt | Tạo issue làm rõ #16 |
| INCENTIVE_RUN_TECH, PA_DATABASE_DB | Hạn thanh toán, bảng tỷ lệ, thuế, tệp kế toán đều là số tự đặt hoặc chưa có | Tạo issue làm rõ #17 |
| PA_PLATFORM_DESIGN mục 5 (EV5), mục 11 | Nghiệp vụ nào chạy khi mất mạng; luồng tranh chấp | Tạo issue làm rõ #18 |
| INCENTIVE_RUN_TECH mục 5 | Bù trừ của kỳ chưa từng tính thưởng; không có chức năng tính lại | Tạo issue làm rõ #74 |
| Thiết kế tệp chứng cứ | Chưa chọn nơi lưu trữ lạnh | Giả định: PREMISE dòng H-04 |
| Yêu cầu phi chức năng | Ngưỡng tải cụ thể cho kiểm thử tải lấy từ giả định A-03 của LAB-1, chưa được khách xác nhận | Để mở, vì #92 làm ở cuối nên còn thời gian hỏi, và chưa đủ căn cứ để tạo issue làm rõ riêng |
