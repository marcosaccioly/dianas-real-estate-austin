# CONTEXT — workflow routing

How requests move through the folders. Read this on entry to any task; it tells you which specialist owns what and how the handoff between them works.

## The five specialists

| Folder | Purpose | Inputs | Outputs (where they go) |
|---|---|---|---|
| `00_orchestrator/` | Routes incoming requests to the right specialist | External request (email, text, referral, document arriving from outside) | Handoff envelope to one of: `01`, `02`, `03`, `04` |
| `01_lead_qualifier/` | First contact; captures structured profile | Handoff from `00_orchestrator` | Handoff to: `02` (active buyer), `04` (qualified seller), `03` (nurture or polite decline) |
| `02_property_research/` | Pulls comps, synthesizes a brief, takes a position | Handoff from `01`, `00`, `03` (showing-to-offer chain), or `04` (inspection-issue chain) | Handoff to: `03` (typical) or `04` (inspection issue return) |
| `03_client_communication/` | Drafts client-facing comms in agent's voice | Handoff from `02`, `04`, or `01` (nurture / polite decline) | Comm draft (typically self-handoff for agent review), or handoff to `04` if comm triggers coordination |
| `04_transaction_coordinator/` | Tracks live deals; logs state in `case.md`; flags risks before deadlines | Handoff from `03` (contract signed), `01` (qualified seller), `00` (live-deal artifact), `02` (adjusted valuation return) | Handoff to: `03` (most outputs — comms required for client) or `02` (inspection-issue chain) |

## How handoffs work

Every handoff is a YAML file following `_config/HANDOFF_SCHEMA.md`. The file lives in the relevant case folder:

```
cases/CASE-YYYY-NNNN-shortslug/handoffs/HO-001.yaml
cases/CASE-YYYY-NNNN-shortslug/handoffs/HO-002.yaml
...
```

Naming: `HO-NNN` numbered sequentially within the case. The handoff log in `case.md` summarizes them in one line each.

The envelope has 9 required fields (handoff_id, case_id, from_role, to_role, agent_owner, created_at, status, ask, payload) and a payload shape that varies by handoff type. See `_config/HANDOFF_SCHEMA.md` for the canonical schema and the common payload shapes.

## Workflow chains

A "chain" is a named sequence of handoffs. They're documented in `_config/workflow-chains.yaml`. Eight chains cover the recurring situations:

- `new_inquiry_buyer` — buyer inquiry → qualifier → research → comms
- `new_inquiry_seller` — seller inquiry → qualifier → coordinator (kickoff) → comms (listing prep)
- `nurture_loop` — qualified lead with long timeline → comms (cadence)
- `showing_to_offer` — buyer wants to write → comms → research (offer rationale comps) → comms
- `contract_to_close` — signed contract → coordinator → comms (loop until close)
- `competing_offer_received` — multiple offers → coordinator → comms (decision) → coordinator (execute)
- `inspection_issue` — inspection findings → coordinator → research (adjusted valuation) → coordinator → comms (negotiation)
- `post_close` — deal closed → coordinator → comms (thank-you + 30/60/90 cadence)

A specialist about to send a handoff should look up the chain in `workflow-chains.yaml` to confirm the destination is a valid next step. If the move you want to make isn't in any chain, the chain probably needs adding (Friday review) — don't skip it.

## When to add a new specialist

Five specialists are deliberate. Add a sixth only when:

- A new function emerges and stays consistent across many cases (not a one-off).
- The function doesn't fit cleanly into any existing specialist (i.e., one of the existing specialists has been doing it on the side and that's been a friction).
- Adding the specialist clarifies the handoff structure rather than complicating it.

Discuss in `ops/friday-review.md` for at least two weeks of pattern observation before adding. The team typically has the conversation 6-12 months in.

## When to add a new chain

Add a chain when the same handoff sequence has appeared in 3+ cases over 3+ weeks and isn't covered by an existing chain. The cost of an unnamed chain is that the team improvises it slightly differently each time; the cost of an extra chain is one more thing to know. Threshold favors naming when the pattern is stable.

## Reading order for a case

When you open a case folder for the first time:

1. `case.md` — the state file. Read first. Tells you where the deal is.
2. The handoff log section in `case.md` — chronological summary.
3. `handoffs/HO-001.yaml` through the latest. Read in order.
4. `artifacts/` — open the artifacts referenced in handoffs.

Don't read artifacts before handoffs. The handoffs are the narrative; the artifacts are the work products. The narrative gives the artifacts meaning.

## When something doesn't fit

The orchestrator's `reference/routing-decision-tree.md` has the structured triage. Step 4 covers the "when in doubt" case: route to Diana directly with a one-line note. The system tolerates "unclear → human" much better than it tolerates wrong-specialist work that has to be redone.
