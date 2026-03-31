Check the workflow health for this workspace.

1. Prefer the installed `cursor-go-workflow` binary if available.
2. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow health --target .`
3. Review the checkpoint policy, command surface, git/GitHub status, and whether the active workflow scope has a recorded, stale, or missing convergence evaluation.
4. If the command fails, summarize the drift clearly and list the missing prompt files.
