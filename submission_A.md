# Day 17 Submission — Version A (End-of-session draft)
**Student:** Nguyễn Đức Mạnh
**Date:** 24/04/2026
**Product idea:** HackFlow — AI-powered mentor-mentee matching platform cho hackathon/event mentoring, dùng composite scoring (structured + preferences + narrative embedding) + Gale-Shapley để phân bổ ổn định theo capacity.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Organizer của hackathon/event mentoring sẽ tin tưởng kết quả matching do AI sinh ra đủ để publish cho mentor/mentee mà không cần đảo ngược thủ công toàn bộ.

**In-Scope** (3 tính năng):
- [ ] **3-tier composite scoring (V2)** — test giả định: scoring tổng hợp structured + preferences + narrative tốt hơn cosine đơn thuần
- [ ] **Stable matching với Gale-Shapley + capacity** — test giả định: phân bổ ổn định quan trọng hơn maximizing tổng điểm
- [ ] **Organizer cockpit** (Members / Matching / Policy / Insights) — test giả định: organizer cần 1 dashboard duy nhất để approve mentee, run matching, điều chỉnh policy

**Out-of-Scope:**
- LLM reranker và counterfactual explanation — lý do bỏ: cần V2 baseline ổn định trước khi thêm AI layer
- Real-time chat / video session trong app — lý do bỏ: dùng tools bên ngoài (Zoom, Slack), không phải core value
- Mobile app — lý do bỏ: organizer làm việc trên desktop là chủ yếu
- CV parsing nâng cao (table extraction, multi-page) — lý do bỏ: rule-based fallback đủ cho MVP

**Non-Goals:**
- Không làm general-purpose recruitment platform (job matching) — focus mentoring
- Không tự ý publish match cho mentor/mentee mà không có organizer approve

---

## 2. PRD Skeleton

### Problem Statement
> Organizer của hackathon và mentoring program đang mất 6-15 giờ thủ công để ghép cặp mentor-mentee dựa trên CV và form đăng ký, kết quả thường thiếu nhất quán và không scale được khi số người tham gia >50, dẫn đến trải nghiệm mentee kém và mentor bỏ cuộc giữa chừng.

### Target User
> Hackathon organizer và program manager của các bootcamp / mentoring program có 30-200 mentee mỗi cohort, không có team data science chuyên trách, cần ra match trong 24-48h sau deadline đăng ký.

### User Stories

**Story 1:**
> As a hackathon organizer, I want to run AI matching on approved mentees and joined mentors with one click, so that I can publish kết quả match trong vòng 1 giờ thay vì 1 ngày.

**Story 2:**
> As a hackathon organizer, I want to see why a mentor was matched với một mentee cụ thể, so that I can defend quyết định khi mentor/mentee phản hồi không hài lòng.

### AI-Specific

**Model Selection:**
- Model: paraphrase-multilingual-MiniLM-L12-v2 (384-dim) cho narrative embedding + custom composite scorer
- Lý do chọn: multilingual (profile có cả Việt và Anh), kích thước nhỏ chạy local được, không phụ thuộc API ngoài
- Trade-offs chấp nhận: accuracy embedding thấp hơn large model
- Trade-offs không chấp nhận: gửi profile lên API ngoài (privacy)

**Data Requirements:**
- Nguồn: Profile mentor/mentee từ HackFlow database (Supabase), CV upload từ user
- Owner: User tự own profile, organizer own event-level data
- Update frequency: On-demand (mỗi lần user edit profile)

**Fallback UX:**
- Chiến lược: Human-in-the-loop
- Trigger: Khi composite score < 0.3 (threshold V2)
- Hành động: Filter ra khỏi candidate list, không match
- User options: Organizer có thể manual override

### Success Metrics
- Primary metric: Tỷ lệ match được organizer approve mà không sửa
- Ngưỡng thành công: > 80%
- Timeframe: 4 tuần sau launch

### Dependencies & Constraints
- Supabase (auth + database)
- Gemini API cho CV parsing
- Hosting cho frontend Next.js + backend FastAPI
- Timeline: 4 tuần đến demo competition

---

## 3. Hypothesis Table

### Hypothesis 1 (cho 3-tier composite scoring V2)
> "Chúng tôi tin rằng 3-tier composite scoring (structured + preferences + narrative) sẽ giúp organizer của hackathon mentoring đạt được matching quality cao hơn cosine baseline. Chúng tôi sẽ biết mình đúng khi thấy avg composite score đạt > 0.65 trên 90% pairs trong vòng 2 tuần test."

Riskiest assumption: Synthetic data dùng để test có representative cho data thật
Cách test cheapest: Run matching trên 3 cohort synthetic 50x50, so sánh với cosine baseline

### Hypothesis 2 (cho Stable Matching Gale-Shapley)
> "Chúng tôi tin rằng Gale-Shapley với capacity sẽ giúp giảm số lần organizer phải override match. Chúng tôi sẽ biết mình đúng khi thấy override rate < 20% trong 4 tuần đầu."

Riskiest assumption: Organizer sẽ thực sự log lý do khi override (để ta đo được)
Cách test cheapest: Soft launch 1 cohort thật, track override action

---

## 4. PMF Scorecard

**Aha Moment:**
> Organizer click "Run match" lần đầu, thấy kết quả 50+ pairs với score breakdown, và publish luôn không sửa.

**Actionable Metric:**
> % organizer publish match mà không edit thủ công sau lần run đầu tiên (measured per cohort)

**PMF Method:**
> Sean Ellis Test cho organizer đã dùng > 1 cohort
> Ngưỡng thành công: > 40% "Very disappointed" nếu không còn HackFlow

**Vanity Metrics tôi sẽ không dùng:**
- Số lượt sign-up organizer
- Số match generated
- Page views dashboard

---

## 5. AI Critique Log

*Bản A chưa qua AI critique. Sẽ thực hiện cho bản B.*

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> Fallback UX. Hiện tại chỉ ghi "Human-in-the-loop" nhưng chưa cụ thể cho từng failure mode (CV parsing fail, embedding cho profile rỗng, mentor capacity overflow).

Open questions bạn muốn giải đáp tiếp:
1. Synthetic data có đủ cho hypothesis test, hay phải có data thật từ 1 cohort pilot?
2. Aha Moment "publish luôn không sửa" có phải quá khắt khe? Có thể organizer luôn muốn sửa vài match dù matching tốt?
