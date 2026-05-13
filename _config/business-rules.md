# Business Rules

The constraints that define what this team does and does not do. Specialists check these when their work touches the boundary.

## What we are

A four-person boutique residential team in Austin, TX. Eight years of operation. 60-80 transactions per year, mix of buyers and sellers. We are small on purpose — we turn down volume to do better work.

## Service area

- **Yes:** Austin city, plus inner-ring neighborhoods commonly considered "Austin metro" (the working line is roughly any address inside the city school districts plus immediately adjacent).
- **No:** Outside the working line. Even close ones. We refer out rather than serve weakly.

## Property types

- **Yes:** Single-family residential, townhomes, condos, duplex (owner-occupied or simple investment), and small multi-family up to 4 units.
- **Conditional:** Investment properties beyond the above (5+ units, mixed-use, flips). Brought to Diana case-by-case.
- **No:** Commercial, raw land outside specific situations, mobile/manufactured homes, anything requiring a specialty designation we don't hold.

## Price bands

- **Primary:** $500K – $1.5M. Most transactions land here.
- **Stretch upward:** $1.5M – $3M. We do a few of these per year. Specialist depth is real but not deep.
- **Conditional downward:** Below $500K. We refer to a partner who specializes in entry-level / first-time buyer work. We don't pretend to compete in that segment.

## Service tiers

We don't have tiers. Every client gets full-service representation. The team is small enough that a tiered model would create friction without adding value. If we can't serve someone at full-service, we refer.

## Response commitments

- **New lead inquiry:** qualified call/email response within 4 business hours during business days. Within 24h on weekends.
- **Active client (no live deal):** response within 24 business hours.
- **Active client (live deal, status: active):** response within 4 business hours during business days; same-day if urgent.
- **Active client (live deal, status: at_risk):** same-day; coordinator + agent both aware within the day.

These are commitments. The system supports them through `00_orchestrator/` triage and `04_transaction_coordinator/` weekly scan.

## Showing logistics

- **Buyer-side showings:** scheduled in 1-hour blocks; 2-3 properties per outing typical. Same-day showings only for active clients with prior relationship.
- **Listing-side showings:** 24-hour notice required for occupied listings; can flex to 4-hour notice for highly motivated buyers with seller approval.
- **Open houses:** held selectively, not as default. Diana reviews each listing's open-house decision separately.

## Pricing strategy (sellers)

- We anchor list prices in `02_property_research/` briefs that take a position with adjusted comps.
- We do not recommend list-high-then-reduce as a default. The strategy creates more days-on-market risk than it captures upside.
- We recommend list-at-realistic with attention to multiple-offer dynamics. Most listings priced this way move within 2-3 weeks.

## Compensation discussions with clients

- We follow Austin TX standard compensation conventions.
- Conversation about compensation happens early — at qualification (sellers) or at first substantive showing (buyers) — not deferred to contract.
- We do not work for free, including "trial showings" or "test marketing." Every working engagement has a representation agreement.

## Working with other agents

- **Co-listing:** rare; requires Diana approval.
- **Referral fees:** standard percentage to referring agents in good standing.
- **Bad-faith counterparty agents:** documented in case files; Diana decides whether to flag formally to MLS or just internally avoid future engagement.

## Vendor referrals

We maintain a list of trusted vendors (lenders, inspectors, title companies, painters, repair contractors, photographers, stagers). The list is in `_config/` as separate files (not committed here — placeholder note).

We do not accept referral fees from vendors. Reasoning: the conflict of interest, even when small, is not worth the perception risk with clients.

## Out-of-scope requests

When something falls outside the rules above, the answer is usually "we'll refer you to someone who does this well." Polite decline with a referral preserves the relationship and keeps the team's quality bar.

The polite decline playbook is in `03_client_communication/reference/playbooks/polite-decline.md`.
