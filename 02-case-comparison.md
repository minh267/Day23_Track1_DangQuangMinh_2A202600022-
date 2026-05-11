# 02. Case Comparison - Bài học cho Product ROI Dashboard BUDDY

## Nguồn tài liệu sử dụng

| Nguồn | Link | Thông tin dùng trong bài |
|---|---|---|
| OpenAI - Morgan Stanley customer story | https://openai.com/customer-stories/morgan-stanley/ | Hơn 98% advisor teams dùng AI Assistant; document access tăng từ 20% lên 80%; eval framework; mở rộng knowledge base lên khoảng 100.000 tài liệu. |
| OpenAI - Klarna customer story | https://openai.com/index/klarna/ | AI assistant xử lý 2,3 triệu cuộc hội thoại trong tháng đầu, khoảng 2/3 customer service chats, giảm thời gian xử lý từ 11 phút xuống dưới 2 phút, giảm 25% repeat inquiries, ước tính cải thiện lợi nhuận 40 triệu USD năm 2024. |
| PR Newswire - Klarna AI assistant announcement | https://www.prnewswire.com/news-releases/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month-302072740.html | Nguồn thông cáo gốc của Klarna xác nhận các chỉ số volume, CSAT, repeat inquiry, resolution time và profit improvement. |
| Reuters - Klarna shifts AI focus | https://www.reuters.com/business/swedens-klarna-shifts-ai-focus-cost-cuts-growth-2025-09-10/ | Bối cảnh cảnh báo: doanh nghiệp cần cân bằng cost-cutting bằng AI với tăng trưởng, chất lượng dịch vụ và vai trò con người. |

## B. Case Comparison - cá nhân

| Trường | Case thành công / tín hiệu tốt | Case cảnh báo / cần thận trọng |
|---|---|---|
| Case | **Morgan Stanley AI @ Morgan Stanley Assistant**. Công cụ GPT-4 nội bộ cho financial advisors, tập trung vào truy xuất tri thức đáng tin cậy trong môi trường tài chính có yêu cầu compliance cao. | **Klarna AI customer service assistant**. AI assistant tự động xử lý customer service ở quy mô lớn, tạo tín hiệu năng suất rất mạnh nhưng cũng là case cần thận trọng nếu doanh nghiệp chỉ nhìn cost saving và volume. |
| Workflow có AI | Advisor đặt câu hỏi, AI truy xuất tài liệu nội bộ, tổng hợp câu trả lời, advisor kiểm tra và dùng trong tư vấn khách hàng. Workflow mở rộng gồm tóm tắt meeting, draft email/follow-up. | Khách hàng hỏi về thanh toán, hoàn tiền, trả hàng, vấn đề tài khoản; AI trả lời hoặc xử lý case đơn giản; case phức tạp cần được chuyển sang con người. |
| Người dùng chính | Financial advisors và advisor teams. | Khách hàng Klarna và đội customer support. |
| Metric chính | Hơn 98% advisor teams sử dụng AI Assistant; document access tăng từ 20% lên 80%; hệ thống trả lời trên kho khoảng 100.000 tài liệu; có eval framework chấm accuracy/coherence. | 2,3 triệu cuộc hội thoại trong tháng đầu; khoảng 2/3 customer service chats; tương đương công việc của 700 nhân sự full-time; resolution time giảm từ 11 phút xuống dưới 2 phút; repeat inquiries giảm 25%; ước tính cải thiện lợi nhuận 40 triệu USD năm 2024. |
| Metric đó chứng minh được gì? | Chứng minh adoption thật trong workflow chuyên môn, vì advisor teams dùng công cụ để giải quyết pain point cụ thể. Document access tăng cho thấy AI làm giảm ma sát tìm kiếm tri thức. Eval framework cho thấy đội triển khai coi quality/trust là điều kiện để scale. | Chứng minh AI có thể tạo productivity và cost impact rất lớn ở workflow lặp lại. Resolution time và repeat inquiry là metric tốt hơn chỉ đo số chat, vì chúng bắt đầu chạm vào chất lượng xử lý. |
| Metric đó chưa chứng minh được gì? | Chưa trực tiếp chứng minh tác động cuối cùng lên doanh thu, retention khách hàng, chất lượng tư vấn dài hạn, hoặc giảm rủi ro compliance. Adoption cao vẫn cần đi kèm audit và outcome metric. | Volume xử lý và tốc độ nhanh chưa đủ chứng minh trải nghiệm bền vững. Nếu không tách case đơn giản/phức tạp, không đo complaint, escalation success, customer trust và human handoff quality, dashboard có thể che rủi ro giảm chất lượng dịch vụ. |
| Thiếu metric nào? | Nên bổ sung: accepted answer rate, override rate, factual/compliance error rate, advisor time saved per task, client satisfaction sau meeting, số incident phải review. | Nên bổ sung: CSAT theo độ phức tạp case, complaint rate, failed escalation rate, repeat inquiry trong 7 ngày, quality audit sample, tỷ lệ khách yêu cầu gặp người thật. |
| Bài học áp dụng vào BUDDY | BUDDY cần eval trước khi scale: chấm correction accuracy, CEFR appropriateness, harmful content, PII leakage và chất lượng gợi ý từ vựng. Adoption phải gắn với learning workflow thật như speaking practice, scenario completion và personalized feedback. | BUDDY không được chỉ khoe số lượt chat/voice minutes/XP. Nếu AI sửa sai sai, người học có thể học lệch. Dashboard phải đo trust, correction acceptance, learner improvement và guardrail incident, đồng thời có human/sample review cho các lỗi nghiêm trọng. |

## Câu chốt

Case thành công dạy tôi rằng: **AI được dùng bền vững khi nó nằm trong workflow thật, có người dùng cụ thể, và có cơ chế đánh giá chất lượng đủ nghiêm túc trước khi scale**.

Case cảnh báo dạy tôi rằng: **metric về volume, tốc độ và cost saving có thể rất ấn tượng nhưng vẫn chưa đủ nếu không đo chất lượng, niềm tin, escalation và outcome cuối cùng**.

Vì vậy dashboard BUDDY phải:

1. Đo đủ từ activation đến learning value, không chỉ đo số tin nhắn.
2. Tách metric theo workflow: free chat, scenario practice, voice chat, feedback/gamification.
3. Có baseline, target, data source và owner rõ ràng cho từng metric.
4. Có red-team risk và fix, đặc biệt cho correction accuracy, learner trust, PII, jailbreak và voice STT/TTS error.
5. Dùng decision logic: continue / pivot / kill dựa trên learning outcome và safety, không chỉ dựa trên usage.
