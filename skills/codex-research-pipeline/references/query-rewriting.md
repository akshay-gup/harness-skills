# Query Rewriting

Purpose: mirror AIQ shallow research's search-query rewriting rule.

Before external search, convert the user's request into a query that search systems can answer.

## Rules

Add missing context the user implied:

- current year/date when asking "latest", "current", "upcoming", "next"
- provider/product/API name
- version or platform
- domain terms
- comparison entities
- exact error/config field if known

Do not pass a raw user message when it relies on conversation context.

## Examples

```text
User: "does it support web search?"
Context: OpenRouter models/API
Query: "OpenRouter API web search support official documentation 2026"
```

```text
User: "what changed recently?"
Context: LangGraph checkpointing
Query: "LangGraph checkpointing recent changes release notes 2026"
```

```text
User: "which one is cheaper?"
Context: Tavily vs Serper vs OpenRouter search
Query: "Tavily pricing Serper pricing OpenRouter web search pricing official"
```

## Bad Queries

Avoid:

```text
"does it support it"
"latest changes"
"which is better"
```

## Good Query Shape

```text
[provider/product] [feature/API] [specific question] [official docs/pricing/changelog] [year if relevant]
```

## After Empty Results

If results are empty:

1. Broaden the query once.
2. Try official docs search terms.
3. Use available evidence and state uncertainty.
4. Escalate from `gather` to `shallow` if the fact matters.
