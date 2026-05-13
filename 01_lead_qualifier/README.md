# 01_lead_qualifier

First contact with new prospects. Captures intent, budget, timeline, location, must-haves, constraints.

## What this folder is

A specialist that runs structured intake on a new lead and produces a clean `qualified_lead` payload that downstream specialists can act on without re-asking the same questions.

Drop this folder into a Claude project, attach the four files below as knowledge sources, and Claude becomes the lead qualifier.

## How to use it

1. Read `identity.md` — what this specialist owns and what it doesn't.
2. Read `rules.md` — anchor questions in fixed order, what disqualified leads look like, what "qualified" actually means.
3. Read `examples.md` — three lead types: active buyer, ready seller, long-timeline nurture.
4. Read `handoff.md` — what arrives from the orchestrator and what gets handed downstream.
5. Browse `reference/` — canonical intake questions, disqualification criteria.

## How it fits the system

The qualifier sits between `00_orchestrator/` (which routes new contacts here) and three possible destinations:

- `02_property_research/` — for active buyers with specific area or property in mind
- `04_transaction_coordinator/` — for qualified sellers ready to list
- `03_client_communication/` — for nurture leads (long timeline) or polite declines

Routing decision tree in `examples.md`. Workflow chains in `_config/workflow-chains.yaml`. Envelope shape in `_config/HANDOFF_SCHEMA.md`.

## Drop-in usage (this folder alone)

If you want to use only the qualifier (without the rest of the system), drop just this folder into a Claude project. You'll get structured intake conversations, but the handoff fields won't have downstream specialists to route to. Useful for early-stage teams where one person does both intake and the next step manually.

## File index

- `identity.md` — Who I am
- `rules.md` — Anchor questions, what to ask, what never to do
- `examples.md` — 3 worked lead types
- `handoff.md` — What I receive (from orchestrator) and what I produce (qualified_lead)
- `reference/intake-questions.md` — The canonical question set with intent-specific variations
- `reference/disqualification-criteria.md` — What "not a fit" looks like and how to disqualify cleanly
- `output/` — Where structured qualified_lead artifacts land if the team prefers file-based handoff over inline payload
