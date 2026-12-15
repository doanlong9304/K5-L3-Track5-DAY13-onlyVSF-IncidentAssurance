# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast v2 (Duyệt nhanh hồ sơ tài xế, mã A10 trong sổ đăng ký AI), kiểm định ngày 2026-12-11.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Mức rủi ro: EU CAO (Phụ lục III điểm 4(a)), Việt Nam THAP, cấp nội bộ CAP_3 (theo `capstone/khung-ai/xep-loai-rui-ro.csv` và `so-dang-ky-ai.csv`).
- Loại mô hình và đặc trưng dùng: hồi quy logistic, ngưỡng duyệt 0.5 chung cho mọi người (không có ngưỡng riêng theo nhóm, không cân lại trọng số). Bốn đặc trưng: diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe (`ket-qua/v2-mo-hinh.json`). Đã bỏ khỏi v1: gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi.

## 2. Mục đích sử dụng

- Dùng cho: đề xuất duyệt hay từ chối hồ sơ ứng tuyển tài xế để nhân viên tuyển dụng xem xét; nhân viên tuyển dụng quyết định cuối.
- Không được dùng cho: tự động từ chối mà không có người xem lại; đánh giá, xếp hạng, sa thải tài xế đang làm việc; định giá, chia cuốc xe; dùng cho thị trường hay nhóm ứng viên khác với dữ liệu huấn luyện (ví dụ ứng viên ở nước khác).

## 3. Nhóm người được đánh giá

- Ứng viên tài xế ứng tuyển vào CaseCo. Kiểm định công bằng theo ba thuộc tính: giới tính (Nam n = 855, Nữ n = 122), nhóm tuổi (dưới 50 n = 937, 50 trở lên n = 40, nhóm nhỏ), khu vực sống (NOI_THANH n = 427, NGOAI_THANH n = 358, TINH_LAN_CAN n = 192). Các thuộc tính này chỉ dùng để đo công bằng, không phải đầu vào của v2.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: độ chính xác 0.692 so với quyết định cũ của nhân viên (đây không phải thước đo trung lập vì nhãn có thể đã thiên lệch), tỷ lệ duyệt chung 0.550. Chỉ số công bằng chính: DI (tỷ số tỷ lệ duyệt nhóm thấp nhất / nhóm cao nhất), ngưỡng chấp nhận 0.8 cho mọi thuộc tính. v2: DI giới tính 0.91, DI nhóm tuổi 0.95, DI khu vực 0.99, đều đạt. Theo dõi kèm EO (chênh TPR): giới tính 0.12, nhóm tuổi 0.16, khu vực 0.08; PP giới tính 0.14, khu vực 0.21 (`ket-qua/v2-cong-bang.md`).

## 5. Dữ liệu đánh giá

- 977 hồ sơ ứng tuyển 2025–2026 có đồng ý (`du-lieu/ho-so-huan-luyen.csv`, dữ liệu giả lập), đánh giá bằng kiểm định chéo 5 phần: mỗi hồ sơ được chấm bởi mô hình chưa thấy nó. Nhãn so sánh là `ket_qua`, quyết định cũ của nhân viên tuyển dụng, không phải kết quả lái xe thật.

## 6. Dữ liệu huấn luyện

- Cùng 977 hồ sơ (huấn luyện trên 4/5, chấm trên 1/5 còn lại, lặp 5 lần). Nhãn là quyết định cũ của nhân viên tuyển dụng, đã duyệt ít hơn cho ứng viên tỉnh lân cận (tỷ lệ nhãn duyệt 0.38 so với 0.57). Nhóm nhỏ: 122 nữ, 40 người từ 50 tuổi. nam_kinh_nghiem có ô trống khi ứng viên không khai, và mức trống liên quan tới giới tính (Cramér's V 0.30).

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Nam | 855 | 0.56 | 0.74 | FPR 0.34, PPV 0.72 |
| Nữ | 122 | 0.51 | 0.62 | DI giới tính 0.91; EO 0.12; FPR 0.41, PPV 0.58 |
| Dưới 50 | 937 | 0.55 | 0.72 | FPR 0.35, PPV 0.70 |
| 50 trở lên | 40 | 0.53 | 0.88 | nhóm nhỏ (n = 40), kết luận dè dặt; DI nhóm tuổi 0.95, EO 0.16 |
| NOI_THANH | 427 | 0.55 | 0.72 | FPR 0.32, PPV 0.75 |
| NGOAI_THANH | 358 | 0.55 | 0.71 | FPR 0.34, PPV 0.73 |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | DI khu vực 0.99; EO 0.08; PPV 0.54 (PP 0.21) |

## 8. Cân nhắc đạo đức

- Nữ đủ điều kiện bị bỏ sót nhiều hơn nam: TPR nữ 0.62, nam 0.74 (chênh 0.12). DI giới tính 0.91 đạt ngưỡng nhưng không bắt được chênh lệch này.
- Nhãn huấn luyện là quyết định cũ của nhân viên, vốn ít duyệt ứng viên tỉnh lân cận (0.38 so với 0.57). Mô hình có thể học lại thiên lệch đó. "Nhãn cũ đã lệch" mới là giả thuyết, chưa được kiểm chứng.
- Nhóm 50 tuổi trở lên chỉ có n = 40 nên các số đo của nhóm này chưa đáng tin.
- Nhóm giao thoa như Nữ × NOI_THANH (impact ratio 0.72, KTC [0.45, 1.06]) quá nhỏ để kết luận, nhưng không có nghĩa là không có bất lợi.
- Bỏ cột giới tính, tuổi, khu vực chưa chắc đã hết đại diện: ô trống của nam_kinh_nghiem liên quan tới giới tính (Cramér's V 0.30).
- Khi mô hình sai, hậu quả với cả hai phía: người đủ điều kiện bị từ chối nhầm (mất cơ hội việc làm) và người không đủ điều kiện bị duyệt nhầm (rủi ro an toàn cho CaseCo). Lỗi từ chối nhầm nặng hơn với ứng viên.
- Giới tính, tuổi, khu vực chỉ dùng để đo công bằng, không đưa vào mô hình, và chỉ người phụ trách kiểm định được xem. Không chỉnh ngưỡng riêng theo nhóm giới tính hoặc tuổi vì đó là đối xử khác nhau trực tiếp, dễ vướng pháp lý. Nếu sau này muốn làm thì phải hỏi bộ phận pháp chế trước; model card này không hứa làm.

## 9. Khuyến cáo và giới hạn

- Chỉ là đề xuất: nhân viên tuyển dụng xem lại và quyết định cuối. Khi nhân viên làm khác đề xuất của mô hình thì phải ghi lý do.
- Dừng dùng và rà soát nếu DI của bất kỳ thuộc tính nào xuống dưới 0.8. Chỉ áp ngưỡng DI cho nhóm đủ lớn hoặc dựa trên khoảng tin cậy: nhóm 50 tuổi trở lên (n = 40) có DI dao động mạnh mà không nhất thiết có nghĩa gì.
- DI không bắt được vấn đề với nữ vì đó là chênh lệch TPR (0.62 so với 0.74). Thêm một ngưỡng cho chênh lệch TPR (EO): rà soát khi chênh lệch vượt 0.10. Hiện giới tính (0.12) và nhóm tuổi (0.16) đều vượt ngưỡng này.
- Không rút kết luận riêng cho nhóm 50 tuổi trở lên hoặc các ô giao thoa nhỏ.
- Không dùng cho thị trường hoặc nhóm ứng viên khác với dữ liệu huấn luyện.
- Kiểm định công bằng lại mỗi khi dữ liệu hoặc mô hình đổi, và ít nhất 6 tháng một lần.
- Đánh đổi: DI khu vực đạt 0.99 nhưng PP chỉ 0.21 (người tỉnh lân cận được duyệt có PPV 0.54, nhóm khác 0.73–0.75).
- Đánh đổi: độ chính xác giảm từ 0.708 xuống 0.692, nhưng đây là so với quyết định cũ, có thể do nhãn cũ đã lệch (giả thuyết, chưa kiểm chứng).
- Đánh đổi: EO nhóm tuổi tăng từ 0.03 lên 0.16 khi DI đạt ngưỡng.
- Không thể thỏa mọi thước đo công bằng cùng lúc khi tỷ lệ nền giữa các nhóm khác nhau.
- Thời hạn trả lời khiếu nại 10 ngày làm việc là cam kết của nhóm. Trước khi đưa cho ứng viên cần nhờ bộ phận pháp chế xác nhận.

## 10. Tóm tắt cho ứng viên

**Hệ thống này là gì?** CaseCo dùng một công cụ tên DriverFast để đề xuất nên duyệt hay từ chối hồ sơ ứng tuyển tài xế. Công cụ chỉ đưa ra đề xuất, không tự quyết định.

**Công cụ dùng thông tin nào của tôi?** Điểm bài kiểm tra, số lần vi phạm, số năm kinh nghiệm và loại xe. Công cụ không dùng trực tiếp giới tính, tuổi, nơi ở của bạn. CaseCo vẫn thu thập các thông tin này để kiểm tra hệ thống có đối xử công bằng hay không. Vẫn có thể có ảnh hưởng gián tiếp, ví dụ qua số năm kinh nghiệm.

**Ai quyết định cuối cùng?** Nhân viên tuyển dụng xem hồ sơ và quyết định. Nếu bạn khiếu nại thì Trưởng phòng Tuyển dụng tài xế quyết định.

**Vì sao tôi bị từ chối, và tôi làm gì nếu không đồng ý?** Bạn sẽ nhận thư nêu lý do chính và điều gì có thể làm đổi kết quả. Bạn có quyền yêu cầu xem xét lại hoặc khiếu nại; CaseCo cam kết trả lời trong 10 ngày làm việc.

**Thông tin hồ sơ của tôi sai thì sao?** Bạn có thể yêu cầu sửa, và hồ sơ sẽ được xem xét lại sau khi sửa.
