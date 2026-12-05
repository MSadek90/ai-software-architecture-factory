> **Component:** `authorization` · **File:** `verification.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authorization — Verification

## Key test cases
- User of tenant A requesting a resource ID of tenant B gets 403/404
- Revoked role takes effect on the next request, not after token expiry (or document the delay)
- Each role × each endpoint matrix is covered

## Positive / negative / boundary
| ID | Type | Scenario | Expected |
|---|---|---|---|
| | positive | | |
| | negative | | |
| | boundary | | |

## Failure and recovery
- _What failure is simulated and what recovery is expected._

## Evidence required
- _Test report, logs, screenshots — what proves it passed._

## Candidate references (not yet reviewed)
- OWASP ASVS (access control chapter)
- OWASP Top 10 — Broken Access Control
