# Standard Key Dates — Austin TX Residential

The typical timeline of a residential transaction in Austin, with the deadlines that matter and the buffer the coordinator should hold against each one.

## Buyer-side timeline (offer to close)

| Phase | Standard window | Coordinator buffer |
|---|---|---|
| Offer accepted to contract executed | 24-72h | Confirm executed copy in case folder within 24h |
| Earnest money deposit | 1-3 business days from execution | Verify receipt by escrow within 5 days |
| Inspection scheduled | Within 5-7 days of execution | Confirm scheduled within 3 days |
| Inspection completed | 7-10 days into contract | Report should be in hand within 12 days |
| Inspection contingency expires | 10-14 days into contract (varies by contract) | Negotiation comm out 3+ days before deadline |
| Appraisal ordered by lender | Within 7-10 days of execution | Confirm ordered by day 10 |
| Appraisal completed | 14-21 days into contract | Result in hand within 25 days |
| Financing contingency expires | Typically 21-30 days into contract (varies) | Lender approval letter in hand 5+ days before deadline |
| Title work completed | 21-28 days into contract | Title commitment reviewed within 30 days |
| Final walkthrough | 1-3 days before close | Schedule confirmed 7+ days before close |
| Close | 30-45 days from execution typically | All docs signed and reviewed 24h before close |

## Seller-side timeline (listing to close)

| Phase | Standard window | Coordinator buffer |
|---|---|---|
| Listing agreement signed to listing live | 5-10 days | Photographer scheduled within 3 days |
| Listing live to first offer | 0-21 days (highly variable) | Weekly check-in with seller on inventory motion |
| Offer received to acceptance | 1-3 days typically | Comparison brief from `02` if multiple offers |
| Acceptance to executed contract | 24-72h | Same as buyer-side |
| Listing-side coordination during contingencies | Mirror of buyer-side dates | Track buyer-side deadlines from listing perspective |
| Final walkthrough by buyer | Same as buyer-side | Confirm seller out / staged for walkthrough |
| Close | Same as buyer-side | All docs signed |

## What can compress / extend these

**Compresses (faster than typical):**
- Cash purchase (no financing contingency, no appraisal contingency)
- Pre-inspection waived (rare, usually high-competition situations only)
- Repeat parties (familiar with each other's processes)
- Diana / agent has prior relationship with title company that moves fast

**Extends (slower than typical):**
- FHA / VA loans (longer appraisal timelines, stricter property condition standards)
- Holiday weeks (late November, late December, Easter week)
- Condo / HOA properties requiring HOA document delivery (adds 5-10 days)
- New construction (different timeline entirely; not addressed here)
- Probate / divorce situations (court approvals add weeks)

## Coordinator's deadline-cushion principle

For every "hard" deadline above, the coordinator's working deadline is 3-5 days earlier. The buffer absorbs:
- Counterparty delays
- Document re-signs
- Lender re-runs
- The appraiser who didn't show up
- The title company that needs one more day

If the working deadline (with cushion) is at risk, that's the trigger for a `risk_flag` to `03_client_communication/`. Not the actual contract deadline.

## When to escalate to Diana

- A deadline is at risk and standard mitigation (extension request, push to lender) isn't working.
- The counterparty (other agent, lender, inspector, title company) is behaving unprofessionally in a way that affects the deal.
- The client is making a decision that the coordinator believes is against their interest (e.g., insisting on a contingency waiver in a situation where the risk is high).
- A document is genuinely lost.

Escalation is via `risk_flag` payload to `03` with severity: high, AND a parallel direct note to Diana so she's in the loop without having to read every handoff.
