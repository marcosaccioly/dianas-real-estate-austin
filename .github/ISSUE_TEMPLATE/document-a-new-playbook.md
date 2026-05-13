---
name: Document a new playbook
about: Propose adding a new playbook for a recurring situation in client comms (or another specialist's reference set)
title: "[Playbook] <short name for the situation>"
labels: ["playbook", "discussion"]
---

## What situation is this playbook for?

Describe the recurring situation in one sentence. Be specific:

- Not: "when buyers are confused"
- But: "when a buyer requests substantial price reduction during inspection contingency without inspection findings warranting it"

The more specific the situation, the more useful the playbook.

## Where would the playbook live?

Most playbooks live in `03_client_communication/reference/playbooks/`. Some live in other specialists' reference sets:

- `01_lead_qualifier/reference/` for intake patterns
- `02_property_research/reference/` for research situations
- `04_transaction_coordinator/reference/` for coordination situations
- `_config/` for cross-specialist policies

Indicate which.

## Pattern evidence

A new playbook is justified when:

- The situation has appeared in 3+ cases over the past 6 months.
- Each time, the team improvised slightly differently, and at least one of those improvisations was worse than the others.
- Codifying the response would save the team from re-deciding next time.

Reference cases:

- `cases/CASE-XXXX-NNNN-shortslug/` — what happened, what was the response, what worked / didn't
- `cases/CASE-XXXX-NNNN-shortslug/` — same
- `cases/CASE-XXXX-NNNN-shortslug/` — same

If you can reference one or two cases but not three, log the observation in `ops/friday-review.md` and watch for the third occurrence before opening this issue.

## Proposed playbook structure

Most playbooks follow this structure (see `03_client_communication/reference/playbooks/missed-showing.md` as an example):

- **Principle** — the one-or-two-sentence frame
- **Do** — what to always include in the response
- **Don't** — what to always avoid
- **Example phrasing(s)** — one or more concrete drafts
- **Edge cases** — variations and how to handle them

Sketch the principle and the do/don't lists in this issue. Full example phrasings come during the actual playbook writing.

### Principle

[One or two sentences.]

### Do

- [item]
- [item]

### Don't

- [item]
- [item]

### Edge cases that come to mind

- [item]
- [item]

## Decision tracker

Discussed in friday-review on YYYY-MM-DD. Decision: [accept | revise | postpone | reject]. If accepted: who is writing the playbook, by when. After writing, the playbook gets a one-time review at the next friday-review.
