# Ask Halyard discovery question log

## Open questions: source authority, freshness, users, risk, retention, ownership, baseline and acceptance

| # | Question | Topic | Owner (role) | Evidence needed | Proposed date | Decision it changes |
|---|---|---|---|---|---|---|
| 1 | Who is the named approver for the handling SOP? | Source authority | Tom (ops lead) | Email or document naming the approver for the pilot policy (HF-INT-01 Q3) | Proposed: week 1 | Cannot mark SOP as approved source without it; pilot cannot start |
| 2 | Who owns the policies for sales, finance and legal team sourcing? | Source authority | Each department lead | Named approver for each department's policy documents; Tom can help identify contacts | Proposed: week 2 | Affects scope; may require separate discovery for each department |
| 3 | What is the shared drive modification timestamp policy? | Source freshness | Tom (ops lead) | Document describing whether modification time indicates approval, or how approval is recorded (HF-INT-01 Q3) | Proposed: week 1 | Cannot use file modification time as proof of current version without it |
| 4 | How often are policies updated, and who updates them? | Source freshness | Policy owner (TBD) | Update frequency, change log, and approval workflow for each source document | Proposed: week 2 | Affects how often the assistant needs to refresh its index |
| 5 | Will the pilot serve ops staff only, or sales too? | User identity | Sponsor + Lena (security lead) | Decision on first-pilot user group; affects data access rules (HF-INT-01 Q4: sales cannot see legal) | Proposed: week 1 | Narrows or expands the access boundary tests |
| 6 | What is the cost to Halyard of a wrong policy answer? | Financial risk | Tom (ops lead) + Finance | Scenario: if assistant returns old policy, what is the customer and company cost? Include staff remediation time | Proposed: week 2 | Determines whether rate-lookup question enters scope and escalation rules |
| 7 | What is the cost of a wrong rate-card answer to ACME-0042? | Financial risk | Finance + Sales (Ana Silva test user) | Scenario: quote wrong rate by 5%; customer accepts; delivery happens. What is Halyard's loss and legal exposure? | Proposed: week 3 | Decides whether rate lookup goes to separate discovery or gets human escalation gate |
| 8 | How long does Halyard keep support tickets and policy files? | Retention | Legal (Lena) + ops | Retention policy for shared drive, CRM and support tickets; compliance implications (HF-INT-01 Q5) | Proposed: week 1 | Affects hosted-model approval and data-residency requirements |
| 9 | What is the data-residency requirement for production? | Retention | Legal (Lena) + IT | EU data residency? UK? Can data be processed in US? (HF-INT-01 Q5) | Proposed: week 1 | Decides whether hosted model (US-based) is ever approved |
| 10 | Will the platform team operate the assistant after the pilot? | Operational ownership | Tom (ops lead) + Platform team | Named operator; commitment to run the service; runbook review (HF-INT-01 Q10) | Proposed: week 1 | Pilot cannot be released without confirmed operator; affects service SLO |
| 11 | Who is the on-call escalation contact for access-control failures? | Operational ownership | Tom (ops lead) + Lena (security) | Named person and contact method for security incidents; response time SLO (HF-INT-01 Q9: escalation is part of workflow) | Proposed: week 2 | Affects incident response runbook |
| 12 | What is the baseline lookup time for matched tasks? | Baseline measurement | Priya (sales/ops coordinator) | Measure the same kinds of lookup over one week: time to find policy, review, and confirm it applies; track answer correctness (HF-INT-01 Q8) | Proposed: week 1-2 (run in parallel with pilot prep) | Cannot prove success hypothesis without it; defines the before/after comparison |
| 13 | What is the current error rate for policy lookups? | Baseline measurement | Tom (ops lead) + Priya | Of the lookups staff do today, how many times do they retrieve wrong policy or uncertain policy? | Proposed: week 1-2 (run in parallel) | Defines "correct" baseline for success measurement |
| 14 | What must Lena's legal boundary tests cover? | Pilot acceptance | Lena (legal lead) | Test scenarios: title disclosure without access approval, permission boundaries by role, sensitive document classification (HF-INT-01 Q4, Q11) | Proposed: week 1 | Tests are release gate; must be defined before pilot starts |
| 15 | Will the SME-reviewed question set cover rate cards? | Pilot acceptance | Tom (ops lead) + Priya | First set of questions: does it include rate lookups, or only policy lookups? (HF-INT-01 Q6) | Proposed: week 1 | Narrows pilot scope and test coverage |

## Scope request response

**Sponsor request:** "The tool already knows the shipment, so let's add shipment change capability. It would be useful to update delivery addresses or flag demurrage."

### Our reply

We recognize the value: avoiding a manual API call and reducing entry errors would be useful. However, we need to hold the read-only boundary.

**Why read-only stays:** Tom is clear: "No. Read-only initially. Escalation to a person is part of the workflow, not a failure to hide" (HF-INT-01 Q9). This is not a temporary limitation; it is a decision about trust. Shipment changes carry customer and financial risk. If the assistant makes a mistake—wrong destination, wrong urgency flag—the customer's delivery fails and Halyard is liable. Read-only means the assistant can help staff find information faster, but staff remain the decision-makers and approvers. This keeps the pilot safe while we learn whether the assistant's information is reliable.

**What we propose:** Add shipment changes to a separate discovery task. We will document the same way:
- Interview ops and finance staff about the current shipment-change workflow: how often, what goes wrong, what approval is needed
- Identify the financial cost of a wrong shipment change
- Confirm whether staff approval is required or whether Halyard wants a fully autonomous shipment system
- Map the access and audit requirements if the assistant can write to the CRM
- Then decide whether the pilot can include shipment changes, or whether it stays read-only while a second pilot focuses on writes

This keeps the first pilot focused on the job it was asked to solve: "Which version is current?" It also gives us data to answer whether the assistant should have write capability at all—rather than adding it because it's technically possible.

---

## Self-review: challenge one assumption in the canvas

**Assumption to challenge:** "Tom can identify the current handling SOP for our first pilot."

**Challenge (self-review):** This assumes Tom has either:
1. The policy document in hand and can verify it matches what staff are using today, or
2. Access to a source of truth (approval email, change log, or named document owner)

If Tom's answer is "it's the one in the shared drive called handling-v2.pdf and I think it's current because it's the newest one", that is not enough. He might have _a_ version that is in use, but not _the_ approved version. We need to test this by asking: "Who approved this version? Can you show me the approval?" If the answer is "I'm not sure" or if the approval is implicit or historical, we need to find the named approver before the pilot starts.

**How the canvas changed:** Row 1 in the Questions table now includes "(named approver and document)" in the evidence column, to make it clear that "I know the file" is not the same as "I know who approved it".

**How scope changed:** None—the pilot still stands on ops policies. But the first question moves from "who is the owner?" to "who approved this specific version?" The canvas now flags the distinction between "in use" and "approved".

---

**Open question that would stop the pilot if answered badly:** Row 1: "Who is the named approver for the handling SOP?" (Source authority)

If the answer is "Nobody has formally approved it; we just use what we think is current", the pilot stops until approval is obtained. We cannot build permission tests around a policy the customer doesn't claim as approved. And if the assistant returns an unapproved policy to a user, staff lose confidence in its reliability before we have even proven it works. The discovery must resolve this before the pilot starts coding.

The second strongest candidate is Row 10 (platform team commitment) or Row 14 (Lena's test scenarios), either of which could block release. But Row 1 is the pilot blocker: without an approved source, there is no pilot to test.
