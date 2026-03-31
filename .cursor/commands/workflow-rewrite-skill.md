Refresh the self-improving workflow skill from the current lesson ledger.

1. Use this when the lesson ledger has changed and you want to regenerate active guardrails without recording a new lesson entry.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow lesson rewrite-skill --target . --max-guardrails 8`
4. Adjust `--max-guardrails` only when you intentionally want to keep fewer or more active guardrails than the default.
5. If the workspace is already in git, this command checkpoints the rewritten skill files by default. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
6. Summarize the snapshot path, the number of active guardrails, and any notable guardrail changes.
