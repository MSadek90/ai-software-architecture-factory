# AI Software Architecture Factory

A stable, versioned repo that lets an AI design new **mobile + backend** products the same way every time: discover requirements, select reusable components, compare architecture options, record decisions — and only then write code.

**Version:** 1.0.0

## How it works

```mermaid
flowchart LR
  I[Product idea] --> G1[1 · Discovery<br/>requirements.md]
  G1 -->|approve| G2[2 · Component selection<br/>component-selection.md]
  G2 -->|approve| G3[3 · Master orchestrator<br/>architecture-options.md]
  G3 -->|decide| G4[4 · Architecture wiki<br/>6 files]
  G4 -->|approve| G5[5 · Implementation]
  R[(Registry<br/>23 components × 5 files)] -.knowledge.-> G2
  R -.knowledge.-> G3
```

## Repo layout

```text
README.md            this file
CLAUDE.md            rules for Claude Code in this repo
MASTER-GUIDE.md      the full method
VERSION / CHANGELOG  versioning of the factory
.claude/skills/      discovery · component-selection · master-orchestrator · architecture-wiki · registry-review
registry/            23 components, each with discovery/architecture/contracts/guardrails/verification
templates/project/   files copied into every new project repo
projects/README.md   how projects relate to the factory
```

## Start a new product
Open Claude Code in this repo and say:

> I have a new product idea: … Run discovery and create the project in `<path to project repo>`.

## Keep the factory stable
- Every change goes through a commit and a `CHANGELOG.md` entry.
- Releases are git tags (`v1.0.0`, `v1.1.0`, …).
- Each project records the factory version it used.
