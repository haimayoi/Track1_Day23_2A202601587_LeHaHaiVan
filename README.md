# Track1_Day23_2A202601587_LeHaHaiVan

**Họ và tên:** Lê Hà Hải Vân  
**MHV:** 2A202601587  
**Dự án chọn làm:** Vlearn AI Tutor — trợ lý học tập dùng AI, use case phân tích sâu là **hỏi đáp / giải bài tập**

**Link Metrics Pack:**
- [Bản trình bày HTML Trực quan (`metrics-pack-standalone.html`)](file:///d:/Track1_Day23_2A202601587_LeHaHaiVan/metrics-pack-standalone.html)
- [Bản Markdown dự phòng (`metrics-pack.md`)](file:///d:/Track1_Day23_2A202601587_LeHaHaiVan/metrics-pack.md)


## Điều tôi mang về áp dụng cho dự án thật

1. **Xác định Core Action chuẩn xác kèm Completion Rule chặt chẽ:** Core action không phải là thao tác bề nổi ("mở app", "gửi câu hỏi"), mà phải là `query_resolved` — câu trả lời đạt chất lượng theo rubric (in-scope + citation hợp lệ) và được học viên chấp nhận (không follow-up phủ định/sửa trong time window hoặc chủ động bấm "hữu ích").
2. **Lựa chọn Cadence đo lường chuẩn khớp bản chất nhu cầu:** Học viên tự học có nhu cầu mang tính *event-response*, bùng nổ theo cụm quanh deadline bài tập và mùa thi (assignment/exam-driven), không phải thói quen mở app hằng ngày. Vì vậy, sử dụng **WAU (Weekly Active Users)** làm nhịp đo chính cấp user thay vì chạy theo chỉ số ảo DAU.
3. **Thiết kế Metric System toàn diện có Counter-metric chống Game chỉ số:** Đặt North Star Metric là *Số lượt hỏi–đáp đạt chất lượng (resolved-quality query) / user hoạt động / tuần*. Theo dõi các Leading Indicators (*Scope classification accuracy*, *Citation coverage rate*, *Time-to-first-resolved-answer*) và chặn lệch hướng bằng Counter-metrics (*Silent wrong-accept rate* qua audit định kỳ và *Cost per resolved query*).
4. **Xây dựng Product Loop tích lũy giá trị (Saved State):** Tận dụng lịch sử hỏi-đáp lưu theo từng bài học (lesson) làm phần đầu tư giữ chân người dùng. Càng sử dụng ở các lượt hỏi trước, dữ liệu truy xuất (retrieval grounding) ở các lượt sau càng chính xác, giúp resolve nhanh hơn và giảm bớt số lần học viên phải hỏi lại.
5. **Chuẩn hóa Tracking Event & Tiêu chí nghiệm thu (Acceptance Criteria):** Thiết kế 8 event chuẩn dạng `object_action` với quy tắc nghiệm thu khắt khe: chống trùng lặp event `query_resolved` khi reload/reopen thread, chỉ ghi `answer_generated` khi stream xong hoàn toàn, và luôn log tường minh `has_citation=false` để đảm bảo mẫu số tính tỷ lệ citation coverage luôn đúng.


## Cấu trúc repo

```
Track1_Day23_2A202601587_LeHaHaiVan/
├── README.md                      # tệp này (tổng quan dự án & bài học áp dụng)
├── metrics-pack-standalone.html    # bản trình bày HTML trực quan & hoàn chỉnh
├── metrics-pack.md                 # bản Markdown đầy đủ 8 mục (00–07)
└── ai-support-log.md               # khai báo chi tiết sử dụng và tinh chỉnh AI
```

Bản chính để coach chấm là **Metrics Pack** trình bày dạng HTML (`metrics-pack-standalone.html`). `metrics-pack.md` là bản dự phòng/nộp kèm.

