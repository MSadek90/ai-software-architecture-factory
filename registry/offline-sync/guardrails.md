> **Component:** `offline-sync` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# offline-sync — Guardrails

## Must always hold
- Every queued action has a client-generated ID so sync is idempotent
- Conflict rule is explicit per entity (server wins, last write wins, manual)
- Offline local data is encrypted if sensitive

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
