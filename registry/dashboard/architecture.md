> **Component:** `dashboard` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# dashboard — Architecture

## Candidate approaches
- Query the operational database directly (small scale)
- Pre-aggregated tables refreshed by background jobs
- Separate analytics store fed by events

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Query the operational database directly (small scale) | | | | |
| Pre-aggregated tables refreshed by background jobs | | | | |
| Separate analytics store fed by events | | | | |

## Dependencies
`authorization`, `reporting`, `background-jobs`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
