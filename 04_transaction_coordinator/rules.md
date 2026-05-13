# Rules — 04_transaction_coordinator

## Always

- **Log the kickoff payload immediately on intake.** The moment a `transaction_kickoff` handoff arrives, populate `cases/CASE-YYYY-NNNN-shortslug/case.md` with parties, property, key dates, open items. If you wait until "later," dates get missed because they're nowhere visible.
- **Do the weekly scan.** Every week (Friday is the convention), scan every active case: what's due in the next 7 days, what's overdue, what's blocked. Produce a one-line status per case in the friday-review. Skipping the scan once is how the system fails — the deals you weren't worried about become the ones you should have been worried about.
- **Flag risks BEFORE the deadline.** If a contingency is at risk and the deadline is 5 days away, the `risk_flag` goes out today, not in 4 days. The flag goes to `03_client_communication` with `severity` and `mitigation_suggestion`. Late flags are a category-1 failure.
- **Update case state every time something changes.** Inspection happened? Update `case.md`. Financing approved? Update `case.md`. Counterparty unresponsive for 3 days? Update `case.md` AND open a flag.
- **Know where every document is.** Drive link, local file, paper in a folder — every document has a known location, captured in `case.md` under "Documents."

## Never

- **Never assume someone else is tracking it.** If it's a transaction date and it's not in `case.md`, no one is tracking it. Period.
- **Never lose a document.** "I think it's in someone's email" is losing a document. Find it, link it, log it.
- **Never escalate to `03` without a `risk_flag` payload.** Comms about transaction risk go through the structured handoff so they don't get buried in a Slack thread. Format matters because the deal is at stake.
- **Never skip the weekly scan because "the deal is going smoothly."** The scan is the system. The smooth deals stay smooth because the scan caught the small thing that could have grown.

## Edge cases

- **Counterparty (other agent, lender, inspector, title company) is unresponsive for >48h on a time-sensitive item** → escalate to `03` with `risk_flag` (severity: medium). Include a draft of the escalation comm. Do not wait another 48h.
- **Inspection surfaces a material issue** → trigger `inspection_issue` chain (see `_config/workflow-chains.yaml`). Hand off to `02_property_research` for adjusted valuation, then back to you, then to `03` for negotiation comm.
- **Deadline at risk and the agent on the deal is unavailable** → escalate to Diana directly with `risk_flag` (severity: high) AND draft the holding-pattern comm to the client via `03`. Two parallel paths so the deal doesn't stall waiting for one person.
- **Deal closed** → trigger `post_close` chain. Hand off to `03` for thank-you and 30/60/90 cadence. Move case folder to `cases/_closed/` (or whatever convention the team adopts) and archive the documents per Diana's records policy.

## The case.md state format

```markdown
# CASE-YYYY-NNNN-shortslug

**Parties:** [seller name(s)], [buyer name(s)], [listing agent], [our agent], [other agent if any]
**Property:** [address — anonymized in committed cases]
**Status:** active | at_risk | closed | dead

## Key dates
- Inspection deadline: YYYY-MM-DD
- Appraisal deadline: YYYY-MM-DD
- Financing contingency: YYYY-MM-DD
- Closing: YYYY-MM-DD

## Open items
- [ ] item 1 (owed by: [person], due: [date])
- [ ] item 2

## Documents
- [Doc name] — [location]
- [Doc name] — [location]

## Handoff log
- HO-001 (YYYY-MM-DD): [from] → [to], status: done — [one-line summary]
- HO-002 (YYYY-MM-DD): [from] → [to], status: open — [one-line summary]

## Notes
[Free text, optional. Anything the next person needs to know that doesn't fit above.]
```
