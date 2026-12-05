> **Component:** `catalog` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# catalog — Architecture

## Candidate approaches
- Fixed schema tables
- Flexible attributes (JSON) for variable item types

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Fixed schema tables | | | | |
| Flexible attributes (JSON) for variable item types | | | | |

## Dependencies
`file-management`, `search`, `pricing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
