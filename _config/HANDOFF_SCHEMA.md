# Handoff Schema

The handoff is the contract between specialists. When the contract holds, the system holds.

This file defines the canonical envelope every handoff must use. Changes to this schema are deliberate and rare — if a real handoff doesn't fit, the schema needs updating, not the handoff.

## Why YAML, not prose

Handoffs in prose drift. One specialist says "qualified lead, $600K, looking south side, can move in 3 months" and the next has to parse it back into structure. YAML keeps the structure stable across handoffs and across people. A new team member reads three handoffs and knows the shape forever.

## The envelope

```yaml
handoff_id: HO-001                              # incremental within a case
case_id: CASE-2026-0001-buyer-A                 # CASE-YYYY-NNNN-shortslug
from_role: 01_lead_qualifier                    # one of the five specialist folders
to_role: 02_property_research                   # one of the five specialist folders
agent_owner: agent-priya                        # which human is on this; matches a file in _config/voice/
created_at: 2026-01-15                          # ISO date (YYYY-MM-DD)
status: open                                    # open | in_progress | done
ask: "Pull comps + neighborhood brief for North District, $600-750K SFR, family with school-age kids."
payload:
  qualified_lead:
    intent: buyer
    budget_range: "$600,000 - $750,000"
    timeline: "3-6 months"
    location_preferences:
      - "North District"
      - "Quiet streets, low traffic"
    must_haves:
      - "3+ bedrooms"
      - "2+ bathrooms"
      - "Yard for kids"
    nice_to_haves:
      - "Walkable to a park"
      - "Updated kitchen"
    constraints:
      - "Pre-approved at $720K"
      - "Move-in ready preferred (no major reno)"
```

## The fields

| Field | Required | What it is |
|---|---|---|
| `handoff_id` | yes | Format `HO-NNN`. Numbered within a case in the order created. |
| `case_id` | yes | Format `CASE-YYYY-NNNN-shortslug`. Same value in every handoff for the same deal. |
| `from_role` | yes | Source specialist folder name. One of: `00_orchestrator`, `01_lead_qualifier`, `02_property_research`, `03_client_communication`, `04_transaction_coordinator`. |
| `to_role` | yes | Destination specialist folder name. Same set as `from_role`. Must be a valid next-step from `from_role` per `workflow-chains.yaml`. |
| `agent_owner` | yes | Which human owns this handoff. Matches a filename in `_config/voice/` (without the `.md`). |
| `created_at` | yes | ISO date (`YYYY-MM-DD`). When the sender wrote the handoff. |
| `status` | yes | `open` (sent, not yet picked up), `in_progress` (receiver acknowledged, working on it), `done` (receiver completed, may have produced a downstream handoff). |
| `ask` | yes | One sentence in plain English. What is being requested. If you need three sentences, the handoff is doing too much — split it. |
| `payload` | yes | Free-form structured object. Shape depends on the type of handoff. Common shapes documented below. |

## Common payload shapes

These are conventions, not rigid contracts. Adapt to what the specific handoff needs. The point is that the same KIND of handoff between the same two roles uses the same shape, so the receiver knows what to expect.

### `qualified_lead` (typical: 01 → 02 or 01 → 03 or 01 → 04)
```yaml
qualified_lead:
  intent: buyer | seller
  budget_range: "$X - $Y"            # buyer: purchase budget; seller: target sale price
  timeline: "X months"
  location_preferences: [list]        # for buyers
  property_address: "..."             # for sellers
  must_haves: [list]
  nice_to_haves: [list]
  constraints: [list]
```

### `research_brief` (typical: 02 → 03)
```yaml
research_brief:
  subject: "address or neighborhood name"
  property_summary: "one paragraph"
  comparables:
    - address: "..."
      sold_price: ...
      sold_date: ...
      relevance_note: "why this comp matters"
  neighborhood_notes:
    schools: "..."
    transit: "..."
    character: "..."
  recommendations:
    - "what the agent should highlight"
    - "what the agent should temper"
```

### `comm_draft_request` (typical: 04 → 03 or 02 → 03)
```yaml
comm_draft_request:
  channel: email | text | call_script
  recipient: "client name or role"
  situation: "what just happened"
  tone: "warm | neutral | firm | urgent"
  must_include: [list]
  must_avoid: [list]
```

### `transaction_kickoff` (typical: 03 → 04)
```yaml
transaction_kickoff:
  contract_signed_date: ...
  parties: [list]
  property_address: "..."
  key_dates:
    inspection_deadline: ...
    appraisal_deadline: ...
    financing_contingency_deadline: ...
    closing_date: ...
  open_items: [list]
```

### `risk_flag` (typical: 04 → 03 or 04 → orchestrator)
```yaml
risk_flag:
  risk_type: financing | inspection | timeline | counterparty | other
  severity: low | medium | high
  deadline_impact: "what slips if unresolved"
  mitigation_suggestion: "..."
```

## Rules

1. **One handoff, one ask.** If you find yourself writing two `ask` sentences, you have two handoffs. Split.
2. **Status flows forward only.** `open` → `in_progress` → `done`. No reopens. If a handoff needs revisiting, create a new one.
3. **Cross-reference, don't duplicate.** If a handoff needs information from an earlier one, reference its `handoff_id` instead of copying the payload.
4. **The receiver edits status.** The sender writes the handoff with `status: open`. The receiver moves it to `in_progress` when they pick it up and `done` when they finish.
5. **If the schema doesn't fit, change the schema.** Don't bend the handoff to match. Document the change in `ops/friday-review.md`.
