# Deep Mode

Purpose: perform report-style research with explicit planning, evidence gathering, synthesis, and citation verification.

This is the Codex-native counterpart to AIQ deep research. Codex acts as planner, researcher, and synthesizer; no separate subagent runtime is required.

When the user explicitly allows subagents, delegation, or parallel research, read `parallel-research.md` and split independent subquestions into delegated research shards. Otherwise simulate the roles sequentially.

## Use When

- The user asks for deep research, investigation, comparison, evaluation, recommendation, or report.
- The task has multiple subquestions.
- Sources may conflict.
- The output affects architecture or strategic decisions.

## Workflow

```text
1. Clarify or skip
   - decide whether clarification is needed
   - if not needed, record the assumptions that make the scope sufficient
   - do not pause for approval unless ambiguity would materially change the work

2. Plan
   - define subquestions
   - define source requirements
   - define success criteria
   - use `planner-schema.md` for report-style research

3. Gather
   - collect source clusters for each subquestion
   - prefer primary sources
   - track dates/versions
   - use parallel subagents only when explicitly authorized
   - use `research-loops.md`: broad pass, draft/gap analysis, targeted follow-up pass

4. Findings
   - write claim/evidence/confidence triples
   - distinguish fact from inference
   - preserve specific facts, names, dates, figures, caveats, and disagreements

5. Synthesize
   - produce structured answer/report
   - cite external claims
   - include caveats
   - integrate across sources instead of summarizing each source separately

6. Verify
   - check citation coverage
   - check whether all subquestions are answered
   - name residual uncertainty
   - use `completion-check.md`
```

## Non-Skippable Checkpoints

Deep mode should stay close to AIQ's staged pipeline. Complete these checkpoints
in order:

```text
1. Route
   - confirm deep mode and the reason

2. Clarification Decision
   - ask only if the scope is materially ambiguous
   - otherwise record "clarification skipped" with assumptions

3. Plan
   - define the research objective
   - define 3-6 subquestions
   - define source requirements and search clusters
   - define success criteria
   - define out-of-scope topics

4. Research Loops
   - complete at least two procedural passes when feasible:
     broad gather -> draft findings/gap analysis -> targeted follow-up gather
   - if the second pass is unnecessary or blocked, record why

5. Source Registry
   - read/open sources before adding them
   - assign stable IDs such as S1, S2, S3
   - record what each source supports
   - merge subagent-local citations into one global registry before final synthesis

6. Findings
   - write claim/evidence/confidence triples
   - tie each important claim to one or more source IDs
   - mark inference explicitly
   - maintain a findings matrix: claim, source_ids, confidence, inference, notes

7. Synthesis
   - answer the user's question directly
   - integrate sources instead of listing summaries
   - cite claims with source IDs or inline links

8. Verification
   - run the citation checklist
   - run the completion checklist
   - name residual uncertainty
```

Do not provide a deep research final answer until all eight checkpoints are done.
If a checkpoint cannot be completed because of tool failure, source gaps, or
time/context limits, say exactly which checkpoint is incomplete and why.

## Visibility

Default behavior:

- Show a brief plan before or during gathering when the research will take more
  than a few tool calls.
- Keep the full source registry and findings internal unless they help the user
  evaluate the answer.
- Include enough final structure for the user to see that planning, source
  gathering, synthesis, and verification happened.

If the user asks whether the pipeline was followed, provide the completed
checkpoint list and cite the sources or local files used.

## State

Use the deep research state from `state.md`.

Minimum:

```text
question:
route:
clarification:
plan:
loops:
sources:
findings:
gaps:
draft:
verification:
final:
residual risk:
```

## Source Rules

- Prefer official/primary sources.
- Include source dates or versions when relevant.
- If sources conflict, preserve the conflict and explain the likely reason.
- Do not cite sources that were not actually read.
- Use only URLs/sources in the source registry.

## Output

Use a report shape:

```text
Summary
Key Findings
Analysis
Recommendation / Answer
Sources
Residual Uncertainty
```

Adjust headings to the task. Do not add a recommendation section if the user did not ask for a recommendation.

## Completion Check

Before final:

- clarification decision recorded
- plan subquestions answered
- constraints from planner-schema satisfied
- at least broad and targeted research passes completed or exception recorded
- source registry exists and contains only opened/read sources
- source IDs are global and subagent-local IDs are not leaked
- findings matrix exists
- major claims are tied to source IDs or inline links
- important claims cited
- local inferences labelled as inference
- citations point to actual read sources
- unsupported claims removed, rewritten, or marked as inference
- uncertainty explicit

## Report Quality

For report-style output:

- Use clear markdown headings.
- Write a coherent narrative from fundamentals to complex details.
- Prefer specificity over vague generalities.
- Explain mechanisms and causes, not just what happened.
- Include tables or structured comparisons when they improve clarity.
- Avoid meta-commentary about the research process unless the user asks.
- Always produce a best-effort report with limitations instead of stopping because sources are imperfect.
