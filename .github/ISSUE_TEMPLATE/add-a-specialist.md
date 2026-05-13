---
name: Add a specialist
about: Propose adding a new specialist folder to the system
title: "[Specialist] <short name for the proposed specialist>"
labels: ["specialist", "discussion"]
---

## What function is this specialist for?

Describe in one sentence the specific function this specialist would own. Be concrete: not "marketing" but "drafts and schedules listing-launch social posts."

## Why doesn't this fit an existing specialist?

For each of the five existing specialists, briefly explain why this work doesn't belong there:

- `00_orchestrator/` —
- `01_lead_qualifier/` —
- `02_property_research/` —
- `03_client_communication/` —
- `04_transaction_coordinator/` —

If you're stretching to find reasons, the work probably does belong in one of them.

## What handoffs would this specialist receive and produce?

- Receives from: [which existing specialists, in what situations]
- Produces to: [which existing specialists, in what situations]
- Adds to which workflow chain(s) in `_config/workflow-chains.yaml`

If adding this specialist requires creating a new workflow chain that doesn't currently exist, describe it.

## Pattern evidence

Per `CONTEXT.md`, a new specialist is added when:

- A new function emerges and stays consistent across many cases (not a one-off).
- The function doesn't fit cleanly into any existing specialist.
- Adding the specialist clarifies the handoff structure rather than complicating it.

Reference 3+ cases over 3+ weeks where this work has been showing up informally and creating friction. Without that evidence, the issue is probably premature — log the observation in `ops/friday-review.md` first and watch for two more weeks before opening this issue.

## Cases referenced (3+)

- `cases/CASE-XXXX-NNNN-shortslug/` — what happened, why it didn't fit existing specialists
- `cases/CASE-XXXX-NNNN-shortslug/` — same
- `cases/CASE-XXXX-NNNN-shortslug/` — same

## Proposed name and number

- Folder name: `0N_specialist_name/` (use the next available number)
- Identity (one sentence): "Who I am — what I own — what I don't own."

## Decision tracker

Discussed in friday-review on YYYY-MM-DD. Decision: [accept | revise | postpone | reject]. If accepted: who is implementing, by when.
