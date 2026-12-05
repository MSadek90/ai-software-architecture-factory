> **Component:** `authentication` · **File:** `discovery.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authentication — Discovery

## Purpose
Proves who the user is: password, social login/OIDC, phone OTP, MFA, session lifecycle and account recovery.

## Questions to ask the business
- Which login methods are required on mobile and on web (password, phone OTP, social, SSO)?
- Is MFA required, and for which roles?
- How long should a session live on mobile, and how is a stolen device handled?
- What is the account-recovery path when the user loses the phone number or email?
- Is a managed identity provider allowed, or must identity stay in-house (data residency)?

## Actors
- _Fill per project: who triggers and who consumes this capability._

## Typical use cases
- _To be written during review._

## Applies when / does not apply when
- **Applies when:** _to be written during review._
- **Excluded when:** _to be written during review._

## Unresolved requirements
- _Record open questions here per project, not in the registry._
