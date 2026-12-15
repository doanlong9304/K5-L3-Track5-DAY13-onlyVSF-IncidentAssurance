# Capstone · Bản nháp DPIA · @doanlong9304

## 1 · Mô tả

- **Tính năng.** Ghi âm cuộc gọi tổng đài về khiếu nại để đối chiếu nội dung trao đổi khi cần xác minh vụ việc. Người có dữ liệu gồm khách gọi, nhân viên tổng đài và người khác được nhắc đến trong cuộc gọi. Ngày áp dụng, số cuộc gọi và số người bị ảnh hưởng chưa được ghi trong nguồn.
- **Bên kiểm soát.** CaseCo. Owner nghiệp vụ đề xuất là **Trưởng Chăm sóc khách hàng**. Kho ghi âm và CRM nằm tại Việt Nam theo danh mục hệ thống.
- **Bên xử lý và bên thứ ba.** Luồng hiện có ghi CaseCo là bên nhận. Chưa xác nhận dịch vụ tổng đài thuê ngoài, nơi sao lưu file âm thanh hoặc quyền truy cập từ nước ngoài. Nhóm Chăm sóc khách hàng cần xác minh các điểm này trước khi triển khai thiết kế dưới đây.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| Khách gọi và nhân viên tổng đài | Kho `ghi_am_tong_dai` | Số điện thoại và bản ghi âm theo danh mục. Thiết kế đề xuất chỉ bắt đầu ghi sau khi khách đồng ý. | Việt Nam | CaseCo |
| `crm_cskh` | Kho `ghi_am_tong_dai` | Mã khách được gắn vào bản ghi theo lineage. Đề xuất dùng mã vụ việc làm khóa tham chiếu khi đủ để tra cứu. | Việt Nam | CaseCo |
| Kho `ghi_am_tong_dai` | Nhân viên được phân công giải quyết khiếu nại | Bản ghi liên quan và mã vụ việc, nghe qua giao diện nội bộ theo thiết kế đề xuất. | Việt Nam, cần xác nhận quyền truy cập từ xa | CaseCo |

Kiểm tra riêng nơi sao lưu bản ghi và các bên có quyền nghe hoặc tải. Nếu xác nhận có chuyển dữ liệu xuyên biên giới, đánh giá nghĩa vụ theo Điều 20 Luật 91/2025/QH15 trước khi mở chặng đó.

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Tiếp nhận và giải quyết khiếu nại về dịch vụ đặt xe | Điểm d khoản 1 Điều 19 Luật 91/2025/QH15, giới hạn ở dữ liệu cần để thực hiện thỏa thuận dịch vụ. Điều 31 Luật 19/2023/QH15 quy định trách nhiệm tiếp nhận và giải quyết khiếu nại. | Mã khách hoặc mã vụ việc, thông tin liên hệ cần thiết, nội dung khiếu nại và kết quả xử lý |
| Ghi âm để xác minh nội dung trao đổi của một vụ việc | Điều 9 Luật 91/2025/QH15. Thông báo trước và ghi nhận lựa chọn đồng ý chủ động, có thể kiểm chứng theo Điều 6 Nghị định 356/2025/NĐ-CP. Khách từ chối vẫn được hỗ trợ bằng ghi chú vụ việc. | Âm thanh của phần trao đổi cần xác minh, mã vụ việc, thời điểm ghi, thời điểm và nội dung đồng ý |

Thông báo trước cho người gọi và nhân viên về việc ghi âm, phạm vi và bên được nghe. Nếu có thêm người tham gia, tạm dừng ghi để thông báo và xác lập căn cứ trước khi thu lời nói của họ. Giới hạn mục đích của bản ghi ở xác minh khiếu nại. Đào tạo, chấm điểm nhân viên và huấn luyện AI cần đánh giá riêng trước khi xem xét sử dụng.

## 4 · Cần thiết

- **Dữ liệu cần hạn chế.** Nếu mã vụ việc đủ để tra cứu, bỏ số điện thoại khỏi kho ghi âm và giữ thông tin liên hệ tại CRM. Tạm dừng ghi khi khách cung cấp OTP, mật khẩu, thông tin thẻ hoặc chi tiết riêng tư ngoài phạm vi khiếu nại. Giọng nói trong bản ghi có thể giúp nhận ra người nói. Thiết kế này không tạo mẫu giọng để nhận diện.
- **Phương án ít xâm phạm hơn.** Dùng ghi chú có cấu trúc trong CRM và đọc lại nội dung chính để khách xác nhận. Chỉ đề nghị ghi âm nếu nội dung cần đối chiếu và phương án ghi chú chưa đủ. Cung cấp lựa chọn từ chối ngay trên cuộc gọi mà không ảnh hưởng quyền được hỗ trợ.
- **Vòng đời đề xuất.** Xóa bản ghi khi hết nhu cầu xác minh, chậm nhất 30 ngày sau khi đóng khiếu nại theo chính sách đề xuất. Nếu có căn cứ giữ để xử lý tranh chấp hoặc yêu cầu của cơ quan có thẩm quyền, ghi lý do, người duyệt, ngày rà soát và ngày xóa. Áp dụng xóa cho bản sao và kiểm tra yêu cầu xóa khi khôi phục sao lưu. Mốc 30 ngày cần được kiểm chứng bằng nhu cầu thực tế, theo nguyên tắc giới hạn lưu và xóa khi hết mục đích tại Điều 3 và Điều 14 Luật 91/2025/QH15.
- **Quyền của khách.** Tiếp nhận yêu cầu xem, xóa, rút đồng ý hoặc phản đối qua kênh hỗ trợ và bộ phận bảo vệ dữ liệu. Khi rút đồng ý trong cuộc gọi, dừng ghi ngay và tiếp tục hỗ trợ. Với yêu cầu rút đồng ý hoặc phản đối hợp lệ, phản hồi trong 02 ngày làm việc, xử lý trong 15 ngày hoặc 20 ngày nếu cần yêu cầu bên xử lý hay bên thứ ba ngừng, theo khoản 2 Điều 5 Nghị định 356/2025/NĐ-CP. Rà soát riêng việc giữ phần đã ghi theo Điều 10 và Điều 14 của Luật.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---|
| Khách bị ghi âm mà không hay biết hoặc tưởng phải đồng ý mới được giải quyết khiếu nại. | 3 | 2 | Chờ đồng ý chủ động rồi mới bật ghi. Lưu bằng chứng và kiểm thử nhánh từ chối vẫn vào tổng đài. | Trưởng Chăm sóc khách hàng | 1 × 2 = **2** |
| Khách bị lộ OTP, thông tin thanh toán hoặc nội dung riêng tư trong bản ghi. | 2 | 3 | Cho phép tạm dừng ghi, hướng dẫn khách tránh đọc dữ liệu không cần thiết, mã hóa và chặn tải xuống mặc định. | Trưởng Chăm sóc khách hàng | 1 × 3 = **3** |
| Bản ghi bị gắn nhầm vụ việc, làm thông tin của khách bị nghe nhầm hoặc khiếu nại bị xử lý sai. | 2 | 3 | Xác nhận mã vụ việc trước khi gắn bản ghi, đối chiếu mã trước khi cấp quyền nghe và lưu nhật ký chỉnh sửa. | Trưởng Chăm sóc khách hàng | 1 × 3 = **3** |
| Khách hoặc nhân viên bị đánh giá từ bản ghi được dùng lại ngoài phạm vi giải quyết khiếu nại. | 2 | 3 | Phân quyền theo vụ việc, lưu nhật ký nghe và giới hạn sử dụng lại theo mục đích đã công bố. | Trưởng Chăm sóc khách hàng | 1 × 3 = **3** |
| Cuộc gọi riêng tư còn trong bản sao quá hạn hoặc xuất hiện lại sau khi phục hồi. | 2 | 3 | Xóa tự động theo lịch, rà ngoại lệ giữ và kiểm tra nhật ký xóa sau khi phục hồi. | Trưởng Chăm sóc khách hàng | 1 × 3 = **3** |

Điểm sau là ước lượng của bản nháp. Cần kiểm thử biện pháp trước khi coi mức rủi ro đã giảm.

## 6 · Kết luận

- **Kết luận.** Chấp nhận có điều kiện cho thiết kế ghi âm chọn lọc. Chỉ bật ghi trên dữ liệu thật sau khi kiểm thử lựa chọn từ chối, việc lưu bằng chứng đồng ý, phân quyền nghe, xóa đúng hạn và xử lý yêu cầu của khách. Xác nhận bên xử lý, nơi sao lưu, quyền truy cập từ xa và xác lập căn cứ trước khi mở thêm luồng. Nếu còn điều kiện chưa đạt, tiếp nhận khiếu nại bằng ghi chú CRM.
- **Hồ sơ.** Khi thuộc diện phải lập hồ sơ, CaseCo chuẩn bị báo cáo Mẫu số 10 và nộp hồ sơ kèm Mẫu số 02a trong 60 ngày kể từ ngày đầu tiên xử lý. Bản nháp capstone là đầu vào để hoàn thiện báo cáo. [Luật 91/2025/QH15, Điều 21](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 19](https://vanban.chinhphu.vn/?classid=1&docid=216387&pageid=27160)
- **Soát chéo.** `ghi_am_tong_dai` phù hợp với danh mục hệ thống và lineage về mục đích khiếu nại và gắn mã khách. Charter hiện chưa có RACI để xác nhận owner. Khi duyệt, đối chiếu chức danh Trưởng Chăm sóc khách hàng và mức phân loại bản ghi với RACI, catalog và bảng phân loại của nhóm.
- **Người ký dự kiến.** Trưởng Chăm sóc khách hàng CaseCo. Nhân sự rà soát là Phụ trách bảo vệ dữ liệu cá nhân CaseCo. Ngày lập bản nháp 07/12/2026. Chờ ký duyệt.
