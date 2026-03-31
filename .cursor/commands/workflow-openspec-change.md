Create a new OpenSpec change proposal for the current workspace.

1. Decide the change slug and the capability slug it affects.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow openspec change-init --target . --change "<change>" --capability "<capability>" --title "<title>" --summary "<summary>"`
4. If the workspace is already in git, this authoring step checkpoints the new files by default. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
5. Fill in `proposal.md`, `design.md`, `tasks.md`, and the spec delta before implementation planning starts.
