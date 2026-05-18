# Source Registry Stage

Purpose: mimic AIQ's source registry manually so citations are tied to sources actually read.

## Registry Shape

Track sources as:

```text
[S1]
title:
url:
publisher:
date/version:
accessed:
supports:
notes:
```

For local repo sources:

```text
[L1]
file:
line/section:
supports:
```

## Rules

- Add a source only after opening/reading it, not from a search result title alone.
- Use stable IDs: `S1`, `S2`, `S3` for external sources; `L1`, `L2` for local files.
- Tie each finding to one or more source IDs.
- Do not cite URLs that are not in the registry.
- If provider-native search gives citations, convert them into registry entries before synthesis.
- If subagents return their own source IDs, discard those IDs and renumber all
  read sources into one global registry before final synthesis.
- For `deep` mode, do not synthesize the final answer until a registry exists.
- If a source is useful for context but does not support a final claim, mark it as background or omit it from final citations.

## Finding Shape

```text
claim:
source_ids:
confidence: high|medium|low
inference: yes|no
notes:
```

## Findings Matrix

For deep research, maintain a matrix internally or visibly when useful:

```text
claim | source_ids | confidence | inference? | notes
```

Every central claim should appear in the matrix before final synthesis. If a
claim is important but not sourced, either gather another source, mark it as
inference, or remove it.

## Use

Use this for `shallow`, `deep`, and `hybrid-coding` when citations matter. For quick `gather`, a single source entry is enough.

In `deep` mode, the registry is mandatory. It may remain internal, but the final
answer's citations must be traceable to it.
