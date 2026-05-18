# Research State

Use explicit state for long or multi-turn research. Keep it in the conversation for small tasks. For longer tasks, write a scratch file under `/tmp` or a repo-local ignored path if available.

## Minimal State

```text
question:
mode:
assumptions:
local context:
external facts needed:
sources:
findings:
open questions:
decision:
```

## Deep Research State

```text
question:
mode: deep
route:
clarification:
  needed: yes|no
  question_or_skip_reason:
  assumptions:
plan:
  subquestions:
  source requirements:
  search queries:
  success criteria:
  out of scope:
loops:
  pass_1_broad_gather:
  draft_findings:
  gap_analysis:
  pass_2_follow_up:
  extra_passes:
sources:
  - title:
    url:
    date/version:
    supports:
findings:
  - claim:
    source_ids:
    confidence:
    inference: yes|no
    notes:
gaps:
  - gap:
    status:
draft:
verification:
final:
residual risk:
```

## Run Ledger

For deep research, maintain a run ledger in the conversation or a scratch file:

```text
route:
clarification decision:
approved/assumed plan:
source registry:
research loops:
findings matrix:
draft:
gap analysis:
citation verification:
final:
```

If the run is long, write the ledger to `/tmp/codex-research-run.md` or another
clearly named scratch path. Do not write repo-local artifacts unless the user
asks for persistent files.

## Hybrid Coding State

```text
user goal:
local files inspected:
external facts researched:
implementation decision:
files changed:
verification:
residual risk:
```

## Resume Rules

When resuming:

1. Re-read the state.
2. Check whether the user changed the goal.
3. Continue from the first incomplete stage.
4. Do not restart research unless the source assumptions are stale or wrong.
