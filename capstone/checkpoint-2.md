# Checkpoint 2 · Khung quản trị AI v1 · Nhóm onlyVSF

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Bản tham khảo của lớp, nhóm dùng nguyên và đã đối chiếu dòng A10 với các file khác; nhóm chưa rà các dòng ngoài A10. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Bản tham khảo của lớp; A10 là EU CAO (Phụ lục III điểm 4(a)), Việt Nam THAP, nhóm đã đối chiếu với sổ đăng ký; nhóm chưa tự kiểm căn cứ phía Việt Nam. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Sổ có 7 hệ thống, 4 hệ thống CAP_3 (A05, A08, A10, A11) đều chưa kiểm định độc lập, kế hoạch xong trước 2027-06; chính sách AI mới là bản phác thảo; A06 còn chờ hỏi lab coach về AI của bên thứ ba. Dòng A10 vẫn ghi kiem_dinh_gan_nhat = CHUA; nhóm mới làm một phần: kiểm định công bằng ngày 2026-12-11 trong lab, chưa có báo cáo kiểm định được ký. |
| DPIA (Ngày 6) | fork Ngày 6: K5-L3-Track5-DAY06-TranVanTai-2A202603506-PrivacyLaw/capstone/dpia-nhap.md | DPIA viết cho FaceCheck và SafeScore, không viết cho DriverFast. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Chỉ viết cho A05; A10 chưa có đánh giá tác động riêng (việc còn thiếu); tạm thời phần tác hại xem ở model card mục 8–9, nhưng model card không thay được đánh giá tác động vì thiếu các bên liên quan, biện pháp giảm thiểu và người chịu trách nhiệm. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | DI đạt ngưỡng 0.8 ở cả ba thuộc tính (giới tính 0.91, nhóm tuổi 0.95, khu vực 0.99); EO giới tính (0.12) và nhóm tuổi (0.16) vượt mức rà soát 0.10; nhóm 50 tuổi trở lên (n = 40) và các ô giao thoa nhỏ nên kết luận dè dặt; PP khu vực chỉ 0.21 và độ chính xác giảm xuống 0.692. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đủ mười mục, số liệu lấy từ ket-qua/v2-*, đã ghi mức rủi ro; chưa được pháp chế xác nhận (thời hạn khiếu nại 10 ngày làm việc, dùng dữ liệu nhạy cảm để đo công bằng). |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | chưa có A10 (chỉ viết cho A05) | Trưởng phòng Tuyển dụng tài xế | KHONG |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | mức tác động CAO | EU CAO, Việt Nam THAP | EU CAO, Việt Nam THAP, CAP_3 | chưa có A10 | EU CAO, Việt Nam THAP, CAP_3 | KHONG |
| Tác hại hay chỉ số công bằng chính | không ghi | không ghi | không ghi | chưa có A10 | DI 0.8; EO rà soát 0.10 | KHONG |

## Điểm yếu nhất nhóm tự thấy

- Chưa có đánh giá tác động riêng cho A10. Ba dòng soát chéo đều chấm KHONG vì cùng một lỗ hổng này: bốn file có A10 ghi cùng chủ hệ thống, nhưng danh-gia-tac-dong.md chưa có A10.
- A10 là CAP_3 đang chạy mà chưa kiểm định độc lập.
- EO giới tính (0.12) và nhóm tuổi (0.16) vượt 0.10 mà đề xuất vẫn là DUYET_CO_DIEU_KIEN.
- Trưởng phòng Tuyển dụng tài xế vừa là chủ hệ thống vừa xử lý khiếu nại về chính hệ thống đó, nên chưa thật độc lập.
