> **Component:** `mobile-app-lifecycle` · **File:** `architecture.md` · **Status:** draft · **Last reviewed:** — · **Reviewer:** —
> Draft scaffold. Not authoritative until marked `reviewed` with real, checked references.

# mobile-app-lifecycle — Architecture

## Candidate approaches
- Minimum-version check endpoint + forced update screen
- Versioned API (v1/v2) kept alive for old apps
- Remote config / feature flags to switch features without a release

## Comparison
| Approach | Fits when | Cost | Complexity | Main risk |
|---|---|---|---|---|
| Minimum-version check endpoint + forced update screen | | | | |
| Versioned API (v1/v2) kept alive for old apps | | | | |
| Remote config / feature flags to switch features without a release | | | | |

## Dependencies
`integration`, `observability`

## Failure modes
- _What breaks, how it is detected, how it recovers._

## Selection criteria
- _Which requirement values push toward each approach._

## Not a service by default
This capability can live as a module inside one backend. Split it into a separate service only when requirements justify it.
