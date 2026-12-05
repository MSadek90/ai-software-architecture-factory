> **Component:** `reporting` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# reporting — Architecture

## Candidate approaches
- On-demand generation in a background job
- Scheduled pre-generated reports

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| On-demand generation in a background job | | | | |
| Scheduled pre-generated reports | | | | |

## Dependencies
`background-jobs`, `authorization`, `auditing`, `localization`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
