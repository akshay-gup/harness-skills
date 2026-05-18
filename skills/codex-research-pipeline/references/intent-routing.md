# Intent Routing

This reference adapts the AIQ intent classifier semantics for Codex-native use. It is not a separate LLM call; Codex makes this decision internally before acting.

## Internal Route Schema

For non-trivial tasks, decide this internally:

```json
{
  "intent": "meta|local|coding|research|hybrid",
  "research_depth": "none|gather|shallow|deep",
  "external_facts_needed": true,
  "local_repo_inspection_needed": true,
  "meta_response": null,
  "routing_reason": "short reason",
  "confidence": "low|medium|high"
}
```

Do not show the JSON unless it helps explain process or the user asks.

## Intent Meanings

`meta`
: The user asks about capabilities, process, high-level guidance, or what the agent can do. Answer directly unless current facts are needed.

`local`
: The user asks about this repo/workspace. Inspect local files. Do not browse or research external sources.

`coding`
: The user asks for code edits, tests, refactors, or debugging. Inspect/edit/run local validation. Research only if third-party/current behavior is required.

`research`
: The user asks for source-backed external/current information.

`hybrid`
: The user asks for code work that depends on external/current facts. Research first, then code.

## Depth Rules

Use `none` when no external research is needed.

Use `gather` when one focused external fact/source is enough, for example:

- current endpoint or config field name
- one official docs claim
- one compatibility/version fact

Use `shallow` when the answer is straightforward but needs 2-5 sources, for example:

- "what is X currently?"
- "how does this API option work?"
- "which provider supports this feature?"

Use `deep` when the question needs planning, comparison, reconciliation, or a report, for example:

- multi-option recommendations
- competing sources or unclear docs
- broad architecture decisions
- "deep research", "investigate", "compare", "evaluate"
- current facts that affect code design across multiple files

## AIQ-Like Route Mapping

```text
meta
  -> answer directly

local/coding + research_depth=none
  -> local repo workflow

research + gather
  -> focused source lookup

research + shallow
  -> concise cited answer

research + deep
  -> plan -> gather -> synthesize -> verify

hybrid
  -> inspect local code -> gather/shallow/deep as needed -> edit -> verify
```

## Escalation Rules

Escalate from `gather` to `shallow` when:

- one source is insufficient
- the source is ambiguous
- the answer affects implementation choices

Escalate from `shallow` to `deep` when:

- sources conflict
- the answer has multiple subquestions
- shallow sources do not support a confident answer
- a recommendation or architecture decision is needed
- the user asks for a report, comparison, or thorough analysis

## Examples

```text
User: "where is the research loop in this repo?"
intent=local, research_depth=none
```

```text
User: "update this config for OpenRouter's current web search support"
intent=hybrid, research_depth=gather or shallow
```

```text
User: "compare Tavily, Serper, and OpenRouter-native search for this agent"
intent=research, research_depth=deep
```

```text
User: "fix the CLI parser bug"
intent=coding, research_depth=none
```

```text
User: "what can you do?"
intent=meta, research_depth=none
```
