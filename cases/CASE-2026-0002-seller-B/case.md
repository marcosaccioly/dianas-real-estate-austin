# CASE-2026-0002-seller-B

> Anonymized illustrative case. Seller "Seller B" is intentionally placeholder; the property at "2812 Wren Lane, North District" is a fictional address in a fictional neighborhood. Drama is real (competing offers), names are not.

**Parties:** Seller B (anonymized), diana (our team, lead on the listing), buyer-side agents (two competing offers, names redacted)
**Property:** 2812 Wren Lane, North District (fictional address)
**Status:** active

## Key dates

- First contact: 2026-01-23 (referral from past client)
- Qualification call: 2026-01-23 (same day)
- Listing prep meeting: 2026-01-26
- Listing live: 2026-02-02
- Listing went under contract: TBD (currently in offer-negotiation, day 6 since live)
- Target close: 2026-04-01 (per seller timeline; depends on offer accepted)

## Open items

- [x] Listing agreement signed (2026-01-26)
- [x] Photographer (2026-01-29)
- [x] Lockbox install (2026-02-01)
- [x] MLS listing live (2026-02-02)
- [ ] Seller decision on competing offers (owed by: Seller B, due: 2026-02-08 EOD — pending tonight's expected second offer)
- [ ] Counter or accept (owed by: diana, due: 2026-02-09)
- [ ] Transition to contract-to-close coordination (owed by: 04_transaction_coordinator, due: upon offer acceptance)

## Documents

- Listing agreement — drive: /clients/seller-b/listing-agreement-2026-01-26.pdf
- Pricing brief — case: artifacts/listing-research.md
- Counter-offer strategy memo — case: artifacts/counter-strategy.md
- Offer A (received 2026-02-08, $805K) — drive: /clients/seller-b/offer-a-2026-02-08.pdf
- (Offer B expected tonight, ~$815K)

## Handoff log

- HO-001 (2026-01-23): 00_orchestrator → 01_lead_qualifier, status: done — Referral inquiry from past client; seller intent.
- HO-002 (2026-01-23): 01_lead_qualifier → 04_transaction_coordinator, status: done — Qualified seller, listing prep timeline.
- HO-003 (2026-01-23): 02_property_research → 03_client_communication, status: done — Pricing brief; recommended list at $819K.
- HO-004 (2026-01-26): 03_client_communication → 04_transaction_coordinator, status: done — Listing signed; kickoff coordination.
- HO-005 (2026-01-26): 04_transaction_coordinator → 03_client_communication, status: done — Draft MLS description + welcome-to-listing email to seller.
- (HO-006 and HO-007: routine listing-prep handoffs, omitted from this illustrative log for brevity)
- HO-008 (2026-02-08): 04_transaction_coordinator → 03_client_communication, status: open — Competing offer received; seller decision needed.

## Notes

This case illustrates two chains:

```
new_inquiry_seller chain (intake to listing live):
00_orchestrator → 01_lead_qualifier → 04_transaction_coordinator
       HO-001            HO-002              HO-004 (after pricing & listing agreement)

competing_offer_received chain (active during this week):
04_transaction_coordinator → 03_client_communication → 04_transaction_coordinator
              HO-008                  HO-009 (pending)            HO-010 (pending)
```

Notable design moments visible in this case:

- **HO-002 routes to `04_transaction_coordinator`, not `03`.** The qualifier identified an active seller ready to list, so the routing went to coordination for listing prep. Per `_config/workflow-chains.yaml`, `new_inquiry_seller` chain.
- **HO-003 was issued by `02_property_research` despite the qualifier not asking for it directly.** The pricing brief was triggered by the coordinator after kickoff (HO-004), which then handed back to `03` for the listing comm. The chain flexes around the situation; the structure stays consistent.
- **The competing-offer situation is a known chain** (`competing_offer_received` in `workflow-chains.yaml`), with a designed loop between `04` and `03` until the seller decides. The loop is documented; it's not unstructured back-and-forth.
- **Diana is the agent_owner on every handoff in this case.** This is a high-relationship listing (referral from past client, seller felt rushed by another agent previously), and Diana decided to handle directly rather than delegate.

The case is currently at the decision point — seller needs to choose among options before counter or accept. Tomorrow's friday-review will track the resolution.
