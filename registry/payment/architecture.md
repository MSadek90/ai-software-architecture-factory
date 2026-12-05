> **Component:** `payment` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# payment — Architecture

## Candidate approaches
- Hosted gateway checkout + transaction records
- Gateway + double-entry ledger for balances/wallets
- In-app purchase (App Store / Google Play) for digital goods

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Hosted gateway checkout + transaction records | | | | |
| Gateway + double-entry ledger for balances/wallets | | | | |
| In-app purchase (App Store / Google Play) for digital goods | | | | |

## Dependencies
`integration`, `billing`, `auditing`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
