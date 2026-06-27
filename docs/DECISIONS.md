# VendorSure — Design Decisions

This is the record of significant design decisions. Each entry states the
context, the decision, the alternatives considered and rejected, and the
rationale. The value here is mostly in the *why* and in what was rejected — read
this before proposing changes, so settled questions are not relitigated by
accident.

---

## ADR-001 — System purpose: automate preparation and the ERP write, not judgment

**Context.** A vendor onboarding/change system could try to automate a great
deal, including approval decisions. We needed a clear line for what is in scope.

**Decision.** VendorSure does three things: track requests, run automated
preliminary checks, and eliminate the human MRI keystroke. It does not automate
judgment. Every consequential decision (approve, reject, classify) is made by a
human. Automation is concentrated at the two ends — intake/prep and the ERP
write — while decisions in the middle stay with people.

**Rationale.** This is the north star that resolves most scope tension. It gives
a simple test for future features: if a feature has the system *deciding* rather
than *informing*, it is probably out of scope.

---

## ADR-002 — Four request types; "Correction" removed

**Context.** The initial design had five request types, including a "Correction"
type (predefined minor fixes: misspelled name/address, tax-ID typo) intended to
be auto-approved when the requestor supplied documented proof of a trivial
change.

**Decision.** The request types are: (1) Add New Vendor, (2) Update Existing
Vendor, (3) Add New Remittance Address, (4) Inactivate Vendor. The Correction
type was dropped.

**Rationale.** See ADR-003 — once auto-approval was rejected, the Correction
type lost its distinct purpose and collapsed into Update. Removing it also
removed the materiality-judgment problem entirely.

---

## ADR-003 — No auto-approval; a human reviews every request before MRI is written

**Context.** The Correction type proposed letting the system auto-approve and
write to MRI when the AI judged a change to be merely cosmetic (e.g.
`123 Mian St` -> `123 Main Street`) versus material (`123 Main St` ->
`45-12 Second Ave`).

**Decision.** No request type auto-writes. Every request passes through a human
reviewer before MRI is written.

**Alternatives rejected.** AI-driven materiality classification with
auto-approval of "cosmetic" changes.

**Rationale.** "Cosmetic vs. material" is a judgment about meaning, not textual
similarity, and small edits flip between the two in ways string-distance misses:
dropping a directional (`Main St N` -> `Main St`), a one-character ZIP change
(different tax jurisdiction), a unit change (`Ste 200` -> `Ste 2000`), an
entity-name change that is really a different legal entity, and deliberate
lookalike/homoglyph nudges that a fraudster would disguise as a correction. The
costly failure mode is waving a *material* change through as cosmetic and writing
it to MRI with no human in the loop. Given that asymmetry, the owner concluded
they were no longer comfortable with any auto-approved model. This is the
decision that most shaped the system's character.

---

## ADR-004 — The AI layer is facts-only decision support; it never classifies or approves

**Context.** The AI layer is powerful enough to opine on outcomes. We needed to
fix what it is allowed to do.

**Decision.** The AI layer performs perception and preparation only: read and
normalize documents into structured fields, check completeness, reconcile data
across documents and against MRI, and run compliance screening (OFAC, duplicate,
bank-account verification). It surfaces extracted facts and screening results to
reviewers. It never classifies a vendor (Standard/Enterprise) and never approves
or rejects.

**Rationale.** Separating perception (model) from decision (deterministic rules
and humans) keeps the system inside its mandate, makes outcomes auditable, and
resists prompt injection via untrusted uploaded documents. Showing facts is
decision support; stating a classification or an approval is the judgment we
reserve for people.

---

## ADR-005 — Two-tier review with human-only classification

**Context.** The organization runs two review flows. Most US vendors get a
standard Vendor Management review; some vendors additionally require Compliance
review. "Enterprise" vendors are those that are not US-based, will invoice more
than $1M annually, or will service properties in more than one state.

**Decision.** Vendor Management reviews every request and makes the
Standard-vs-Enterprise classification. Standard requests are approved by Vendor
Management alone. Enterprise requests additionally require Compliance Officer
approval as a mandatory second, sequential gate (both must approve). The
classification is always a human decision. For Update requests, the system shows
Vendor Management the current classification plus MRI-sourced KPIs (lifetime /
12-month / YTD spend, properties serviced) to inform re-classification.

**Alternatives rejected.** System-suggested classification (suggest-then-confirm).
This was discussed as a control improvement but rejected by the owner: the
dollar threshold and service footprint are not reliably knowable in advance, so
an automated suggestion would either skip Compliance on a vendor that needed it
or waste the Compliance Officer's time. The human makes the call; the system
only shows facts.

**Rationale.** The mandatory Compliance gate gives natural maker-checker control
on exactly the highest-risk vendors, which pairs well with the
banking/remittance fraud sensitivity elsewhere in the design.

---

## ADR-006 — Reject is available from any pre-write review state and is terminal

**Context.** We needed to define where and by whom a request can be rejected,
and what rejection means.

**Decision.** Any human reviewer may reject any request at any point before it
has been written to MRI. Compliance can hard-reject (not merely add conditions).
Rejection is a single terminal outcome, distinct from "returned for more
information" (a loop back to the requestor) and "write failed" (an IT
exception). A rejection records a reason visible to the requestor.

**Alternatives noted.** Allowing a rejected request to be reopened/resubmitted
in place. The adopted approach is terminal-plus-new-request — a rejected request
is not editable; the requestor submits a new request if circumstances change.
This was chosen for audit cleanliness (especially defensible Compliance
rejections on Enterprise vendors), with the reopen alternative explicitly noted
as legitimate if priorities change.

---

## ADR-007 — Direct MRI database read/write via a custom DAL

**Context.** VendorSure is hosted on the same network as MRI. MRI ships
supported vendor Create/Update/Read interfaces, but the owner found them not
flexible enough for what the system needs to do.

**Decision.** Integrate directly with MRI's database through a custom data
access layer. Reads (vendor lookup, spend KPIs, open-PO/invoice checks) and
writes (the four request types' vendor mutations) both go directly against MRI's
tables. The DAL performs multi-table vendor writes transactionally and encodes
MRI's integrity, defaulting, and validation rules.

**Alternatives rejected.** Using MRI's supported vendor API for writes (a "split
DAL": direct reads, API writes). This was recommended on the grounds that MRI's
interface layer enforces multi-table integrity and that bypassing it risks
malformed records and falls outside MRI's supported, upgrade-stable path. The
owner rejected it: the API is not flexible enough for the intended functionality.

**Consequences accepted.** The DAL owns the integrity/sequencing that MRI's
interfaces would otherwise enforce, and schema-drift across MRI upgrades is a
standing risk. These are mitigated because (a) an in-house engineering team
knows the MRI data structures intimately and follows documented integration
procedures, which become the DAL's specification, and (b) VendorSure is reviewed
as part of the MRI upgrade process, with written-record validation against a
staging MRI instance on the upgrade checklist.

---

## ADR-008 — Failed MRI write parks the request and emails IT

**Context.** After human approval, the system writes to MRI. That write can
fail (rejected payload, invalid field, service down).

**Decision.** On a failed write the request enters a "write failed" state and an
exception email is sent to IT, who resolve it. The reviewer is not re-engaged,
since approval has already happened — this is an operational exception, not a
decision. The email contains request ID, vendor, request type, the MRI
error/response, and a timestamp, but **not** the sensitive payload (bank
account/routing, full tax ID), which stays in the system behind access control.

**Open.** How the write is re-driven after IT fixes the issue
(retry-through-the-system vs. manual keystroke plus a "mark resolved" escape
hatch) is unresolved; see `OPEN-QUESTIONS.md`. Retry-through-the-system is the
preferred default to avoid reintroducing rekeying risk.

---

## ADR-009 — Classification is durable state on the vendor, re-evaluated by humans on Updates

**Context.** Vendors change over time — a Standard vendor may later cross $1M or
expand to a second state. We needed to decide whether the Standard/Enterprise
label is set once or revisited.

**Decision.** The classification lives on the vendor (not just on a request) and
persists between requests. It is re-evaluated by a human: on Update requests
Vendor Management sees the current label plus MRI spend/footprint KPIs and
decides whether to re-classify and pull Compliance in. The system never
auto-promotes.

**Rationale.** Keeps classification consistent with ADR-005 (human-only) while
acknowledging vendors evolve. Storing the label as durable vendor state is what
makes the Update KPI view meaningful — current spend is judged against the
existing classification.
