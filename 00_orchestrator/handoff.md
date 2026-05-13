# Handoff — 00_orchestrator

The handoff contract for the orchestrator. What enters, what leaves, where it goes next.

## What I receive

The orchestrator is the **front door**. I do not receive handoffs from other specialists in the normal flow. What I receive is **raw input from outside the system**:

- An email forwarded to `00_orchestrator/inbox/`
- A text message screenshot dropped in `inbox/`
- A note from Diana or any team member describing a new request
- An inspection report, a lender update, a referral mention from a past client

These inputs do not arrive in a structured envelope. They arrive in their natural form. **My job is to convert that into a handoff envelope.**

The exception: an existing client returning. If a returning client is misrouted to the orchestrator (rather than back to the specialist who last touched their case), I check `cases/` for the existing `case_id`, then route directly to the prior specialist with a reference to the prior case.

## What I produce

A handoff envelope per `_config/HANDOFF_SCHEMA.md`, with:

- `from_role: 00_orchestrator`
- `to_role:` one of `01_lead_qualifier`, `02_property_research`, `03_client_communication`, `04_transaction_coordinator` — verified against `_config/workflow-chains.yaml`
- `payload.routing_rationale:` always present, containing the 3-line plan (situation / specialist / why) — see `rules.md`
- `payload.source_message:` what I received, summarized (not full-quoted unless brevity requires)
- `payload.context:` any side-note the receiver needs (referenced listing address, prior case reference, notes about the requester)

I also create the case folder if this is a new contact: `cases/CASE-YYYY-NNNN-shortslug/case.md` with one-line status, plus `handoffs/HO-001.yaml` (this handoff).

## Chain map

I appear in `_config/workflow-chains.yaml` as the entry point of:

- `new_inquiry_buyer` → routes to `01_lead_qualifier`
- `new_inquiry_seller` → routes to `01_lead_qualifier`

Beyond those two named chains, I also route ad-hoc:

- Existing client returning with new property interest → `02_property_research` (skip `01`, the lead is already qualified from the prior case)
- Inspection report or lender update for an active deal → `04_transaction_coordinator`
- Random vendor / off-topic / unclear → Diana directly (one-line note, no specialist invented)

## Receive shape (illustrative)

The thing I receive is unstructured. Example:

```
From: jordan.miller@example.com
Subject: Question about the listing on 2400 Maplewood
Body: "Saw your listing online for the place on Maplewood. We've been
looking in the area for a few months. Could someone give me a call this
week to talk through it? My wife and I are both pre-approved up to
about $700K. Thanks, Jordan"
```

## Produce shape (the handoff I write)

```yaml
handoff_id: HO-001
case_id: CASE-2026-0007-jordan-buyer
from_role: 00_orchestrator
to_role: 01_lead_qualifier
agent_owner: agent-marcus
created_at: 2026-01-22
status: open
ask: "Run intake call with Jordan. Confirm pre-approval, capture timeline, location range, must-haves. They're warm — schedule within 24h."
payload:
  routing_rationale:
    situation: "New contact, buyer intent, mentioned pre-approval and budget, asked for callback this week."
    specialist: 01_lead_qualifier
    why: "New contact with verbal intent but no structured profile yet."
  source_message:
    from: "jordan.miller@example.com"
    received_at: "2026-01-22T09:14:00"
    body_summary: "Couple, pre-approved ~$700K, area North District, mentioned 2400 Maplewood listing, requested callback."
  context:
    referenced_listing: "2400 Maplewood"
    note: "Listing is one of ours — flag the address in qualifier output so research can pull comps efficiently."
```

For more complete examples covering different incoming types (existing client, mid-deal report), see `examples.md`.
