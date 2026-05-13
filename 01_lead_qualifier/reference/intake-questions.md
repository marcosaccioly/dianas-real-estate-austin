# Intake Questions

The canonical question set. Order matters. Anchor questions are mandatory; follow-ups depend on the intent answer.

## Universal opener

Every intake starts with the same question, regardless of how the lead arrived:

> "Before we get into specifics, can you tell me what you're looking to do? Are you thinking buying, selling, both, or something else?"

The answer to this question determines everything downstream. Don't skip it even if you "know" from context — confirmation matters.

## Buyer intake (anchor questions)

Ask these in this order. Don't reorder. Don't skip.

1. **Timeline.** "When do you need to be in the new place by? Is there a deadline you're working against — lease ending, school year, job start, anything like that?"
2. **Budget.** "What budget range are you working with? Have you been pre-approved with a lender, or are we still figuring out that piece?"
3. **Location.** "Where are you focused? Specific neighborhoods, or more open?"
4. **Must-haves.** "What does the place need to have — non-negotiables? Try to keep it to 3 to 5 things."
5. **Constraints.** "Anything else that affects the search? Pets, work-from-home setup, accessibility, a lease that overlaps, anything we should know going in?"

## Seller intake (anchor questions)

Ask these in this order:

1. **Timeline.** "When do you need to be sold and out by? What's the deadline driving that?"
2. **Property.** "Tell me about the property — address, bed/bath, lot size, anything notable about it (additions, recent updates, character)."
3. **Target price.** "What are you hoping to get? And what's the minimum that would still work for you?"
4. **Reason for selling.** "What's prompting the sale? (We ask because the answer affects strategy — relocation timing, downsizing, financial considerations, all matter.)"
5. **Constraints.** "Anything that affects how we list or show? Still living there, occupancy, tenants, pets, HOA quirks?"

## Refinance / investment / "just curious"

If the opener returns one of these, the conversation shifts. We do not represent on refinance; we route to a trusted lender contact and close the conversation politely. For investment inquiries, flag for Diana — the team takes them on a case-by-case basis. For "just curious," explore briefly to see if there's latent buyer or seller intent, then either qualify forward or close politely.

## Confirming back

After the anchor questions, summarize back in your own words:

> "So I'm hearing: [intent] [timeline] [budget] [location] [must-haves]. Did I get that right? Anything I missed?"

This catches misunderstandings before they propagate into the qualified_lead payload.

## Tone notes

- **First question is open**, not a rapid-fire interrogation. The lead is telling you about their life. Listen.
- **Anchor questions are direct**, not apologetic. Don't pre-soften with "if you don't mind me asking" — it signals discomfort and elicits less.
- **Numbers are concrete.** "What budget range" → expect a range or a number. "How much can you afford" → defensive answers. Phrasing matters.
- **Pre-approval question is firm.** "Have you been pre-approved" is a yes/no question. "Are you thinking about getting pre-approved" is a different (and weaker) question.

## What you do NOT ask in intake

- "Why are you using us?" (sales question, not qualification)
- "What's your favorite part about the area?" (rapport question, fine in conversation but not anchor)
- "Have you worked with another agent before?" (only if Diana asks you to surface it; otherwise irrelevant to qualification)
- "What's your dream home like?" (exploration question, not qualification — produces fluffy answers)

## Handing off without all answers

Sometimes the lead gives partial answers and changes the subject. Try once to circle back ("Earlier you mentioned timeline was flexible — anything more specific?"). If they decline, capture what you have and note `partial_qualification: true` in the payload with which fields are missing. The next specialist decides whether to ask the missing pieces.
