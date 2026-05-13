# Examples — 01_lead_qualifier

Three examples showing the qualifier moving through different lead types. Each shows the conversation summary and the resulting handoff payload.

---

## Example 1: Active buyer, ready to move

**Conversation summary** (call with Jordan, ~12 minutes, agent-marcus took the call):

- Intent: buyer (couple, first home together)
- Timeline: 3-6 months, lease ends in May
- Budget: pre-approved at $720K, comfortable up to $700K monthly
- Location: North District preferred, also open to East Riverside if value justifies
- Must-haves: 3 BR, 2 BA, yard for a dog, parking
- Nice-to-haves: walkable to coffee, updated kitchen, character (not new build)
- Constraints: pre-approval expires August; need to close before then

**Handoff produced:**
```yaml
handoff_id: HO-002                          # HO-001 was orchestrator → qualifier
case_id: CASE-2026-0007-jordan-buyer
from_role: 01_lead_qualifier
to_role: 02_property_research
agent_owner: agent-marcus
created_at: 2026-01-22
status: open
ask: "Pull research brief: North District + East Riverside, $600-700K, 3 BR / 2 BA SFR or townhome with yard, character preferred over new build. Also pull 818 Maplewood specifically (their original interest)."
payload:
  qualified_lead:
    intent: buyer
    budget_range: "$600,000 - $700,000"
    timeline: "3-6 months (pre-approval expires August 2026)"
    location_preferences:
      - "North District (preferred)"
      - "East Riverside (if value justifies)"
    must_haves:
      - "3 bedrooms"
      - "2 bathrooms"
      - "Yard (have a dog)"
      - "Parking"
    nice_to_haves:
      - "Walkable to coffee/groceries"
      - "Updated kitchen"
      - "Character (not new build)"
    constraints:
      - "Pre-approved at $720K, expires August 2026"
      - "Need to close before pre-approval expires"
      - "Currently leasing, lease ends May 2026"
  next_step_taken_by_qualifier: "Sent confirmation email summarizing what we discussed; promised research brief within 48h."
```

---

## Example 2: Seller via referral, ready to list

**Conversation summary** (call with Mia, ~18 minutes, Diana took the call — referral from a past client):

- Intent: seller
- Timeline: list within 30 days, want to be sold by school year start (August)
- Property: 2812 Wren Lane, North District, 4 BR / 3 BA, lot 7000 sqft, owned 11 years
- Target: hopes for $850K, would accept $800K, needs net at least $760K after costs
- Reason for selling: kids out of the house, downsizing, also relocating closer to family
- Constraints: still living in the house, two kids' bedrooms still set up; flexible on showings with 24h notice
- Already had two casual conversations with another agent but felt rushed

**Handoff produced:**
```yaml
handoff_id: HO-002
case_id: CASE-2026-0009-mia-seller
from_role: 01_lead_qualifier
to_role: 04_transaction_coordinator
agent_owner: diana
created_at: 2026-01-23
status: open
ask: "Initiate listing kickoff for Mia at 2812 Wren Lane. She's ready, wants to list within 30 days, target close before school year. Coordinator to scope listing prep, 04 hands back to 03 for listing comms once research provides pricing."
payload:
  qualified_lead:
    intent: seller
    target_sale_price: "$800,000 - $850,000"
    minimum_acceptable_net: "$760,000"
    timeline: "List within 30 days, sold by August 2026"
    property_address: "2812 Wren Lane, North District"
    property_summary: "4 BR / 3 BA, 7000 sqft lot, owned 11 years"
    must_haves:
      - "24h showing notice (still occupied)"
      - "Net at least $760K after costs"
    constraints:
      - "Still residing in the house"
      - "Two kids' bedrooms set up — light staging only"
    context:
      - "Referral from past client — relationship warm"
      - "Felt rushed by another agent — Diana to set tone of 'we move at your pace'"
  recommended_chain: new_inquiry_seller → contract_to_close (eventually)
  next_step_taken_by_qualifier: "Diana confirmed listing prep meeting Friday at the property."
```

---

## Example 3: Long-timeline lead, route to nurture

**Conversation summary** (call with Tomás, ~9 minutes, agent-priya took the call):

- Intent: buyer, but exploratory
- Timeline: 9-12 months, possibly 18 (job change pending)
- Budget: thinks $500-600K, hasn't been pre-approved
- Location: open, wants to "see what's out there" — mentioned three different parts of town
- Must-haves: 2+ BR, dedicated office space (works from home)
- Constraints: needs to sell current condo first, hasn't decided when

**Handoff produced:**
```yaml
handoff_id: HO-002
case_id: CASE-2026-0010-tomas-nurture
from_role: 01_lead_qualifier
to_role: 03_client_communication
agent_owner: agent-priya
created_at: 2026-01-23
status: open
ask: "Set up nurture cadence for Tomás. Long timeline, undecided, needs to sell current place first. Quarterly check-in plus market-update emails. Not active research yet."
payload:
  qualified_lead:
    intent: buyer
    budget_range: "$500,000 - $600,000 (estimate, no pre-approval yet)"
    timeline: "9-18 months"
    location_preferences:
      - "Open — mentioned North District, East Riverside, Old Town"
    must_haves:
      - "2+ bedrooms"
      - "Office space (works from home)"
    constraints:
      - "Needs to sell current condo first"
      - "Job change pending — affects timing and budget"
      - "No pre-approval yet"
  recommended_chain: nurture_loop
  cadence_recommendation:
    type: nurture
    initial_email: "Within 48h — thank-you, set expectations, share area-overview email or 2 listings as orientation."
    ongoing: "Quarterly check-in calls; monthly soft-touch market update."
    re-trigger_conditions:
      - "Pre-approval secured"
      - "Decides to list current condo"
      - "Timeline shortens to <6 months"
  next_step_taken_by_qualifier: "Sent welcome email with link to neighborhood overview piece. Calendared 90-day check-in."
```

---

## What these examples teach

- **Disqualified leads still get a payload.** None of these three were disqualified, but if Tomás had been hostile or evasive, the payload would still have been produced — just routed to `03` for a polite-decline draft.
- **The qualifier never starts the next-specialist's work.** The qualifier captures budget; doesn't pull comps. Captures timeline; doesn't draft a listing presentation.
- **The "next step taken by qualifier" field exists** because the lead is now waiting for *something*. Either you sent a confirmation email or you didn't — either way, the next specialist needs to know.
