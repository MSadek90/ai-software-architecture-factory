> **Component:** `subscription` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# subscription — Architecture

## Candidate approaches
- In-house subscription state + gateway recurring charges
- Gateway-managed subscriptions (provider holds the schedule)
- App-store subscriptions with server-side receipt validation

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| In-house subscription state + gateway recurring charges | | | | |
| Gateway-managed subscriptions (provider holds the schedule) | | | | |
| App-store subscriptions with server-side receipt validation | | | | |

## Dependencies
`payment`, `pricing`, `background-jobs`, `workflow`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
