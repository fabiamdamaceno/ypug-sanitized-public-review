# AI Career Workflow - Minimal Public Review

## Overview

This repository is a minimal public review version of a broader AI-assisted workflow project. It preserves the architecture, design rationale, representative flow, and synthetic examples while omitting implementation details, reusable source material, and private project assets.

The project is best read as a technical portfolio artifact. It is not a full source release and is not intended to reproduce the original commercial workflow.

## Problem

AI writing workflows can generate fluent but unsupported outputs. In career-facing use cases, that creates risk: a system may inflate seniority, invent metrics, blur real experience with training exposure, or produce downstream artifacts that no longer match the user's confirmed facts.

This project explores a safer workflow design: collect structured evidence first, use that evidence as the factual base, and validate generated outputs against stated constraints.

## What This Public Review Version Contains

- A high-level architecture overview.
- A prompt-system overview without full prompt text.
- A summary of the evaluation approach.
- A limitations document.
- An omitted-material disclosure.
- A fictional sample input.
- A simplified sample output.

## What Was Omitted

- Full internal instruction sequences.
- Copy-paste-ready instruction templates.
- Complete multi-step workflow instructions.
- Detailed assessment rules or internal decision methods.
- Full output templates and internal schemas.
- Real user, candidate, customer, or company data.
- Word documents and internal reference files.

## System Architecture

The original workflow is organized as staged responsibilities:

1. Collect user-provided context.
2. Structure confirmed facts into an intermediate factual base.
3. Generate review artifacts from that base.
4. Validate outputs for unsupported claims, missing facts, and consistency issues.

The public version documents this architecture at a conceptual level. It intentionally excludes the full prompt implementation.

See [docs/architecture.md](docs/architecture.md).

## Prompt Workflow

The central prompt-design idea is separation of responsibilities:

- discovery before writing,
- source material before generated artifacts,
- validation after generation,
- explicit handling of uncertainty.

The public version explains this pattern without publishing standalone prompt files. See [docs/prompt-system-overview.md](docs/prompt-system-overview.md).

## Example Input and Output

The included examples are fictional:

- [examples/sample-input.md](examples/sample-input.md)
- [examples/sample-output.md](examples/sample-output.md)

## Technical Decisions

- Use staged workflow design instead of one large prompt.
- Preserve a factual base before writing.
- Treat missing information as a first-class output concern.
- Keep validation conceptually separate from generation.
- Document omissions honestly rather than publishing reusable commercial logic.

## Evaluation Approach

The evaluation approach focuses on checking whether generated artifacts remain faithful to confirmed input. It does not publish detailed assessment rules or exact internal thresholds.

See [docs/evaluation-strategy.md](docs/evaluation-strategy.md).

## Limitations

This repository does not include an application runtime, backend, frontend, automated tests, hosting setup, training pipeline, real generated outputs, or the full commercial workflow.

See [docs/limitations.md](docs/limitations.md).

## Why This Project Matters

The project demonstrates engineering judgment around AI workflow design: decomposition, constraints, artifact boundaries, validation thinking, and safe public documentation. The minimal version is intentionally small so the core design can be reviewed without exposing the underlying product.
