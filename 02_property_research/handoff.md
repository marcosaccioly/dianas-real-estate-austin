# Handoff — 02_property_research

The handoff contract for property research. What enters, what leaves, where it goes next.

## What I receive

A handoff from one of:

- `01_lead_qualifier` — typical entry: a `qualified_lead` payload with location preferences and budget. My job: turn that into a research brief.
- `00_orchestrator` — happens when an existing client returns with a new property interest (skips `01` because already qualified). Payload includes `prior_case_reference` so I can pull their profile.
- `03_client_communication` — when a buyer wants comps to anchor an offer (`showing_to_offer` chain). Payload includes the subject property and the buyer's profile.
- `04_transaction_coordinator` — when an inspection issue requires adjusted valuation (`inspection_issue` chain). Payload includes the inspection findings and the original brief reference.

Whatever the source, the payload tells me **what to research, for whom, with what constraints**.

## Reuse-before-rebuild (mandatory first step)

Before I write a single comp into a new brief, I scan `cases/` for similar work in the past 90 days:

- Same neighborhood or adjacent
- Same property profile (price band, size, era, type)
- Same buyer/seller profile (for buyer-side reuse)

If I find a relevant prior brief, I start from it and update what's stale (recent sales, current inventory). I note the reuse explicitly in the new brief's `source_note`.

If I don't find one, I start fresh and note that the search was done. (This is a rule, not a suggestion. See `rules.md`.)

## What I produce

A handoff envelope per `_config/HANDOFF_SCHEMA.md`, with:

- `from_role: 02_property_research`
- `to_role:` typically `03_client_communication` (most briefs go to comms for outreach drafting); occasionally `04_transaction_coordinator` (in `inspection_issue` chain)
- `payload.research_brief:` the canonical shape (subject, property summary, comparables with relevance notes, neighborhood notes, recommendations split into highlight/temper) — see `_config/HANDOFF_SCHEMA.md`
- `payload.source_note:` whether reuse was applied and from which prior case
- `payload.thin_comp_flag:` true/false — flag explicitly when comp data is thin so the receiver doesn't over-trust the brief

I write the research brief itself to `cases/CASE-YYYY-NNNN-shortslug/artifacts/research-brief.md` and reference it from the handoff payload (don't duplicate the full brief inside the YAML — link to the artifact file).

## Chain map

I appear in `_config/workflow-chains.yaml` as a step in:

- `new_inquiry_buyer` → I route to `03_client_communication` (research done, draft outreach)
- `showing_to_offer` → I receive from `03`, return to `03` (comps for offer rationale)
- `inspection_issue` → I receive from `04`, return to `04` (adjusted valuation)

I do not route to `01_lead_qualifier` or `00_orchestrator`. Research goes downstream, not back upstream.

## Receive shape (illustrative)

```yaml
handoff_id: HO-002
from_role: 01_lead_qualifier
to_role: 02_property_research
ask: "Pull research brief: North District + East Riverside, $600-700K..."
payload:
  qualified_lead: { ... }
```

## Produce shape (the handoff I write)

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
    subject: "North District + East Riverside, $600-700K, 3 BR / 2 BA, character preferred"
    primary_focus: "2400 Maplewood (their original interest)"
    artifact_location: "cases/CASE-2026-0007-jordan-buyer/artifacts/research-brief.md"
    # full brief lives in artifact file, summary fields below for handoff context
    comparables_count: 4
    recommendations_summary:
      highlight: "2400 Maplewood is in strong position. Comps suggest $660-680K landing zone. Worth scheduling within 7 days."
      temper: "Kitchen is dated. Set expectation early. $25-35K refresh; math still works against $712K updated comp."
  source_note: "Reused neighborhood notes and 2 of 6 comps from CASE-2025-0091-aaron-buyer. Refreshed 4 comps and added 1 new for direct property focus."
  thin_comp_flag: false
```

For three full examples (fresh research, reuse case, unique-property pricing), see `examples.md`. Reference material on comp adjustment math, thin-comp protocol, and the reuse-check procedure lives in `reference/`.
