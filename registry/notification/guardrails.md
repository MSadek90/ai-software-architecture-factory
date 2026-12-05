> **Component:** `notification` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# notification — Guardrails

## Must always hold
- Never put sensitive data in push payloads (they show on lock screens)
- Retries with backoff and a dead-letter path
- Respect opt-outs except for legally required messages

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
