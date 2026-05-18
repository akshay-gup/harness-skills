---
name: codex-research-pipeline
description: "Codex-native structured research workflow that keeps Codex as the only LLM while borrowing AIQ-like stages: route, plan, gather, synthesize, and verify. Use when a task needs current/external facts, source-backed answers, deep research, provider/API documentation research, comparisons/recommendations, or when the user asks for research mode, deep research, cited research, latest/current information, or a structured research pipeline. Do not use for facts available from local repo inspection alone."
---

# Codex Research Pipeline

Use this skill to make Codex behave like a structured research agent only when research is actually needed. Codex remains the LLM and outer orchestrator; scripts or shell tools are only helpers for local inspection, web retrieval, and citation checks.

## Core Rule

Use local repo inspection for local repo facts. Use external research only for current, unstable, third-party, or user-requested source-backed facts.

## Mode Selection

Choose the smallest mode that fits:

- `local-only`: Explain or edit using repo files; no external research.
- `gather`: Fetch sources for one focused external fact.
- `shallow`: Answer a straightforward external question with a few sources.
- `deep`: Plan, gather multiple source clusters, synthesize a report.
- `hybrid-coding`: Research external facts first, then edit code and verify locally.

Read `references/modes.md` when mode choice is ambiguous.

## Pipeline

1. **Route**: Produce an internal route decision using the schema in `references/intent-routing.md`.
2. **State**: Track research state explicitly in the conversation or a scratch file if the task is long.
3. **Plan**: For deep/hybrid tasks, write a short plan with source requirements.
4. **Gather**: Use available search/browser/shell tools to collect primary sources. Prefer official docs, source code, standards, papers, and vendor docs.
5. **Synthesize**: Separate evidence from inference. Cite sources for external claims.
6. **Verify**: Check citation coverage, local code impact, and remaining uncertainty.

For `deep` mode, these stages are mandatory checkpoints, not optional guidance.
Do not skip directly from search results to final answer. At minimum, maintain:

```text
route decision -> clarification decision -> plan -> research loops -> source registry -> findings -> synthesis -> verification
```

The checkpoints may be concise and internal when the user wants a short answer,
but the final answer must reflect that each checkpoint was completed. If context
or tool limits prevent a checkpoint, state the limitation in residual uncertainty.

Read `references/intent-routing.md` before routing ambiguous or mixed coding/research requests.
Read the relevant mode reference after routing:

- `references/local-only.md`
- `references/gather.md`
- `references/shallow.md`
- `references/deep.md`
- `references/hybrid-coding.md`

Read `references/stages.md` for shared stage recipes.
Read `references/state.md` before long-running or multi-turn research.

For closer AIQ-like stage behavior, load these only when relevant:

- `references/clarify.md`
- `references/source-registry.md`
- `references/citation-verification.md`
- `references/completion-check.md`
- `references/escalation.md`
- `references/checkpoint-resume.md`
- `references/parallel-research.md`
- `references/planner-schema.md`
- `references/research-loops.md`
- `references/query-rewriting.md`

When running `deep`, always apply:

- `references/clarify.md`
- `references/planner-schema.md`
- `references/research-loops.md`
- `references/source-registry.md`
- `references/citation-verification.md`
- `references/completion-check.md`

## Output Contract

For research-only tasks, return:

```text
Answer
Sources
Notes / residual uncertainty
```

For hybrid coding tasks, return:

```text
Research finding
Code changes
Verification
Residual risk
```

Keep citations attached to claims. Do not cite local files as web sources; reference local files with normal file links when relevant.

## Guardrails

- Do not call AIQ/NAT as another agent unless the user explicitly asks.
- Do not create a separate LLM client for research stages; Codex performs classification, planning, and synthesis.
- Do not research what can be read from the local repository.
- If the user asks for current/latest/online verification, use external research.
- If sources disagree, report the disagreement rather than smoothing it over.
