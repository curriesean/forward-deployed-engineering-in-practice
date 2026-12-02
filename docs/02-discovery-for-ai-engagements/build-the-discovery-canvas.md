# Build the Discovery Canvas

## Goal

Extract evidence from the client brief (HF-BRIEF-01) and interview transcript (HF-INT-01) to build a discovery canvas that maps the user job, current workflow, risks, data sources and open questions. The canvas preserves uncertainty and conflicting expectations instead of smoothing them into agreement. It guides feasibility experiments and makes the next discovery task explicit.

## Steps taken

1. Read the brief (HF-BRIEF-01) and interview transcript (HF-INT-01) to identify claims, decisions, assumptions and open questions
2. Labeled each line using evidence format: `[type | source | speaker]` or `[type | source]` for facts and decisions
3. Grouped labeled claims into the eight canvas sections:
   - Users and jobs (what staff need to do)
   - Current workflow and baseline (how they do it now)
   - Wrong-answer cost (what goes wrong and why it matters)
   - First slice and exclusions (the pilot boundary)
   - Systems and data owners (what data exists and who owns it)
   - Success hypothesis (how we measure success)
   - Constraints and approvals (what is blocked or unapproved)
   - Questions to validate (what we need to find out)
4. Wrote a two-paragraph scope recommendation in "First slice and exclusions" explaining:
   - Paragraph 1: Why ops-policy lookup for ops staff is the narrow pilot
   - Paragraph 2: Why rate-card lookup (ACME-0042 question) needs more feasibility work
5. Updated docs/engagement-charter.md to reflect interview findings:
   - First users: ops only, not sales (HF-INT-01 Q4 access boundary)
   - Decision rights: clarified that Lena sets access boundary, Tom confirms approved policies (HF-INT-01 Q3, Q4)
   - Evidence gate: added explicit mention of no legal title disclosure (HF-INT-01 Q4, Q11)
6. Created [docs/discovery-canvas.md](../discovery-canvas.md) with eight sections, each with three to six labeled, sourced lines

## Commands

```bash
# Created canvas and updated charter
git status
git diff docs/engagement-charter.md
```

## Results

**Discovery canvas:** [docs/discovery-canvas.md](../discovery-canvas.md)

**Updated engagement charter:** [docs/engagement-charter.md](../engagement-charter.md)

The canvas contains 32 labeled claims and decisions across eight sections. Each claim is traced to its source: either an interview question (HF-INT-01 Q#), the brief (HF-BRIEF-01), or marked as a decision or assumption.

**Two-paragraph scope recommendation** (from "First slice and exclusions" section):

The pilot is a single ops-policy lookup workflow serving operations staff only. It answers: "Which handling SOP applies to a temperature-sensitive shipment?" The assistant retrieves the current approved policy document with a page reference and says "I cannot answer this question from approved sources" if no policy applies. No shipment updates, no rate lookups, no legal content. This workflow has clear boundaries, a named data owner (Tom), and financial risk limited to operational errors that staff can spot by cross-checking with their current process.

The rate-card question ("Which rate applies to account ACME-0042?") requires more feasibility work because it depends on three layers: (1) current account data in the CRM, with an unknown update frequency and approver; (2) rate cards in spreadsheets with duplicate files and unknown change history; (3) a financial cost of error that is orders of magnitude higher than a policy mistake. We need to know who owns the master rate card, who approves changes, how the system tracks history and when changes became effective. We also need Lena to approve either an escalation-to-human rule or evidence clear enough to present without approval—and that approval is not yet given. The rate lookup is a separate discovery task to run after the policy pilot is approved.

## Observations

The claim I most wanted to treat as a fact was Priya's estimate: "about fifteen minutes" (HF-INT-01 Q1). It is quantified and specific, so it felt like data. I did not treat it as fact because:

1. Priya explicitly says "I did not time it" and "I cannot approve a number for everybody" (HF-INT-01 Q1, Q8)
2. Self-reported estimates are notoriously unreliable, especially when done from memory without measurement
3. The interview asks what a useful answer would contain (Q2) and what response time would feel good (Q8), not whether fifteen minutes is a baseline
4. Priya's real contribution is that "several questions like that come in each day", which is a frequency claim, not a time claim
5. To turn the estimate into a usable baseline, we need to measure the same kinds of lookup with consistent rules, review answer correctness across a representative sample, and track time for each task—not rely on memory

The discovery canvas preserves this distinction: it records Priya's estimate as an estimate (HF-INT-01 Q1), not as a measured baseline, and lists "baseline measurement" as an open question that changes the success hypothesis (row 7 in the Questions table).

A secondary temptation was to assume "modification time means current version" (HF-INT-01 Q3)—but Tom's warning is clear and specific. Authority comes from named owner only.
