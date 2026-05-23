# Architecture

This project is a prompt-based workflow, not a conventional application codebase.

The public version describes the architecture without including the original prompt files or reusable templates.

## Conceptual Components

| Component | Responsibility | Public Detail Level |
| --- | --- | --- |
| Workflow control | Keeps the process ordered and prevents premature generation. | High-level summary only |
| Discovery stage | Collects user-provided facts, gaps, and uncertainty. | High-level summary only |
| Factual base | Serves as the source material for later generated artifacts. | Conceptual description |
| Generation stage | Produces review artifacts from confirmed facts. | Conceptual description |
| Validation stage | Checks consistency, unsupported claims, and missing information. | Summary only |

## Data Flow

```text
User-provided context
  -> structured factual base
  -> generated review artifact
  -> validation notes
```

The important architectural pattern is the boundary between confirmed input and generated output. Later stages may organize or summarize confirmed facts, but they should not invent new facts.

## Design Boundaries

This repository does not include:

- standalone prompt files,
- reusable instruction templates,
- full internal output formats,
- detailed assessment rules,
- backend/frontend code,
- deployment or hosting setup,
- model development or training pipeline code.

## Review Value

The architecture demonstrates staged AI workflow design, separation of responsibilities, output constraints, and explicit omission of implementation detail that is not needed for public review.
