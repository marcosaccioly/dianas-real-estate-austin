# Examples — 04_transaction_coordinator

Three examples showing the coordinator from intake through risk-flagging through pre-close. Each shows what `case.md` looks like and what handoffs go out.

---

## Example 1: New listing kickoff

**Incoming handoff:** HO-002 from `01_lead_qualifier` for CASE-2026-0009-mia-seller. Listing agreement to be signed Friday at the property meeting; coordinator to scope listing prep, then hand back to `03` for listing comms once research provides pricing.

**Step 1: Wait for the kickoff payload.** The qualifier hands off pre-signature. The actual `transaction_kickoff` payload comes in once the listing agreement is signed.

**Incoming handoff (after Friday meeting):**
```yaml
handoff_id: HO-004
case_id: CASE-2026-0009-mia-seller
from_role: 03_client_communication
to_role: 04_transaction_coordinator
agent_owner: diana
created_at: 2026-01-26
status: open
ask: "Listing signed. Kickoff coordination."
payload:
  transaction_kickoff:
    contract_signed_date: 2026-01-26
    parties:
      seller: "Mia (anonymized)"
      listing_agent: "diana"
    property_address: "2812 Wren Lane (anonymized)"
    key_dates:
      photographer: 2026-01-29
      listing_live: 2026-02-02
      first_showings: 2026-02-03
      target_under_contract: 2026-02-23  # 3 weeks
      target_close: 2026-04-01           # ~5 weeks after under-contract
    open_items:
      - "Stager confirmation (Mia handling)"
      - "Lockbox install"
      - "MLS listing draft (03 will draft from research brief)"
      - "Drone photo decision (yes/no based on lot)"
```

**Coordinator action:** create `cases/CASE-2026-0009-mia-seller/case.md` with the kickoff state. Open `case.md` becomes the live state file (one source of truth):

```markdown
# CASE-2026-0009-mia-seller

**Parties:** Mia (seller), Diana (listing agent)
**Property:** 2812 Wren Lane (anonymized)
**Status:** active

## Key dates
- Photographer: 2026-01-29
- Listing live: 2026-02-02
- First showings: 2026-02-03
- Target under contract: 2026-02-23
- Target close: 2026-04-01

## Open items
- [ ] Stager confirmation (owed by: Mia, due: 2026-01-28)
- [ ] Lockbox install (owed by: Diana, due: 2026-02-01)
- [ ] MLS listing draft (owed by: 03, due: 2026-02-01)
- [ ] Drone photo decision (owed by: Diana + Mia, due: 2026-01-28)

## Documents
- Listing agreement — drive: /clients/mia/2026-01-26-listing-agreement.pdf
- (more to be added as deal progresses)

## Handoff log
- HO-001 (2026-01-22): orchestrator → 01_lead_qualifier, status: done — initial intake
- HO-002 (2026-01-23): 01_lead_qualifier → 04_transaction_coordinator, status: done — qualified seller
- HO-003 (2026-01-23): 02_property_research → 03_client_communication, status: done — pricing brief
- HO-004 (2026-01-26): 03_client_communication → 04_transaction_coordinator, status: open — listing signed
```

**Coordinator handoff (back to 03):**
```yaml
handoff_id: HO-005
case_id: CASE-2026-0009-mia-seller
from_role: 04_transaction_coordinator
to_role: 03_client_communication
agent_owner: diana
created_at: 2026-01-26
status: open
ask: "Draft MLS listing description (Mia + Diana to approve), and welcome-to-listing email to Mia summarizing the timeline and what's owed by whom."
payload:
  comm_draft_request:
    drafts_needed:
      - type: mls_listing_description
        source: research_brief from HO-003
        tone: warm-but-honest (Diana's voice)
        must_include: "lot, mature trees, 2014 addition, character"
        must_avoid: "marketing-speak adjectives without grounding"
      - type: client_welcome_email
        recipient: Mia
        situation: "Listing agreement signed Friday. Want to summarize timeline + open items so she has it in writing."
        tone: warm-but-clear (Diana's voice)
        must_include: "key dates, what she owes, what we owe, how we communicate during the active period"
```

---

## Example 2: Inspection issue with timeline impact (mid-deal)

**Live state from `case.md`:**
- CASE-2026-0003-emily-buyer
- Under contract since 2026-01-12, closing 2026-02-15
- Inspection contingency expires 2026-01-28
- Inspection happened 2026-01-19

**Incoming handoff (HO-008 from orchestrator):** inspection report arrived. Material findings: HVAC end-of-life (3-5 years remaining), hairline foundation cracks consistent with normal settling. Roof reasonable.

**Coordinator triage:**
- Inspection deadline: 2026-01-28 (6 days out from today, 2026-01-22)
- Material findings exist; client decision required
- Per `inspection_issue` chain in `workflow-chains.yaml`: → `02_property_research` for adjusted valuation → back to coordinator → `03_client_communication` for negotiation comm

**Update to `case.md`:**
```markdown
## Status: at_risk (inspection findings)

## Open items
- [x] Inspection completed (2026-01-19)
- [ ] Adjusted valuation (owed by: 02_property_research, due: 2026-01-23, blocking)
- [ ] Decision: negotiate, walk, or accept (owed by: Emily + agent-jess, due: 2026-01-25)
- [ ] Negotiation comm to listing side (owed by: 03_client_communication, due: 2026-01-26 if we negotiate)
```

**Outgoing handoff to research:**
```yaml
handoff_id: HO-009
case_id: CASE-2026-0003-emily-buyer
from_role: 04_transaction_coordinator
to_role: 02_property_research
agent_owner: agent-jess
created_at: 2026-01-22
status: open
ask: "Adjust valuation for 4012 Birchcreek given inspection findings: HVAC ~$8K replacement (end-of-life within 5 years), foundation hairline cracks (cosmetic, ~$1-2K monitoring or $5-8K minor repair). What's the price adjustment we should ask for?"
payload:
  adjusted_valuation_request:
    subject_property: "4012 Birchcreek (anonymized)"
    inspection_findings:
      - hvac: "End-of-life, 3-5 years remaining. Replacement estimate: $8K."
      - foundation: "Hairline cracks consistent with normal settling. Monitoring: $1-2K. Minor repair: $5-8K."
      - roof: "Reasonable condition, no action needed."
    ask: "Realistic credit-or-price-reduction number to present in negotiation."
    deadline: 2026-01-23  # need this back fast — contingency in 6 days
```

---

## Example 3: Pre-close risk flag (financing)

**Live state from `case.md`:**
- CASE-2026-0003-emily-buyer (continued from Example 2)
- Negotiation succeeded: $7K credit accepted by listing side on 2026-01-26
- Financing contingency: 2026-02-01
- Closing: 2026-02-15

**Today: 2026-01-29.** Coordinator is doing the weekly Friday scan.

**Finding:** lender (Cardinal Mortgage) hasn't sent the final approval letter. Last contact was Monday 2026-01-25 (4 days ago). Financing contingency expires Friday 2026-02-01 (3 days out).

**Coordinator action:** flag the risk before the deadline.

**Update `case.md`:**
```markdown
## Status: at_risk (financing approval pending)

## Open items
- [ ] Final approval letter from Cardinal Mortgage (owed by: lender, was due: 2026-01-29)
- [ ] Risk flag comm to Emily (owed by: 03_client_communication, due: 2026-01-29 — TODAY)
```

**Outgoing handoff:**
```yaml
handoff_id: HO-014
case_id: CASE-2026-0003-emily-buyer
from_role: 04_transaction_coordinator
to_role: 03_client_communication
agent_owner: agent-jess
created_at: 2026-01-29
status: open
ask: "Draft a heads-up email to Emily. We're missing the final approval letter from Cardinal; financing contingency expires Tuesday. Need her to ping her lender contact today."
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
    tone: clear-but-not-alarming (we're getting ahead of it, not panicking)
    must_include: "specific deadline (Tuesday Feb 1), specific ask (ping Cardinal today), why we're flagging now (to have time to handle)"
    must_avoid: "blame language, urgency-theater, vague 'just a heads up'"
```

The flag goes out 3 days before the deadline. Without the weekly scan, this flag goes out 1 day before the deadline — at which point the conversation with Emily is already stressful.

---

## What these examples teach

- **`case.md` is the source of truth for live state.** Every status change updates it. Don't keep state in your head or in Slack.
- **Risk flags go BEFORE the deadline, not after.** The system rewards proactive over reactive. The weekly scan exists for this.
- **Handoffs from the coordinator usually go to `03_client_communication`** because most coordinator work surfaces something the client needs to be told. The coordinator describes the situation; `03` drafts the message.
- **Status transitions in `case.md`:** active → at_risk → active (resolved) → at_risk → active → closed. Tracking the transitions in the handoff log makes the deal narrative legible to anyone who picks it up cold.
