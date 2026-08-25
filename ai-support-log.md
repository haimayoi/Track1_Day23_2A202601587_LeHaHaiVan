# AI Support Log — Track 1 Day 23

**Học viên:** Lê Hà Hải Vân  
**MHV:** 2A202601587  
**Dự án:** Vlearn AI Tutor — use case Phân tích sâu: Hỏi đáp / Giải bài tập  

---

### 1. AI đã giúp tôi ở đâu?
- Tôi dùng AI để hỗ trợ brainstorm và dựng khung Metrics Pack đầy đủ các mục (00 Phạm vi, 01 Core Action, 02 Nature & Cadence, 03 Metric System, 04 Retention, 05 Product Loop, 06 Tracking nhanh, 07 Revision) dựa trên bối cảnh eval sản phẩm Vlearn AI Tutor đã có (rubric scope classification, answer quality, citation grounding, adversarial handling).
- AI hỗ trợ gợi ý tên các telemetry event theo chuẩn `object_action` (như `query_submitted`, `query_scope_classified`, `citation_attached`, `query_resolved`, `query_corrected`).
- AI soạn thảo các tiêu chí nghiệm thu mẫu (Acceptance Criteria) cho tracking và hỗ trợ tạo giao diện HTML trình bày trực quan (`metrics-pack-standalone.html`).

### 2. AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?
- **Completion rule chưa sát với thực tế vận hành:** AI ban đầu đề xuất completion rule dạng "không có follow-up phủ định trong X phút" một cách thuần lý thuyết, chưa khớp chính xác với cách giao diện Vlearn AI Tutor ghi nhận phản hồi thực tế (cần kết hợp cả cửa sổ thời gian chờ không có follow-up phủ định lẫn hành vi bấm "hữu ích" trực tiếp của học viên).
- **Dùng thuật ngữ chung chung, không sát bối cảnh Vlearn:** AI dùng các từ mang tính mặc định như "AI Tutor chung chung", "sinh viên", "môn học" thay vì gọi đúng tên sản phẩm "Vlearn AI Tutor", đối tượng "học viên", và đơn vị phân loại nội dung chính xác trong hệ thống Vlearn là "bài học" (lesson).
- **Loop hypothesis còn mang tính khái quát:** AI đưa ra giả thuyết sản phẩm còn thiếu tính thuyết phục về mặt kỹ thuật AI, chưa làm nổi bật cơ chế tích lũy dữ liệu ngữ cảnh (retrieval grounding) từ lịch sử câu hỏi của bài học để giúp tăng tỷ lệ resolved ở các lượt hỏi sau.

### 3. Tôi đã tự sửa hoặc quyết định lại điều gì?
- **Chốt 3 quyết định lõi (Gate 1–5 trong brief):**
  1. *Core Action (Mục 01):* Tôi tự chốt Core Action là `query_resolved` — hoàn thành một phiên hỏi–đáp được chấp nhận. Bổ sung điều kiện ngưỡng chất lượng (in-scope + citation hợp lệ) và minh bạch về phản hồi người dùng.
  2. *Cadence (Mục 02):* Tôi tự phân tích và khẳng định nhịp sử dụng của học viên mang tính *event-response*, bùng nổ quanh deadline bài tập và mùa thi. Do đó, quyết định chọn **WAU (Weekly Active Users)** làm nhịp đo chính cấp user, kiên quyết không dùng DAU làm chỉ số chính.
  3. *Metric Hypothesis (Mục 05):* Tôi tự viết lại hypothesis theo tư duy kỹ thuật AI: Nếu loop hoạt động, North Star Metric (*resolved-quality query / user hoạt động / tuần*) sẽ tăng trong 4 tuần từ activation vì lịch sử hỏi–đáp lưu theo bài học giúp retrieval chính xác hơn ở các lượt hỏi sau, làm tăng tỷ lệ resolved và giảm số lần phải hỏi lại.
- **Chuẩn hóa thuật ngữ & đối tượng (Gate 5 / Revision):**
  - "AI Tutor" → "Vlearn AI Tutor"
  - "sinh viên" → "học viên"
  - "môn học" → "bài học" (lesson)
- **Hoàn thiện bản Markdown & HTML:** Đồng bộ hóa tất cả các điều chỉnh trên vào bản `metrics-pack.md` và `metrics-pack-standalone.html`.

