> **Component:** `workflow` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# workflow — Architecture

## Candidate approaches
- Explicit state machine in code
- Workflow engine for long-running, configurable flows

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Explicit state machine in code | | | | |
| Workflow engine for long-running, configurable flows | | | | |

## Dependencies
`authorization`, `auditing`, `background-jobs`, `notification`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
