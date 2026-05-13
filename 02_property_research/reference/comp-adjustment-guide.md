# Comp Adjustment Guide

Heuristics for adjusting comps to the subject property. These are starting points — every situation has nuance. The point is to make the adjustment math visible, not invisible.

## The adjustment principle

Comps are rarely identical. The adjustment process answers: "If the subject were the same as this comp, what would it have sold for?" Each adjustment moves the comp's sold price closer to what the subject is worth.

A good comp brief shows the adjustments. A bad comp brief lists raw sold prices and lets the reader guess.

## Common adjustment categories

### Lot size

Rule of thumb: in residential Austin metro, lot premium varies by area. In high-density neighborhoods, lot size matters more. In suburban areas, less.

- **Inner-loop neighborhoods (high-density, walkable):** ~$15-25 per sqft of lot difference for typical 5K-7K sqft lots; can rise sharply for unusually large lots in scarce-lot areas.
- **Suburban neighborhoods:** ~$8-15 per sqft for typical 7K-10K sqft lots; flatter curve.
- **Beyond ~10K sqft:** non-linear. Ask Diana for a read on the area before assuming a per-sqft number.

### Condition

Subjective but unavoidable. Anchor on three buckets:

- **Move-in ready (no significant work needed for 5-10 years).** Reference price.
- **Updates desired (cosmetic refresh, dated kitchen/bath, minor systems aging).** -$15K to -$40K typically, depending on scope.
- **Significant work needed (full reno, deferred maintenance, major systems end-of-life).** -$40K to -$100K+, requires inspection-level visibility to estimate well.

If the subject is in a different bucket from the comp, adjust the comp accordingly. If you're guessing, say so.

### Square footage (livable interior)

In typical Austin residential, ~$200-300/sqft of livable difference is a working range. Higher in renovated, newer, or premium-area properties; lower in older inventory. Always cross-check against multiple comps because per-sqft is the most over-simplified adjustment.

### Bedroom / bathroom count

- **Adding a bedroom (without changing total sqft, e.g., a converted study):** +$10-25K, depending on layout quality.
- **Removing a bedroom (e.g., subject is 2-bed where comp is 3-bed):** -$15-30K.
- **Adding a full bathroom:** +$15-25K.
- **Half-bath to full conversion:** +$8-15K.

### Age / era

- Subject is significantly older than comp (e.g., 1950s vs. 2000s): -$10K to -$30K, more if systems are original.
- Subject is significantly newer than comp: +$10K to -$30K, but newer can also be a negative if the comp has character buyers value.

### Garage / parking

- Detached single-car garage: +$8-15K.
- Attached two-car garage vs. driveway only: +$15-25K.
- Carport vs. nothing: +$3-8K.

### Schools

This isn't a number, but it's a signal. Properties in higher-rated school zones command a premium that's already baked into recent sold prices in those zones. The adjustment, if any, is for properties IN the same neighborhood but ON different sides of a school zone boundary. Note this in the brief without trying to put a precise dollar number on it.

### Time

If the comp sold >6 months ago in a moving market, adjust for time. Rule of thumb in current Austin: ~0.5% per month either direction depending on which way the market is moving. Don't apply this for comps within ~90 days.

## Format

In the research brief, every comp comes with:

```yaml
- address: "(anonymized) 2310 Maplewood"
  sold_price: 658000
  sold_date: 2025-11
  relevance_note: |
    Same street, 1958 build, similar size, similar kitchen condition.
    Adjustments to subject:
    - Lot: subject 6500 sqft vs. comp 6200 → +$5K
    - Condition: comparable (both updates-desired) → no adjustment
    - Time: 3 months stale, market flat → no adjustment
    Net adjusted: $663K. Sold 4% over list after 11 days.
```

The relevance note shows the math. Without it, the brief is incomplete.

## When adjustments don't apply

Some properties are unique enough that adjustment math fails. See `thin-comp-protocol.md`. The honest move there is to flag thin comps explicitly rather than over-adjusting two distant comparables until they "fit."

## When the math feels wrong

Trust the gut, then check the math. If the adjusted comp ends up at a number that doesn't pass smell test (e.g., $450K in a neighborhood where everything sells $600K+), you probably have an adjustment overweighted. Walk back through and find the one that's doing too much work.
