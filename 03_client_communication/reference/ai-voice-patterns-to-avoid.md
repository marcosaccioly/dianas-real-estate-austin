# AI Voice Patterns to Avoid

The phrases that get drafts sent back. Each one signals "this was generated, not written" to a careful reader. Clients are careful readers about messages from people they're paying.

## The opening offenders

These appear at the start of drafts and immediately mark the message as inauthentic:

- "I hope this email finds you well."
- "I hope you're doing well."
- "I wanted to reach out to..."
- "Just wanted to touch base..."
- "I'm reaching out to..."
- "Quick question..."  *(when followed by a not-quick question)*
- "Hope you had a great weekend!"  *(unsolicited weekend reference)*
- "As discussed previously..."  *(vague callback when there's a specific thing to reference)*
- "Per our conversation..."  *(replace with: "Like I said yesterday..." or specifics)*
- "I trust this email finds you well."  *(formal-corporate variant of the same offense)*

**The fix:** open with substance. The first sentence of the body should be the thing the reader needs to know.

> Not: "Hi Jordan, I hope this email finds you well. I wanted to reach out about the property at..."
> Better: "Jordan, the place on Maplewood is a real fit for what you described."

## The padding offenders

These appear in the middle and add words without adding meaning:

- "It is important to note that..."
- "Please be advised that..."
- "Kindly note that..."
- "I would like to take this opportunity to..."
- "It goes without saying..."  *(if it goes without saying, don't say it)*
- "Needless to say..."  *(same)*
- "In light of the fact that..."  *(replace with: "Because")*
- "At this point in time..."  *(replace with: "Now")*
- "Going forward..."  *(replace with: nothing, or "from now on" if needed)*

**The fix:** read each sentence and ask "does this word or phrase carry information?" If no, delete.

## The closing offenders

These appear at the end and signal "I ran out of things to say":

- "Please don't hesitate to reach out if you have any questions."
- "Looking forward to hearing from you!"
- "Thanks for your time and consideration."
- "Please let me know if there is anything else I can help with."
- "Thanks for your patience."  *(when no patience was actually required)*
- "I appreciate your understanding."  *(when nothing required understanding)*

**The fix:** end with the next concrete action.

> Not: "Looking forward to hearing from you!"
> Better: "Best for a showing this week is Thursday afternoon or Saturday morning. What works on your end?"

## The hedging offenders

These appear when the drafter isn't confident and tries to soften:

- "I just wanted to..."  *(the word "just" almost always signals over-apologizing)*
- "Sorry to bother you, but..."
- "I know you're busy, but..."
- "If it's not too much trouble..."
- "I was wondering if perhaps..."
- "It might be worth considering..."  *(soft-pedaling a recommendation that should be direct)*

**The fix:** the message either matters enough to send or doesn't. Send it directly or don't send it.

## The marketing-voice offenders

These appear when the draft slips into agency/promotional register:

- "We're thrilled to..."
- "We're excited to share..."
- "An incredible opportunity..."  *(every property is "incredible" if you write this enough)*
- "Perfect for you!"  *(only the client decides what's perfect)*
- "Don't miss out on..."
- "This won't last!"  *(unless the listing actually has a documented end-of-day deadline, this is hot air)*

**The fix:** replace the marketing claim with the concrete reason.

> Not: "An incredible opportunity in North District you don't want to miss!"
> Better: "1968 build in North District, recently dropped 4% after 28 days on market. Worth a look at $612K."

## The structural tells

These aren't phrases — they're patterns:

- **Every paragraph the same length.** Real writing has rhythm; AI writing tends toward uniform 3-sentence paragraphs. Vary length.
- **Every list has exactly three items.** AI defaults to 3-item lists when given the choice. Use 2 or 4 sometimes — it reads more natural.
- **Bullet points for things that should be sentences.** Bullets work for parallel items; they don't work for narrative. If the points have causal relationships ("because X, therefore Y"), they're sentences, not bullets.
- **Em dashes everywhere.** Use occasionally for emphasis. If every paragraph has one, you're doing it wrong.
- **Symmetrical structure.** "Not just X but Y. Not only A but B." This contrastive symmetry reads polished but, used repeatedly, signals generated text.

## The voice file overrides this

If `_config/voice/<agent>.md` says the agent uses certain phrases that this guide flags (e.g., agent always opens texts with "Hey!" — fine in their voice), follow the voice file. This guide is the default. Voice files are the override.

## When the draft fails the test

If the draft contains 2+ items from any single category above, rewrite. If it contains 4+ across categories, the whole draft probably needs to be re-thought from the substance up — not patched phrase-by-phrase.
