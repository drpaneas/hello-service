Inspect the current workflow state for this workspace.

1. Prefer the installed `cursor-go-workflow` binary if available.
2. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow resume --target .`
3. Review the current mode, checkpoint policy, command surface, git/GitHub status, active milestone, active issue, merge wait state, last release, and any stored convergence decision for the active workflow scope.
4. The convergence section reflects the last evaluated result recorded by `converge status`. If it says the evaluation is not recorded yet, or stale because later workflow inputs invalidated it, run `converge status` before treating the scope as ready.
5. If the resume output reports convergence blockers, use that to explain why a PR or release is still blocked without rerunning `converge status`.
6. Use the reported `next suggested command` when it is present to identify the most likely next workflow step.
7. Summarize the current workflow position and the most likely next command. If prompt-surface drift needs checking, run `workflow-health`.
