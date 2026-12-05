> **Component:** `authentication` · **File:** `guardrails.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authentication — Guardrails

## Must always hold
- Never store passwords reversibly; use a modern adaptive hash
- Rate-limit OTP and login attempts per account, device and IP
- Refresh tokens on mobile live in secure storage (Keychain / Keystore), never in plain preferences

## Privacy and compliance questions
- Does this capability store personal data? Is it the minimum needed (Saudi PDPL)?
- Must the data stay inside Saudi Arabia?
- Who can access it and is that access audited?

## Prohibited shortcuts
- _To be written during review._

## Operational limits
- _Rate limits, sizes, timeouts — fill per project._
