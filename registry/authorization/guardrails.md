> **Component:** `authorization` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authorization — Guardrails

## Must always hold
- Authorization is enforced on the backend for every request; the mobile UI only hides buttons
- Deny by default
- Every query is scoped by tenant/ownership — no ID-only lookups

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
