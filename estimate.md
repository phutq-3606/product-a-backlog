# Ước lượng: SWP và giờ

## 1. Báo cáo của skill

Báo cáo HTML do skill chấm SWP sinh ra: [swp-report/report.html](swp-report/report.html). File được chép nguyên từ thư mục kết quả của skill, không sửa tay. Mọi con số trong file này lấy từ dữ liệu nhúng trong báo cáo đó.

- Lần chạy: 2026-12-29, 76 issue được chấm trực tiếp, 16 issue cha và epic chỉ cộng tổng.
- Trạng thái kiểm của người: **đã hiệu chỉnh** (`calibrationStatus: calibrated`). Học viên kiểm 5 issue đại diện, sửa 2. Xem mục 2.
- Lần chạy đầu (trước khi có người kiểm) cho tổng 364 SWP; sau hiệu chỉnh là 367 SWP.

## 2. Điểm của skill và phần người chốt

Cột "Skill chấm" ghi Scope × Complexity → SWP. Scope là độ rộng (số thành phần, số lớp phải chạm), Complexity là độ khó nội tại. SWP tra từ bảng của skill, không phải phép nhân thuần.

**Người kiểm 5 issue mẫu.** Skill tự chọn 5 issue đại diện (điểm thấp nhất, điểm giữa, điểm cao nhất, lệch xa điểm giữa nhất, độ tin cậy thấp nhất). Ngày 2026-12-29 học viên trả lời từng issue theo hai bước: chọn mức độ khó, rồi chọn điểm cụ thể trong mức đó. Kết quả: giữ nguyên 3 issue, sửa 2 issue (#14 từ 1 lên 2, #25 từ 10 lên 12). Học viên chỉ chọn điểm, chưa nêu lý do bằng lời; hai dòng bị sửa có ô ✍ để học viên ghi lý do.

**Lưu ý về #14.** Issue này đã đóng trong Sprint 1 giả lập (kết thúc 2026-12-27) trước khi được sửa điểm ngày 2026-12-29. Vì vậy số Sprint 1 được tính lại: kế hoạch từ 60 thành 61 SWP, xong từ 38 thành 39 SWP. Trong dự án thật, điểm phải chốt trước khi bắt đầu làm và không sửa sau khi đóng; ở đây bước kiểm của người đến muộn hơn kịch bản sprint.

Điểm sửa được skill đổi thành Scope × Complexity bằng hàm của nó (ô gần điểm ban đầu nhất có đúng số điểm đã chọn), rồi lan sang các issue cùng nhóm đặc điểm. Lần này không issue nào khác cùng nhóm với hai issue bị sửa, nên **71 issue còn lại giữ nguyên điểm của skill và chưa được người xem từng cái**.

| Issue | Skill chấm (Scope × Complexity → SWP) | Bạn chốt | Lý do |
|---|---|---|---|
| #20 Khung migration và môi trường kiểm thử hàm PostgreSQL | 3 × 1 → 4 |  | Scope: khung migration, lệnh dựng database tạm kèm dữ liệu mẫu, CI và tài liệu. Complexity: mẫu hạ tầng quen thuộc với quyết định có giới hạn. |
| #22 Bảng security_events và hàm ghi ở transaction riêng | 2 × 2 → 3 |  | Scope: một migration, hàm ghi sự kiện và phân quyền bảng trong lớp database. Complexity: sự kiện phải còn lại khi transaction nghiệp vụ bị hủy. |
| #23 Ghi đăng nhập sai và thao tác bị từ chối quyền | 3 × 1 → 4 |  | Scope: API đăng nhập và mọi hàm nghiệp vụ kèm kiểm thử thiếu vai trò. Complexity: dùng lại hàm ghi của #22, chỉ cần ghi đúng một sự kiện và không lộ dữ liệu nhạy cảm. |
| #24 Ghi lần sửa bị chặn do ngày đã khóa và hiện ở tra cứu nhật ký | 3 × 2 → 5 |  | Scope: trigger, API AUD-1 có lọc loại và hiển thị trên màn hình tra cứu. Complexity: trigger vừa từ chối sửa vừa phải giữ được sự kiện. |
| #25 MFA cho quản trị hệ thống và người duyệt | 5 × 3 → 10 | **12** | **Issue mẫu (lệch xa điểm giữa nhất): học viên sửa từ 10 thành 12; lý do của học viên: ✍ _(học viên điền)_.** Nhận định của skill: Scope: đăng ký thiết bị, chặn thao tác của hai vai trò và quy trình cấp lại. Complexity: tích hợp MFA của dịch vụ xác thực và kiểm soát trạng thái phiên. |
| #26 Khung giao diện tiếng Nhật và từ điển thuật ngữ | 3 × 1 → 4 |  | Scope: tách chuỗi ở các thành phần dùng chung, từ điển thuật ngữ, thông báo lỗi và định dạng ngày, tiền, múi giờ. Complexity: mẫu i18n quen thuộc. |
| #27 Ma trận phê duyệt approval_rules và hàm tra người được duyệt | 3 × 2 → 5 |  | Scope: migration Δ-06, dữ liệu ban đầu, hàm dùng chung và ba hàm quyết định gọi vào. Complexity: quy tắc quyền theo bước và người lập không tự duyệt. |
| #28 Ràng buộc mỗi bên một căn cứ tại một thời điểm | 2 × 2 → 3 |  | Scope: rà dữ liệu chồng hạn, cách dọn và một migration ràng buộc trong database. Complexity: ràng buộc loại trừ theo thời hạn và thứ tự dọn trước, ràng buộc sau. |
| #29 Bảng yêu cầu chuyển trạng thái và danh mục điều kiện | 2 × 1 → 3 |  | Scope: ba migration Δ-02 đến Δ-04 và dữ liệu khởi tạo danh mục trong lớp database. Complexity: khóa ngoại và CHECK theo mẫu chuẩn. |
| #31 Lập yêu cầu: chỉ đi theo cạnh cho phép, chặn yêu cầu trùng | 3 × 3 → 6 |  | Scope: bảng cạnh cho phép, thao tác lập yêu cầu và ràng buộc một yêu cầu đang chờ (PTY-4). Complexity: khóa theo thứ tự và hai người gửi đồng thời. |
| #32 Quyết định yêu cầu: 承認, 却下, 追加情報, người duyệt khác người lập | 3 × 2 → 5 |  | Scope: ba kết quả quyết định, gửi lại và tra ma trận phê duyệt (PTY-5). Complexity: nhiều trạng thái, phục hồi trạng thái đã lưu và tách người lập, người duyệt. |
| #33 Gỡ tạm dừng rẽ nhánh theo loại bên | 2 × 2 → 3 |  | Scope: rẽ nhánh gỡ tạm dừng theo loại bên trong luồng quyết định sẵn có. Complexity: điều kiện khác nhau theo loại bên và đường qua 再審査. |
| #34 Gia hạn và cấp lại sau 失効 qua 再審査 | 2 × 2 → 3 |  | Scope: luồng gia hạn, cấp lại qua 再審査 và chặn đường sửa thẳng ngày hết hạn. Complexity: chuyển trạng thái khác nhau khi duyệt hoặc từ chối. |
| #35 Bỏ API sửa thẳng PTY-3; đăng ký bên mới sinh yêu cầu INITIAL | 3 × 1 → 4 |  | Scope: đổi PTY-2, gỡ PTY-3 cùng màn hình gọi nó và chuyển dữ liệu mẫu. Complexity: thay đổi tiêu chuẩn, bên mới khởi đầu ở 再審査 kèm yêu cầu INITIAL. |
| #36 Màn hình PA_PARTY_BASIS: danh sách, lập yêu cầu, quyết định, lịch sử | 5 × 2 → 8 |  | Scope: danh sách có lọc, form lập yêu cầu, phần quyết định và lịch sử dùng PTY-1, 4, 5, 6. Complexity: form đổi theo loại căn cứ, nút ẩn hoặc khóa theo vai trò và người lập. |
| #86 Batch EV1: chuyển căn cứ hết hạn sang 失効 | 2 × 2 → 3 |  | Scope 2: một hàm chuyển trạng thái và cấu hình lịch chạy. Complexity 2: cần bảo đảm chạy lại cho cùng kết quả và xử lý thử lại. |
| #37 Kiểm thử tự động 9 tình huống của BASIS_TRANSITION | 3 × 2 → 5 |  | Scope: 9 kiểm thử ở mức hàm PostgreSQL chạy trong CI và báo cáo giả định. Complexity: thiết kế tình huống trạng thái và một tình huống đồng thời hai kết nối. |
| #38 Tách 下見済 và 公開: trạng thái JUDGED và API công khai lô | 5 × 2 → 8 |  | Scope: migration Δ-08, LOT-3, LOT-4 và lọc lô ở màn hình giao dịch. Complexity: thêm trạng thái JUDGED, phân quyền và migration cột bổ sung. |
| #39 Màn hình PA_LOT_JUDGE theo spec | 3 × 1 → 4 |  | Scope: một màn hình gồm danh sách chờ, form kết quả, nút công khai và thông tin người, giờ. Complexity: hiển thị theo vai trò và trạng thái thông thường. |
| #87 Màn hình PA_LOT_INTAKE theo spec, kèm ảnh lô | 3 × 1 → 4 |  | Scope 3: form tiếp nhận, tải ảnh qua FIL-1 và nối LOT-1, LOT-2, dùng trên tablet. Complexity 1: validation và tải tệp theo mẫu quen thuộc. |
| #40 Làm rõ FT-03-04: sửa thuộc tính lô khi ngày còn mở | 2 × 1 → 3 |  | Scope: đề xuất quy tắc, cập nhật spec PA_LOT_INTAKE và tạo issue phát triển có ước lượng. Complexity: quyết định có giới hạn về ma trận trạng thái × ô được sửa, có thể phải hỏi khách. |
| #41 Bảng quy tắc cặp bên bán, bên mua có phiên bản | 3 × 2 → 5 |  | Scope: migration Δ-05, dữ liệu khởi tạo và tra cặp ở bước xác nhận. Complexity: phiên bản quy tắc theo ngày hiệu lực 業務日. |
| #43 Migration trạng thái DRAFT, PENDING cùng view và hàm khóa ngày | 5 × 3 → 10 |  | Scope: migration Δ-07 cùng mọi view, hàm đếm giao dịch và kế hoạch phát hành. Complexity: phải giữ nguyên tổng 精算 và phát hành migration đồng thời với code. |
| #44 Lưu nháp và gửi chờ xác nhận, không giữ lượng của lô | 2 × 1 → 3 |  | Scope: TRD-2 nhận lưu nháp hoặc gửi chờ và quy tắc sửa nháp. Complexity: trạng thái đơn giản, không giữ lượng của lô. |
| #45 Xác nhận và từ chối: kiểm tư cách, cặp và lượng tại lúc xác nhận | 3 × 3 → 6 |  | Scope: TRD-4 và TRD-5 với kiểm căn cứ, cặp, lượng, dùng chung cho 相対取引 và せり. Complexity: khóa lô trong một transaction, trừ lượng và xử lý biên ngày hết hạn. |
| #46 Màn hình PA_AITAI_ENTRY theo spec | 5 × 2 → 8 |  | Scope: form nhập, ba danh sách theo trạng thái và các nút xác nhận, từ chối, hủy. Complexity: cảnh báo sớm và hành động phụ thuộc trạng thái, vai trò. |
| #47 Màn hình PA_SERI_RESULT theo spec | 3 × 1 → 4 |  | Scope 3: một màn hình nhập nhanh nhiều kết quả, đính tệp và dùng chung bước xác nhận. Complexity 1: trạng thái form và kiểm tra thông thường, không có đấu giá trực tuyến. |
| #48 Kiểm thử tự động 5 tình huống của TRADE_CONFIRM | 2 × 3 → 4 |  | Scope 2: 5 kiểm thử mức hàm cho TRADE_CONFIRM, chạy trong CI. Complexity 3: hai kết nối xác nhận đồng thời, lặp 20 lần không được bán vượt lô. |
| #49 Kiểm lại tư cách bên mua lúc giao và giữ hàng | 3 × 2 → 5 |  | Scope 3: kiểm căn cứ bên mua ở DLV-2 và thêm trạng thái 保留 cho giao dịch. Complexity 2: chuyển trạng thái giữ và giao lại khi căn cứ có hiệu lực trở lại. |
| #50 Chốt ngoại lệ giao thiếu, giao thừa để lô hoàn tất | 3 × 2 → 5 |  | Scope 3: migration Δ-09 kèm logic giao thiếu, giao thừa và điều kiện hoàn tất lô. Complexity 2: nhiều nhánh trạng thái giữa đủ, thiếu, thừa và ngoại lệ đã chốt. |
| #88 Màn hình PA_DELIVERY_RECORD theo spec | 5 × 2 → 8 |  | Scope 5: luồng nhiều màn hình (S17 đến S19) gồm danh sách chờ giao, form giao, form ngoại lệ kèm tệp. Complexity 2: nhiều trạng thái như giao nhiều lần, ngoại lệ và giữ hàng. |
| #51 Kiểm thử tự động 5 tình huống của DELIVERY_RECORD | 2 × 3 → 4 |  | Scope 2: 5 kiểm thử mức hàm cho DELIVERY_RECORD, chạy trong CI. Complexity 3: có tình huống hai kết nối cùng giao đồng thời. |
| #52 Danh mục kiểm tra trước khóa và lưu kết quả kiểm | 3 × 2 → 5 |  | Scope 3: API SET-5 trả danh mục kiểm tra, migration Δ-14 và lưu kết quả cùng lần khóa. Complexity 2: kết quả kiểm phải gắn với thao tác khóa và chặn khóa khi còn dòng lệch. |
| #53 Chặn khóa ngày khi còn giao dịch nháp hoặc chờ xác nhận | 2 × 3 → 4 |  | Scope 2: sửa hàm khóa ngày và bổ sung số giao dịch nháp, chờ xác nhận vào danh mục kiểm tra. Complexity 3: phải xử lý đúng tranh chấp giữa khóa ngày và xác nhận đồng thời. |
| #54 Thuế và trạng thái dòng 精算 | 5 × 2 → 8 |  | Scope 5: hai migration Δ-12, Δ-13, tính thuế khi tạo 精算 và chuyển trạng thái dòng theo điều chỉnh được duyệt. Complexity 2: tỷ lệ thuế theo thời gian hiệu lực và nhiều trạng thái dòng. |
| #55 Màn hình PA_DAY_LOCK theo spec | 3 × 1 → 4 |  | Scope 3: phần kiểm tra, hộp xác nhận khóa và bảng 精算 sau khóa trên PA_DAY_LOCK. Complexity 1: hiển thị theo trạng thái trước, sau khóa và phân quyền đơn giản. |
| #56 Kiểm thử tự động 5 tình huống của DAY_LOCK | 2 × 3 → 4 |  | Scope 2: 5 kiểm thử mức hàm cho DAY_LOCK, chạy trong CI. Complexity 3: một kết nối khóa ngày tranh chấp với một kết nối xác nhận giao dịch. |
| #58 Bảng files và API tải tệp lên FIL-1 | 3 × 2 → 5 |  | Scope 3: migration Δ-10 cho bảng files, API tải lên FIL-1 và đường đọc tệp có kiểm vai trò. Complexity 2: kiểm loại, kích thước, sha256, mã lỗi riêng và chặn truy cập trực tiếp. |
| #89 Lưu 3 năm trực tuyến rồi chuyển lưu trữ lạnh | 3 × 3 → 6 |  | Scope 3: ghi ngày chuyển, job chuyển tệp sang lưu trữ lạnh và thử khôi phục. Complexity 3: di chuyển tệp chứng cứ bằng job nền, cập nhật đường dẫn và bảo đảm khôi phục được. |
| #59 Bắt buộc chứng cứ khi điều chỉnh ảnh hưởng 精算 hoặc giao nhận | 2 × 1 → 3 |  | Scope 2: COR-2 và COR-4 nhận mã tệp trong cùng luồng điều chỉnh. Complexity 1: kiểm tra bắt buộc theo loại điều chỉnh là validation thông thường. |
| #60 Điều chỉnh thuộc tính cho lô và giao nhận | 3 × 2 → 5 |  | Scope 3: migration Δ-11 và nhánh duyệt loại ATTRIBUTE cho lô, giao nhận. Complexity 2: ghi giá trị trước, sau không tạo bù trừ trong khi giữ đúng hành vi điều chỉnh số tiền. |
| #61 Chỉ quyết định khi yêu cầu đang chờ duyệt | 1 × 3 → 2 |  | Scope 1: sửa một hàm quyết định để kiểm trạng thái chờ duyệt. Complexity 3: phải kiểm sau khi khóa dòng để hai người duyệt đồng thời chỉ một thành công. |
| #62 Màn hình PA_CORRECTION_REQUEST theo spec | 5 × 2 → 8 |  | Scope 5: luồng nhiều màn hình gồm form lập yêu cầu, tải tệp, danh sách yêu cầu và bổ sung khi bị trả lại. Complexity 2: form ẩn hiện theo loại và đối tượng cùng nhiều trạng thái yêu cầu. |
| #63 Màn hình PA_CORRECTION_APPROVAL theo spec | 3 × 1 → 4 |  | Scope 3: một màn hình duyệt gồm danh sách chờ, xem chứng cứ/số tiền, phần quyết định và kỳ nhận chênh lệch. Complexity 1: khóa theo người lập, trạng thái chờ bổ sung và vai trò là logic trạng thái/quyền thông thường. |
| #64 Kiểm thử tự động 5 tình huống của CORRECTION_DECIDE | 2 × 2 → 3 |  | Scope 2: 5 kiểm thử mức hàm cho một chức năng CORRECTION_DECIDE, chạy trong CI. Complexity 2: có tình huống hai kết nối cùng duyệt và kỳ đã tính thưởng nên cần thiết kế kiểm thử cẩn thận. |
| #65 Hạn thanh toán theo cấu hình 業務規程 có ngày hiệu lực | 3 × 2 → 5 |  | Scope 3: tra cấu hình 業務規程 theo phiên bản, tính và lưu hạn khi tạo 精算, bỏ số ngày viết cứng. Complexity 2: hiệu lực theo ngày và không tính lại khoản đã tạo tạo ra nhiều trường hợp biên. |
| #66 Xác định khoản đúng hạn | 1 × 1 → 1 |  | Scope 1: một bước so ngày trả với hạn kèm kiểm thử biên. Complexity 1: quyết định giới hạn gồm múi giờ JST và trường hợp chưa trả. |
| #67 Chọn phiên bản tỷ lệ theo 業務日 của từng khoản và cảnh báo khoản không có tỷ lệ | 3 × 2 → 5 |  | Scope 3: tra phiên bản theo từng khoản, API trả số khoản thiếu tỷ lệ và bước xác nhận của người dùng. Complexity 2: chọn phiên bản theo 業務日 và luồng cảnh báo rồi xác nhận có nhiều trường hợp biên. |
| #68 Ngưỡng theo bên và phiên bản tỷ lệ | 1 × 1 → 1 |  | Scope 1: một bước cộng theo bên và phiên bản rồi so ngưỡng. Complexity 1: chỉ có biên bằng ngưỡng và loại khoản trễ hạn. |
| #69 Công thức, thuế và làm tròn | 1 × 1 → 1 |  | Scope 1: một công thức thưởng trong một bước tính. Complexity 1: cần dùng numeric/số nguyên và chỉ làm tròn một lần ở cuối, là quyết định rõ ràng. |
| #70 Dòng chênh lệch DELTA từ điều chỉnh đã duyệt | 3 × 3 → 6 |  | Scope 3: tính DELTA từ bù trừ đã duyệt, đánh dấu đã dùng và đưa vào kỳ nhận. Complexity 3: tính lũy kế theo tỷ lệ và ngưỡng kỳ gốc, có thể tụt dưới ngưỡng và không được sinh trùng. |
| #71 Điều kiện được tính một kỳ và chống tính đồng thời | 2 × 3 → 4 |  | Scope 2: nhiều điều kiện từ chối liên quan trong một hàm tính kỳ, kèm bốn mã lỗi có kiểm thử. Complexity 3: cần khóa chống hai người tính cùng lúc và kiểm tra thứ tự kỳ. |
| #72 Nạp ngày thanh toán từ CSV và màn hình PA_PAYMENT_DATE | 5 × 2 → 8 |  | Scope 5: một luồng trọn vẹn gồm migration Δ-15, API SET-3/SET-4 và màn hình kết quả kiểm cùng lịch sử nạp. Complexity 2: ghi toàn bộ hoặc không ghi và nạp lại không trùng cần xử lý lỗi và trạng thái cẩn thận. |
| #90 Nạp bảng tỷ lệ và ngưỡng do khách cung cấp | 3 × 2 → 5 |  | Scope 3: đối chiếu cấu trúc, nạp phiên bản nháp, xóa dữ liệu demo và đối chiếu kết quả tính. Complexity 2: ánh xạ dữ liệu khách và xóa dữ liệu trên môi trường thật cần cẩn trọng. |
| #73 Màn hình PA_INCENTIVE_RESULT: giải thích từng khoản | 3 × 1 → 4 |  | Scope 3: một màn hình gồm kết quả theo kỳ/bên, mở chi tiết từng khoản và cảnh báo thiếu tỷ lệ. Complexity 1: chủ yếu hiển thị dữ liệu với trạng thái quen thuộc. |
| #74 Làm rõ: bù trừ của kỳ gốc chưa từng tính thưởng, và cách xử lý khi sai tỷ lệ | 1 × 1 → 1 |  | Scope 1: hỏi khách hai điểm thiết kế còn ngỏ và ghi lại quyết định. Complexity 1: công việc làm rõ có phạm vi giới hạn, không có triển khai. |
| #75 Kiểm thử hồi quy 完納奨励金 trên bộ dữ liệu nhiều kỳ | 5 × 2 → 8 |  | Scope 5: hồi quy cấp tính năng trên bộ dữ liệu ba kỳ, kết hợp nhiều biến và 6 tình huống tối thiểu, chạy CI. Complexity 2: phải lập kết quả mong đợi bằng bảng tính tay cho trạng thái lũy kế qua các kỳ. |
| #76 Chặn lần đổi tỷ lệ thứ 5 trong năm trước khi duyệt | 3 × 2 → 5 |  | Scope 3: migration Δ-16, đếm phiên bản đã duyệt trong năm khi duyệt và ghi lý do ngoại lệ vào nhật ký. Complexity 2: có biên lần thứ 4/5, nhánh ngoại lệ và trạng thái chờ duyệt. |
| #77 Màn hình PA_RATE_VERSION theo spec | 3 × 1 → 4 | **4** | **Issue mẫu (điểm giữa): học viên giữ nguyên.** Nhận định của skill: Scope 3: màn hình gồm danh sách phiên bản, form soạn, lịch sử/quay lại và số lần đã đổi. Complexity 1: kiểm ngày hiệu lực tương lai và trạng thái phiên bản là xử lý thông thường. |
| #78 Màn hình PA_RATE_APPROVAL theo spec | 2 × 1 → 3 |  | Scope 2: một màn hình duyệt với bảng so sánh hai phiên bản và ô lý do. Complexity 1: hiển thị có điều kiện và phân quyền (người soạn, APPROVER) ở mức thông thường. |
| #79 Kiểm thử RATE_DECIDE: 5 tình huống và duyệt qua giao diện | 3 × 1 → 4 |  | Scope 3: 5 kiểm thử mức hàm và một kịch bản giao diện, chạm cả hàm và UI. Complexity 1: kiểm thử luồng duyệt có trạng thái nhưng theo mẫu quen thuộc. |
| #80 Chọn và dựng nền tảng lịch chạy nền | 3 × 3 → 6 |  | Scope 3: so sánh phương án, viết ADR và dựng job mẫu có thử lại, cảnh báo. Complexity 3: phải suy luận về xử lý nền, đúng giờ JST, thử lại và giám sát khi chọn nền tảng. |
| #81 EV2: báo cáo ngày sau khi khóa | 3 × 3 → 6 |  | Scope 3: job sinh báo cáo, chạy lại theo ngày, ghi giờ kết thúc và cảnh báo. Complexity 3: xử lý nền có tính lặp lại được, thử lại 3 lần và hạn 11:00 JST. |
| #82 EV3: thông báo trong ứng dụng và email | 5 × 3 → 10 |  | Scope 5: bảng và hàng đợi, gửi email, thông báo trong ứng dụng theo vai trò cho 4 loại sự kiện. Complexity 3: xử lý nền, thử lại, hàng đợi lỗi và không chặn nghiệp vụ. |
| #83 EV4: xuất dữ liệu kế toán theo lô và số lần xuất | 3 × 3 → 6 | **6** | **Issue mẫu (độ tin cậy thấp nhất): học viên giữ nguyên.** Nhận định của skill: Scope 3: migration Δ-18 và luồng ACC-1 sinh CSV có xuất lại. Complexity 3: giữ mã lô, tăng số lần, xử lý lỗi và hợp đồng tệp với hệ thống kế toán của khách. |
| #84 Spike EV5: hàng đợi trên tablet khi mất mạng | 3 × 3 → 6 |  | Scope 3: bản thử lưu và gửi lại phiếu trên tablet, danh sách xung đột, báo cáo và ước lượng. Complexity 3: đồng bộ ngoại tuyến, khóa chống trùng và xử lý xung đột. |
| #2 Làm rõ Q-26: danh mục điều kiện gỡ tạm dừng cho 仲卸 | 2 × 1 → 3 |  | Scope: soạn câu hỏi, theo dõi trả lời, cập nhật spec và dữ liệu khởi tạo danh mục. Complexity: hai phương án xác nhận điều kiện, quyết định có giới hạn. |
| #14 Làm rõ Q-27: 再審査 của 売買参加者 đang tạm dừng | 1 × 1 → 1 | **2** | **Issue mẫu (điểm thấp nhất): học viên sửa từ 1 thành 2; lý do của học viên: ✍ _(học viên điền)_.** Nhận định của skill: Scope: một câu hỏi về 再審査 và cập nhật một bảng trạng thái nếu khác giả định. Complexity: quyết định có giới hạn về nhánh chuyển trạng thái. |
| #15 Làm rõ Q-28: hàng bị giữ đến lúc khóa ngày | 1 × 1 → 1 |  | Scope: làm rõ một câu hỏi về hàng bị giữ và nêu tác động; thay đổi trạng thái sẽ tách issue mới. Complexity: phân tích tác động có giới hạn lên DAY_LOCK và 精算. |
| #16 Làm rõ Q-04: ma trận phê duyệt và tách người lập, người duyệt | 2 × 1 → 3 |  | Scope: bốn giả định, một bảng thao tác × vai trò × số cấp và dữ liệu khởi tạo ma trận. Complexity: quyết định phân quyền thông thường, có giới hạn. |
| #17 Làm rõ Q-06, Q-07, Q-08: hạn thanh toán, bảng tỷ lệ, thuế, tệp kế toán | 2 × 1 → 3 |  | Scope: thu thập bốn nhóm thông tin (hạn thanh toán, tỷ lệ, thuế, tệp kế toán) và rà các issue đang chờ. Complexity: thu thập và đối chiếu thông thường. |
| #18 Làm rõ Q-10, Q-16: nghiệp vụ khi mất mạng và luồng tranh chấp | 2 × 1 → 3 |  | Scope: hai chủ đề (mất mạng và tranh chấp) cùng một quyết định về EV5. Complexity: hỏi và ghi nhận quyết định có giới hạn. |
| #19 Lập kế hoạch spec cho 22 mã màn hình chưa chi tiết hóa | 2 × 1 → 3 |  | Scope: phân nhóm 22 mã màn hình, đề xuất thứ tự, người viết và tạo issue cho nhóm đầu. Complexity: lập kế hoạch thông thường, không gồm viết spec. |
| #91 Kịch bản chấp nhận AC1 đến AC8 chạy tự động | 5 × 2 → 8 |  | Scope 5: 8 kịch bản chấp nhận đi qua nhiều màn hình và chạy trong CI. Complexity 2: cần thiết kế dữ liệu và trạng thái xuyên suốt một 業務日. |
| #85 Kế hoạch triển khai và hoàn nguyên | 5 × 3 → 10 |  | Scope 5: kế hoạch phát hành theo đợt cho Δ-01 đến Δ-18 và một lần diễn tập. Complexity 3: phải suy luận thứ tự migration, hoàn nguyên và điểm không hoàn nguyên được. |
| #92 Kiểm thử tải theo yêu cầu phi chức năng | 5 × 3 → 10 | **10** | **Issue mẫu (điểm cao nhất): học viên giữ nguyên.** Nhận định của skill: Scope 5: kịch bản tải cho ba luồng, đo đạc và báo cáo điểm nghẽn. Complexity 3: mô phỏng đồng thời và kiểm chứng không bán vượt lô. |

## 3. Cách quy ra giờ

**Cách chọn.** Một hệ số duy nhất: 1 SWP ≈ 3.5 giờ. Giờ ước lượng = SWP × 3.5.

**Vì sao.** LAB-1 tính 1 ngày công là 7 giờ. Chưa có velocity thật, nên hệ số được đặt để một issue 2 SWP tương ứng một ngày công, tức issue nhỏ nhất có nghĩa là nửa ngày. Hệ số này là giả định (H-02 trong [PREMISE.md](PREMISE.md)), không phải số đo.

**Quy tắc cụ thể, áp dụng nhất quán.**

1. Chỉ issue được chấm trực tiếp mới có giờ. Epic và issue cha không có giờ riêng.
2. Mọi issue dùng cùng hệ số, kể cả issue làm rõ và issue kiểm thử. Không chỉnh tay giờ của từng issue.
3. Giờ gồm cả viết code, kiểm thử của chính issue đó và xem code. Không gồm họp, quản lý và thời gian chờ khách.
4. Sau Sprint 1 hệ số phải được tính lại từ số liệu thật: giờ thật của các issue đã xong chia cho SWP của chúng. Sprint 1 ở đây là giả lập nên chưa tính lại được.

## 4. Tổng theo epic

| Epic | Số issue | Tổng SWP | Tổng giờ | Ghi chú |
|---|---|---|---|---|
| #3 Nền tảng, bảo mật và khung kiểm thử | 7 | 37 | 129.5 | MFA chiếm 10 SWP |
| #4 Tư cách bên tham gia (許可・承認) | 10 | 43 | 150.5 | 4 sub-issue của hàm chuyển trạng thái |
| #5 Tiếp nhận và đánh giá lô | 4 | 19 | 66.5 | Thêm bước công khai lô |
| #6 Giao dịch 相対取引 và せり | 7 | 40 | 140 | Migration trạng thái giao dịch chiếm 10 SWP |
| #7 Giao nhận | 4 | 22 | 77 |  |
| #8 Khóa ngày và 精算 | 5 | 25 | 87.5 | Thuế của 精算 chờ khách trả lời |
| #9 Điều chỉnh sau khóa | 8 | 36 | 126 |  |
| #10 完納奨励金 (tiền thưởng thanh toán đủ hạn) | 12 | 49 | 171.5 | Mỗi biến của quy tắc một issue |
| #11 Phiên bản tỷ lệ | 4 | 16 | 56 |  |
| #12 Tích hợp và chạy nền | 5 | 34 | 119 | Phần lớn chờ câu trả lời của khách; điểm có thể đổi |
| #1 Làm rõ với khách và thiết kế còn thiếu | 7 | 18 | 63 | Việc làm rõ, không phải code |
| #13 Kiểm thử chấp nhận và phát hành | 3 | 28 | 98 | Kịch bản chấp nhận, kiểm thử tải, kế hoạch triển khai |
| **Tổng** | **76** | **367** | **1284.5** | |

## 5. So với LAB-1

Số LAB-1 là ngày công trước dự phòng trong WBS, đổi ra giờ với 1 ngày = 7 giờ. Hai bên không cùng phạm vi, nên cột "Chênh" chủ yếu cho thấy phần nào backlog chưa phủ, không cho thấy LAB-1 ước lượng thừa.

| Phần | LAB-1 | LAB-5 | Chênh | Vì sao |
|---|---|---|---|---|
| Toàn bộ thiết kế chi tiết, lập trình, unit test (hạng mục 3 của WBS) | 5,635 giờ (805.05 ngày công) | 1284.5 giờ (367 SWP) | -4,351 giờ | Ba lý do. (1) LAB-1 tính làm từ đầu cho 43 màn hình; backlog chỉ tính khoảng cách từ prototype tới thiết kế đích của 13 màn hình (PREMISE D-01, D-03). (2) LAB-1 gồm cả thiết kế chi tiết; ở đây thiết kế đã xong ở LAB-4. (3) Hệ số 3.5 giờ/SWP chưa được kiểm bằng số thật (H-02) |
| 完納奨励金 (FT-09-01 đến FT-09-03) | 325 giờ (46.4 ngày công) | 172 giờ (49 SWP) | -153 giờ | Luồng tính cơ bản đã chạy ở prototype. Phần thêm so với LAB-1: nạp bảng tỷ lệ của khách (PREMISE C-04) và cảnh báo khoản không có tỷ lệ (C-01) |
| Căn cứ tham gia và kiểm tư cách (FT-02-02, FT-02-03) | 187 giờ (26.7 ngày công) | 150 giờ (43 SWP) | -36 giờ | LAB-1 chưa tính luồng yêu cầu, điều kiện và quyết định; LAB-4 thêm phần này, nên tỷ lệ còn lại cao hơn các phần khác |
| 相対取引: tạo và xác nhận (FT-04-01, FT-04-02) | 309 giờ (44.1 ngày công) | 140 giờ (40 SWP) | -169 giờ | Số LAB-5 gồm cả màn hình せり. Prototype đã có tạo và xác nhận; việc còn lại là vòng đời nháp, chờ xác nhận và quy tắc cặp |
| Phiên bản tỷ lệ (FT-10-01 đến FT-10-03) | 295 giờ (42.2 ngày công) | 56 giờ (16 SWP) | -239 giờ | Prototype đã có phiên bản, duyệt và quay lại. Còn lại là chặn lần đổi thứ 5 và hai màn hình theo spec |
| Kiểm thử, di trú, UAT, chuyển đổi, quản lý dự án (hạng mục 4 đến 8) | 3,221 giờ (460.2 ngày công) | 98 giờ (28 SWP, chỉ #13) | không so được | Backlog chỉ có kịch bản chấp nhận, kiểm thử tải và kế hoạch triển khai. Di trú, UAT, đào tạo và quản lý dự án không được LAB-4 thiết kế nên chưa có issue |

**Đọc bảng này thế nào.** Tổng 1284.5 giờ không phải là ước lượng mới cho cả dự án. Nó là phần việc đã đủ thiết kế để chia. Ước lượng LAB-1 vẫn là con số cho toàn phạm vi cho đến khi 22 mã màn hình còn lại có spec.
