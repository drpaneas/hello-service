Create a new OpenSpec capability spec for the current workspace.

1. Decide the capability slug, for example `auth-login` or `checkout-payment`.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow openspec capability-init --target . --capability "<capability>" --title "<title>" --summary "<summary>"`
4. If the workspace is already in git, this authoring step checkpoints the new files by default. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
5. Summarize which files were created and what still needs to be filled in before planning.
