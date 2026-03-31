Execute a worker command once per configured workflow model.

1. Prefer the installed `cursor-go-workflow` binary if available.
2. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow worker run --target . --name planning-round-1 --role package-scout --command /bin/echo --arg 'model={{model}}' --arg 'target={{target}}'`
3. Replace `/bin/echo` and the arguments with the real worker executable you want to run. Use `{{model}}` and `{{target}}` placeholders anywhere in `--command` or `--arg` values.
4. Review the per-model exit codes and output snippets recorded in workflow state before moving to the next workflow step.
