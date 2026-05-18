# harness-skills

Shared Codex/Ductor skills for structured research workflows.

## Skills

- `codex-research-pipeline`: structured research workflow with routing, planning, source gathering, synthesis, and verification.

## Layout

```text
skills/
  codex-research-pipeline/
    SKILL.md
    references/
    scripts/
    agents/
.codex-plugin/
  plugin.json
```

## Local Use

Place or symlink these folders into a skills directory that your agent loads, for example:

```text
~/.ductor/workspace/skills/
~/.codex/skills/
```

The plugin manifest points Codex at `./skills/` for bundled skill discovery.
