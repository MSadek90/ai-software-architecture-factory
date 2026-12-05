---
name: component-selection
description: Gate 2 - assess every registry component against an approved requirements.md and fill component-selection.md. Use after discovery is approved.
---

# Component selection (Gate 2)

1. Read the project `requirements.md` and `registry/index.md`.
2. For every component, read its `discovery.md` and classify: `required`, `optional`, `not-needed`, `unknown`.
3. For each `required`/`optional`: list sub-capabilities IN and OUT, dependencies, and the FR/NFR it traces to.
4. A component marked `not-needed` must still have a one-line rationale.
5. Check dependencies: if A is required and depends on B, B cannot be `not-needed` without an explanation.
6. Add domain capabilities not in the registry if requirements justify them.
7. Stop and ask for approval. Record approver and date only after the user approves.
