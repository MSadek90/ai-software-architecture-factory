> **Component:** `multi-tenancy` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# multi-tenancy — Guardrails

## Must always hold
- Tenant comes from the authenticated token, never from client input alone
- Every table holding tenant data has tenant_id and an index on it
- Background jobs carry tenant context explicitly

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
