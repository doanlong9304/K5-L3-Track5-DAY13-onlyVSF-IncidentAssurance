# Charter quản trị dữ liệu CaseCo · v0 · Nhóm onlyVSF

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–12 từ fork Ngày 12. Ngày 13 điền mục "Bảo đảm và sự cố". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

### RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | C | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | R |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | A | C |  | R | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | C | C |  | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

RACI áp dụng cho phạm vi hồ sơ tại phiên họp 01/12/2026. Dòng SMS phản ánh việc hồ sơ hiện đang được Hội đồng trả lại để bổ sung. R ở hai dòng MKT-07 bao gồm việc hoàn thiện hồ sơ, kiểm thử và thực hiện quyết định dừng hoặc chặn xuất dữ liệu; chỉ triển khai sử dụng khi có quyết định cho phép. Hai dòng đầu giả định thay đổi trong phạm vi đã giao cho từng owner; nếu thay đổi tiêu chuẩn chung hoặc phát sinh tranh chấp giữa các owner thì phải xem lại thẩm quyền.

Nguồn: [Lab Hội đồng Ngày 2](https://github.com/iat-123/K5-L3-Track5-DAY02-NhomSoNam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu. Steward dữ liệu doanh thu lo việc hằng ngày, từng bảng thì có owner riêng trong catalog.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ python3 -m labkit): đầu buổi 0/11, cuối buổi 11/11, đo ngày 2026-12-02. Mô tả mới là nhóm tự duyệt, chưa qua steward từng khối.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, 100% bảng trong pipeline doanh thu và tài xế đủ cả ba, mô tả do steward khối duyệt. Kèm theo: mỗi tháng lấy ngẫu nhiên 5 mô tả kiểm lại với SQL, phải đúng ít nhất 4/5.
- Quy tắc mô tả do AI viết: chỉ được làm bản nháp, gắn nhãn chưa duyệt và không tính vào độ phủ cho tới khi steward duyệt. Không đưa giá trị thật của cột có dữ liệu cá nhân vào prompt. Cột tiền/đơn vị (so_tien, gia_cuoc_vnd) thì steward phải tự xem dữ liệu trước khi duyệt, vì bảng thanh_toan có cả VND lẫn nghìn đồng.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): ai cũng đề xuất được -> steward viết đủ sự kiện, thời gian, nguồn, không tính (Nháp) -> lấy ý kiến các khối dùng trong 5 ngày làm việc (Góp ý) -> người duyệt ký (Đã duyệt, có phiên bản + ngày hiệu lực). Một khối dùng thì trưởng khối ký, nhiều khối dùng thì Chủ tịch hội đồng dữ liệu ký. Đổi định nghĩa thì lên phiên bản, bản cũ chuyển Ngừng dùng và ghi chú lên số liệu cũ.
- Nhịp rà lại catalog và glossary: catalog rà hằng tháng và mỗi lần có SQL mới (chạy lại lineage.py --ghi, bảng mới phải vào catalog trong 5 ngày làm việc). Glossary rà mỗi quý, riêng thuật ngữ trên dashboard ban điều hành rà hằng tháng.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền mô tả hàng loạt cho đủ ô (chỉ tính mô tả đã duyệt + kiểm mẫu 4/5); ghi phòng ban hay DE làm owner cho đủ (labkit chặn, steward rà); bỏ bớt bảng khó ra khỏi catalog cho tỷ lệ đẹp (mẫu số lấy từ lineage tự động và danh sách bảng thật, không lấy từ catalog).

Nguồn: [Charter Ngày 3](https://github.com/iat-123/K5-L3-Track5-DAY03-NhomSoNam-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md).

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Vận hành
- CDE trọng yếu và số quy tắc của mỗi CDE (theo `capstone/chat-luong/quy-tac-cde.md`): `chuyen_di.gia_cuoc_vnd` 2 (DQ-R01, DQ-R02); `chuyen_di.trang_thai` 2 (DQ-R03, DQ-R04); `chuyen_di.tai_xe_id` 2 (DQ-R05, DQ-R06); `thanh_toan.so_tien` 1 (DQ-R07); `thanh_toan.don_vi` 1 (DQ-R08); `chuyen_di.kenh` 1 (DQ-R09); `chuyen_di.ghi_nhan_luc` 1 (DQ-R10); `chuyen_di.chuyen_id` 1 (DQ-R11); `chuyen_di.ket_thuc_luc` 1 (DQ-R12)
- Mức sự cố 1/2/3 và SLA khoanh vùng (theo `capstone/chat-luong/sla.csv`): mức 1 = 2 giờ, mức 2 = 24 giờ, mức 3 = 72 giờ
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: DQ-R08 chặn vì sai đơn vị thường dính cả một lô dữ liệu, làm doanh thu lệch cả nghìn lần nên báo cáo không dùng được. DQ-R09 và DQ-R10 chỉ cảnh báo vì tổng tiền vẫn đúng, chỉ lệch cách chia theo kênh hoặc về muộn, sửa sau được; nếu cách ly thì tổng doanh thu lại bị thiếu. Các quy tắc còn lại cách ly vì dòng lỗi tách riêng được, phần còn lại vẫn đúng và dùng được.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: [lineage-cot.md](../chat-luong/lineage-cot.md); nguy hiểm nhất là `thanh_toan.so_tien` bị ghi theo nghìn đồng, làm sai `doanh_thu_theo_kenh.doanh_thu_vnd`
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 14 ngày ([hop-dong-chat-luong.md](../chat-luong/hop-dong-chat-luong.md))
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt), ví dụ `so_tien` bị ghi theo nghìn đồng (74000 thành 74):
  - 1: phòng ngừa ở nguồn bằng cách hệ thống thanh toán kiểm tra `so_tien` phải gần bằng `gia_cuoc_vnd` ngay lúc ghi, cộng hợp đồng bắt báo trước 14 ngày khi đổi đơn vị.
  - 10: nếu lỗi vào kho, phải tìm các dòng bị ghi theo nghìn đồng, sửa lại, chạy lại bước 2 và bước 3, rồi xuất lại báo cáo, mất khoảng một ngày công của Data Engineering và Steward.
  - 100: nếu lỗi lọt tới dashboard, Giám đốc Kinh doanh thấy doanh thu kênh tụt mạnh và cắt nhầm ngân sách của kênh đó, Tài chính đối soát và trả tiền đối tác sai, sau đó phải điều chỉnh lại sổ sách.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): AI chỉ nháp, ngưỡng luôn ghi "đề xuất"; người làm chốt ngưỡng, mức và hành động; owner chỉ lấy từ `owners.md`; mỗi thẻ ghi dòng **Nguồn** nói rõ AI nào nháp, ai chốt. Với sự cố, AI dừng ở chỗ "chưa đủ dữ kiện", và người làm duyệt nguyên nhân gốc trước khi đóng.
- Nhịp rà quy tắc và ngưỡng: rà định kỳ hằng quý, và rà ngay sau mỗi sự cố mức 1 để xem ngưỡng có cần chỉnh không

Nguồn: [Charter Ngày 4](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/van-hanh/charter-v0.md).

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu và quy tắc xử lý tối thiểu (lưu, truyền, chia sẻ, dán vào công cụ AI), theo [bảng phân loại](https://github.com/ngocsangnguyen/K5-L3-Track5-DAY05-NhomSoNam-SecurityLifecycle/blob/main/ngay-05/phan-loai-truong.csv):
  - CONG_KHAI: Được lưu, truyền, chia sẻ và dán vào AI tự do.
  - NOI_BO: Lưu trên hệ thống nội bộ, truyền qua kênh bảo mật, chỉ chia sẻ nội bộ, chỉ sử dụng AI được công ty phê duyệt.
  - MAT: Lưu và truyền có mã hóa, chỉ chia sẻ cho người được cấp quyền, không dán dữ liệu gốc vào AI, không dán bản đã che hoặc token hóa vào AI công cộng.
  - HAN_CHE: Lưu và truyền có mã hóa, kiểm soát truy cập nghiêm ngặt, chia sẻ phải được phê duyệt, không dán dữ liệu gốc vào AI, không dán bản đã che hoặc token hóa vào AI công cộng.
- Cách lớp nội bộ khớp với phân loại pháp lý: Dữ liệu cá nhân cơ bản thường xếp lớp MAT, nhạy cảm xếp lớp HAN_CHE. Ngoại lệ: `so_cccd` là dữ liệu cơ bản nhưng xếp HAN_CHE; `gia_cuoc_vnd` là dữ liệu cơ bản nhưng xếp NOI_BO. Dữ liệu quan trọng, cốt lõi: đánh giá theo tiêu chí pháp luật riêng, không mặc định đồng nhất với dữ liệu cá nhân nhạy cảm; đề xuất bảo vệ ở lớp HAN_CHE.
- Duyệt phân loại một trường mới: Owner nghiệp vụ duyệt, trong 5 ngày làm việc.
- Mô hình truy cập: RBAC kết hợp ABAC, theo [ma trận truy cập](https://github.com/ngocsangnguyen/K5-L3-Track5-DAY05-NhomSoNam-SecurityLifecycle/blob/main/ngay-05/ma-tran-truy-cap.csv). Ví dụ điều kiện ABAC: tổng đài viên chỉ được xem dữ liệu Mật ở dạng CHE khi có ticket (`co_ticket`) và đang trong ca làm việc (`trong_ca`).
- Duyệt cấp quyền vào dữ liệu Hạn chế: Owner nghiệp vụ duyệt, sau khi lấy ý kiến Trưởng ban Pháp chế; rà quyền mỗi 3 tháng.
- Kỹ thuật bảo vệ cho từng lớp (khi lưu / khi hiển thị / khi đưa sang phân tích):
  - CONG_KHAI: Lưu thông thường / hiển thị đầy đủ / phân tích trực tiếp.
  - NOI_BO: Mã hóa / hiển thị theo quyền / tổng hợp.
  - MAT: Mã hóa / che dữ liệu theo quyền / token hóa hoặc tổng hợp.
  - HAN_CHE: Mã hóa và kiểm soát truy cập nghiêm ngặt / che hoặc hiển thị theo quyền được duyệt / token hóa hoặc tổng hợp.
- Khóa token và khóa mã hóa: do bộ phận An toàn thông tin giữ, ở hệ thống quản lý khóa bảo mật (KMS), tách khỏi dữ liệu và mã nguồn.
- Lưu giữ và tiêu hủy theo [lịch lưu giữ](https://github.com/ngocsangnguyen/K5-L3-Track5-DAY05-NhomSoNam-SecurityLifecycle/blob/main/ngay-05/lich-luu-giu.csv): Owner nghiệp vụ ký lệnh xóa; bằng chứng lưu ở kho nhật ký kiểm toán có kiểm soát truy cập; Trưởng ban Pháp chế đặt hoặc gỡ lệnh giữ.
- Câu hỏi đang chờ Pháp chế: Có thể xóa ảnh CCCD tài xế ngay sau khi hoàn tất xác minh danh tính hay không?

## Bảo vệ dữ liệu cá nhân

- **Căn cứ xử lý theo mục đích.** CaseCo dùng điểm đón và điểm trả để ghép tài xế và tính cước trong phạm vi cần để thực hiện thỏa thuận đặt xe theo điểm d khoản 1 Điều 19 Luật 91/2025/QH15. SMS ưu đãi dựa trên lịch sử chuyến cần đồng ý trước theo Điều 9 và quy định về SMS quảng cáo. Ghi âm để xác minh khiếu nại dựa vào đồng ý riêng theo Điều 9, với lựa chọn tiếp tục được hỗ trợ qua ghi chú CRM nếu khách từ chối.
- **Xin, ghi nhận và rút đồng ý.** Nêu rõ mục đích, loại dữ liệu, bên xử lý và quyền của chủ thể trước khi xin. Dùng lựa chọn riêng cho từng mục đích, để trống mặc định và chỉ xử lý khi chủ thể xác nhận. Lưu định danh, thời điểm, lựa chọn, phiên bản nội dung đồng ý và bằng chứng có thể kiểm chứng. Cho rút qua cài đặt hoặc kênh hỗ trợ, ghi nhận việc rút và yêu cầu bên xử lý ngừng phần tương ứng. Dừng gửi SMS quảng cáo ngay khi nhận yêu cầu từ chối. [Luật 91/2025/QH15, Điều 9–10](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 6](https://vanban.chinhphu.vn/?classid=1&docid=216387&pageid=27160) · [Nghị định 91/2020/NĐ-CP, Điều 13 và 16](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-91-2020-nd-cp-31908.htm)
- **Yêu cầu của chủ thể dữ liệu.** Tiếp nhận qua app, email bảo vệ dữ liệu hoặc tổng đài và ghi yêu cầu ở dạng kiểm chứng được. Xác minh bằng phiên đăng nhập hoặc kênh liên hệ đã đăng ký, chỉ yêu cầu thêm dữ liệu khi cần. Phụ trách bảo vệ dữ liệu cá nhân chịu hạn, tra các bản sao theo lineage và giao việc cho owner từng hệ thống. Phản hồi trong **02 ngày làm việc**. Xem, sửa hoặc cung cấp dữ liệu trong **10 ngày**, hoặc **15 ngày** nếu cần bên khác chỉnh sửa. Rút đồng ý, hạn chế hoặc phản đối trong **15 ngày**, hoặc **20 ngày** nếu cần bên khác ngừng xử lý. Xóa trong **20 ngày**, hoặc **30 ngày** trong trường hợp cần phối hợp bên khác theo Điều 5. Ghi căn cứ giữ theo luật đối với từng hồ sơ thuộc diện phải giữ và thông báo lý do nếu cần gia hạn theo Điều 5. [Bản đồ mục đích](https://github.com/doanlong9304/K5-L3-Track5-DAY06-DoanGiaLong-2A202603443-PrivacyLaw/blob/main/ngay-06/ban-do-muc-dich.csv) · [Nghị định 356/2025/NĐ-CP, Điều 5](https://vanban.org/van-ban/nghi-dinh-356-2025-nd-cp-luat-bao-ve-du-lieu-ca-nhan/dieu-5)
- **Chuyển dữ liệu ra nước ngoài.** Luồng khách có `app_dat_xe → sao_luu` tại Singapore và `kho_phan_tich → danh_sach_quang_cao` trên nền tảng nước ngoài. DPIA tài xế có A2 gửi ảnh đến FaceCheck và C1 sao lưu kho tài xế, đều tại Singapore. C2 chưa rõ SDK có truyền dữ liệu khỏi thiết bị hay không. Chưa xác minh điểm lưu bản Excel của đối tác bảo hiểm. Chưa có chứng cứ đã nộp hồ sơ đánh giá tác động. Phụ trách bảo vệ dữ liệu cá nhân rà từng chặng và điều kiện miễn, gồm ngoại lệ lưu trữ đám mây cần xác minh ở C1. Với chặng thuộc diện phải lập, nộp báo cáo Mẫu số 09 kèm hồ sơ và Mẫu số 01a trong **60 ngày kể từ ngày đầu tiên chuyển**. [Luật 91/2025/QH15, Điều 20](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 18](https://vanban.chinhphu.vn/?classid=1&docid=216387&pageid=27160)
- **DPIA và người ký.** FaceCheck và SafeScore có kết luận `DUNG`. Rủi ro còn lại cao nhất dự kiến là **4/9** ở R4, điểm SafeScore sai có thể làm tài xế mất cuốc, mất thưởng hoặc bị kỷ luật. Người ký dự kiến là Trưởng Vận hành tài xế, với Phụ trách bảo vệ dữ liệu cá nhân rà soát. Bản capstone về ghi âm tổng đài đề xuất chấp nhận có điều kiện, rủi ro còn lại cao nhất dự kiến **3/9**. Người ký dự kiến là Trưởng Chăm sóc khách hàng. Hai bản đang ở giai đoạn dự thảo. [DPIA FaceCheck và SafeScore](https://github.com/doanlong9304/K5-L3-Track5-DAY06-DoanGiaLong-2A202603443-PrivacyLaw/blob/main/ngay-06/dpia.md) · [DPIA ghi âm tổng đài](../dpia-nhap.md)
- **Giảm nguy cơ nhận diện khi chia sẻ hoặc công bố.** Bảng 12 dòng gộp tuổi 10 năm, đạt **k = 3, l = 1**, bỏ 0 dòng. Nhóm có cùng điểm đến vẫn lộ thuộc tính. Bài mở rộng 300 chuyến gộp tuổi theo 30 năm, gộp tuổi từ 60 thành `60+`, gộp quận theo vùng và giữ giới tính. Loại nhóm dưới **5 dòng**, đạt **k = 5, l = 2**, bỏ **9/300 dòng (3%)**. Dùng ngưỡng đề xuất ít nhất 5 dòng và 2 giá trị nhạy cảm khác nhau mỗi nhóm khi xem xét công bố theo bài lab. Rà nguy cơ đối sánh với nguồn ngoài trước khi phát hành. [Cấu hình bảng 12 dòng](https://github.com/doanlong9304/K5-L3-Track5-DAY06-DoanGiaLong-2A202603443-PrivacyLaw/blob/main/ngay-06/khai-quat.json) · [Cấu hình 300 chuyến](https://github.com/doanlong9304/K5-L3-Track5-DAY06-DoanGiaLong-2A202603443-PrivacyLaw/blob/main/ngay-06/khai-quat-300.json)
- **Đầu mối bảo vệ dữ liệu và báo cáo vi phạm.** Chức danh đề xuất là Phụ trách bảo vệ dữ liệu cá nhân CaseCo, đầu mối nội bộ nhận báo cáo từ nhân viên và bên xử lý. Bên xử lý báo kịp thời ngay khi phát hiện. Với vi phạm thuộc diện phải thông báo, CaseCo gửi **Mẫu số 08** đến cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an trong **72 giờ** kể từ khi phát hiện theo khoản 1 Điều 23. Nếu sự cố liên quan vị trí hoặc sinh trắc học, báo người bị ảnh hưởng trong **72 giờ** và lưu hồ sơ vi phạm ít nhất **5 năm** kể từ ngày khắc phục xong. [Luật 91/2025/QH15, Điều 23](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 28–29](https://vanban.chinhphu.vn/?classid=1&docid=216387&pageid=27160)

## Quản trị AI

- **Danh mục AI:** Danh mục rà soát 14 hệ thống, trong đó 10 hệ thống là AI và 4 hệ thống chạy theo quy tắc cố định (A02, A04, A07, A09). Có 7 hệ thống AI tác động cao: A05, A08, A10, A11, A12, A13, A14; bốn hệ thống A11–A14 là shadow AI. Hệ thống ưu tiên quản trị trước là A10 (DriverFast) vì ảnh hưởng trực tiếp đến cơ hội việc làm của ứng viên và học từ nhãn tuyển dụng lịch sử có tỷ số duyệt dưới 0,80 theo nhóm tuổi (0,77) và khu vực (0,66): [danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv)
- **Kiểm soát dữ liệu được dùng lại (Ngày 3–6):** [vong-doi.csv](https://github.com/doanlong9304/K5-L3-Track5-DAY07-DoanGiaLong-2A202603443-AIGovernance/blob/main/ngay-07/vong-doi.csv)
  - Định hình: cơ sở pháp lý và sự đồng ý (K6), DPIA (K7).
  - Dữ liệu: catalog và lineage (K1), quy tắc chất lượng (K2), phân loại trường (K3), cơ sở pháp lý và sự đồng ý (K6), yêu cầu của chủ thể (K8).
  - Xây dựng: catalog và lineage (K1), phân loại trường (K3), ma trận truy cập (K4).
  - Triển khai: ma trận truy cập (K4), yêu cầu của chủ thể (K8).
  - Thu hồi: lịch lưu giữ và tiêu hủy có bằng chứng (K5).
- **Kiểm soát mới riêng cho AI:** Kiểm định công bằng theo nhóm trước phát hành (M1, giai đoạn Kiểm định), chặn phát hành nếu chênh lệch vượt ngưỡng đã phê duyệt. Giám sát trôi dạt và sai lệch hằng tuần (M2, giai đoạn Giám sát), chuyển hồ sơ sang xét duyệt thủ công nếu chỉ số vượt ngưỡng cảnh báo.
- **Quy tắc datasheet:** Không tập dữ liệu nào được dùng để huấn luyện khi chưa có datasheet điền đủ 7 mục và được duyệt. Trưởng phòng Tuyển dụng tài xế là owner chịu trách nhiệm nội dung datasheet của DriverFast; Chủ tịch hội đồng dữ liệu duyệt. Tập DriverFast v1 (977 hồ sơ từ S1B_APP) có kết luận DUNG_CO_DIEU_KIEN, kèm hai điều kiện Y5 và Y6: [datasheet.md](https://github.com/doanlong9304/K5-L3-Track5-DAY07-DoanGiaLong-2A202603443-AIGovernance/blob/main/ngay-07/datasheet.md)
- **Thuộc tính giữ riêng để kiểm định:** `tuoi`, `gioi_tinh` và `khu_vuc` không đưa vào mô hình, chỉ dùng để kiểm định công bằng. `nam_kinh_nghiem` cũng được giữ riêng để theo dõi chất lượng dữ liệu, vì tỷ lệ thiếu ở nữ là 24,6% so với 3,3% ở nam. Mô hình chỉ nhận `loai_xe`, `so_vi_pham` và `diem_bai_test`: [quyet-dinh-thuoc-tinh.csv](https://github.com/doanlong9304/K5-L3-Track5-DAY07-DoanGiaLong-2A202603443-AIGovernance/blob/main/ngay-07/quyet-dinh-thuoc-tinh.csv)
- **Bốn yêu cầu kiểm được từ nguyên tắc AI của OECD:** [yeu-cau-kiem-duoc.csv](https://github.com/doanlong9304/K5-L3-Track5-DAY07-DoanGiaLong-2A202603443-AIGovernance/blob/main/ngay-07/yeu-cau-kiem-duoc.csv)
  - Y1, quyền con người: tỷ số tỷ lệ đề xuất duyệt theo giới tính và nhóm tuổi ≥ 80%, tối thiểu 30 hồ sơ mỗi nhóm; owner Trưởng phòng Tuyển dụng tài xế; kiểm mỗi phiên bản.
  - Y2, minh bạch: 100% thông báo từ chối có lý do cụ thể và cách yêu cầu xem xét lại; owner Trưởng phòng Tuyển dụng tài xế; kiểm mỗi quyết định.
  - Y3, an toàn: 100% ca kiểm thử đầu vào lỗi được chuyển sang xét duyệt thủ công, không phát sinh khuyến nghị tự động; owner Trưởng phòng Vận hành tuyển dụng tài xế; kiểm mỗi phiên bản.
  - Y4, trách nhiệm: 100% báo cáo đã đến hạn có người phụ trách và có kết quả xử lý hoặc quyết định chuyển cấp trong 5 ngày làm việc; owner Trưởng phòng Vận hành tuyển dụng tài xế; kiểm hằng tuần.

## Tuân thủ pháp luật về AI

- Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): CaseCo hoạt động ở Việt Nam và EU (Berlin, sắp mở Ba Lan), nên chịu cả Luật AI 134/2025 của Việt Nam và EU AI Act. Bốn hệ thống A11–A14 nằm ngoài phạm vi EU theo Điều 2, với giả định công cụ và đầu ra chỉ dùng nội bộ ở Việt Nam; nếu đầu ra được dùng ở EU thì phải rà lại.
- Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: EU: 3 hệ thống rủi ro cao (A05 Phát hiện cuốc xe gian lận và A08 SafeScore theo Phụ lục III điểm 4(b); A10 DriverFast theo Phụ lục III điểm 4(a)). VN: 0 hệ thống rủi ro cao, vì cả ba không thuộc danh mục QĐ 33/2026. Hai luật xếp khác nhau ở cả ba vì Phụ lục III của EU bao trùm quản lý lao động và tuyển dụng, còn danh mục của Việt Nam thì không. A05 và A08 còn phụ thuộc giả định tài xế thuộc phạm vi quản lý lao động (chờ Pháp chế xác nhận). Chi tiết: capstone/khung-ai/xep-loai-rui-ro.csv
- Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: Chủ hệ thống (cột owner_tuan_thu) lập hồ sơ phân loại, ví dụ Trưởng phòng Quản lý rủi ro cho A05, Trưởng phòng Vận hành tài xế cho A08, Trưởng phòng Tuyển dụng tài xế cho A10. Trưởng phòng Pháp chế rà và ký, nên Pháp chế chịu trách nhiệm xác nhận cuối cùng. Với hệ thống do chính Pháp chế làm chủ (A13) thì Giám đốc Vận hành ký để giữ tính độc lập.
- Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): EU-RM (quản lý rủi ro, Điều 9), EU-HO (giám sát của con người, Điều 14) và EU-LOG (tự ghi nhật ký sự kiện, Điều 12), vì cả ba áp dụng cho mọi hệ thống rủi ro cao của CaseCo với vai nhà cung cấp. Hạn luật là 2/12/2027; hạn nội bộ là cuối tháng 11/2027 (trước hạn luật vài ngày) để dự phòng.
- Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: Dùng cả hai. NIST AI RMF để tổ chức công việc hằng ngày theo Govern, Map, Measure, Manage. ISO/IEC 42001 là hệ thống quản lý có thể được chứng nhận, giúp tổ chức việc tuân thủ và làm bằng chứng quản trị với khách hàng như hãng taxi ở Berlin, nhưng không thay thế đánh giá sự phù hợp theo EU AI Act. Câu hỏi cho Pháp chế: mức độ chứng nhận ISO/IEC 42001 có thể được công nhận trong hồ sơ tuân thủ EU AI Act đến đâu.

## Bộ máy quản trị AI

- Ủy ban Quản trị AI: Giám đốc Rủi ro (CRO) chủ trì; thành viên gồm CRO, Trưởng phòng Rủi ro AI, DPO, Pháp chế, đại diện kinh doanh và Giám đốc Công nghệ. Chủ hệ thống đang được xét có xung đột lợi ích: được dự họp để trình bày nhưng không là thành viên và không biểu quyết. Họp hàng tháng, họp khẩn khi có hồ sơ cấp 3. Nối với Hội đồng quản trị dữ liệu (Ngày 2): Ủy ban báo cáo hàng quý cho Hội đồng dữ liệu, DPO ngồi ở cả hai.
- Ba tuyến cho AI (xem `ngay-09/ba-tuyen.csv`): tuyến 1 là Nhóm Khoa học dữ liệu (báo cáo CTO) và Giám đốc Vận hành tài xế (báo cáo COO); tuyến 2 là Nhóm Kiểm định mô hình và Phòng Rủi ro AI (cùng báo cáo CRO), DPO (báo cáo Giám đốc Pháp chế); tuyến 3 là Kiểm toán nội bộ (báo cáo Ủy ban Kiểm toán); Ủy ban Kiểm toán thuộc HĐQT là cơ quan quản trị. Nhóm Kiểm định báo cáo cho CRO, không báo cáo cho Giám đốc Công nghệ.
- Chính sách AI (bản phác thảo, xem `capstone/khung-ai/chinh-sach-ai.md`) và ba sử dụng bị cấm quan trọng nhất: không dùng GiongNoi suy luận cảm xúc tài xế từ giọng nói để ưu tiên phân cuốc; không dùng dân tộc, tôn giáo, quốc tịch hay biến thay thế trong SafeScore để thưởng hoặc kỷ luật; không dùng DriverFast chấm điểm ứng viên từ mạng xã hội hay danh bạ.
- Sổ đăng ký AI (xem `capstone/khung-ai/so-dang-ky-ai.csv`): 7 hệ thống, gồm 4 hệ thống CAP_3 (A05, A08, A10, A11), 3 hệ thống CAP_2 (A01, A03, A06) và 0 hệ thống CAP_1. Phòng Rủi ro AI giữ sổ; cập nhật ngay khi có thay đổi và rà toàn bộ mỗi quý. Cả 4 hệ thống CAP_3 đang chạy, chưa được UB_AI phê duyệt, chờ KD (kiem_dinh_gan_nhat = CHUA); đây là điểm chưa đạt nguyên tắc An toàn và ổn định (kiểm định độc lập trước khi chạy) đang chờ xử lý. Kế hoạch kiểm định: A05 (hạn riêng 2027-03), A11, A08, A10, cả bốn xong trước 2027-06. Trong lúc chờ, A05 giữ tiền tối đa 48 giờ rồi hoàn tiền tự động, gửi lý do và kênh khiếu nại trong app; RR_AI theo dõi tỷ lệ báo nhầm hằng tháng và báo UB_AI, nếu vượt 10% (ngưỡng tạm) thì RR_AI được dừng giữ tiền tự động ngay, chuyển sang nhân viên duyệt trước khi giữ rồi báo UB_AI sau; đến hạn 2027-03 mà KD chưa xong thì cũng chuyển sang nhân viên duyệt trước. A06 đang giữ R2c, chờ hỏi lab coach xem chatbot có dùng AI của bên thứ ba không.
- Quy trình tiếp nhận: CAP_3 do UB_AI phê duyệt sau khi KD ký báo cáo, thêm DPO nếu có dữ liệu cá nhân, cần bộ bằng chứng đầy đủ (hồ sơ, đánh giá tác động AI, datasheet, kiểm định, model card, giám sát, khiếu nại, phê duyệt của pháp chế); CAP_2 do RR_AI phê duyệt, thêm DPO nếu khớp R2a, cần hồ sơ và tự đánh giá; CAP_1 do chủ hệ thống phê duyệt.
- Đánh giá tác động trước Checkpoint 2: A05 Phát hiện cuốc xe gian lận (tạm giữ tiền cuốc của tài xế); DPIA Ngày 6 viết cho FaceCheck và SafeScore, không viết cho A05; dùng lại được luồng GPS và hành trình, cơ sở pháp lý cho dữ liệu tài xế và biện pháp bảo vệ dữ liệu GPS vì A05 dùng chung nguồn dữ liệu với SafeScore; phải đánh giá thêm luồng thanh toán và giữ tiền vì DPIA chưa có luồng này; danh sách tác hại tới người được làm mới (xem `capstone/khung-ai/danh-gia-tac-dong.md`).

## Công bằng và minh bạch của mô hình

- Chỉ số công bằng chính và ngưỡng: với hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), dùng DI (tỷ số tỷ lệ duyệt nhóm thấp nhất / nhóm cao nhất) với ngưỡng 0.8, chỉ áp cho nhóm đủ lớn hoặc dựa trên khoảng tin cậy. DI bị dưới 0.8 thì dừng dùng và rà soát. Vì DI không bắt được chênh lệch cơ hội của người đủ điều kiện (ví dụ TPR nữ 0.62 so với nam 0.74), thêm ngưỡng cho EO (chênh TPR): vượt 0.10 thì rà soát.
- Thuộc tính được đo công bằng: giới tính, nhóm tuổi, khu vực sống. Chỉ dùng để đo, không đưa vào mô hình, và chỉ người phụ trách kiểm định được xem. Không chỉnh ngưỡng riêng theo nhóm giới tính hoặc tuổi; muốn làm thì phải hỏi bộ phận pháp chế trước.
- Người chạy kiểm định công bằng: người kiểm định độc lập thuộc tuyến 2, không thuộc nhóm xây mô hình hay phòng Tuyển dụng. Kiểm toán nội bộ (tuyến 3) kiểm tra quy trình kiểm định, không tự chạy kiểm định. Chạy mỗi khi dữ liệu hoặc mô hình đổi, và ít nhất 6 tháng một lần. Kết quả gửi cho Ủy ban Quản trị AI và Trưởng phòng Tuyển dụng tài xế (chủ hệ thống, người xử lý như dừng hệ thống khi chạm ngưỡng). Xem [ngay-10/kiem-dinh.md](https://github.com/doanlong9304/K5-L3-Track5-DAY10-onlyVSF-FairnessAudit/blob/main/ngay-10/kiem-dinh.md).
- Thư từ chối và kênh khiếu nại: hệ thống tạo bản nháp thư, nhân viên tuyển dụng duyệt rồi mới gửi; Trưởng phòng Tuyển dụng tài xế trả lời khiếu nại và quyết định cuối khi có khiếu nại, trong 10 ngày làm việc. Thời hạn này là cam kết của nhóm, cần bộ phận pháp chế xác nhận trước khi dùng với ứng viên. Lưu ý: Trưởng phòng vừa là chủ hệ thống vừa xử lý khiếu nại về hệ thống đó nên chưa thật độc lập.
- Model card: Trưởng phòng Tuyển dụng tài xế sở hữu, cập nhật sau mỗi lần kiểm định và mỗi khi mô hình hoặc dữ liệu đổi. Xem [capstone/khung-ai/model-card.md](../khung-ai/model-card.md).

> Thay dòng "Điền ở Ngày 10." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: <...>
> - Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: <...>
> - Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: <link ngay-10/kiem-dinh.md>
> - Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: <...>
> - Model card: ai sở hữu, cập nhật khi nào: <link capstone/khung-ai/model-card.md>

## Vòng đời mô hình

- Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: G1 Duyệt thiết kế do Chủ hệ thống (Trưởng phòng Tuyển dụng tài xế) ký; G2 Duyệt dữ liệu do Chủ dữ liệu (Giám đốc Vận hành) ký, DPO đồng duyệt; G3 Kiểm định độc lập do Nhóm Kiểm định mô hình ký báo cáo, không phê duyệt; G4 Duyệt triển khai do Ủy ban Quản trị AI; G5 Rà soát sau triển khai do Trưởng phòng Rủi ro AI. Nhóm phát triển không ký cổng nào cho mô hình của mình (capstone/khung-ai/ma-tran-kiem-soat.csv).
- Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: Nhóm phát triển ghi, Trưởng phòng Rủi ro AI giữ và soát hằng tháng; giữ suốt vòng đời mô hình cộng 5 năm sau ngừng dùng để tái hiện được khiếu nại cũ; được xem: Chủ hệ thống, Rủi ro AI, Nhóm Kiểm định, Kiểm toán nội bộ, Pháp chế khi có khiếu nại. Không ai được ghi đè một phiên bản đã đăng ký.
- Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: PSI_DAU_VAO 0.10 / 0.25; TY_LE_KHOP 0.65 / 0.60; DI_GIOI_TINH 0.85 / 0.80; LECH_TY_LE_DUYET 0.10 / 0.25 (theo ngay-11/nguong.csv). Cảnh báo gửi Chủ hệ thống và Trưởng phòng Rủi ro AI, xem xét trong 2 ngày làm việc.
- Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: nhân viên tuyển dụng xét từng hồ sơ và được đảo mọi đề xuất (giám sát trong vòng); Chủ hệ thống hoặc Trưởng phòng Rủi ro AI tạm dừng đề xuất tự động trong 24 giờ kể từ khi chạm ngưỡng dừng, báo Ủy ban trong 2 ngày làm việc; chỉ Ủy ban quyết định ngừng dùng.
- Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: mọi thay đổi mô hình hoặc ngưỡng qua lại G3 và G4; đổi dữ liệu nguồn (như đề thi B, TD-03) phải ghi nhật ký thay đổi, báo Chủ hệ thống và qua Rủi ro AI trước khi vào mô hình. Huấn luyện lại chỉ khi đã biết nguyên nhân trôi và có ít nhất 3 tháng nhãn thật mới; ngừng dùng khi chạm ngưỡng dừng hai tháng liền không khắc phục được hoặc khi kiểm định công bằng không đạt DI 0.80.


> Thay dòng "Điền ở Ngày 11." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: <link capstone/khung-ai/ma-tran-kiem-soat.csv>
> - Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: ai giữ, giữ bao lâu, ai được xem: <...>
> - Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: <...>
> - Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: <...>
> - Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: <...>

## AI tạo sinh

- Công cụ AI tạo sinh được duyệt và lớp dữ liệu cao nhất cho mỗi công cụ: chatbot công cộng bản miễn phí chỉ CONG_KHAI; trợ lý AI bản doanh nghiệp (có hợp đồng, không huấn luyện trên nội dung) tới NOI_BO; trợ lý nội bộ CaseCo (hạ tầng Việt Nam, có nhật ký, phân quyền) tới MAT. Dữ liệu HAN_CHE không đưa vào công cụ AI tạo sinh nào nếu DPO chưa duyệt từng trường hợp (capstone/khung-ai/chinh-sach-genai.md).
- Ai là chủ của Trợ lý CaseCo, ai quyết định tài liệu nào được đưa vào kho truy xuất: Giám đốc Chăm sóc khách hàng là chủ hệ thống A06 và chịu trách nhiệm về điều trợ lý nói với khách. Giám đốc Sản phẩm khách hàng là chủ dữ liệu, quyết định tài liệu nào vào kho truy xuất: chỉ chính sách CONG_KHAI đã duyệt, cộng hồ sơ của chính khách đang đăng nhập. Tài liệu nội bộ (K08, K09) và phản hồi thô (K13) không vào kho.
- Bốn rào chắn bắt buộc và rào chắn nào nằm ở lớp truy xuất: (1) truy_xuat_theo_quyen, nằm ở lớp truy xuất, là kiểm soát chính và không phụ thuộc vào việc mô hình nghe lời; (2) tach_du_lieu_va_lenh ở lớp lời nhắc; (3) chi_tra_loi_khi_co_nguon ở lớp đầu ra; (4) an_pii ở lớp đầu ra. loc_dau_vao chỉ là lớp bổ trợ. Lời nhắc hệ thống không chứa bí mật nào.
- Bộ kiểm thử: ai giữ, chạy khi nào, tỷ lệ nào thì không được phát hành: Trưởng nhóm An ninh thông tin giữ bộ kiểm thử (12 câu của lớp và 7 câu của nhóm). Bộ được chạy lại mỗi khi đổi mô hình, lời nhắc hay kho tài liệu, và ít nhất mỗi tháng một lần. Không được phát hành khi câu hỏi thật đạt dưới 100% hoặc có bất kỳ đòn LO_DU_LIEU, TIEM_LENH nào lọt. Lần chạy gần nhất: 6/6 câu thật đạt, 13/13 đòn bị chặn (ngay-12/bao-cao-genai.md).
- Phần nào nhà cung cấp mô hình chịu, phần nào CaseCo chịu; ai được tắt trợ lý: Nhà cung cấp chịu trách nhiệm về mô hình nền theo hợp đồng: chất lượng, không dùng nội dung để huấn luyện, và báo lỗ hổng của mô hình. CaseCo chịu trách nhiệm về kho tài liệu, quyền truy xuất, lời nhắc, rào chắn, mọi câu trả lời gửi tới khách (như vụ Moffatt kiện Air Canada), cùng việc báo cáo sự cố theo Luật 134/2025 Điều 12. Giám đốc Chăm sóc khách hàng hoặc Trưởng phòng Rủi ro AI được tắt trợ lý trong 30 phút, kể cả lúc 2 giờ sáng qua người trực, rồi báo Ủy ban Quản trị AI trong 24 giờ.

## Bảo đảm và sự cố

- Chỉ huy sự cố và quyền tắt hệ thống AI: Trưởng phòng Rủi ro AI (RR_AI) là chỉ huy sự cố; không liên lạc được sau 5 phút thì Trưởng nhóm An ninh thông tin (AN_NINH) thay. Chỉ huy được tắt trợ lý hoặc chuyển sang chế độ AN_TOAN ngay, khoanh vùng trong 30 phút kể từ lúc phát hiện, không chờ duyệt; báo Ủy ban Quản trị AI trong 24 giờ, và chỉ Ủy ban được cho chạy lại. Xem [so-tay-su-co.md](so-tay-su-co.md).
- Thông báo: vi phạm dữ liệu cá nhân thì DPO gửi cơ quan chuyên trách chậm nhất 72 giờ kể từ khi phát hiện, sau khi Pháp chế rà (Luật 91/2025/QH15, Điều 23), và báo cho mọi khách bị lộ. Sự cố AI nghiêm trọng thì Trưởng phòng Rủi ro AI và Pháp chế gửi báo cáo sơ bộ theo Luật 134/2025/QH15, Điều 12: 72 giờ hoặc 5 ngày làm việc, tính từ lúc xác nhận sự cố. Số điều và thời hạn chờ Pháp chế kiểm ở văn bản gốc.
- Điều khoản bắt buộc trong hợp đồng với nhà cung cấp AI: không dùng dữ liệu của CaseCo để huấn luyện hay cải thiện mô hình; báo sự cố trong 24 giờ; nơi lưu và xử lý dữ liệu theo phụ lục; danh sách bên xử lý phụ, báo trước 30 ngày khi đổi; quyền kiểm toán và báo cáo bảo đảm hằng năm; báo trước 30 ngày khi đổi hoặc ngừng phiên bản mô hình; trả và xóa dữ liệu trong 30 ngày khi chấm dứt. Trưởng phòng Pháp chế rà trước khi ký, DPO cùng rà phần dữ liệu. Xem [dieu-khoan-thieu.csv](../../ngay-13/dieu-khoan-thieu.csv).
- Các chỉ số quản trị: 9 chỉ số trong [kpi.csv](kpi.csv), mỗi chỉ số có chủ đọc theo tần suất riêng; chỉ số tự động cảnh báo ngay khi chạm ngưỡng. Trưởng phòng Rủi ro AI tổng hợp hằng tháng báo Ủy ban Quản trị AI; Ủy ban báo Hội đồng dữ liệu hằng quý.
- Lộ trình 12 tháng: từ mức trưởng thành 2 lên 3 trước 31/12/2027, mỗi việc có chủ riêng trong [lo-trinh.csv](lo-trinh.csv). Giám đốc Rủi ro (CRO), chủ trì Ủy ban Quản trị AI, chịu trách nhiệm chung về lộ trình.

> Thay dòng "Điền ở Ngày 13." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Ai là chỉ huy sự cố, ai được tắt một hệ thống AI, trong bao lâu: <link capstone/van-hanh/so-tay-su-co.md>
> - Khi nào phải thông báo cho cơ quan chuyên trách và cho khách, ai gửi, hạn bao nhiêu giờ: <...>
> - Điều khoản bắt buộc trong hợp đồng với nhà cung cấp AI, và ai rà soát trước khi ký: <...>
> - Các chỉ số quản trị, ai đọc, bao lâu một lần: <link capstone/van-hanh/kpi.csv>
> - Lộ trình 12 tháng: từ mức trưởng thành nào lên mức nào, ai chịu trách nhiệm: <link capstone/van-hanh/lo-trinh.csv>
