# Đánh giá tác động · A05 Phát hiện cuốc xe gian lận · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: A05 chấm điểm bất thường cho cuốc xe và tạm giữ tiền cuốc nghi gian lận của tài xế. Bậc EU cao, mức VN thấp, xếp CAP_3.
- Ai dùng kết quả, có người duyệt trước không: chủ hệ thống là Giám đốc Vận hành tài xế. Hệ thống tự động tạm giữ tiền, không có người duyệt trước; chưa kiểm định độc lập lần nào.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: tài xế của CaseCo có cuốc bị hệ thống chấm điểm. Chưa có số liệu về số lượng, cần Vận hành cung cấp.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 viết cho FaceCheck và SafeScore, không viết cho A05. Dùng lại được luồng GPS và hành trình, cơ sở pháp lý cho dữ liệu tài xế và biện pháp bảo vệ dữ liệu GPS, vì A05 dùng chung nguồn dữ liệu với SafeScore.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: luồng thanh toán và giữ tiền, vì DPIA chưa có luồng này. DPIA cũng không trả lời câu hỏi nếu hệ thống quyết sai thì ai mất gì, nên danh sách tác hại dưới đây làm mới.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Tài xế bị giữ tiền cuốc oan, mất thu nhập | Tài xế bị A05 gắn cờ | 3 | 3 | MOT_PHAN |
| Tài xế không biết lý do bị giữ và không khiếu nại được | Tài xế bị A05 gắn cờ | 2 | 3 | MOT_PHAN |
| Mô hình chấm lệch theo nhóm (tài xế mới, khu vực xa) nên nhóm đó bị giữ tiền nhiều hơn | Tài xế thuộc các nhóm bị chấm lệch | 3 | 2 | MOT_PHAN |
| Lộ dữ liệu GPS và hành trình dùng để chấm điểm | Tài xế có dữ liệu bị lộ | 2 | 1 | KHONG |

## 4. Quyền và lợi ích bị chạm tới

- Quyền được nhận thu nhập đã làm ra.
- Quyền được giải thích và khiếu nại.
- Quyền không bị phân biệt đối xử.
- Quyền riêng tư về vị trí.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Giữ tiền cuốc oan | Người duyệt trước khi giữ tiền, áp dụng khi đến hạn 2027-03 mà KD chưa xong hoặc khi tỷ lệ báo nhầm vượt 10% (theo chính sách mục 8) | Giám đốc Vận hành tài xế (vận hành người duyệt); Trưởng phòng Rủi ro AI (quyết định kích hoạt) |
| Không biết lý do, không khiếu nại được | Gửi lý do và kênh khiếu nại trong app, xem lại trong thời hạn cố định | Giám đốc Vận hành tài xế |
| Chấm lệch theo nhóm | Kiểm định công bằng theo nhóm trước khi chạy tiếp | Trưởng nhóm Kiểm định mô hình |
| Lộ dữ liệu GPS và hành trình | Mã hóa và giảm thời hạn lưu dữ liệu GPS | DPO |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: từ nay đến khi biện pháp người duyệt trước bắt đầu áp dụng (đến hạn 2027-03 hoặc khi tỷ lệ báo nhầm vượt 10%), tác hại giữ tiền oan vẫn có khả năng cao; giới hạn giữ 48 giờ chỉ làm giảm mức thiệt hại của mỗi lần, không làm giảm khả năng mô hình chấm sai. tiền có thể hoàn lại sau, nhưng những ngày tài xế không có tiền để sống thì không bù lại được. Nếu tài xế không khiếu nại được thì khoản bị giữ oan có thể không bao giờ được trả lại. Dữ liệu vị trí đã lộ thì không thu hồi được.
- Đề xuất: KHONG_CHAP_NHAN (chưa chấp nhận A05 ở trạng thái hiện tại, không phải từ chối vĩnh viễn): chờ nhóm Kiểm định mô hình (KD) kiểm định độc lập và ký báo cáo. Trong lúc chờ, đề xuất Ủy ban Quản trị AI cho áp ngay ba việc: giữ tối đa 48 giờ, quá hạn chưa kết luận thì hoàn tiền tự động; gửi lý do và kênh khiếu nại trong app; giám sát tỷ lệ báo nhầm hằng tháng.
- Điều kiện hoặc lý do: KD kiểm định xong thì nộp lại cho Ủy ban Quản trị AI xét; đây không phải từ chối vĩnh viễn. theo chính sách của nhóm, Ủy ban Quản trị AI chỉ duyệt hệ thống CAP_3 sau khi KD ký báo cáo, và nguyên tắc An toàn và ổn định yêu cầu kiểm định độc lập; duyệt có điều kiện lúc này sẽ mâu thuẫn với chính chính sách đó. Ba việc áp ngay giúp giảm thiệt hại cho tài xế trong thời gian chờ. Bỏ tác hại tới khách: A05 giữ tiền của tài xế, không xử lý khách. Bỏ thiệt hại doanh thu của công ty và quá tải nhân viên: đó là thiệt hại của công ty và nhân viên, không phải tác hại tới quyền của người bị hệ thống ra quyết định.
