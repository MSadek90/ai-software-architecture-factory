> **Component:** `pricing` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# pricing — Architecture

## Candidate approaches
- Price column on the item
- Price list table with effective dates
- Rule engine for complex pricing

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Price column on the item | | | | |
| Price list table with effective dates | | | | |
| Rule engine for complex pricing | | | | |

## Dependencies
`catalog`, `billing`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
