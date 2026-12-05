> **Component:** `background-jobs` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# background-jobs — Guardrails

## Must always hold
- Jobs are idempotent — safe to run twice
- Retries with backoff, then dead-letter with alert
- Jobs have timeouts and are observable

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
