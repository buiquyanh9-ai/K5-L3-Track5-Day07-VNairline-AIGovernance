# Phân công nhóm VNairline · 4 người · Track 5 Day 07

Bài: CaseCo / DriverFast, từ quản trị dữ liệu đến quản trị AI. Đối chiếu: README.md, RUBRIC.md, CHECKPOINTS.md, SUBMISSION.md.

**Nguyên tắc**

1. **Mỗi file chỉ một người sửa** (chủ file). Phần người khác viết thì gửi cho chủ file dán vào, để không vỡ merge trên git.
2. Chia theo **chuỗi phụ thuộc**, không chia theo chu trình: ai làm xong phần mình là xong, chỉ có 3 điểm bàn giao (mục 3).
3. Vai Người gõ, Người đọc, Người chạy vẫn **đổi sau mỗi chu trình** theo đề (mục 4). Chủ file là người chịu trách nhiệm hoàn thiện và kiểm, không thay cho việc đổi vai.

## 1. Đầu việc và điểm

| Hạng mục | Nội dung | Điểm Lab 7 | Người |
|---|---|---:|---|
| Chu trình 1 | Vòng đời AI: K1–K8, M1–M2 | 7 | 1 |
| Chu trình 2 | 6 sự cố AI | 8 | 1 |
| Chu trình 3 | Y1–Y4 kiểm được | 7 | 1 |
| Lab A · nguồn gốc, thuộc tính | `quyet-dinh-nguon.csv`, `quyet-dinh-thuoc-tinh.csv` | 24 | 2 |
| Lab A · datasheet, kết luận | `datasheet.md`, Y5–Y6 | 21 | 3 |
| Lab B | Khảo sát, danh mục, luật, risk register | 28 | 4 |
| Ghi chép | `lab-7.md` 4 câu | 5 | 2 (gom) |
| **Tổng** | | **100** | |

Capstone (mục "Quản trị AI" của Charter, hạn 23:59 cùng ngày) chấm riêng: Người 1.

## 2. Phân công chi tiết

### Người 1 · `buiquyanh9-ai` · Ba chu trình, Charter, nộp bài

- [ ] `ngay-07/vong-doi.csv`: K1–K8 có giai đoạn và lý do; M1, M2 cho giai đoạn còn trống.
- [ ] `ngay-07/su-co.csv`: 6 sự cố có loại rủi ro, giai đoạn gốc, kiểm soát lẽ ra, `nhom_nist`, `muc_luat_vn`.
- [ ] `ngay-07/yeu-cau-kiem-duoc.csv`: Y1–Y4 có chỉ số, ngưỡng là số, dữ liệu, owner là chức danh, nhịp kiểm. Dán Y5–Y6 do Người 3 gửi.
- [ ] Sau buổi: mục "Quản trị AI" trong `capstone/van-hanh/charter-v0.md`, chỉ đọc file đã xong của Người 2, 3, 4.
- [ ] `TEAM.md`; kiểm cuối, `git status`, push, gửi link fork cho nhóm.

Kiểm: `kiem_vong_doi.py`, `kiem_su_co.py`, `kiem_yeu_cau_ai.py`, `python3 -m labkit`, `python3 -m labkit --capstone`.

### Người 2 · `hoangngochieu10012000` · Nguồn gốc, thuộc tính, ghi chép

- [ ] Đọc `du-lieu/nguon-du-lieu.csv`, điền `ngay-07/quyet-dinh-nguon.csv` (4 nguồn, căn cứ, `loc_bo` cho hồ sơ đã phản đối). **Chốt sớm, trong 8 phút đầu Lab A.**
- [ ] Chạy `kiem_datasheet.py --bo-qua-datasheet`, commit `ket-qua/so-lieu-datasheet.md`, báo Người 3 và Người 4 (**bàn giao ①**).
- [ ] Đọc `du-lieu/mo-ta-cot.csv` và Cramér's V trong số liệu, điền `ngay-07/quyet-dinh-thuoc-tinh.csv` đủ 15 cột; mỗi dòng `!` về biến đại diện phải có câu trả lời trong `ly_do`.
- [ ] Chủ `ngay-07/lab-7.md`: tự viết câu 1, 3 (câu 3 dẫn một con số); dán câu 2 của Người 3, câu 4 của Người 4.

Kiểm: `kiem_datasheet.py --bo-qua-datasheet`.

### Người 3 · `Danh1126` · Datasheet và kết luận

- [ ] Trong lúc chờ bàn giao ①: viết trước các mục của `ngay-07/datasheet.md` không cần số (động cơ, thu thập, gán nhãn, mục đích, phân phối, bảo trì).
- [ ] Khi có số liệu: mục 2 (thành phần, nhãn, dữ liệu thiếu theo nhóm) với ít nhất 3 con số; đưa số vào các mục còn lại.
- [ ] Dòng **Kết luận** khớp số liệu; ít nhất 2 việc không được dùng.
- [ ] Viết Y5, Y6 (ngưỡng là số) và gửi Người 1 (**bàn giao ②**). Gửi câu 2 của `lab-7.md` cho Người 2.

Kiểm: `kiem_datasheet.py` (không cờ).

### Người 4 · `ZuyNoNguyen` · Lab B

- [ ] `ngay-07/khao-sat-phan-loai.csv`: 14 dòng; thêm dòng shadow vào `capstone/khung-ai/danh-muc-ai.csv` (`shadow_ai = CO`), dòng trùng trỏ đúng dòng gốc.
- [ ] `danh-muc-ai.csv`: `muc_rui_ro_luat`, `ly_do_phan_loai` cho mọi hệ thống AI, đối chiếu QĐ 33/2026 và NĐ 142/2026; tách mức luật với `muc_tac_dong`.
- [ ] `ngay-07/risk-register.csv` ≥ 8 rủi ro: làm trước các rủi ro không phải DriverFast; rủi ro A10 lấy số từ bàn giao ①.
- [ ] Gửi câu 4 của `lab-7.md` cho Người 2; báo Người 1 khi danh mục và risk register đã xong (**bàn giao ③**).

Kiểm: `kiem_khao_sat.py`, `kiem_danh_muc_ai.py`, `kiem_risk_register.py`.

## 3. Điểm bàn giao (chỉ 3)

| # | Từ → đến | Thứ bàn giao | Khi nào |
|---|---|---|---|
| ① | 2 → 3, 4 | `ket-qua/so-lieu-datasheet.md` đã commit (tính trên tập đã lọc nguồn) | Sớm nhất có thể, khoảng 1:20 |
| ② | 3 → 1 | Nội dung Y5, Y6 | Khoảng 1:56 |
| ③ | 4 → 1 | Danh mục AI và risk register đã qua script | Cuối Lab B, trước khi viết Charter |

Câu trả lời cho `lab-7.md` gửi về Người 2 trước 2:38.

**Lưu ý thứ tự:** `kiem_datasheet.py` tính tỷ lệ duyệt và Cramér's V trên tập **sau khi lọc nguồn**. Vì vậy chốt nguồn trước, rồi mới quyết định thuộc tính và viết số vào datasheet.

## 4. Vai luân phiên (ghi vào TEAM.md)

| Phần | Người gõ | Người đọc | Người chạy | Đọc chéo |
|---|---|---|---|---|
| Chu trình 1 | Người 1 | Người 2 | Người 3 | Người 4 |
| Chu trình 2 | Người 2 | Người 3 | Người 4 | Người 1 |
| Chu trình 3 | Người 3 | Người 4 | Người 1 | Người 2 |
| Lab 7 | Người 4 | Người 1 | Người 2 | Người 3 |

## 5. Checklist trước khi nộp

- [ ] K1–K8, M1–M2 trong `vong-doi.csv`; đủ 6 sự cố trong `su-co.csv`.
- [ ] Y1–Y6 có chỉ số, ngưỡng số, dữ liệu, owner, nhịp kiểm.
- [ ] Quyết định đủ 4 nguồn, có xử lý hồ sơ đã phản đối; đủ 15 thuộc tính, thuộc tính được bảo vệ không làm đặc trưng.
- [ ] Datasheet đủ 7 mục có số, có dòng Kết luận; `ket-qua/so-lieu-datasheet.md` đã vào git.
- [ ] Khảo sát 14 dòng, shadow AI có trong danh mục, dòng trùng trỏ đúng dòng gốc.
- [ ] Mọi hệ thống AI có mức luật và lý do; xếp `CAO` thì phải nêu mục cụ thể của Danh mục.
- [ ] Risk register ≥ 8 rủi ro, có A10, một hệ thống tác động CAO khác, một shadow; rủi ro điểm ≥ 15 có kiểm soát cụ thể.
- [ ] `lab-7.md` đủ 4 câu có bằng chứng; Charter có mục Quản trị AI; TEAM.md đủ 4 người.
- [ ] `python3 -m labkit` và `python3 -m labkit --capstone` không còn `✗`.

**Lỗi bị trừ ở mọi bài:** owner là IT, Data Engineering hay phòng ban (phải là chức danh nghiệp vụ); sửa `du-lieu/`; thuộc tính được bảo vệ làm đặc trưng; xếp `CAO` theo luật mà không nêu mục Danh mục.

**Đọc chéo trước khi push (10 phút):** Người 4 đọc quyết định nguồn của Người 2; Người 1 đọc kết luận của Người 3; Người 3 đọc rủi ro A10 của Người 4.

## 6. Việc cá nhân (mỗi người)

- [ ] Phiếu ra lớp trên giấy.
- [ ] Bài ≤ 400 chữ về một hệ thống trong danh mục (không chọn DriverFast), theo handout 19; nộp LMS trước Ngày 8.
- [ ] Mục INDIVIDUAL trong TEAM.md.
- [ ] Nộp link fork chung trên LMS.

## 7. Xác nhận hoàn thành

| Thành viên | Phần phụ trách | Xong | Đã chạy kiểm | Đã bàn giao |
|---|---|---|---|---|
| Người 1 | Ba chu trình, Charter, nộp bài | ☐ | ☐ | ☐ |
| Người 2 | Nguồn gốc, thuộc tính, ghi chép | ☐ | ☐ | ☐ |
| Người 3 | Datasheet, kết luận, Y5–Y6 | ☐ | ☐ | ☐ |
| Người 4 | Lab B | ☐ | ☐ | ☐ |
