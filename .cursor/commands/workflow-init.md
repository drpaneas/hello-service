Bootstrap the current workspace with the Go workflow toolkit.

1. Detect whether this workspace is greenfield or brownfield.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow init --target .`
4. If GitHub should be configured from the start, add either:
   - `--github-remote-url https://github.com/<owner>/<repo>.git`
   - or `--github-create --github-visibility private|public|internal`
5. By default `init` creates a bootstrap checkpoint commit and pushes it when a GitHub remote exists. If that is not appropriate, add `--bootstrap-commit=false` and optionally `--bootstrap-push=false`.
6. Summarize what was created, what was skipped, and any follow-up decisions.
