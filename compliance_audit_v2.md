# Compliance Audit v2 — MeeA AI Meeting Assistant

**Ngày rà soát:** 08/05/2026  
**Người rà soát:** Founder / Product Owner  
**Phạm vi:** PRD Day 17, marketing materials, pitch deck Day 19, `marketing_claims_audit.md`, `territorial_scope.md`, `document_trail.md`, tech stack hiện tại và luồng dữ liệu giả định của MeeA.

> Lưu ý: Đây là bản audit nội bộ để chuẩn bị trao đổi với luật sư/mentor. Không thay thế tư vấn pháp lý chính thức.

## 1. Mô tả sản phẩm

MeeA là trợ lý AI cho cuộc họp, có các chức năng chính:

- Hỏi đáp real-time dựa trên nội dung cuộc họp.
- Tạo timeline cuộc họp theo thời gian thực.
- Tạo knowledge graph từ nội dung trao đổi.
- Tóm tắt cuộc họp, action items và hỗ trợ truy xuất thông tin sau họp.

## 2. Sơ đồ luồng dữ liệu

```text
Người dùng tham gia meeting
  ↓
MeeA Bot / Web App ghi nhận audio, speaker, timestamp
  ↓
Audio chunk gửi sang transcription service
  ↓
Transcript được xử lý bởi backend MeeA
  ↓
Transcript / context gửi sang LLM API để tạo:
  - Q&A real-time
  - Summary
  - Timeline
  - Knowledge graph
  - Action items
  ↓
Kết quả lưu vào database / vector database / object storage
  ↓
Người dùng xem lại trên dashboard
  ↓
Admin / founder / engineer có thể truy cập log để debug
  ↓
Một phần dữ liệu có thể được gửi sang vendor AI, cloud, analytics hoặc error tracking
```

## 3. Tài liệu đầu vào đã dùng

| Nhóm tài liệu | File / nguồn | Trạng thái |
|---|---|---|
| PRD sản phẩm | PRD Day 17 | Dựa trên mô tả hiện có về MeeA |
| Marketing materials | Landing page, pinned post, pitch deck Day 19 | Dựa trên các claim đã audit ở Workshop 1 |
| Claim audit | `marketing_claims_audit.md` | Đã có bản ban đầu |
| Territorial scope | `territorial_scope.md` | Đã có bản ban đầu |
| Document trail | `document_trail.md` | Đã có bản ban đầu |
| Tech stack | LLM API, transcription API, cloud, vector DB, analytics/logging | Giả định theo sản phẩm AI meeting assistant |

## 4. Tóm tắt kết quả audit

| Nhóm rủi ro | Số vi phạm tìm thấy | Mức nghiêm trọng |
|---|---:|---|
| Marketing thổi phồng | 3 | Cao |
| Dữ liệu cá nhân / PDPL | 5 | Cao |
| Vendor / cross-border transfer | 2 | Cao |
| AI risk classification | 1 | Trung bình |
| Payment / fraud / AML readiness | 1 | Trung bình |
| Tổng | 12 | Cao |

## 5. Bảng vi phạm chi tiết

| # | Loại vi phạm | Bằng chứng nguyên văn từ tài liệu/draft | Điều luật / nghĩa vụ liên quan | Vụ Việt Nam khớp pattern | Mức | Cách sửa ngắn |
|---|---|---|---|---|---|---|
| 1 | Marketing thổi phồng: claim AI “hiểu toàn bộ meeting” | “AI hiểu toàn bộ nội dung cuộc họp theo thời gian thực.” | Điều 198 BLHS 2015 sửa đổi 2017 — lừa dối khách hàng nếu dùng thủ đoạn gian dối khi cung cấp dịch vụ để thu lợi; Luật Bảo vệ quyền lợi người tiêu dùng 2023 — nghĩa vụ cung cấp thông tin chính xác, đầy đủ. | Kera: claim marketing/giới thiệu sản phẩm bị điều tra theo pattern lừa dối khách hàng. | Cao | Sửa thành claim có giới hạn, gắn điều kiện và evidence test. |
| 2 | Marketing thổi phồng: claim “không bỏ sót action item” | “MeeA tự động phát hiện mọi action item quan trọng, không bỏ sót.” | Điều 198 BLHS; Luật Quảng cáo 2012 — nội dung quảng cáo không được gây nhầm lẫn về khả năng cung cấp dịch vụ. | Kera: rủi ro claim tuyệt đối nhưng không có bằng chứng kiểm nghiệm tương ứng. | Cao | Cấm claim tuyệt đối; chuyển sang “hỗ trợ phát hiện” và công bố accuracy range. |
| 3 | Marketing thổi phồng: claim định lượng chưa có A/B test | “Tăng productivity 2x cho mọi cuộc họp.” | Điều 198 BLHS; Luật Bảo vệ quyền lợi người tiêu dùng 2023 — thông tin về công dụng/khả năng dịch vụ phải chính xác. | Kera: pattern founder/influencer dùng claim hấp dẫn để thúc đẩy mua hàng. | Cao | Chỉ dùng claim định lượng khi có test; nếu chưa có, ghi “đang đo lường”. |
| 4 | Thiếu consent rõ ràng trước khi ghi âm/transcribe | “MeeA Bot ghi nhận audio, speaker, timestamp.” | Nghị định 13/2023/NĐ-CP Điều 11 — sự đồng ý phải tự nguyện, biết rõ mục đích, loại dữ liệu, bên xử lý; Điều 13 — phải thông báo trước khi xử lý dữ liệu cá nhân. | CIC: dữ liệu cá nhân bị lộ cho thấy rủi ro lớn khi tổ chức xử lý dữ liệu quy mô lớn nhưng kiểm soát/khuyến cáo chưa đủ. | Cao | Thêm consent screen trước khi record; lưu log consent; cho người tham dự opt-out. |
| 5 | Xử lý voice/audio nhưng chưa phân loại dữ liệu nhạy cảm | “Personal data involved: tên người tham dự, email, voice/audio, transcript, nội dung cuộc họp, IP/log truy cập.” | Nghị định 13/2023/NĐ-CP Điều 28 — dữ liệu cá nhân nhạy cảm cần biện pháp bảo vệ cao hơn, chỉ định bộ phận/nhân sự bảo vệ dữ liệu, thông báo cho chủ thể dữ liệu. | CIC: pattern dữ liệu nhạy cảm/cá nhân quy mô lớn bị xâm nhập gây nguy cơ lừa đảo tiếp theo. | Cao | Phân loại voice/audio/transcript; bổ nhiệm DPO nội bộ; thêm thông báo dữ liệu nhạy cảm. |
| 6 | Chưa có DPIA/DPIA-style hồ sơ đánh giá tác động | “DPIA / CTIA: ✗ Chưa có.” | Nghị định 13/2023/NĐ-CP Điều 24 — phải lập và lưu giữ Hồ sơ đánh giá tác động xử lý dữ liệu cá nhân, gửi Bộ Công an trong 60 ngày kể từ khi xử lý. | CIC: khi xảy ra sự cố, thiếu hồ sơ chứng minh kiểm soát tác động sẽ làm rủi ro pháp lý tăng mạnh. | Cao | Lập `dpia_ctia.md`, data map, risk assessment và mitigation. |
| 7 | Chuyển dữ liệu ra nước ngoài nhưng chưa có hồ sơ chuyển dữ liệu | “Cross-border transfer: YES — transcript/audio có thể được xử lý bởi vendor AI/cloud nước ngoài.” | Nghị định 13/2023/NĐ-CP Điều 25 — chuyển dữ liệu cá nhân của công dân Việt Nam ra nước ngoài cần Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài và thủ tục gửi Bộ Công an. | CIC: rủi ro mất kiểm soát dữ liệu cá nhân; dữ liệu bị lộ có thể bị khai thác trái phép. | Cao | Xác định vendor nhận dữ liệu; lập hồ sơ transfer; giảm dữ liệu gửi ra ngoài bằng masking. |
| 8 | Chưa có hồ sơ rà soát vendor AI/cloud | “Hồ sơ rà soát điều khoản vendor: ✗ Chưa có.” | Nghị định 13/2023/NĐ-CP Điều 38 — bên kiểm soát phải chọn bên xử lý dữ liệu phù hợp và có biện pháp bảo vệ; Điều 39 — bên xử lý phải có hợp đồng/thỏa thuận xử lý dữ liệu. | CIC: third-party/vendor hoặc điểm yếu hệ thống đều có thể trở thành nguồn rò rỉ dữ liệu. | Cao | Tạo vendor register; review ToS/DPA; yêu cầu no-training/retention terms. |
| 9 | Chưa có retention/deletion policy cụ thể | “retention limit 30 ngày” mới là mitigation đề xuất, chưa phải policy đã triển khai. | Nghị định 13/2023/NĐ-CP Điều 16 — chủ thể có quyền yêu cầu xóa dữ liệu; xóa trong 72 giờ trong các trường hợp phù hợp; Điều 38 — bảo đảm quyền của chủ thể dữ liệu. | CIC: dữ liệu lưu lâu và không kiểm soát làm tăng thiệt hại khi bị tấn công. | Cao | Ban hành retention policy; tự động xóa; dashboard để khách hàng xóa meeting data. |
| 10 | Chưa có incident response / breach notification procedure | “Chưa có hồ sơ chứng cứ đầy đủ về dữ liệu và vendor.” | Nghị định 13/2023/NĐ-CP Điều 23 — phải thông báo Bộ Công an chậm nhất 72 giờ sau khi xảy ra vi phạm bảo vệ dữ liệu cá nhân. | CIC: VNCERT phải khuyến cáo người dân sau sự cố lộ dữ liệu, cho thấy breach response là bắt buộc thực tế. | Cao | Viết playbook 72 giờ; chỉ định incident owner; chạy tabletop exercise. |
| 11 | AI risk classification chưa gắn nghĩa vụ vận hành | “Tầng rủi ro Luật AI VN: Trung bình.” | Dự thảo/Luật AI Việt Nam theo hướng quản lý dựa trên cấp độ rủi ro; Luật Công nghiệp Công nghệ số 2025 có hiệu lực 01/01/2026 và đặt nền tảng quản lý AI/sản phẩm công nghệ số. | Kera pattern: sản phẩm có công nghệ/AI nhưng claim và vận hành không có hồ sơ chứng minh. | Trung bình | Gắn nhãn AI-generated summary; human review cho meeting quan trọng; log model/version/prompt. |
| 12 | Payment/fraud readiness chưa có khi mở subscription | “Nhật ký giám sát giao dịch bất thường: ✗ Chưa áp dụng / chưa cần ở giai đoạn hiện tại.” | Điều 324 BLHS — rửa tiền; Luật Phòng, chống rửa tiền 2022 có thể liên quan nếu sau này có luồng thanh toán, ví, referral payout hoặc marketplace. | Mr Pips/Shark Bình: payment/fintech rails bị cáo buộc liên quan rửa tiền qua ví/thanh toán. | Trung bình | Khi có billing: log giao dịch, cảnh báo bất thường, không tự vận hành ví/payout nếu chưa có năng lực compliance. |

## 6. Đối chiếu với Workshop 1, 2, 3

| Loại vi phạm | Workshop liên quan | Đối chiếu |
|---|---|---|
| Marketing thổi phồng | WS1 — Rà soát claim | WS1 đã phát hiện claim mức C. Audit v2 bổ sung thêm rủi ro claim tuyệt đối như “hiểu toàn bộ”, “không bỏ sót”, “2x cho mọi cuộc họp”. |
| Tầng rủi ro AI | WS2 — 3 câu hỏi | WS2 xếp MeeA ở mức Trung bình. Audit v2 giữ nguyên nhưng bổ sung nghĩa vụ vận hành: nhãn AI-generated, human review, log model/prompt/version. |
| Rủi ro vendor/thanh toán | WS3 — Hồ sơ chứng cứ | WS3 đã thấy thiếu vendor review và transaction monitoring. Audit v2 xác định vendor review là rủi ro cao ngay; transaction monitoring là rủi ro trung bình, kích hoạt khi có billing/payout. |
| Dữ liệu cá nhân | Tất cả + tech stack | Audit v2 tìm thêm các vi phạm ẩn: thiếu consent ghi âm, thiếu DPIA, thiếu hồ sơ chuyển dữ liệu ra nước ngoài, thiếu retention/deletion, thiếu breach procedure 72 giờ. |

## 7. TOP 5 vi phạm nghiêm trọng nhất và 3 hành động sửa cụ thể

### TOP 1 — Thiếu DPIA / hồ sơ đánh giá tác động dữ liệu cá nhân

**Bằng chứng:** “DPIA / CTIA: ✗ Chưa có.”  
**Điều luật:** Nghị định 13/2023/NĐ-CP Điều 24.  
**Mức:** Cao.

#### 3 hành động sửa

1. Tạo file `docs/compliance/dpia_ctia.md` gồm: mục đích xử lý, loại dữ liệu, data flow, vendor, thời gian lưu, rủi ro, biện pháp giảm thiểu.
2. Gửi bản chính hồ sơ theo Mẫu số 04 cho Bộ Công an trong thời hạn 60 ngày kể từ khi bắt đầu xử lý dữ liệu cá nhân ở production.
3. Cập nhật lại DPIA mỗi khi thêm vendor AI, thêm tính năng recording/speaker identification hoặc thay đổi nơi lưu dữ liệu.

---

### TOP 2 — Chuyển dữ liệu ra nước ngoài chưa có hồ sơ CTIA / transfer impact assessment

**Bằng chứng:** “Cross-border transfer: YES — transcript/audio có thể được xử lý bởi vendor AI/cloud nước ngoài.”  
**Điều luật:** Nghị định 13/2023/NĐ-CP Điều 25.  
**Mức:** Cao.

#### 3 hành động sửa

1. Tạo `vendor_data_map.md` ghi rõ vendor nào nhận audio, transcript, prompt, metadata, IP/log; quốc gia xử lý; thời gian lưu.
2. Lập Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài theo Mẫu số 06 và gửi Bộ Công an trong 60 ngày nếu có chuyển dữ liệu thật.
3. Giảm dữ liệu chuyển ra ngoài bằng masking: ẩn email, số điện thoại, tên riêng, mã khách hàng, nội dung nhạy cảm trước khi gửi sang LLM/transcription API.

---

### TOP 3 — Thiếu consent rõ ràng trước khi ghi âm/transcribe

**Bằng chứng:** “MeeA Bot ghi nhận audio, speaker, timestamp.”  
**Điều luật:** Nghị định 13/2023/NĐ-CP Điều 11 và Điều 13.  
**Mức:** Cao.

#### 3 hành động sửa

1. Thêm consent banner trước khi bot bắt đầu ghi âm: “Cuộc họp này sẽ được ghi âm/transcribe/xử lý bởi AI để tạo summary, timeline, knowledge graph.”
2. Lưu consent log gồm: user ID/email, meeting ID, thời gian đồng ý, phiên bản privacy notice, mục đích xử lý đã đồng ý.
3. Thêm cơ chế opt-out: người tham dự có thể yêu cầu không ghi nhận phát biểu hoặc host phải tắt MeeA nếu chưa đủ đồng ý.

---

### TOP 4 — Claim marketing AI thổi phồng, chưa có evidence

**Bằng chứng:** “AI hiểu toàn bộ nội dung cuộc họp theo thời gian thực”; “Tăng productivity 2x cho mọi cuộc họp.”  
**Điều luật:** Điều 198 BLHS; Luật Quảng cáo 2012; Luật Bảo vệ quyền lợi người tiêu dùng 2023.  
**Mức:** Cao.

#### 3 hành động sửa

1. Cấm toàn bộ claim tuyệt đối: “mọi”, “100%”, “không bỏ sót”, “thay thế hoàn toàn”, “hiểu toàn bộ”.
2. Với claim định lượng, chỉ dùng khi có test: ví dụ “trong test nội bộ 20 meeting, 70% user hoàn thành summary nhanh hơn”.
3. Tạo `ai_claim_testing_log.md`: mỗi claim có test case, dataset, kết quả, owner, ngày test và link demo/output.

---

### TOP 5 — Chưa có vendor review cho AI/cloud/transcription

**Bằng chứng:** “Hồ sơ rà soát điều khoản vendor: ✗ Chưa có.”  
**Điều luật:** Nghị định 13/2023/NĐ-CP Điều 38 và Điều 39.  
**Mức:** Cao.

#### 3 hành động sửa

1. Lập `vendor_terms_review.md` cho từng vendor: OpenAI/Anthropic/Gemini, transcription API, cloud, vector DB, analytics, error tracking.
2. Với từng vendor, kiểm tra tối thiểu: data retention, model training, subprocessor, region, deletion request, breach notification, DPA.
3. Đặt rule kỹ thuật: không gửi transcript thô sang vendor chưa pass review; nếu cần debug thì dùng dữ liệu giả hoặc đã ẩn danh.

## 8. Honest marketing rewrite — bản dùng ngay

| Claim cũ | Phiên bản nên dùng |
|---|---|
| “AI hiểu toàn bộ nội dung cuộc họp theo thời gian thực.” | “MeeA hỗ trợ phân tích transcript cuộc họp gần thời gian thực để tạo summary, timeline và gợi ý câu trả lời dựa trên nội dung đã ghi nhận.” |
| “Không bỏ sót action item quan trọng.” | “MeeA hỗ trợ phát hiện action items; người dùng nên review lại trước khi gửi biên bản chính thức.” |
| “Tăng productivity 2x cho mọi cuộc họp.” | “MeeA đang được thử nghiệm để giảm thời gian ghi chú và tổng hợp sau họp; hiệu quả thực tế phụ thuộc vào loại cuộc họp và chất lượng audio/transcript.” |
| “Thay thế hoàn toàn việc ghi biên bản thủ công.” | “MeeA giảm khối lượng ghi chép thủ công, nhưng các cuộc họp quan trọng vẫn nên có người review cuối.” |
| “AI trả lời chính xác mọi câu hỏi về meeting.” | “MeeA trả lời dựa trên transcript và tài liệu đã xử lý; câu trả lời có thể thiếu nếu audio kém, người nói chồng nhau hoặc nội dung không được ghi nhận.” |

## 9. Compliance backlog 30 ngày

| Tuần | Việc cần hoàn thành | Output |
|---|---|---|
| Tuần 1 | DPIA + data map + consent flow | `dpia_ctia.md`, `data_flow_diagram.md`, consent banner |
| Tuần 2 | Vendor review + cross-border transfer assessment | `vendor_terms_review.md`, `vendor_data_map.md`, transfer dossier draft |
| Tuần 3 | Claim testing + marketing approval process | `ai_claim_testing_log.md`, approval checklist |
| Tuần 4 | Retention/deletion + incident response | retention policy, deletion workflow, breach playbook 72h |

## 10. Founder checklist trước khi launch

- [ ] Không còn claim mức C trên landing page, pitch deck, pinned post.
- [ ] Mọi claim định lượng đều có evidence hoặc được đổi thành claim định tính.
- [ ] Có consent rõ ràng trước khi record/transcribe.
- [ ] Có privacy notice nêu rõ loại dữ liệu, mục đích, vendor, thời gian lưu, quyền xóa/rút consent.
- [ ] Có DPIA / hồ sơ đánh giá tác động xử lý dữ liệu cá nhân.
- [ ] Có hồ sơ chuyển dữ liệu ra nước ngoài nếu dùng AI/cloud quốc tế.
- [ ] Có vendor review cho LLM, transcription, cloud, vector DB, analytics.
- [ ] Có retention/deletion policy.
- [ ] Có incident response playbook 72 giờ.
- [ ] Có log model/version/prompt/output cho các tính năng AI quan trọng.
- [ ] Có người chịu trách nhiệm data protection/compliance nội bộ.

## 11. Kết luận

MeeA không thuộc nhóm rủi ro cao như y tế, tài chính, tuyển dụng, giáo dục hay hành pháp, nhưng vẫn có rủi ro pháp lý đáng kể vì xử lý dữ liệu cuộc họp, voice/audio, transcript, nội dung nội bộ và có thể chuyển dữ liệu sang vendor AI/cloud nước ngoài.

Ba việc cần làm ngay trước khi mở rộng khách hàng:

1. Hoàn thiện DPIA/CTIA và data map.
2. Sửa toàn bộ claim marketing mức C.
3. Rà soát vendor AI/cloud và thiết lập consent + retention + incident response.

Nếu làm đủ các hồ sơ này, founder có thể chứng minh rằng mình đã thẩm định, biết rủi ro và có hành động kiểm soát trước khi launch hoặc scale.
