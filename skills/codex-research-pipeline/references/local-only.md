# Local-Only Mode

Purpose: answer or code from local workspace evidence only.

This is the Codex-native counterpart to AIQ routing away from research. No external search is needed.

## Use When

- The user asks about this repo or checked-out files.
- The task is refactor, bug fix, local explanation, test addition, or architecture survey.
- The needed facts are in local files, command output, or tests.

## Workflow

```text
1. Inspect local files with `rg`, `sed`, `find`, tests, or build commands.
2. Build the answer or patch from local evidence.
3. Verify with tests or static checks when code changes are made.
4. Report files changed and validation.
```

## State

Track:

```text
local files inspected:
commands run:
decision:
files changed:
verification:
```

## Guardrails

- Do not browse or run external research for repo facts.
- If a local task depends on current third-party behavior, switch to `hybrid-coding`.
- Cite local files with file links, not web-style source lists.
