# START HERE

One-page navigation. Use this when you know what you're trying to do but not where it lives.

This file is a map, not a source of truth. Every row points to the canonical file that owns the answer. Edit those, not this.

> Three other entry files exist and they each have a different job:
> - **`README.md`** — what the system *is* (for clients, new hires, evaluators).
> - **`CLAUDE.md`** — how to load context as an AI agent.
> - **`CONTEXT.md`** — how requests flow between specialists.
> - **`START_HERE.md`** (this file) — task-based lookup. "I need to do X, where do I go?"

## I need to...

| Task | Go to | Why |
|---|---|---|
| Try the system end-to-end before trusting it | [`cases/CASE-2026-0003-skeleton/WALKTHROUGH.md`](cases/CASE-2026-0003-skeleton/WALKTHROUGH.md) | Empty case + guided walk. Forces you through orchestrator → qualifier → comms yourself. |
| Onboard on day one | [`ops/new-hire-day-one.md`](ops/new-hire-day-one.md) | Hour-by-hour curriculum. |
| Route a new inquiry | [`00_orchestrator/rules.md`](00_orchestrator/rules.md) + [`00_orchestrator/reference/routing-decision-tree.md`](00_orchestrator/reference/routing-decision-tree.md) | Decision tree first, rules second. |
| Qualify a new lead | [`01_lead_qualifier/rules.md`](01_lead_qualifier/rules.md) + [`01_lead_qualifier/reference/intake-questions.md`](01_lead_qualifier/reference/intake-questions.md) | Intake-questions is the canonical question set. |
| Research a property | [`02_property_research/rules.md`](02_property_research/rules.md) + [`02_property_research/reference/comp-adjustment-guide.md`](02_property_research/reference/comp-adjustment-guide.md) | Scan `cases/` for reuse before anything. |
| Draft a client comm | [`03_client_communication/rules.md`](03_client_communication/rules.md) + the matching playbook in [`03_client_communication/reference/playbooks/`](03_client_communication/reference/playbooks/) + the agent's [`_config/voice/<agent>.md`](_config/voice/) | Voice file is per-human, not per-role. |
| Coordinate a live deal | [`04_transaction_coordinator/rules.md`](04_transaction_coordinator/rules.md) + the deal's `cases/CASE-*/case.md` | `case.md` is the source of truth for state. |
| Write a handoff | [`_config/HANDOFF_SCHEMA.md`](_config/HANDOFF_SCHEMA.md) + the sender's specialist `handoff.md` | Schema first; specialist contract second. |
| Confirm a destination is a valid next step | [`_config/workflow-chains.yaml`](_config/workflow-chains.yaml) | If the move isn't in any chain, don't make it — add the chain at Friday review. |
| Know what "good" looks like | [`_config/quality-standards.md`](_config/quality-standards.md) | One file, one bar per output type. |
| See voice patterns to avoid in comms | [`03_client_communication/reference/ai-voice-patterns-to-avoid.md`](03_client_communication/reference/ai-voice-patterns-to-avoid.md) | If a draft sounds like an AI, this is why. |
| Find the playbook for a common situation | [`03_client_communication/reference/playbooks/`](03_client_communication/reference/playbooks/) — competing-offer, financing-delay, inspection-issue, missed-showing, polite-decline, post-close-cadence | One file per recurring situation. |
| Run weekly review | [`ops/friday-review.md`](ops/friday-review.md) | Cadence is the system. Skipping a Friday is how systems die. |
| Start a new case from scratch | Copy [`_templates/case-template/`](_templates/case-template/) → `cases/CASE-YYYY-NNNN-shortslug/` | Numbering is sequential within the year. |
| Write a new handoff from scratch | Copy [`_templates/handoff-template.yaml`](_templates/handoff-template.yaml) → `cases/CASE-*/handoffs/HO-NNN.yaml` | Increment within the case. |
| Propose a new specialist, playbook, or schema change | [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Three templates: add-a-specialist, document-a-new-playbook, refine-a-handoff. |

## The five specialists, at a glance

```
                          external request
                                │
                                ▼
                        ┌───────────────┐
                        │ 00 ORCHESTR.  │  routes to the right specialist
                        └───────┬───────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│ 01 QUALIFIER  │       │ 02 RESEARCH   │       │ 04 COORDINATOR│
│ first contact │       │ comps & brief │       │ live deal     │
└───────┬───────┘       └───────┬───────┘       └───────┬───────┘
        │                       │                       │
        └───────────────┬───────┴───────┬───────────────┘
                        ▼               ▼
                ┌───────────────────────────────┐
                │     03 CLIENT COMMUNICATION   │
                │     drafts in agent's voice   │
                └───────────────────────────────┘
```

## The 8 chains, visualized

A chain is a named sequence of handoffs for a recurring situation. Canonical definitions in [`_config/workflow-chains.yaml`](_config/workflow-chains.yaml).

```
new_inquiry_buyer       00 ──▶ 01 ──▶ 02 ──▶ 03
new_inquiry_seller      00 ──▶ 01 ──▶ 04 ──▶ 03
nurture_loop                   01 ──▶ 03                    (timeline > 6 months)
showing_to_offer                      02 ◀──▶ 03            (buyer wants comps for offer)
contract_to_close                            03 ──▶ 04 ◀──▶ 03   (loop until close)
competing_offer_received                     04 ──▶ 03 ──▶ 04
inspection_issue                      02 ◀── 04 ──▶ 03
post_close                                   04 ──▶ 03
```

If the move you want to make isn't in any chain, you're either improvising (don't) or finding a real gap (raise it at Friday review).

## Five things that don't change

1. **The handoff is the contract.** YAML envelope, 9 required fields, one ask. Prose handoffs are how work gets lost. → [`_config/HANDOFF_SCHEMA.md`](_config/HANDOFF_SCHEMA.md)
2. **Reuse before rebuild in research.** Scan `cases/` for similar work in the past 90 days before opening a new brief. → [`02_property_research/rules.md`](02_property_research/rules.md)
3. **Voice files are per human, not per role.** A comm draft has someone's name on it; the voice file is for that person. → [`_config/voice/`](_config/voice/)
4. **Friday review is non-negotiable.** Weekly scan + system-level conversation. The system only stays alive with this cadence. → [`ops/friday-review.md`](ops/friday-review.md)
5. **When in doubt, route to a human with one line.** The system tolerates "unclear → ask Diana" much better than wrong-specialist work that has to be redone. → [`00_orchestrator/rules.md`](00_orchestrator/rules.md)

## Glossary

Quick lookup for terms that show up everywhere. Definitions are short on purpose; canonical detail lives in the linked files.

| Term | Means | Defined in |
|---|---|---|
| **Specialist** | One of the five folder-roles (00–04). A *domain of responsibility*, not a person. | `CONTEXT.md` |
| **Case** | A single deal. Folder `cases/CASE-YYYY-NNNN-shortslug/` with its own state file, handoffs, and artifacts. | `_templates/case-template/` |
| **Handoff** | A YAML envelope passed between specialists. The unit of work transfer. | `_config/HANDOFF_SCHEMA.md` |
| **Chain** | A named sequence of handoffs for a recurring situation (e.g., `new_inquiry_buyer`). | `_config/workflow-chains.yaml` |
| **Payload** | The structured object inside a handoff. Shape varies by handoff type (`qualified_lead`, `research_brief`, `comm_draft_request`, `transaction_kickoff`, `risk_flag`). | `_config/HANDOFF_SCHEMA.md` |
| **agent_owner** | The human whose name is on a handoff. Matches a file in `_config/voice/`. | `_config/HANDOFF_SCHEMA.md` |
| **Reuse-before-rebuild** | Research must scan past cases before producing a new brief. | `02_property_research/rules.md` |
| **Self-handoff** | A handoff from a specialist to itself, usually for agent review of a draft. | `03_client_communication/handoff.md` |

## If you're confused

You're probably outside the system's coverage. Read [`CONTEXT.md`](CONTEXT.md) for the workflow routing, scan [`_config/workflow-chains.yaml`](_config/workflow-chains.yaml) for a matching chain, and if nothing fits — route to Diana directly with one line. That's the designed escape hatch, not a failure.
