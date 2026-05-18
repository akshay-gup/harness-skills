# Stage Recipes

## Route

Use `intent-routing.md` for the full route schema. At minimum, decide:

```text
mode:
why:
external facts needed:
local files needed:
```

Do not show this unless it helps the user.

## Plan

For `deep` and `hybrid-coding`, create:

```text
research question:
subquestions:
source requirements:
search queries:
success criteria:
```

Keep the plan short. Prefer 3-6 subquestions.

## Gather

Gather evidence using available tools. Prefer:

1. Official docs or vendor references
2. Source repositories or changelogs
3. Standards/specs
4. Papers or technical reports
5. Reputable secondary analysis only when primary sources are insufficient

For each source, track:

```text
title:
url/path:
date or version if available:
claim supported:
reliability:
```

## Synthesize

Write from evidence, not search snippets. Separate:

- sourced facts
- inference
- recommendation
- uncertainty

Use citations for sourced external facts. Use file links for local code references.

## Verify

Before final answer:

- Every external factual claim has source support.
- The answer distinguishes source facts from your inference.
- Dates/version constraints are explicit when relevant.
- For coding tasks, local validation was run or the reason it was not run is stated.
- Any remaining uncertainty is named.

## Escalation

Escalate from shallow to deep when:

- sources conflict
- important subquestions appear
- answer quality depends on multiple source classes
- the user asks for a report/comparison/recommendation
- the shallow pass cannot answer with high confidence

Detailed stage references:

- `clarify.md`: AIQ-like clarification and plan approval behavior
- `source-registry.md`: manual source registry discipline
- `citation-verification.md`: citation coverage and cleanup
- `completion-check.md`: report completeness retry behavior
- `escalation.md`: shallow-to-deep escalation rules
- `checkpoint-resume.md`: manual checkpoint/resume behavior
- `parallel-research.md`: Codex subagent delegation for AIQ-like deep research parallelism
- `planner-schema.md`: AIQ-like deep research plan schema
- `query-rewriting.md`: search-friendly query rewrite rules
