# Projects

Projects do **not** live inside the factory. Each product has its own repo:

```text
my-product/
  CLAUDE.md                     ← from templates/project/CLAUDE.md
  docs/architecture/
    requirements.md
    component-selection.md
    architecture-options.md
    architecture-wiki/ (6 files)
  mobile/
  backend/
```

The project records the factory version it was designed with. Updating the factory never changes a running project's decisions.

Optional: keep a list of projects designed with the factory below.

| Project | Repo | Factory version | Status |
|---|---|---|---|
