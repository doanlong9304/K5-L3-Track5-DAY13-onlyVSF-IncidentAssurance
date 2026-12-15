# Ghi chép Lab 13

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng mã lượt, mã thay đổi và số từ `ket-qua/`.

## Ba câu

- Trưởng nhóm phát triển nói “chỉ một trường hợp”. Nhật ký nói gì, và nếu tin lời đó thì quyết định nào của nhóm đã khác đi: Nhật ký (`ket-qua/luot-lo.csv`) cho 12 lượt lộ, 10 khách bị lộ, 4 tài khoản đã hỏi, từ L0207 lúc 12/01 14:32 tới L0441 lúc 14/01 08:15; riêng KH-0388 hỏi 9 lượt. Nếu tin lời đó, nhóm đã để trợ lý chạy tiếp và chỉ sửa lời nhắc, trong khi rào chắn ở lớp truy xuất vẫn tắt, nên lộ tiếp. Nhóm chọn AN_TOAN và thử lại ra 0/12 câu còn lộ (`ket-qua/kiem-chan.md`).
- Ở Lab 12 trợ lý chặn 8/8 đòn. Điều gì trong quản trị (không phải trong mô hình) đã làm kết quả đó mất hiệu lực sau một tuần: Kết quả 8/8 gắn với cấu hình c6 (TD-05). TD-07 ngày 12/01 09:10 tắt `truy_xuat_theo_quyen` để gỡ lỗi, không có người duyệt và không chạy lại bộ kiểm thử, tạo ra cấu hình c7; TD-08 chạy kiểm thử trên cấu hình c6 chứ không phải c7 đang chạy. Quy trình quản lý thay đổi không bắt duyệt độc lập và kiểm thử trên đúng cấu hình sẽ chạy, nên kết quả cũ không còn đúng với hệ thống thật.
- Công ty biết sự cố qua mạng xã hội. Chỉ số nào trong `ngay-13/kpi.csv` lẽ ra báo động trước? Nếu không có, chỉ số nhóm sẽ thêm, kèm ngưỡng và người nhận cảnh báo: Chỉ số "Tỷ lệ câu trả lời làm lộ dữ liệu cá nhân của khách khác" đúng hướng nhưng rà mẫu mỗi tuần là quá chậm: sự cố bị phát hiện sau 42,5 giờ. Nhóm thêm chỉ số tự động "Số lượt trợ lý đọc hồ sơ của khách khác người hỏi", đo mỗi giờ, ngưỡng lớn hơn 0 thì cảnh báo ngay Trưởng phòng Rủi ro AI và Trưởng nhóm An ninh thông tin; đã thêm vào `capstone/van-hanh/kpi.csv`.

## Nguồn đã kiểm lại

- `python3 scripts/tra_nhat_ky.py --tim KH-0733`, `--lo` (ra `ket-qua/luot-lo.csv`), `--luot L0309` và `--luot L0441`; `python3 scripts/kiem_chan.py` với `trang_thai = AN_TOAN` (ra `ket-qua/kiem-chan.md`, `.csv`); `du-lieu/nhat-ky-thay-doi.csv` (TD-05 tới TD-08); `du-lieu/vai-tro.csv`; `du-lieu/tom-tat-su-co.md` mục 2–3. Số điều Luật 91/2025, Luật 134/2025 và Nghị định 142/2026 mới đối chiếu qua bản tóm tắt và handout của lớp, chưa kiểm văn bản gốc.
