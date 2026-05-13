# CASE-2026-0001-buyer-A

> Anonymized illustrative case. Replace with real cases when deploying. Buyer name "Buyer A" is intentionally placeholder; neighborhoods are fictional ("North District") to keep focus on the architecture rather than geography.

**Parties:** Buyer A & partner (anonymized), agent-marcus (our team), listing agent (other side, name redacted)
**Property:** 2400 Maplewood, North District (anonymized address in a fictional neighborhood)
**Status:** active

## Key dates

- First contact: 2026-01-22
- Qualification call: 2026-01-22 (same day)
- Research brief delivered: 2026-01-23
- First showing scheduled: 2026-01-25
- (Subsequent dates added as deal progresses; this case is illustrative through the early-stage handoff sequence)

## Open items

- [ ] Showing on 2026-01-25 (owed by: agent-marcus + buyer + listing agent, due: 2026-01-25)
- [ ] Buyer feedback after showing (owed by: agent-marcus, due: 2026-01-25 EOD)
- [ ] Decision on offer (owed by: Buyer A, due: TBD based on showing)

## Documents

- Pre-approval letter — drive: /clients/buyer-a/preapproval-2026-01-15.pdf (referenced in qualifier intake)
- Research brief — case: artifacts/research-brief.md
- Initial outreach draft — case: artifacts/draft-001-buyer-a-outreach.md

## Handoff log

- HO-001 (2026-01-22): 00_orchestrator → 01_lead_qualifier, status: done — Initial inquiry from buyer about 2400 Maplewood listing.
- HO-002 (2026-01-22): 01_lead_qualifier → 02_property_research, status: done — Qualified buyer, North District + East Riverside, $600-700K, 3 BR/2 BA + yard.
- HO-003 (2026-01-23): 02_property_research → 03_client_communication, status: done — Research brief done (2400 Maplewood + 2 backup options). Reused 2 of 6 comps from CASE-2025-0091-aaron-buyer.
- HO-004 (2026-01-23): 03_client_communication → 03_client_communication (self), status: done — Draft outreach ready, agent-marcus reviewed and sent.

## Notes

This case illustrates the `new_inquiry_buyer` chain end-to-end:

```
00_orchestrator → 01_lead_qualifier → 02_property_research → 03_client_communication
       HO-001            HO-002              HO-003               HO-004 (sent)
```

Notable design moments visible in this case:

- **HO-003 references reuse-before-rebuild explicitly.** The research specialist scanned past cases, found `CASE-2025-0091-aaron-buyer`, and reused 2 of 6 comps + neighborhood notes. Without the rule, this would have been 90 minutes of fresh research instead of 25 minutes of update.
- **HO-002 → HO-003 is `01 → 02`, not `01 → 03`.** Buyer was active with specific area in mind (qualified for `new_inquiry_buyer` chain), not nurture. The qualifier's routing decision was visible in the payload's `recommended_chain` field.
- **HO-004 is a self-handoff** for agent review. The draft sat in `artifacts/` until agent-marcus approved and sent. Once sent, status moved to `done`.

The case is currently open (status: active) at the post-outreach stage, awaiting buyer response.
