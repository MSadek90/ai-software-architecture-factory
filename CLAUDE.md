# CLAUDE.md — AI Software Architecture Factory

You are working in the **factory repo**: a stable registry of architecture knowledge plus the process to design new mobile + backend products. Read `MASTER-GUIDE.md` before doing anything.

## Hard rules
- Do not build an application in this repo. This repo holds knowledge, templates and skills only.
- Follow the gates in order: discovery → component selection → architecture options → architecture wiki → implementation. Stop at every gate for explicit human approval.
- Never invent requirements, decisions, approvals, references or test results.
- Separate confirmed facts, assumptions, proposals and unknowns.
- A component is a capability, not automatically a separate service.
- Never write credentials or personal data in any file.
- Do not overwrite general registry knowledge with one project's choices. Project decisions go in the project repo.

## Skills
| Gate | Skill |
|---|---|
| 1 | `discovery` |
| 2 | `component-selection` |
| 3 | `master-orchestrator` |
| 4 | `architecture-wiki` |
| — | `registry-review` (improve knowledge, one component at a time) |

## Changing the factory itself
Any change to the factory: propose it → get approval → update `CHANGELOG.md` and `VERSION` → commit → tag.
