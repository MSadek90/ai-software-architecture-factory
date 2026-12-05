> **Component:** `file-management` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# file-management — Architecture

## Candidate approaches
- Backend receives and stores files
- Direct-to-object-storage upload with pre-signed URLs

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Backend receives and stores files | | | | |
| Direct-to-object-storage upload with pre-signed URLs | | | | |

## Dependencies
`authorization`, `data-lifecycle`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
