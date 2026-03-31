Record a workflow lesson before continuing.

Use this when:
- the plan changed because of a mistake
- delegated worker output caused a regression or rework
- tests, lint, CI, or review exposed a missed guardrail

Run:

```bash
cursor-go-workflow lesson record --target . --source "<source>" --kind "<kind>" --problem "<problem>" --root-cause "<root cause>" --fix "<fix>" --guardrail "<guardrail>" --evidence "<evidence>"
```

If the workspace is already in git, this command checkpoints the lesson update by default. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.

This appends the structured lesson to `.cursor/workflow/lessons.jsonl`, snapshots the current skill, refreshes `references/persistent-guardrails.md`, and rewrites `.cursor/skills/self-improving-orchestrator/SKILL.md` before continuing.
