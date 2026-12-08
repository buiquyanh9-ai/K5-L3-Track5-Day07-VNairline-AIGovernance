# Lab 7: ghi chép của nhóm

**Nhóm:** VNairline   **Thành viên có mặt:** buiquyanh9-ai, hoangngochieu10012000, Danh1126, ZuyNoNguyen

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt? Nguồn nhóm tranh luận lâu nhất là **`S1A_APP`** (900 hồ sơ, 2023–2024). Nhóm cân nhắc giữ vì cỡ mẫu lớn, nhãn do chính nhân viên tuyển dụng CaseCo gán và có tương quan giữa điểm bài test với nhãn cao nhất (+0,42). Điều làm nhóm chốt **LOAI** `S1A_APP` là cơ sở pháp lý cho mục đích huấn luyện AI: hồ sơ chỉ được thu thập để xét tuyển với điều khoản chung "cải thiện dịch vụ", không có ô đồng ý riêng cho huấn luyện mô hình theo Luật BVDLCN 91/2025/QH15 (khác với `S1B_APP` có ô đồng ý riêng không bật sẵn). Nhờ vậy nhóm chỉ giữ `S1B_APP` và lọc bỏ 23 hồ sơ đã phản đối (`phan_doi_huan_luyen=co`), còn 977 hồ sơ.
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào? … (chờ `Danh1126` gửi để dán)
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời. **Không.** Thông tin giới tính vẫn đi vào mô hình qua biến đại diện (proxy) và nhãn lịch sử: trên 977 hồ sơ `S1B_APP` trong `ket-qua/so-lieu-datasheet.md`, tên đệm tách từ `ho_ten` có **Cramér's V = 1,00** với `gioi_tinh`, và tình trạng bị trống của `nam_kinh_nghiem` có **Cramér's V = 0,30** với `gioi_tinh` (Nữ thiếu **25%**, Nam chỉ thiếu **3%**). Ngoài ra, nhãn lịch sử đã thiên lệch sẵn: Nữ có điểm bài test trung bình cao hơn Nam (**75,4** so với **73,2**) nhưng tỷ lệ được duyệt lại thấp hơn (**48%** so với **54%**). Vì vậy phải loại biến đại diện và giữ `gioi_tinh` riêng ở nhóm `KIEM_DINH` để đo công bằng thay vì chỉ bỏ cột.
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được? … (chờ `ZuyNoNguyen` gửi để dán)

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không? …
