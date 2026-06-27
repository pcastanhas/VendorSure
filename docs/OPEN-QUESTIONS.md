# VendorSure — Open Questions

Items raised during design but not yet resolved. Each notes the leaning where
one exists. Start the next session here.

## Design questions

1. **Scope of the AI-check bypass.** A requestor can bypass the AI document
   check and go straight to human review when the required documents are not
   appropriate. It is not settled whether this bypass skips only document
   validation, or also skips compliance/fraud screening (OFAC, duplicate,
   bank-account verification). _Leaning: bypass should skip only the document
   check; compliance/fraud screening should always run, so bypass cannot become
   a hole that skips fraud controls._

2. **RFI loop cap.** Is there a maximum number of question/answer rounds before
   a request is auto-escalated to a human or closed, to prevent it
   ping-ponging indefinitely? Unresolved.

3. **Failed-write re-drive mechanism (ADR-008).** After IT fixes a failed MRI
   write, is the write re-driven through the system (preferred, preserves the
   no-rekey goal) or sometimes keyed manually into MRI with a "mark resolved"
   escape hatch in VendorSure? Unresolved.

4. **The "fifth component."** The system was described as having five major
   components but four were enumerated (front end, AI preliminary layer, human
   review, MRI integration). The intended fifth was never confirmed — candidates
   include the audit/system-of-record store, a notifications layer, or a vendor
   self-service portal. Worth confirming.

## Deferred topics (agreed to cover later, not blocking)

5. **Reviewer experience in depth.** The requestor workflow was walked in
   detail; the Vendor Management and Compliance reviewer experiences (queues,
   what the findings report looks like, how classification and approval are
   actioned, how an RFI is composed) have not been walked at the same depth.

6. **AI preliminary layer internals.** The layer's mandate is agreed (ADR-004),
   but the concrete definition of each check, the structure of the findings
   report shown to reviewers, and the mechanics of the Q&A loop are not yet
   specified.

7. **MRI specifics for the DAL.** Direct DB read/write is decided (ADR-007). The
   concrete table relationships for a complete vendor write
   (vendor master + remittance/banking + 1099 + addresses), the documented
   integration procedures that specify them, and the staging/validation setup
   are inputs to gather when DAL design begins. The in-house MRI team holds this
   knowledge.

8. **Vendor self-service.** The current design has internal requestors (PMs,
   accountants) entering vendor data. Whether vendors should ever enter their
   own data/upload their own documents (fewer transcription errors, cleaner
   liability) with internal verification on top was raised but deemed out of the
   current scope; revisit if desired.
