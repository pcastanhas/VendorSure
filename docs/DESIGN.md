# VendorSure — System Design

_Status: design phase. This document records the conceptual design agreed during
design sessions. It is the reference for implementation but precedes it._

## 1. Purpose and scope

VendorSure is the front end and controlled write path for vendor onboarding and
change management against the corporate ERP, MRI. Its purpose is narrow and
deliberate:

- **Request tracking** — give requestors a place to raise vendor requests and
  follow their progress, and give reviewers a queue with full context.
- **Automated preliminary checks** — validate documents and screen for
  compliance and fraud risk before a human spends time on the request.
- **Eliminate the human MRI keystroke** — write approved changes into MRI
  directly so no one rekeys data into the ERP.

The system does **not** automate judgment. Approving, rejecting, and
classifying a vendor are human decisions. The system informs those decisions
with extracted facts and screening results; it never makes them. This boundary
is the single most important design constraint and is reflected throughout.

## 2. Major components

1. **Front end** — where requestors create and track requests and where
   reviewers (Vendor Management, Compliance) work their queues.
2. **AI preliminary layer** — automated, facts-only checking of each submitted
   request: completeness, data extraction/matching, and compliance screening.
3. **Human review and approval** — Vendor Management and, for Enterprise
   vendors, Compliance. This is where every consequential decision is made.
4. **ERP integration (MRI)** — a data access layer (DAL) that reads MRI for
   lookups and KPIs and writes approved changes back into MRI's tables.

A fifth component was referenced early on but never pinned down; see
`OPEN-QUESTIONS.md`. In practice the durable system-of-record / audit store and
the notification path are cross-cutting and are described in Section 9.

## 3. Actors and roles

- **Requestor** — property managers and accountants who raise vendor requests.
  A requestor sees only their own requests (kept intentionally simple).
- **Vendor Management** — the standard review group. Reviews every request,
  makes the Standard-vs-Enterprise classification, and approves Standard
  requests.
- **Compliance Officer** — a mandatory second reviewer for Enterprise vendors
  only.
- **IT** — owns operational resolution of failed MRI writes.

## 4. Request types

There are four request types. (An earlier "Correction" type was removed; see
`DECISIONS.md`, ADR-002 and ADR-003.)

1. **Add New Vendor** — full document set (e.g. W9, COI, banking), full
   screening. Introduces a new tax ID (EIN) into the system.
2. **Update Existing Vendor** — wholesale changes to an existing vendor (new
   address, new legal/entity name, new EIN, banking/remittance changes, etc.).
   This type is the catch-all and contains the highest-risk change in the
   system — the banking/remittance change, which is the primary
   business-email-compromise fraud vector.
3. **Add New Remittance Address** — adds a remittance/payment address to an
   existing vendor. Despite sounding minor, this is a payment-redirection
   vector and is treated as fraud-sensitive.
4. **Inactivate Vendor** — lightest on documents. The system surfaces open
   purchase orders, unpaid invoices, and recent payments (read from MRI) as a
   note to the final reviewer; whether it is safe to inactivate remains the
   reviewer's call.

One change per request — request types are not bundled. A request is therefore a
single typed object, not a container of mixed changes.

Each request type defines its own required documents. It is the AI layer's job
to validate those documents and to ask the requestor for clarification where
something is missing or does not match.

## 5. Requestor workflow

1. The requestor logs in via a link from MRI and lands on a dashboard showing
   the status of their own requests.
2. From the dashboard they can create a new request, respond to a request for
   additional information (RFI) on an existing request, or delete/retract a
   request.
3. For request types 2–4 (Update, Add Remittance Address, Inactivate) the
   requestor selects the target vendor from a **live MRI vendor lookup**, so
   they pick a real record rather than typing an identifier. Add New Vendor has
   no lookup.
4. The requestor attaches the documents required for the chosen request type
   and/or provides justification.
5. On submit, the request enters the AI preliminary layer.

If the required documents are not appropriate for a particular situation, the
requestor can **bypass the AI document check** and route straight to human
review. (The exact scope of this bypass — specifically whether it also skips
compliance/fraud screening — is an open question; see `OPEN-QUESTIONS.md`.)

## 6. AI preliminary layer

The AI layer is decision support and request preparation. It surfaces facts and
screening results; it never classifies a vendor and never approves or rejects.
Its work falls into three areas:

- **Completeness** — are the documents required for this request type present?
- **Validation / matching** — extract data from the documents and reconcile it
  against what the requestor entered and against the existing MRI record
  (e.g. legal name, EIN, and address consistency across the W9, COI, banking
  document, and the request).
- **Compliance screening** — OFAC/sanctions screening, duplicate detection
  against the existing MRI vendor master, and bank-account verification where
  banking data is involved.

Design principles for this layer:

- **Perception vs. decision.** The model is used to *read and normalize*
  documents into structured fields. Decisions about whether a request proceeds
  are made by deterministic rules and, ultimately, by humans — not by the model
  answering "should this be approved?" in prose.
- **Untrusted input.** Uploaded documents are untrusted and may be crafted to
  manipulate the model. The layer is designed so that no document can talk the
  system into skipping a human or a screening step.
- **Facts, not judgments.** Where classification inputs appear (country of
  address, stated annual spend, states serviced per the COI), they are
  presented to Vendor Management as extracted evidence — never as a
  recommendation to classify.
- **Full re-validation each iteration.** Every time a request is (re)submitted —
  including after a requestor answers an RFI — the full validation loop runs
  again from scratch.

### Request-for-information (RFI) / Q&A loop

Gaps and mismatches are returned to the requestor through a structured
question/answer loop. Both the AI layer and human reviewers can pose a
"question" to the requestor and receive an answer. Questions can originate from
Vendor Management or Compliance, so the loop supports multiple reviewer roles as
the source of a question. (A cap on RFI rounds is an open question.)

## 7. Review and approval flow

There are two review flows, determined by the vendor's classification.

- **Standard** — reviewed and approved by Vendor Management alone. This is the
  path for most US-based vendors.
- **Enterprise** — reviewed by Vendor Management **and** then by the Compliance
  Officer as a mandatory second gate. Both must approve before MRI is written.

### Standard vs. Enterprise classification

A vendor is **Enterprise** if it meets any of:

- it is not US-based; or
- it will invoice more than $1,000,000 annually; or
- it will provide services/products to properties in more than one state.

Classification is **always a human decision made by Vendor Management.** It is
deliberately not automated: the dollar threshold and service footprint are not
reliably knowable in advance, so an automated guess would either skip Compliance
on a vendor that should have had it (a missed control) or waste the Compliance
Officer's time on one that should not. The system shows the relevant facts; the
human classifies.

For **Update** requests, Vendor Management sees the vendor's current
classification alongside KPIs read from MRI — lifetime spend, trailing 12-month
spend, year-to-date spend, and properties serviced — and decides whether the
vendor should now be (re)classified as Enterprise and routed to Compliance. The
system surfaces these KPIs; it never auto-promotes.

### Sequence

```
submit
  -> AI preliminary layer (full validation each iteration)
       -> gaps/mismatches: RFI back to requestor (loop)
  -> Vendor Management review
       -> classify Standard or Enterprise
       -> Standard:   approve -> MRI write
       -> Enterprise: -> Compliance review -> approve -> MRI write
```

A request may be returned to the requestor for more information at either review
stage.

### Rejection

Any human reviewer may **reject** a request at any point **before** it has been
written to MRI. Rejection is a single terminal outcome reachable from either the
Vendor Management or Compliance stage. It is distinct from:

- **returned for more information** (an RFI loop back to the requestor), and
- **write failed** (an operational exception parked for IT).

A rejection records a reason that is visible to the requestor, both for the
audit trail and so the requestor is not left guessing. A rejected request is
terminal and not editable; if circumstances change, the requestor submits a new
request rather than reopening the rejected one. (The terminal-vs-reopen choice
is recorded as a decision with its alternative noted; see ADR-006.)

## 8. MRI integration

VendorSure is hosted on the same network as MRI and integrates with MRI's
database directly through a custom data access layer (DAL). The DAL is
**bidirectional**:

- **Reads** — the live vendor lookup (for selecting an Update/Remittance/
  Inactivate target), the spend KPIs shown on Update reviews, and the open-PO /
  unpaid-invoice / recent-payment checks surfaced on Inactivation. These read
  MRI's AP and GL data and are low-risk.
- **Writes** — the approved vendor mutations for all four request types. Writes
  go **directly to MRI's tables**, not through MRI's vendor API, because the API
  is not flexible enough for what this system needs to do (see ADR-007).

Because writes bypass MRI's interface layer, the DAL takes on responsibilities
that MRI's interfaces would otherwise have handled:

- A vendor write spans multiple related tables (vendor master plus
  remittance/banking, 1099 setup, and address tables) with referential
  integrity, field defaulting, and validation rules. The DAL must perform these
  as a **transactional** unit so a partial write cannot leave a malformed
  vendor that AP later trips over.
- The integrity and sequencing rules are not inferred. They come from the
  in-house engineering team that knows the MRI data structures and from the
  organization's documented procedures for integrating third-party apps with
  MRI. Those documented procedures are a primary input to the DAL design and
  effectively serve as its specification.
- Because the system writes outside MRI's supported path, **MRI version
  upgrades carry schema-drift risk.** This is handled operationally: VendorSure
  is reviewed as part of the MRI upgrade process. Validating that a written
  vendor record is well-formed (ideally against a staging MRI instance opened in
  MRI's own UI) belongs on the upgrade checklist.

The DAL is owned and reviewed by people overlapping with the MRI engineering
team, since they re-validate it at each upgrade. It is isolated behind a clear
interface so a schema change is a contained change rather than a scattered one.

### Sensitive payloads

Vendor writes carry sensitive data (ACH account/routing numbers, full tax IDs).
This data stays inside the system behind access control. It must not leak into
peripheral channels — in particular, the failed-write exception email (below)
must not contain it.

## 9. Exception handling, data model, and audit

### Failed MRI write

If an approved write to MRI fails (rejected payload, invalid field, service
down), the request is parked in a **"write failed"** state and an **exception
email is sent to IT**, who resolve it. Because a human has already approved by
this point, this is an operational exception, not a decision — it does not
re-engage the reviewer.

The exception email carries enough to diagnose without logging into multiple
systems — request ID, vendor, request type, the MRI error/response, and a
timestamp — but **not** the sensitive payload itself. It points IT to the
request in the system, where the sensitive values remain behind access control.
(How the write is re-driven after IT fixes the issue — retry through the system
vs. a manual MRI keystroke plus a "mark resolved" escape hatch — is an open
question; retry-through-the-system is the preferred default to preserve the
no-rekey goal.)

### Request as a tracked object

Each request is a single typed object with an **immutable event log** capturing
every transition (submitted, validated, RFI raised/answered, classified,
approved/rejected, written, failed) with who/what/when and the evidence that
justified it. This is what makes the request both trackable and auditable, which
a large real estate organization will need for control purposes.

### Documents

Documents are **soft-deleted** and tied to the audit trail, so the record of
what was uploaded survives. By default, the requestor, the AI layer, and human
reviewers see only the **current** versions of documents — an incorrect document
that was replaced is usually not relevant once removed, but it remains
recoverable for audit.

### Durable vendor state

The Standard/Enterprise classification lives on the **vendor**, not just on a
single request. Each request reads it; Vendor Management can change it on an
Update; and it persists between requests so a reviewer always starts from "what
is this vendor today." This durable label is also what makes the Update KPI view
meaningful — current spend is judged against the existing classification.

## 10. End-to-end summary

A requestor logs in from MRI, sees their own requests, and creates one of four
request types — selecting the target vendor from a live MRI lookup for the three
that act on existing vendors — and attaches the required documents. On submit,
the AI preliminary layer runs a full validation each iteration (completeness,
extraction/matching, and compliance screening) and surfaces extracted facts,
never judgments; gaps return to the requestor via an RFI loop, which the
requestor may also bypass to reach a human directly. Vendor Management reviews,
makes the human-only Standard-vs-Enterprise classification, and either approves
(Standard) or routes to Compliance as a mandatory second gate (Enterprise). Any
reviewer may reject before the MRI write, with a recorded reason. On final
approval, the system writes to MRI directly through the DAL, with no rekeying;
on failure it parks the request and emails IT. Everything is captured in an
immutable audit trail with soft-deleted documents, and the Standard/Enterprise
label is durable vendor state that humans re-evaluate on Updates.
