> **Component:** `auditing` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# auditing — Architecture

## Candidate approaches
- Audit table in the main database (append-only)
- Separate append-only store / log service

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Audit table in the main database (append-only) | | | | |
| Separate append-only store / log service | | | | |

## Dependencies
`authorization`, `data-lifecycle`, `observability`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
