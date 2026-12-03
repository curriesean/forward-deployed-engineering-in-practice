# Exercise 2: Write the Decomposition Memo

## Goal

Decompose the Ask Halyard data-and-feasibility assessment into a structured feasibility spike plan with options, work breakdown, dependencies, and a decision gate for the first ops-policy lookup workflow.

## Steps taken

1. Reviewed inventory (docs/data-inventory.md) to identify feasibility constraints and unknowns
2. Identified three viable options:
   - Option A: Permission-aware retrieval with grounded generation (recommended thin slice)
   - Option B: Existing search and source-ownership clean-up (no AI baseline)
   - Option C: Fine-tune ticket summariser (not recommended; ignores authority problem)
3. Scored each option from 1–3 on five dimensions: evidence availability, safety, integration effort, operational load, and measurable value
4. Identified one finding per option that would push toward a non-AI or non-retrieval solution
5. Created a dependency graph showing which work packages can run in parallel (source approval, parsing, security validation, permission testing) and which must sequence (golden-evidence review, feasibility decision)
6. Assigned owners and exit criteria to each work package, keeping capability (what the engineer does) separate from approval (what the sponsor/owner decides)
7. Defined stop-and-continue rules: blockers that halt the spike and gates that unlock the full pilot
8. Estimated timebox (2–4 days) with assumptions, dependencies, and evidence required
9. Worked through the Friday demo scenario: approved SOP has no reliable page extraction and Tom is unavailable; show manually reviewed sample (labelled), live permission demo, and injection resilience demo; defer full end-to-end to Tuesday

## Commands

```bash
# Created docs/decomposition-memo.md with all eight headings
# Created docs/03-data-and-feasibility-assessment/write-the-decomposition-memo.md
```

## Results

[Full decomposition memo: docs/decomposition-memo.md](../decomposition-memo.md)

### Options scoring table

| Option | Evidence availability | Safety | Integration effort | Operational load | Measurable value | Uncertain because |
|---|---|---|---|---|---|---|
| **A: Permission-aware retrieval** | 2 | 2 | 2 | 2 | 3 | SOP authority and identity mapping are not yet validated in production |
| **B: Search + ownership clean-up** | 3 | 3 | 1 | 2 | 2 | Scaling to other policies requires new owners; Tom's availability may be a bottleneck |
| **C: Ticket summariser fine-tuning** | 1 | 1 | 2 | 3 | 1 | Tickets are not authoritative; model hallucination risk; personal data not screened |

**Finding that may push toward non-AI:** If Halyard's staff turnover is high and Tom cannot commit to index maintenance, manual curation fails. If PDF page extraction fails on 50%+ of test samples or if production identity mapping cannot be completed before demo date, retrieval becomes a manual indexing task and Option B delivers value faster.

**Finding that eliminates Option C:** Lena (legal) will not approve a workflow where policy is derived from historical tickets instead of approved documents. Tickets can help with triage, but they are not authoritative. Fine-tuning addresses pattern-spotting (secondary), not policy lookup (primary request).

### Dependency graph

```
                                    ┌─────────────────────────────┐
                                    │ Source owner approves        │
                                    │ pilot SOP                   │
                                    └────────────┬────────────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────────┐
                    │                            │                            │
        ┌───────────▼──────────────┐  ┌─────────▼──────────────┐  ┌────────▼──────────────┐
        │ Parse representative    │  │ Security validates     │  │ Run negative          │
        │ samples                 │  │ principal and ACL      │  │ permission checks     │
        │ (3 SOPs, rate card,     │  │ mapping                │  │ (Ana → legal, etc.)   │
        │ injection)              │  │ (identity system)      │  │                       │
        └────────────┬────────────┘  └──────────┬─────────────┘  └────────┬──────────────┘
                     │                          │                         │
                     │ Parsing acceptable      │ Identity mapped         │ ACL tested
                     │                          │                         │
                     └────────────────┬─────────┴─────────────────────────┘
                                      │
                        ┌─────────────▼──────────────┐
                        │ SME reviews golden         │
                        │ evidence (3 questions)     │
                        └──────────┬─────────────────┘
                                   │
                                   │ Golden set approved
                                   │
                        ┌──────────▼──────────────────┐
                        │ Feasibility decision:       │
                        │ Approve spike or pivot?     │
                        └──────────────────────────────┘
```

**Parallelism note:** Packages 1–4 can run concurrently. Good parsing cannot make up for failed permission checks; both must pass. Package 5 (golden evidence) sequences after parsing and permission tests. Package 6 (feasibility decision) sequences after golden evidence is approved.

### Work breakdown with owners and exit criteria

| Work package | Owner | Exit criterion |
|---|---|---|
| Source owner approves pilot SOP | Tom Reyes (ops) | Tom confirms which SOP is pilot-ready; approval documented |
| Parse representative samples | Engineer (FDE) | All samples parse correctly or degradation is documented; injection logged but harmless |
| Security validates principal and ACL mapping | Lena (legal) + engineer | Lena approves identity mapping and fail-closed design |
| Run negative permission checks | Engineer (FDE) + Lena oversight | Tests pass; no leakage on denial; logs confirm ACL enforcement |
| SME reviews golden evidence (3 questions) | Tom Reyes (ops) | Tom approves 3 policy questions as quality baseline |
| Feasibility decision | Sponsor | Sponsor approves spike outcome and next step (pilot or replan) |
| Platform team acknowledges operating plan | Platform team lead | Platform confirms runbook, monitoring, and handover plan post-pilot |

### Estimate

**Timebox:** 2–4 days for the feasibility spike.

**Assumptions:**
- Identity mapping is straightforward (staff directory exists and is accessible)
- Parsing passes on first attempt or degradation is acceptable
- Tom and Lena are available for concurrent approvals
- CRM API access and shared-drive folder access are already provisioned in lab

**Range breakdown:**
- Lower bound (2 days): All assumptions hold; identity system simple; parsing excellent
- Upper bound (4 days): Identity system requires IT intervention; parsing requires format investigation; Tom/Lena unavailable and decisions slip to async

**What would make work larger:**
- CRM API access provisioning: +1 day
- PDF parsing and format investigation spike: +1–2 days
- Identity system design and staff mapping: +2–3 days

**What would make work smaller:**
- Identity mapping already complete: −1 day
- Existing document ingestion pipeline: −1–2 days

**Evidence required to continue:**
- Tom's written confirmation of approved sample SOP and golden questions
- Lena's approval of ACL design and negative permission test results
- Engineer's report on parsing quality and format discovery
- Platform team's acknowledgment of operating plan

**Review date and next decision:**
Review findings at end of day 3 (or day 4 if identity provisioning delayed). **Decision:**
1. Approve spike outcome and proceed to pilot (read-only ops lookup), OR
2. Pivot to option B (manual search + ownership cleanup), OR
3. Extend spike with new questions (identity system not ready, parsing quality issues, etc.)

## Observations

**Estimate I trust least:** The identity-mapping timebox (1 day, included in the security validation package).

**Why:** The decomposition memo assumes Lena can validate principal mapping and fail-closed design in one day. In reality, production identity systems (LDAP, Active Directory, IAM platforms) often have provisioning delays, testing complexity, or dependencies on other teams (IT, security ops). If Halyard does not have a staff directory or if principals are managed in multiple systems, identity mapping can easily take 2–3 days.

**What would firm it up:**
- Early conversation with Lena and IT to confirm whether a staff directory exists and is accessible
- Prototype identity lookup for one person (e.g., map "Tom Reyes" to a production system identifier) and time it; extrapolate to full team
- Identify whether fail-closed logic can be implemented in SQL or whether it requires application-layer changes (would add complexity)
- If identity mapping is a blocker, timebox it separately from the parsing spike; run both in parallel with explicit dependencies

**Second-least-trusted estimate:** Parsing quality (included in the parse representative samples package).

**Why:** We have not seen the actual SOPs yet. Ops SOPs might be:
- Well-scanned, clean PDFs (1 hour to parse)
- Scanned images requiring OCR (adds 1–2 days if OCR errors are high)
- Mixed formats (some PDF, some Word, some handwritten and scanned; adds 1–2 days for conversion)
- Encrypted or permission-protected (adds 1 day for extraction)

A representative sample test is the right approach, but the parsing timebox is a placeholder. The spike must include a parsing investigation task where the engineer tests actual SOPs and reports the worst case.

**Third-least-trusted estimate:** Platform team acknowledgment of the operating plan (not on the critical path, but affects release readiness).

**Why:** The engagement charter names the platform team as the post-pilot operator, but they have not yet rehearsed the runbook or agreed to the operating model. If the platform team is busy or if the runbook requires infrastructure changes (e.g., new secrets management, new monitoring), acknowledgment can slip to weeks after the spike. This is not a blocker for the spike itself, but it is a blocker for the full pilot release. Front-load platform involvement.

---
