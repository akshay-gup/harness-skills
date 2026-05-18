# Completion Check Stage

Purpose: mimic AIQ deep research's report completeness checks and feedback retry loop.

## Use When

- Running `deep` mode.
- Producing a report, comparison, recommendation, or architecture decision.
- The first draft feels too short, uncited, or incomplete.

## Completeness Criteria

Check:

```text
route decision recorded:
clarification decision recorded:
plan completed:
subquestions answered:
two-pass research loop completed or exception recorded:
enough detail:
section structure:
source registry completed:
global source IDs used:
findings matrix completed:
sources section:
valid citations:
claim/source alignment checked:
no unresolved "should I proceed" language:
recommendation included only if requested:
residual uncertainty named:
```

## Retry Rules

If incomplete, do not restart from scratch. Fix the specific defect:

- Missing sources section -> add source registry and citations.
- Too short -> expand analysis from existing findings.
- Missing subquestion -> gather/fill that subquestion.
- Invalid citations -> verify against registry and rewrite.
- Gave-up language -> replace with best answer plus assumptions.

## Final Gate

Before final answer, ensure:

```text
the output directly answers the user's question
all deep checkpoints are complete or explicitly marked incomplete
external facts are sourced
local code implications are clear if relevant
uncertainty is explicit
```

For deep mode, if any of the required checkpoints are incomplete, either fix the
specific gap before finalizing or disclose the incomplete checkpoint in residual
uncertainty.
