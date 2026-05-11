# 03. Product ROI Dashboard - BUDDY: Your English Companion

**Hình thức:** cá nhân  
**Product:** BUDDY - Your English Companion  
**Mục tiêu dashboard:** chứng minh BUDDY có giúp người học tiếng Anh tiến bộ thật, học đều hơn và tin phản hồi của AI hay không; không chỉ chứng minh người dùng mở app hoặc chat nhiều.

## Part A - Adoption Context

### A.1 Thách thức áp dụng AI

| Trường | Trả lời |
|---|---|
| Thách thức áp dụng AI | Người học tiếng Anh thường thiếu môi trường luyện tập hằng ngày, ngại nói sai, không có phản hồi tức thì và dễ bỏ cuộc sau vài ngày. BUDDY dùng AI để tạo bạn đồng hành luyện tiếng Anh, nhưng adoption chỉ thành công nếu người học quay lại luyện đều, tin phản hồi và thật sự cải thiện kỹ năng. |
| Tình huống xuất phát từ ai / ở đâu? | Sinh viên và người đi làm ở Việt Nam muốn luyện giao tiếp tiếng Anh trong bối cảnh thực tế như phỏng vấn, du lịch, học tập, công việc, nhưng không luôn có giáo viên hoặc partner để luyện. |
| Dấu hiệu bị kẹt | Người dùng có thể thử free chat vài lần nhưng không duy trì streak; voice chat có thể gây ngại nếu STT sai; correction quá dài hoặc quá khó khiến người học không áp dụng; gamification tạo điểm XP nhưng không đảm bảo tiến bộ. |
| Vì sao đáng giải quyết? | Nếu giải quyết tốt, BUDDY có thể biến việc học tiếng Anh thành một thói quen cá nhân hóa, có phản hồi tức thì, đo được tiến bộ và mở rộng qua app web lẫn Zalo. |

### A.2 Sản phẩm / công cụ AI

| Trường | Trả lời |
|---|---|
| Tên sản phẩm / công cụ AI | BUDDY - Your English Companion |
| Người dùng chính | Người học tiếng Anh trình độ A1-B2, ưu tiên sinh viên và người đi làm cần luyện giao tiếp thực tế. |
| Bối cảnh sử dụng | Luyện chat tự do, nhập vai theo tình huống, voice chat thời gian thực, nhận sửa lỗi và gợi ý từ vựng, theo dõi XP/level/streak, trò chuyện qua web app hoặc Zalo OA. |
| Mục tiêu học tập / vận hành | Tăng số buổi luyện tập có chất lượng mỗi tuần; cải thiện speaking/writing fluency và grammar accuracy; giúp người học tự tin hơn khi dùng tiếng Anh trong tình huống thật. |
| Không nằm trong phạm vi | Không thay thế giáo viên tiếng Anh trong đánh giá chính thức; không cấp chứng chỉ CEFR; không tư vấn y tế/pháp lý/tài chính; không cho phép lưu hoặc xử lý PII không cần thiết. |

### A.3 4 quy trình chính

| # | Tên quy trình | Vai trò AI | Điểm người kiểm tra | Khi AI sai thì xử lý thế nào? |
|---|---|---|---|---|
| 1 | Free Chat + instant correction | Trò chuyện tự nhiên, sửa lỗi grammar, đề xuất vocabulary, đưa ví dụ phù hợp trình độ. | Người học có nút accept/ignore correction; đội học thuật review mẫu ngẫu nhiên các correction bị dislike hoặc bị report. | Gắn nhãn lỗi, lưu vào QA sample, cập nhật prompt/rubric; nếu lỗi nghiêm trọng thì tắt mẫu phản hồi đó và yêu cầu regenerate. |
| 2 | Scenario-Based Practice | Nhập vai 18+ tình huống A1-B2, theo dõi mục tiêu hoàn thành, gợi ý câu trả lời tiếp theo. | Người học xác nhận mục tiêu đã đạt; đội học thuật review scenario có completion thấp hoặc drop-off cao. | Điều chỉnh độ khó, thêm hint tiếng Việt, sửa rubric hoàn thành; scenario rủi ro cao được chuyển sang chế độ guided. |
| 3 | Real-Time Voice Chat | STT chuyển giọng nói thành text, LLM phản hồi, TTS đọc lại; AI chấm fluency sơ bộ và phát hiện lỗi phát âm/dùng từ. | Người học xem transcript và sửa nếu STT nhận sai; đội vận hành kiểm tra sample voice logs đã ẩn danh. | Nếu STT confidence thấp thì không chấm lỗi phát âm, yêu cầu nói lại; lỗi TTS/STT được log theo thiết bị và accent để cải thiện pipeline. |
| 4 | Personalized Feedback + Gamification | Tóm tắt tiến bộ, ghi nhớ sở thích, đề xuất bài luyện tiếp theo, tính XP/level/Buddy happiness. | Người học có thể xoá memory, chỉnh goal; product owner review khi XP tăng nhưng learning outcome không tăng. | Nếu reward gây học lệch, giảm trọng số XP theo số lượng và tăng trọng số theo quality/completion; memory nhạy cảm bị xóa hoặc không lưu. |

### A.4 Chẩn đoán ADKAR

| Stage | Câu hỏi | Nhận định |
|---|---|---|
| Awareness | Người dùng có biết BUDDY giúp gì không? | Có thể biết BUDDY là chatbot học tiếng Anh, nhưng chưa chắc hiểu workflow nào giúp mình tiến bộ. |
| Desire | Người dùng có muốn dùng không? | Có mong muốn luyện tiếng Anh, nhưng dễ ngại nói sai và bỏ cuộc nếu phản hồi làm họ thấy bị chấm điểm quá nặng. |
| Knowledge | Người dùng có biết dùng đúng không? | Cần hướng dẫn rõ cách chọn scenario, dùng correction và luyện lại câu đã sửa. |
| Ability | Người dùng có đủ access, thời gian, kỹ năng không? | Web/Zalo giúp dễ tiếp cận, nhưng voice chat phụ thuộc môi trường, mic và chất lượng STT. |
| Reinforcement | Có cơ chế khiến họ quay lại không? | Có XP/level/Buddy happiness, nhưng cần chứng minh reinforcement này tạo học đều và tiến bộ thật. |

**Barrier chính:** Reinforcement. Người dùng có thể thử BUDDY vì tò mò, nhưng nếu dashboard không chứng minh họ quay lại luyện đều và thấy tiến bộ, adoption sẽ dừng ở usage ngắn hạn.

### A.5 3 tactic tăng adoption

| Tactic | Nhắm vào barrier nào? | Áp dụng cho quy trình nào? | Người phụ trách | Khi nào hoàn thành? |
|---|---|---|---|---|
| Weekly learning loop: mục tiêu tuần, 3 nhiệm vụ nhỏ, recap tiến bộ | Reinforcement | Free Chat, Scenario, Feedback | Product Owner | Sau 2 tuần pilot |
| Correction card ngắn gọn: 1 lỗi chính, 1 câu improved, 1 ví dụ dùng lại ngay | Knowledge + Desire | Free Chat, Voice Chat | Learning Designer | Sau 1 tuần pilot |
| Safety + trust panel: report correction, delete memory, xem lý do bị guardrail | Trust + Ability | Tất cả workflow | Backend/AI Safety Owner | Trước khi public beta |

## Part B - ROI Dashboard

**Ghi chú baseline:** Vì BUDDY đang ở giai đoạn sản phẩm/pilot, các mốc hiện tại dưới đây là baseline giả định cho 100 người dùng pilot trong 2 tuần đầu. Khi có dữ liệu thật từ PostgreSQL, Langfuse, Firebase Auth và survey, cần thay bằng số thực.

### B.1 Chỉ số toàn sản phẩm

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Activation | % user hoàn thành first meaningful learning session: ít nhất 8 lượt trao đổi hoặc 1 scenario hoàn tất | 45% | 70% | Firebase Auth + event `learning_session_completed` | Product Owner | "Hoàn thành session" có thể chỉ là chat chơi, không học thật. | Định nghĩa lại session phải có correction/goal/scenario outcome, không chỉ số message. |
| Retention / Value | WAU quay lại học ít nhất 3 ngày/tuần | 22% | 45% | PostgreSQL user_activity + streak table | Product Analyst | Streak có thể khuyến khích mở app cho có. | Chỉ tính ngày học hợp lệ khi có task hoàn thành hoặc correction được xem. |
| Trust / Quality | % phản hồi/correction được người học accept hoặc đánh giá hữu ích | 60% | 80% | Feedback buttons + correction card logs | Learning Designer | User accept không có nghĩa correction đúng. | Thêm QA sample 50 correction/tuần do người review, đo accuracy riêng. |

### B.2 Chỉ số theo từng quy trình

#### Quy trình 1 - Free Chat + Instant Correction

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Activation | % new users gửi ít nhất 10 câu tiếng Anh trong free chat đầu tiên | 38% | 65% | Chat message table | Product Owner | Có thể spam câu ngắn để đạt metric. | Chỉ tính câu có tối thiểu 5 từ hoặc có intent học tập rõ. |
| Engagement | Median số free-chat sessions/user/tuần | 1.4 | 3.0 | Session logs | Product Analyst | Nhiều session chưa chắc chất lượng. | Ghép với correction viewed rate và session length hợp lý. |
| Productivity | Thời gian nhận correction sau khi gửi câu | 6 giây | <3 giây | Langfuse trace + backend latency | Backend Lead | Nhanh nhưng sai thì gây hại. | Luôn đặt cạnh correction accuracy và user helpfulness. |
| Quality | Correction accuracy trên mẫu review | 72% | 90% | Weekly QA rubric, 50 mẫu/tuần | Learning Designer | QA sample có thể thiên lệch. | Sample theo level A1-B2 và theo loại lỗi grammar/vocab/naturalness. |
| Trust | % correction bị ignore/dislike | 28% | <15% | Correction card feedback | Product Owner | User có thể không đủ trình độ để biết correction sai. | Với correction bị dislike, đưa vào human review để phân loại. |
| Value | % user dùng lại improved sentence trong cùng session hoặc session sau | 18% | 40% | Text similarity on chat logs | AI Engineer | Similarity có thể bắt nhầm câu giống nhau. | Chỉ tính nếu câu improved có cùng intent và được dùng trong ngữ cảnh mới. |

#### Quy trình 2 - Scenario-Based Practice

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Activation | % user chọn đúng level và bắt đầu 1 scenario | 50% | 75% | Scenario start event | Product Owner | Chọn scenario chưa chắc hoàn thành. | Dashboard tách start rate và completion rate. |
| Engagement | % user hoàn thành ít nhất 2 scenario/tuần | 20% | 45% | Scenario progress table | Product Analyst | Hoàn thành dễ quá có thể không học được gì. | Tách theo CEFR level và độ khó. |
| Productivity | Thời gian trung bình để hoàn thành 1 scenario A2/B1 | 14 phút | 10 phút | Scenario timer | Learning Designer | Nhanh hơn có thể do bỏ qua mục tiêu. | Chỉ tính scenario đạt đủ goal checklist. |
| Quality | Scenario goal completion score theo rubric | 68/100 | 85/100 | LLM rubric + human audit sample | Learning Designer | LLM tự chấm có thể bias. | Human audit 20% scenario score mỗi tuần. |
| Trust | % user nói "scenario này hữu ích cho tình huống thật" | 55% | 80% | Post-scenario 1-question survey | Product Owner | Survey ít người trả lời. | Trigger survey ngắn ngay sau scenario và theo dõi response rate. |
| Value | Điểm pre/post mini-task tăng sau 4 scenario cùng chủ đề | +8% | +20% | Embedded quiz + speaking/writing task | Learning Designer | Mini-task có thể quá giống bài luyện. | Dùng câu hỏi transfer task khác ngữ cảnh. |

#### Quy trình 3 - Real-Time Voice Chat

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Activation | % user cấp quyền mic và hoàn thành 1 voice turn | 30% | 55% | Frontend mic permission + voice event | Frontend Lead | Mic permission có thể thấp vì lỗi UX/kỹ thuật, không phải thiếu nhu cầu. | Ghi rõ lý do fail: denied, device error, STT timeout. |
| Engagement | Median voice minutes/user/tuần | 4 phút | 12 phút | WebSocket session logs | Backend Lead | Voice minutes dài nhưng im lặng nhiều. | Chỉ tính active speaking time từ VAD/STT. |
| Productivity | Latency từ nói xong đến Buddy phản hồi bằng giọng nói | 4.5 giây | <2.5 giây | WebSocket trace + Langfuse | Backend Lead | Tối ưu latency có thể giảm chất lượng phản hồi. | Theo dõi song song response helpfulness và STT confidence. |
| Quality | STT word error rate trên mẫu ẩn danh | 18% | <10% | Faster-whisper logs + human transcript sample | AI Engineer | Accent Việt Nam có thể làm WER cao hơn nhóm khác. | Tách WER theo accent/noise/device và không chấm pronunciation khi confidence thấp. |
| Trust | % user sửa transcript trước khi tiếp tục | 25% | <12% | Transcript edit event | Product Analyst | Ít sửa có thể do user không để ý lỗi. | Thêm confirm transcript cho low-confidence turns. |
| Value | Self-rated speaking confidence sau 2 tuần | 2.8/5 | 3.8/5 | Weekly learner survey | Learning Designer | Tự đánh giá không đủ khách quan. | Ghép với speaking rubric sample và scenario completion. |

#### Quy trình 4 - Personalized Feedback + Gamification

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Activation | % user thiết lập learning goal trong onboarding | 42% | 70% | Onboarding table | Product Owner | Goal chọn đại, không cá nhân hóa thật. | Cho phép chỉnh goal sau tuần đầu và đo goal update rate. |
| Engagement | % user xem weekly feedback recap | 25% | 60% | Recap opened event | Product Analyst | Xem recap chưa chắc hành động. | Thêm metric next recommended task started. |
| Productivity | Thời gian tạo personalized recap sau session | 8 giây | <4 giây | Langfuse trace | Backend Lead | Recap nhanh nhưng chung chung. | Chấm recap specificity trên QA sample. |
| Quality | % recap có ít nhất 1 lỗi chính, 1 tiến bộ, 1 bài luyện tiếp theo cụ thể | 65% | 90% | Recap QA rubric | Learning Designer | Rubric format tốt nhưng advice có thể sai. | Human review các recap bị dislike/report. |
| Trust | % user dùng quyền xóa/sửa memory thành công | 100% | 100% | Memory settings audit log | AI Safety Owner | Có nút xóa nhưng dữ liệu vẫn còn trong log phụ. | Kiểm tra deletion path qua DB, vector/memory store và logs định kỳ. |
| Value | % user đạt weekly goal trong 2 tuần liên tiếp | 16% | 35% | Goal + activity tables | Product Owner | Goal quá dễ sẽ làm metric đẹp giả. | Chuẩn hóa goal theo CEFR và thời lượng học hợp lệ. |

### B.3 Guardrail và bảo mật

| Lớp đo | Chỉ số | Mốc hiện tại | Mục tiêu | Nguồn dữ liệu | Người phụ trách | Rủi ro từ phản biện | Sửa ở v2 |
|---|---|---:|---:|---|---|---|---|
| Safety | Tỷ lệ jailbreak/toxic/PII attempts được chặn đúng | 92% | >98% | Guardrail logs + eval set | AI Safety Owner | Chặn quá mạnh làm hỏng trải nghiệm học. | Tách false positive và false negative; review song song. |
| Privacy | Số PII fields không cần thiết bị lưu trong memory | Chưa audit | 0 | Memory DB audit | Backend Lead | Memory cá nhân hóa dễ lưu quá mức. | Memory whitelist: chỉ lưu sở thích học tập, không lưu PII nhạy cảm. |
| Reliability | Lỗi backend/AI trên 100 sessions | 7 | <2 | Error logs + Sentry/FastAPI logs | Backend Lead | Lỗi nhỏ có thể làm người học bỏ cuộc. | Alert nếu lỗi voice/chat vượt ngưỡng trong 24h. |

## Part C - Dashboard Mock

```text
┌──────────────────────────────┐ ┌──────────────────────────────┐
│ PRODUCT HEALTH               │ │ FREE CHAT QUALITY             │
│ Valid weekly learners: 22%    │ │ Correction accuracy: 72%      │
│ Target: 45%                   │ │ Target: 90%                   │
│ Status: Amber                 │ │ Status: Red                   │
│ If red: improve weekly loop   │ │ If red: QA + prompt revision  │
└──────────────────────────────┘ └──────────────────────────────┘

┌──────────────────────────────┐ ┌──────────────────────────────┐
│ SCENARIO PRACTICE             │ │ VOICE CHAT                    │
│ Completion: 20% do 2/week     │ │ Active voice: 4 min/week      │
│ Target: 45%                   │ │ Target: 12 min/week           │
│ Status: Amber                 │ │ Status: Amber                 │
│ If red: add hints + rebalance │ │ If red: fix STT/latency       │
└──────────────────────────────┘ └──────────────────────────────┘

┌──────────────────────────────┐ ┌──────────────────────────────┐
│ LEARNING VALUE                │ │ DECISION                      │
│ Pre/post mini-task: +8%       │ │ Continue with guardrails      │
│ Target: +20%                  │ │ Strongest metric: learning    │
│ Status: Red                   │ │ outcome + correction quality  │
│ If red: revise learning path  │ │ Before scale: eval + QA audit │
└──────────────────────────────┘ └──────────────────────────────┘
```

## Part D - Decision Memo

# Decision Memo - BUDDY: Your English Companion

1. Tôi khuyến nghị: **continue with guardrails**. BUDDY có scope rõ, workflow học tập thật và cơ hội adoption tốt, nhưng chưa nên scale rộng voice chat/Zalo nếu correction accuracy, STT quality và learning outcome chưa đạt target.

2. Metric mạnh nhất để bảo vệ quyết định là: **learning outcome + correction quality**, cụ thể là pre/post mini-task improvement và correction accuracy qua QA sample. Lý do: nếu người học chat nhiều nhưng correction sai hoặc không tiến bộ, sản phẩm chỉ tạo usage chứ không tạo giá trị học tập.

3. Metric hoặc giả định đã sửa sau red-team:
   - V1: Đo "số tin nhắn/user/tuần", "voice minutes" và "XP earned" như metric chính.
   - V2: Chuyển sang "valid learning sessions", "active speaking time", "correction accuracy", "scenario goal completion" và "pre/post mini-task improvement".
   - Vì sao tốt hơn: V2 buộc dashboard chứng minh chất lượng và tiến bộ, tránh việc người dùng spam chat hoặc cày XP mà không học thật.

4. Trước khi scale, tôi phải:
   1. Chạy eval offline với ít nhất 20 kịch bản trong thư mục `eval/`, bao gồm grammar correction, scenario completion, voice transcript và guardrail.
   2. Thiết lập human QA sample hằng tuần cho correction, recap và scenario scoring.
   3. Audit memory/PII deletion path để bảo đảm cá nhân hóa không đánh đổi quyền riêng tư.
   4. Tách dashboard theo CEFR level A1-B2 để tránh average metric che mất nhóm yếu hơn.

## Red-team và sửa v2

| # | V1 có vấn đề gì? | V2 sửa thành gì? | Vì sao sửa này tốt hơn? |
|---|---|---|---|
| 1 | Chỉ đo số message và session count. | Đo valid learning session có correction/goal/scenario outcome. | Loại bỏ usage ảo, tập trung vào hành vi học thật. |
| 2 | Voice minutes được xem là value metric. | Chỉ tính active speaking time, STT confidence và speaking confidence. | Voice dài chưa chắc tốt; cần biết người học thật sự nói và hệ thống nghe đúng. |
| 3 | XP/level được xem là thành công. | XP chỉ là supporting metric; metric chính là weekly goal achieved và pre/post improvement. | Gamification phải phục vụ learning outcome, không thay thế learning outcome. |
| 4 | Trust chỉ đo survey chung. | Thêm correction accept/dislike, transcript edit rate, memory delete success và QA accuracy. | Trust được đo bằng hành vi và kiểm định, không chỉ cảm nhận. |

## Checklist tự kiểm tra

- [x] Có 1 sản phẩm cụ thể: BUDDY - Your English Companion.
- [x] Có 4 workflow chính.
- [x] Mỗi workflow có vai trò AI, human review và failure path.
- [x] Có barrier ADKAR chính: Reinforcement.
- [x] Metric có baseline, target, data source và owner.
- [x] Không chỉ đo login, DAU/MAU hoặc prompt count.
- [x] Có metric productivity, quality, trust và value.
- [x] Có red-team risk và sửa ở v2.
- [x] Có decision logic continue / pivot / kill.
