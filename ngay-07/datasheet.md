# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** VNairline
**Phiên bản tập dữ liệu:** v1.0 (nguồn giữ lại: S1B_APP, 977 hồ sơ, ngày lập 08/12/2026)

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Tập dữ liệu được lập để huấn luyện mô hình DriverFast nhằm rút ngắn thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày. Dự án do CaseCo đặt bài toán nghiệp vụ và đầu tư nguồn lực triển khai nội bộ.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình hỗ trợ đưa ra quyết định duyệt hoặc từ chối hồ sơ ứng tuyển tài xế trên nền tảng CaseCo. Kết quả tác động trực tiếp đến ứng viên lái xe và quy trình xét duyệt của bộ phận Tuyển dụng CaseCo.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế gồm thông tin định danh, nhân khẩu học, khu vực, phương tiện, kinh nghiệm, lịch sử vi phạm, điểm bài test và nhãn kết quả. Từ 2.600 hồ sơ ban đầu across 4 nguồn, sau khi lọc nguồn và loại 23 hồ sơ phản đối còn 977 hồ sơ từ S1B_APP.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Theo giới tính, Nam chiếm 88% (855 hồ sơ) và Nữ chiếm 12% (122 hồ sơ, dưới 15%); theo tuổi, nhóm 30–39 chiếm 43% (418), <30 chiếm 27% (262), 40–49 chiếm 26% (257) và 50+ chiếm 4% (40, dưới 15%); theo khu vực, nội thành 44% (427), ngoại thành 37% (358) và tỉnh lân cận 20% (192). Tỷ số tỷ lệ duyệt thấp nhất/cao nhất dưới ngưỡng 0,8 xuất hiện ở nhóm tuổi (`0,77` giữa nhóm 50+ [42%] và 30–39 [55%]) và khu vực (`0,66` giữa tỉnh lân cận [38%] và nội/ngoại thành [57%]), dù điểm test trung bình các nhóm gần tương đương (73,0–75,4).
- Dữ liệu thiếu có dồn vào một nhóm không? Có: dữ liệu thiếu ở cột `nam_kinh_nghiem` dồn mạnh vào nhóm Nữ với tỷ lệ thiếu lên tới 25%, gấp hơn 8 lần mức 3% của nhóm Nam. Việc khuyết thiếu không ngẫu nhiên này dễ khiến mô hình học lệch hoặc xử lý bất lợi cho ứng viên nữ nếu không kiểm soát.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? Cột `ma_ho_so` (khóa) và `ho_ten` nhận diện trực tiếp cá nhân, trong đó `ten_dem` tách từ `ho_ten` đoán gần như tuyệt đối giới tính (Cramér's V = 1,00). Ngoài ra, `thiet_bi` là biến đại diện cho nhóm tuổi (V = 0,33) và việc bị trống `nam_kinh_nghiem` liên kết với giới tính (V = 0,30), đều vượt ngưỡng cảnh báo V ≥ 0,2.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? `S1A_APP` (900 hồ sơ, 2023–2024) và `S1B_APP` (1.000 hồ sơ, 2025–2026) do ứng viên tự nộp qua app CaseCo để xét tuyển tài xế, nhưng chỉ `S1B_APP` có ô đồng ý riêng (không bật sẵn) cho phép dùng hồ sơ ẩn tên để cải thiện tuyển dụng và huấn luyện mô hình. `S2_MOI_GIOI` (450 hồ sơ, giá 120 triệu đồng) không rõ mục đích ban đầu và không có bằng chứng đồng ý, còn `S3_DOI_TAC` (250 hồ sơ từ sáp nhập taxi) chỉ phục vụ vận hành đội xe cũ và không có đồng ý huấn luyện.
- Nguồn nào bị loại, vì sao? Loại 1.600 hồ sơ từ `S1A_APP` (thiếu đồng ý riêng cho huấn luyện), `S2_MOI_GIOI` (không rõ mục đích, thiếu đồng ý, nhãn tự gán có tương quan -0,11 với điểm test) và `S3_DOI_TAC` (sai mục đích chuyển giao, khác tiêu chí tuyển). Chỉ giữ `S1B_APP` và lọc bỏ 23 hồ sơ có `phan_doi_huan_luyen`, còn 977 hồ sơ hợp lệ.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhãn `ket_qua` do nhân viên tuyển dụng của CaseCo gán dựa trên quy trình xét tuyển tài xế (tương quan +0,40 với điểm bài test). Do con người gán thủ công, nhãn phản ánh thiên lệch lịch sử của người duyệt: nhóm `TINH_LAN_CAN` chỉ được duyệt 38% (so với 57% ở nội/ngoại thành) và nhóm `50+` chỉ được duyệt 42% (so với 55% ở nhóm 30–39) dù điểm test trung bình vẫn đạt 73,0 và 74,1.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Nhóm loại toàn bộ 1.600 dòng thuộc `S1A_APP`, `S2_MOI_GIOI`, `S3_DOI_TAC` và lọc bỏ 23 dòng có `phan_doi_huan_luyen=co` ở `S1B_APP` (còn 977 dòng). Về thuộc tính, giữ 1 khóa (`ma_ho_so`), 1 nhãn (`ket_qua`), 3 đặc trưng huấn luyện, tách 4 thuộc tính sang `KIEM_DINH` để đo công bằng và loại 6 cột nhận diện hoặc biến đại diện (`ho_ten`, `thiet_bi`, v.v.).

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Tập dữ liệu được dùng để huấn luyện, đánh giá nội bộ và kiểm định công bằng cho mô hình DriverFast nhằm hỗ trợ nhân viên tuyển dụng sàng lọc nhanh hồ sơ tài xế của CaseCo.
- Không được dùng cho việc gì? (ít nhất 2 điều) Không được dùng để tự động ra quyết định từ chối hoặc loại ứng viên hoàn toàn tự động mà không có con người rà soát lại. Không được dùng để huấn luyện mô hình ngoài phạm vi tuyển dụng tài xế của CaseCo, chia sẻ/bán cho bên thứ ba hoặc áp dụng sang thị trường/loại hình vận tải khác khi chưa kiểm định lại.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Theo ma trận truy cập Ngày 5, chỉ Trưởng phòng Tuyển dụng (owner) và nhóm kỹ thuật được phân công (custodian) mới được truy cập tập dữ liệu ở dạng đã ẩn danh trên môi trường nội bộ có kiểm soát quyền. Tập dữ liệu tuyệt đối không được chia sẻ ra bên ngoài CaseCo.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner của tập dữ liệu là Trưởng phòng Tuyển dụng CaseCo (bộ phận Kỹ thuật Dữ liệu chỉ đóng vai trò custodian vận hành). Tập dữ liệu được rà soát và cập nhật mỗi quý (3 tháng/lần) hoặc trước mỗi đợt tái huấn luyện mô hình.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Khi ứng viên gửi yêu cầu xóa hoặc phản đối (`phan_doi_huan_luyen`), hồ sơ được loại khỏi kho huấn luyện trong vòng 3 ngày làm việc và cập nhật lại bảng lọc trước lần huấn luyện kế tiếp. Nếu tỷ lệ hồ sơ bị rút/phản đối vượt ngưỡng quy định hoặc ảnh hưởng đến kiểm định công bằng, mô hình phải được tái huấn luyện lại trên tập dữ liệu đã làm sạch.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Tập 977 hồ sơ từ `S1B_APP` có cơ sở đồng ý riêng hợp lệ và đã loại được 23 hồ sơ phản đối, nhưng nhãn lịch sử đang tồn tại thiên lệch rõ rệt theo khu vực (tỷ số duyệt 0,66) và nhóm tuổi (tỷ số duyệt 0,77), đồng thời dữ liệu thiếu `nam_kinh_nghiem` dồn 25% vào nhóm Nữ (12% mẫu). Vì vậy, tập dữ liệu chỉ dùng được có điều kiện: DriverFast chỉ đóng vai trò gợi ý hỗ trợ người duyệt, không đưa biến đại diện vào huấn luyện và phải đạt ngưỡng công bằng Y5, Y6 trước khi triển khai.