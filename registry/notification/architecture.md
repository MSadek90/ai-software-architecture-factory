> **Component:** `notification` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# notification — Architecture

## Candidate approaches
- Direct provider calls from the request path (small scale)
- Notification queue + worker with retries
- Third-party notification platform

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Direct provider calls from the request path (small scale) | | | | |
| Notification queue + worker with retries | | | | |
| Third-party notification platform | | | | |

## Dependencies
`background-jobs`, `integration`, `localization`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
