# Prompt System Overview

The original project uses instruction decomposition to keep discovery, generation, and validation separate. This public version describes that design without publishing the underlying instruction set.

## Design Pattern

The workflow is organized around a few responsibilities:

1. Ask for context before writing.
2. Preserve confirmed facts in an intermediate artifact.
3. Generate outputs from that artifact.
4. Validate generated outputs against the confirmed facts.
5. Mark uncertainty instead of filling gaps with invented details.

## Why This Matters

One large prompt can blur collection, synthesis, and validation. Separating those responsibilities makes the workflow easier to reason about and reduces the risk of unsupported output.

## Public Boundary

This repository intentionally does not include:

- complete internal instruction sequences,
- internal agent source files,
- complete question banks,
- reusable internal decision methods,
- detailed output contracts.

## Representative Prompt Concept

The public-level instruction can be summarized as:

```text
Collect confirmed facts first. Generate only from those facts. Flag missing information. Validate outputs for unsupported claims.
```

This is illustrative only. It is not the original commercial prompt.
