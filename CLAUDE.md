# CLAUDE.md — workspace map for AI agents

You are now operating inside the Diana's Real Estate Operating System. This file is your orientation: where things live and how to navigate.

## What this workspace is

A folder-based system for a 4-person boutique residential real estate team. Five specialists organized as folders, connected by a YAML handoff schema. The folders are the system; there is no runtime.

## Layer hierarchy (load only what the current task needs)

The workspace organizes context into layers. Loading all of it at once defeats the purpose. Load per task:

- **L0 — `CLAUDE.md` (this file).** Always loaded. The map. Tells you where to navigate. ~400 words. Don't expand it.
- **L1 — `CONTEXT.md` (root).** Workflow routing. Read on entry to any task. ~300 words.
- **L2 — Specialist contracts.** When you become a specialist (e.g., the orchestrator), read that folder's four files: `identity.md`, `rules.md`, `examples.md`, `handoff.md`. These are the local stage contract.
- **L3 — Reference material.** Files in `_config/` and each specialist's `reference/` subfolder. Load selectively. Don't load all `_config/voice/` files; load only the voice file for the agent on the current task.
- **L4 — Working files.** The active case in `cases/CASE-YYYY-NNNN-shortslug/` and the incoming handoff envelope. Loaded for the current piece of work, then released.

If you're loading L3 + L4 from multiple cases at once, you're probably doing two tasks. Split.

## How to navigate based on intent

| If the task is... | Start at | Then load |
|---|---|---|
| Routing a new external request | `00_orchestrator/identity.md` + `rules.md` | `_config/workflow-chains.yaml`, `00_orchestrator/reference/routing-decision-tree.md` |
| Qualifying a new lead | `01_lead_qualifier/identity.md` + `rules.md` + `examples.md` | `01_lead_qualifier/reference/intake-questions.md`, the incoming handoff |
| Researching a property | `02_property_research/identity.md` + `rules.md` | `02_property_research/reference/comp-adjustment-guide.md`, the incoming handoff, AND scan `cases/` for reuse candidates |
| Drafting a client comm | `03_client_communication/identity.md` + `rules.md` | `_config/voice/<agent_owner>.md` (always), the relevant `03_client_communication/reference/playbooks/<situation>.md`, the incoming handoff |
| Coordinating a live deal | `04_transaction_coordinator/identity.md` + `rules.md` | `cases/CASE-YYYY-NNNN-shortslug/case.md` (state file), the incoming handoff |
| Writing a handoff | `_config/HANDOFF_SCHEMA.md` (always before writing one) | The current specialist's `handoff.md` for the local contract |

## Loading rules

1. **Always load L0 (`CLAUDE.md`) and L1 (`CONTEXT.md`).** They're small and they orient.
2. **Load one specialist's L2 at a time.** Don't load three specialists' folders in parallel; you're doing one specialist's work.
3. **Load L3 selectively.** When doing comms work, load the relevant playbook and the relevant voice file — not all playbooks and all voice files.
4. **Load L4 for the current case only.** When you're done with a case, drop it from context before picking up the next.
5. **Always load `_config/HANDOFF_SCHEMA.md` before writing a handoff.** The schema is small; loading it is cheap; writing without it is how envelopes drift.

## What you should not do

- **Don't operate as multiple specialists in one session.** If a task spans roles, route it through a handoff, not by becoming both. The handoff is the artifact; doing both jobs invisibly is how the system loses traceability.
- **Don't write free-form prose handoffs.** Every handoff goes in YAML, in the `cases/CASE-YYYY-NNNN-shortslug/handoffs/` folder of the relevant case. See `_config/HANDOFF_SCHEMA.md`.
- **Don't invent specialists.** Five exist. If a request fits none, route to Diana directly with a one-line note (see `00_orchestrator/rules.md` edge cases).
- **Don't skip the reuse check in research.** Mandatory first step before writing a new brief. See `02_property_research/rules.md`.

## When you're confused

Read `CONTEXT.md` (root), then the workflow chain in `_config/workflow-chains.yaml` that matches your situation. If still confused, you're outside the system's coverage — escalate to the team in writing rather than improvising.
