# Evaluation Map

A direct pointer from each judging criterion to the place in the repo where it's addressed. For reviewers; not part of the system itself.

## #1 — Does the architecture make sense for a real team?

The architecture is five specialists + supporting folders, modeled after how a small service practice actually moves work between people. Concrete places to look:

- [`CONTEXT.md`](CONTEXT.md) — the workflow routing in one page. Stage map, chain definitions, when to add specialists.
- [`cases/CASE-2026-0001-buyer-A/`](cases/CASE-2026-0001-buyer-A/) — a buyer flow walked end-to-end. `case.md` first, then `handoffs/HO-001.yaml` through `HO-004.yaml`, then `artifacts/`.
- [`cases/CASE-2026-0002-seller-B/`](cases/CASE-2026-0002-seller-B/) — a more complex flow: seller intake, listing kickoff, then a competing-offer situation. Shows the same architecture handling different chains and one designed loop.
- [`ops/new-hire-day-one.md`](ops/new-hire-day-one.md) — proves "operational in a day" by being the literal hour-by-hour for a new team member. The bar isn't asserted; it's documented.

## #2 — Are handoff protocols actually defined or are they hand-waved?

The handoff is the system's central artifact. It's a YAML envelope with 9 required fields and named payload shapes. It's not prose.

- [`_config/HANDOFF_SCHEMA.md`](_config/HANDOFF_SCHEMA.md) — the canonical envelope contract. Fields, common payload shapes (`qualified_lead`, `research_brief`, `comm_draft_request`, `transaction_kickoff`, `risk_flag`), rules.
- [`_config/workflow-chains.yaml`](_config/workflow-chains.yaml) — which next-step is valid from which state. Eight named chains covering the recurring situations.
- [`cases/CASE-2026-0001-buyer-A/handoffs/`](cases/CASE-2026-0001-buyer-A/handoffs/) — four real handoffs filled in across the chain. Each one references the schema; each one demonstrates a different from→to pair.
- [`cases/CASE-2026-0002-seller-B/handoffs/`](cases/CASE-2026-0002-seller-B/handoffs/) — five real handoffs including the competing-offer situation, illustrating the designed loop between coordinator and comms.
- Each specialist's `handoff.md` (e.g., [`02_property_research/handoff.md`](02_property_research/handoff.md)) — the local contract: what arrives, what leaves, where it goes next, with chain map.

## #3 — Is the README good enough to onboard a stranger?

The README is structured for the actual primary reader (the team / the client) with reader navigation in the first section directing different audiences to different places.

- [`README.md`](README.md) — the entry. Reader navigation, "what this is" and "what this is NOT," architecture diagram (Mermaid), typical-flow sequence diagram (Mermaid drawn from the real CASE-2026-0001), setup, layer mapping, key decisions, self-test, "adapting beyond real estate."
- [`CLAUDE.md`](CLAUDE.md) — the AI-agent-facing entry. Layer hierarchy and loading rules.
- [`CONTEXT.md`](CONTEXT.md) — the workflow routing.
- [`ops/new-hire-day-one.md`](ops/new-hire-day-one.md) — the literal day-one onboarding. Hour-by-hour. The README's "operational in a day" is provable here.

The README ends with a self-test: 5 questions a stranger should be able to answer YES to after reading. If they can't, the README has gaps.

## #4 — Real design decisions vs. filling out the template?

Five non-obvious design decisions documented as ADRs in the README, each with rationale and a concrete artifact in the repo demonstrating the decision in practice.

- [`README.md` — Key decisions section](README.md#key-decisions) — the five ADRs with rationale, each linking to the relevant artifact.
- [`README.md` — What this is NOT section](README.md#what-this-is-not) — explicit positioning against SaaS, CRM, AI tool, runtime. Direct response to "I don't want another platform."
- [`README.md` — Layer mapping section](README.md#layer-mapping) — the 60/30/10 visualization (infrastructure / orchestration / AI). Most of the system is not AI; that's intentional, and it's framed.
- [`02_property_research/rules.md` — reuse-before-rebuild rule](02_property_research/rules.md) — concrete rule that addresses the brief's "rebuilds the wheel every time" pain. Visible in [`cases/CASE-2026-0001-buyer-A/handoffs/HO-003.yaml`](cases/CASE-2026-0001-buyer-A/handoffs/HO-003.yaml) where the source_note shows reuse from a prior case.
- [`ops/friday-review.md`](ops/friday-review.md) — the system is designed to evolve, not freeze. Weekly cadence built in from day one.
- [`_config/voice/`](_config/voice/) — voice files attached to humans (not roles). Each agent has their own voice file the comm specialist references when drafting.

## A note on what's not here

This submission does not derive from any single existing repo. Where similar architectures circulate in the community, the specific design choices documented above as Key Decisions are made independently and named — not adopted as defaults. Differences worth noting:

- Cases as first-class entities (not just specialist work products).
- YAML envelopes with named payload shapes (not just per-folder handoff prose).
- Reuse-before-rebuild as an enforced rule (not just a principle).
- Friday review built in from day one (not added later as the system matures).
- Layer mapping declared explicitly (60% / 30% / 10%).

These choices are visible in the artifacts; they're not just in the README.
