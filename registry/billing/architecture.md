> **Component:** `billing` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# billing — Architecture

## Candidate approaches
- Generate invoices in-house
- Delegate invoicing to an accounting/ERP system via integration

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Generate invoices in-house | | | | |
| Delegate invoicing to an accounting/ERP system via integration | | | | |

## Dependencies
`payment`, `pricing`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
