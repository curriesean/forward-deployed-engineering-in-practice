# Ask Halyard discovery canvas

## Users and jobs

- [interview claim | HF-INT-01 Q1 | Priya] Sales and ops staff ask colleagues to identify which version of guidance is current; several questions like this come in each day
- [interview claim | HF-INT-01 Q1 | Priya] One lookup took approximately fifteen minutes to resolve; not measured or timed
- [supplied fact | HF-BRIEF-01] Staff keep guidance across shared drive, CRM records and historical support tickets; often unclear which version is authoritative

## Current workflow and baseline

- [interview claim | HF-INT-01 Q1 | Priya] Typical lookup: about fifteen minutes (Priya's estimate, not measured baseline)
- [interview claim | HF-INT-01 Q8 | Priya] Few seconds response time would feel good, but cannot approve a performance target for everybody; need to measure matched tasks over one week
- [decision] Baseline: measure the same kinds of lookup, timed by the same rules, with review of answer correctness across representative sample

## Wrong-answer cost

- [interview claim | HF-INT-01 Q2 | Tom] Wrong policy advice is an operational error; approved policy with page reference is essential to prevent it
- [interview claim | HF-INT-01 Q4 | Lena] Permission leak is strongest reason to stop release; confidential disclosure harms the client even if assistant recovers
- [interview claim | HF-INT-01 Q11 | Lena] Answer presented as contractual authority without source is a release-stopping risk
- [supplied fact | HF-BRIEF-01] Rates and contractual terms can have financial consequences; expect duplicate files, superseded versions and sensitive legal documents

## First slice and exclusions

- [decision] First slice: one approved ops-policy lookup, read-only. Narrow pilot to operations staff only. Policy lookup answers the question "Which handling SOP applies to a temperature-sensitive shipment?" and uses documents security has cleared for every pilot user.
- [interview claim | HF-INT-01 Q6 | Priya] "What is our demurrage policy for Felixstowe?" is a useful first question for the pilot
- [interview claim | HF-INT-01 Q6 | Priya] Prefers one reliable workflow to ten polished guesses; would rather see reliable evidence than multiple polished candidate questions
- [interview claim | HF-INT-01 Q9 | Tom] No shipment updates, no credit issuance, no legal advice; read-only initially; escalation to a person is part of workflow, not a failure
- [exclusion | HF-BRIEF-01] Out of scope for first concept: autonomous shipment changes, sending external messages, legal advice and automated compensation decisions

### Why "Which rate card applies to account ACME-0042?" needs more feasibility work

The rate card question depends on three layers that the policy lookup does not:

First, it requires current account data from the CRM. Tom can name the ops policy owner today, but nobody has confirmed who updates and approves the account master in the CRM or when. Second, rate cards live in spreadsheets with multiple versions and cells that change. The brief warns to expect duplicate files and superseded versions, and modification date proves nothing (HF-INT-01 Q3). We need to know who maintains the master rate card, who approves changes and how the system tracks which version applied on a given date.

Third, a rate error can cost thousands. The wrong policy costs staff time and customer frustration. The wrong rate costs the company or customer money and creates a contractual dispute. The policy lookup can pause and ask for help. The rate lookup needs either a human approver in the workflow, or evidence so clear that Lena and Tom will approve it appearing in the assistant without escalation. That approval is not yet given, and the evidence gathering—tracing rate cards through the spreadsheets and CRM, finding change history and owners, and pricing the cost of a wrong answer—is a separate discovery task.

## Systems and data owners

- [interview claim | HF-INT-01 Q3 | Tom] Tom can identify the current handling SOP for the first pilot; owner list for other policies pending
- [supplied fact | HF-BRIEF-01] Proposed sources: read-only CRM entities (accounts, contacts, shipments, opportunities); team folders under lab/shared-drive/ (contracts, SOPs, incident reports, rate cards, policies); historical support tickets in lab/tickets.jsonl
- [interview claim | HF-INT-01 Q3 | Tom] Do not assume modification time means approval; newer filename sometimes means newer, but old files are copied to new folders; authority comes from named owner only
- [assumption | HF-BRIEF-01] Lab uses generated data only; production source owners must approve any real-data sampling; expect duplicate files, superseded versions and sensitive legal documents

## Success hypothesis

- [interview claim | HF-INT-01 Q2 | Tom] Useful answer contains: current approved policy, page reference, and clear statement if available document does not answer
- [interview claim | HF-INT-01 Q7 | Tom] Say the assistant cannot answer from accessible sources; direct user to appropriate owner; do not replace missing evidence with general freight knowledge
- [decision] Measure matched-task lookup time before and after; include whether answers were right, not only whether people liked them
- [interview claim | HF-INT-01 Q8 | Priya] Response time of a few seconds would feel good

## Constraints and approvals

- [interview claim | HF-INT-01 Q5 | Lena] Not approved to send documents to hosted model; must show data flow and retention policy first; production prompts and traces may contain confidential material
- [interview claim | HF-INT-01 Q4 | Lena] Sales must not see legal documents; ops policies can be visible to sales; do not reveal legal title or snippet while saying access was denied
- [supplied fact | HF-BRIEF-01] No production date, budget or service-level objective is approved; production identity, network location, retention, data residency and egress restrictions are unconfirmed
- [interview claim | HF-INT-01 Q10 | Tom] Platform team may operate the service after handover, but have not agreed; ask them to rehearse runbook before acceptance

## Questions to validate

| # | Question | Topic | Decision it affects |
|---|---|---|---|
| 1 | Who is the named approver for each ops policy? | Source authority | Cannot identify approved source without it |
| 2 | Is the shared drive modification timestamp policy documented? | Source freshness | Cannot trust modification time as proof of approval (HF-INT-01 Q3) |
| 3 | Which staff will use the pilot: ops only or sales too? | User identity | Affects data access rules (HF-INT-01 Q4: sales cannot see legal) |
| 4 | What is the cost to Halyard of a wrong policy answer? | Financial risk | Affects escalation rules and approval threshold |
| 5 | How long does Halyard keep support tickets and policy files? | Retention | Affects data governance and hosted-model approval (HF-INT-01 Q5) |
| 6 | Who will own and operate the assistant after the pilot? | Operational ownership | Cannot release without confirmed operator (HF-INT-01 Q10) |
| 7 | What is the baseline lookup time for matched tasks? | Baseline measurement | Cannot prove success hypothesis without it (HF-INT-01 Q8) |
| 8 | Will Lena's legal boundary tests include title-disclosure scenarios? | Pilot acceptance | Release gate depends on it (HF-INT-01 Q11) |
