> **Component:** `billing` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# billing — Guardrails

## Must always hold
- Issued invoices are immutable; corrections use credit notes
- Invoice numbers are sequential and gap-handling is defined
- Tax rules are configuration with effective dates, not hard-coded

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
