> **Component:** `localization` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# localization — Guardrails

## Must always hold
- Store timestamps in UTC; convert at display
- Backend errors return codes, apps translate them
- RTL layouts are tested, not assumed

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
