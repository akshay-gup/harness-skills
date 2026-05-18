# Checkpoint And Resume Stage

Purpose: mimic AIQ checkpointing with lightweight manual state.

## When To Checkpoint

Use explicit state when:

- research spans many sources
- the task may be interrupted
- coding depends on research findings
- the user asks to pause/resume

## Where To Keep State

Prefer conversation state for small tasks. For longer tasks, use a scratch file:

```text
/tmp/codex-research-<topic>.md
```

Use a repo-local file only if the user wants the research artifact saved in the project.

## Checkpoint Shape

```text
question:
mode:
current stage:
route decision:
plan:
source registry:
findings:
draft/decision:
open questions:
next action:
```

## Resume Workflow

```text
1. Read checkpoint.
2. Check whether the user's goal changed.
3. Continue from `current stage`.
4. Reuse existing sources/findings.
5. Do not restart unless assumptions are stale or invalid.
```

## Completion

At completion, summarize:

```text
final answer/decision:
sources used:
verification:
remaining uncertainty:
```
