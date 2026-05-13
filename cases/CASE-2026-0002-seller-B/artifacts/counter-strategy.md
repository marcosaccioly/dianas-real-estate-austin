# Counter-Offer Strategy Memo (internal)

**Date:** 2026-02-08
**Prepared by:** 04_transaction_coordinator (with input from 02_property_research)
**For:** Diana (lead agent), reference for the seller-decision conversation
**Not for the client.** This memo is the internal reasoning; the client conversation gets a 5-sentence text per the situation (Seller B at recital tonight).

## Situation

Listing went live 2026-02-02 at $819K. Six days on market. Two offers in motion as of today (2026-02-08):

- **Offer A:** $805,000, written 9am today. Conventional financing, 25% down. $50K earnest. 30-day close. No contingencies beyond standard. Buyer's agent indicated their client is firm at $805K and will not escalate. Offer expires end of day.
- **Offer B (expected):** approximately $815,000, expected tonight from the couple who toured Saturday. They explicitly indicated they would write tonight after running it by their lender. Less is known about their structure (financing type, contingencies, close timeline) until the offer arrives.

## Three options for Seller B

### Option 1: Counter Offer A today

Counter at $815K. Reasoning: Offer A is structurally strong (conventional, 25% down, no extra contingencies, fast close). $10K above their offer is a reasonable counter; even if they say no, we still have the expected Offer B tonight as a backup.

**Probability of acceptance:** Moderate. Buyer's agent said "firm at $805K," but firmness often softens with a small ask. Probably 40-50% they accept; 30% they counter at $810K (we accept); 20% they walk.

**Risk:** If they walk and Offer B comes in lower than expected (say $810K instead of $815K), we just lost the higher-and-more-structural offer. Net regret.

### Option 2: Accept Offer A today

Lock in $805K, conventional financing, 30-day close. Done.

**Pros:** Certainty. Strong structure means low fall-through risk. Closes by early March.

**Cons:** Leaves money on the table. Offer B is expected at ~$815K; even discounting for expectation, the EV of waiting one evening is positive.

**Right answer when:** Seller B values speed over price more than the math suggests, or has reason to want the deal done before tonight (which she hasn't indicated).

### Option 3: Wait for Offer B tonight, then decide

Hold both options open. When Offer B arrives, evaluate against Offer A side-by-side. Then either:
- Counter the better one
- Accept the better one
- Counter both and let them bid (uncommon but possible if structure is comparable)

**Pros:** Maximum information before deciding. Both offers have until end of day tomorrow at the latest (Offer A expires EOD today, but the buyer's agent will likely extend if we ask, especially if we hint at competing interest).

**Cons:** Adds half a day of uncertainty. Very small risk that Offer A walks early if they sense delay.

## Diana's recommendation

**Option 3: Wait for Offer B tonight.**

Reasoning:
- Information value of waiting is high (the difference between $805K certain and $815K expected is real money for a small time investment).
- Risk of losing Offer A by waiting is low — buyer is structurally strong and emotionally committed (they wrote at 9am, not at the deadline).
- Offer A's "firm at $805K" is a negotiating posture; we'll find out the truth either by countering or by letting Offer B arrive and re-evaluating.
- If Offer B arrives weaker than expected, we counter Offer A at $810K and likely close at $810-815K. Worst-case still beats accepting $805K.
- If Offer B arrives stronger than expected, we counter Offer A or accept Offer B; either way we beat $805K.

The only scenario where Option 3 underperforms Option 1 or 2 is: Offer A walks before tonight AND Offer B comes in below $805K. Both unlikely; together very unlikely.

## What goes to Seller B

A 5-sentence text laying out:
1. Offer A is in at $805K conventional.
2. Offer B expected tonight at ~$815K.
3. Three options: counter A, accept A, wait for B.
4. Diana's read: wait for B.
5. Seller B responds "wait" or calls.

Draft is in HO-008 payload (channel: text, recipient: Seller B). Diana will send after reviewing.

## What to do once Seller B decides

- If "wait": coordinator monitors for Offer B tonight; once received, prepares side-by-side comparison memo and triggers HO-009 (next strategy comm).
- If "accept A": coordinator triggers `contract_to_close` chain handoff to 03 with kickoff comms (acceptance to listing-side, status email to Seller B with closing timeline).
- If "counter A at $815K": coordinator drafts counter, gets Seller B sign-off, sends to listing-side, monitors for response with EOD deadline.

## Notes for the case

This is a clean illustration of the `competing_offer_received` chain. The handoff log will show the loop: 04 → 03 (HO-008) → 03 → 04 (HO-009 once decision made) → 04 → counterparty (out-of-system action). The whole sequence should resolve within 24 hours.
