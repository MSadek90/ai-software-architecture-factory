---
name: master-orchestrator
description: Gate 3 - load the registry knowledge for selected components and propose up to three feasible system-level architecture options in architecture-options.md. Use after component selection is approved.
---

# Master orchestrator (Gate 3)

1. Read `requirements.md`, the approved `component-selection.md`, and for each required component its `architecture.md`, `guardrails.md` and `contracts.md`.
2. Note the review status of each file. If a file is `draft`, say so — draft knowledge is a hint, not evidence.
3. Reconcile dependencies into system-level options (topology, stack, data ownership, mobile ↔ backend contract, hosting).
4. Propose up to three feasible options. Two real options beat three where one is padding.
5. Compare on security, performance, reliability, cost, complexity, operations, and team fit.
6. Give a recommendation with reasons tied to FR/NFR IDs.
7. Stop for the human decision. Do not generate the wiki until an option is chosen.
