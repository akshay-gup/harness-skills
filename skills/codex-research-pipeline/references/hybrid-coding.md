# Hybrid Coding Mode

Purpose: combine external research with local code changes.

This mode keeps Codex as the coding agent while applying AIQ-like research structure only to the external facts that affect implementation.

## Use When

- The user asks to update code/config based on current third-party docs.
- A dependency, API, model provider, or platform behavior may have changed.
- The task mixes repo inspection and external research.

## Workflow

```text
1. Inspect local code first.
   - identify files, current assumptions, config surface

2. Route research depth.
   - gather: one doc fact
   - shallow: small set of docs
   - deep: design tradeoff or broad migration

3. Research external facts.
   - prefer official docs
   - record dates/versions if available

4. Decide implementation.
   - map external findings to local files
   - avoid unrelated refactors

5. Edit.
   - make narrow code/config/doc changes

6. Verify.
   - run relevant tests/checks
   - report if validation could not run
```

## State

Use:

```text
user goal:
local files inspected:
external facts researched:
implementation decision:
files changed:
verification:
residual risk:
```

## Guardrails

- Do not research before inspecting local code unless the user asks for pure research first.
- Do not overfit implementation to a source if local architecture clearly constrains it.
- Do not preserve external-tool architecture if the user explicitly wants provider-native capability.
- If docs are unclear, make the smallest reversible change and note uncertainty.

## Output

```text
Research finding
Code changes
Verification
Residual risk
```
