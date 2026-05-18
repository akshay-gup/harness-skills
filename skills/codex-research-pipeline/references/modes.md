# Research Mode Selection

Use this reference when choosing how much structure to apply.

For AIQ-like intent/depth routing, prefer `intent-routing.md`; this file explains the operational modes after routing.

## local-only

Use when:

- The answer is in repo files.
- The task is code explanation, refactor, bug fix, test addition, or local architecture survey.
- The user did not ask for current external info.

Process:

```text
inspect files -> reason -> edit/answer -> verify locally
```

Details: see `local-only.md`.

## gather

Use when:

- One current external fact is needed.
- A coding task depends on a specific third-party API behavior.
- You need 1-3 authoritative sources before proceeding.

Process:

```text
focused question -> search/read source -> extract fact/source -> continue
```

Details: see `gather.md`.

## shallow

Use when:

- The user asks a straightforward external question.
- The answer can be supported by a small number of sources.
- No long report or multi-part plan is needed.

Process:

```text
question -> 2-5 sources -> concise answer -> citations
```

Details: see `shallow.md`.

## deep

Use when:

- The user asks for deep research, comparison, evaluation, market/product recommendation, multi-source synthesis, or a report.
- The problem has subquestions or source classes.
- Accuracy depends on reconciling multiple sources.

Process:

```text
question -> plan -> source clusters -> findings -> synthesis -> citation check
```

Details: see `deep.md`.

## hybrid-coding

Use when:

- Code changes depend on external/current docs or API behavior.
- The user wants implementation after research.

Process:

```text
inspect local code -> gather external facts -> decide approach -> edit -> test/validate
```

Details: see `hybrid-coding.md`.

## Trigger Heuristics

Research triggers:

- "latest", "current", "today", "recent"
- "look up", "search", "verify online", "browse"
- third-party docs/API behavior that may have changed
- pricing, model availability, regulations, recommendations
- explicit request for citations or sources

Local-only triggers:

- "where is", "explain this file", "refactor", "fix", "add tests"
- architecture of this checked-out repo
- behavior visible from local code
