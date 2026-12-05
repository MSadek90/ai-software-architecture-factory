> **Component:** `data-lifecycle` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# data-lifecycle — Architecture

## Candidate approaches
- Managed database automated backups + point-in-time recovery
- Additional off-site/cross-region backups

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Managed database automated backups + point-in-time recovery | | | | |
| Additional off-site/cross-region backups | | | | |

## Dependencies
`auditing`, `background-jobs`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
