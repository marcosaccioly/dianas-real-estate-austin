# Thin Comp Protocol

When the data is thin — too few comps, none truly comparable, or unusual subject property — the brief still has a job. Don't pad. Flag.

## Symptoms of thin comps

- Fewer than 3 comparables within reasonable adjustment range.
- All available comps are >6 months stale in a moving market.
- Subject property has unusual features (atypical lot, custom build, unique zoning) with no direct match.
- Neighborhood is in transition (recent rapid appreciation or correction) and recent comps don't represent current market accurately.

## What NOT to do

**Don't stretch comps to fill the brief.** Two stretched comps with $80K of adjustments each are worse than two honest comps with $20K of adjustments and a third labeled "directional only — significant adjustments."

**Don't pretend confidence you don't have.** A brief that takes a confident position on thin data is more dangerous than a brief that says "thin data; here's what we can say with what we have." Confidence theater hurts the agent on the deal more than honest uncertainty does.

**Don't outsource the judgment to the agent.** "Here are 7 comps, you decide" is a non-brief. The brief still takes a position; the position is just appropriately hedged.

## What to do

### Step 1: Mark `thin_comp_flag: true` in the handoff payload

This signals the receiver (`03_client_communication/`) that the comm built on this brief should set expectations carefully. It's a structural signal, not just a note in prose.

### Step 2: In the brief, lead with the data limitation

Don't bury it. The brief opens with:

> **Data note:** Only 2 directly comparable sales in the past 6 months; both required significant adjustments. Recommend treating recommendations as directional, not pricing-grade.

### Step 3: Use whatever comps exist with explicit adjustment math

Even if a comp requires $80K of adjustments, include it WITH the adjustments shown. Better: "comp at $720K, adjusted to $640K for these reasons" than: "no comp." The agent on the deal can read the adjustment math and decide whether to trust it.

### Step 4: Use directional/non-adjusted reference points

Sometimes the most useful number is the wrong-but-directional one:

- "Closest condition-comparable sold $680K but is 1 mile away in a different micro-market."
- "Same micro-market sold $750K but is significantly larger and recently renovated."
- "These bracket the subject. Adjusting both, plausible range $640-680K."

This is a different kind of analysis — bracketing rather than direct comparison — and the brief should label it as such.

### Step 5: Recommend the agent's ask, NOT the price

When comps are thin, the brief's recommendation isn't a price. It's a process:

- "Recommend listing at $X with 21-day re-evaluation if no offers."
- "Recommend the buyer's offer be conditional on inspection results given limited comp visibility."
- "Recommend a soft pre-marketing period (10 days) to test interest before public listing."

The agent on the deal can use these recommendations to manage client expectations. A "trust me, $X" recommendation on thin data backfires.

## Atypical-property checklist

When the subject is unique (custom build, unusual lot, additions that change comparable category), use this checklist:

- [ ] Identify the most-direct comparable AND say what makes it most-direct.
- [ ] Identify the next-closest comp in each adjustment dimension (size, condition, location, era).
- [ ] Note explicitly which adjustment dimensions are doing the most work.
- [ ] Recommend a confidence interval, not a point estimate, for plausible value.
- [ ] Flag whether the property would benefit from pricing strategies that don't depend on tight comps (auction-style, soft pre-market, "best offer by date").

## Reuse when thin

Even when data is thin for a fresh research request, reuse-before-rebuild still applies. A prior case in the same micro-market — even if the subject was different — likely has neighborhood notes, a school assessment, and area trajectory data that don't have to be rebuilt. Pull those forward; the thin part is the comp set, not the area context.

## Document the thin-comp brief in cases

Mark `thin_comp_flag: true` in the case's handoff log so the next researcher in the same area knows the context was hard. If three thin briefs accumulate for an area within a year, the team should discuss the area in `ops/friday-review.md` — recurring thin-comp situations sometimes signal a market segment we should reconsider serving, or a research approach we should change.
