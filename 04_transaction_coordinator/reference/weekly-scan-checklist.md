# Weekly Scan Checklist

The Friday scan is the system's heartbeat. Skipping it once is how the system fails — the smooth deals stay smooth because the scan catches the small thing that could have grown.

This checklist is run every Friday morning across every active case. Output goes into `ops/friday-review.md` (or its weekly equivalent).

## Scan procedure

For every case in `cases/` with status `active` or `at_risk`:

### 1. Open the case file

Read `cases/CASE-YYYY-NNNN-shortslug/case.md`. Look at:
- Current status (active / at_risk / blocked / closed)
- Key dates section
- Open items section
- Last entry in handoff log

### 2. Run the 5 questions

For each case, answer these in writing:

1. **What's due in the next 7 days?**
   - List every key date or open item with a deadline within 7 calendar days.
   - For each, who's responsible, and have they been pinged this week?

2. **What's overdue?**
   - List every key date or open item past its deadline.
   - For each, what's the mitigation, and has a `risk_flag` already gone out?

3. **What's blocked?**
   - List every open item that can't move forward without a third party (lender, inspector, title, counterparty).
   - For each, when was the last contact, and what's the next escalation step?

4. **What changed since last week?**
   - New handoffs, new documents, status transitions.
   - Especially: any new risks introduced or any previously-flagged risks resolved.

5. **What's the gut check?**
   - Quick-pulse on the deal's overall health, separate from the structured items above.
   - "Feels off" is data — note it. Often the gut catches what the checklist misses.

### 3. Decide actions

For each case, the scan ends with one of three states:

- **Healthy.** No action needed. Note "OK" in the friday-review.
- **Needs attention.** A specific action is needed this week. Open a handoff or flag in the friday-review with the action and owner.
- **At risk.** Already flagged via `risk_flag`. Confirm the flag is being addressed; if not, escalate.

## What goes in friday-review.md

Run the scan, then write a one-line status per case in `ops/friday-review.md` for the week:

```markdown
## Friday Review — 2026-01-30

- CASE-2026-0003-emily-buyer: AT RISK — financing letter still pending, flag out, Emily pinged Cardinal Wednesday, awaiting response. Re-check Monday.
- CASE-2026-0007-jordan-buyer: OK — first showing scheduled Saturday, comm out, no actions this week.
- CASE-2026-0009-mia-seller: OK — listing live Tuesday, two showings scheduled this weekend, no actions until offers come in.
- CASE-2026-0008-sarah-rebound: OK — outreach sent, awaiting response, soft re-engagement only.

## What changed this week
- Closed: CASE-2025-0094-tomas-buyer (closed Tuesday, post-close cadence handed off to 03)
- New: CASE-2026-0010-tomas-nurture (different Tomás, qualifier routed to nurture)
- Risk flag opened: CASE-2026-0003-emily-buyer financing

## Patterns or notes
- Three new buyer leads this week (above average)
- Two closed deals — Q1 pace is on target
- Cardinal Mortgage has been slow on two recent deals — worth a conversation about whether to reduce reliance
```

## What you do NOT do during the scan

- **Don't take action mid-scan.** Capture what needs action; do the actions after the scan completes. Otherwise the scan never finishes and cases get missed.
- **Don't skip cases that "look fine."** Looking fine is what the scan is for. The scan is the verification, not the decision.
- **Don't merge the scan with the actual coordinator daily work.** The scan is a separate, dedicated time block. 30-45 minutes for 8-12 active cases. Don't squeeze it between other tasks.
- **Don't do the scan on Monday.** Friday is the convention because:
  - The week's events are fresh.
  - Action items can be addressed before the weekend or queued for Monday with full context.
  - The team can use the friday-review in their Monday standup if they hold one.

If Friday genuinely doesn't work (holidays, conferences), shift to Thursday late-day. Don't push to Monday.

## When the scan reveals a structural problem

If the same kind of issue surfaces in multiple cases over multiple weeks (e.g., "we keep losing track of which lender milestone is current"), it's not a per-case problem. It's a system problem. Flag it for `ops/friday-review.md` and discuss with the team — usually the fix is a change to `_config/quality-standards.md`, the addition of a playbook, or a refinement of `case.md` template.

The scan exists to surface both per-case risks and system-level patterns. Both matter.
