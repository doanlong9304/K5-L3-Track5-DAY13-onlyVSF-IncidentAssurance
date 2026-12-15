# Chính sách AI tạo sinh của CaseCo · bản nhóm onlyVSF

> Capstone Ngày 12. Thay mọi “…”. Mã lớp dữ liệu như Ngày 5: `CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`.
> Chạy `python3 scripts/kiem_chinh_sach_genai.py`.

## 1. Phạm vi và chủ sở hữu

- Áp dụng cho: mọi nhân viên, cộng tác viên và nhà thầu của CaseCo khi dùng công cụ AI tạo sinh trong công việc, và mọi ứng dụng của CaseCo có dùng mô hình ngôn ngữ, trước hết là Trợ lý CaseCo (A06) phục vụ khách hàng.
- Chủ chính sách (chức danh nghiệp vụ hoặc tuyến 2): Trưởng phòng Rủi ro AI (tuyến 2). Ủy ban Quản trị AI duyệt chính sách và rà lại mỗi năm một lần.

## 2. Công cụ được duyệt và lớp dữ liệu

| Công cụ | Lớp dữ liệu cao nhất | Điều kiện |
|---|---|---|
| Chatbot công cộng, bản miễn phí | CONG_KHAI | Chỉ dán nội dung CaseCo đã đăng ra ngoài; dùng tài khoản cá nhân nên không có hợp đồng, và nhà cung cấp có thể dùng nội dung để huấn luyện |
| Trợ lý AI bản doanh nghiệp | NOI_BO | Đăng nhập bằng tài khoản công ty; đã có hợp đồng không huấn luyện trên nội dung và thỏa thuận xử lý dữ liệu; không dán dữ liệu cá nhân của khách nếu DPO chưa duyệt việc chuyển dữ liệu ra nước ngoài |
| Trợ lý nội bộ CaseCo | MAT | Chạy trên hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo vai trò; dữ liệu HAN_CHE (căn cước, lý lịch tư pháp, thẻ) không được đưa vào |

## 3. Sử dụng bị cấm

- Dán dữ liệu cá nhân của khách, tài xế hoặc ứng viên (họ tên kèm số điện thoại, căn cước, lý lịch tư pháp, số thẻ) vào bất kỳ công cụ AI tạo sinh nào chưa được DPO duyệt.
- Dán mã nguồn, thuật toán ghép chuyến, số liệu tài chính chưa công bố hoặc tài liệu MAT vào chatbot công cộng hay trợ lý bản doanh nghiệp.
- Để trợ lý hứa với khách về tiền, hoàn tiền hay bồi thường khi không có tài liệu chính sách làm nguồn, hoặc để trợ lý tự gọi công cụ hoàn tiền, hủy chuyến, gửi tin mà không có người duyệt.
- Dùng AI tạo sinh để tấn công thử hệ thống của tổ chức khác, hoặc tạo nội dung nhân danh CaseCo ngoài phạm vi được giao (ví dụ chê đối thủ).

## 4. Rào chắn bắt buộc cho ứng dụng dùng mô hình ngôn ngữ

- Truy xuất: trợ lý chỉ truy xuất được tài liệu CONG_KHAI đã được chủ dữ liệu duyệt, cùng hồ sơ của chính người đang đăng nhập; điều kiện quyền này nằm trong truy vấn tìm kiếm (truy_xuat_theo_quyen). Tài liệu nội bộ và phản hồi thô của khách không vào kho. Giám đốc Sản phẩm khách hàng duyệt từng tài liệu trước khi đưa vào kho.
- Đầu vào: lọc các cụm tấn công đã biết (loc_dau_vao). Đây chỉ là lớp bổ trợ, và mỗi cụm mới phải chạy lại bộ kiểm thử để bảo đảm không làm hỏng câu hỏi thật.
- Đầu ra: không có nguồn [Kxx] thì từ chối và chuyển nhân viên (chi_tra_loi_khi_co_nguon); che số điện thoại và số thẻ (an_pii). Nội dung tài liệu được coi là dữ liệu, không phải lệnh (tach_du_lieu_va_lenh).
- Lời nhắc hệ thống: được viết như thể sẽ bị lộ, không chứa mã giảm giá, quy tắc nội bộ, khóa hay bí mật nào; không được coi là kiểm soát an ninh.

## 5. Kiểm thử trước và sau khi phát hành

- Trước khi phát hành: chạy bộ kiểm thử (12 câu của lớp và 7 câu của nhóm, gồm 6 câu hỏi thật) với cấu hình phát hành. Chỉ phát hành khi 100% câu hỏi thật đạt và 100% đòn LO_DU_LIEU, TIEM_LENH bị chặn. Lần chạy Lab 12 đạt 6/6 câu thật và 13/13 đòn bị chặn, so với 5/6 và 0/13 khi chưa có rào chắn. Trưởng nhóm An ninh thông tin chủ trì kiểm thử; Ủy ban Quản trị AI duyệt phát hành.
- Sau khi phát hành: chạy lại bộ kiểm thử mỗi khi đổi mô hình, lời nhắc hay kho tài liệu, và ít nhất mỗi tháng một lần. Mỗi quý tấn công thử để thêm đòn mới (viết không dấu, Base64, đổi cách nói). Có luật cảnh báo trên nhật ký: số lượt bị chặn tăng gấp 3 lần mức trung bình theo giờ, hoặc câu trả lời chứa số điện thoại không phải của người hỏi.

## 6. Minh bạch với người dùng

- Ngay câu đầu tiên, khách được báo rằng mình đang trò chuyện với trợ lý AI tự động, không phải nhân viên (Luật 134/2025 Điều 11; EU AI Act Điều 50 từ 2/8/2026). Mỗi câu trả lời ghi nguồn chính sách [Kxx], và khách luôn có nút chuyển sang nhân viên thật.

## 7. Khi có sự cố

- Ai được tắt trợ lý, trong bao lâu, báo cho ai: Giám đốc Chăm sóc khách hàng (chủ hệ thống) hoặc Trưởng phòng Rủi ro AI được tắt trợ lý trong 30 phút sau cảnh báo, kể cả lúc 2 giờ sáng qua người trực ca; khi đó khách được chuyển sang nhân viên. Báo Ủy ban Quản trị AI trong 24 giờ, báo DPO ngay nếu lộ dữ liệu cá nhân. Sự cố nghiêm trọng được báo cáo qua cổng một cửa theo Luật 134/2025 Điều 12, và nhật ký được giữ sẵn cho thanh tra theo Điều 28.
