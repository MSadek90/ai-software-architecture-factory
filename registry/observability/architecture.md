> **Component:** `observability` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# observability — Architecture

## Candidate approaches
- Structured logs + basic metrics + uptime checks
- Full OpenTelemetry traces across mobile → API → DB

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Structured logs + basic metrics + uptime checks | | | | |
| Full OpenTelemetry traces across mobile → API → DB | | | | |

## Dependencies
—

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
