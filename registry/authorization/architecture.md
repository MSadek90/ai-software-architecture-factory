> **Component:** `authorization` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# authorization — Architecture

## Candidate approaches
- RBAC with fixed roles in code
- RBAC with roles/permissions stored in the database
- ABAC / policy engine for rules depending on attributes (site, shift, ownership)

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| RBAC with fixed roles in code | | | | |
| RBAC with roles/permissions stored in the database | | | | |
| ABAC / policy engine for rules depending on attributes (site, shift, ownership) | | | | |

## Dependencies
`authentication`, `multi-tenancy`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
