# Vlearn AI Tutor — Metrics Pack (Track 1 · Day 23)

**Học viên:** Lê Hà Hải Vân · **MHV:** `2A202601587`  
**Dự án:** Vlearn AI Tutor — trợ lý học tập dùng AI, giúp học viên hỏi đáp và giải bài tập, trả lời có trích dẫn nguồn tài liệu bài học.  
**Use case phân tích:** Một luồng cụ thể — học viên đặt một câu hỏi/bài tập đang vướng và nhận câu trả lời. Không phân tích toàn bộ tính năng Vlearn AI Tutor.

> ⚠️ **Minh bạch AI:** Bản dưới đây là khung do AI dựng dựa trên bối cảnh dự án Vlearn AI Tutor đã có (eval scope classification, answer quality, citation grounding, adversarial handling). Theo luật của bài lab, ba quyết định lõi — **core action (mục 01)**, **kết luận cadence (mục 02)**, **metric hypothesis (mục 05)** — cần học viên tự đọc, đối chiếu với cách Vlearn AI Tutor thật sự vận hành, và xác nhận hoặc sửa lại trước khi nộp. Chi tiết ở [`ai-support-log.md`](file:///d:/Track1_Day23_2A202601587_LeHaHaiVan/ai-support-log.md).

---

## 00 — Phạm vi

| Mục | Nội dung |
|---|---|
| Dự án | Vlearn AI Tutor — trợ lý học tập dùng AI giúp học viên hỏi đáp và giải bài tập, trả lời có trích dẫn nguồn tài liệu. |
| Use case phân tích | Một luồng cụ thể: học viên đặt một câu hỏi đang vướng và nhận câu trả lời. |
| Persona | Học viên tự học ngoài giờ ở lớp, đang ôn bài một mình, thường vào buổi tối hoặc gần kỳ thi giữa kỳ. |
| Core job | "Mình đang bí một khái niệm ngay lúc này, không có ai để hỏi. Mình cần một câu trả lời đúng và có căn cứ để tin tưởng dùng ngay, chứ không cần một trợ lý AI thông minh chung chung." |

---

## 01 — Core Action Card

| Thành phần | Trả lời |
|---|---|
| Target user | Học viên đang tự học, đã đăng nhập Vlearn |
| Core job | Giải quyết một câu hỏi cụ thể đang vướng, có căn cứ để tin tưởng áp dụng ngay |
| Core action | Đặt một câu hỏi và nhận được câu trả lời được **chấp nhận** (query được resolve, không bị sửa/phản đối) |
| Object | Một lượt hỏi (query) cụ thể, gắn với một phiên/thread hỏi đáp và một bài học |
| Preconditions | User có một câu hỏi trong phạm vi (in-scope) bài học; hệ thống có nguồn tài liệu (slide) để trích dẫn cho bài đó |
| Completion rule | Câu trả lời được phân loại in-scope, đạt ngưỡng chất lượng theo rubric (đúng nội dung + có citation hợp lệ), **và** user không gửi follow-up mang tính sửa/phản đối trong cửa sổ thời gian xác định — hoặc user chủ động đánh dấu "hữu ích" |
| Core value | Hiểu và giải quyết được vướng mắc ngay lúc cần, có căn cứ để tin tưởng dùng câu trả lời |
| Evidence of value | Không có correction/follow-up phủ định trong cùng thread; có citation hợp lệ; đạt điểm quality theo rubric eval |
| Candidate event | `query_resolved` |

**Tự kiểm 5 tiêu chí**

- [x] **Gần core value** — resolve = giá trị đã được nhận trực tiếp, không phải bước trung gian
- [x] **Có thể lặp lại** — mỗi câu hỏi/bài tập mới là một lượt lặp lại độc lập
- [x] **Có thể quan sát** — completion rule rõ ràng: có/không follow-up phủ định, có/không citation
- [x] **Có ý nghĩa** — tăng resolved gắn với chất lượng + citation, không phải số lượng thuần
- [~] **Có thể tác động** — team cải thiện được (retrieval, scope classifier, prompt), nhưng một phần phụ thuộc độ khó câu hỏi user đặt ra — *cân nhắc lại khi bạn có dữ liệu thật*

**Vì sao không chọn "mở app" hay "hỏi AI":** đó là thao tác giao diện/start event — user có thể gửi câu hỏi và nhận câu trả lời sai/lạc đề, tức chưa chạm core value. Core action phải là hoàn tất + được chấp nhận.

---

## 02 — Action Nature Card + Kết luận cadence

| Thành phần | Trả lời |
|---|---|
| Actor | User cá nhân (không phải account nhóm/team) |
| Intent | Cần giải quyết ngay một vướng mắc học tập cụ thể — không phải nhu cầu lặp lại đều đặn kiểu thói quen |
| Trigger | User chủ động, nhưng bị thúc đẩy bởi sự kiện bên ngoài: gặp khái niệm mới, sắp tới hạn nộp bài, hoặc gần kỳ thi |
| Effort | Trung bình — 1–3 phút để mô tả rõ câu hỏi/bài tập |
| Value timing | Ngay lập tức, nếu câu trả lời đúng và có citation đáng tin |
| State | Lịch sử hỏi đáp được lưu theo bài/thread, có thể tra lại và làm ngữ cảnh cho lần hỏi sau |
| Dependency | Phụ thuộc lịch học/deadline bên ngoài của user; không phụ thuộc người khác hay approval |
| Repeat condition | Gặp bài tập/khái niệm mới, hoặc ôn tập dồn dập gần ngày thi — tần suất tăng theo cụm, không đều theo ngày |

**Dạng hành vi:** Phản ứng theo sự kiện (event-response), có yếu tố chu kỳ học kỳ.

**Kết luận cadence:** Đối với **học viên tự học**, core action **"hoàn thành một phiên hỏi–đáp được chấp nhận"** thường xuất hiện **theo cụm không đều, tăng vọt quanh deadline bài tập và mùa thi** vì **nhu cầu bị kéo bởi lịch học bên ngoài (assignment/exam-driven) chứ không phải thói quen nội tại hằng ngày**. Do đó, nhịp đo phù hợp là **weekly active (WAU) làm nhịp chính, đối chiếu thêm theo học kỳ** ở cấp **user** — không dùng DAU làm chỉ số chính.

*Cân nhắc: tần suất cao hơn không mặc nhiên tốt hơn — Vlearn AI Tutor giỏi có thể giúp giải quyết nhanh hơn và cần hỏi lại ít lần hơn cho cùng một bài.*

---

## 03 — Metric System

**Activation**
- Start event: `account_first_active` — lần đầu user gửi một query
- Activation event: `first_query_resolved` — lượt query đầu tiên được resolve
- Time window: Trong vòng **3 ngày** kể từ start event — vì nhu cầu học tập thường phát sinh gấp, không nên chờ user lâu để thấy giá trị đầu tiên

**Engagement**
- Frequency: số `query_resolved` trên mỗi tuần có hoạt động (không ép daily)
- Depth: tỷ lệ query đạt ngưỡng chất lượng có citation trên tổng số query trong phiên (ít phải hỏi lại = value cao hơn/lượt)

**North Star Metric:** Số lượt hỏi–đáp đạt chất lượng (resolved-quality query) trên mỗi user hoạt động, mỗi tuần.
- Unit of value: 1 lượt hỏi–đáp resolved
- Quality threshold: in-scope + đúng rubric + có citation hợp lệ
- Frequency: mỗi tuần hoạt động / user

**Leading indicators**
1. Scope classification accuracy — query bị phân loại sai phạm vi sẽ dẫn tới câu trả lời không dùng được → giảm khả năng resolve
2. Citation coverage rate — câu trả lời thiếu trích dẫn làm giảm niềm tin → user rời đi thay vì quay lại lần sau
3. Time-to-first-resolved-answer — phản hồi chậm làm giảm khả năng user tiếp tục dùng đúng lúc đang cần gấp

**Counter-metric**
1. Silent wrong-accept rate (qua audit định kỳ) — câu trả lời sai nhưng vẫn được tính "resolved" vì user không phát hiện — tránh việc tối ưu resolved-rate bằng câu trả lời tự tin nhưng sai
2. Cost per resolved query — tránh tăng resolved-rate bằng cách gọi model lớn/nhiều lần hơn một cách không bền vững

---

## 04 — Retention Definition

| Thành phần | Trả lời |
|---|---|
| Unit | User (tài khoản học viên) |
| Cohort entry | `first_query_resolved` — ngày user activation |
| Return event | Có ít nhất một `query_resolved` mới sau cohort entry |
| Window | Weekly (cửa sổ 7 ngày trượt), đối chiếu thêm theo giai đoạn học kỳ |
| Threshold | ≥ 1 lượt `query_resolved` trong tuần đang xét |
| Segment | Theo bài học, và theo giai đoạn học kỳ (giữa kỳ so với gần thi) |

So sánh với ba mốc: chu kỳ tự nhiên (tuần có hoạt động, không phải D1/D7 cứng), cohort đúng segment (bài học/giai đoạn), benchmark cùng nhóm sản phẩm học tập.

---

## 05 — Product Loop

**Loại loop:** Event-response

**Chu kỳ 1:** Gặp bài tập/khái niệm khó khi tự học → Đặt câu hỏi, nhận câu trả lời được resolve → Hiểu & giải quyết được vướng mắc, có citation để tin tưởng → Lịch sử hỏi–đáp theo bài học được lưu lại

**Chu kỳ 2:** Bài tập/khái niệm mới xuất hiện → Hỏi tiếp — retrieval chính xác hơn nhờ lịch sử bài học đã lưu → Resolve nhanh hơn, ít phải hỏi lại hơn lần trước

**Metric hypothesis:** Nếu loop này hoạt động, **North Star Metric (resolved-quality query / user hoạt động / tuần)** sẽ **tăng** trong vòng **4 tuần kể từ activation**, vì **lịch sử hỏi–đáp theo bài học giúp retrieval chính xác hơn ở các lượt hỏi sau, làm tăng tỷ lệ resolved và giảm số lần phải hỏi lại**.

**Reason to return (không cần notification):** chính bài tập/deadline/kỳ thi là trigger tự nhiên bên ngoài; phần "đầu tư" giữ chân thật sự là lịch sử hỏi–đáp theo bài học đã lưu — càng dùng, retrieval càng chính xác cho lần sau.

---

## 06 — Tracking nhanh

| Event | Ý nghĩa | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `account_first_active` | Mốc bắt đầu (start event) của activation window | Lần đầu user gửi một query | Activation window |
| `query_submitted` | User gửi một câu hỏi/bài tập mới | Ngay khi request được gửi tới hệ thống | Engagement (frequency), mẫu số NSM |
| `query_scope_classified` | Hệ thống phân loại query có in-scope hay không | Ngay sau khi scope classifier trả kết quả | Leading indicator: scope classification accuracy |
| `answer_generated` | Câu trả lời hoàn chỉnh được trả về cho query | Khi response đã sinh xong hoàn toàn (không bắn khi mới bắt đầu stream) | Time-to-first-resolved-answer, cost per query |
| `citation_attached` | Câu trả lời có (hoặc không có) trích dẫn hợp lệ đi kèm | Cùng lúc với answer_generated (ghi rõ has_citation true/false) | Citation coverage rate |
| `query_resolved` | Câu trả lời được chấp nhận | Hết time window không có follow-up phủ định, hoặc user bấm "hữu ích" | Activation, NSM, retention return event |
| `query_corrected` | User gửi follow-up mang tính sửa/phản đối | Khi user gửi follow-up phủ định trong cùng thread | Loại trừ khỏi resolved; đầu vào counter-metric wrong-accept rate |
| `audit_answer_labeled` | Nhãn đúng/sai từ audit định kỳ | Theo batch audit định kỳ (không real-time) | Counter-metric: silent wrong-accept rate |

**Tiêu chí nghiệm thu**

1. Với mỗi cặp `user_id` và `query_id`, hệ thống chỉ ghi `query_resolved` đúng một lần — khi hết time window mà không có follow-up phủ định, hoặc ngay khi user bấm "hữu ích". Tải lại trang hoặc mở lại thread không được tạo thêm event cho cùng lượt hỏi.
2. `answer_generated` chỉ được ghi khi câu trả lời đã sinh xong hoàn toàn — không bắn khi mới bắt đầu stream. Retry do lỗi mạng không tạo thêm event trùng cho cùng `query_id`.
3. `citation_attached` luôn được ghi kèm `has_citation=false` một cách tường minh khi câu trả lời không có trích dẫn — không được bỏ qua event này, để mẫu số của citation coverage rate luôn đúng.

---

## 07 — Revision

| STT | Nội dung thay đổi | Lý do |
|---|---|---|
| 1 | **Core action, cadence, metric hypothesis: giữ nguyên** | Sau khi đối chiếu với cách Vlearn AI Tutor vận hành thật, ba quyết định lõi này vẫn đứng vững, không cần đổi. |
| 2 | **Đổi thuật ngữ sản phẩm & người dùng:** "AI Tutor" → "Vlearn AI Tutor", "sinh viên" → "học viên" | Dùng đúng tên sản phẩm và cách gọi người dùng thật trong hệ thống Vlearn, thay vì tên chung chung ở bản nháp. |
| 3 | **Đổi đơn vị nội dung:** "môn học" → "bài học" (lesson) ở Object / Preconditions / Segment / Saved State | Đơn vị quản lý nội dung và tài liệu thực tế trong Vlearn là bài học (lesson), không phải môn học. |

---

## 08 — Ghi chú

- Bản trình bày HTML trực quan hoàn chỉnh của Metrics Pack này: xem file [`metrics-pack-standalone.html`](file:///d:/Track1_Day23_2A202601587_LeHaHaiVan/metrics-pack-standalone.html).
- Nhật ký khai báo việc sử dụng và tinh chỉnh AI: xem file [`ai-support-log.md`](file:///d:/Track1_Day23_2A202601587_LeHaHaiVan/ai-support-log.md).

