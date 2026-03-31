Record one reviewer verdict for the current workflow scope.

1. Decide the reviewer role, model, verdict, and a short rationale.
2. Prefer the installed `cursor-go-workflow` binary if available.
3. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow converge record --target . --role "<role>" --model "<model>" --verdict "nothing-to-improve|improve" --summary "<summary>"`
4. Record one reviewer/model pair at a time, then repeat until every expected reviewer has answered.
5. By default this updates workflow state and checkpoints it. If that is not appropriate, add `--checkpoint-commit=false` and optionally `--checkpoint-push=false`.
6. Summarize the recorded reviewer and the current convergence scope.
