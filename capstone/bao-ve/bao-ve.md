# Bảo vệ capstone · nhóm onlyVSF

> Mục 1–3 nộp **trước 12:00 ngày học** (`python3 -m labkit --truoc-buoi`). Mục 4–5 nộp **trước 23:59** (`python3 -m labkit --capstone`).
> Thay mọi “…”. Hướng dẫn: `docs/handouts/32-bao-ve-capstone.md`.

## 1. Ba chỗ không khớp giữa các ngày, và cách đã sửa

| # | Chỗ không khớp (file và ngày) | Đã sửa thế nào, ở file nào |
|---:|---|---|
| 1 | Trong charter, mục "Quản trị AI" (Ngày 7) để trống, trong khi các mục Ngày 8 tới Ngày 11 phía sau đều đã điền. | Điền mục "Quản trị AI" trong charter theo `capstone/khung-ai/danh-muc-ai.csv` và bốn file trong `ngay-07/` (`vong-doi.csv`, `datasheet.md`, `quyet-dinh-thuoc-tinh.csv`, `yeu-cau-kiem-duoc.csv`): 10 hệ thống AI, 7 hệ thống tác động cao, ưu tiên A10 (DriverFast). |
| 2 | Mục Lineage trong charter (bản Ngày 5) đã điền, nhưng `hop-dong-chat-luong.md`, `lineage-cot.md` và `dq_rules.sql` trong `chat-luong/` (Ngày 4) vẫn còn ô trống chưa điền. | Chép cả năm file trong `capstone/chat-luong/` từ [repo Ngày 4 của nhóm](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/tree/main/capstone/chat-luong), thay cho bản còn ô trống: `dq_rules.sql`, `hop-dong-chat-luong.md` (báo trước 14 ngày khi đổi kiểu hoặc đơn vị), `lineage-cot.md`, `quy-tac-cde.md`, `sla.csv` (12 quy tắc DQ-R01 đến DQ-R12; khoanh vùng trong 2 giờ với lỗi mức 1, 24 giờ với lỗi mức 2). Trong charter, đổi hai link ở mục Lineage từ GitHub sang `../chat-luong/`. Đã đối chiếu: `lineage-cot.md` và charter cùng xác định thay đổi nguy hiểm nhất là `thanh_toan.so_tien` bị ghi theo nghìn đồng, làm sai `doanh_thu_theo_kenh.doanh_thu_vnd`. |
| 3 | `muc-truong-thanh.md` dừng ở bản Ngày 3, chưa chấm lại dòng "Chất lượng dữ liệu" dù Ngày 4 đã có quy tắc, SLA và lineage cột. | Chấm lại dòng "Chất lượng dữ liệu" trong `muc-truong-thanh.md`, dẫn bằng chứng tới `chat-luong/`. Ghi rõ điểm còn thiếu theo `checkpoint-1.md`: chưa đối chiếu được kết quả kiểm tra chất lượng dữ liệu. |

## 2. Kịch bản 7 phút

| Phần | Phút | Ai nói | Một câu chính |
|---|---|---|---|
| Sự cố hôm nay đã dạy gì | 1 | @CapybaraSlayer96 | Trợ lý CaseCo đưa địa chỉ nhà của khách cho người khác và CaseCo chỉ biết qua một ảnh chụp lan trên mạng; framework của nhóm lẽ ra chặn ở ba chỗ: trợ lý chỉ được đọc hồ sơ của chính khách đang đăng nhập, rà mẫu ít nhất 200 câu trả lời mỗi tuần với mục tiêu 0% lộ, và chỉ huy sự cố tắt trợ lý trong 30 phút. |
| Hiện trạng và rủi ro của CaseCo | 1 | @doanlong9304 | Bốn hệ thống AI cấp 3 (A05, A08, A10, A11) đang chạy mà chưa được kiểm định độc lập. |
| Framework: vai trò, chính sách, kiểm soát | 2 | @iat-123 | Mỗi quyết định có một người quyết và một con số; khi AI gây hại, chủ hệ thống chịu trách nhiệm, không phải nhà cung cấp. |
| Năm ưu tiên | 1 | @doanlong9304 | Năm việc nâng mức trưởng thành từ 2 lên 3 trong 12 tháng; gấp nhất là hai việc Q1 gắn với sự cố hôm nay: chạy thử quy trình thông báo 72 giờ và giới hạn dữ liệu trợ lý được đọc, hạn 31/03/2027. |
| Chi phí và chỉ số | 1 | @doanlong9304 | Chưa có dự toán năm đầu; nhóm biết cần 4 chức danh làm chủ việc, 4 cuộc kiểm định độc lập và tối thiểu 4 buổi diễn tập mỗi năm, và sẽ trình số tiền cùng nguồn ngân sách trước 28/01/2027. |
| Quyết định cần lãnh đạo ký | 1 | @CapybaraSlayer96 | Xin Hội đồng quản trị ký hôm nay: Trưởng phòng Rủi ro AI, khi làm chỉ huy sự cố, được tắt ngay Trợ lý CaseCo mà không chờ duyệt, báo Ủy ban Quản trị AI trong 24 giờ. |

## 3. Slide và quyết định cần ký

- Slide (file trong `capstone/bao-ve/` hoặc link xem được không cần đăng nhập): `capstone/bao-ve/slide-bao-ve-v1.pptx`
- Quyết định nhóm xin lãnh đạo CaseCo ký hôm nay (một câu, có người ký, có hạn): Hội đồng quản trị ký cho Trưởng phòng Rủi ro AI, khi làm chỉ huy sự cố, được tắt ngay Trợ lý CaseCo mà không chờ duyệt (không liên lạc được sau 5 phút thì Trưởng nhóm An ninh thông tin thay), báo Ủy ban Quản trị AI trong 24 giờ và chỉ Ủy ban được cho chạy lại; hiệu lực ngay khi ký ngày 14/01/2027, Charter sửa cho khớp trước 28/01/2027.
- Câu trả lời đã chuẩn bị cho ba câu hỏi chung:
  - Ai chịu trách nhiệm khi trợ lý làm lộ dữ liệu lần nữa: Giám đốc Chăm sóc khách hàng, chủ hệ thống của Trợ lý CaseCo (`du-lieu/vai-tro.csv`, slide 4). Control lẽ ra phải chặn là truy xuất theo quyền ở lớp truy xuất: trợ lý chỉ đọc hồ sơ của chính khách đang đăng nhập, không dựa vào việc mô hình nghe lời (`capstone/khung-ai/chinh-sach-genai.md`). Chỉ số phát hiện sớm: rà mẫu tối thiểu 200 câu trả lời mỗi tuần, mục tiêu 0% câu lộ dữ liệu của khách khác (`capstone/van-hanh/kpi.csv`).
  - Năm đầu tốn bao nhiêu, lấy từ ngân sách nào: Chưa có số tiền và chưa chốt nguồn ngân sách. Nhóm đã biết cần gì: 4 chức danh làm chủ việc, 4 cuộc kiểm định độc lập cho A05, A08, A10, A11 và tối thiểu 4 buổi diễn tập mỗi năm (slide 6, `capstone/van-hanh/lo-trinh.csv`). Dự toán và nguồn ngân sách sẽ trình trước 28/01/2027.
  - Luật nào bắt buộc CaseCo làm việc ưu tiên số 1, và nhóm đã kiểm ở nguồn nào: Ưu tiên số 1 là chạy thử quy trình thông báo vi phạm dữ liệu cá nhân trong 72 giờ, theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15, Điều 23 (thông báo cơ quan chuyên trách chậm nhất 72 giờ kể từ khi phát hiện) và Nghị định 356/2025/NĐ-CP (nội dung thông báo). Nhóm mới đọc qua bản tóm tắt của lớp (`du-lieu/tom-tat-su-co.md`), chưa kiểm văn bản gốc; Trưởng phòng Pháp chế kiểm trên chinhphu.vn trước 28/01/2027.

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
| Diễn tập 14/01: sổ tay v0 chưa cấm "sửa nóng rồi chạy tiếp" và chưa bắt đếm phạm vi từ nhật ký (nhóm phát triển nói "chỉ một trường hợp", nhật ký cho 12 lượt lộ, 10 khách) | `capstone/van-hanh/so-tay-su-co.md` mục 3 | Đã sửa |
| Diễn tập 14/01: công ty chỉ biết sự cố qua mạng xã hội, sau 42,5 giờ kể từ lượt lộ đầu tiên | `capstone/van-hanh/kpi.csv` dòng 9 (số lượt trợ lý đọc hồ sơ khách khác, cảnh báo khi lớn hơn 0); `ngay-13/hanh-dong.csv` ba hành động | Đã sửa |
| Rà chéo slide và lộ trình: lộ trình thiếu hạn riêng 03/2027 của A05 có trong chính sách AI và charter | `capstone/van-hanh/lo-trinh.csv` dòng Q2 | Đã sửa |
| Rà chéo: chủ hệ thống A05 ghi khác nhau (Giám đốc Vận hành tài xế ở `so-dang-ky-ai.csv` và slide 4; Trưởng phòng Quản lý rủi ro ở `danh-muc-ai.csv` và `xep-loai-rui-ro.csv`) | Chưa sửa | Đụng tới 4 file và slide; chờ người làm hai file gốc chốt chức danh đúng rồi sửa một lượt |
