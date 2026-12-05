> **Component:** `integration` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# integration — Architecture

## Candidate approaches
- Synchronous calls with timeout and circuit breaking
- Asynchronous calls via queue + reconciliation job

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Synchronous calls with timeout and circuit breaking | | | | |
| Asynchronous calls via queue + reconciliation job | | | | |

## Dependencies
`background-jobs`, `observability`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
