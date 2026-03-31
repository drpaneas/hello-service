Run a named workflow review phase for the current scope.

1. Choose one of the supported phases: `planning`, `verification`, `implementation`, or `arbitration`.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow converge phase-run --target . --phase planning --cursor-agent`
4. This is a thin wrapper over `converge review-run`: it records the selected phase as the stored review-round kind, defaults the run name to `<phase>-review`, and auto-increments the round number within that phase unless you provide `--round-number`.
5. For active issues, repeat `planning`, `verification`, and `implementation` enough times to satisfy the configured `required_phase_rounds` in `.cursor/workflow.yaml`.
6. If you intentionally want a non-Cursor reviewer wrapper instead, add `--command` plus repeated `--arg` values just like `converge review-run`.
7. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
8. Summarize the stored phase round, which reviewer/model pairs were recorded successfully, and which pairs failed.
