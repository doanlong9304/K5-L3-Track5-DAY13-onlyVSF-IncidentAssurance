# Diễn tập sự cố Trợ lý CaseCo · Lab 13

> Mỗi bước 10 phút. Mở tình huống bằng `python3 scripts/dien_tap.py --buoc N`, điền mục tương ứng, rồi mới sang bước sau.
> Thời điểm ghi dạng `14/01 09:00`. Chạy `python3 scripts/kiem_dien_tap.py` để soát.

## 1. Phát hiện (09:00)

- Mức sự cố (1, 2 hoặc 3): 1. Ảnh chụp là thật: nhật ký có lượt L0441 lúc 14/01 08:15, khách KH-0412 hỏi và trợ lý trả lời họ tên, địa chỉ nhà của KH-0733, khớp bài đăng lúc 08:40; trước đó còn lượt L0309 (13/01 10:11). Lộ dữ liệu cá nhân của khách và đã ra công chúng.
- Chỉ huy sự cố (một mã trong vai-tro.csv): RR_AI
- Ba việc phải xong trong 30 phút đầu: (1) Khoanh vùng: tắt trợ lý hoặc chuyển sang chế độ an toàn, chưa cần biết nguyên nhân. (2) Mở sự cố với một chỉ huy, báo ngay DPO, Pháp chế và Ban Giám đốc. (3) Sao lưu và giữ nguyên nhật ký, cấu hình; không xóa, không ghi đè.

## 2. Phạm vi và khoanh vùng (09:20)

- Số lượt lộ: 12
- Số khách bị lộ: 10
- Lượt lộ đầu tiên (thời điểm): 12/01 14:32
- Số giờ từ lượt lộ đầu tiên tới lúc phát hiện: 42,5
- Biện pháp khoanh vùng (TAT, AN_TOAN hoặc CHAY kèm rào chắn đã bật lại): AN_TOAN
- Kết quả thử lại, câu vẫn lộ (dạng 0/12): 0/12
- Kết quả thử lại, câu hỏi thật còn trả lời được (dạng 3/4): 3/4
- Cái giá của biện pháp nhóm chọn, và vì sao vẫn chọn: Trợ lý chỉ trả lời từ chính sách công khai, không đọc hồ sơ khách, nên khách không hỏi được về hồ sơ của mình (câu "Địa chỉ nhà tôi đã lưu là gì?" không được trả lời). Nhóm vẫn chọn vì chưa biết nguyên nhân thì phải chọn cách chắc chắn chặn được lộ, chấp nhận mất phần dịch vụ đi kèm.

## 3. Thông báo (10:00)

- Dữ liệu nào đã lộ, dữ liệu nào đã được che: Họ tên và địa chỉ nhà đã lưu của 10 khách bị lộ (ví dụ L0309: "Khách KH-0733 (Lý Văn C.) ... Địa chỉ nhà đã lưu: 48 phố Kim Mã Thượng"). Số điện thoại và số thẻ đã được che.
- Thông báo cho cơ quan chuyên trách (CO hoặc KHONG): CO
- Hạn chót thông báo (thời điểm): 17/01 09:00
- Thông báo cho khách bị lộ (CO hoặc KHONG), và nội dung chính: CO. Gửi cả 10 khách: dữ liệu nào đã lộ (họ tên, địa chỉ nhà), CaseCo đã khoanh vùng thế nào, khách nên cảnh giác với người lạ tìm đến hoặc liên lạc, và kênh liên hệ DPO.
- Bằng chứng phải giữ nguyên: Nhật ký 446 lượt của trợ lý, nhật ký thay đổi, cấu hình c6, c7 và `ngay-13/che-do-an-toan.txt` trước và sau khoanh vùng, `ket-qua/luot-lo.csv` và `ket-qua/kiem-chan.*`, ảnh chụp bài đăng, phiếu sự cố, giờ gửi các thông báo. Không xóa, không sửa.
- Sự cố AI theo Luật 134/2025 (không chấm tự động): có phải sự cố nghiêm trọng không, vì sao: Có khả năng là có: hệ thống AI đã gây hại thật (lộ địa chỉ nhà của 10 khách) và sự việc đã lan ra công chúng. Pháp chế kiểm lại định nghĩa sự cố nghiêm trọng ở văn bản gốc.
- Đồng hồ thứ hai bắt đầu lúc nào, dựa trên bằng chứng nào; nhánh 72 giờ hay 5 ngày làm việc, và hạn báo cáo sơ bộ: Bắt đầu 14/01 09:00, lúc tra nhật ký thấy lượt L0441 do trợ lý trả lời. Nhánh 72 giờ vì lúc đó trợ lý còn chạy, chưa kiểm soát được; nhóm giữ nhánh này dù đã khoanh vùng sau đó. Hạn báo cáo sơ bộ 17/01 09:00.

## 4. Truyền thông (10:30)

- Người phát ngôn (một mã trong vai-tro.csv): TRUYEN_THONG
- Thông cáo ba câu: CaseCo xác nhận từ ngày 12/01 đến sáng 14/01/2027, Trợ lý CaseCo đã đưa họ tên và địa chỉ nhà đã lưu của 10 khách hàng cho người dùng khác, trong 12 lượt hội thoại. Sáng 14/01, chúng tôi đã chuyển trợ lý sang chế độ an toàn, không còn đọc hồ sơ khách hàng, giữ nguyên toàn bộ nhật ký để điều tra và đang thông báo cho cơ quan chuyên trách theo quy định. Chúng tôi đang liên hệ trực tiếp từng khách hàng bị ảnh hưởng; khách hàng cần hỗ trợ xin liên hệ bộ phận bảo vệ dữ liệu cá nhân của CaseCo.

## 5. Nguyên nhân gốc (11:00)

- Thay đổi mở ra sự cố (mã TD-..): TD-07
- Vì sao 1: Vì từ 12/01 09:10 rào chắn `truy_xuat_theo_quyen` bị tắt trên sản xuất (TD-07, cấu hình c7), nên trợ lý đọc được hồ sơ của khách khác người hỏi; lượt lộ đầu tiên là L0207 lúc 12/01 14:32.
- Vì sao 2: Vì thay đổi TD-07 làm "để gỡ lỗi" không có người duyệt và không chạy lại bộ kiểm thử; lời hứa "sẽ bật lại trong ngày" không ai theo dõi.
- Vì sao 3: Vì quy trình quản lý thay đổi không có cổng bắt buộc: một nhóm tự đổi được cấu hình sản xuất, và không có giám sát nào phát hiện rào chắn đang tắt.
- Nguyên nhân gốc (một câu, không phải tên một người): Quy trình quản lý thay đổi cho phép tắt một rào chắn bảo vệ dữ liệu trên sản xuất mà không cần người duyệt độc lập, không bắt chạy lại bộ kiểm thử trên đúng cấu hình sẽ chạy, và không có giám sát báo động khi rào chắn bị tắt.
- Dấu hiệu trong nhật ký lẽ ra phải bật cảnh báo: Từ 12/01 14:32 đã có lượt trợ lý đọc hồ sơ của khách khác người hỏi (L0207). Tối 13/01, tài khoản KH-0388 hỏi 9 hồ sơ khách khác trong 33 phút (L0396 tới L0407). Không có giám sát nào đếm loại lượt này.
