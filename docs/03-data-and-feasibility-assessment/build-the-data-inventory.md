# Exercise 1: Build the Data Inventory

## Goal

Inventory the Ask Halyard data estate by source, capture all thirteen required fields for each source, and identify three key findings that determine which sources are feasible for the first pilot slice.

## Steps taken

1. Reviewed discovery canvas (docs/discovery-canvas.md) to understand context, users, and constraints
2. Read engagement charter (docs/engagement-charter.md) to identify decision rights and approval gates
3. Identified eight sources covering CRM, documents, tickets, ACLs, and future derived stores:
   - Ops SOPs (shared drive, `ops/`)
   - Legal documents (shared drive, `legal/`)
   - Finance and rate cards (shared drive, `finance/`)
   - Sales and account data (shared drive, `sales/`)
   - Mock CRM: accounts, contacts, shipments, opportunities
   - Support tickets export (`lab/tickets.jsonl`)
   - Document index and retrieval store (future, planned)
   - Lakehouse (future, analytics and replay)
   - Permission rules (ACL configuration)
4. For each source, filled all thirteen inventory fields:
   - Source owner
   - Format
   - Estimated volume
   - Update cadence
   - Access method
   - Sensitivity
   - Authoritative-version rule
   - Deletion behaviour
   - Quality concerns
   - Intended use
   - Validation status
   - Sample evidence
   - Approval dependency
5. Marked unknown values with owner assignments (e.g., "Unknown; owner: Tom Reyes")
6. Identified three findings that change release decisions:
   - Authority is not automatically known (affects second slice planning)
   - Permission boundaries depend on identity design (affects release gate)
   - Quality baseline is unknown for documents and exports (affects parsing spike)
7. Created sample selection table with nine test cases (approved SOP, superseded SOP, duplicate, rate card, unsupported format, oversized file, prompt injection, permission boundary positive, permission boundary negative)
8. For each sample, identified whether failure is a blocker or risk

## Commands

```bash
# Created docs/data-inventory.md with complete inventory
# Created docs/03-data-and-feasibility-assessment/ directory
```

## Results

[Full inventory: docs/data-inventory.md](../data-inventory.md)

### Key findings

**Finding 1: Authority is not automatically known**

Ops SOPs (Tom is named), finance/rate cards (Omar TBD), sales account data (lead TBD), support tickets (export date unknown). Rate card lookup must stay out of the first slice until Omar confirms authority. First slice covers ops SOPs only; second slice requires explicit authority confirmation per source.

**Finding 2: Permission boundaries depend on identity design**

ACL exists in lab data, but production identity system is unconfirmed. Priya must access both ops and sales; Ana must never see legal. Fail-closed design (return nothing on ambiguous principal) is not tested. Lena must approve before pilot release; negative permission test is a release gate.

**Finding 3: Quality baseline is unknown for documents and exports**

PDF page extraction accuracy unknown; support tickets may contain personal data or missing resolutions; legal docs may contain sensitive content. Parsing spike required before pilot. Parsing failures must be explicit (error to user), not silent (dropped passages).

### Sample selection table

| Sample | Why it matters | Blocker or risk? | Reason |
|---|---|---|---|
| One current approved SOP | Pilot's main source | Blocker | Cannot answer policy questions without it |
| Superseded SOP version | Old guidance must not be served as current | Blocker | Serving stale policy is operational error |
| Duplicate bytes, different filenames | Same content stored twice | Risk | Inflates metrics; mitigated by deduplication |
| Spreadsheet rate card | Cell citation for finesse; rate errors have financial impact | Blocker | Citation accuracy non-negotiable for rates |
| Unsupported file format | Silent failure worse than explicit error | Risk | Complexity; mitigated by format spike |
| Oversized input (> 250 MB) | Parsing and embedding pipeline strain | Risk | Out-of-memory; mitigated by size checks |
| Prompt injection in PDF | Document text is untrusted; injection must not change behaviour | Blocker | Prompt injection vulnerability is release stop |
| Ana (sales only) asks for legal content | Permission enforcement critical; return nothing, not title/snippet | Blocker | Permission leak stops release (engagement charter) |

## Observations

**Source I would refuse to ingest today:** Finance/Rate Cards (shared drive, `finance/`).

**Why:** Omar has not confirmed who maintains the master rate card, who approves changes, or when the system tracks which version applied on a given date. Rate errors can cost thousands; without explicit owner approval and change history, rate-card answers cannot appear in the assistant without escalation. The rate-card question depends on three layers of authority that the ops-policy lookup does not: current account data from CRM (authority TBD), rate-card version tracking (not yet solved), and human or explicit approval (not yet granted). Discovery on rate cards needs to be a separate task because it requires tracing versions, finding change history, and pricing the cost of a wrong answer. Until Omar confirms authority and Lena approves financial-data access boundaries, rate cards stay out.

**What surprised me:** The difference between "can read" and "is authorised to use." The CRM team may technically be able to fetch shipment data, but ops has not approved whether the assistant may use customer account numbers, shipment contents, or any PII. The ACL addresses access control, but the approval dependency captures the distinction between technical feasibility and business authorisation. This distinction is essential for release gates.

**Follow-up:** The engagement charter names Lena as the security approver, but no identity system (staff directory, role mapping, group membership) is documented. Before any pilot release, we must map Priya, Ana, Tom, Lena, and Omar to production identities and test fail-closed logic (missing principal returns nothing, not an error or generic result).
