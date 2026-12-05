> **Component:** `authentication` · **File:** `verification.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authentication — Verification

## Key test cases
- Wrong OTP N times locks the flow for a defined window
- Refresh token reuse after rotation revokes the whole session family
- Logout on one device does not log out other devices unless requested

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
- OWASP ASVS (authentication chapter)
- NIST SP 800-63B
- OpenID Connect Core 1.0
