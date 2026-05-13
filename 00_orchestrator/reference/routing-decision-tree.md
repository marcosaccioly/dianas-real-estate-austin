# Routing Decision Tree

A heuristic for picking the right specialist by input type. Use this when the choice isn't obvious from `workflow-chains.yaml` alone.

## Step 1: Is this a new contact or an existing case?

**Existing case** (the contact already has a `case_id` in `cases/`):
- Read the most recent handoff in that case folder.
- Route to the specialist who would naturally pick up next, given the prior state. This is usually NOT `01_lead_qualifier` again — they're already qualified.
- If the case is closed, treat as new contact.

**New contact** (no `case_id` exists yet):
- Continue to Step 2.

## Step 2: What is the primary intent?

**Buyer intent** (interested in finding/buying a property):
- → `01_lead_qualifier` for intake.
- Even if they named a specific property, the qualifier captures the rest of the profile first.

**Seller intent** (interested in listing/selling a property):
- → `01_lead_qualifier` for intake.
- The qualifier confirms timeline and pricing expectation before kickoff.

**Active deal artifact** (inspection report, lender update, document delivery, contract amendment, signed contract from listing side):
- → `04_transaction_coordinator`.
- Look up the existing `case_id` first. If no matching case, this is suspicious — escalate to Diana.

**Vendor / referrer / off-topic** (insurance asking about the team, software vendor pitching, building manager question, conference invitation):
- → Diana directly. Do not invent a specialist. One-line handoff: "Unclear which specialist owns this — your call."

**Multi-intent** (e.g., "I'm thinking about selling my current place AND buying something else"):
- Route by the more time-sensitive intent first.
- Capture the secondary intent in `payload.context` so the receiver can decide whether to escalate.

## Step 3: Special cases

### A returning client who fell through last cycle
Same person, new property interest, prior case exists but closed (or "fell through" status). Treat as warm lead, NOT cold:
- → `02_property_research` directly with `prior_case_reference` in payload.
- Skip the qualifier — the profile is in the prior case file.

### Referral from a past client (not the past client themselves)
The past client is the referrer; the lead is new:
- → `01_lead_qualifier`, with `payload.context.referral_source` noting the past client.
- The qualifier opens the conversation differently because of the warm-source signal.

### Showing request from someone you've never spoken to
Walk-in equivalent. They saw the listing online and want to see it:
- → `01_lead_qualifier` for intake (intent + budget + are-they-pre-approved).
- The qualifier may schedule a showing within the same conversation; that's fine.

### Active deal goes silent for >5 days
Coordinator should already be flagging this via weekly scan. If somehow it's reaching the orchestrator instead:
- → `04_transaction_coordinator` with `risk_flag` payload (severity: medium).

## Step 4: When in doubt

Route to Diana directly with a one-line note. The system tolerates "unclear → human" much better than it tolerates "guessed wrong → wrong specialist did partial work → has to be redone." Routing errors compound; explicit escalation does not.

## What this tree is NOT

- Not exhaustive. It covers the common cases. Edge cases will appear; document them in `ops/friday-review.md` and update this file as patterns emerge.
- Not a replacement for `_config/workflow-chains.yaml`. The chains define which transitions are valid. This tree helps pick which chain to enter when the input is ambiguous.
- Not autonomous. The orchestrator always writes a 3-line plan (situation / specialist / why) and the plan goes in the handoff payload. The receiver sees the rationale.
