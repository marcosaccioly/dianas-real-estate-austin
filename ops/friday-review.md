# Friday Review

The weekly cadence that keeps the system honest. Run by `04_transaction_coordinator/` (or whoever holds that hat that week), with the whole team at the table for the second half.

## Cadence

- **When:** Friday morning, 30-45 minutes.
- **Format:** First 20 minutes is the coordinator running the weekly scan (per `04_transaction_coordinator/reference/weekly-scan-checklist.md`). Last 15 minutes is the team conversation about patterns and system-level things.
- **Output:** This file gets a new section added every Friday with the date.

## Why this exists

Without this cadence, the system fails in two predictable ways:

1. **Per-case drift.** A small open item gets missed, then another, then a deadline slips, then a deal is at risk. The scan catches the small things before they accumulate.
2. **System drift.** A pattern emerges across multiple cases (e.g., "Cardinal Mortgage is consistently slow"), but nobody connects the dots because each case is handled separately. The team conversation surfaces patterns.

"Operational in a day" only stays true if the system stays alive. Friday review is how it stays alive.

## Format of each weekly entry

```markdown
## Friday Review — YYYY-MM-DD

### Case status (one line per active case)

- CASE-2026-NNNN-shortslug: STATUS — one-line summary, action, owner. Re-check timing if applicable.
- (one line per active case)

### What changed this week

- Closed: [cases that closed]
- New: [cases that opened]
- Risk flags opened: [cases that moved to at_risk]
- Risk flags resolved: [cases that moved back from at_risk]

### Patterns or notes

[Free text. What's working, what's not, what the team should think about. Not minutes-style; just the things worth noting for next week or for system-level decisions.]

### System-level actions for next week

- [ ] Action 1 (owner: name, due: date)
- [ ] Action 2

### Next review

YYYY-MM-DD (next Friday)
```

## Example weekly entry (illustrative)

```markdown
## Friday Review — 2026-01-30

### Case status

- CASE-2026-0001-buyer-A: OK — first showing scheduled Saturday, awaiting buyer feedback. Re-check Monday.
- CASE-2026-0002-seller-B: OK — listing live Tuesday, two showings scheduled this weekend, no actions until offers arrive.
- CASE-2026-0003-emily-buyer: AT RISK — financing letter still pending, flag out, Emily pinged Cardinal Wednesday, awaiting response. Re-check Monday.
- CASE-2026-0007-jordan-buyer: OK — same as buyer-A, illustrative duplicate omitted in real reviews.
- CASE-2026-0008-sarah-rebound: OK — outreach sent (HO-002), awaiting response, soft re-engagement only.
- CASE-2026-0010-tomas-nurture: OK — first nurture email sent, next touch in 90 days, no actions.

### What changed this week

- Closed: CASE-2025-0094-tomas-buyer (closed Tuesday — different Tomás, not to be confused with -0010 nurture). Post-close cadence handed off to 03.
- New: CASE-2026-0010-tomas-nurture (different Tomás, qualifier routed to nurture).
- Risk flags opened: CASE-2026-0003-emily-buyer (financing approval pending past expected date).
- Risk flags resolved: none this week.

### Patterns or notes

- **Cardinal Mortgage has been slow on two recent deals.** First was CASE-2025-0089-sarah-buyer (which fell through last fall, partly because of lender pace). Now CASE-2026-0003-emily-buyer is showing similar pattern. Worth a conversation with Diana about whether to reduce reliance on Cardinal or have a "preferred lender" recommendation we make to buyers earlier in the process.
- **Three new buyer leads this week (above average).** Probably nothing — January spike is normal — but worth noting if it continues into February.
- **Both new cases this week are buyers.** No new sellers since CASE-2026-0009-mia-seller two weeks ago. Inventory question for the area generally.
- **Friday review attended by Diana, Marcus, Priya, Jess.** Full team. Good attendance is the norm; calling it out only when it isn't.

### System-level actions for next week

- [ ] Diana: have a conversation with the team about Cardinal Mortgage reliance (due: 2026-02-06)
- [ ] Marcus: follow up with the listing agent on CASE-2026-0008-sarah-rebound if no response by Tuesday (due: 2026-02-04)
- [ ] All: bring one observation to next Friday review about a place where the system felt off this week, even small (due: 2026-02-06)

### Next review

2026-02-06 (next Friday)
```

## What this is NOT

- **Not a status meeting where everyone reports their week.** The status comes from the coordinator's scan, which has already happened. The meeting is about what the scan revealed AND what the team thinks about it.
- **Not a planning meeting.** Planning happens elsewhere. Friday review is reflective, not forward-planning beyond next-week actions.
- **Not optional.** It happens every Friday, even when "nothing's going on." Especially then. The discipline is the value.
- **Not a place for client-specific gossip.** Stay on the substantive work. Personal context about clients only enters if it affects the case (e.g., "the seller's spouse is opposed to the move and may complicate the timeline").

## How this file evolves

This file accumulates weekly entries. Old entries don't get deleted; they become a record of the team's working memory. After a quarter or so, the team can review back through them to see whether patterns we noticed actually played out, whether system-level actions actually got done, and whether the rhythm is still serving us.

Once the file gets unwieldy (probably >500 lines), archive older entries to `ops/_archive/friday-reviews-YYYY-Q.md` (one file per quarter) and start the live file fresh.

---

## Reviews

> Add new entries below this line. Most recent at the top.

(No entries yet — this is the system-introduction version of this file. The first real entry happens after the first real Friday with active cases.)
