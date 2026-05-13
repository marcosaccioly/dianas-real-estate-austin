# Document Locations Map

Where each kind of document lives. The principle: every document has a known location; "I think it's in someone's email" is not a location.

This file is the convention, not a directory. Adapt the storage layer (Drive folder, local repo, paper file) to what the team actually uses; the convention stays the same.

## Per-case structure

For every active case, the coordinator maintains references in `cases/CASE-YYYY-NNNN-shortslug/case.md` under a `## Documents` section:

```markdown
## Documents
- Listing agreement — drive: /clients/<lastname>/2026-01-26-listing-agreement.pdf
- Inspection report — drive: /clients/<lastname>/2026-01-19-cedar-inspections.pdf
- Comparable market analysis — case: artifacts/research-brief.md
- Pre-approval letter — drive: /clients/<lastname>/2026-01-15-cardinal-preapproval.pdf
- Final purchase agreement — paper file: drawer 2 (PDFs in drive folder)
```

The format is `<document type> — <storage type>: <location>`. Storage type is one of:
- `drive` — shared Drive folder, with full path
- `case` — within this case's folder (`artifacts/`, `handoffs/`, etc.)
- `paper` — physical document (drawer / cabinet / file reference)
- `external` — third-party portal (e.g., title company portal, MLS, lender system) with URL or named system

## Document types and where they live by default

### Pre-deal documents (before contract)

| Document | Default location |
|---|---|
| Listing agreement | drive: /clients/<lastname>/listing-agreement-<date>.pdf |
| Buyer representation agreement | drive: /clients/<lastname>/buyer-rep-<date>.pdf |
| Pre-approval letter | drive: /clients/<lastname>/preapproval-<date>.pdf |
| Comparable market analysis | case: artifacts/research-brief.md |
| Disclosures (seller) | drive: /clients/<lastname>/disclosures-<date>.pdf |

### Contract-and-after documents

| Document | Default location |
|---|---|
| Executed purchase contract | drive: /clients/<lastname>/contract-executed-<date>.pdf + paper file |
| Earnest money receipt | drive: /clients/<lastname>/earnest-receipt.pdf |
| Inspection report | drive: /clients/<lastname>/inspection-<date>-<inspector>.pdf |
| Specialty inspection reports (HVAC, sewer, etc.) | drive: /clients/<lastname>/specialty-<type>-<date>.pdf |
| Inspection negotiation amendment | drive: /clients/<lastname>/amendment-inspection-<date>.pdf |
| Appraisal report | drive: /clients/<lastname>/appraisal-<date>.pdf |
| Title commitment | drive: /clients/<lastname>/title-commitment-<date>.pdf |
| HOA documents | drive: /clients/<lastname>/hoa-docs-<date>.pdf |
| Closing disclosure | drive: /clients/<lastname>/closing-disclosure-<date>.pdf |
| Final settlement statement | drive: /clients/<lastname>/settlement-<date>.pdf + paper file |
| Final signed deed | drive: /clients/<lastname>/deed-final.pdf + paper file |

### Communication artifacts (drafts and sent)

| Document | Default location |
|---|---|
| Draft email/text comms (pending agent send) | case: artifacts/draft-NNN-<short-description>.md |
| Sent confirmations (when agent confirms send) | case: handoffs/HO-NNN.yaml updates with `status: done` |
| Significant client decisions (in writing) | case: case.md notes section + drive backup if formal |

## Naming conventions

- **Filenames are dated** (YYYY-MM-DD prefix or suffix) for any time-sensitive document.
- **No spaces in filenames** — use hyphens. `cardinal-preapproval-2026-01-15.pdf`, not `Cardinal Preapproval (2026-01-15).pdf`.
- **Lowercase** for cross-platform safety.
- **Client folder uses lastname** (or `lastname-firstname` if duplicates exist) for human findability.

## When to backup to paper

Some documents are also physically filed:
- Executed purchase contract
- Final settlement statement
- Final signed deed
- Anything specifically required by Austin / Texas regulation to maintain in physical form

Paper files: one folder per closed deal, filed by close date in the team's physical archive.

## When a document doesn't exist yet but should

If a document is expected (per the standard timeline) but hasn't arrived:

1. Add it to `case.md` `## Open items` with the expected source and date.
2. Note its absence in the next weekly scan.
3. After 48h of expected-but-absent on a time-sensitive item, open a `risk_flag` to `03_client_communication/` for client awareness.

The system tolerates "not yet arrived" much better than "we lost it." Track absences explicitly; don't pretend they don't exist.

## When a document is in someone's personal email or phone

That is not a known location. Move it. Forward to the team inbox, save to drive, link from `case.md`. Then delete from personal email if appropriate. The principle is the same as the case.md state file: the team's source of truth cannot be in one person's head or device.
