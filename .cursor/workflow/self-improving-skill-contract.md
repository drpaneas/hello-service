# Self-Improving Skill Contract

The self-improving skill may rewrite its own `SKILL.md`, but every rewrite must preserve these invariants:

1. The skill remains project-scoped.
2. Only the central lead session may apply the canonical rewrite.
3. The skill must continue to record lessons before rewriting.
4. The skill must keep explicit rewrite validation and rollback behavior.
5. The description must keep the trigger scenarios that cause the skill to load.
6. The skill must stay concise and actionable.
7. Another worker may propose text, but may not directly replace the canonical skill.
