# TEAM · Track 5 · Day 07

- **Tên nhóm** VNairline
- **Lớp** Track 5
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `buiquyanh9-ai` | | | Chu trình 1–3: `vong-doi.csv`, `su-co.csv`, `yeu-cau-kiem-duoc.csv` (Y1–Y4, dán Y5–Y6 do thành viên 3 gửi); capstone: mục "Quản trị AI" trong `charter-v0.md` |
| 2 | `hoangngochieu10012000` | | | Lab A bước 1, 3: `quyet-dinh-nguon.csv`, `quyet-dinh-thuoc-tinh.csv`; chạy `kiem_datasheet.py` và báo số liệu cho thành viên 3 và 4; giữ `lab-7.md` (câu 1, 3, tổng hợp câu 2, 4) |
| 3 | `Danh1126` | | | Lab A bước 2, 4, 5: `datasheet.md` (7 mục, kết luận); soạn Y5, Y6; câu 2 của `lab-7.md` |
| 4 | `ZuyNoNguyen` | | | Lab B bước 7–9: `khao-sat-phan-loai.csv`, `danh-muc-ai.csv`, `risk-register.csv`; câu 4 của `lab-7.md` |

**Quy tắc phối hợp:** mỗi file chỉ một người sửa; phần của người khác thì gửi cho chủ file dán vào. Điểm giao duy nhất là `ket-qua/so-lieu-datasheet.md` (thành viên 2 chạy sau khi chốt nguồn). Cuối buổi chạy `python3 -m labkit` trên `main`. Chi tiết, điểm bàn giao và checklist: [PHAN-CONG.md](PHAN-CONG.md).

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | `buiquyanh9-ai` | `hoangngochieu10012000` | `Danh1126` |
| Chu trình 2 · rủi ro AI | `hoangngochieu10012000` | `Danh1126` | `ZuyNoNguyen` |
| Chu trình 3 · yêu cầu kiểm được | `Danh1126` | `ZuyNoNguyen` | `buiquyanh9-ai` |
| Lab 7 | `ZuyNoNguyen` | `buiquyanh9-ai` | `hoangngochieu10012000` |

Người không giữ vai nào ở một phần thì đọc chéo kết quả của phần đó.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ZuyNoNguyen

- Việc đã làm: Hoàn thiện toàn bộ Lab B gồm phân loại 14 phản hồi khảo sát (`ngay-07/khao-sat-phan-loai.csv`), lập danh mục 14 hệ thống kèm 4 công cụ shadow AI và phân loại theo Luật 134/QĐ 33/NĐ 142 (`capstone/khung-ai/danh-muc-ai.csv`), xây dựng sổ rủi ro 9 mục có bằng chứng số từ datasheet (`ngay-07/risk-register.csv`), hoàn thiện ghi chép `ngay-07/lab-7.md` và đọc chéo quyết định nguồn của thành viên 2.
- Điều học được: Mức rủi ro theo luật (đối chiếu phạm vi từng mục của Danh mục QĐ 33/2026 và Điều 9 NĐ 142/2026) khác với mức tác động nội bộ — hệ thống xếp `THAP` theo luật như DriverFast hay công cụ shadow AI vẫn có thể gây tác động `CAO` và cần kiểm soát chặt trước khi vận hành.

### @ten-github

- Việc đã làm:
- Điều học được:

### @Danh1126

- Việc đã làm: Soạn hoàn chỉnh `ngay-07/datasheet.md` (7 mục và kết luận `DUNG_CO_DIEU_KIEN`) dựa trên số liệu từ `ket-qua/so-lieu-datasheet.md` (977 hồ sơ từ `S1B_APP`), viết hai yêu cầu kiểm được `Y5`, `Y6` gửi Người 1, gửi câu 2 cho `ngay-07/lab-7.md` cho Người 2, chạy `kiem_datasheet.py` và đọc chéo rủi ro `A10` của Người 4.
- Điều học được: Dữ liệu đã ẩn tên và có sự đồng ý riêng vẫn có thể làm mô hình lệch kết quả nếu nhãn lịch sử mang thiên lệch hoặc tồn tại biến đại diện, nên quản trị AI cần đặt ngưỡng đo cụ thể và người chịu trách nhiệm rõ ràng trước khi dùng.