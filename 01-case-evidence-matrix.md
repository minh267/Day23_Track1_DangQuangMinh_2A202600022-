# 01. Case Evidence Matrix - Morgan Stanley AI @ Morgan Stanley Assistant

## A. Case Evidence Matrix - cá nhân

| Trường | Trả lời |
|---|---|
| Case | **Morgan Stanley AI @ Morgan Stanley Assistant** - chatbot nội bộ dùng GPT-4 để giúp financial advisors truy xuất tri thức, tài liệu nghiên cứu và quy trình nội bộ. Nguồn chính: [OpenAI customer story: Morgan Stanley](https://openai.com/customer-stories/morgan-stanley/). |
| AI được dùng trong workflow nào? | Workflow truy xuất tri thức cho cố vấn tài chính: advisor đặt câu hỏi về tài liệu nội bộ, chính sách, nghiên cứu thị trường hoặc nội dung cần chuẩn bị cho khách hàng; AI tìm kiếm trong kho tri thức, tổng hợp câu trả lời, sau đó advisor dùng thông tin đó trong tư vấn khách hàng. Morgan Stanley cũng mở rộng sang workflow tóm tắt meeting với AI @ Morgan Stanley Debrief. |
| Người dùng chính là ai? | Financial advisors và advisor teams trong Morgan Stanley Wealth Management. Người hưởng lợi gián tiếp là khách hàng vì advisor có thể phản hồi nhanh hơn và có nhiều thời gian hơn cho quan hệ khách hàng. |
| Họ đo metric gì? | OpenAI công bố một số metric chính: hơn 98% advisor teams sử dụng AI Assistant; mức truy cập tài liệu tăng từ 20% lên 80%; hệ thống mở rộng từ khả năng trả lời khoảng 7.000 câu hỏi lên truy xuất trên corpus khoảng 100.000 tài liệu; advisor tiết kiệm thời gian tìm kiếm và có nhiều thời gian hơn cho quan hệ khách hàng. |
| Metric đó thuộc layer nào? | Activation/Engagement: 98% advisor teams dùng công cụ. Productivity: giảm thời gian tìm tài liệu. Quality/Trust: dùng eval framework, advisor và prompt engineers chấm accuracy/coherence. Value: tăng khả năng phục vụ khách hàng và mở ra use case mới. |
| Metric đó chứng minh được gì? | Chứng minh adoption thật vì người dùng chuyên môn cao tự đưa AI vào workflow hằng ngày, không chỉ mở tool cho có. Việc document access tăng từ 20% lên 80% cho thấy AI giải quyết pain point thật: giảm ma sát khi tìm tri thức. Evals trước deployment chứng minh Morgan Stanley không chỉ đo usage mà còn kiểm tra độ tin cậy của output. |
| Metric đó chưa chứng minh được gì? | Chưa trực tiếp chứng minh tác động cuối cùng lên doanh thu, retention khách hàng, chất lượng tư vấn dài hạn hoặc mức giảm lỗi compliance. 98% adoption có thể rất mạnh, nhưng vẫn cần đi kèm quality audit, override rate, incident rate và business outcome để tránh rơi vào "measurement trap". |
| Thiếu metric nào? | Nên có thêm: tỷ lệ câu trả lời được advisor chấp nhận; tỷ lệ advisor phải sửa/override; thời gian tiết kiệm mỗi task; số lỗi factual/compliance trên mẫu QA; NPS/CSAT của advisor; tác động lên client meeting quality hoặc retention. |
| Rủi ro lớn nhất | Trong ngành tài chính, AI trả lời nhanh nhưng sai hoặc thiếu bối cảnh có thể tạo rủi ro compliance. Nếu dashboard chỉ nhìn adoption cao, đội vận hành có thể scale quá nhanh trước khi trust và quality đủ chắc. |
| Bài học cho dashboard BUDDY | Dashboard của BUDDY không được chỉ đo số user chat với AI. Cần đo đủ activation, engagement, learning productivity, correction quality, learner trust và learning outcome. Trước khi scale voice chat/Zalo, cần có eval set, human review sample, guardrail incident tracking và metric học tập thật như improvement trong speaking/writing. |

## Câu chốt

Case Morgan Stanley dạy tôi rằng AI adoption điểm cao cần ba điều đi cùng nhau: **workflow cụ thể**, **người dùng thật quay lại dùng**, và **cơ chế đánh giá chất lượng trước khi scale**. Vì vậy dashboard cho BUDDY phải chứng minh người học tiến bộ và tin phản hồi của AI, không chỉ chứng minh họ đã gửi nhiều tin nhắn.
