Run local verification for the current workspace.

1. Decide whether the quick or full verification profile fits the current change set.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow verify --target . --profile quick`
4. Use `--profile full` for race tests and linting, and add `--skip-race` or `--skip-lint` only when the environment requires it.
5. Summarize which checks ran, which were skipped, and whether verification passed.
