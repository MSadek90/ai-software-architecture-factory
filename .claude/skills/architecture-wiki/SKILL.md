---
name: architecture-wiki
description: Gate 4 - generate the six architecture wiki files from the chosen architecture option. Use after the architecture decision is recorded.
---

# Architecture wiki (Gate 4)

1. Read the chosen option in `architecture-options.md` plus requirements and selection.
2. Write the six files in `docs/architecture/architecture-wiki/`: implementation-plan, adrs, database, security-issues, test-scenarios, handoff.
3. Every key decision becomes an ADR. Every FR/NFR has at least one test scenario.
4. Cross-check: each API in contracts has an owner component; each entity in database.md has one owner; each guardrail of a required component appears as a mitigation or test.
5. Mark pending decisions clearly as pending.
6. Stop. Implementation starts only after separate explicit approval.
