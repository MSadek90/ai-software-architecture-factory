> **Component:** `background-jobs` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# background-jobs — Architecture

## Candidate approaches
- Cron-style scheduler in the app
- Managed queue + workers
- Database-backed job queue (small/medium scale)

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Cron-style scheduler in the app | | | | |
| Managed queue + workers | | | | |
| Database-backed job queue (small/medium scale) | | | | |

## Dependencies
`observability`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
