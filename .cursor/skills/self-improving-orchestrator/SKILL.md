---
name: self-improving-orchestrator
description: Records workflow mistakes, delegated-worker regressions, plan corrections, and verification failures, then rewrites its own SKILL.md and guardrails in a controlled way. Use when the lead changes the plan because of an error, accepts risky external output, hits failed CI or review, or fixes a regression caused by earlier decisions.
---

# Self-Improving Orchestrator

This skill is project-scoped and may rewrite its own `SKILL.md`.

## Load These Inputs

- Read `references/persistent-guardrails.md` before major planning or review work.
- Read `references/lesson-schema.md` before writing a lesson entry.
- Preserve `.cursor/workflow/self-improving-skill-contract.md` during every rewrite.

## Record Lessons

Record a lesson when:
- a plan changes because of a mistake or bad assumption
- delegated output later proves harmful, incomplete, or misleading
- tests, CI, lint, or review expose a missing guardrail
- a regression is fixed after the fact

Each lesson should capture:
- what failed
- why it failed
- what fixed it
- what guardrail should prevent recurrence

Append lessons to `.cursor/workflow/lessons.jsonl`.

## Rewrite Policy

Only the central lead session may rewrite this skill.

When a lesson is important enough to change future behavior:
1. Snapshot the current `SKILL.md`.
2. Rewrite `SKILL.md` to improve guidance.
3. Keep the required frontmatter, trigger description, and core workflow sections.
4. Re-read `.cursor/workflow/self-improving-skill-contract.md` and verify the rewrite still satisfies it.
5. If the rewrite is malformed, vague, or weaker than before, roll back immediately.

## Rewrite Heuristics

- Prefer clearer constraints over longer prose.
- Add new guardrails only when they prevent a repeated or expensive mistake.
- Remove stale or low-value guidance during rewrites.
- Keep the skill concise enough to stay useful in context.
- Never let another worker directly replace the canonical skill text.

## Output Discipline

When reporting a lesson or rewrite:
- state the triggering problem
- summarize the new guardrail
- note whether `SKILL.md` changed or only the lesson ledger changed
