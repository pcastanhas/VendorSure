# VendorSure

VendorSure is a vendor onboarding and change-management system for a large real
estate investment company. It is the front end through which property managers
and accountants request vendor additions and changes, and it is the controlled
path through which those changes are written into the corporate ERP (MRI).

The system exists to do three things, and deliberately nothing more:

1. **Track** vendor requests and their status end to end.
2. **Automate the preliminary checks** (document completeness, data matching,
   and compliance screening) so a human reviewer starts from a prepared,
   evidenced request rather than a raw submission.
3. **Eliminate the human MRI keystroke** — once a request is approved, the
   system writes it to MRI directly, with no one rekeying data.

It does **not** try to automate judgment. Every consequential decision —
approve, reject, classify a vendor as Standard or Enterprise — is made by a
person. The automation sits at the two ends (intake/prep and the ERP write);
the decisions in the middle stay with humans. This is the test we hold new
feature ideas against: if a proposed feature has the system *deciding* rather
than *informing*, it is probably out of scope.

## Status

Design phase. No application code has been written yet. This repository
currently contains the design and decision records produced during design
sessions.

## Where to start

- [`docs/DESIGN.md`](docs/DESIGN.md) — the full system design: actors, request
  types, the requestor and reviewer workflows, the AI preliminary layer, the
  review/approval flow, MRI integration, and the data/audit model.
- [`docs/DECISIONS.md`](docs/DECISIONS.md) — the significant design decisions,
  each with its context, the decision, the alternatives we rejected, and why.
  Read this to understand *why* the design is shaped the way it is.
- [`docs/OPEN-QUESTIONS.md`](docs/OPEN-QUESTIONS.md) — items raised but not yet
  resolved. Start a new session here.

## Session workflow

At the start of each session, a short-lived fine-grained PAT scoped to this repo
is provided. Clone the repo if it is not already present, read the root files,
then continue. Commits go directly to `main` (no PRs).
