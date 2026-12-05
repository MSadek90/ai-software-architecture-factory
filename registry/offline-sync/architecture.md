> **Component:** `offline-sync` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# offline-sync — Architecture

## Candidate approaches
- Online-only with clear error/retry UX
- Read cache offline, writes require connection
- Full offline queue with sync and conflict rules

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Online-only with clear error/retry UX | | | | |
| Read cache offline, writes require connection | | | | |
| Full offline queue with sync and conflict rules | | | | |

## Dependencies
`integration`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
