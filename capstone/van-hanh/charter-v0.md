# Charter quản trị dữ liệu CaseCo · v0 · Nhóm VNairline

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

> Nguồn Ngày 2–5: Charter Checkpoint 1 của nhóm XuSo36 (thành viên `buiquyanh9-ai`, `hoangngochieu10012000`), [bản lưu Ngày 5](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/capstone/van-hanh/charter-v0.md), kế thừa qua [Charter Ngày 6 nhóm lipo](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY06-lipo-PrivacyLaw/blob/main/capstone/van-hanh/charter-v0.md).

Bảng RACI 5 quyết định chép nguyên văn từ [lab hội đồng Ngày 2](https://github.com/mynameduyjob/K5-L3-Track5-Day02-Nhom2-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) (fork Nhóm 2).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | I | A | C | I | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | I | C | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | C |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | I | I | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Glossary & catalog

- **Owner chương trình catalog (chức danh):** Trưởng khối Vận hành điều phối catalog nghiệp vụ; Owner từng trường là chức danh nghiệp vụ nêu trong catalog, không phải nhóm kỹ thuật.
- **Baseline độ phủ đủ ba thuộc tính:** 11/11 dòng catalog đủ cả ba (owner 11/11 · mô tả đã duyệt 11/11 · dữ liệu cá nhân 11/11), đo bằng `python3 -m labkit` trên [fork Ngày 3](https://github.com/hoangngochieu10012000/K5-L3-Track5-DAY03-tudaitoinhan-MetadataCatalog/blob/main/capstone/catalog/README.md), chạy lại ngày 2026-12-04.
- **Mục tiêu sau 90 ngày:** Đề xuất 100% dòng catalog có đủ ba thuộc tính và được Owner xác nhận; theo dõi thêm tỷ lệ mẫu mô tả được Owner duyệt để tránh chỉ điền đủ ô. Đây là mục tiêu đề xuất, chưa phải kết quả đo.
- **Quy tắc mô tả do AI viết:** Gắn nhãn bản nháp, lưu nguồn và phiên bản; Steward kiểm tra với dữ liệu nguồn, Owner nghiệp vụ duyệt nội dung và trạng thái trước khi xuất bản. Không coi nội dung AI tạo là định nghĩa đã duyệt.
- **Luồng duyệt thuật ngữ:** Steward đề xuất thuật ngữ và định nghĩa; Owner nghiệp vụ liên quan duyệt; chỉ trạng thái `Đã duyệt` mới được dùng làm định nghĩa chuẩn, còn bản nháp/tranh luận phải ghi trạng thái và người chịu trách nhiệm.
- **Nhịp rà catalog và glossary:** Hàng quý và khi có thay đổi nguồn, quy trình nghiệp vụ hoặc định nghĩa chỉ số; lưu người rà, ngày rà và quyết định.
- **Nguy cơ làm đẹp chỉ số:** Có thể tăng độ phủ bằng mô tả rỗng hoặc đánh dấu dữ liệu cá nhân sai. Chặn bằng kiểm tra mẫu nội dung, đối chiếu trường nguồn, ghi lịch sử thay đổi và chỉ tính thuộc tính đã được Owner duyệt.

## Lineage và chất lượng dữ liệu

- **Owner chương trình chất lượng dữ liệu (chức danh):** Trưởng khối Tài chính theo phân công chương trình trong bài lab.
- **CDE trọng yếu và số quy tắc của mỗi CDE:** [15 thẻ](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md) gồm giá cước 3; trạng thái 2; mã tài xế 2; mã chuyến 1; thời điểm ghi nhận 2; thời điểm kết thúc 1; kênh 1; đơn vị thanh toán 1; khóa chuyến trong thanh toán 1; khóa thanh toán 1. Mỗi mã có một SELECT và một dòng SLA. DQ-R10 chỉ đo accuracy theo giả định nguồn đối soát độc lập đã được nghiệp vụ chấp nhận; trước đó chỉ là phép phát hiện chênh lệch.
- **Mức sự cố 1/2/3 và SLA khoanh vùng:** Khung 2/8/24 giờ liên tục áp dụng trong bài lab theo [skill sự cố](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/skills/caseco-dq-incident/SKILL.md). [sla.csv](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/sla.csv) có 15 dòng tương ứng thẻ/SQL; mức, thời hạn và hành động của từng mã được ghi cụ thể trong bảng SLA. Khoanh vùng khác thời hạn sửa xong; không đặt lại mốc phát hiện khi đổi mức.
- **Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao:** Chặn DQ-R01/R03/R04/R05/R07/R09/R10/R12/R15 vì ảnh hưởng khóa, phân loại hoặc số tiền/đặc trưng được tổng hợp. Cảnh báo DQ-R02/R06/R08/R11/R13/R14 để Owner đánh giá giả định và phạm vi trước xử lý. Cảnh báo vẫn phải được ghi nhận, không đồng nghĩa chấp nhận giá trị đúng. Áp dụng trong phạm vi và theo các giả định của từng thẻ; thay đổi phạm vi phải được rà lại trước khi chạy.
- **Lineage cột và thay đổi nguồn nguy hiểm nhất:** [Lineage](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md) ghi cạnh DIRECT/INDIRECT tới hai bảng cuối. Kịch bản đổi đơn vị thanh toán minh họa nguy cơ kiểm kiểu vẫn đạt nhưng tổng doanh thu sai; chưa xếp hạng thay đổi nguy hiểm nhất khi thiếu đánh giá tác động được nhóm duyệt.
- **Hợp đồng với bên cung cấp:** [Hợp đồng dự thảo](https://github.com/buiquyanh9-ai/K5-L3-Track5-DAY04-2A202603969-BuiDinhQuyAnh-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md) ghi kiểu, đơn vị, miền và liên kết quy tắc cho sáu cột. Thiết kế yêu cầu báo trước 7 ngày; đây là nội dung hợp đồng của bài lab, không phải chứng nhận đã ký với bên cung cấp.
- **Chi phí một lỗi theo quy tắc 1-10-100:** Ví dụ giả định: phát hiện sai quy ước tiền ngay lúc nhận dữ liệu có chi phí cơ sở C; phát hiện sau khi tổng hợp phải sửa dữ liệu và tính lại có thể tốn 10C; phát hiện sau khi quyết định kinh doanh đã dùng báo cáo có thể tốn 100C. Đây là minh họa tỷ lệ, không phải chi phí CaseCo đã đo. Ước lượng minh họa C = 100.000 VND công kiểm tra tại nguồn; sửa sau tổng hợp 1.000.000 VND; để lọt tới quyết định 10.000.000 VND. Đây là giả định so sánh, không phải chi phí đã đo; phải kiểm chứng trước khi dùng ngân sách.
- **Kết quả do trợ lý AI nháp được duyệt thế nào:** Dự thảo phải ghi nguồn/công cụ, phiên bản và giả định. Người học đối chiếu thẻ với Owner đã xác nhận, SQL với phạm vi/ngưỡng, sự cố với dữ kiện và log. Chỉ ghi kiểm thử Đạt khi có đầu ra và dấu vết tương ứng; không tự biến giả thuyết thành nguyên nhân gốc. Kiểm thử skill ở phòng thử ngoài repo; kiểm tra hình thức bằng labkit không thay cho duyệt nội dung.
- **Nhịp rà quy tắc và ngưỡng:** Rà hàng tuần và ngay khi thay đổi nguồn trong kế hoạch bài lab. Bản nháp yêu cầu đánh giá lại khi nguồn đổi schema, đơn vị, danh mục hoặc định nghĩa đặc trưng; lưu phiên bản và kết quả trước/sau. Owner chương trình điều phối và lưu bằng chứng rà soát; lịch trong kế hoạch không được coi là bằng chứng đã vận hành.

## Phân loại, truy cập và vòng đời

- **Bốn lớp và xử lý tối thiểu:** `CONG_KHAI` chỉ công bố bản đã duyệt; `NOI_BO` chỉ dùng trong hệ thống CaseCo và chia sẻ theo vai trò; `MAT` giới hạn theo mục đích, che hoặc token khi phân tích; `HAN_CHE` mã hóa khi lưu/truyền, mặc định không cấp và chỉ truy cập ngoại lệ có ticket, đúng ca, đúng mục đích. Không đưa dữ liệu `MAT`/`HAN_CHE` hoặc dữ liệu cá nhân lên trợ lý AI công cộng; chỉ dùng bản đã loại bỏ dữ liệu cá nhân và được duyệt theo chính sách.
- **Quan hệ với phân loại pháp lý:** Lớp nội bộ đo mức bảo vệ, không thay thế phân loại theo luật. Một trường `MAT` hay `HAN_CHE` có thể chứa dữ liệu cá nhân cơ bản hoặc nhạy cảm; `CONG_KHAI` không tự động làm dữ liệu cá nhân thành vô danh. Việc dữ liệu quan trọng/cốt lõi áp dụng cần Pháp chế đánh giá riêng theo phạm vi và tiêu chí pháp luật, không suy ra chỉ từ lớp nội bộ.
- **Duyệt trường mới:** Owner nghiệp vụ đề xuất lớp và mục đích; Steward cùng DPO rà soát dữ liệu cá nhân/căn cứ, Chủ tịch hội đồng dữ liệu phê duyệt trường `HAN_CHE` hoặc bất đồng. Đề xuất vận hành: hoàn tất trước khi thu thập hoặc đưa vào dùng; chưa có SLA thời gian được nhóm xác nhận.
- **Kiểm soát trạng thái phân loại:** Ma trận cấp `HAN_CHE` cho một số vai trò theo ticket và mục đích. Quy tắc mặc định từ chối, điều kiện ABAC và rà quyền định kỳ nêu trên là biện pháp giảm rủi ro; việc triển khai phải hạn chế theo từng trường, vì cấp quyền theo cả lớp có thể rộng hơn nhu cầu tối thiểu.
- **Mô hình truy cập:** RBAC kết hợp ABAC theo [ma trận truy cập](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/ma-tran-truy-cap.csv). Ví dụ: tổng đài viên chỉ tra cứu chat `HAN_CHE` khi có `co_ticket`, `trong_ca` và mục đích `tra_cuu_khieu_nai`.
- **Duyệt quyền Hạn chế và rà soát:** Owner nghiệp vụ duyệt theo ticket, mục đích và thời hạn; Chủ tịch hội đồng dữ liệu phê duyệt ngoại lệ/chính sách. Đề xuất rà quyền hàng quý và ngay khi đổi vai trò hoặc kết thúc ticket; chưa có nhật ký vận hành trong repo để xác nhận đã thực hiện.
- **Bảo vệ theo lớp:** Mọi lớp truyền qua kết nối mã hóa và lưu theo kiểm soát truy cập; `CONG_KHAI` dùng dữ liệu đã duyệt, `NOI_BO` giới hạn tài khoản nội bộ, `MAT` mã hóa và che/token khi hiển thị/phân tích, `HAN_CHE` mã hóa khóa quản lý tập trung, hiển thị đầy đủ chỉ theo phê duyệt và phân tích trên dữ liệu token hóa/giả danh khi phù hợp. Mã hóa không thay thế kiểm soát quyền.
- **Quản lý khóa:** Custodian Data Engineering/IT giữ khóa token và khóa mã hóa trong KMS/vault được kiểm soát, tách quyền khỏi người nhận dữ liệu; khóa không lưu trong repo. Dùng biến `CASECO_KHOA_TOKEN` cho bài lab; khóa mẫu chỉ để minh họa, không dùng vận hành.
- **Lưu giữ, xóa và legal hold:** Theo [lịch lưu giữ](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/lich-luu-giu.csv); Owner nghiệp vụ ký lệnh xóa sau khi Pháp chế xác nhận hết nghĩa vụ/hold, Custodian thực thi và lưu audit log/biên bản tại kho hồ sơ Governance/Pháp chế. Pháp chế đặt lệnh giữ; chỉ Pháp chế phối hợp Chủ tịch hội đồng dữ liệu gỡ bằng văn bản khi vụ việc kết thúc hợp lệ.
- **Câu hỏi chờ Pháp chế:** Nghị định 53/2022/NĐ-CP, Điều 27 khoản 3 có yêu cầu lưu nhật ký đăng nhập nội bộ CaseCo tối thiểu 12 tháng không, và có cần điều chỉnh lịch `log_dang_nhap` hiện tại không?

## Bảo vệ dữ liệu cá nhân

> Nguồn: fork Ngày 6 của `ZuyNoNguyen` · [K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw](https://github.com/ZuyNoNguyen/K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw)

- **Cơ sở pháp lý cho ba hoạt động xử lý chính** (Luật 91/2025, Điều 9 hoặc Điều 19):
  1. Ghép tài xế, tính cước và vận hành chuyến đi: `THOA_THUAN` (Điều 19 khoản 1 điểm d).
  2. Lưu trữ hóa đơn điện tử và chứng từ thanh toán: `LUAT_KHAC` (Điều 19 khoản 1 điểm đ, theo Luật Kế toán 88/2015 Điều 41).
  3. Gửi SMS tiếp thị, tạo tệp quảng cáo và huấn luyện mô hình gợi ý điểm đến: `DONG_Y` (Điều 9).
- **Xin, lưu bằng chứng và cho rút lại sự đồng ý:**
  - Xin đồng ý riêng cho từng mục đích bằng ô chưa tick sẵn (như Màn hình B); trước khi tick, thông báo rõ loại dữ liệu, mục đích, bên nhận và cách rút.
  - Không ép đồng ý mới được đặt xe.
  - Lưu nhật ký bằng chứng gồm mã người dùng, thời điểm, phiên bản nội dung thông báo.
  - Cho tắt, rút lại ngay trong Cài đặt ứng dụng, dễ như lúc bật.
- **Quy trình yêu cầu của chủ thể** ([ban-do-muc-dich.csv](https://github.com/ZuyNoNguyen/K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw/blob/main/ngay-06/ban-do-muc-dich.csv)):
  - Kênh nhận: mục Quyền riêng tư trên app, tổng đài và email `dpo@caseco.vn`.
  - Xác minh: qua tài khoản đăng nhập hoặc OTP trước khi xử lý.
  - Owner chịu hạn: **Giám đốc Vận hành Khách hàng**, theo dõi hạn trên toàn bộ hệ thống và bản sao trong bản đồ mục đích (kể cả bản sao phát hiện qua lineage).
  - Thời hạn theo Nghị định 356 Điều 5: phản hồi trong **2 ngày làm việc**; thực hiện trong **10/15 ngày** (xem, sửa, cung cấp), **15/20 ngày** (rút đồng ý, phản đối, hạn chế), **20/30 ngày** (xóa; `he_thong_ke_toan` giữ lại theo luật).
- **Các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ:**
  1. App khách: `danh_sach_quang_cao` (nền tảng quảng cáo nước ngoài) và `sao_luu` (đám mây Singapore).
  2. FaceCheck/SafeScore: `app_tai_xe → facecheck_sg` (API FaceCheck Singapore) và `kho_tai_xe → sao_luu_cloud_sg` (Singapore).
  3. `app_tai_xe → sdk_phan_tich_ben_thu_ba`: chưa rõ vị trí máy chủ, đề xuất gỡ bỏ.
  - Tình trạng: đang lập Hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu 09 kèm 01a/01b, Nghị định 356 Điều 18) để nộp A05 – Bộ Công an đúng hạn 60 ngày (Luật 91 Điều 20); có lộ trình đưa sao lưu về vùng Việt Nam.
- **DPIA đã làm, kết luận, rủi ro còn lại và người ký:**
  - FaceCheck và SafeScore ([dpia.md](https://github.com/ZuyNoNguyen/K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw/blob/main/ngay-06/dpia.md)): **`CHAP_NHAN_CO_DIEU_KIEN`**, 6 điều kiện bắt buộc trước khi triển khai; rủi ro còn lại cao nhất mức 3/9 do bản chất sinh trắc học; người ký: Giám đốc Vận hành Tài xế và DPO.
  - Chia sẻ lịch sử chuyến với đối tác bảo hiểm ([dpia-nhap.md](https://github.com/ZuyNoNguyen/K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw/blob/main/capstone/dpia-nhap.md)): **`DUNG`** phương án chia sẻ dữ liệu thô/Excel.
- **Kỹ thuật tăng cường quyền riêng tư** ([khai-quat.json](https://github.com/ZuyNoNguyen/K5-L3-Track5-Day06-2A202603575-NguyenKhanhDuy-PrivacyLaw/blob/main/ngay-06/khai-quat.json)):
  - Khái quát hóa thuộc tính gần định danh: bảng mẫu 12 dòng đạt k ≥ 3.
  - Tập công bố lớn: mục tiêu k ≥ 5, l ≥ 2, tỷ lệ bỏ dòng ≤ 5%.
  - Luôn kiểm tra **l-đa dạng** để tránh lộ thông tin nhạy cảm theo nhóm đồng nhất; chỉ chia sẻ dữ liệu tổng hợp khi không cần định danh cá nhân.
- **Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm:**
  - **Trưởng bộ phận Pháp chế và Tuân thủ (DPO)** là đầu mối (`dpo@caseco.vn`).
  - Tiếp nhận báo cáo sự cố từ nội bộ và bên xử lý trong 24 giờ.
  - Thông báo chủ thể bị ảnh hưởng trong **72 giờ** với dữ liệu nhạy cảm, vị trí, sinh trắc.
  - Báo cáo A05 theo Mẫu 08; lưu hồ sơ vi phạm tối thiểu **5 năm** (Nghị định 356 Điều 28–29).

## Quản trị AI

**Trạng thái: hoàn thiện nội dung bài nộp Ngày 7.** Các ngưỡng là yêu cầu quản trị đề xuất, chưa phải kết quả mô hình đã đạt hoặc phê duyệt vận hành.

- **Danh mục và ưu tiên:** [Danh mục AI](../khung-ai/danh-muc-ai.csv) có 14 hệ thống/công cụ, gồm 10 hệ thống AI và 4 quy tắc cố định không phải AI. Có 7/10 hệ thống AI tác động nội bộ CAO (A05, A08, A10, A11–A14), trong đó 4 shadow AI (A11–A14). A07 tác động CAO nhưng không phải AI nên không tính vào số AI. Theo [risk register](../../ngay-07/risk-register.csv), ưu tiên chặn phơi lộ dữ liệu ở A11 và A12 (R03, R04 cùng điểm 20), đồng thời giữ cổng không phát hành DriverFast khi chưa kiểm định (R01 điểm 20, R02 điểm 16). Tiếp theo xử lý A06, A13, A14 (điểm 16) và A05 (điểm 15); A08 điểm 12 vẫn cần kiểm soát minh bạch và khiếu nại. Owner từng hệ thống chịu trách nhiệm thực hiện; mức THAP theo luật không loại bỏ yêu cầu quản trị nội bộ.
- **Dùng lại quản trị dữ liệu:** Theo [vòng đời AI](../../ngay-07/vong-doi.csv), K6–K7 kiểm mục đích và tác động từ DINH_HINH; K1–K4 cùng K6 kiểm nguồn gốc, chất lượng, phân loại, quyền và căn cứ tại DU_LIEU. K1–K2 theo tới XAY_DUNG để tái lập phiên bản; K4 và K7 rà quyền cùng DPIA tại TRIEN_KHAI; K5 và K8 quản lý bản sao, yêu cầu chủ thể và bằng chứng xử lý tới THU_HOI.
- **Kiểm soát mới riêng cho AI:** M1 tại KIEM_DINH là cổng duyệt theo Y1 và Y3, dùng tập độc lập và nhãn nghiệp vụ được rà thay vì mặc nhiên lấy nhãn tuyển dụng cũ làm chân lý. M2 tại GIAM_SAT rà hàng tuần chất lượng đầu vào và tỷ số duyệt theo nhóm; khi vi phạm Y1 hoặc Y3 thì dừng khuyến nghị tự động, chuyển xét thủ công và ghi sự cố. Nếu nhóm chưa đủ 30 hồ sơ hoặc không tính được tỷ số thì chưa xác nhận đạt; owner yêu cầu bổ sung bằng chứng. Đánh giá trôi dạt bằng phân bố đặc trưng và tỷ lệ thiếu theo thời gian; chưa tự đặt ngưỡng trôi dạt khi chưa có baseline được duyệt.
- **Datasheet bắt buộc:** Mỗi phiên bản dữ liệu phải có [datasheet](../../ngay-07/datasheet.md) đủ nguồn, quyền dùng, thành phần, nhãn, mục đích cấm, phân phối và bảo trì trước khi được huấn luyện. Trưởng phòng Tuyển dụng Tài xế chịu trách nhiệm dữ liệu và duyệt datasheet; DPO rà mục đích và quyền chủ thể; Custodian thực thi lọc và phân quyền. Kết luận CHUA_DUNG_DUOC thì không huấn luyện; DUNG_CO_DIEU_KIEN chỉ được dùng đúng phạm vi và sau khi đáp ứng điều kiện tương ứng với bước huấn luyện hoặc phát hành. Datasheet hiện kết luận DUNG_CO_DIEU_KIEN trên 977 hồ sơ S1B_APP sau khi loại 23 hồ sơ phản đối. Y6 phải đạt trước huấn luyện; Y1–Y5 phải có bằng chứng phù hợp trước phát hành. Chưa có kết quả kiểm định mô hình nên chưa phê duyệt vận hành.
- **Thuộc tính được bảo vệ và biến đại diện:** Tuổi, giới tính và hôn nhân chỉ giữ riêng ở KIEM_DINH, không xuất vào đặc trưng. Theo [quyết định thuộc tính](../../ngay-07/quyet-dinh-thuoc-tinh.csv), khu vực cũng giữ để kiểm định; bỏ họ tên, thiết bị và tạm bỏ số năm kinh nghiệm do cơ chế thiếu dữ liệu khác nhau theo nhóm. Khóa hồ sơ chỉ để nối kiểm định và truy vết, không làm đặc trưng; quyền đọc kho kiểm định cấp riêng theo mục đích và có nhật ký.
- **Bốn yêu cầu kiểm được:** [Y1–Y4](../../ngay-07/yeu-cau-kiem-duoc.csv) là ngưỡng đề xuất của bài lab, chưa phải kết quả mô hình đã đạt. Y1: tỷ số duyệt min/max >= 0.80 trên từng thuộc tính và ít nhất 30 hồ sơ mỗi nhóm, Trưởng phòng Tuyển dụng Tài xế kiểm mỗi phiên bản. Y2: 100% từ chối có lý do truy vết cùng kênh xem lại và 0 lý do dựa trên thuộc tính được bảo vệ, cùng owner kiểm mỗi quyết định. Y3: tỷ lệ duyệt sai không tăng so với xét thủ công và 100% ca đầu vào lỗi chuyển thủ công, Giám đốc Vận hành Tài xế kiểm mỗi phiên bản. Y4: 100% hồ sơ có người duyệt cùng log và 100% yêu cầu xem lại được kết luận trong 3 ngày làm việc, Giám đốc Vận hành Tài xế rà hàng tuần. Y5 bổ sung rà nhãn kiểm định độc lập và tỷ số duyệt theo tuổi/khu vực >= 0.80; Y6 yêu cầu 100% đặc trưng đúng danh sách duyệt, 0 cột cấm và V < 0.20 cho đặc trưng phân loại cùng chỉ báo thiếu được xét. Trưởng phòng Tuyển dụng Tài xế kiểm Y5–Y6 mỗi phiên bản. Đây là điều kiện cần kiểm chứng, chưa phải kết quả đã đạt.
