# Handoff — 04_transaction_coordinator

The handoff contract for the transaction coordinator. What enters, what leaves, where it goes next.

## What I receive

A handoff from one of:

- `01_lead_qualifier` — qualified seller ready to list. Payload: `qualified_lead` with property details and timeline. My job: scope listing prep and hand back to `03` for listing comms.
- `03_client_communication` — most common entry. A contract gets signed, comms hands off the live deal to me with a `transaction_kickoff` payload. From here, I own the deal coordination until close.
- `00_orchestrator` — when an inspection report, lender update, or other mid-deal artifact comes in directly from outside (e.g., inspector emails the report to the team inbox). Orchestrator routes it to me to triage against the active case.
- `02_property_research` — return leg of `inspection_issue` chain: I asked for adjusted valuation, research provides it, I take it forward to `03` for negotiation comm.

The key distinction: the deal is **live** by the time I'm receiving. There's a contract, deadlines, and stakes. Pre-contract work belongs to other specialists.

## What I produce

A handoff envelope per `_config/HANDOFF_SCHEMA.md`, with:

- `from_role: 04_transaction_coordinator`
- `to_role:` usually `03_client_communication` (most coordinator outputs surface something the client needs told); occasionally `02_property_research` (in `inspection_issue` chain for adjusted valuation)
- One of two payload shapes:
  - `comm_draft_request` — when a comm is needed (status update, milestone hit, decision prompt, normal flow)
  - `risk_flag` — when something is at risk and the comm is structured around mitigating that risk (severity, deadline impact, mitigation suggestion)

I also continuously update `cases/CASE-YYYY-NNNN-shortslug/case.md` with state changes — every status transition (active ↔ at_risk ↔ active ↔ closed) gets logged in the handoff log section of `case.md`.

## Chain map

I appear in `_config/workflow-chains.yaml` as a step in:

- `new_inquiry_seller` → I receive from `01`, route to `03` (listing prep comms)
- `contract_to_close` → I receive from `03` (contract signed), loop with `03` for status updates throughout deal lifecycle
- `competing_offer_received` → I send to `03` (decision needed), receive back (decision made), execute counter
- `inspection_issue` → I send to `02` (adjusted valuation), receive back, send to `03` (negotiation comm)
- `post_close` → I send to `03` (post-close cadence)

The `contract_to_close` chain has a designed loop: I send updates to `03`, `03` drafts the comm to client, the client responds, `03` notifies me, I act, repeat until close. The loop is documented in `workflow-chains.yaml` so it doesn't look like uncontrolled bouncing.

## Receive shape (illustrative — kickoff)

```yaml
handoff_id: HO-004
from_role: 03_client_communication
to_role: 04_transaction_coordinator
ask: "Listing signed. Kickoff coordination."
payload:
  transaction_kickoff:
    contract_signed_date: 2026-01-26
    parties: { ... }
    property_address: "..."
    key_dates: { ... }
    open_items: [ ... ]
```

## Produce shape A — comm_draft_request (normal flow)

```yaml
handoff_id: HO-005
case_id: CASE-2026-0009-mia-seller
from_role: 04_transaction_coordinator
to_role: 03_client_communication
agent_owner: diana
created_at: 2026-01-26
status: open
ask: "Draft MLS listing description and welcome-to-listing email to Mia."
payload:
  comm_draft_request:
    drafts_needed:
      - type: mls_listing_description
        source: "research_brief from HO-003"
        tone: warm-but-honest
        must_include: ["lot", "mature trees", "2014 addition", "character"]
        must_avoid: ["marketing-speak adjectives without grounding"]
      - type: client_welcome_email
        recipient: Mia
        situation: "Listing agreement signed Friday. Summarize timeline + open items."
        tone: warm-but-clear
        must_include: ["key dates", "what she owes", "what we owe", "communication pattern during active listing"]
```

## Produce shape B — risk_flag (something is at risk)

```yaml
handoff_id: HO-014
case_id: CASE-2026-0003-emily-buyer
from_role: 04_transaction_coordinator
to_role: 03_client_communication
agent_owner: agent-jess
created_at: 2026-01-29
status: open
ask: "Draft a heads-up email to Emily. Cardinal hasn't sent the final approval letter; financing contingency expires Tuesday. Need her to ping her lender contact today."
payload:
  risk_flag:
    risk_type: financing
    severity: medium
    deadline_impact: "If contingency expires without approval letter, we either ask seller for extension (uncertain grant) or risk losing the deal."
    mitigation_suggestion: "Emily has direct relationship with Cardinal — she pings them today, asks for ETA, ideally we have letter by Friday."
  comm_draft_request:
    channel: email
    recipient: Emily
    situation: "Cardinal hasn't sent the final approval letter; contingency expires Tuesday."
    tone: clear-but-not-alarming
    must_include: ["specific deadline (Tuesday Feb 1)", "specific ask (ping Cardinal today)", "why we're flagging now (to have time to handle)"]
    must_avoid: ["blame language", "urgency-theater", "vague 'just a heads up'"]
```

For three full examples (kickoff, inspection issue, financing risk), see `examples.md`. Reference material on standard key dates (Austin TX residential), the weekly scan checklist, and document location conventions lives in `reference/`.
