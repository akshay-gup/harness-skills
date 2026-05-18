# Parallel Research Stage

Purpose: approximate AIQ deep research's planner/researcher delegation using Codex subagents when the user explicitly authorizes subagents, delegation, or parallel agent work.

## Use Only When Authorized

Use parallel subagents only when the user asks for or permits:

- subagents
- delegation
- parallel research
- multiple agents
- concurrent investigation

Otherwise, perform the same roles sequentially in the main Codex session.

## AIQ-Like Role Mapping

```text
AIQ orchestrator
  -> main Codex session

AIQ planner-agent
  -> main Codex planning step, or one planner subagent if explicitly useful

AIQ researcher-agent calls
  -> Codex explorer/research subagents for independent source clusters

AIQ final synthesis
  -> main Codex session only
```

## When Parallelism Helps

Use subagents for independent sidecar tasks:

- source cluster A vs source cluster B
- local repo inspection vs external docs research
- independent vendor/provider comparisons
- citation policy investigation vs implementation inspection

Do not delegate:

- the immediate blocking question if the main answer depends on it now
- final synthesis
- final recommendation
- tightly coupled code edits

## Delegation Pattern

Before spawning:

```text
1. Write the research plan.
2. Identify independent subquestions.
3. Keep one immediate task for main Codex.
4. Delegate only bounded sidecar tasks.
```

Subagent prompt shape:

```text
Investigate [specific question].
Use primary sources where possible.
Return:
- cluster:
- sources:
  - title:
    url:
    publisher:
    date/version:
    supports:
- claims:
  - claim:
    source_refs:
    confidence: high|medium|low
    inference: yes|no
    notes:
- gaps:
- follow_up_queries:
Do not synthesize the final answer.
```

## Integration

Main Codex must:

```text
1. Read subagent findings.
2. Deduplicate sources.
3. Renumber all sources into one global source registry.
4. Convert subagent source_refs to global source IDs.
5. Resolve conflicts.
6. Run the required broad/gap/follow-up research loop.
7. Synthesize final report.
8. Run citation verification and completion check.
```

## Guardrails

- Do not duplicate work across subagents.
- Do not let subagents edit overlapping files unless explicitly assigned.
- Treat subagent results as evidence, not final answer.
- Cite sources from subagent reports only after checking they support the claim.
- Do not expose subagent-local citation IDs in the final answer.
