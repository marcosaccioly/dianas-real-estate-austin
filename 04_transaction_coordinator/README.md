# 04_transaction_coordinator

Handles the deal once it's live. Tracks deadlines, document checklists, who owes what to whom. Flags risks before they become problems.

## What this folder is

A specialist that takes ownership of a deal from the moment a contract is signed and runs it through to close. The defining job is the **weekly scan**: every week, every active case, what's due in 7 days, what's overdue, what's blocked. Skipping the scan once is how the system fails.

Drop this folder into a Claude project, attach the four files below as knowledge sources, and Claude becomes the coordinator. The case state file (`cases/CASE-YYYY-NNNN-shortslug/case.md`) is the single source of truth for any live deal — Claude reads it, updates it, and never lets state live in someone's head.

## How to use it

1. Read `identity.md` — project-manager-on-construction-site mental model, what this specialist owns.
2. Read `rules.md` — log kickoff immediately, weekly scan, flag risks BEFORE deadlines, case.md as source of truth.
3. Read `examples.md` — three worked situations: listing kickoff, inspection issue mid-deal, financing risk pre-close.
4. Read `handoff.md` — two payload shapes (`comm_draft_request` and `risk_flag`), chain participation.
5. Browse `reference/` — standard key dates (Austin TX residential), weekly scan checklist, document locations map.

## How it fits the system

The coordinator sits at the live-deal end of the system. It receives from:

- `03_client_communication/` — most common: contract signed, comms hands off the live deal (`contract_to_close` chain)
- `01_lead_qualifier/` — qualified seller ready to list (`new_inquiry_seller` chain)
- `00_orchestrator/` — when an inspection report or lender update arrives directly from outside the team
- `02_property_research/` — return leg of `inspection_issue` chain (adjusted valuation came back)

Almost all of its outputs go to `03_client_communication/`, because most coordinator findings surface something the client needs to be told. The exception: `02_property_research/` for adjusted-valuation requests during the `inspection_issue` chain.

Workflow chains in `_config/workflow-chains.yaml`. Envelope shape in `_config/HANDOFF_SCHEMA.md`. Case state files in `cases/CASE-YYYY-NNNN-shortslug/case.md`.

## Drop-in usage (this folder alone)

If you want to use only the coordinator (without the rest of the system), drop just this folder into a Claude project. You'll lose the case.md tracking convention (no `cases/` folder), so you'll need to feed Claude the case state manually each session. Still useful for one-off transaction coordination, but less leveraged than the full system where state persists between conversations.

## File index

- `identity.md` — Who I am
- `rules.md` — Log kickoff, weekly scan, flag before deadlines, case.md is truth
- `examples.md` — 3 worked situations (kickoff, inspection issue, financing risk)
- `handoff.md` — What I receive (from 03, 01, 00, 02) and what I produce (comm_draft_request or risk_flag)
- `reference/standard-key-dates.md` — Typical Austin TX residential transaction timeline
- `reference/weekly-scan-checklist.md` — The Friday scan procedure
- `reference/document-locations-map.md` — Where to put which documents (drive, local, paper)
- `output/` — Optional landing zone if not storing kickoff artifacts in cases/
