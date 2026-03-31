Create or activate a GitHub milestone for the current workspace roadmap.

1. Confirm the relevant OpenSpec inputs exist and decide the milestone title and description.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow plan milestone-create --target . --title "<title>" --description "<description>"`
4. If this should not become the active milestone, add `--activate=false`.
5. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
6. Summarize the milestone number, whether it is active, and the next issue to queue.
