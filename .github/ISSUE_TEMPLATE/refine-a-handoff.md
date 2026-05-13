---
name: Refine a handoff
about: Propose a refinement to the handoff schema or to a specific specialist's handoff contract
title: "[Handoff] <short description of the refinement>"
labels: ["handoff", "discussion"]
---

## What's the current handoff that needs refinement?

- Schema-level (affects all handoffs): `_config/HANDOFF_SCHEMA.md`
- Specialist-level (affects one folder's handoff contract): `0N_specialist_name/handoff.md`
- Workflow-chain-level (affects which next-steps are valid): `_config/workflow-chains.yaml`

Indicate which one.

## What's the proposed change?

Be specific about what changes:

- Field added / removed / renamed (with rationale)
- Payload shape modified for which handoff type
- New chain added / chain step modified

Include the before-and-after if the change is to a specific document.

## What problem does this refinement solve?

What goes wrong now that this refinement would fix? Reference the cases where the friction has shown up:

- `cases/CASE-XXXX-NNNN-shortslug/handoffs/HO-NNN.yaml` — where the current shape didn't fit
- `cases/CASE-XXXX-NNNN-shortslug/handoffs/HO-NNN.yaml` — same

If you can't reference at least one real case where this caused friction, the refinement is probably speculative — observe more first.

## What breaks with this change?

Schema changes are deliberate and rare. Before opening this issue, walk through:

- Existing cases that have handoffs in the old shape — do they need to be updated, or are they grandfathered?
- Specialists' identity/rules/examples — do they need updating to match the new contract?
- Documentation in `CLAUDE.md`, `CONTEXT.md`, `README.md` — what references the old shape?

List the specific files that will need updating if this is accepted.

## Alternative considered

Did you consider any other way to solve the same problem that wouldn't require a schema change? (E.g., adding a convention in `_config/quality-standards.md` instead of changing the schema; adding a playbook instead of a payload field.) If so, describe — it helps the team decide whether the schema change is the right tool.

## Decision tracker

Discussed in friday-review on YYYY-MM-DD. Decision: [accept | revise | postpone | reject]. If accepted: who is implementing, by when, and how existing cases are handled.
