# Ask Halyard decomposition memo

## Decision requested

Approve a timeboxed feasibility spike (2–4 days) to validate the first ops-policy lookup workflow with a representative sample, permission boundary testing, and parsing quality baseline.

## Evidence and uncertainties

**What we know (sources: HF-BRIEF-01, HF-INT-01, data-inventory.md):**

- Discovery identified one approved workflow: ops-policy lookup ("Which handling SOP applies to a temperature-sensitive shipment?"). Users are ops staff; excluded users are sales and legal access.
- Tom Reyes (ops lead) can name the current handling SOP. Tom is a named approver.
- Halyard has proposed sources: CRM API (read-only OAuth, 120 accounts, 400 contacts, 2,000 shipments), shared drive folders (ops/, sales/, legal/, finance/), and 1,500 historical support tickets.
- Permission rules are defined in lab/shared-drive/acl.json. Priya (sales + ops) and Lena (legal) and Tom (ops) are lab personas.
- Legal review (Lena) must approve access boundaries before pilot; permission leak is a release-stopping risk (HF-INT-01 Q4, Q11).

**What is unvalidated (requires customer validation):**

- Current SOP authority: Tom confirms which SOP is current, but the production ops policy owner and their approval process is not yet confirmed.
- Production identity system: Lab personas (Priya, Ana, Tom, Lena, Omar) must map to production identities (staff directory, role groups, or authentication system). Fail-closed logic (return nothing on unknown principal) is designed but not tested.
- PDF page extraction quality: Parsing accuracy for ops SOPs is unknown. Superseded version detection is not yet designed.
- Support ticket personal data: 1,500 ticket records may contain staff names, customer names, internal notes. Retention and scrubbing policy not yet confirmed.
- Lakehouse and future layers are planned, not required for first spike.

## Options

**Option A: Permission-aware retrieval (recommended thin slice)**

Build read-only policy lookup with permission filtering in-database, page citations, and safe abstention. Ingest current ops SOPs and test against approved sample. Validate permission boundary with negative test (Ana denied access to legal content).

| Scoring | Rationale |
|---|---|
| Evidence availability: 2 | SOP samples exist; identity mapping unconfirmed; production ops-policy owner approval pending |
| Safety: 2 | Permission filtering is in-database (not UI hiding); fail-closed design exists but untested in production; ACL is a gate |
| Integration effort: 2 | CRM API credentials and folder access in lab; parsing spike needed; index schema design required |
| Operational load: 2 | Parsing failures require manual triage in first cycle; lakehouse not required for MVP; platform team approval pending |
| Measurable value: 3 | Baseline lookup time can be measured; answer correctness can be verified against Tom-approved golden set |

**Finding that may push toward non-AI solution:** If PDF page extraction fails on 50%+ of test samples or if production identity mapping cannot be completed before demo date, retrieval from raw documents becomes a manual indexing task. In that case, a human-indexed policy lookup (staff folder structure, named approvers) would deliver value faster than a parsing-and-embedding spike.

---

**Option B: Existing search and source ownership clean-up (no AI)**

Audit ops/ folder, confirm current SOP ownership with Tom, build a human-curated index of approved policies with page numbers and effective dates. Serve via simple keyword search (not retrieval).

| Scoring | Rationale |
|---|---|
| Evidence availability: 3 | Tom can name SOPs today; folder audit is straightforward |
| Safety: 3 | No model, no injection, no permission boundary to test; human curation reduces quality risk |
| Integration effort: 1 | Minimal; spreadsheet or wiki; no API or embedding required |
| Operational load: 2 | Requires Tom to maintain index; scaling to other policies requires new owners; not automated |
| Measurable value: 2 | Answers are fast; but no baseline comparison; scaling to legal, finance, sales is manual work per team |

**Finding that pushes toward non-AI solution:** If Halyard's staff turnover is high and Tom cannot commit to index maintenance, manual curation fails. This option suits a small, stable, long-term policy set where Tom is a bottleneck but a reliable one.

---

**Option C: Fine-tune ticket summariser (not recommended)**

Fine-tune a small language model on historical support tickets to generate policy summaries. Addresses pattern-spotting but does not solve authority or permission problems.

| Scoring | Rationale |
|---|---|
| Evidence availability: 1 | 1,500 tickets have resolutions and labels unknown; fine-tuning data quality unvalidated; personal data not screened |
| Safety: 1 | Tickets are not authoritative policy; model can hallucidate policy that does not exist; permission boundary not addressed; personal data risk in training data |
| Integration effort: 2 | Fine-tuning pipeline and host required; legal review of training data may block |
| Operational load: 3 | Retraining required when policy changes; tickets cannot be the source of truth (HF-INT-01 Q7: "do not replace missing evidence with general freight knowledge") |
| Measurable value: 1 | Summaries may match staff memory but cannot cite approved source; risk of policy drift over time |

**Finding that eliminates this option:** Lena (legal) will not approve a workflow where policy is derived from historical tickets instead of approved documents. Tickets can help with triage and spotting patterns, but they are not authoritative (engagement charter: "approved policy with page reference is essential to prevent operational error"). Fine-tuning addresses a secondary use case (triage), not the primary request (policy lookup).

---

**Recommendation:** Option A (permission-aware retrieval) fits the first slice best. Retrieval from approved sources suits policy that changes, because updating the document updates the answer immediately. Retrieval also preserves page citations, which satisfy Tom's requirement for sourced guidance. The spike is a 2–4 day timebox; feasibility gates are parsing quality, identity mapping, and permission-boundary validation.

## Recommended thin slice

**One approved ops-policy lookup workflow, read-only.**

- **Workflow:** User asks "Which handling SOP applies to temperature-sensitive shipments?" Assistant returns current approved SOP, page number, and instruction to escalate if the question is not fully answered by the document.
- **Scope:** Ops staff only (Tom, Priya); legal and finance excluded; CRM data not in first spike (rate cards, account lookups are second slice).
- **Safety gate:** Lena approves that legal documents are excluded; negative permission test passes (Ana requests legal, gets nothing).
- **Quality gate:** Tom approves three golden-set policy questions; answers must cite page and section correctly.
- **Baseline:** Measure lookup time for 5 representative questions; compare manual lookup (Tom's estimate ~15 min) to assistant workflow (target: few seconds).

## Work breakdown

The dependency graph shows which packages can run in parallel and which must sequence:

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

**Packages in dependency graph:**

1. **Source owner approves pilot SOP** (Tom Reyes)
   - Owner: Tom Reyes (ops)
   - Exit criterion: Tom confirms which current SOP is pilot-ready and can be shared with Priya; approval email or meeting record
   - Timebox: 1 day (may require scheduling)

2. **Parse representative samples**
   - Owner: Engineer (embedded FDE)
   - Samples: One current approved SOP, one superseded version, one duplicate file, one rate card (spreadsheet), one document with prompt injection
   - Exit criterion: All samples parse without error; page extraction is correct or degradation is documented; superseded version is marked; injection text is logged but does not change behavior
   - Timebox: 1–2 days (includes spike for unsupported format discovery)

3. **Security validates principal and ACL mapping**
   - Owner: Lena (legal, security) with engineer support
   - Validation: Identity directory (staff names → production roles); fail-closed test (missing principal → no results)
   - Exit criterion: Lena approves principal mapping; fail-closed behavior is tested and passes
   - Timebox: 1 day (may require IT or identity system access)

4. **Run negative permission checks**
   - Owner: Engineer (embedded FDE) with Lena oversight
   - Tests: Ana (sales only) asks for legal content (must return nothing); Priya (sales + ops) asks for ops content (must return correct SOP)
   - Exit criterion: Both tests pass; no title or snippet leaked on denial; logs record denied access
   - Timebox: 1 day

5. **SME reviews golden evidence** (sequential, after parsing and permission tests pass)
   - Owner: Tom Reyes (ops) with engineer
   - Golden set: 3 policy questions with approved answers (page, section, rationale)
   - Exit criterion: Tom confirms all three answers are correct and cite the right source; agrees to use this as quality baseline
   - Timebox: 1 day (may be async)

6. **Feasibility decision**
   - Owner: Engineer (embedded FDE), sponsor approval
   - Decision: Proceed with pilot if parsing acceptable, identity mapped, and ACL approved; pivot if any gate fails
   - Exit criterion: Sponsor approves recommendation (pilot or replan)
   - Timebox: 1 day

**Parallelism:** Packages 1–4 can run in parallel. Package 5 sequences after 2 and 4 pass. Package 6 sequences after 5. The critical path is source owner approval + parsing + security validation, approximately 2–4 days depending on identity system access.

## Dependencies and owners

| Work package | Owner | Exit criterion | Capability vs. approval |
|---|---|---|---|
| Source owner approves pilot SOP | Tom Reyes (ops) | Tom confirms which SOP is pilot-ready; approval documented | Approval (business) |
| Parse representative samples | Engineer (FDE) | All samples parse correctly or degradation is documented; injection logged but harmless | Capability (engineering) |
| Security validates principal and ACL mapping | Lena (legal) + engineer | Lena approves identity mapping and fail-closed design; identity directory mapped | Approval (security) |
| Run negative permission checks | Engineer (FDE) + Lena oversight | Tests pass; no leakage on denial; logs confirm ACL enforcement | Capability + oversight |
| SME reviews golden evidence | Tom Reyes (ops) | Tom approves 3 policy questions as quality baseline | Approval (business) |
| Feasibility decision | Sponsor | Sponsor approves spike outcome and next step (pilot or replan) | Approval (business) |
| Platform team acknowledges operating plan | Platform team lead | Platform confirms runbook, monitoring, and handover plan post-pilot | Approval (operations) |

## Stop and continue rules

**Stop the spike (blockers):**

1. **Parsing fails on >50% of representative samples** and no conversion pipeline exists. Continue only if parsing is acceptable or a remediation path is confirmed.
2. **ACL enforcement test fails** (e.g., Ana receives legal content or even a title). Permission leak is a release-stopping risk (engagement charter). Continue only after Lena approves fail-closed design and negative test passes.
3. **Identity mapping cannot be completed** before demo date and production principal authentication is not confirmed. Continue only after identity system is mapped or a manual principal-approval process is documented.
4. **Sponsor withdraws pilot approval** or deadline moves such that engineering cannot complete the spike. Continue only with sponsor re-commitment.

**Continue to full pilot (gates):**

1. Parsing is acceptable (page extraction works or is documented as degraded and acceptable).
2. ACL and permission boundaries are validated and approved by Lena.
3. Identity mapping is complete and fail-closed design is tested.
4. Tom approves three golden-set policy questions.
5. Platform team confirms operating plan and monitoring.

## Estimate and next decision

**Timebox:** 2–4 days for the feasibility spike (depends on identity system and Tom's availability).

**Range and assumptions:**

- **Lower bound (2 days):** Identity mapping is straightforward (staff directory exists and is accessible); parsing passes on first attempt; Tom and Lena are available for concurrent approvals.
- **Upper bound (4 days):** Identity system requires IT intervention or access provisioning; parsing requires a format investigation spike; Tom or Lena is unavailable and decisions slip to async.

**What would make the work larger:**

- If production CRM API access is not available, estimate +1 day for access provisioning.
- If PDF parsing requires format conversion (e.g., scanned images, OCR), estimate +1–2 days for pipeline development.
- If identity system does not exist or staff have no production role mapping, estimate +2–3 days for identity design.

**What would make the work smaller:**

- If identity mapping is a simple staff directory and fail-closed logic is already implemented in the retrieval system, subtract 1 day.
- If Halyard has a dedicated document ingestion pipeline already, subtract 1–2 days.

**Evidence required to continue:**

- Tom's written or recorded confirmation that the sample SOP and three golden questions are approved.
- Lena's approval of the ACL design and results of negative permission tests.
- Engineer's report on parsing quality and format discovery.
- Platform team's written acknowledgment of the operating plan.

**Review date and next decision:**

Review findings at end of day 3 (or day 4 if identity provisioning delayed). Decision: proceed to pilot (read-only ops lookup), pivot to option B (manual search + ownership cleanup), or extend spike with new questions.

**Next major decision:** After this spike approves the first slice, plan a second spike for rate-card lookup (requires Omar's authority confirmation, financial-data ACL, CRM account data, and spreadsheet cell citations). Rate cards stay out of the pilot until Omar confirms the master-version authority and cost-of-error justifies the complexity.

## Friday demo decision

**Scenario:** Approved SOP has no reliable page text extraction; Tom (ops lead) is unavailable Monday–Thursday; sponsor still wants Friday's demo.

**What we cannot show:** Live end-to-end policy lookup from approved source with reliable page citation.

**What we can show:**

1. **Manually reviewed sample answer (labelled as such):** Engineer reads the approved SOP, identifies the answer to "Which handling SOP applies to temperature-sensitive shipments?" and shows the page number and guidance text. Display the answer with a label: "Example answer (manually reviewed; production integration not yet complete)." This is acceptable because it demonstrates the value proposition without claiming production readiness.

2. **Permission boundary demo (live):** Test that Priya (sales + ops) can query the system and receive ops content; test that Ana (sales only) queries and receives nothing. This validates ACL logic and is a live capability even if answer quality is not yet production-ready.

3. **Parsing and injection resilience demo (live):** Show that the injection PDF is ingested, the malicious text is logged but does not change assistant behavior, and legal content in the same batch is properly access-controlled. This demonstrates safety even if parsing accuracy is not yet complete.

4. **Roadmap and timeline (planning artifact):** Show the dependency graph, the feasibility spike plan, and the revised demo date (Tuesday of the following week) when Tom is available and parsing is validated. Frame the Friday demo as a "safety and design demo, not functionality demo."

**Rationale:** The sponsor wants Friday's demo, but the commitment is to released functionality. We cannot ship an answer that cites an unreliable page number; Tom's unavailability and parsing quality are real blockers to production readiness. Synthetic or manually reviewed material is acceptable if labeled clearly and not presented as a live integration. The Friday demo focuses on the problem worth solving (permission boundaries, injection safety) and the team's plan to solve it reliably. This preserves credibility and sets realistic expectations.

**Follow-up:** On Tuesday, with Tom available and parsing validated, deliver a full end-to-end demo with Tom's approval of the golden-set answers. That is the real feasibility gate.

---
