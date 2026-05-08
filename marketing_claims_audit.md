# Marketing Claims Audit — MeeA / AI Meeting Assistant

**Ngày rà soát:** 08/05/2026  
**Người rà soát:** Founder team MeeA

## Phạm vi rà soát

Các claim được rà soát dựa trên các tài liệu/ý tưởng đã làm cho dự án AI trợ lý meeting:

- Landing page chính: thông điệp sản phẩm, hero section, phần tính năng, phần lợi ích.
- Bài đăng pin Twitter/Facebook/LinkedIn: pitch ngắn cho người dùng và nhà đầu tư.
- Slide “What we do” trong pitch deck Day 19/Milestone investor package.
- Các nội dung đã dùng trong PRD, roadmap, risk register, solo pitch lab.

Sản phẩm hiện tại được hiểu là: **trợ lý AI realtime cho buổi họp/buổi học, giúp team biến cuộc thảo luận thành timeline, hỏi đáp theo ngữ cảnh và từng bước xây dựng meeting memory của team**.

## Nguyên tắc phân loại

| Mức | Ý nghĩa | Cách xử lý |
|---|---|---|
| **A** | Chứng minh được bằng demo, dữ liệu, case study hoặc artifact hiện có | Có thể giữ, nhưng nên ghi rõ phạm vi |
| **B** | Có thể đúng nhưng chưa đủ bằng chứng định lượng | Giữ với wording thận trọng, thêm kế hoạch đo |
| **C** | Thổi phồng, dễ gây hiểu sai, không có evidence rõ ràng | Phải sửa ngay trước khi public |

## Bảng claim audit

| # | Câu gốc | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|---|---|---|---|---|---|
| 1 | “Trợ lý AI realtime cho mọi buổi họp, giúp team không bao giờ bỏ sót thông tin.” | Landing hero | C | Chưa có dữ liệu chứng minh “mọi buổi họp” và “không bao giờ bỏ sót”. Product còn đang hoàn thiện version 2, readiness khoảng 60–70% để demo. | “Trợ lý AI hỗ trợ ghi nhận và tổ chức nội dung buổi họp theo thời gian thực, giúp team giảm nguy cơ bỏ sót các ý chính.” | Fix tuần này |
| 2 | “Biến mọi cuộc họp thành timeline, Q&A và knowledge graph realtime.” | Landing hero / What we do slide | B | Timeline realtime và Q&A là core feature đang ưu tiên; knowledge graph là strategic/longer-term bet, chưa nên nói như tính năng đã hoàn thiện. | “Biến nội dung họp thành timeline realtime và hỗ trợ hỏi đáp theo ngữ cảnh; knowledge graph đang được phát triển để mở rộng meeting memory.” | Sửa wording trước pitch |
| 3 | “AI hiểu toàn bộ nội dung cuộc họp của team.” | Feature section | C | Chưa có benchmark về độ chính xác hiểu nội dung, nhận diện ngữ cảnh, tên riêng, quyết định, action item. Có rủi ro hallucination đã được ghi trong risk register. | “AI hỗ trợ hiểu và truy xuất các ý chính trong transcript cuộc họp; các câu trả lời quan trọng cần được người dùng kiểm tra lại.” | Fix ngay |
| 4 | “Hỏi đáp realtime chính xác như một thành viên đã tham gia họp.” | Landing feature / Demo script | C | Chưa có test accuracy, chưa có case study; so sánh với con người dễ bị hiểu là thay thế thành viên team. | “Người dùng có thể đặt câu hỏi trên nội dung đã được ghi nhận trong buổi họp để nhanh chóng tìm lại ý chính, quyết định và đầu việc.” | Fix ngay |
| 5 | “Tạo knowledge graph realtime để AI nhớ toàn bộ lịch sử làm việc của team.” | Pitch deck / Product vision | C | Knowledge graph là tính năng dài hạn; chưa có bằng chứng về khả năng nhớ “toàn bộ”. Cũng có rủi ro privacy và data handling. | “Từng bước xây dựng meeting memory có cấu trúc từ các buổi họp, bắt đầu với timeline, summary và các liên kết đơn giản giữa chủ đề, người phụ trách, quyết định.” | Chuyển sang roadmap / vision |
| 6 | “Tự động tóm tắt meeting và trích xuất action item.” | Feature section | B | Đây là use case rõ ràng của sản phẩm; tuy nhiên chưa có số liệu precision/recall hoặc user acceptance. | “Hỗ trợ tạo bản tóm tắt và gợi ý action item từ transcript; người dùng có thể chỉnh sửa trước khi lưu hoặc gửi.” | Giữ nhưng thêm disclaimer |
| 7 | “Tiết kiệm 50% thời gian ghi chú và follow-up sau họp.” | Landing benefit / Sales claim | C | Chưa có A/B test hoặc pilot đo thời gian trước/sau. | “Mục tiêu của sản phẩm là giảm thời gian ghi chú và follow-up sau họp; team sẽ đo bằng pilot trước/sau trong 2–4 tuần.” | Không public số 50% |
| 8 | “Tăng productivity của team lên 2x.” | Social pinned post / Investor teaser | C | Không có dữ liệu productivity baseline hoặc cohort test. Claim rộng và khó chứng minh. | “Giúp team truy xuất lại nội dung họp nhanh hơn và giảm việc hỏi lại các thông tin đã được thảo luận.” | Fix ngay |
| 9 | “MeeA thay thế việc ghi biên bản thủ công.” | Landing comparison | C | Sản phẩm hỗ trợ nhưng chưa thể thay thế hoàn toàn do cần kiểm tra lỗi transcript, lỗi ngữ cảnh, quyết định quan trọng. | “MeeA hỗ trợ soạn nháp biên bản họp từ transcript để người phụ trách chỉnh sửa nhanh hơn.” | Fix ngay |
| 10 | “Không cần đọc lại transcript dài, cứ hỏi AI là có câu trả lời.” | Landing pain point | B | Q&A theo transcript là tính năng chính; nhưng câu trả lời có thể thiếu/nhầm nếu transcript lỗi hoặc câu hỏi vượt ngoài nội dung họp. | “Thay vì đọc lại toàn bộ transcript, người dùng có thể hỏi AI để tìm nhanh thông tin liên quan trong nội dung đã ghi nhận.” | Giữ, sửa nhẹ |
| 11 | “Meeting memory tiếng Việt đầu tiên cho startup nhỏ và team sinh viên.” | Pitch deck / Twitter pitch | C | “Đầu tiên” là claim thị trường rất khó chứng minh, cần market scan đầy đủ. | “Meeting memory tiếng Việt được thiết kế cho startup nhỏ, nhóm học tập và team sinh viên.” | Bỏ chữ “đầu tiên” |
| 12 | “Pilot target: 60% activation, 15 team active.” | Investor package / KPI slide | A | Đây là mục tiêu pilot, không phải kết quả đã đạt. Có thể dùng nếu ghi rõ là target. | “Mục tiêu pilot: 60% activation và 15 team active trong giai đoạn thử nghiệm.” | Giữ, ghi rõ “target” |
| 13 | “Test 50–100 team trong 12 tháng.” | Investor ask | A | Đây là kế hoạch/ask đã nêu trong investor package, không phải claim hiệu quả sản phẩm. | “Kế hoạch sử dụng vốn: test 50–100 team trong 12 tháng để kiểm chứng activation, retention và willingness to pay.” | Giữ |
| 14 | “MeeA tích lũy context riêng của team qua project names, roles và decision history.” | Pitch memo / Moat slide | B | Đây là hướng khác biệt hóa hợp lý, nhưng chưa chứng minh được moat hoặc độ chính xác tích lũy context. | “MeeA hướng tới việc tích lũy context riêng của team như tên dự án, vai trò và lịch sử quyết định; cần kiểm chứng qua pilot dài hạn.” | Giữ ở dạng hypothesis |
| 15 | “AI giúp team ra quyết định tốt hơn sau mỗi cuộc họp.” | Landing benefit / Closing section | C | “Ra quyết định tốt hơn” là outcome rộng, chưa có dữ liệu đo. | “AI giúp team xem lại quyết định, lý do và action item sau mỗi cuộc họp để giảm nhầm lẫn khi follow-up.” | Fix tuần này |

## Thống kê

- Tổng số claim: 15
- Mức A: 2
- Mức B: 4
- Mức C: 9

## TOP 3 priority sửa ngay

1. **Bỏ hoặc sửa mọi claim tuyệt đối** như “mọi buổi họp”, “không bao giờ bỏ sót”, “hiểu toàn bộ”, “nhớ toàn bộ”.
   - Lý do: đây là nhóm claim dễ bị xem là thổi phồng vì chưa có benchmark hoặc pilot data.
   - Cách sửa: dùng “hỗ trợ”, “giảm nguy cơ”, “tìm nhanh”, “gợi ý”, “người dùng kiểm tra lại”.

2. **Không nói knowledge graph realtime như tính năng đã hoàn thiện.**
   - Lý do: roadmap trước đó cho thấy timeline và Q&A là phần ưu tiên gần hơn, còn knowledge graph là strategic bet/longer-term feature.
   - Cách sửa: đưa knowledge graph vào phần “đang phát triển” hoặc “product vision”.

3. **Gỡ các số liệu hiệu quả chưa được test** như “tiết kiệm 50% thời gian”, “tăng productivity 2x”.
   - Lý do: chưa có A/B test, cohort pilot hoặc baseline đo lường.
   - Cách sửa: chuyển thành mục tiêu đo trong pilot: “sẽ đo thời gian ghi chú trước/sau”, “sẽ đo activation, retention, time saved”.

## Landing page honest version đề xuất

### Hero

**Trước khi sửa**

> Trợ lý AI realtime cho mọi buổi họp, giúp team không bao giờ bỏ sót thông tin.

**Sau khi sửa**

> Trợ lý AI hỗ trợ ghi nhận, tổ chức và truy xuất nội dung buổi họp theo thời gian thực, giúp team tìm lại ý chính, quyết định và đầu việc dễ hơn.

### Sub-headline

**Trước khi sửa**

> Biến mọi cuộc họp thành timeline, Q&A và knowledge graph realtime.

**Sau khi sửa**

> MeeA biến nội dung họp thành timeline realtime, hỗ trợ hỏi đáp theo ngữ cảnh và từng bước xây dựng meeting memory cho team.

### Feature 1 — Realtime timeline

**Honest version**

> Tự động sắp xếp các ý chính của buổi họp thành timeline theo thời gian, giúp team xem lại diễn biến thảo luận mà không cần đọc toàn bộ transcript.

### Feature 2 — Q&A theo nội dung họp

**Honest version**

> Đặt câu hỏi trên nội dung đã được ghi nhận trong buổi họp để tìm nhanh quyết định, lý do, người phụ trách hoặc nội dung đã thảo luận.

### Feature 3 — Meeting memory

**Honest version**

> Lưu lại các buổi họp theo cấu trúc để team từng bước xây dựng bộ nhớ làm việc: chủ đề, quyết định, action item và người liên quan. Knowledge graph là hướng phát triển tiếp theo.

### Disclaimer nên có ở cuối landing page

> MeeA là công cụ hỗ trợ ghi chú, tóm tắt và truy xuất nội dung họp. Với các quyết định quan trọng, người dùng nên kiểm tra lại transcript hoặc xác nhận với người phụ trách trước khi hành động.

## Pinned post honest version

### Version ngắn cho Twitter/X hoặc LinkedIn

MeeA là trợ lý AI meeting cho startup nhỏ, nhóm học tập và team sinh viên.

Sản phẩm giúp biến nội dung họp thành timeline realtime, hỗ trợ hỏi đáp theo ngữ cảnh và gợi ý summary/action item để team follow-up dễ hơn.

Hiện team đang test version 2 với mục tiêu kiểm chứng activation, độ chính xác Q&A và mức tiết kiệm thời gian ghi chú trong pilot.

## Slide “What we do” honest version

### What we do

MeeA helps small teams turn messy meeting discussions into structured meeting memory.

**Current focus**
- Realtime meeting transcription
- Realtime timeline generation
- Contextual Q&A based on meeting content
- Summary and action item draft

**Next**
- Structured meeting memory across multiple sessions
- Lightweight knowledge graph connecting topics, decisions, owners and follow-ups

**What we do not claim yet**
- We do not claim to replace human note-takers.
- We do not claim 100% accuracy.
- We do not claim productivity improvement before pilot data.
- We do not claim full knowledge graph maturity in the current demo.

## Tự kiểm tra conversion

### Landing page mới có còn convert được không?

Có, vì bản honest version vẫn giữ được value proposition chính:

- Người dùng vẫn hiểu MeeA giúp họ đỡ mất công đọc lại transcript.
- Timeline realtime và Q&A theo nội dung họp vẫn là painkiller rõ ràng.
- Product không bị yếu đi, chỉ bớt claim tuyệt đối.
- Với target ban đầu là team sinh viên, nhóm học tập và startup nhỏ, thông điệp “giúp tìm lại ý chính, quyết định, action item” đủ cụ thể và dễ hiểu hơn “AI hiểu toàn bộ meeting”.

### Nếu conversion giảm thì vấn đề có thể nằm ở đâu?

Nếu landing page honest version không convert, khả năng cao vấn đề không phải vì wording trung thực, mà vì một trong các nguyên nhân sau:

1. Pain chưa đủ đau: team nhỏ có thể chấp nhận ghi chú thủ công hoặc dùng Google Docs/Notion.
2. Workflow chưa rõ: người dùng chưa biết phải đưa audio/transcript vào MeeA như thế nào.
3. Differentiation chưa đủ mạnh: nếu chỉ “summary meeting”, dễ bị so với Zoom AI, Notion AI, Gemini, ChatGPT.
4. Trust gap: người dùng chưa tin AI xử lý đúng nội dung họp tiếng Việt, tên riêng, quyết định và action item.
5. Demo chưa đủ mượt: product hiện mới 60–70% sẵn sàng demo, nên claim nên tập trung vào pilot và learning.

## Kế hoạch evidence cần thu trong pilot

| Claim muốn dùng sau này | Evidence cần có | Cách đo |
|---|---|---|
| “Giảm thời gian ghi chú sau họp” | Thời gian ghi chú trước/sau | Đo 10–20 team trong 2–4 tuần |
| “Q&A giúp tìm lại thông tin nhanh hơn” | Thời gian tìm thông tin bằng transcript vs hỏi AI | Task-based test |
| “Summary/action item hữu ích” | % summary/action item được user giữ lại sau chỉnh sửa | Product analytics |
| “Timeline realtime giúp theo dõi meeting tốt hơn” | User rating + số lần mở timeline trong/ sau họp | Event tracking |
| “Meeting memory tạo giá trị qua nhiều buổi” | Retention theo team qua 3–5 buổi họp | Cohort tracking |
| “AI trả lời đủ chính xác cho use case nội bộ” | Accuracy review bởi người dùng hoặc evaluator | Sample 100 câu hỏi từ transcript |

## Kết luận

Bản marketing hiện tại nên tránh ba nhóm claim rủi ro:

1. Claim tuyệt đối về năng lực AI: “hiểu toàn bộ”, “không bao giờ bỏ sót”, “nhớ toàn bộ”.
2. Claim định lượng chưa có data: “tiết kiệm 50%”, “tăng productivity 2x”.
3. Claim thay thế con người: “thay thế ghi biên bản thủ công”, “chính xác như thành viên đã tham gia họp”.

Thông điệp an toàn hơn nhưng vẫn có sức bán là:

> MeeA giúp team biến nội dung họp thành timeline realtime, hỏi đáp theo ngữ cảnh và bản nháp summary/action item, để việc xem lại và follow-up sau họp nhanh, rõ ràng và ít nhầm lẫn hơn.
