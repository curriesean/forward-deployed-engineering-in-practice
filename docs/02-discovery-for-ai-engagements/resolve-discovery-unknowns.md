# Resolve Discovery Unknowns

## Goal

Create a discovery question log that lists all open questions, their owners, the evidence needed, proposed dates and the decisions each question changes. Resolve uncertainties by asking a sceptical reader to challenge one assumption in the canvas. Record how the challenge changes the canvas and scope. Name the open question that would stop the pilot if answered badly.

## Steps taken

1. Identified eight discovery topics from the brief and interview:
   - Source authority: Who approves which policies?
   - Source freshness: How do we know if a file is current?
   - User identity: Who uses the pilot?
   - Financial risk: What is the cost of a wrong answer?
   - Retention: How long do we keep data?
   - Operational ownership: Who runs the service?
   - Baseline measurement: What is current lookup time and accuracy?
   - Pilot acceptance: What tests must pass?

2. Created a question for each topic with:
   - Owner: the role responsible for answering (Tom, Lena, Priya, Finance, etc.)
   - Evidence needed: what artifact or confirmation is required
   - Proposed date: when the evidence should be ready
   - Decision it changes: what approval, scope or test depends on this question

3. Wrote additional rows for deeper discovery on each topic (15 rows total covering 8 topics)

4. Added a "Scope request response" section addressing the sponsor's request to add shipment changes:
   - Acknowledged value of the request
   - Restated the read-only boundary (HF-INT-01 Q9: Tom's direct statement)
   - Explained why escalation to humans is part of the workflow, not a failure
   - Offered shipment changes as a separate discovery item

5. Conducted a self-review challenge on the assumption "Tom can identify the current handling SOP for our first pilot":
   - Tested whether "in use" and "approved" are the same
   - Found the assumption needs refinement: Tom can _find_ the policy, but needs to show _approval_
   - Updated Question 1 evidence to require "named approver and document"

6. Identified the open question most critical to the pilot: Row 1 (named approver for handling SOP)

## Commands

```bash
# Created question log and evidence file
git status
git diff --stat
```

## Results

**Discovery question log:** [docs/discovery-question-log.md](../discovery-question-log.md)

The log contains 15 rows covering all eight required topics plus additional depth:

| Topic | Rows | Questions |
|---|---|---|
| Source authority | 2 | Q1 (SOP approver), Q2 (other dept owners) |
| Source freshness | 2 | Q3 (timestamp policy), Q4 (update frequency) |
| User identity | 1 | Q5 (ops only or sales too?) |
| Financial risk | 2 | Q6 (policy error cost), Q7 (rate error cost) |
| Retention | 2 | Q8 (data retention), Q9 (data residency) |
| Operational ownership | 2 | Q10 (platform team commitment), Q11 (escalation contact) |
| Baseline measurement | 2 | Q12 (baseline lookup time), Q13 (current error rate) |
| Pilot acceptance | 2 | Q14 (legal test scenarios), Q15 (SME question set scope) |

Each row specifies an owner (role, not person name), evidence needed, proposed date with "Proposed:" prefix, and the decision the evidence changes.

**Scope request response:** The question log includes a section addressing the sponsor's proposal to add shipment changes. The response:
- Acknowledges that avoiding API calls and reducing entry errors is valuable
- Restates Tom's clear read-only boundary (HF-INT-01 Q9)
- Explains that escalation to humans is a feature of the workflow, not a failure
- Offers shipment changes as a _separate_ discovery task with the same rigor (interviews, cost analysis, approval mapping)
- Keeps the first pilot focused on the original job: identifying current policy

This keeps the first pilot safe and focused, while preserving the possibility of write capability in a later iteration if the data supports it.

**Self-review challenge and scope changes:**

Challenge: "Tom can identify the current handling SOP for our first pilot"

The challenge reveals a distinction the initial canvas glossed over: "in use" is not the same as "approved". Tom can probably _find_ a policy document that the team actually uses, but Question 1 needs to verify that someone has _formally approved_ it. We need to ask Tom: "Who approved this version?" and require a name or approval artifact.

Canvas change: Question 1 now specifies "named approver and document" in the evidence column, making visible the difference between "I think this is the one" and "I can prove this is approved".

Scope change: None to the pilot boundary, but tighter definition of what "approved" means. The pilot still stands on ops policies only. But the first feasibility question is now more stringent: not just "do we have the file?" but "do we have proof of approval?"

## Observations

The open question most critical to the pilot is **Row 1: "Who is the named approver for the handling SOP?"** (Topic: Source authority)

If this question is answered with "Nobody has formally approved it; we just use what we think is current", the pilot stops immediately. Here's why:

1. **Permission tests depend on approval.** We build tests that verify the assistant only returns policy documents to authorized users. Those tests assume we know which documents are authoritative. If the policy itself is not approved, the tests are testing nothing.

2. **User confidence requires proof.** Staff will only trust the assistant's answer if they can verify the source is real. If the assistant says "this is policy" but staff cannot find anyone who approved it, they lose confidence before we have even proven the assistant works.

3. **Legal risk.** If the assistant confidently returns an unapproved policy and a customer or staff member acts on it, Halyard is liable. Lena's tests (Row 14) will not pass if the source itself is disputed.

4. **It is easy to get wrong.** Most teams use their policies informally. The document that "everyone knows" to use might be from an old folder, copied into a new location, with no formal approval record. Tom might genuinely think the handling-v2.pdf is current but be unable to show who approved it. That's the scenario that stops us.

The second candidate for pilot blocker is **Row 10: Platform team commitment** (Topic: Operational ownership). If the platform team cannot commit to running the service, the pilot never goes to production, so there is no point building it. However, Row 1 stops you earlier: if there is no approved source, you do not build a pilot at all.

The weakest open question (least likely to stop the pilot) is **Row 13: Current error rate** (Topic: Baseline measurement). Even if we cannot get a perfect baseline this week, we can run the pilot with hand-timed measurements and spot checks. We would rather have something than nothing. But Rows 1, 10 and 14 (approval, operator, legal tests) are non-negotiable: without them, the pilot does not start.
