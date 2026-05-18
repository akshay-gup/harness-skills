# Escalation Stage

Purpose: mimic AIQ shallow-to-deep escalation semantics.

## Escalation Ladder

```text
local-only -> gather -> shallow -> deep
```

Move upward only when needed.

## Gather To Shallow

Escalate when:

- one source is not enough
- the source is ambiguous
- implementation depends on interpretation
- the fact has changed recently or may vary by provider/version

## Shallow To Deep

Escalate when:

- confidence is low
- sources conflict
- multiple subquestions appear
- a recommendation requires tradeoffs
- the output needs report structure
- the user asks for "deep", "thorough", "compare", "evaluate", or "investigate"

## Deep Not Needed

Do not escalate when:

- the answer is directly supported by 2-5 sources
- the user asked for a concise answer
- the remaining uncertainty is minor and can be stated

## Escalation Output

When escalating, keep prior work:

```text
reason for escalation:
sources already gathered:
open questions:
next plan:
```
