# Quality Standards

What "good" looks like for each specialist's output. Specialists check their work against these before marking handoffs as done. The coordinator references them during the weekly scan when reviewing whether a deal's artifacts meet bar.

## Qualified lead (output of `01_lead_qualifier/`)

A qualified lead is **good** when:

- All anchor questions have answers (intent, timeline, budget/target, location/property, must-haves, constraints) — or, where unanswered, `partial_qualification: true` is set with the missing fields named.
- The intent is unambiguous (one of: buyer, seller, refinance referral, investment, just-curious-routed-to-nurture). No "maybe both" without a primary.
- The next-step recommendation matches the routing in `_config/workflow-chains.yaml`.
- A `next_step_taken_by_qualifier` field describes what the qualifier already did with the lead (confirmation email, scheduled callback, etc.) so the next specialist knows the lead is currently waiting on something specific.
- For disqualifications: a `disqualification_reason` is named (one of the named categories in `01_lead_qualifier/reference/disqualification-criteria.md`) and a polite-decline draft request is queued.

A qualified lead is **not good** when:
- The next specialist would have to ask the lead any of the anchor questions.
- The intent or routing is uncertain in the payload.
- The lead is disqualified silently (no decline draft, no closure message planned).

## Research brief (output of `02_property_research/`)

A research brief is **good** when:

- The reuse-before-rebuild check was run (the brief notes "reused from CASE-X" or "no relevant prior brief found, built fresh").
- Every comp has a relevance note explaining why it matters for THIS subject property.
- Adjustments are shown, not hidden — if a comp needs $30K of adjustment, the math is visible.
- The brief takes a position: `recommendations.highlight` and `recommendations.temper` are both filled. A brief that doesn't take a position is harder to use than one that takes the wrong position.
- When data is thin, `thin_comp_flag: true` is set and the brief leads with the data limitation rather than burying it.

A research brief is **not good** when:
- It reads like a list of MLS descriptions.
- It dumps comps without recommendations.
- It pretends confidence when the data is thin.
- It lists 7 comps without any relevance notes ("here's data, you decide").

## Client comm draft (output of `03_client_communication/`)

A comm draft is **good** when:

- The cover block is at the top: situation, channel, recipient, voice file, suggested send, notes for the agent.
- The draft body opens with substance, not with "I hope this email finds you well" or any other AI-voice opener (see `03_client_communication/reference/ai-voice-patterns-to-avoid.md`).
- The voice matches the agent on the deal (per `_config/voice/<agent>.md`).
- The next concrete action is in the message — what the recipient should do, by when.
- For risk-related comms: the risk is framed ahead of the deadline, not after, and the message is concrete about the ask.

A comm draft is **not good** when:
- It pads with hedging phrases ("I just wanted to...", "Sorry to bother you, but...").
- It contains AI-voice tells (uniform paragraph length, three-item lists where five or two would be more natural, em dashes everywhere).
- The voice doesn't match (drafted in formal register when the agent's voice file is informal, or vice versa).
- It ends with "Looking forward to hearing from you!" instead of the next concrete action.

## Transaction coordination (output of `04_transaction_coordinator/`)

Coordination is **good** when:

- `cases/CASE-YYYY-NNNN-shortslug/case.md` is current as of today's date for every active case (last update within 7 days at most).
- All key dates are in `case.md`, not in someone's head or in Slack.
- Documents have known locations (per `04_transaction_coordinator/reference/document-locations-map.md`).
- Risk flags went out BEFORE the relevant deadline, not after — the time gap is visible in the handoff log.
- The weekly scan happened on Friday and the friday-review.md was updated.

Coordination is **not good** when:
- A deadline was missed because no one was tracking it.
- A document is "I think it's in someone's email."
- A risk flag was reactive (after the deadline) rather than proactive.
- The weekly scan was skipped because "everything seemed fine."
- The case.md state file is stale (>7 days since last update on an active case).

## System-level quality (the orchestrator and the chain)

The whole system is **good** when:

- New requests get an initial routing within 4 business hours.
- Handoff envelopes follow `_config/HANDOFF_SCHEMA.md` — no free-form prose handoffs.
- Routing follows `_config/workflow-chains.yaml` — no ad-hoc routes that aren't documented.
- Specialists stay in their lane (orchestrator routes, qualifier qualifies, researcher researches, etc.).
- The weekly review surfaces both per-case actions and system-level patterns.

The system is **not good** when:
- Handoffs are happening in Slack/text/conversation instead of in YAML envelopes.
- Specialists are doing each other's jobs.
- The same problem surfaces in multiple cases without ever reaching `ops/friday-review.md` for system-level discussion.
- The `_config/` files become stale because the team is updating practice without updating the documentation.

## How to use this file

- Specialists read it during their work as a self-check before marking handoffs `done`.
- The coordinator references it during the weekly scan.
- The team revisits it together during `ops/friday-review.md` if standards drift or if new patterns suggest standards need to change.
- New team members read it in `ops/new-hire-day-one.md`.
