# Gather Mode

Purpose: collect source-backed evidence for one focused external fact.

This is smaller than AIQ shallow research. It is for fact acquisition, not full answer synthesis.

## Use When

- One external/current fact is blocking the task.
- A third-party API field, endpoint, model name, version, or policy may have changed.
- Codex needs a source before continuing with code.

## Workflow

```text
1. Write the focused question.
2. Search or open the most authoritative source.
3. Extract only the claim needed.
4. Record title, URL, date/version if available, and the supported claim.
5. Continue the parent task.
```

## Source Preference

Prefer:

1. Official documentation
2. Official API references
3. Source repositories or changelogs
4. Standards/specs
5. Vendor announcements

Avoid relying on blogs or summaries when primary sources exist.

## Output

For a standalone gather request:

```text
Finding: ...
Source: ...
Confidence: high|medium|low
```

For a hybrid coding task, keep the finding in state and proceed.

## Escalate

Escalate to `shallow` when:

- one source is insufficient
- the source is ambiguous
- there are two plausible interpretations
- the fact materially affects a design choice
