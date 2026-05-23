# Evaluation Strategy

The evaluation approach focuses on whether generated artifacts remain faithful to confirmed input.

## Evaluation Goals

- Detect unsupported claims.
- Avoid inflated seniority, responsibility, tools, or metrics.
- Identify missing information that should remain explicit.
- Check whether the output is consistent with the documented input.
- Keep uncertainty visible when evidence is incomplete.

## What Is Public

The public version describes evaluation intent and safety principles. It does not publish the full assessment rules, thresholds, or internal review heuristics.

## Example Checks

At a high level, a reviewer could ask:

- Is this claim supported by the input?
- Is this metric confirmed or only estimated?
- Does the output distinguish training exposure from real operational use?
- Does the output avoid overstating ownership or leadership?

## Omitted Evaluation Detail

[Implementation detail omitted in this public review version.]

The original project contains more detailed validation behavior. That detail is intentionally excluded from this minimal public version.
