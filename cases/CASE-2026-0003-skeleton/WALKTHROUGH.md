# Walk this yourself

A 45-60 minute self-test. By the end you've written three real handoffs and produced one comm draft. You'll see the friction the docs hide.

> **Why this exists.** The two pre-loaded cases (`CASE-2026-0001-buyer-A`, `CASE-2026-0002-seller-B`) show you the system *working*. They don't show you the system *being used*. This case forces the second.

## Before you start

Read these three files first (10 minutes). Don't skim. The walkthrough assumes you've read them:

1. [`../../START_HERE.md`](../../START_HERE.md) — the task-based map.
2. [`../../CONTEXT.md`](../../CONTEXT.md) — how requests flow between specialists.
3. [`./case.md`](./case.md) — the incoming inquiry you're about to route.

Then pick an agent identity. For this walkthrough you're **agent-marcus** (because Diana, who received the text, will want this delegated to a junior agent given the long timeline). Open [`../../_config/voice/agent-marcus.md`](../../_config/voice/agent-marcus.md) and skim it once.

You'll need to know how to copy a file into the case folder and edit YAML by hand. That's the entire technical bar.

## How to do each step

Every step follows the same pattern:

1. **Become** the specialist. Open the specialist's folder. Read its `identity.md` + `rules.md`.
2. **Decide.** Make the routing/qualification/drafting decision.
3. **Write the handoff.** Copy [`../../_templates/handoff-template.yaml`](../../_templates/handoff-template.yaml) to `handoffs/HO-NNN.yaml` in this case folder. Fill in the fields per [`../../_config/HANDOFF_SCHEMA.md`](../../_config/HANDOFF_SCHEMA.md).
4. **Update `case.md`.** Add one line to the handoff log.
5. **Self-check.** Compare your decisions to the checkpoints below.

If you're stuck for more than 5 minutes on a step, that's a friction point worth recording at the bottom of this file.

---

## Step 1 — Become the orchestrator

**Time budget:** 8 minutes.

Read:
- [`../../00_orchestrator/identity.md`](../../00_orchestrator/identity.md)
- [`../../00_orchestrator/rules.md`](../../00_orchestrator/rules.md)
- [`../../00_orchestrator/reference/routing-decision-tree.md`](../../00_orchestrator/reference/routing-decision-tree.md)

Re-read the incoming text in [`case.md`](./case.md).

**Your decisions to make:**

- Which specialist owns the first move?
- What's the routing rationale in one sentence (this goes in the payload)?
- Is this a known chain? Look at [`../../_config/workflow-chains.yaml`](../../_config/workflow-chains.yaml) — which one matches?

**Write `handoffs/HO-001.yaml`.** Use the template. Status: `open`. Agent owner: `agent-marcus` (Diana is delegating).

### Checkpoint 1

After you've written it, check yourself:

<details>
<summary>Click to reveal — the routing decision the system would make</summary>

- **to_role:** `01_lead_qualifier`. Every new external inquiry — even from a referral, even with a long timeline — starts at qualifier so the team has a structured profile to work from later. Skipping qualifier means recreating the profile from a text-message thread later. Don't.
- **Chain:** Probably `nurture_loop`, *but the orchestrator can't be sure yet.* Timeline reads ~20 months, well past the 6-month threshold that pushes a lead to nurture instead of active research. But maybe Daniel's job start moves up, or maybe they fall in love with a place when visiting. The orchestrator's job is to route to qualifier and let the qualifier confirm. Mark `recommended_chain: nurture_loop` in the payload but expect the qualifier to either confirm or flip it.
- **Rationale (one sentence):** Something like *"Referral from past client; buyer intent confirmed but timeline is ~20 months — needs structured profile before deciding active vs. nurture cadence."*

If you routed straight to `03_client_communication` to write a "thanks, let's grab coffee" reply: that's a tempting shortcut, but you'd lose the structured profile. The qualifier captures it once; comms then has something to draft from for every future touch.

If you routed to `02_property_research`: too early. There's no specific property, no specific neighborhood ruled in or out, and a 20-month horizon would burn research that goes stale by the time they're ready.
</details>

---

## Step 2 — Become the qualifier

**Time budget:** 15 minutes.

Read:
- [`../../01_lead_qualifier/identity.md`](../../01_lead_qualifier/identity.md)
- [`../../01_lead_qualifier/rules.md`](../../01_lead_qualifier/rules.md)
- [`../../01_lead_qualifier/examples.md`](../../01_lead_qualifier/examples.md) — focus on the nurture example.

You picked up HO-001. Update its status to `in_progress`.

**You can't actually call Daniel and Mei.** So invent reasonable answers to the anchor questions (intent, timeline, budget, location, must-haves, constraints). Make them realistic — the point is to fill in the `qualified_lead` payload shape with plausible content, not to be clever.

A few constraints baked into the inquiry that should appear in your `qualified_lead`:

- Out-of-state movers (never lived in Texas).
- Job tied to Tesla — Daniel's commute matters.
- Timeline is set by the job start (Feb 2027), so it's not flexible upward.
- Budget hint (~$800K) but not pre-approved.

**Decide:** active buyer (research now) or nurture (no research yet, comms cadence)?

**Write `handoffs/HO-002.yaml`.** From `01_lead_qualifier` to whichever specialist your decision implies. Payload: `qualified_lead` shape per the schema, plus `recommended_chain` and `next_step_taken_by_qualifier`.

Mark HO-001 as `done`.

### Checkpoint 2

<details>
<summary>Click to reveal — the qualifier decision the system would make</summary>

- **Decision:** nurture, not active research. Per [`../../_config/workflow-chains.yaml`](../../_config/workflow-chains.yaml), `nurture_loop` is for "qualified but timeline >6 months — needs nurture cadence, not active research." Twenty months is well past that.
- **to_role:** `03_client_communication`. The nurture chain skips research entirely until they get closer to actually moving.
- **recommended_chain:** `nurture_loop`.
- **The coffee visit:** mention it explicitly in the handoff `ask` or in the comm-draft request — that's the concrete near-term touchpoint to plan around.
- **What NOT to put in the payload:** specific properties, neighborhood comps, school districts. Too early. The qualifier captures *constraints and preferences*, not *recommendations* — recommendations are research's job, and research isn't engaged yet.

If you routed to research: you've burned 90 minutes of comps research that goes stale in 12 months. This is the failure mode the reuse-before-rebuild rule exists to fight, but it's better not to do the research in the first place.

If you routed to comms but with timeline marked as "active" — your comm specialist will draft something that feels wrong (urgent tone for a non-urgent situation). The label matters.
</details>

---

## Step 3 — Become the comms specialist

**Time budget:** 15-20 minutes.

Read:
- [`../../03_client_communication/identity.md`](../../03_client_communication/identity.md)
- [`../../03_client_communication/rules.md`](../../03_client_communication/rules.md)
- [`../../03_client_communication/reference/ai-voice-patterns-to-avoid.md`](../../03_client_communication/reference/ai-voice-patterns-to-avoid.md) — skim, then keep open.
- [`../../_config/voice/agent-marcus.md`](../../_config/voice/agent-marcus.md) — the canonical voice for this draft.

You picked up HO-002. Update its status to `in_progress`.

**Draft two things and save them in `artifacts/`:**

1. **Reply to Sarah** (the referrer) — short, warm, confirms you'll take care of Daniel and Mei. Diana's relationship; agent-marcus voicing the reply on her behalf, or Diana sending it directly (decide).
2. **First outreach to Daniel and Mei** — channel of your choice (email is reasonable since you're sending Austin-orientation content). What it does: introduce agent-marcus, confirm the coffee in three weeks, set expectations about the nurture cadence ("I'll check in periodically and send Austin-relevant context until you're 6 months out, then we'll get serious"), offer one concrete thing they can read or look at now.

Save them as:
- `artifacts/draft-001-sarah-reply.md`
- `artifacts/draft-002-daniel-mei-intro.md`

**Write `handoffs/HO-003.yaml`** as a self-handoff (`03_client_communication` → `03_client_communication`) marking the drafts ready for agent review. Status: `open` (waiting for agent-marcus or Diana to approve and send).

Mark HO-002 as `done`.

### Checkpoint 3

<details>
<summary>Click to reveal — what the comm specialist should NOT do</summary>

Run your drafts through this list before declaring them done:

- **No "I hope this email finds you well."** Or any of the AI-voice tells in [`ai-voice-patterns-to-avoid.md`](../../03_client_communication/reference/ai-voice-patterns-to-avoid.md). If you wrote one, you didn't read the file.
- **No promises you can't keep.** "I'll find you the perfect place" — no. "I'll show you neighborhoods that fit what you've told me" — yes.
- **No urgency that doesn't exist.** Twenty months out means *no* "act fast" framing. The comm should feel like a long, calm runway.
- **No agency voice.** It's agent-marcus writing, not "the team" — sentence shape should match the voice file's sample sentence.
- **Concrete next step.** The coffee in 3 weeks. Date or date-range. Not "let's connect soon."
- **Acknowledge they're out-of-state.** They've never lived in Texas. One sentence calibrates the relationship.
</details>

---

## After the walk

Update [`case.md`](./case.md):
- Status: still `intake` (no decision to move active yet) or `nurture` if you want to coin that status — note your reasoning.
- Open items: should now be checked off through the comm-draft stage. Add "agent-marcus to send drafts after review" as the next open item.

Then answer these to yourself:

1. Which step felt heaviest? Was it reading, or deciding?
2. Did any rule contradict another rule? (If yes — that's a real finding; flag it for Friday review.)
3. Did the chain you ended up on match `recommended_chain` from HO-001? If not, why did it flip?
4. Where would you have wanted a cheat-sheet or template that didn't exist?

Write the answers into the `## Notes` section of [`case.md`](./case.md) before closing the walkthrough. **This is the most valuable artifact you produce.** Question 4 in particular feeds directly into improving the system.

## When you're done

You've now done what a new hire does over Hour 1 + Hours 6-7 of [`../../ops/new-hire-day-one.md`](../../ops/new-hire-day-one.md), compressed into one sitting and with the safety net of fictional clients.

If anything in the walkthrough felt wrong (the checkpoints disagreed with you and you still think you were right, or a file you needed didn't exist), open an issue using the template at [`../../.github/ISSUE_TEMPLATE/refine-a-handoff.md`](../../.github/ISSUE_TEMPLATE/refine-a-handoff.md). The system gets better from real friction, not from theoretical critique.
