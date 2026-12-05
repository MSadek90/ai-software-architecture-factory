> **Component:** `mobile-app-lifecycle` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# mobile-app-lifecycle — Guardrails

## Must always hold
- Never break an API used by app versions still in the field
- Signing keys and store credentials are owned by the company, not a vendor
- Release has a rollback plan (staged rollout, flag off)

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
