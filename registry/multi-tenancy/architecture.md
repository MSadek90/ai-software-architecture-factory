> **Component:** `multi-tenancy` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# multi-tenancy — Architecture

## Candidate approaches
- Shared database with tenant_id on every row
- Schema per tenant
- Database per tenant

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Shared database with tenant_id on every row | | | | |
| Schema per tenant | | | | |
| Database per tenant | | | | |

## Dependencies
`authorization`, `authentication`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
