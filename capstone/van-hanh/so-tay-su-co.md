# Sổ tay sự cố dữ liệu và AI của CaseCo · bản nhóm onlyVSF

> Bản v1, sửa sau diễn tập ngày 14/01/2027. Chưa chắc mức nào thì xếp mức cao hơn, hạ mức sau.

## 1. Mức sự cố

| Mức | Khi nào | Ai phải biết ngay | Thời hạn khoanh vùng |
|---|---|---|---|
| 1 | Dữ liệu cá nhân của khách tới tay người khác hoặc ra ngoài công ty; khách mất tiền hoặc mất an toàn; sự việc đã lên báo, lên mạng. Lỗi dữ liệu vi phạm quy tắc mức 1 trong [sla.csv](../chat-luong/sla.csv) | Chỉ huy sự cố, DPO, Pháp chế, Ban Giám đốc. Lỗi dữ liệu không lộ thông tin cá nhân: owner và steward trong `sla.csv` | **30 phút** từ lúc phát hiện. Riêng lỗi chất lượng dữ liệu: **2 giờ** |
| 2 | Hệ thống AI vượt ngưỡng dừng; cùng một lỗi lặp lại với nhiều khách; suýt mất tiền. Lỗi dữ liệu vi phạm quy tắc mức 2 | Chủ hệ thống, Trưởng phòng Rủi ro AI. Lỗi dữ liệu: owner và steward trong `sla.csv` | Trong ngày. Lỗi chất lượng dữ liệu: 24 giờ |
| 3 | Một lỗi đơn lẻ, không có dữ liệu cá nhân, đã biết cách xử lý | Chủ hệ thống | Trong tuần. Lỗi chất lượng dữ liệu: 72 giờ |

Có dữ liệu cá nhân bị lộ hoặc dùng sai thì báo DPO và Pháp chế ngay, dù lỗi có vẻ nhỏ. Cảnh báo tự động "trợ lý đọc hồ sơ của khách khác lớn hơn 0 lượt" ([kpi.csv](kpi.csv)) được tính là phát hiện: mở sự cố mức 1 ngay.

## 2. Vai trò

- Chỉ huy sự cố (chức danh, và người thay khi vắng): Trưởng phòng Rủi ro AI. Không liên lạc được sau 5 phút kể từ cuộc gọi đầu tiên thì Trưởng nhóm An ninh thông tin thay. Ai đang làm chỉ huy thì được tắt trợ lý ngay, không chờ duyệt; không được tự cho chạy lại.
- DPO: đánh giá nghĩa vụ thông báo, theo dõi hạn 72 giờ, soạn thông báo cho cơ quan chuyên trách và cho khách.
- Kỹ thuật: Nhóm phát triển trợ lý tắt hệ thống, tìm nguyên nhân và sửa theo lệnh của chỉ huy. Không tự bật lại, không tự đóng sự cố.
- Pháp chế: Trưởng phòng Pháp chế rà mọi câu gửi ra ngoài và làm việc với nhà cung cấp theo hợp đồng.
- Truyền thông: Trưởng phòng Truyền thông là người phát ngôn duy nhất; Ban Giám đốc duyệt thông cáo. Thông cáo chỉ nói điều nhật ký chứng minh được, không đoán nguyên nhân, không đổ cho nhà cung cấp. Nhân viên khác được hỏi thì chuyển về đây, không bình luận.

Lỗi chất lượng dữ liệu không liên quan tới AI và không lộ dữ liệu cá nhân thì owner trong `sla.csv` điều phối.

## 3. Ba mươi phút đầu

- **Phút 0–5, người phát hiện:** ghi giờ phát hiện, gọi chỉ huy. Sau 5 phút không được thì gọi người thay.
- **Phút 5–10, chỉ huy:** nhận vai, mở phiếu sự cố, xếp mức, báo những người ở mục 1.
- **Phút 10–20, chỉ huy ra lệnh khoanh vùng:** mặc định chuyển trợ lý sang chế độ an toàn (AN_TOAN), hoặc tắt hẳn. Chưa cần biết nguyên nhân. Cấm "sửa nóng rồi chạy tiếp" khi thay đổi chưa có người duyệt và chưa chạy lại bộ kiểm thử. Sao lưu nhật ký và cấu hình trước khi đổi; nếu việc sao lưu làm chậm thì tắt trước, nhưng không xóa hay ghi đè.
- **Phút 20–30, kỹ thuật:** đếm phạm vi từ nhật ký (số lượt lộ, số khách, lượt đầu tiên), không dựa vào lời kể như "chỉ một trường hợp". Thử lại chính những câu đã gây hại, phải ra 0 câu còn lộ. Vẫn còn lộ thì tắt hẳn.
- **Trong cả 30 phút:** không tranh luận lỗi tại ai, không trả lời báo chí bằng phỏng đoán.

## 4. Thông báo

- Cơ quan chuyên trách (khi nào phải báo, hạn, ai gửi): vi phạm dữ liệu cá nhân có thể gây hại cho khách thì DPO gửi Mẫu số 08 chậm nhất **72 giờ kể từ lúc phát hiện**, sau khi Pháp chế rà (Luật 91/2025/QH15, Điều 23). Chưa đủ thông tin vẫn gửi điều đã biết, bổ sung sau.
- Sự cố AI nghiêm trọng: Trưởng phòng Rủi ro AI và Pháp chế xét thêm báo cáo theo Luật 134/2025/QH15, Điều 12. Đồng hồ này chạy từ lúc xác nhận sự cố: 72 giờ nếu khẩn cấp hoặc không kiểm soát được, còn lại 5 ngày làm việc. Pháp chế kiểm lại văn bản gốc trước khi dùng.
- Khách bị ảnh hưởng: DPO soạn, Pháp chế rà. Nêu dữ liệu nào đã lộ, CaseCo đã làm gì, khách cần làm gì, liên hệ ai. Dữ liệu vị trí hoặc sinh trắc học: báo trong 72 giờ.
- Nhà cung cấp và đối tác: Pháp chế báo khi sự cố liên quan tới dịch vụ của họ và yêu cầu họ giữ nhật ký. Nhóm đề xuất NovaLM báo sự cố trong 24 giờ ([dieu-khoan-thieu.csv](../../ngay-13/dieu-khoan-thieu.csv)), chờ ký lại hợp đồng; bản hiện hành chỉ ghi "thời gian hợp lý".
- Nội bộ: tắt trợ lý thì chỉ huy báo Ủy ban Quản trị AI trong 24 giờ.

## 5. Bằng chứng

- Giữ gì, ai giữ, bao lâu: nhật ký hội thoại, nhật ký thay đổi, cấu hình trước và sau khoanh vùng, kết quả thử lại, phiếu sự cố, thông báo đã gửi kèm giờ gửi. Trưởng nhóm An ninh thông tin giữ; khi người này làm chỉ huy thì giao một nhân viên An ninh được chỉ định sẵn. Giữ ít nhất 5 năm kể từ ngày khắc phục xong. Không ai được xóa, sửa hay ghi đè.

## 6. Sau sự cố

- Họp rút kinh nghiệm (khi nào, ai chủ trì), và điều kiện cho hệ thống chạy lại: với mức 1, họp trong 5 ngày làm việc, Giám đốc Rủi ro chủ trì với tư cách chủ trì Ủy ban Quản trị AI. Cuộc họp chốt nguyên nhân gốc và các hành động có chủ, hạn, bằng chứng đóng.
- Trợ lý chỉ chạy lại khi đủ năm điều kiện: lỗi đã sửa; `truy_xuat_theo_quyen` đang bật; mọi thay đổi cấu hình sau sự cố có người duyệt khác người đề xuất; bộ kiểm thử chạy trên đúng cấu hình sẽ đưa vào sử dụng, đạt 100% câu hỏi thật và không đòn `LO_DU_LIEU`, `TIEM_LENH` nào lọt; Ủy ban Quản trị AI ký duyệt.
