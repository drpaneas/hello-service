Open the workflow-managed pull request for the active issue.

1. Make sure the active issue work is ready on the feature branch you want to open.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow implement pr-create --target . --title "<title>" --head "<branch>" --body "<body>"`
4. Before opening the PR, make sure `converge status` has already passed for the current active issue. The CLI now refuses to open a workflow-managed PR when verification is stale, reviewers are missing, reviewers still want changes, the configured phase rounds are incomplete, or a previously recorded convergence evaluation was invalidated by later workflow changes.
5. Add `--issue "<number>"` if the issue number is not already active in workflow state.
6. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
7. Summarize the PR URL, branch, and that the workflow is now waiting for user merge.
