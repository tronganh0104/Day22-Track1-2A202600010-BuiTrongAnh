# Territorial Scope — MeeA

**Date:** 08/05/2026  
**Người rà soát:** Founder team  
**Sản phẩm:** MeeA — AI Meeting Assistant: hỏi đáp real-time về nội dung cuộc họp, tạo timeline real-time, knowledge graph real-time, và lưu trữ tri thức sau buổi họp.

> Ghi chú phạm vi: Bản rà soát này dựa trên PRD Day 17, giả định danh sách khách hàng Day 16 hiện tập trung tại Việt Nam, và công nghệ hiện tại có sử dụng API AI/cloud quốc tế như OpenAI/Anthropic hoặc hạ tầng cloud ngoài Việt Nam. Cần cập nhật lại nếu customer list hoặc stack thực tế thay đổi.

## Câu hỏi 1: User EU?

- Có user EU hiện tại: **NO — 0 user EU được ghi nhận trong danh sách khách hàng hiện tại**.
- Kế hoạch mở rộng EU 12 tháng: **NO**.
- **Kết luận:** EU AI Act áp dụng = **NO ở giai đoạn hiện tại**.

### Lý do

MeeA hiện đang phục vụ nhóm khách hàng/đội nhóm tại Việt Nam, chưa có user, khách hàng doanh nghiệp, văn phòng đại diện, hoặc chiến dịch bán hàng nhắm tới thị trường EU trong 12 tháng tới. Vì vậy, EU AI Act chưa phải nghĩa vụ trực tiếp ngay bây giờ.

### Action

- Thêm trường `country/region` vào customer list để theo dõi khách hàng EU.
- Nếu có lead/customer đến từ EU, cần rà soát lại trước khi ký hợp đồng.
- Không dùng claim “EU-ready” hoặc “compliant with EU AI Act” khi chưa có legal review.

## Câu hỏi 2: Dữ liệu Việt Nam?

### Loại dữ liệu cá nhân đang xử lý

1. **Tên, email, số điện thoại, chức danh, công ty** của người dùng đăng ký hoặc người tham gia meeting.
2. **Giọng nói/audio meeting** nếu hệ thống ghi âm hoặc xử lý speech-to-text real-time.
3. **Transcript/nội dung cuộc họp**, có thể chứa tên người, email, số điện thoại, thông tin khách hàng, kế hoạch kinh doanh, thông tin nội bộ công ty.
4. **Hành vi sử dụng sản phẩm**, ví dụ: số lần hỏi đáp, câu hỏi đã hỏi, click trong dashboard, thời lượng phiên, lịch sử truy vấn.
5. **Dữ liệu kỹ thuật và định danh thiết bị**, ví dụ: IP address, device/browser metadata, log lỗi, session ID.

### Có chuyển dữ liệu ra nước ngoài

**YES — có khả năng chuyển dữ liệu ra nước ngoài.**

Lý do:

- Nếu dùng **OpenAI API / Anthropic API / Gemini API** để xử lý transcript, câu hỏi, tóm tắt, timeline, knowledge graph thì dữ liệu meeting có thể được gửi tới nhà cung cấp AI nước ngoài.
- Nếu dùng **AWS/GCP/Azure region ngoài Việt Nam**, dữ liệu có thể được lưu trữ hoặc xử lý ngoài lãnh thổ Việt Nam.
- Nếu dùng công cụ analytics/logging quốc tế như Sentry, PostHog Cloud, Mixpanel, Google Analytics, dữ liệu hành vi hoặc metadata cũng có thể rơi vào phạm vi chuyển dữ liệu ra nước ngoài.

### Kết luận

- **PDPL áp dụng = YES — gần như chắc chắn.**
- **CTIA = YES — nếu MeeA chuyển dữ liệu cá nhân của user Việt Nam ra nước ngoài để xử lý AI, lưu trữ cloud, logging, analytics, hoặc hỗ trợ kỹ thuật.**

### Nghĩa vụ cần chuẩn bị

1. Lập bản đồ dữ liệu: dữ liệu nào được thu thập, lưu ở đâu, gửi đến vendor nào.
2. Tách nhóm dữ liệu: basic personal data, sensitive personal data, business confidential data.
3. Cập nhật Privacy Policy và consent flow trước khi ghi âm/xử lý transcript.
4. Có Data Processing Agreement với vendor AI/cloud nếu có thể.
5. Chuẩn bị hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài nếu tiếp tục dùng API/cloud quốc tế.
6. Thiết kế chế độ enterprise: khách hàng có thể chọn không lưu audio/transcript, xóa dữ liệu, hoặc dùng local/private deployment.

## Câu hỏi 3: Tầng rủi ro Luật AI VN?

- **Phân loại:** **Trung bình**.

### Lập luận

MeeA là hệ thống AI hỗ trợ tạo nội dung và phân tích meeting như transcript, tóm tắt, timeline, knowledge graph và hỏi đáp real-time. Sản phẩm không trực tiếp ra quyết định trong các lĩnh vực rủi ro cao như y tế, tài chính, tuyển dụng, giáo dục, hành pháp hoặc phê duyệt quyền lợi của cá nhân. Tuy nhiên, MeeA vẫn xử lý dữ liệu cá nhân, giọng nói, nội dung nội bộ doanh nghiệp và có thể tạo ra thông tin sai nếu người dùng tin hoàn toàn vào kết quả AI. Vì vậy, sản phẩm nên được xếp **rủi ro trung bình**, không phải thấp.

### Nghĩa vụ tương ứng

1. **Minh bạch AI:** thông báo rõ nội dung tóm tắt/timeline/knowledge graph là do AI tạo và có thể sai.
2. **Human review:** người dùng cần xác nhận lại nội dung quan trọng trước khi gửi biên bản hoặc ra quyết định.
3. **Audit log:** lưu dấu vết phiên bản transcript, prompt, output quan trọng và chỉnh sửa của người dùng.
4. **Error handling:** có cơ chế báo lỗi “AI hiểu sai”, “thiếu context”, “trích dẫn không đúng”.
5. **Data minimization:** chỉ gửi phần transcript cần thiết sang model, tránh gửi toàn bộ meeting nếu không cần.
6. **Access control:** phân quyền theo workspace, team, meeting, role.
7. **Vendor risk review:** đánh giá OpenAI/Anthropic/Gemini/cloud provider trước khi dùng cho khách hàng doanh nghiệp.
8. **Không dùng claim quá mức:** tránh nói “AI hiểu chính xác toàn bộ cuộc họp”, “không bao giờ bỏ sót”, “thay thế hoàn toàn thư ký/PM”.

## Lịch deadlines cần note vào Notion

| Mốc | Việc cần theo dõi | Tác động với MeeA |
|---|---|---|
| **01/01/2026** | PDPL + DTI Law | Bắt đầu rà soát privacy, consent, data map, cross-border transfer, vendor AI/cloud. |
| **01/03/2026** | Luật AI Việt Nam | Tự phân loại tầng rủi ro AI, chuẩn bị transparency, human review, audit log. |
| **02/08/2026** | EU AI Act high-risk | Chỉ cần theo dõi nếu có user/customer EU hoặc mở rộng sang EU. |
| **01/03/2027** | Hết ân hạn | Hoàn tất các nghĩa vụ chính: hồ sơ dữ liệu, chính sách riêng tư, quy trình xử lý yêu cầu user, vendor compliance. |

## Kết luận nhanh

| Câu hỏi | Kết luận |
|---|---|
| Có user EU hiện tại không? | **NO — 0 user EU** |
| Có kế hoạch mở rộng EU 12 tháng không? | **NO** |
| EU AI Act áp dụng ngay không? | **NO, nhưng cần monitor nếu có khách EU** |
| PDPL áp dụng không? | **YES** |
| Có chuyển dữ liệu ra nước ngoài không? | **YES, nếu dùng AI API/cloud quốc tế** |
| Cần CTIA không? | **YES, nếu tiếp tục gửi/lưu dữ liệu cá nhân ra nước ngoài** |
| Tầng rủi ro Luật AI VN | **Trung bình** |

## TOP 3 priority sửa ngay

1. **Tạo Data Map v1 trong tuần này**: liệt kê toàn bộ dữ liệu MeeA thu thập, nơi lưu, vendor nhận dữ liệu, thời gian lưu, quyền truy cập.
2. **Thêm consent trước khi ghi âm/xử lý meeting**: người dùng phải biết audio/transcript được AI xử lý và có thể gửi tới vendor quốc tế.
3. **Thiết kế chế độ giảm rủi ro cho enterprise**: không lưu audio mặc định, cho phép xóa transcript, ẩn danh hóa dữ liệu, và cấu hình model/vendor theo từng khách hàng.

## Decision

MeeA có thể tiếp tục phát triển tại thị trường Việt Nam, nhưng không nên launch rộng cho khách hàng doanh nghiệp nếu chưa có tối thiểu: privacy notice, consent flow, data map, vendor list, cơ chế xóa dữ liệu và cảnh báo rõ ràng rằng output của AI cần con người kiểm tra lại.
