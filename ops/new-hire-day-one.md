# New Hire — Day One

The literal hour-by-hour for a new team member's first day with the system. You walk out of today operational on the basics. You'll keep learning for weeks; that's expected. The bar for today is: by EOD, you can pick up a small handoff and run it cleanly.

> Read this top to bottom on day one. Don't skip ahead. The order matters because it builds context the way the system actually flows.

## Hour 1 — Orient

Read these in this order:

1. `README.md` (root). 5-7 minutes. The whole system overview. Doesn't drill anywhere; just orients you.
2. `CLAUDE.md` (root). 3 minutes. The map for AI agents using the system. Tells you where everything lives.
3. `CONTEXT.md` (root). 5 minutes. The workflow routing — how requests move through the folders.

You don't need to memorize any of this. You need to know it's there and roughly where things are.

## Hour 2 — Walk a real case end-to-end

Open `cases/CASE-2026-0001-buyer-A/`. Read in this order:

1. `case.md` first. The state and the handoff log give you the narrative.
2. `handoffs/HO-001.yaml` through `HO-004.yaml`. Read each one. Notice how the `from_role`, `to_role`, `ask`, and `payload` work together.
3. `artifacts/research-brief.md` and `artifacts/draft-001-buyer-a-outreach.md`. The actual work products that the handoffs reference.

After this hour, you should be able to describe in plain English: "A buyer reached out, the orchestrator routed to qualifier, qualifier captured profile and routed to research, research wrote a brief and routed to comms, comms drafted outreach, agent sent it." That's the basic chain. You just walked it.

## Hour 3 — Walk a more complex case

Open `cases/CASE-2026-0002-seller-B/`. Same procedure. Read `case.md` first, then handoffs in numeric order, then artifacts.

This case is more complex. It involves a seller (different chain from buyer), a transaction kickoff (involves the coordinator early), and a competing-offer situation (a known chain with a designed loop between coordinator and comms). Notice:

- The chain `new_inquiry_seller` is different from `new_inquiry_buyer`. Same orchestrator-to-qualifier start, then routes to coordinator (not research) because qualified sellers go straight to listing prep.
- The competing-offer situation triggers a known chain (`competing_offer_received`). It's not improvised; it's documented in `_config/workflow-chains.yaml`.
- The coordinator's `case.md` is the source of truth for live deal state. Notice how it's updated as handoffs happen.

After this hour, you've seen two different chain shapes and one designed loop. You're now ahead of where most new agents are at the end of week one in a normal team.

## Hour 4 — Read your specialist's folder cold

Pick the specialist you're most likely to spend time in (probably `01_lead_qualifier/` if you're new to the team, since you'll likely take some intake calls as you ramp). Read every file in that folder:

1. `identity.md`
2. `rules.md`
3. `examples.md`
4. `handoff.md`
5. `README.md` (which mostly recaps the above)
6. Browse `reference/` — open and skim the files. Don't memorize; know what's there.

Same procedure for any other specialist whose work you'll do. You don't need to read all five specialists' folders cold today. Read your primary and skim the others.

## Hour 5 — Read the voice files

`_config/voice/diana.md`, `_config/voice/agent-marcus.md`, `_config/voice/agent-priya.md`, `_config/voice/agent-jess.md` (or whatever real names exist on this team).

These are the writing styles of the people you're working with. When you draft a comm on behalf of one of them, this is the source of truth for tone. When you take a call with a client, knowing the voice of the agent who normally has that relationship helps you continue it consistently.

Then write a draft of your own voice file. It can be rough. It'll get better as you write more comms. Add it to `_config/voice/<your-name>.md`.

## Hour 6 — Shadow a real handoff

Find a senior team member who is currently in the middle of a handoff. Watch them write it. Ask:

- Why did you choose this `to_role` instead of the other obvious option?
- What did you put in `payload.context` and why?
- What did you decide NOT to include in the handoff?

The first question is the routing decision. The second is the receiver-empathy decision. The third is the trust decision (you're trusting the receiver to do their job; you don't pre-do their work in your handoff).

After this, you've watched the system work in real time. The artifacts you read in hours 2 and 3 are now connected to a person you watched produce them.

## Hour 7 — Take a real (small) handoff yourself

Find an actual incoming handoff in your inbox or specialist folder. Run it. Talk through your reasoning out loud (or to a senior team member) as you do. Write the handoff envelope. Don't send it yet — show it to a senior first.

The first one you write will probably be over-explained. That's fine. The second one you write will be cleaner. By the fifth, you'll have the rhythm.

## Hour 8 — Friday review (if it's Friday) or read the most recent friday-review

Open `ops/friday-review.md` and read this week's review (or last week's, if you started mid-week). Notice:

- The one-line status format per case.
- The "what changed this week" section.
- The "patterns or notes" section.

If you started on a Friday, attend the actual review with the team. If not, read the most recent one and ask Diana to walk you through what's different on the cases you'll be touching first.

## End of day

You should now be able to:

- Describe the system to someone outside the team in 3-4 sentences.
- Tell someone where to look in the repo for any specific kind of work.
- Open a case file and read its state without confusion.
- Take a small handoff cleanly (with senior review) on day two.

You are not yet:

- Able to write a research brief from scratch unsupervised (week 2-3).
- Able to take seller-side intake calls solo (week 3-4, after some shadowing).
- Confident running a `competing_offer_received` chain end-to-end (week 6+, after seeing one or two live).

That's the right pace. The system is built to be teachable; it's also built so that you can be useful while still learning.

## What to do tomorrow

- Read `02_property_research/reference/comp-adjustment-guide.md` and `_config/quality-standards.md`. These will deepen what you saw in the cases yesterday.
- Take another small handoff. Today's was for practice; tomorrow's is for real.
- If a friday-review happens, contribute. The new-hire perspective is useful — what was confusing? What seemed inefficient? Capture before it becomes invisible to you.

Welcome aboard.
