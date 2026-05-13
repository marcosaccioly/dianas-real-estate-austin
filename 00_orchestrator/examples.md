# Examples — 00_orchestrator

Three example interactions showing the orchestrator in action. Each shows the input, the 3-line plan, and the resulting handoff.

---

## Example 1: Cold inquiry email

**Incoming (from `inbox/`):**
```
Subject: Question about the listing on 2400 Maplewood
From: jordan.miller@example.com
Body: Hi, saw your listing online for the place on Maplewood. We've been looking
in the area for a few months. Could someone give me a call this week to talk
through it? My wife and I are both pre-approved up to about $700K. Thanks, Jordan
```

**3-line plan:**
```
Situation: New contact, buyer intent, mentioned pre-approval and budget, asked for callback this week.
Specialist: 01_lead_qualifier
Why: New contact with verbal intent but no structured profile yet. Need anchor questions before we can usefully research the listing or schedule.
```

**Handoff produced:**
```yaml
handoff_id: HO-001
case_id: CASE-2026-0007-jordan-buyer
from_role: 00_orchestrator
to_role: 01_lead_qualifier
agent_owner: agent-marcus       # whoever picks up the inbox first; often Marcus on weekday mornings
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

---

## Example 2: Existing client returning

**Incoming (from `inbox/`):**
```
Text from Sarah Lin: "Hey just saw 818 Beacon come on the market. We were under
contract on Maplewood last fall but it fell through. Still looking. Interested
in this one. - Sarah"
```

**3-line plan:**
```
Situation: Existing client (CASE-2025-0089-sarah-buyer, fell through), warm re-entry on a specific listing.
Specialist: 02_property_research
Why: Already qualified from the prior case. Skip lead_qualifier. Need property research on the new listing referenced against her known profile.
```

**Handoff produced:**
```yaml
handoff_id: HO-001
case_id: CASE-2026-0008-sarah-rebound
from_role: 00_orchestrator
to_role: 02_property_research
agent_owner: agent-priya
created_at: 2026-01-22
status: open
ask: "Pull a research brief on 818 Beacon for Sarah Lin. Re-anchor against her profile from CASE-2025-0089-sarah-buyer (must-haves, budget, timeline)."
payload:
  routing_rationale:
    situation: "Existing client, warm re-entry, specific listing."
    specialist: 02_property_research
    why: "Already qualified — skip lead_qualifier; go to research with prior profile as anchor."
  prior_case_reference: CASE-2025-0089-sarah-buyer
  source_message:
    channel: text
    body: "Saw 818 Beacon come on the market. Still looking. Interested."
  context:
    note: "Reuse-before-rebuild applies strongly here — Sarah's profile is in the prior case file."
```

---

## Example 3: Inspection report landed mid-deal

**Incoming (from `inbox/`):**
```
Email from Cedar Inspections to agent-jess (cc: orchestrator inbox):
"Inspection report attached for 4012 Birchcreek (CASE-2026-0003). Foundation
shows hairline cracks consistent with normal settling. HVAC unit estimated
3-5 years remaining life. Roof reasonable. Full report attached."
```

**3-line plan:**
```
Situation: Inspection report received for active deal CASE-2026-0003. Material findings on HVAC and foundation. Deal in inspection contingency window, deadline in 6 days.
Specialist: 04_transaction_coordinator
Why: Active deal, time-sensitive contingency, requires coordination decisions (negotiate, walk, accept) before drafting any client comm. Coordinator owns the deadline-sensitive triage.
```

**Handoff produced:**
```yaml
handoff_id: HO-008                          # 8th handoff in the case — case is mid-flow
case_id: CASE-2026-0003-emily-buyer
from_role: 00_orchestrator
to_role: 04_transaction_coordinator
agent_owner: agent-jess
created_at: 2026-01-22
status: open
ask: "Inspection report received. Material findings (HVAC end-of-life, hairline foundation cracks). Triage against contingency window (6 days remaining). Decide next move: negotiate, walk, or accept."
payload:
  routing_rationale:
    situation: "Inspection report received, material findings, contingency deadline 6 days out."
    specialist: 04_transaction_coordinator
    why: "Active deal, deadline-sensitive — coordinator triages before any comm goes out."
  document_reference:
    name: "Cedar Inspections — 4012 Birchcreek"
    location: "case folder, attached to this handoff"
  key_dates_reminder:
    inspection_contingency_deadline: 2026-01-28
    closing: 2026-02-15
  context:
    note: "If material adjustment is the move, will need 02_property_research for adjusted valuation before 03_client_communication drafts the negotiation comm. See inspection_issue chain in workflow-chains.yaml."
```

---

## What these examples have in common

- The 3-line plan happens **before** the handoff is written. The plan is the work; the handoff is the artifact.
- The `ask` is one sentence. Where it could be two, it was split or compressed.
- The `payload.context` carries the next-step note for the receiver — not redundant, but the small thing the receiver would otherwise have to ask.
- Every handoff references the workflow chain it belongs to (implicitly or explicitly), so the receiver can verify the route is one of the recognized patterns.
