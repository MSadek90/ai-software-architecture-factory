> **Component:** `data-lifecycle` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# data-lifecycle — Guardrails

## Must always hold
- Backups are encrypted and restore is tested on a schedule
- Retention rules are documented per data type (PDPL)
- Deletion covers backups/replicas or documents their expiry

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
