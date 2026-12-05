> **Component:** `user-management` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# user-management — Architecture

## Candidate approaches
- Users table owned by the app
- Profiles in the app, identity in an external IdP

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Users table owned by the app | | | | |
| Profiles in the app, identity in an external IdP | | | | |

## Dependencies
`authentication`, `authorization`, `data-lifecycle`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
