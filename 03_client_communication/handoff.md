# Handoff — 03_client_communication

The handoff contract for client communication. What enters, what leaves, where it goes next.

## What I receive

A handoff from one of:

- `02_property_research` — most common entry. A `research_brief` payload arrives, my job is to draft outreach that uses it (showing schedule, offer presentation, market-update email).
- `04_transaction_coordinator` — for live-deal comms: status updates, milestone notifications, risk flags to the client, decision-needed prompts (e.g., competing offer received).
- `01_lead_qualifier` — for nurture cadence (`nurture_loop` chain): qualified leads with long timelines who need ongoing soft-touch.
- `01_lead_qualifier` — for polite declines: disqualified leads who still deserve a clean closing message.
- `00_orchestrator` rarely — for outreach to a referrer or a vendor where no other specialist is involved.

Whatever the source, the payload tells me **what just happened, who needs to be told, and what tone to use**.

## What I produce

A handoff envelope per `_config/HANDOFF_SCHEMA.md`, with:

- `from_role: 03_client_communication`
- `to_role:` usually `04_transaction_coordinator` (when the comm leads to action coordination, e.g., a buyer's offer triggers a contract event), or back to the sender (when the comm is a draft awaiting agent approval, the "handoff" is more like a notification that the draft is ready)
- `payload.comm_drafted:` channel, recipient, draft body, situation summary, suggested send time, voice file used
- For drafts awaiting approval: `payload.approval_state: pending_agent_review` and the draft is written to `cases/CASE-YYYY-NNNN-shortslug/artifacts/draft-NNN.md` for the agent to review and edit

The draft itself always uses the **draft cover format** (see `rules.md`): situation / channel / recipient / voice file / suggested send / notes — then the actual body.

## Chain map

I appear in `_config/workflow-chains.yaml` as a step in:

- `new_inquiry_buyer` → I receive from `02`, do not typically forward (comm is the end of the cold-buyer initial sequence; subsequent steps depend on client response)
- `nurture_loop` → I receive from `01`, run the cadence, no handoff out unless re-triggered
- `showing_to_offer` → I send to `02` (request comps), receive back, draft offer presentation
- `contract_to_close` → I send to `04` (contract signed → coordination begins) or receive from `04` (status updates to draft)
- `competing_offer_received` → I receive from `04`, draft strategy comm to seller, send back to `04` once decision made
- `inspection_issue` → I receive from `04` (after `02` provides adjusted valuation), draft negotiation comm
- `post_close` → I receive from `04` (deal closed), run the 30/60/90 cadence

## Receive shape (illustrative)

```yaml
handoff_id: HO-003
from_role: 02_property_research
to_role: 03_client_communication
ask: "Draft initial outreach to Jordan..."
payload:
  research_brief: { ... }
```

## Produce shape (the handoff I write)

```yaml
handoff_id: HO-004
case_id: CASE-2026-0007-jordan-buyer
from_role: 03_client_communication
to_role: 03_client_communication               # self-handoff signaling draft ready for agent review
agent_owner: agent-marcus
created_at: 2026-01-23
status: open
ask: "Marcus to review the draft outreach to Jordan, edit if needed, send."
payload:
  comm_drafted:
    artifact_location: "cases/CASE-2026-0007-jordan-buyer/artifacts/draft-001-jordan-outreach.md"
    channel: email
    recipient: "Jordan & partner (jordan.miller@example.com)"
    voice_file: "_config/voice/agent-marcus.md"
    suggested_send: "today by 5pm"
    situation_summary: "Jordan reached out about 2400 Maplewood. Research done. Goal: schedule showing within 7 days, preview offer-rationale conversation."
    notes_for_agent: "Lean on showing the math early because Jordan mentioned analytical. Easy to swap order if you'd rather lead with the showing."
  approval_state: pending_agent_review
```

When the agent approves and sends, status moves to `done` and a follow-up handoff goes to whoever needs to know next (typically `04` if the comm triggers coordination).

For three full examples (buyer outreach, seller competing-offer, risk-flag), see `examples.md`. Playbooks for common situations (missed showing, competing offer, inspection issue, financing delay, post-close, polite decline) live in `reference/playbooks/`.
