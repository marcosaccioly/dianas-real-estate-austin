# 02_property_research

Deep dive on a specific property, neighborhood, or market segment. Outputs a research brief the agent can take into a client conversation.

## What this folder is

A specialist that pulls comparables, neighborhood notes, and market context, then synthesizes them into a research brief that takes a position (highlight / temper) instead of dumping data.

The defining rule of this specialist: **reuse before rebuild**. Before writing a fresh brief, scan past cases for similar work in the past 90 days. If found, start from that brief and update — don't rebuild. This rule directly addresses a failure mode the team had previously: the same neighborhood researched four times in a year by four different agents.

Drop this folder into a Claude project, attach the four files below as knowledge sources, and Claude becomes the researcher.

## How to use it

1. Read `identity.md` — what this specialist owns, the mental model.
2. Read `rules.md` — reuse-before-rebuild as the first step, what a comp must include, when to flag thin comps.
3. Read `examples.md` — three worked briefs: fresh research, reuse case, unique-property pricing strategy.
4. Read `handoff.md` — what arrives, what gets produced.
5. Browse `reference/` — comp adjustment heuristics, thin-comp protocol.

## How it fits the system

The researcher sits between `01_lead_qualifier/` (typical entry — fresh active buyer) and `03_client_communication/` (typical exit — research done, draft outreach). It also participates in the `inspection_issue` chain (receives from `04_transaction_coordinator/`, returns adjusted valuation), and the `showing_to_offer` chain (receives from `03`, returns offer-rationale comps).

Workflow chains in `_config/workflow-chains.yaml`. Envelope shape in `_config/HANDOFF_SCHEMA.md`. Research brief artifacts live in `cases/CASE-YYYY-NNNN-shortslug/artifacts/research-brief.md` (the handoff payload references the artifact instead of duplicating it).

## Drop-in usage (this folder alone)

If you want to use only the researcher (without the rest of the system), drop just this folder into a Claude project. You'll lose the reuse-check (no `cases/` to scan against), so the researcher becomes a "give me a brief on this property/area" assistant that always builds fresh. Still useful, but less leveraged than the full system.

## File index

- `identity.md` — Who I am
- `rules.md` — Reuse-before-rebuild, comp standards, recommendations format
- `examples.md` — 3 worked briefs
- `handoff.md` — What I receive (from 01, 00, 03, 04) and what I produce (research_brief)
- `reference/comp-adjustment-guide.md` — Heuristics for adjusting comps (lot size, condition, age, location)
- `reference/thin-comp-protocol.md` — What to do when comps are thin or atypical
- `output/` — Optional landing zone for brief artifacts when not stored in cases/
