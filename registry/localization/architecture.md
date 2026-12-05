> **Component:** `localization` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# localization — Architecture

## Candidate approaches
- Translation files in the apps + backend messages by key
- Backend-returned localized content for dynamic data

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Translation files in the apps + backend messages by key | | | | |
| Backend-returned localized content for dynamic data | | | | |

## Dependencies
`notification`, `reporting`, `search`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
