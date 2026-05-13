# Disqualification Criteria

What "not a fit" looks like and how to disqualify cleanly. Disqualification is a normal outcome, not a failure. The system depends on it — letting marginal leads into research wastes downstream specialist time.

## Hard disqualifiers (clear-cut, route to polite decline)

**Out of geographic service area.** Outside Austin metro. We do not represent here. Route to `03_client_communication/` for polite decline + referral to a trusted out-of-area agent if we know one.

**Out of property-type scope.** Commercial, multi-family above 4 units, raw land outside specific cases, mobile/manufactured homes outside specific cases. Confirm with Diana if uncertain — sometimes a long-relationship client gets a yes outside our normal scope.

**Outside budget viability.** A buyer with a $200K budget in current Austin metro. We can refer to specific lender programs or partner agents who specialize in entry-level. We don't pretend we can serve them well.

**Pre-existing representation.** Lead is already under contract with another agent (buyer's agreement or listing agreement). We do not poach. Polite decline + offer to follow up if the relationship ends.

## Soft disqualifiers (try once to qualify forward, then route to nurture or polite decline)

**Timeline indefinite or very long (>12 months) AND no specific intent.** "I'm just curious about the market" is fine for a 90-day check-in but not for active research. Route to `03_client_communication/` for nurture cadence (`nurture_loop` chain). If they decline the nurture, polite decline.

**Refuses to share budget after asking twice.** Without a budget range, the qualifier can't produce a payload that downstream specialists can act on. Try one more time framing the question differently ("Even a wide range — are we talking under $500K, $500-800K, above $800K?"). If still nothing, mark `disqualification_reason: incomplete_intake_uncooperative` and polite decline.

**Contradictory answers within the intake.** Says budget is $400K, then mentions a property they're touring at $750K, then says "I might go up to a million." If the lead doesn't know what they're looking for, we can't qualify them. Route to nurture with note that they need internal alignment before we can help.

**Unrealistic expectations seller-side.** Seller wants $X for a property that would honestly sell at $0.7X based on rough comps. The qualifier doesn't pull comps — that's `02`'s job — but the qualifier should flag if the lead's stated target is wildly out of band based on quick context. Route to Diana for a pricing reality conversation before we commit to the listing.

## Behavioral disqualifiers (sometimes hard, sometimes soft — judgment required)

**Hostile or disrespectful in initial conversation.** Tone matters. We work with people for months, sometimes years. If the first 10 minutes are unpleasant, the next 6 months will be worse. Polite decline + flag to Diana so she's aware.

**Repeatedly evades structured questions.** Some leads are private; that's fine. Some leads are evasive because they're not serious; that's not. Try twice to get answers. If still evasive, mark `disqualification_reason: not_actionable` and polite decline.

**Lying detected (or strongly suspected) about pre-approval, current ownership, finances.** One-strike. Polite decline. Flag to Diana.

**Time-vampire signals.** Wants 5 calls before agreeing to anything, repeatedly schedules and cancels, asks for extensive market analysis "just to see," but never commits. Route to nurture once. If pattern continues during nurture, polite decline.

## What disqualification is NOT

- It is **not** turning away anyone who isn't an "ideal" client. Boutique doesn't mean precious. Diana built the practice on serving real people through real situations, including messy ones.
- It is **not** judging the lead's worthiness. It's matching their needs to whether we can serve them well right now.
- It is **not** silent. Every disqualified lead gets a handoff to `03_client_communication/` with `comm_draft_request: polite_decline` payload. The lead deserves a clean closing message.

## The polite decline payload

When you disqualify, the handoff goes to `03_client_communication/`:

```yaml
handoff_id: HO-NNN
case_id: CASE-YYYY-NNNN-shortslug
from_role: 01_lead_qualifier
to_role: 03_client_communication
agent_owner: <whoever-took-the-intake>
created_at: YYYY-MM-DD
status: open
ask: "Draft polite decline to [name]. See disqualification reason and any referral suggestion below."
payload:
  qualified_lead:
    intent: <whatever it was>
    disqualification_reason: <one of: out_of_scope_geo | out_of_scope_type | budget_mismatch | pre_existing_representation | incomplete_intake_uncooperative | unrealistic_expectations | behavioral_red_flags | other>
    notes_for_decline_draft: "What the lead said about their situation (briefly), so the decline acknowledges them as a person."
    referral_suggestion: "<name of trusted partner agent or lender we'd refer to, if any. Otherwise: none.>"
```

The decline draft is short, warm, and specific. It does not over-explain. It does not pretend we might re-engage if circumstances change unless that's actually true.
