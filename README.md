# Process Library

A Git-native, human- and AI-readable library of business processes.

## Conventions

- Every process lives in `processes/P-###-kebab-name/`.
- Every `process.md` starts with YAML frontmatter validated against `_schemas/process.schema.json`.
- Decisions are captured as ADR-style files in `decisions/` (one file per decision, stable IDs).
- Policies live in `policy.md` next to the process and can be referenced by other processes via anchor links.
- Diagrams are authored in Mermaid (`.mmd`) so they are diffable in Git.
- Deliverable **templates** carry a `.template.` marker in the filename (e.g., `supplier-file.template.md`).

## Repository layout

```
/processes/
  /P-023-supplier-qualification/
      process.md
      policy.md
      CHANGELOG.md
      decisions/
      deliverables/
      inputs/
      diagrams/
      examples/
/_schemas/          JSON Schemas used for CI validation
/_taxonomy/         Controlled vocabularies (roles, systems, domains)
```

## How to contribute

1. Copy an existing process folder as a starting point.
2. Update the frontmatter — CI will fail if the schema is not respected.
3. Open a PR. CODEOWNERS routes review to the process owner + policy approvers.

## AI consumption

- Frontmatter fields (`inputs`, `outputs`, `decisions`, `raci`, `systems`) are structured on purpose:
  agents can build a dependency graph across the entire library without reading prose.
- Markdown bodies are ideal RAG chunks (short, self-contained, ID-referenced).
