# Document Trail — MeeA AI Meeting Assistant
**Date:** 08/05/2026

## Bối cảnh rà soát

MeeA là trợ lý AI cho cuộc họp, có các chức năng chính:

- Hỏi đáp real-time dựa trên nội dung cuộc họp.
- Tạo timeline cuộc họp theo thời gian thực.
- Tạo knowledge graph từ nội dung trao đổi.
- Tóm tắt, trích xuất action items và hỗ trợ truy xuất lại thông tin sau họp.

Vì sản phẩm xử lý transcript, audio/voice, tên người tham dự, email, nội dung trao đổi nội bộ và có thể dùng vendor AI/cloud nước ngoài, founder cần có hồ sơ chứng cứ để chứng minh đã thẩm định claim marketing, vendor, dữ liệu cá nhân và các rủi ro vận hành.

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ Chưa có đầy đủ | `docs/compliance/ai_claim_testing_log.md` | 15/05/2026 |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ Chưa có | `docs/compliance/vendor_terms_review.md` | 22/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗ Chưa áp dụng / chưa cần ở giai đoạn hiện tại | `docs/compliance/abnormal_transaction_monitoring.md` | Tạm hoãn đến khi có billing/payment in-app |
| 4 | DPIA / CTIA | ✗ Chưa có | `docs/compliance/dpia_ctia.md` | 31/05/2026 |
| 5 | Phê duyệt nội dung marketing | ✓ Đã có bản audit ban đầu | `marketing_claims_audit.md` | Cập nhật trước mỗi launch/pitch/livestream |

## Ghi chú theo từng loại hồ sơ

### 1. Nhật ký kiểm thử claim AI

**Mục đích:** Chứng minh các claim như “real-time”, “tóm tắt chính xác”, “hỏi đáp theo nội dung họp”, “tạo timeline/knowledge graph” đã được kiểm thử bằng demo, benchmark hoặc user test.

**Tình trạng hiện tại:** Chưa có log kiểm thử chính thức theo từng claim. Đây là điểm yếu vì các claim AI rất dễ bị xem là thổi phồng nếu không có evidence.

**Cần bổ sung:**

- Danh sách claim cụ thể.
- Test case tương ứng.
- Dataset/demo meeting dùng để test.
- Kết quả pass/fail.
- Người kiểm thử.
- Ngày kiểm thử.
- Link video demo hoặc log output.

### 2. Hồ sơ rà soát điều khoản vendor

**Mục đích:** Kiểm soát rủi ro từ OpenAI/Anthropic/Gemini API, cloud provider, transcription service, vector database hoặc các công cụ analytics.

**Tình trạng hiện tại:** Chưa có hồ sơ vendor chính thức.

**Cần bổ sung:**

- Vendor đang dùng.
- Loại dữ liệu gửi sang vendor.
- Quốc gia/khu vực xử lý dữ liệu.
- Điều khoản retention/training data.
- Chính sách bảo mật.
- Phương án thay thế nếu vendor thay đổi giá, rate limit hoặc policy.

### 3. Nhật ký giám sát giao dịch bất thường

**Mục đích:** Phòng rủi ro liên quan đến giao dịch bất thường, thanh toán, hoàn tiền, fraud hoặc dòng tiền đáng ngờ.

**Tình trạng hiện tại:** Chưa phải ưu tiên cao vì MeeA hiện chưa được mô tả là có ví, marketplace, giao dịch tài chính hoặc dòng tiền người dùng phức tạp.

**Cần kích hoạt khi:**

- Có subscription trả phí.
- Có thanh toán in-app.
- Có affiliate/referral payout.
- Có hoàn tiền số lượng lớn.
- Có marketplace hoặc luồng tiền qua nền tảng.

### 4. DPIA / CTIA

**Mục đích:** Chứng minh startup đã đánh giá tác động xử lý dữ liệu cá nhân, đặc biệt khi xử lý transcript, voice/audio, thông tin người tham dự, nội dung nội bộ và có khả năng chuyển dữ liệu ra nước ngoài.

**Tình trạng hiện tại:** Chưa có. Đây là rủi ro pháp lý cao vì MeeA gần như chắc chắn xử lý dữ liệu cá nhân và có thể chuyển dữ liệu ra nước ngoài nếu dùng AI/cloud quốc tế.

**Cần bổ sung:**

- Data map.
- Mục đích xử lý dữ liệu.
- Căn cứ xử lý.
- Dữ liệu nào gửi sang vendor nước ngoài.
- Biện pháp giảm thiểu: masking, consent, retention limit, encryption, access control.
- Quy trình xóa dữ liệu theo yêu cầu khách hàng.

### 5. Phê duyệt nội dung marketing

**Mục đích:** Tránh claim thổi phồng, sai sự thật hoặc không có bằng chứng.

**Tình trạng hiện tại:** Đã có bản `marketing_claims_audit.md` ban đầu.

**Cần duy trì:**

- Founder hoặc Product Owner ký duyệt trước khi public.
- Mỗi claim có mức A/B/C.
- Claim mức C phải sửa trước launch.
- Không dùng claim định lượng nếu chưa có test hoặc user data.

## TOP 1 ưu tiên

**Loại:** #4 — DPIA / CTIA

**Lý do:** MeeA xử lý transcript, voice/audio, thông tin người tham dự và nội dung họp nội bộ; nếu dùng OpenAI/Anthropic/Gemini hoặc cloud quốc tế thì có rủi ro chuyển dữ liệu cá nhân ra nước ngoài, nên DPIA/CTIA là hồ sơ quan trọng nhất để chứng minh founder đã thẩm định rủi ro dữ liệu.

## Template build trong 1 tuần

### Người chịu trách nhiệm

Founder / Product Owner: Anh Trọng  
Hỗ trợ: Tech Lead hoặc Backend Engineer phụ trách data flow và vendor integration

### Tần suất cập nhật

- Lần đầu: hoàn thành trong 1 tuần.
- Cập nhật lại khi có vendor AI/cloud mới.
- Cập nhật lại khi thay đổi luồng dữ liệu.
- Cập nhật lại khi thêm feature mới xử lý dữ liệu nhạy cảm như voice, speaker identification, meeting recording hoặc analytics cá nhân.
- Rà soát định kỳ: hằng quý.

### Sample 3-5 dòng

```markdown
## DPIA / CTIA Entry — MeeA

- Feature / data flow: Real-time meeting transcription gửi audio chunk sang transcription API và transcript sang LLM API để tạo summary, timeline, knowledge graph.
- Personal data involved: tên người tham dự, email, voice/audio, transcript, nội dung cuộc họp, IP/log truy cập.
- Cross-border transfer: YES — transcript/audio có thể được xử lý bởi vendor AI/cloud nước ngoài.
- Main risks: lộ nội dung họp nội bộ, dùng dữ liệu để train model ngoài kiểm soát, lưu dữ liệu quá lâu, user chưa được thông báo rõ.
- Mitigation: consent trước khi record, masking thông tin nhạy cảm, encryption in transit/at rest, retention limit 30 ngày, vendor review hằng quý, cho phép khách hàng xóa dữ liệu.
```

## Action plan 1 tuần

| Ngày | Việc cần làm | Owner | Output |
|------|--------------|-------|--------|
| Day 1 | Vẽ data flow từ lúc người dùng join meeting đến khi tạo transcript/timeline/knowledge graph | Tech Lead | `data_flow_diagram.md` |
| Day 2 | Liệt kê toàn bộ dữ liệu cá nhân đang xử lý | Product Owner | `personal_data_inventory.md` |
| Day 3 | Liệt kê vendor AI/cloud/analytics đang dùng và dữ liệu gửi sang từng vendor | Tech Lead | `vendor_data_map.md` |
| Day 4 | Viết risk assessment cho từng luồng dữ liệu | Founder + Tech Lead | `dpia_ctia.md` bản nháp |
| Day 5 | Thêm mitigation: consent, retention, encryption, masking, deletion request | Founder | `dpia_ctia.md` bản hoàn chỉnh |
| Day 6 | Review với mentor/legal advisor nếu có | Founder | Comment review |
| Day 7 | Founder ký duyệt và lưu vào compliance folder | Founder | Version `v1.0` |

## Minimum evidence folder structure

```text
docs/
  compliance/
    marketing_claims_audit.md
    territorial_scope.md
    document_trail.md
    ai_claim_testing_log.md
    vendor_terms_review.md
    dpia_ctia.md
    data_flow_diagram.md
    personal_data_inventory.md
    vendor_data_map.md
```

## Founder evidence statement

Founder xác nhận rằng trước khi public marketing claim, mở rộng khách hàng hoặc xử lý dữ liệu meeting ở quy mô lớn, team MeeA sẽ duy trì các hồ sơ sau:

1. Claim AI phải có bằng chứng test hoặc được viết lại thành phiên bản trung thực.
2. Vendor AI/cloud phải được rà soát điều khoản dữ liệu và retention.
3. Dữ liệu cá nhân phải được lập bản đồ và đánh giá tác động.
4. Nội dung marketing phải được founder hoặc Product Owner phê duyệt trước khi đăng.
5. Mỗi thay đổi lớn về feature, vendor hoặc data flow phải cập nhật lại hồ sơ liên quan.

## Kết luận

Hiện tại MeeA đã có bước đầu rà soát claim marketing qua `marketing_claims_audit.md`, nhưng vẫn thiếu các hồ sơ quan trọng hơn về dữ liệu và vendor. Trong 1 tuần tới, ưu tiên cao nhất là xây dựng `dpia_ctia.md` vì đây là tài liệu chứng minh founder đã hiểu và kiểm soát rủi ro xử lý dữ liệu cá nhân, đặc biệt với transcript, voice/audio và vendor AI nước ngoài.
