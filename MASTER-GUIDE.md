# AI Software Architecture Factory — Master Guide

**Version:** 1.0.0

## 1. Mission
A repeatable, evidence-driven process for designing new software products — mainly **mobile apps with a backend** — with AI. The AI discovers requirements, selects reusable components, compares architecture options, documents decisions, and hands off an approved design **before any code is written**.

The registry stores **knowledge**, not implementation code. A component is a **capability** — not automatically a microservice, package or deployment unit.

## 2. Origin
The mentor diagrams define: an Architecture Knowledge Registry of about 20 factory components, five knowledge files per component, a selection skill, a master orchestrator that presents up to three options, and six project outputs forming an architecture wiki. They name: authentication, authorization, dashboard, payment, billing, subscription, notification, auditing, search, catalog and pricing.
Everything else here (the other 12 components, file names, gates, layout, versioning) is this guide's extension.

## 3. Two kinds of knowledge
| | Registry (this repo) | Project wiki (project repo) |
|---|---|---|
| Answers | What approaches exist, when they fit, what risks they carry | What we decided for this product, and why |
| Changes | Rarely, through review | Every project |
| Lives in | `registry/` | `<project>/docs/architecture/` |

Never overwrite general knowledge with one project's choice. Promote a lesson from a project into the registry only after review.

## 4. Component catalog (23)
See `registry/index.md`. Groups:
- **Identity and access:** authentication, authorization, user-management, multi-tenancy
- **Money:** payment, billing, subscription, pricing
- **Product data:** catalog, search, file-management, workflow
- **Insight:** dashboard, reporting, auditing
- **Platform:** notification, integration, background-jobs, observability, data-lifecycle
- **Mobile:** mobile-app-lifecycle, offline-sync, localization

The catalog is a starting set, not mandatory. Domain capabilities (attendance, guard patrols, order fulfillment…) are added per project when justified.

## 5. Five knowledge files per component
| File | Holds |
|---|---|
| `discovery.md` | Business questions, actors, use cases, when it applies / doesn't |
| `architecture.md` | Candidate approaches, trade-offs, dependencies, failure modes, selection criteria |
| `contracts.md` | APIs/events, owned data, error format, versioning |
| `guardrails.md` | Security, privacy (PDPL), invariants, prohibited shortcuts, limits |
| `verification.md` | Test cases (positive/negative/boundary), recovery, evidence, references |

Each file carries a status: `draft` → `in-review` → `reviewed` → `deprecated`. Only a human sets `reviewed`. References come from official documentation and standards that were actually checked — never invented.

## 6. Workflow and gates
| Gate | Skill | Output | Stops for |
|---|---|---|---|
| 1 Discovery | `discovery` | `requirements.md` | Approval of requirements |
| 2 Selection | `component-selection` | `component-selection.md` | Approval of components |
| 3 Options | `master-orchestrator` | `architecture-options.md` | Human picks an option |
| 4 Wiki | `architecture-wiki` | 6 wiki files | Approval to implement |
| 5 Build | — | Code in increments | Evidence per increment |

Rules: non-functional requirements must be measurable · up to three options, never a padded third · draft knowledge is a hint, not evidence.

## 7. Six project outputs
| File | Holds |
|---|---|
| `implementation-plan.md` | Scope, milestones, dependencies, migration, rollout, rollback, acceptance gates |
| `adrs.md` | Architecture Decision Records: ID, status, context, options, decision, rationale, consequences, owner, date |
| `database.md` | Entities, owner component, relationships, indexes, migrations, retention, backups |
| `security-issues.md` | Threat, asset, risk, mitigation, owner, status, evidence |
| `test-scenarios.md` | Scenario ID, trace to FR/NFR/ADR, steps, expected result, test layer, evidence |
| `handoff.md` | Current state, decisions, open questions, done, next actions |

ADRs are superseded, never silently rewritten. The handoff is the short checkpoint every AI session reads first; the wiki is the durable context. Both reduce context loss — neither replaces verification.

## 8. Mobile + backend specifics
- Old app versions stay in users' phones: the API must stay compatible or force an update (`mobile-app-lifecycle`).
- Decide early whether the app must work offline (`offline-sync`) — it changes the data model.
- Arabic/RTL and UTC time handling are designed, not patched later (`localization`).
- Authorization is enforced on the backend; the app only hides UI.
- Push payloads never carry sensitive data.

## 9. Agent operating contract
- Never invent requirements, decisions, approvals, citations or test results.
- Separate confirmed facts, assumptions, proposals and unknowns.
- Choose topology from requirements; do not split into services by default.
- No credentials or personal data in docs.
- Keep traceability: requirement → component → ADR → task → test.
- For changes: impact analysis → approval → update all affected docs.

## 10. Keeping the factory stable
- The factory is versioned with git tags and `VERSION` (Semantic Versioning).
- MAJOR: workflow or structure change · MINOR: new component/section · PATCH: wording or knowledge fixes.
- Every project records the factory version it used, so a factory update never changes a running project's past decisions.
- Projects live in their own repos (see `projects/README.md`).

## 11. Definition of done (ready for implementation review)
Scope and measurable requirements agreed · component selection approved · options compared and decision recorded as ADRs · interfaces and data ownership consistent · every security risk has an owner and mitigation · every requirement has a test scenario · handoff lists next actions and remaining risks. Any unresolved blocker prevents approval.
