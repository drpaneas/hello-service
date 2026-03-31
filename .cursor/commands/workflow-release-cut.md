Cut and push the next milestone release for the current workspace.

1. Confirm there is no active issue, no pending issues, and the active milestone is ready for release.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow release cut --target . --tag "v<version>"`
4. Before cutting the tag, make sure `converge status` has already passed for the current active milestone. The CLI now refuses to release when verification is stale, the configured reviewer matrix has not cleared the milestone scope, or a previously recorded convergence evaluation was invalidated by later workflow changes.
5. Add `--message "<message>"` to override the annotated tag message or `--close-milestone=false` if GitHub milestone closure should happen later.
6. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
7. Summarize the release tag, milestone, and any follow-up release actions.
