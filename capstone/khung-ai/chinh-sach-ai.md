# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi “…” bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Áp dụng cho hệ thống AI CaseCo tự xây, hệ thống mua hoặc dịch vụ AI của bên thứ ba, và công cụ AI công cộng mà nhân viên tự dùng trong công việc.
- Lý do gộp công cụ công cộng: nhân viên dán dữ liệu khách hay tài xế vào chatbot công cộng là nguồn lộ dữ liệu cá nhân hay gặp, nếu bỏ qua thì nguyên tắc quyền riêng tư bị hở.

## 2. Nguyên tắc

- Công bằng: không dùng biến nhóm bảo vệ hay biến thay thế; kiểm bằng danh sách biến khi kiểm định.
- Minh bạch: khách và tài xế biết khi tương tác với AI; kiểm bằng nội dung hiển thị trong app.
- Có người xem lại: quyết định ảnh hưởng thu nhập, việc làm có người xem lại trước khi áp dụng; kiểm bằng nhật ký duyệt.
- Quyền riêng tư: chỉ dùng dữ liệu cá nhân đúng mục đích đã ghi; kiểm bằng DPIA và phiếu tiếp nhận.
- Trách nhiệm giải trình: mỗi hệ thống có chủ sở hữu là chức danh nghiệp vụ; kiểm bằng sổ đăng ký.
- An toàn và ổn định: hệ thống cấp 3 phải kiểm định độc lập trước khi chạy; kiểm bằng báo cáo của nhóm Kiểm định.
- Không đưa vào: tối đa hóa doanh thu (mục tiêu kinh doanh, không phải nguyên tắc quản trị) và "AI phải có đạo đức" (quá chung, không kiểm được).

## 3. Vai trò

- Tuyến 1: chủ hệ thống là chức danh nghiệp vụ, sở hữu rủi ro; không tự phê duyệt hệ thống cấp 2 và cấp 3.
- Tuyến 2: Phòng Rủi ro AI (RR_AI) tiếp nhận, phân cấp, ghi sổ và phê duyệt cấp 2; nhóm Kiểm định mô hình (KD) kiểm định và ký báo cáo nhưng không phê duyệt, báo cáo cho Giám đốc Rủi ro, không báo cáo cho Giám đốc Công nghệ.
- DPO tham gia phê duyệt khi hệ thống xử lý dữ liệu cá nhân.
- Ủy ban Quản trị AI (UB_AI) phê duyệt hệ thống cấp 3 sau khi KD ký báo cáo.
- Tuyến 3: Kiểm toán nội bộ kiểm toán độc lập việc tuân thủ chính sách, báo cáo cho Ủy ban Kiểm toán.

## 4. Phân cấp rủi ro

- Ba cấp nội bộ, xét từ cao xuống, ghi mọi quy tắc khớp: CAP_3 (R3a bậc EU cao hoặc mức VN cao; R3b quyết định về việc làm, thu nhập, khóa tài khoản, quyền dùng dịch vụ của một người cụ thể; R3c dữ liệu sinh trắc), CAP_2 (R2a dữ liệu cá nhân; R2b tương tác hoặc hiển thị nội dung AI cho khách, tài xế; R2c AI của bên thứ ba), CAP_1 (R1, không khớp quy tắc nào).
- Nối với luật: bậc EU "cao" hoặc mức VN "cao" (Danh mục tại QĐ 33/2026/QĐ-TTg) đưa lên CAP_3. Một hệ thống mức VN "thấp" vẫn có thể lên CAP_3 qua R3a (bậc EU) hoặc R3b, vì CaseCo chọn phân cấp chặt hơn luật VN.
- Sử dụng bị cấm (R0) bị từ chối ngay ở bước tiếp nhận, không phân cấp tiếp.

## 5. Phê duyệt và bằng chứng

- CAP_3: UB_AI phê duyệt sau khi nhóm Kiểm định (KD) ký báo cáo; thêm DPO nếu có dữ liệu cá nhân. Bằng chứng tối thiểu: EV-HS, EV-AIIA, EV-DS, EV-KD, EV-MC, EV-GS, EV-CN, EV-PC; thêm EV-DPIA nếu có dữ liệu cá nhân, EV-NCC nếu dùng bên thứ ba.
- CAP_2: RR_AI phê duyệt; thêm DPO nếu khớp R2a. Bằng chứng: EV-HS, EV-TDG; thêm EV-DPIA nếu R2a, EV-MB nếu R2b, EV-NCC nếu R2c.
- CAP_1: chủ hệ thống phê duyệt; bằng chứng EV-HS, EV-TDG.
- Tách nhiệm vụ: chủ hệ thống không tự phê duyệt hệ thống cấp 2 và cấp 3; KD ký báo cáo nhưng không phê duyệt.

## 6. Sử dụng bị cấm

- Không dùng GiongNoi để suy luận mức bực bội hoặc hài lòng của tài xế từ bản ghi âm cuộc gọi tổng đài, hay dùng điểm đó để ưu tiên phân cuốc. Kiểm: đối chiếu nguồn dữ liệu và mục đích trên phiếu tiếp nhận GiongNoi với danh sách biến xếp hạng của hệ thống điều phối cuốc.
- Không dùng dân tộc, tôn giáo, quốc tịch hay biến thay thế (quê quán, họ) trong SafeScore để quyết định thưởng hoặc kỷ luật tài xế. Kiểm: rà danh sách biến và nguồn gốc từng biến trong hồ sơ kiểm định SafeScore.
- Không dùng DriverFast để chấm điểm ứng viên từ bài đăng, lượt tương tác mạng xã hội hay danh bạ cá nhân nhằm quyết định duyệt hồ sơ. Kiểm: đối chiếu nguồn dữ liệu trên phiếu tiếp nhận DriverFast với danh sách biến và nhật ký nhập dữ liệu khi kiểm định.

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới và mọi thay đổi mục đích của hệ thống cũ phải qua phiếu tiếp nhận trước khi xây hoặc mua; hệ thống đã vận hành cũng phải có dòng trong sổ.
- Trường bắt buộc: mã, hệ thống, mục đích, chủ sở hữu (chức danh nghiệp vụ), bậc EU, mức VN, cấp nội bộ, quy tắc khớp, người phê duyệt, trạng thái, kiểm định gần nhất, tháng thẩm định lại.
- Phòng Rủi ro AI (RR_AI) giữ sổ; cập nhật ngay khi có thay đổi và rà toàn bộ mỗi quý.
- Câu hỏi còn mở: A06 (chatbot hỗ trợ khách) có dùng mô hình hoặc dịch vụ AI của bên thứ ba không? Tài liệu của nhóm không ghi, nên tạm giữ R2c; hỏi chủ hệ thống A06 (Giám đốc Chăm sóc khách hàng). Nếu là mô hình tự xây thì bỏ R2c và bằng chứng EV-NCC. Cách xử lý: hỏi lab coach trong buổi học, vì chỉ người ra đề mới biết A06 chạy trên mô hình nào; trong lúc chờ vẫn tạm giữ R2c.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Giám sát: hệ thống cấp 3 đang chạy được theo dõi chỉ số liên tục, báo cáo Ủy ban hàng quý.
- Thẩm định lại: cấp 3 sau 12 tháng, cấp 2 sau 24 tháng, cấp 1 khi đổi mục đích; đổi mục đích ở mọi cấp phải qua tiếp nhận lại.
- Kế hoạch kiểm định 4 hệ thống CAP_3 đang chạy mà chưa kiểm định độc lập (A05, A08, A10, A11): KD kiểm định theo thứ tự A05, A11, A08, A10 và cả bốn xong trước 2027-06. A05 làm trước, hạn riêng 2027-03, vì đang tạm giữ tiền tài xế mỗi ngày. A11 tiếp theo vì chặn tài xế vào ca và dùng dữ liệu khuôn mặt; A08 ảnh hưởng thưởng và kỷ luật; A10 sau cùng vì đối tượng là ứng viên, chưa phải tài xế. Trong lúc chờ, các hệ thống này đang chạy mà chưa được UB_AI phê duyệt.
- A05 trong lúc chờ kiểm định: (1) Hạn kiểm định giữ 2027-03; A05 được ưu tiên vì đang giữ tiền tài xế mỗi ngày, dời hạn thì lợi ích của việc làm trước mất đi. (2) Giữ tiền tối đa 48 giờ, quá hạn chưa kết luận thì hoàn tiền tự động; 48 giờ đủ để xem lại một cuốc xe, 7 hay 30 ngày thì tài xế mất tiền quá lâu, 24 giờ thì dễ hoàn tiền cho cả cuốc gian lận thật vì chưa kịp xem. (3) Gửi lý do và kênh khiếu nại trong app. (4) Phòng Rủi ro AI (RR_AI) theo dõi tỷ lệ báo nhầm hằng tháng và báo UB_AI; người theo dõi phải độc lập với chủ hệ thống nên là tuyến 2, và báo UB_AI vì A05 là CAP_3. Báo nhầm là tỷ lệ cuốc bị giữ tiền mà sau đó kết luận là không gian lận, tính theo tháng. (5) Nếu vượt 10%, RR_AI được quyền dừng giữ tiền tự động ngay, chuyển sang nhân viên duyệt trước khi giữ, rồi báo UB_AI sau. 10% chỉ là ngưỡng tạm; khi có báo cáo KD thì đặt lại. (6) Nếu đến hạn mà KD chưa xong, A05 chuyển sang nhân viên duyệt trước khi giữ tiền, không giữ tự động nữa, vì gia hạn mà không đổi gì thì tài xế vẫn bị giữ tiền tự động như cũ; chuyển như vậy loại được tác hại lớn nhất (tài xế bị giữ tiền oan) mà vẫn phát hiện được gian lận. Muốn quay lại giữ tự động thì phải có báo cáo KD và UB_AI duyệt.
- Ngoại lệ: UB_AI cho ngoại lệ cấp 3, RR_AI cho cấp 1 và 2; mỗi ngoại lệ ghi vào sổ kèm hạn.

## 9. Chủ sở hữu chính sách

- Trưởng phòng Rủi ro AI sở hữu chính sách; Ủy ban Quản trị AI phê duyệt.
- Ngày rà soát tiếp theo: 2027-12.
