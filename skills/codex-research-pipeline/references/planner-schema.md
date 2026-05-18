# Planner Schema

Purpose: mirror AIQ's deep planner prompt as a Codex-native planning artifact.

Use for `deep` and substantial `hybrid-coding` tasks.

## Planning Workflow

Before gathering deeply:

```text
1. Analyze the task.
2. Identify explicit and implicit requirements.
3. Define out-of-scope topics.
4. Create a report title and table of contents.
5. Define constraints/acceptance criteria.
6. Generate self-contained search queries.
7. Verify the plan covers the user request.
```

## Plan Shape

Use this structure internally or in a scratch state:

```json
{
  "task_analysis": {
    "user_intent": "what the user wants to achieve",
    "explicit_requirements": ["requirements stated by user"],
    "implicit_requirements": ["requirements needed for a complete answer"],
    "out_of_scope": ["tangential topics to exclude"],
    "language": "language of user request"
  },
  "report_title": "concise report title",
  "report_toc": [
    {
      "id": "1",
      "title": "specific section title",
      "subsections": [
        {"id": "1.1", "title": "specific subsection title"}
      ]
    }
  ],
  "constraints": [
    {
      "category": "content|source|structure|depth|format|exclusion",
      "constraint": "specific acceptance criterion",
      "rationale": "why it matters",
      "verification": "how to check it"
    }
  ],
  "queries": [
    {
      "query": "specific self-contained search query",
      "target_sections": ["section title"],
      "rationale": "why this query is needed"
    }
  ]
}
```

## TOC Rules

- Use up to 8 top-level sections.
- Use specific, descriptive titles.
- Include subsections when they clarify coverage.
- Include limitations, comparisons, or perspectives when warranted.
- Match the language of the user's task.

## Constraint Rules

Constraints should be:

- specific
- actionable
- grounded in the user's request or discovered evidence
- verifiable before final output

Include constraints for:

- source quality
- required entities/dates/versions
- comparison criteria
- output structure
- exclusions

## Query Rules

Queries must be:

- self-contained
- specific
- non-duplicative
- mapped to report sections
- written so another researcher could run them without extra context

## Verification

Before leaving planning:

- the TOC directly addresses the question
- all explicit requirements are covered
- implicit requirements are noted
- out-of-scope is clear
- each major section has at least one query or local evidence path
