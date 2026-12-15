# Bảo vệ capstone · nhóm onlyVSF

> Mục 1–3 nộp **trước 12:00 ngày học** (`python3 -m labkit --truoc-buoi`). Mục 4–5 nộp **trước 23:59** (`python3 -m labkit --capstone`).
> Thay mọi “…”. Hướng dẫn: `docs/handouts/32-bao-ve-capstone.md`.

## 1. Ba chỗ không khớp giữa các ngày, và cách đã sửa

| # | Chỗ không khớp (file và ngày) | Đã sửa thế nào, ở file nào |
|---:|---|---|
| 1 | Trong charter, mục "Quản trị AI" (Ngày 7) để trống, trong khi các mục Ngày 8 tới Ngày 11 phía sau đều đã điền. | Điền mục "Quản trị AI" trong charter theo `capstone/khung-ai/danh-muc-ai.csv` và bốn file trong `ngay-07/` (`vong-doi.csv`, `datasheet.md`, `quyet-dinh-thuoc-tinh.csv`, `yeu-cau-kiem-duoc.csv`): 10 hệ thống AI, 7 hệ thống tác động cao, ưu tiên A10 (DriverFast). |
| 2 | Mục Lineage trong charter (bản Ngày 5) đã điền, nhưng `hop-dong-chat-luong.md`, `lineage-cot.md` và `dq_rules.sql` trong `chat-luong/` (Ngày 4) vẫn còn ô "…". | Chép cả năm file trong `capstone/chat-luong/` từ [repo Ngày 4 của nhóm](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/tree/main/capstone/chat-luong), thay cho bản còn ô "…": `dq_rules.sql`, `hop-dong-chat-luong.md` (báo trước 14 ngày khi đổi kiểu hoặc đơn vị), `lineage-cot.md`, `quy-tac-cde.md`, `sla.csv` (12 quy tắc DQ-R01 đến DQ-R12; khoanh vùng trong 2 giờ với lỗi mức 1, 24 giờ với lỗi mức 2). Trong charter, đổi hai link ở mục Lineage từ GitHub sang `../chat-luong/`. Đã đối chiếu: `lineage-cot.md` và charter cùng xác định thay đổi nguy hiểm nhất là `thanh_toan.so_tien` bị ghi theo nghìn đồng, làm sai `doanh_thu_theo_kenh.doanh_thu_vnd`. |
| 3 | `muc-truong-thanh.md` dừng ở bản Ngày 3, chưa chấm lại dòng "Chất lượng dữ liệu" dù Ngày 4 đã có quy tắc, SLA và lineage cột. | Chấm lại dòng "Chất lượng dữ liệu" trong `muc-truong-thanh.md`, dẫn bằng chứng tới `chat-luong/`. Ghi rõ điểm còn thiếu theo `checkpoint-1.md`: chưa đối chiếu được kết quả kiểm tra chất lượng dữ liệu. |

## 2. Kịch bản 7 phút

| Phần | Phút | Ai nói | Một câu chính |
|---|---|---|---|
| Sự cố hôm nay đã dạy gì | 1 | … | … |
| Hiện trạng và rủi ro của CaseCo | 1 | … | … |
| Framework: vai trò, chính sách, kiểm soát | 2 | … | … |
| Năm ưu tiên | 1 | … | … |
| Chi phí và chỉ số | 1 | … | … |
| Quyết định cần lãnh đạo ký | 1 | … | … |

## 3. Slide và quyết định cần ký

- Slide (file trong `capstone/bao-ve/` hoặc link xem được không cần đăng nhập): …
- Quyết định nhóm xin lãnh đạo CaseCo ký hôm nay (một câu, có người ký, có hạn): …
- Câu trả lời đã chuẩn bị cho ba câu hỏi chung:
  - Ai chịu trách nhiệm khi trợ lý làm lộ dữ liệu lần nữa: …
  - Năm đầu tốn bao nhiêu, lấy từ ngân sách nào: …
  - Luật nào bắt buộc CaseCo làm việc ưu tiên số 1, và nhóm đã kiểm ở nguồn nào: …

## 4. Câu hỏi của hội đồng và câu trả lời

> Ghi trong lúc hỏi đáp, sửa lại sau buổi. Ít nhất ba câu. Ghi cả câu nhóm chưa trả lời được.

| # | Câu hỏi | Nhóm đã trả lời | Sau buổi, nhóm trả lời lại thế nào |
|---:|---|---|---|
| 1 | … | … | … |
| 2 | … | … | … |
| 3 | … | … | … |

## 5. Việc đã sửa sau bảo vệ

| Góp ý (từ hội đồng, nhóm phản biện hoặc diễn tập) | Đã sửa ở file nào | Chưa sửa thì vì sao |
|---|---|---|
| … | … | … |
| … | … | … |
