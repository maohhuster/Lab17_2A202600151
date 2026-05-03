# Day 17 Submission — Version B (Final)
**Student:** Nguyễn Đức Mạnh
**Date:** 24/04/2026
**Product idea:** HackFlow — AI matching cockpit cho hackathon/mentoring organizer, biến 6-15 giờ ghép cặp thủ công thành workflow 1 giờ với matching giải thích được và policy điều chỉnh bằng tiếng Việt.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Organizer của hackathon/mentoring sẵn sàng publish kết quả match do AI sinh ra cho mentor/mentee — với điều kiện mỗi pair có **lý do giải thích được** mà organizer có thể defend khi bị challenge, chứ không chỉ là điểm số.

*(Đã refine sau AI critique: assumption gốc bị phản biện "tin tưởng" quá mơ hồ — không test được. Reframe quanh "giải thích được" → falsifiable: nếu organizer publish 0% match khi không có explanation, assumption sai.)*

**In-Scope** (cắt từ 3 xuống 2 sau AI critique):
- [ ] **3-tier composite scoring V2 + Gale-Shapley capacity-aware matching** — test giả định: matching ổn định với composite score đủ làm nền cho organizer review. Map đến Need Day 16: "Cần kết quả nhanh, defensible khi mentor/mentee chất vấn."
- [ ] **Organizer cockpit với 4 tab (Members / Matching / Policy / Insights)** — test giả định: organizer cần một surface duy nhất để approve mentee, run matching, điều chỉnh weights bằng tiếng Việt, đọc cohort insights. Map đến Need: "Không có team data science, cần tool tự làm."

*(AI critique chỉ ra: "Stable matching" và "Composite scoring" về bản chất là 1 system component không tách được khi MVP — gộp lại thành 1 In-Scope. Nếu cắt riêng → vô nghĩa.)*

**Out-of-Scope:**
- LLM Reranker (Phương án C đã thảo luận) — lý do bỏ: cần V2 baseline ổn định và đo được trước khi thêm reranking layer; rủi ro confound nếu test cùng lúc
- Counterfactual Explainer (Phương án B) — lý do bỏ: cùng lý do trên; tuy nhiên sẽ là next iteration ngay sau MVP
- Real-time chat / video session trong app — lý do bỏ: organizer dùng Zoom/Slack ngoài, không phải core value của HackFlow
- Mobile app — lý do bỏ: organizer làm việc trên desktop là chủ yếu; mentor/mentee dùng web responsive đủ
- Advanced CV parsing (table, multi-page, scanned PDF) — lý do bỏ: rule-based fallback cover được 80% case
- Multi-tenant organization với RBAC phức tạp — lý do bỏ: chưa cần khi 1 organizer = 1 account

**Non-Goals:**
- Không làm general-purpose recruitment/job matching platform — focus mentoring là moat
- Không tự ý publish match cho mentor/mentee mà không qua organizer approve — đây là red line về trust
- Không lưu/train trên data mentor-mentee để improve global model nếu organizer không opt-in — privacy first

*(Non-Goal thứ 3 mới được thêm sau AI critique: critique chỉ ra rằng "AI sản phẩm" thường có scope creep về data harvesting để improve model. Đây là red line đáng có cho positioning trust-first.)*

---

## 2. PRD Skeleton

### Problem Statement
> Hackathon organizer và program manager của bootcamp/mentoring có cohort 30-200 người đang mất 6-15 giờ thủ công mỗi cohort để ghép cặp mentor-mentee bằng đọc CV + form, kết quả thiếu nhất quán giữa các organizer và không scale được. Hậu quả vận hành: trễ kickoff session 1-3 ngày, mentor drop-out trung bình 15-20% sau session 1 vì mismatch, organizer mất uy tín với cộng đồng mentor.

### Target User
> **Primary:** Hackathon organizer / program coordinator của các initiative như Open Cloud Builders Lab, Data for Impact Lab, sinh viên/early-career professional làm volunteer organizer cho cộng đồng tech VN, không có team data science, có 1-3 cohort/năm với 30-200 mentee mỗi cohort.
>
> **Secondary (sẽ phục vụ qua organizer):** Mentor (3-15 năm kinh nghiệm, ưu tiên product/AI/cloud), Mentee (sinh viên năm 3-4 hoặc early-career muốn pivot).

*(Refine: Bản A target user mơ hồ "có 30-200 mentee", thiếu primary vs secondary. AI critique chỉ ra organizer là người trả tiền/quyết định, mentor-mentee là user gián tiếp.)*

### User Stories

**Story 1:**
> As a hackathon organizer with 80 mentees and 35 mentors, I want to run matching after deadline approval và nhận kết quả 80 pairs trong dưới 60 giây kèm score breakdown từng cặp, so that tôi có thể publish kickoff schedule trong cùng buổi tối thay vì hoãn 2 ngày.

**Story 2:**
> As a hackathon organizer khi nhận pushback "tại sao mentee A không match với mentor X mà tôi muốn", I want to xem score breakdown 3-tier (structured/preferences/narrative) cho cặp đó và 2 alternative candidates đã được hệ thống xét đến, so that tôi có thể trả lời defensibly hoặc quyết định manual override với reasoning rõ.

*(Story 2 đã refine: bản A nói "see why a mentor was matched", quá mơ hồ. Engineer đọc sẽ hỏi: "show what?". Bản B specify "score breakdown 3-tier + 2 alternatives" — engineer build được luôn.)*

### AI-Specific

**Model Selection:**
- Model: paraphrase-multilingual-MiniLM-L12-v2 (384-dim) cho narrative embedding + custom composite scorer (V2) viết bằng Python
- Lý do chọn (so với alternatives):
  - Vs OpenAI text-embedding-3-large: chi phí 0 vs $0.13/1M tokens × 200 cohort/năm; latency 50ms local vs 300ms API; privacy không gửi profile ra ngoài
  - Vs sentence-transformers all-mpnet-base-v2: kích thước tương đương nhưng MiniLM multilingual support tiếng Việt tốt hơn (đã verify trên 50 sample profile)
  - Vs Cohere multilingual embed-v3: API cost + dependency, không cần thiết cho V2 baseline
- Trade-offs chấp nhận: NDCG@5 thấp hơn 5-8% so với mpnet large; không có instruction-tuned embedding
- Trade-offs không chấp nhận: gửi profile lên API third-party; latency > 5 giây cho cohort 50x50; cost > $20/cohort

**Data Requirements:**
- Nguồn dữ liệu:
  - Profile mentor/mentee: HackFlow PostgreSQL via Supabase (structured fields, MCQ, narrative)
  - CV upload: Supabase Storage, parse bằng pdfplumber + Gemini Flash (rule-based fallback nếu Gemini fail)
  - Event metadata: HackFlow database
- Quyền sở hữu: User tự own profile (xóa được, edit được); organizer own event-level data; HackFlow không claim ownership
- Update frequency: On-demand khi user edit profile; embedding re-compute trong background job
- Quality control: Validation schema Pydantic; manual spot-check 10 sample mỗi cohort trước khi run matching; CV parsing confidence score lưu lại để debug

**Fallback UX (đã refine cụ thể từng scenario):**

| Scenario | Trigger | System Action | User Options |
|---|---|---|---|
| **Composite score < 0.3** | Score sau scoring | Filter ra khỏi candidate list, không match | Organizer thấy mentee unmatched trong "Orphan" section, có thể manual assign |
| **CV parsing fail (Gemini error hoặc confidence < 0.5)** | Confidence score từ parser | Fallback rule-based extraction; flag profile với badge "Auto-extracted, please verify" | User edit profile thủ công, hoặc skip CV và điền form |
| **Profile narrative trống/ngắn < 50 từ** | Profile completeness check | Narrative score = 0.5 default; gắn flag "low narrative confidence" trong score breakdown | Organizer thấy flag, có thể prompt user re-fill, hoặc accept |
| **Mentor capacity overflow (sau Gale-Shapley vẫn còn mentee thừa)** | Số mentee unmatched > 0 | Hiện banner "X mentees unmatched, recommend Y action" | Organizer add thêm mentor, giảm capacity per mentor, hoặc accept partial coverage |
| **Embedding service down** | Health check fail | Fallback chỉ dùng structured + preferences (skip narrative); banner cảnh báo | Run anyway với 2-tier, hoặc retry sau |

- **Chiến lược tổng:** Human-in-the-loop **trên mọi failure**. AI không tự ý publish; mỗi failure đều có visible flag để organizer làm gốc quyết định.
- **Lý do chọn HITL:** Risk level trung-cao (sai match → mentor/mentee experience xấu, organizer mất uy tín), nhưng không phải life-critical. Expectation Management quá nhẹ; Graceful Handover quá nặng (không cần switch sang full manual mode).

*(Bản A chỉ có 1 trigger "score < 0.3". Bản B có 5 scenarios cụ thể với trigger + action + user option. Đây là **iteration core nhất** sau AI critique — Fallback UX bản A bị phê là "checklist thay vì design".)*

### Success Metrics
- **Primary metric:** Tỷ lệ match được organizer publish mà không sửa thủ công ≥ 1 pair trong cohort đó
- **Ngưỡng thành công:** ≥ 70% cohort có publish-without-edit (đã giảm từ 80% sau AI critique — quá khắt khe vì organizer luôn muốn fine-tune ít nhất 1-2 pair, không phản ánh chất lượng matching)
- **Secondary metric:** Mean time from "Run match" click → "Publish" action < 15 phút
- **Timeframe đo lường:** 4 tuần sau soft launch, tối thiểu 5 cohort khác nhau

### Dependencies & Constraints
- Supabase (auth + Postgres + storage) — vendor lock-in nhẹ, chấp nhận được cho MVP
- Gemini API cho CV parsing — fallback rule-based có sẵn nếu Gemini down/quota
- Hosting: Vercel (frontend Next.js) + Render hoặc Railway (backend FastAPI)
- Timeline constraint: 4 tuần đến demo competition (deadline cứng)
- Budget constraint: < $20 LLM API trong 4 tuần (đã verify Gemini Flash free tier đủ)
- Legal: Cần consent rõ ràng từ user về việc dùng profile cho matching, chưa cần GDPR-level compliance vì user VN, sẽ thêm khi expand

---

## 3. Hypothesis Table

### Hypothesis 1 (cho In-Scope #1: V2 + Gale-Shapley)
> "Chúng tôi tin rằng 3-tier composite scoring V2 + Gale-Shapley capacity-aware matching sẽ giúp hackathon organizer (cohort 30-100) đạt được matching workflow ≤ 60 phút (từ click 'Run match' đến 'Publish'). Chúng tôi sẽ biết mình đúng khi thấy median time-to-publish < 60 phút và ≥ 70% cohort có publish-without-edit-all-pairs trong vòng 4 tuần test với ≥ 5 cohort khác nhau."

Riskiest assumption: Organizer sẽ trust matching V2 đủ để publish, không phải reject hoàn toàn rồi làm lại bằng tay
Cách test cheapest: Pilot 1 cohort thật (mời 1 hackathon organizer trong network), track 3 metric: time-to-publish, edit count, override reason. Cost: 0$, 1 tuần.

### Hypothesis 2 (cho In-Scope #2: Organizer Cockpit)
> "Chúng tôi tin rằng cockpit 4 tab (Members/Matching/Policy/Insights) sẽ giúp organizer không có technical background hoàn thành cohort matching workflow độc lập (không cần dev support). Chúng tôi sẽ biết mình đúng khi thấy ≥ 80% organizer trong pilot không gửi support ticket nào trong cohort đầu tiên của họ trong vòng 4 tuần test."

Riskiest assumption: Organizer non-technical hiểu được "Policy builder bằng tiếng Việt" và "score breakdown 3-tier" mà không cần training session 1:1
Cách test cheapest: 5-user usability test với 5 organizer khác nhau, mỗi người 30 phút screen-share, đo task completion rate và think-aloud comments. Cost: 0$, 1 tuần (đã có 5 candidate trong network).

*(Hypothesis bản A có metric "avg composite score > 0.65 trên 90% pairs" — AI critique chỉ ra đây là **vanity metric ngụy trang**: composite score là output của model do mình tự tune, không phản ánh giá trị user. Bản B đổi sang time-to-publish và publish-without-edit — đây là behavior của organizer, falsifiable, harder to game.)*

---

## 4. PMF Scorecard

**Aha Moment (refined):**
> Organizer hoàn thành cohort thứ 2 trên HackFlow (đã có cohort thứ 1 thành công), thay vì quay lại workflow Excel/Google Sheet cũ. Hành vi cụ thể: log in để tạo event mới trong vòng 14 ngày sau khi đóng cohort 1.

*(Bản A: "publish luôn không sửa lần đầu tiên" — AI critique chỉ ra đây là first-time experience metric, không phải PMF signal. PMF là về retention và repeat usage. Đổi sang "cohort thứ 2" — đây mới là moment organizer thật sự "buy in".)*

**Actionable Metric:**
> Cohort-2 conversion rate: % organizer hoàn thành cohort 1 và quay lại tạo cohort 2 trong vòng 90 ngày
> Đo từ event log: `event.created_at` của cohort 2 - `event.closed_at` của cohort 1 cùng organizer

**PMF Method:**
- **Primary:** Sean Ellis Test cho organizer đã hoàn thành ≥ 1 cohort (n ≥ 30)
- Ngưỡng thành công: > 40% trả lời "Very disappointed" nếu không còn HackFlow
- **Secondary:** Cohort-2 conversion rate ≥ 35% trong 90 ngày (benchmark từ B2B SaaS retention)
- Thời điểm đo PMF lần đầu: 8 tuần sau soft launch (đủ thời gian để có cohort 1 hoàn tất + window 30 ngày cho cohort 2)

**Vanity Metrics tôi sẽ KHÔNG dùng để tự lừa:**
- Số lượt sign-up organizer (cao không có nghĩa là họ run matching)
- Số match generated tổng cộng (mình sinh ra, không phản ánh value)
- Page views dashboard (organizer có thể vào xem rồi đóng)
- DAU/MAU organizer (hackathon là sự kiện episodic, daily activity không make sense)

---

## 5. AI Critique Log

**Prompt đã dùng:** PRD Stress-Test Prompt (§4.1) với role "ruthless Lead PM + skeptical Senior AI Engineer"

**Điểm AI chỉ ra:**

1. **SCOPE CREEP — In-Scope #1 và #2 của bản A là 1 system, không phải 2 features tách được**
   Action: **Accept**
   Lý do: AI đúng. Composite scoring và Gale-Shapley không thể test riêng — chúng là pipeline. Đã merge thành 1 In-Scope, mở chỗ cho In-Scope mới hoặc giữ slim hơn.

2. **AI FALLBACK HOLES — Fallback UX bản A chỉ cover 1 trigger (score < 0.3), thiếu CV parse fail, profile rỗng, capacity overflow, embedding service down**
   Action: **Accept fully**
   Lý do: Đây là điểm yếu lớn nhất bản A. Đã thêm bảng 5 scenarios với trigger/action/user-options cụ thể. Đây là iteration core nhất.

3. **VANITY METRIC TRAP — Hypothesis 1 metric "avg composite score > 0.65 trên 90% pairs" là vanity metric ngụy trang**
   Action: **Accept**
   Lý do: Composite score là model output của chính mình, có thể game được bằng tune threshold. Đã đổi sang time-to-publish + publish-without-edit (behavior metric của organizer).

4. **HYPOTHESIS WEAKNESS — "Organizer trust AI" không falsifiable**
   Action: **Accept**
   Lý do: Reframe Riskiest Assumption thành "publish với điều kiện có giải thích được" — falsifiable: nếu 0 organizer publish khi không có explanation, sai.

5. **PRD CRITIQUE — User Story 2 bản A "see why mentor was matched" mơ hồ, engineer phải hỏi "show what?"**
   Action: **Accept**
   Lý do: Đã specify "score breakdown 3-tier + 2 alternatives" — engineer có thể build mà không cần hỏi.

6. **MODEL SELECTION — Bản A chỉ ghi "multilingual, nhỏ, local" nhưng không so với alternatives cụ thể**
   Action: **Partial** (accept format, không chấp nhận hoàn toàn)
   Lý do: Đã thêm so sánh vs OpenAI / mpnet / Cohere. Tuy nhiên không claim đã benchmark đầy đủ — chỉ verified trên 50 sample. Honest disclosure.

7. **PMF METHOD — Aha Moment bản A "first-time publish" là first-experience metric, không phải PMF signal**
   Action: **Accept fully**
   Lý do: Đổi sang "cohort 2 trong 90 ngày" — đây mới là retention/repeat behavior thật sự.

**Điểm AI suggest mà tôi REJECT:**

8. **AI suggest thêm "Real-time match adjustment slider" vào In-Scope**
   Action: **Reject**
   Lý do: Đây là feature creep. Policy builder bằng tiếng Việt đã cover use case "điều chỉnh weights" với bandwidth khác — slider sẽ làm UI rối và không test được hypothesis nào core hơn.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Bản A coi Fallback UX là 1 dòng "Human-in-the-loop với threshold 0.3". Bản B coi Fallback UX là **bảng matrix 5 scenarios** với trigger/action/user-options cụ thể, mỗi cái map đến 1 failure mode khác nhau. Đây là chuyển từ **PRD checklist** sang **PRD design document**. Engineer đọc bản B build được luôn 5 fallback paths; bản A engineer phải hỏi 5+ câu để clarify.
>
> Cùng với đó: cắt In-Scope từ 3 xuống 2, đổi success metric từ vanity (composite score) sang behavior (time-to-publish + publish rate), reframe Aha Moment từ first-experience sang retention behavior.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **PMF measurement.** Hypothesis test có thể chạy với synthetic data + 1 cohort pilot, nhưng PMF measurement (Sean Ellis + cohort-2 conversion) cần ≥ 8 tuần thực tế và ≥ 30 organizer mới có statistical power. Trong 4 tuần đến demo competition, chỉ có thể trình bày methodology + leading indicator (time-to-publish), không có PMF kết luận. Đây là honest limitation tôi sẽ disclose trong slide.

Open questions tôi muốn giải đáp tiếp:
1. Soft launch ngay với 1 cohort thật từ network có khả thi trong 2 tuần cuối, hay phải chờ post-competition?
2. Cohort-2 conversion 90 ngày có phù hợp cho mentoring program (vốn theo cycle học kỳ/quý)? Có nên đổi sang "Same organizer organize hackathon thứ 2 trong cùng năm"?
3. Khi ra V3 (LLM Reranker + Counterfactual Explainer), Hypothesis nào cần reset, Hypothesis nào valid carry-over?
