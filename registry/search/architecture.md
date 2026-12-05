> **Component:** `search` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# search — Architecture

## Candidate approaches
- Indexed database queries (LIKE/prefix)
- Database full-text search
- External search engine synced by events/jobs

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Indexed database queries (LIKE/prefix) | | | | |
| Database full-text search | | | | |
| External search engine synced by events/jobs | | | | |

## Dependencies
`authorization`, `localization`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
