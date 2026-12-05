> **Component:** `background-jobs` · **File:** `verification.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# background-jobs — Verification

## Key test cases
- Worker crash mid-job → job retried without duplicate side effects
- Poison message ends in dead-letter and raises an alert
- Scheduled job does not run twice on multiple instances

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
- _None yet_
