Evaluate convergence for the current workflow scope.

1. Use the configured `reviewer_roles` and `dual_models` from `.cursor/workflow.yaml` unless you have a specific reason to override them with explicit `--expect` flags.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow converge status --target . --profile quick`
4. For an active issue, do not treat the scope as ready for a PR until the configured `required_phase_rounds` for `planning`, `verification`, and `implementation` have all been satisfied.
5. Add `--skip-race` or `--skip-lint` only when the selected verification profile or environment requires it.
6. Add explicit `--expect role@model` flags only when intentionally overriding the configured reviewer matrix for this one decision.
7. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
8. Summarize the verification result, missing reviewers, incomplete phase rounds, and the final decision.
