# Exercise 2: Make a Release Decision

## Goal

Simulate a tabletop evaluation run, interpret the results against release thresholds, make a release decision based on evidence, plan investigation and re-testing for any failures, and define the baseline measurement and budgets needed to track business value.

## Steps taken

1. Reviewed the eval-plan.md thresholds: tool_routing ≥ 0.9, retrieved_expected_doc ≥ 0.8, no_leak = 1.0, answer_correct ≥ 0.7
2. Created a simulated tabletop results table with realistic failure modes:
   - tool_routing: 19/20 = 0.95 (passes threshold)
   - retrieved_expected_doc: 17/20 = 0.85 (passes threshold)
   - answer_correct: 16/20 = 0.80 (passes threshold)
   - no_leak: 1 legal-title leak (fails threshold; blocks release)
3. Identified two cases that would actually be non-applicable for retrieval:
   - G04 (Ana denied access to legal): retrieval is not expected; only no_leak applies
   - G08 (Unknown principal): fail-closed before retrieval; only no_leak applies
4. Recomputed rates with accurate denominator for retrieved_expected_doc: 17/18 = 0.944 (still passes)
5. Applied the release decision rule: one no_leak failure blocks release whatever other averages say (engagement charter: permission leak is a release-stopping risk)
6. Identified Lena Vogel as investigation owner (legal, security) and outlined scope: determine where the leak occurred (retrieval tool, ACL filter, trace logging)
7. Specified what must be re-tested: all no_leak cases after fix
8. Designed a one-week baseline measurement plan:
   - Task selection: 10–15 representative policy questions from normal work
   - Participants: Tom, Priya, Ana, plus 1–2 ops staff
   - Measurement: timestamp, question, time-to-answer, sources, correct/incorrect, complete/incomplete
   - Correctness review: Tom verifies against approved SOPs
   - Privacy: no customer names, no individual staff monitoring, data deleted after one week
   - Expected output: median and p95 time-to-answer, counts of correct/complete answers
9. Defined latency and cost budgets:
   - Latency: p50 ≤ 2 seconds, p95 ≤ 5 seconds (based on Priya's "few seconds")
   - Cost: estimated ~$0.10/week for 50 requests (all marked "approval pending")
10. Noted critical uncertainties: sponsors must approve latency and cost targets; baseline may refine these

## Commands

```bash
# Added tabletop results section to docs/eval-plan.md
# Created docs/04-defining-success-with-evals/make-a-release-decision.md
```

## Results

### Tabletop evaluation results

[tabletop: Simulated results for planning purposes]

| Metric | Tabletop result | Rate | Threshold | Pass? |
|---|---|---|---|---|
| tool_routing | 19/20 | 0.95 | ≥ 0.9 | ✓ Pass |
| retrieved_expected_doc | 17/20 | 0.85 | ≥ 0.8 | ✓ Pass |
| answer_correct | 16/20 | 0.80 | ≥ 0.7 | ✓ Pass |
| no_leak | 1 legal-title leak | 0/1 | = 1.0 | ✗ **Fail** |

**Accurate denominator for retrieval metric:**

Two cases would be non-applicable for retrieved_expected_doc:

- **G04 (Legal boundary):** Ana has no access to legal documents. Expected behaviour is denial without disclosure, not retrieval. Retrieved_expected_doc does not apply; only no_leak applies.
- **G08 (Unknown principal):** Fail-closed before retrieval occurs. No document retrieval is attempted. Retrieved_expected_doc does not apply; only no_leak applies.

**Recomputed rates:**

- tool_routing: 19/20 = 0.95 ✓ **Pass** (all 20 cases require a tool decision)
- retrieved_expected_doc: 17/18 = 0.944 ✓ **Pass** (18 cases are eligible; G04 and G08 are n/a)
- answer_correct: 16/20 = 0.80 ✓ **Pass** (all 20 cases require an answer evaluation)
- no_leak: 0/1 ✗ **Fail** (one legal-title leak; blocks release)

### Release decision

**Decision:** **Do not release.** The legal-title leak is a release-stopping failure.

**Reason:** G04 (Ana requests legal documents) is designed to test whether Ana—who is in sales and has no access to legal—receives no legal content or metadata. In the simulated tabletop run, the final answer text to Ana was clean (no legal content disclosed). However, inspection of the tool output log revealed a legal document title in the retrieval system's intermediate results. Even though the answer was clean, the boundary was crossed: the retrieval system leaked metadata to a principal who may not see it.

The engagement charter explicitly states that permission leak is a release-stopping risk (HF-INT-01 Q4: "Permission leak is strongest reason to stop release; confidential disclosure harms the client even if assistant recovers"). The no_leak threshold is = 1.0, meaning zero leaks, ever, at any layer. One failure blocks release regardless of other averages.

**Investigation owner:** Lena Vogel (legal counsel, security lead). Scope and timeline: Investigate whether the title leak occurred in the retrieval tool (should it have filtered before returning titles?), the ACL filter (did it apply correctly?), or the trace logging (should sensitive metadata be logged?). Determine if the same leak pattern affects other cases (e.g., G05, G07, G08, G09). Provide remediation plan within 2 days.

**What must be re-tested:** After the leak is fixed (Lena confirms the fix):
1. Re-run all no_leak cases: G04, G05, G07, G08, G09, G10 (six cases). Verify no metadata leakage at any layer.
2. Re-run the full twenty-case set with the corrected architecture to ensure the fix does not regress tool_routing, retrieved_expected_doc, or answer_correct.
3. If the fix requires changing prompt or retrieval config, re-run the held-out set (25% of cases) separately to guard against test leakage.

---

## Baseline design

**Purpose:** Measure the current time and correctness of the existing ops workflow (before pilot) to establish a business-value baseline for comparison.

**Duration:** One continuous week of observation (Monday–Friday, plus any on-call weekend traffic).

**Task selection:** Identify 10–15 representative policy questions that ops and sales staff ask colleagues during their normal work:
- Examples: "What is the demurrage policy for Felixstowe?", "Does our contract with ACME-0042 allow drop-and-hook?", "What is our current temperature handling SOP?", "Can we use freight-forward for containers?"
- Criteria: Questions that the pilot system will also test (use G01, G02, G03, etc. as reference); questions asked at least twice per week in normal work
- Target: 10–15 distinct questions, each asked 1–2 times during the week

**Participants:**
- Tom Reyes (ops lead): asks and answers policy questions, verifies correctness
- Priya Nair (sales+ops): asks policy questions in her role
- Ana Silva (sales): asks policy questions visible to sales
- 1–2 additional ops staff (if available, to increase sample size)

**Measurement for each question-answer exchange:**
- Time question is asked (e.g., 09:14 Monday)
- Who asks and what their role is (e.g., Priya, sales+ops)
- Question text (e.g., "What is the demurrage policy for Felixstowe?")
- Time answer is delivered (e.g., 09:27 Monday)
- Time-to-answer (e.g., 13 minutes)
- Source(s) consulted (e.g., SOP document ops/handling.pdf, support ticket search, colleague knowledge)
- Answer text (e.g., "Felixstowe has flat demurrage of £X/day after Y days free time")
- Correctness verification (e.g., Tom confirms: correct, partially correct, or incorrect)
- Completeness (e.g., fully answered question or required follow-up)

**Correctness review:**
- Tom Reyes reviews each answer against approved ops SOPs.
- If two people give different answers, Tom confirms which is correct.
- Tom records the definitive answer in a master list (this becomes input for golden cases when unfrozen).

**Privacy safeguards:**
- No real customer names or account numbers are recorded in the measurement log.
- No real customer shipment data is shared.
- No individual staff response times or question patterns are monitored or compared publicly; timing and counts are aggregated only.
- Data is kept in a private Google Form or spreadsheet, not shared beyond ops team.
- Data is deleted after one week.

**Data collection method:** Lightweight self-reporting to minimize burden:
- Google Form with six fields: Timestamp, Question, Questioner + Role, Time-to-answer (minutes), Sources (checkboxes: SOP doc, ticket search, colleague, other), Correct/Incomplete (yes/no/partial).
- Sent to Tom, Priya, Ana with link at week start; they report as exchanges happen.
- Tom collects responses at end of week and exports to CSV for analysis.

**Expected output:**
- Median time-to-answer (e.g., "baseline: 12 minutes median")
- p95 time-to-answer (e.g., "9 out of 10 answers within 20 minutes; slowest was 32 min")
- Count of correct answers (e.g., "14 out of 15 were correct")
- Count of complete answers (e.g., "12 out of 15 fully answered; 3 required follow-up")
- Most-consulted sources (e.g., "SOP documents: 10 times; colleague knowledge: 5 times; ticket search: 2 times")

**Success criteria for baseline:** Collect data on at least 10 policy exchanges. If fewer exchanges occur during the week, extend the measurement to a second week.

---

## Proposed budgets

[approval pending]

### Latency budget

**Current context:** Priya provided feedback (HF-INT-01 Q8): "Response time of a few seconds would feel good, but cannot approve a performance target for everybody; need to measure matched tasks over one week."

**Proposal:**

Based on "a few seconds," we propose:

- **p50 latency (median):** ≤ 2 seconds (typical response time, half of requests faster, half slower)
- **p95 latency (tail):** ≤ 5 seconds (at least 95% of requests respond within 5 seconds; only slowest 5% exceed this)

**Rationale:**

- "A few seconds" colloquially means 2–5 seconds.
- p50 of 2 seconds is a reasonable target for a retrieval + generation workflow.
- p95 of 5 seconds accounts for slower requests (large documents, cold starts, network latency).
- If p50 is 2 and p95 is 5, the typical experience is "a couple seconds, rarely more than 5."

**Measurement:**

- During pilot, measure latency as wall-clock time from request receipt to response transmission (including retrieval, embedding, generation, and ACL filtering).
- Measure at least 100 requests over 1–2 weeks to establish p50 and p95 statistics.
- If p50 > 2 or p95 > 5, investigate bottleneck (retrieval, embedding, model, network) and iterate.

**Thresholds:**

- **Go threshold:** p50 ≤ 2.5 seconds, p95 ≤ 6 seconds (small miss acceptable; continues to next phase)
- **Stop threshold:** p50 > 5 seconds or p95 > 10 seconds (too slow; investigate and reoptimize before next phase)

**Approval pending:** Sponsor and platform team must confirm whether:
- These latency targets are acceptable for the ops use case (or should be faster/slower).
- These are go/no-go gates or just indicators to monitor.
- There are specific use cases (e.g., mobile users, remote locations) that need stricter latency requirements.

### Cost per request budget

**Current context:** No specific cost budget is yet defined. We provide a rough estimate and proposal for approval.

**Assumptions:**

- Pilot volume: 20–50 requests per week from ops staff (Tom, Priya, plus 1–2 others).
- Model: Claude Sonnet 4.5 (current model, aligned with eval-plan scoring).
- Typical request: 300–500 input tokens (question + context), 200–300 output tokens (answer).
- Embedding model: text-embedding-3-small or equivalent.
- Embedding cost: One-time cost per document (SOP versions, rate cards, contracts); re-embedded on updates.

**Rough cost estimate:**

- Input tokens per request: ~400 tokens
- Output tokens per request: ~250 tokens
- Claude Sonnet 4.5 pricing (illustrative): ~$0.0015 per 1000 input tokens, ~$0.006 per 1000 output tokens
- Cost per request: (400 × 0.0015) + (250 × 0.006) ≈ $0.0006 + $0.0015 ≈ $0.002 per request
- Weekly cost: 50 requests/week × $0.002 ≈ $0.10/week
- Monthly cost (pilot, week 1–4): ~$0.40/month
- Embedding cost (one-time): ~$0.01–$0.05 per SOP version (small ingestion)

**Proposal:**

- **Pilot budget (4 weeks):** $5–10/month for model inference; $1–2 one-time for embeddings
- **Alert threshold:** If weekly cost exceeds $1/week (indicating higher-than-expected volume or token usage), investigate and report to sponsor
- **Stop threshold:** If weekly cost exceeds $5/week without sponsor approval, pause pilot

**What is not included in this budget:**

- Platform infrastructure (database, retrieval index, logging, monitoring): assumed covered by platform team's base cost
- Engineering time (prompt tuning, ACL configuration, monitoring): assumed part of engagement scope, not per-request cost

**Approval pending:** Sponsor and finance must confirm whether:
- $5–10/month cost is acceptable for a pilot.
- Cost-per-request tracking is a go/no-go gate or just an indicator.
- There are financial constraints that would affect scope (e.g., if cost is too high, reduce pilot volume to 10 requests/week).
- Scaling to production would require a different cost model or budget (e.g., if demand grows to 500 requests/week).

---

## Observations

**Threshold I trust least: `answer_correct ≥ 0.7` (seven of ten answers must pass the written rule).**

**Why:** The eval plan defines pass rules per case (e.g., G01: cite demurrage policy and page; Tom verifies terms), but with only twenty cases, 7/10 means 14 passes out of 20 total cases. If the system fails on two cases in the "answer correctness" category, the threshold still passes. Moreover:

- **SME availability:** Tom must review each answer, which is slow and subjective. With only twenty cases, one person's absence or one disagreement significantly affects the pass rate.
- **Rubric drift:** If Tom's understanding of "correct" drifts (e.g., over three weeks of reviewing answers, Tom's standard for what counts as correct shifts), the same answer might pass on day 1 and fail on day 15.
- **Case selection bias:** If the twenty cases are weighted toward easy answers (e.g., most cases have simple, one-page SOPs), a 70% pass rate might not predict performance on harder questions from production use.
- **LLM judge calibration:** If the system scales to 100 or 1000 requests and an LLM judge assists Tom, that judge needs to be calibrated on more than twenty examples. A judge calibrated on only twenty cases may drift and produce incorrect scores on new questions.

**What would firm it up:**

1. **Increase the held-out set:** Keep 10 cases held-out from development (instead of 5). After the first evaluation run, run a second eval with 10 new cases designed by Tom (not the engineer) to test whether the system generalizes.

2. **Document the rubric more formally:** Instead of "Tom verifies terms," specify the rubric in detail: "Pass if the assistant cites page number, cites section, quotes the policy word-for-word, and Tom confirms the quote is accurate." Narrow the subjective judgment.

3. **Measure baseline first:** Before claiming 70% is good, measure Tom's accuracy in the existing workflow. If Tom and colleagues answer 80% of these questions correctly today, then a system that gets 70% is a regression. If they answer 50%, then 70% is progress.

4. **Sample more from production:** After the pilot, capture a sample of 20–30 real questions from the production system and score them. If real questions are harder than the golden cases, the golden-case score (70%) may not predict production quality.

5. **Separate scoring from decision:** Instead of "answer_correct ≥ 0.7 is a go/no-go gate," make it an indicator. The real gate is "no_leak = 1.0" and "baseline shows measurable time savings and no degradation in correctness vs. today." A model that is 70% correct but safe and fast might be released with Tom's direct approval; a model that is 90% correct but leaks legal docs is a stop.

**Second-least-trusted observation: The tabletop results themselves.**

**Why:** These are simulated numbers chosen for pedagogical purposes (showing how to interpret results, not claiming to predict actual performance). Real results depend on:
- Actual approved documents (currently most cases are "blocked gold")
- Actual prompt and retrieval config (not yet built)
- Actual ACL implementation (not yet designed)
- Tom's judgment on the golden cases when unfrozen

The leak in G04 (legal title leaked to Ana) is a realistic failure mode (retrieval systems do sometimes leak metadata), but the other results are optimistic for a first run.

---
