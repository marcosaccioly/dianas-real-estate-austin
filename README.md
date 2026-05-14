# Diana's Real Estate — Operating System

A folder-based operating system for a 4-person boutique residential real estate team in Austin. Five specialists, one handoff schema, two pre-loaded cases that show the system working end-to-end. The folders ARE the system.

## Quick orientation

- If you **already know what you need to do** and just want the right file → [`START_HERE.md`](START_HERE.md). One-page task-based map.
- If you want to **try the system end-to-end before trusting it** → [`cases/CASE-2026-0003-skeleton/WALKTHROUGH.md`](cases/CASE-2026-0003-skeleton/WALKTHROUGH.md). 45-60 min guided self-walk.
- If you're **Diana or someone on the team** → read this README, then walk `cases/CASE-2026-0001-buyer-A/` to see the system in motion.
- If you're **a new team member on day one** → jump to [`ops/new-hire-day-one.md`](ops/new-hire-day-one.md). Hour-by-hour for your first day.
- If you're **adapting this for a different boutique** → see [Adapting beyond real estate](#adapting-beyond-real-estate) at the bottom.
- If you're **here to evaluate this submission** → see [`EVALUATION_MAP.md`](EVALUATION_MAP.md).

## What this is

A team of five specialists, organized as folders. Each specialist owns one part of the workflow. They hand work to each other through a structured envelope (a YAML file), so nothing gets lost between people and nothing gets re-done from scratch.

The five specialists:

- **`00_orchestrator/`** — the front door. Reads incoming requests, decides which specialist owns the work, packages a handoff envelope.
- **`01_lead_qualifier/`** — first contact with new prospects. Captures intent, budget, timeline, location, must-haves, constraints.
- **`02_property_research/`** — deep dive on a property or neighborhood. Pulls comps, takes a position, hands off a synthesized brief.
- **`03_client_communication/`** — drafts client-facing emails, texts, follow-ups in the voice of the agent on the deal.
- **`04_transaction_coordinator/`** — the deal is live. Tracks deadlines, documents, parties. Flags risks before they become problems.

Beyond the five required folders, four supporting folders that hold the system together:

- **`_config/`** — the canonical contracts: `HANDOFF_SCHEMA.md` (how envelopes are shaped), `workflow-chains.yaml` (which next-step is valid from which state), `business-rules.md`, `quality-standards.md`, and `voice/` (one file per team member capturing how they write).
- **`_templates/`** — starting points for new cases and new handoffs.
- **`cases/`** — where actual work lives. One folder per deal, with a `case.md` state file, a `handoffs/` folder of YAML envelopes, and an `artifacts/` folder for the work products (briefs, drafts).
- **`ops/`** — the cadence files: `new-hire-day-one.md` and `friday-review.md`.

## Architecture

```
INBOX  external request
       (email · text · referral · report)
  │
  ▼
[ORCH]  00_orchestrator
  ├─► [QUAL]  new buyer / new seller
  ├─► [RES]   returning client
  └─► [COORD] live-deal artifact

[QUAL]  01_lead_qualifier
  ├─► [RES]   active buyer
  ├─► [COMM]  nurture
  └─► [COORD] qualified seller

[RES]   02_property_research
  └─► [COMM]  brief done

[COMM]  03_client_communication
  ├─► [COORD] contract signed
  └─► [COMM]  draft for agent review (loop)

[COORD] 04_transaction_coordinator
  ├─► [COMM]  status / risk / decision
  └─► [RES]   inspection issue
```

## How a typical request flows

Walk a real one — from `cases/CASE-2026-0001-buyer-A/`:

```
Buyer A (external)
  │  Email about 2400 Maplewood
  ▼
00_orchestrator
  │  HO-001 — qualify, schedule callback
  ▼
01_lead_qualifier
  │  HO-002 — qualified buyer,
  │           $600–700K, North District
  ▼
02_property_research
  │  (reuse-before-rebuild: found
  │   CASE-2025-0091, reused 2 of 6
  │   comps, saved ~65 min)
  │  HO-003 — research brief done,
  │           draft outreach
  ▼
03_client_communication
  │  HO-004 — draft ready for agent review
  ▼
agent-marcus
  │  reviews, edits, sends
  ▼
Buyer A
     Outreach email sent
```

Every arrow is a YAML file in `cases/CASE-2026-0001-buyer-A/handoffs/`. Open them. The work is the artifact, the artifact is the work.

## What this is NOT

- **Not a SaaS platform.** Nothing to log into, nothing to maintain, no monthly fee.
- **Not a CRM.** No contact database, no pipeline view, no integrations.
- **Not an AI tool.** AI is a small piece (about 10% of the system, see Layer Mapping below). Most of the system is structure that any literate person can navigate.
- **Not a runtime.** No software runs. Specialists are sessions — humans + Claude reading the right files at the right time.
- **Not a substitute for the team's judgment.** The system makes good judgment cheaper to apply consistently. The judgment still comes from the people.

## Setup (3 steps)

1. Clone the repo.
   ```
   git clone https://github.com/marcosaccioly/dianas-real-estate-austin.git
   cd dianas-real-estate-austin
   ```
2. Replace placeholders.
   - `_config/voice/agent-marcus.md`, `agent-priya.md`, `agent-jess.md` → rename and rewrite for your real team members. Keep the file shape (style, signatures, things-never-said, sample sentence).
   - `cases/CASE-2026-0001-buyer-A/` and `CASE-2026-0002-seller-B/` → keep as illustrative reference, or delete and start fresh with your real cases (use `_templates/case-template/` as starting point).
   - `_config/business-rules.md` → adjust service area, price bands, response commitments to your real boutique.
3. Drop into a Claude project.
   - Drop the whole repo as a knowledge source in a Claude project (Team or Enterprise plan recommended for shared workspaces).
   - Or drop a single specialist folder into a focused Claude project for one part of the workflow.
   - Either way, `CLAUDE.md` at the root tells Claude where to navigate.

That's it. No build step. No deployment. The folders are the system.

## Layer mapping

Most of this system is not AI. That's intentional.

```
Infrastructure  ████████████████████████████████  60%   folders, naming, schema, identity, rules, examples
Orchestration   ██████████████                    30%   chains, handoff envelopes, case state, friday-review
AI              █████                             10%   Claude reading the right folder when an agent calls it
```

The 60% is structure that doesn't drift, doesn't hallucinate, and doesn't need a budget. The 30% is the rules and the routing — predictable, auditable. The 10% is where AI earns its place: drafting in someone's voice, synthesizing comps, spotting risks. Concentrating AI where judgment matters keeps the system cheap, fast, and reliable. It also makes the AI parts work better, because Claude isn't drowning in context that should have been a folder convention.

This is a direct response to "I don't want another platform." The system asks the team to learn folder conventions, not a software product. Teach in a week, operate in a day.

## Key decisions

The choices that aren't obvious from the brief:

1. **Structured YAML envelopes over prose handoffs.** The brief is explicit that handoffs are the whole game. Prose drifts; YAML doesn't. A new team member reads three handoffs and knows the shape forever. See [`_config/HANDOFF_SCHEMA.md`](_config/HANDOFF_SCHEMA.md).

2. **Cases as first-class entities.** Specialists are domains of responsibility. Cases are state. Each deal lives in `cases/CASE-YYYY-NNNN-shortslug/` with its own state file, handoff log, and artifacts. The team sees the deal, not just the specialists' work on the deal.

3. **Voice files attached to humans, not roles.** Every comm draft references `_config/voice/<agent>.md` for the specific person whose name will be on the message. Drafts that sound like the agency rather than the agent get sent back. See [`03_client_communication/rules.md`](03_client_communication/rules.md).

4. **Reuse-before-rebuild rule in property research.** Before a new research brief, scan `cases/` for similar work in the past 90 days. If found, start from that brief and update — don't rebuild. This is the system's direct answer to "the agent doing it rebuilds the wheel every time" from the brief. See [`02_property_research/rules.md`](02_property_research/rules.md).

5. **Friday review built in from day one.** The system stays alive only with cadence. Weekly scan + team conversation about per-case actions and system-level patterns. "Operational in a day" only stays true with retroalimentation. See [`ops/friday-review.md`](ops/friday-review.md).

## Self-test

If the system worked, you should be able to answer YES to all five after reading this README and walking one case:

- [ ] Can you describe the system in 3 sentences without re-reading?
- [ ] Did you walk at least one case end-to-end?
- [ ] Do you know which specialist owns what?
- [ ] Is the handoff schema clear without anyone explaining it to you?
- [ ] Do you know what to do when something doesn't fit any specialist? (Hint: see [`00_orchestrator/reference/routing-decision-tree.md`](00_orchestrator/reference/routing-decision-tree.md), step 4.)

If any answer is NO, the README has a gap. Open an issue using one of the templates in `.github/ISSUE_TEMPLATE/`.

## Adapting beyond real estate

The architecture transfers to other small service practices. Same five-specialist shape, different domain rules.

- **Boutique law firm:** `01_intake_screener` / `02_case_research` / `03_client_correspondence` / `04_matter_coordinator`.
- **CPA / accounting practice:** `01_engagement_intake` / `02_research_and_analysis` / `03_client_advisory` / `04_engagement_coordinator`.
- **Design / consulting agency:** `01_project_intake` / `02_research_and_strategy` / `03_client_communication` / `04_project_coordinator`.

What stays:

- The orchestrator + four specialists structure.
- `_config/HANDOFF_SCHEMA.md` (the envelope shape is domain-agnostic; the payload varies).
- `_templates/`, `cases/`, `ops/` conventions.
- Voice files attached to humans.
- Reuse-before-rebuild as a research rule.
- Friday review cadence.

What changes:

- Specialist names and identity files.
- Domain-specific business rules in `_config/`.
- Reference materials per specialist.
- Workflow chains in `_config/workflow-chains.yaml`.

## Repo map

```
.
├── README.md                                         (this file — public entry)
├── START_HERE.md                                     (one-page task-based map)
├── CLAUDE.md                                         (entry for AI agents — workspace map)
├── CONTEXT.md                                        (workflow routing)
├── EVALUATION_MAP.md                                 (for reviewers)
├── LICENSE                                           (MIT)
├── 00_orchestrator/                                  (specialist: routing)
├── 01_lead_qualifier/                                (specialist: intake)
├── 02_property_research/                             (specialist: research)
├── 03_client_communication/                          (specialist: drafting)
├── 04_transaction_coordinator/                       (specialist: deal coordination)
├── _config/                                          (canonical contracts and reference)
│   ├── HANDOFF_SCHEMA.md
│   ├── workflow-chains.yaml
│   ├── business-rules.md
│   ├── quality-standards.md
│   └── voice/                                        (one file per team member)
├── _templates/                                       (starting points)
├── cases/                                            (live deals — illustrative cases pre-loaded)
│   ├── CASE-2026-0001-buyer-A/                       (new_inquiry_buyer chain, end-to-end)
│   ├── CASE-2026-0002-seller-B/                     (new_inquiry_seller + competing_offer_received)
│   └── CASE-2026-0003-skeleton/                     (empty case + WALKTHROUGH.md for self-test)
├── ops/                                              (cadence)
│   ├── new-hire-day-one.md
│   └── friday-review.md
└── .github/ISSUE_TEMPLATE/                           (issue templates for system evolution)
```

---

Built with intention. Use what serves you. Change what doesn't.

For evaluators: see [`EVALUATION_MAP.md`](EVALUATION_MAP.md) for direct pointers to the four judging criteria.
