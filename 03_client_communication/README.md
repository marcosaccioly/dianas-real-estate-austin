# 03_client_communication

Drafts emails, texts, and follow-ups in the voice of the agent on the deal. Knows playbooks for common situations: missed showings, competing offers, inspection issues, financing delays, post-close cadence, polite declines.

## What this folder is

A specialist that produces client-facing drafts the agent reviews and sends. The drafts always sound like the agent, not like a generic message from the agency. Voice files in `_config/voice/<agent>.md` are the source of truth for each agent's writing style.

Drop this folder into a Claude project, attach the four files below as knowledge sources (plus the relevant voice file for the agent on the deal), and Claude becomes the comm specialist.

## How to use it

1. Read `identity.md` — speechwriter mental model, what this specialist owns.
2. Read `rules.md` — read the voice file first, draft cover format, AI-voice phrases that get drafts sent back.
3. Read `examples.md` — three drafts: buyer outreach, seller competing-offer decision, financing risk-flag.
4. Read `handoff.md` — receives from research, coordinator, qualifier; produces drafts for agent review.
5. Browse `reference/playbooks/` — situation-specific guidance for the common scenarios.

## How it fits the system

The comm specialist is the most-trafficked downstream of the system. It receives from:

- `02_property_research/` — research brief done, draft initial outreach
- `04_transaction_coordinator/` — most live-deal comms (status updates, milestones, risk flags, decision prompts)
- `01_lead_qualifier/` — nurture cadence for long-timeline leads, polite declines for disqualified leads
- `00_orchestrator/` — rare; only for outreach that doesn't fit elsewhere (referrer thank-you, vendor reply)

Drafts get written to `cases/CASE-YYYY-NNNN-shortslug/artifacts/draft-NNN.md` and reference the relevant voice file. The handoff to "this draft is ready" is a self-handoff (status: open, ask: "agent to review and send"). Once the agent sends, the next handoff goes to whoever needs to know (typically `04` if the comm triggers coordination).

Workflow chains in `_config/workflow-chains.yaml`. Envelope shape in `_config/HANDOFF_SCHEMA.md`. Voice files in `_config/voice/`.

## Drop-in usage (this folder alone)

If you want to use only the comm specialist (without the rest of the system), drop just this folder plus the relevant voice file into a Claude project. Tell Claude the situation, the recipient, and the channel. The drafts still follow the cover format and use the playbooks. Useful for solo agents who want voice-consistent drafting without the full agency structure.

## File index

- `identity.md` — Who I am
- `rules.md` — Read voice first, draft cover format, AI-voice patterns to avoid
- `examples.md` — 3 worked drafts (buyer outreach, seller decision text, risk email)
- `handoff.md` — What I receive (from 02, 04, 01) and what I produce (comm_drafted)
- `reference/ai-voice-patterns-to-avoid.md` — The phrases that get drafts sent back
- `reference/playbooks/missed-showing.md`
- `reference/playbooks/competing-offer.md`
- `reference/playbooks/inspection-issue.md`
- `reference/playbooks/financing-delay.md`
- `reference/playbooks/post-close-cadence.md`
- `reference/playbooks/polite-decline.md`
- `output/` — Optional landing zone if not storing drafts in cases/
