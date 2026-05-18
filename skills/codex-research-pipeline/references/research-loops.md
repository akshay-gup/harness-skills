# Research Loops

Purpose: approximate AIQ deep research's iterative draft/gap/follow-up behavior without a LangGraph runtime.

## Loop Policy

Do not hardcode an arbitrary number of searches. Do require two procedural
passes for deep research when feasible:

```text
pass 1: broad gather
draft findings
gap analysis
pass 2: targeted follow-up gather
final synthesis
```

This mirrors AIQ's default two research iterations while allowing Codex to stop
or continue for a reason.

## Required Passes

### Pass 1: Broad Gather

- Cover every planned subquestion at least once.
- Prefer official/primary sources.
- Build or extend the source registry.
- Record early findings and conflicts.

### Draft Findings

After pass 1, create a concise internal draft:

```text
answered:
partially answered:
missing:
conflicts:
weak citations:
follow_up_queries:
```

### Gap Analysis

Run the second pass only against named gaps:

- missing subquestion coverage
- outdated or non-primary source support
- conflicting claims
- important figures, dates, or eligibility rules
- uncited central claims

### Pass 2: Targeted Follow-Up

- Execute the follow-up queries.
- Add newly read sources to the registry.
- Replace weak claims with stronger sourced claims.
- Mark unresolved gaps explicitly.

## Optional Extra Passes

Do a third pass only when:

- a central claim remains unsupported
- sources conflict on a key point
- the user explicitly asks for exhaustive research
- the first two passes expose a new critical branch

Stop after the third pass unless the user explicitly asks to continue.

## Exceptions

If the second pass is not done, record one of:

```text
second pass skipped: task was narrow and all subquestions were answered
second pass blocked: source/tool failure
second pass blocked: time/context limit
second pass deferred: user requested a shorter answer
```

Do not silently skip the second pass in deep mode.

