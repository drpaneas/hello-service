Run the configured reviewer matrix for the current workflow scope.

1. Use the configured `reviewer_roles` and `dual_models` from `.cursor/workflow.yaml` unless you have a specific reason to override reviewer roles with repeated `--role` flags.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow converge review-run --target . --cursor-agent --round-kind planning`
4. If `--round-number` is omitted, the CLI automatically records the next round number for that `--round-kind` within the current workflow scope, so repeated runs become `planning #1`, `planning #2`, `planning #3`, and so on.
5. When you are using issue-scoped phase rounds such as `planning`, `verification`, or `implementation`, keep running them until the configured `required_phase_rounds` are satisfied.
6. This reads `.cursor/agents/<role>.md` for each configured reviewer role, creates a Cursor chat the first time each role/model pair runs in the current workflow scope, and then reuses that stored chat on later review rounds with `cursor agent --resume <chat-id> --print --output-format text --mode ask --workspace . --model <model>`. Make sure Cursor Agent is installed and authenticated, or provide `CURSOR_API_KEY`.
7. If you intentionally want a non-Cursor reviewer wrapper instead, use `--command` plus repeated `--arg` values. That custom reviewer must print JSON to stdout with the shape `{"verdict":"nothing-to-improve","summary":"..."}` or `{"verdict":"improve","summary":"..."}`.
8. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
9. Summarize the stored round kind/number, which reviewer/model pairs were recorded successfully, and which pairs failed.
