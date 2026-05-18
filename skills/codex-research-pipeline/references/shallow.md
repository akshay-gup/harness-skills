# Shallow Mode

Purpose: produce a concise, cited answer for straightforward external questions.

This mirrors AIQ shallow behavior semantically: bounded research, few sources, concise synthesis, and escalation when confidence is low.

## Use When

- The question is externally answerable without a full report.
- 2-5 authoritative sources are enough.
- The user needs a quick explanation, API behavior, current status, or simple comparison.

## AIQ-Like Constraints

```text
max source/tool iterations: about 5
max calls per search tool: about 2 before changing query or synthesizing
source target: 2-5 authoritative sources
answer length: concise unless user asks otherwise
must cite: external factual claims
must escalate: if confidence remains low
```

## Source Hierarchy

For this internet-only setup:

1. Official/vendor docs for API, product, model, or provider behavior.
2. Academic papers/standards for scientific or technical validation.
3. Reputable web sources for general facts, news, or when primary sources are unavailable.

If internal/user documents appear in a future setup, they outrank external web sources for questions about those documents.

## Query Rewriting

Before searching, rewrite the user's question into a search-friendly query:

- include current year/date when relevant
- expand vague shorthand
- include provider/product/API names
- include version/scope terms
- do not search the raw user message if it depends on implied context

Read `query-rewriting.md` for details.

## Workflow

```text
1. Restate the precise question internally.
2. Rewrite the search query.
3. Gather 2-5 sources, preferring primary sources.
4. Extract findings source-by-source.
5. Synthesize a concise answer.
6. Verify every external claim has source support.
7. Escalate to deep if sources conflict or coverage is inadequate.
```

## State

```text
question:
sources:
  - title:
    url:
    supports:
findings:
answer:
confidence:
escalate_to_deep:
```

## Output

```text
Answer

Sources
- title - URL

Notes
- uncertainty or caveats, if any
```

## Escalate To Deep

Escalate when:

- sources conflict
- multiple subquestions emerge
- a recommendation depends on tradeoffs
- the answer cannot be supported cleanly by gathered sources
- the user asks for thorough/deep/report-style output
