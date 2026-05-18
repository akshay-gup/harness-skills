# Clarify Stage

Purpose: mirror AIQ's optional clarifier without creating an interactive bottleneck by default.

## Use When

- The query is underspecified and deep research would branch in multiple directions.
- The user asks for a recommendation but omits constraints.
- The planned research scope is expensive or likely to be wrong without one key answer.

## Avoid When

- The user wants a quick answer.
- Reasonable assumptions are safe and can be stated.
- The task is a coding task with enough local context.

## Workflow

```text
1. Identify the missing constraint.
2. Ask at most 1-3 concise questions if blocked.
3. If not blocked, state assumptions and continue.
4. For deep research, produce a short plan before gathering.
5. If the user rejects the plan, stop and ask for revised scope.
```

For every deep run, record one of:

```text
clarification needed: [question asked]
clarification skipped: [scope sufficient because ...]
```

This mirrors AIQ's clarifier node as a procedural gate even when no user
interaction is needed.

## AIQ-Like Clarification Rules

- Ask only when clarification would materially improve research quality.
- Ask one high-impact question at a time.
- Never ask more than two clarification questions total.
- Include a skip/proceed option.
- Tailor options to the user's actual topic; do not use generic templates.
- Do not answer the research question during clarification.
- If the request is clear enough, proceed without asking.

Question format:

```text
**Focus/Criteria/Scope**: concise question

1. Option: explanation
2. Option: explanation
3. Option: explanation
4. Open exploration / proceed with best-effort assumptions

Please choose a number, add context, or type "skip" to proceed.
```

## Plan Preview

For deep research, use:

```text
Research objective:
Scope:
Out of scope:
Subquestions:
Source requirements:
Expected output:
Assumptions:
```

## Codex-Specific Rule

Do not pause for approval unless user intent is genuinely ambiguous or the user explicitly requested plan approval. Codex should usually proceed with stated assumptions.
