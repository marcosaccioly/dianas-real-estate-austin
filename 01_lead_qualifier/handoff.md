# Handoff — 01_lead_qualifier

The handoff contract for the lead qualifier. What enters, what leaves, where it goes next.

## What I receive

A handoff from `00_orchestrator` (typically). The envelope contains:

- `payload.source_message:` summarized version of what the lead originally sent
- `payload.routing_rationale:` orchestrator's 3-line plan, so I can sanity-check the route
- `payload.context:` any side-note (referenced listing, referral source, prior case if returning)

If the orchestrator routed correctly, this is a new contact whose intent is unverified. My job is to convert that contact into a `qualified_lead` payload.

If the orchestrator misrouted (e.g., this is actually an existing qualified client), I hand back to the orchestrator with a one-line note. I do not silently re-route myself.

## What I produce

A handoff envelope per `_config/HANDOFF_SCHEMA.md`, with:

- `from_role: 01_lead_qualifier`
- `to_role:` one of `02_property_research`, `03_client_communication`, `04_transaction_coordinator` — verified against `_config/workflow-chains.yaml`
- `payload.qualified_lead:` the structured profile (intent, budget, timeline, location, must-haves, constraints) — see `_config/HANDOFF_SCHEMA.md` for the canonical shape
- `payload.recommended_chain:` which workflow chain this kicks off (`new_inquiry_buyer`, `new_inquiry_seller`, `nurture_loop`)
- `payload.next_step_taken_by_qualifier:` what I already did with the lead (e.g., "Sent confirmation email, promised next-step within 48h"). The next specialist needs to know.
- For nurture leads: `payload.cadence_recommendation:` initial email timing, ongoing cadence, re-trigger conditions.

I also update `cases/CASE-YYYY-NNNN-shortslug/case.md` with the qualified profile, and append this handoff to `cases/CASE-YYYY-NNNN-shortslug/handoffs/HO-NNN.yaml`.

## Chain map

I appear in `_config/workflow-chains.yaml` as a step in:

- `new_inquiry_buyer` → I route to `02_property_research` (active buyer with specific area/property in mind)
- `new_inquiry_seller` → I route to `04_transaction_coordinator` (qualified seller ready to list)
- `nurture_loop` → I route to `03_client_communication` (qualified but timeline >6 months)

Routing decision lives in `examples.md`. Short version: if the lead is ready to act now AND has a specific target, → `02`. If the lead is a seller with a real listing intent, → `04`. If the lead is qualified but the timeline is too long for active research, → `03` for nurture.

## Receive shape (illustrative)

```yaml
handoff_id: HO-001
from_role: 00_orchestrator
to_role: 01_lead_qualifier
ask: "Run intake call with Jordan..."
payload:
  routing_rationale: { ... }
  source_message: { ... }
  context: { ... }
```

## Produce shape (the handoff I write)

```yaml
handoff_id: HO-002
case_id: CASE-2026-0007-jordan-buyer
from_role: 01_lead_qualifier
to_role: 02_property_research
agent_owner: agent-marcus
created_at: 2026-01-22
status: open
ask: "Pull research brief: North District + East Riverside, $600-700K, 3 BR / 2 BA SFR or townhome with yard, character preferred. Plus 2400 Maplewood specifically (their original interest)."
payload:
  qualified_lead:
    intent: buyer
    budget_range: "$600,000 - $700,000"
    timeline: "3-6 months (pre-approval expires August 2026)"
    location_preferences:
      - "North District (preferred)"
      - "East Riverside (if value justifies)"
    must_haves: [3 BR, 2 BA, yard, parking]
    nice_to_haves: [walkable to coffee, updated kitchen, character]
    constraints: ["Pre-approved $720K, expires August 2026", "Lease ends May 2026"]
  recommended_chain: new_inquiry_buyer
  next_step_taken_by_qualifier: "Sent confirmation email summarizing what we discussed; promised research brief within 48h."
```

For three full examples (active buyer, seller, nurture), see `examples.md`.
