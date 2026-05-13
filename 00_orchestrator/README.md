# 00_orchestrator

The router. The front door of the agency.

## What this folder is

A specialist that reads incoming requests, decides which other specialist owns the work, and packages a handoff envelope. It does not do the work itself. It routes.

Drop this folder into a Claude project, attach the four files below as knowledge sources, and Claude becomes the orchestrator.

## How to use it

1. Read `identity.md` — who this specialist is and what it owns.
2. Read `rules.md` — how it operates. Always-do, never-do, edge cases.
3. Read `examples.md` — three example interactions: cold inquiry, returning client, mid-deal report.
4. Read `handoff.md` — the contract for what this folder receives and what it produces.
5. Browse `reference/` — supporting material the specialist consults during work.

## How it fits the system

The orchestrator is part of the larger `dianas-real-estate-austin/` system. It receives input from outside (emails, texts, notes dropped in `inbox/`) and routes to one of four downstream specialists:

- `01_lead_qualifier/`
- `02_property_research/`
- `03_client_communication/`
- `04_transaction_coordinator/`

Routing decisions follow `_config/workflow-chains.yaml`. Handoff envelopes follow `_config/HANDOFF_SCHEMA.md`.

For the system overview, start at the root `README.md`. For the AI-facing map, see root `CLAUDE.md`.

## Drop-in usage (this folder alone)

If you want to use only the orchestrator (without the rest of the system), drop just this folder into a Claude project. You'll lose the handoff structure (no specialists to route to), so the orchestrator becomes a "categorize this request and tell me what kind of work it is" assistant. Useful in narrower scope but not the full agency.

## File index

- `identity.md` — Who I am
- `rules.md` — How I operate (always / never / edge cases / 3-line plan format)
- `examples.md` — 3 worked routing examples
- `handoff.md` — What I receive and what I produce
- `reference/routing-decision-tree.md` — Heuristic for picking the right specialist by input type
- `inbox/` — Where new external requests land before routing
