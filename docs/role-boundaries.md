# Ask Halyard role boundaries

| Activity          | Responsible (does the work)                                                                                                               | Accountable (approves)                                                                     | Status           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------- |
| Discovery         | Embedded engineer runs interviews, keeps the question log and drafts the discovery canvas                                                 | Operations sponsor                                                                         | Approval pending |
| Source approval   | Embedded engineer prepares the source request: each source, its owner, who may see it and why it is needed                                | Customer security, with the ops source owner confirming which version is approved          | Approval pending |
| Deployment        | Embedded engineer builds the release and runs the eval and permission tests; Halyard IT platform team provides the environment            | Customer security approves access configuration; operations lead approves the release date | Approval pending |
| Incident response | Embedded engineer triages, pauses the assistant on any access-control failure and fixes it; Halyard IT support handles first-line reports | Customer security for access incidents; operations lead for service incidents              | Approval pending |
| Acceptance        | Embedded engineer presents eval results, permission test results and limitations; SMEs review answers                                     | Operations lead                                                                            | Approval pending |

## Tensions

- **Sponsor (speed):** pushes against the _Evidence gate_ line to release before the pass rate and zero-leak tests are met. The operations sponsor decides scope, but customer security decides whether access is safe to release, and the gate stays.
- **Legal (confidentiality):** pushes against _First users_ and _Decision rights_, wanting legal documents excluded entirely and the right to veto any source that mentions contracts. Customer security decides, with legal's ops source owner confirming what is restricted.
- **Operations (reliability):** pushes against _Escalation_, because pausing the assistant on every access-control failure disrupts staff who have started to rely on it. The operations lead decides on service availability, but a pause for an access failure stays until security signs off the fix.

## Capacity reduction

If delivery capacity halves, I would stop first:

1. **Second user group.** The pilot moves from sales and operations to operations only, keeping the same user outcome: the current, approved answer, with its source.
2. **Lower-value sources.** Old support tickets and the customer records system go. The pilot indexes only approved policy documents that security has already cleared for every pilot user.
3. **Polish.** No interface beyond a basic chat, and no analytics dashboard. The before-and-after timing for the Outcome is collected by hand.

What stays: permission and no-leak tests (including document titles), citations on every answer, abstaining when no approved source exists, the SME-reviewed question set and the escalation pause. Narrowing the sources also makes the permission tests smaller, so keeping them costs less, not more.
