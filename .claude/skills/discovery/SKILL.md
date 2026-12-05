---
name: discovery
description: Start a new product from a product idea - create docs/architecture in the target project repo from templates/project and fill requirements.md by asking questions. Use when the user gives a new product idea.
---

# Discovery (Gate 1)

1. Ask for the target project repo path. Projects live in their own repos, not inside the factory.
2. Copy `templates/project/` into `<project>/docs/architecture/` and `templates/project/CLAUDE.md` into the project root.
3. Replace `{{PROJECT_NAME}}`, `{{DATE}}`, and `{{FACTORY_VERSION}}` (from `/VERSION` + current git tag/commit).
4. Fill `requirements.md` from what the user said. Ask the blocking questions in small batches (max 5 at a time).
5. Every NFR must be measurable. If the user cannot give a number, record it as a blocking question.
6. Stop. Show a short summary of requirements and open questions. Do not continue to component selection without explicit approval.
