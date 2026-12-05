> **Component:** `authentication` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authentication — Architecture

## Candidate approaches
- Managed identity provider (IdP) with OIDC — less code, vendor cost and residency questions
- Application-managed auth with short-lived access tokens + rotating refresh tokens
- Phone OTP via SMS provider as primary factor — simple UX, abuse and SMS-cost risk

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Managed identity provider (IdP) with OIDC | | | | |
| Application-managed auth with short-lived access tokens + rotating refresh tokens | | | | |
| Phone OTP via SMS provider as primary factor | | | | |

## Dependencies
`user-management`, `notification`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
