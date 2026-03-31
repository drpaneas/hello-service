Resume the workflow after the user merged the active pull request.

1. Confirm the active workflow-managed PR was merged.
2. Update local workflow state to unlock the next issue.
3. By default this verification also creates and pushes a workflow-state checkpoint commit. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
4. Re-read the self-improving skill and active guardrails.
5. Continue with the next queued issue only after merge verification succeeds.
