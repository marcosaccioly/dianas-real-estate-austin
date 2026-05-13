# Examples — 02_property_research

Three examples showing the researcher in action. The first is a fresh research request. The second is a case where reuse-before-rebuild kicks in. The third is a pricing strategy for a unique property.

---

## Example 1: Fresh research for an active buyer

**Incoming handoff (HO-002, summary):**
- Buyer Jordan, qualified, North District + East Riverside, $600-700K
- Must-haves: 3 BR / 2 BA, yard, parking, character preferred
- Specific listing of interest: 2400 Maplewood

**Reuse check:** scanned `cases/` for North District buyer cases in past 90 days. Found `CASE-2025-0091-aaron-buyer` (closed, similar profile). Reusing the neighborhood notes and 4 of the 6 comps; refreshing the 2 most recent and adding a new one for the specific property.

**Output (handoff HO-003):**
```yaml
handoff_id: HO-003
case_id: CASE-2026-0007-jordan-buyer
from_role: 02_property_research
to_role: 03_client_communication
agent_owner: agent-marcus
created_at: 2026-01-23
status: open
ask: "Draft initial outreach to Jordan. Schedule a showing for 2400 Maplewood; suggest two more from the brief; preview the offer-rationale conversation."
payload:
  research_brief:
    subject: "North District + East Riverside, $600-700K, 3 BR / 2 BA, character preferred (Jordan & partner)"
    primary_focus: "2400 Maplewood (their original interest)"
    property_summary: |
      2400 Maplewood: 1962 build, 3 BR / 2 BA, ~1750 sqft, lot ~6500 sqft.
      Original hardwoods, kitchen passable but dated (recommend the agent
      mention this honestly — it's visible in photos). Yard is fenced and
      has mature shade. Detached garage. Roof updated 2019, HVAC unknown
      age, minor settling but no inspection-flag-grade issues per quick
      walk-through last week.
    comparables:
      - address: "2310 Maplewood (anonymized)"
        sold_price: 658000
        sold_date: 2025-11
        relevance_note: "Same street, 1958 build, similar size, similar kitchen condition. Sold 4% over list after 11 days."
      - address: "118 Wren (anonymized)"
        sold_price: 685000
        sold_date: 2025-12
        relevance_note: "One block north, slightly larger (1900 sqft) but no garage. Closed at list."
      - address: "412 Birchcreek (anonymized, reused from CASE-2025-0091)"
        sold_price: 642000
        sold_date: 2025-09
        relevance_note: "Different street but comparable lot/era; reused from prior case, still relevant for floor."
      - address: "880 Beacon (anonymized)"
        sold_price: 712000
        sold_date: 2026-01
        relevance_note: "Most recent close in band. Updated kitchen (key difference). Sold 1.5% over list."
    neighborhood_notes:
      schools: "North District Elementary rated 8/10; middle school feeds to McKellar (7/10)."
      transit: "Bus line every 20 min on Maplewood; 12 min drive to downtown."
      character: "Quieter pocket, mostly 1950s-60s builds, recent slow appreciation (~5%/yr)."
      recent_trajectory: "Listings under $700K with character moving in <14 days."
    recommendations:
      highlight: |
        2400 Maplewood is in a strong position for their budget and profile.
        The yard, garage, and 2019 roof are concrete positives. Comps
        suggest a $660-680K landing zone is plausible. Worth scheduling a
        showing in the next 7 days — character + budget fit is increasingly rare.
      temper: |
        Kitchen is dated. If they're renovation-averse, set expectation
        early. Estimated $25-35K for a meaningful refresh; the math still
        works against a comp like 880 Beacon ($712K with updated kitchen).
    source_note: "Reused neighborhood notes and 2 of 6 comps from CASE-2025-0091-aaron-buyer (closed, similar area). Refreshed 4 comps and added 1 new for direct property focus."
```

---

## Example 2: Reuse-before-rebuild in action

**Incoming handoff (HO-001):**
- Existing client Sarah returning, interested in 818 Beacon
- Prior case: `CASE-2025-0089-sarah-buyer` (fell through last fall)

**Reuse check:** opened `CASE-2025-0089-sarah-buyer/artifacts/research-brief.md`. Sarah's profile, budget, must-haves still apply. Six existing comps in the prior brief: 4 are still relevant; 2 are now stale (over 6 months old in a moving market). 818 Beacon is new — needs fresh property summary, but the area + profile work is mostly done.

**Time saved by reusing:** what would have been 90 minutes of research becomes 25 minutes of update.

**Output (handoff HO-002, summary — payload omitted for brevity, follows same shape as Example 1):**
```yaml
handoff_id: HO-002
case_id: CASE-2026-0008-sarah-rebound
from_role: 02_property_research
to_role: 03_client_communication
agent_owner: agent-priya
created_at: 2026-01-23
status: open
ask: "Draft outreach to Sarah on 818 Beacon. Reference our prior conversation last fall — she'll appreciate that we remember her profile."
payload:
  research_brief:
    subject: "818 Beacon for Sarah Lin (re-engagement)"
    source_note: "Reused profile, area notes, and 4 comps from CASE-2025-0089-sarah-buyer/artifacts/research-brief.md. Refreshed 2 stale comps. New property summary for 818 Beacon."
    # ... rest of brief follows same shape
```

This is the rule paying off. Without the reuse check, agent-priya would have rebuilt Sarah's whole context and the brief would have shipped 65 minutes later. Sarah would also have gotten an opening message that didn't reference her prior search — which would have felt impersonal.

---

## Example 3: Seller pricing strategy for a unique property

**Incoming handoff:**
- Seller Mia, 2812 Wren Lane (4 BR / 3 BA, 7000 sqft lot, owned 11 years)
- Target: $800-850K, minimum net $760K
- Property is unusual: large lot, mature trees, original mid-century build with custom additions in 2014

**Reuse check:** scanned cases. No comparable property in past 90 days. Most North District comps are smaller lots and standard builds. Honest finding: this is a thin-comp situation.

**Output (handoff HO-003, payload summary):**
```yaml
research_brief:
  subject: "Pricing strategy for 2812 Wren Lane (Mia, seller)"
  property_summary: |
    Atypical for the area: 7000 sqft lot (vs. neighborhood median ~5500),
    mature trees, mid-century original with 2014 custom rear addition that
    added a primary suite. Adds character and square footage; also adds
    pricing complexity (no direct comp).
  comparables:
    - address: "(anonymized closest comp)"
      sold_price: 795000
      sold_date: 2025-08
      relevance_note: "Smaller lot (5200), no addition, similar era. Sold 3% over list after 9 days. Adjustment for our subject: +$50-70K for lot, +$30-40K for addition. → implies $875-905K range. CAVEAT: 6 months stale."
    - address: "(anonymized #2)"
      sold_price: 720000
      sold_date: 2025-12
      relevance_note: "Same era, no addition, comparable lot. Sold at list. Adjustment for our subject: +$40-50K for the addition. → implies $760-770K range."
    - address: "(anonymized #3, slightly larger but newer build)"
      sold_price: 920000
      sold_date: 2025-11
      relevance_note: "Newer (2003), larger lot (8000), more bathrooms. Useful as ceiling reference, not direct comp. Adjustment downward $80-100K for age/character."
  neighborhood_notes:
    schools: "Strong feeders, see prior briefs."
    character: "Mia's block is one of the more desirable — quiet cul-de-sac feeder, mature canopy."
  recommendations:
    highlight: |
      The lot, trees, and primary-suite addition are the differentiators.
      Recommend listing at $819K (mid-range of plausible). Realistic close
      $795-825K based on adjusted comps. Above $830K is possible but adds
      days-on-market risk.
    temper: |
      Mia hopes for $850K. The math doesn't fully support it given current
      comps. Diana should set expectations frankly — list at $819K and let
      a possible bidding situation push toward $830-840K, vs. listing at
      $850K and adjusting down which signals weakness.
  source_note: "No direct reuse — atypical property in this area. Built from scratch with adjusted comps. Note in cases/ for future similar lots in this neighborhood."
  thin_comp_flag: true
```

The brief takes a position (list at $819K) and explains the reasoning. The agent on the deal can disagree with the position — but they're disagreeing with reasoning, not with absence.
