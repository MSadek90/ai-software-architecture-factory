# Registry index

Registry version: see `/VERSION`. A component is a **capability**, not automatically a service, package or deployment unit.

| # | Component | Summary | Origin | Status |
|---|---|---|---|---|
| 1 | [`authentication`](authentication/) | Proves who the user is | Named in the mentor diagrams | draft |
| 2 | [`authorization`](authorization/) | Decides what an authenticated user may do | Named in the mentor diagrams | draft |
| 3 | [`dashboard`](dashboard/) | Role-specific views that aggregate operational data, with defined freshness and access scope | Named in the mentor diagrams | draft |
| 4 | [`payment`](payment/) | Collecting money through a gateway, recording transactions, and optionally a double-entry ledger | Named in the mentor diagrams | draft |
| 5 | [`billing`](billing/) | Invoice lifecycle, taxes, adjustments, credit notes and reconciliation | Named in the mentor diagrams | draft |
| 6 | [`subscription`](subscription/) | Plans, trials, renewals, upgrades/downgrades, cancellation and entitlements | Named in the mentor diagrams | draft |
| 7 | [`notification`](notification/) | Email, SMS, push and in-app messages with retries, templates and user preferences | Named in the mentor diagrams | draft |
| 8 | [`auditing`](auditing/) | Who did what, to which resource, when and from where — with retention and tamper resistance | Named in the mentor diagrams | draft |
| 9 | [`search`](search/) | Finding records | Named in the mentor diagrams | draft |
| 10 | [`catalog`](catalog/) | Items/services/products | Named in the mentor diagrams | draft |
| 11 | [`pricing`](pricing/) | Fixed, tiered or rule-based prices with effective dates and currency | Named in the mentor diagrams | draft |
| 12 | [`user-management`](user-management/) | Profiles, onboarding, invitations, deactivation and account lifecycle | Guide extension (v1.0) | draft |
| 13 | [`file-management`](file-management/) | Uploads, private storage, signed URLs, validation and scanning | Guide extension (v1.0) | draft |
| 14 | [`reporting`](reporting/) | Exports, scheduled reports and aggregations with access scope | Guide extension (v1.0) | draft |
| 15 | [`workflow`](workflow/) | State machines, approvals, transitions, SLAs and escalation | Guide extension (v1.0) | draft |
| 16 | [`integration`](integration/) | External APIs and webhooks | Guide extension (v1.0) | draft |
| 17 | [`background-jobs`](background-jobs/) | Scheduled jobs, queues, retries and dead-letter handling | Guide extension (v1.0) | draft |
| 18 | [`multi-tenancy`](multi-tenancy/) | Serving several customers/organizations | Guide extension (v1.0) | draft |
| 19 | [`observability`](observability/) | Logs, metrics, traces, alerts and redaction — knowing what production is doing | Guide extension (v1.0) | draft |
| 20 | [`data-lifecycle`](data-lifecycle/) | Retention, deletion, backups and verified restores | Guide extension (v1.0) | draft |
| 21 | [`mobile-app-lifecycle`](mobile-app-lifecycle/) | Mobile release concerns | Mobile + backend extension (v1.0) | draft |
| 22 | [`offline-sync`](offline-sync/) | Working with bad or no connectivity | Mobile + backend extension (v1.0) | draft |
| 23 | [`localization`](localization/) | Arabic and English | Mobile + backend extension (v1.0) | draft |

## Status lifecycle
`draft` → `in-review` → `reviewed` → (`deprecated`)

Only a human marks a file `reviewed`, after checking its references.
