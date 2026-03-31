Queue the next GitHub issue for the current workspace roadmap.

1. Confirm the issue maps to an OpenSpec proposal or task and decide the issue title and body.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow plan issue-create --target . --title "<title>" --body "<body>"`
4. Add `--milestone "<milestone>"` to target a specific milestone, or `--activate` to make the new issue active immediately.
5. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
6. Summarize the issue number, milestone assignment, and whether it became the active issue.
