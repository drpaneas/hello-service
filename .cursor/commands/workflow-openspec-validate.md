Validate that the current workspace has enough OpenSpec input to begin planning.

1. Prefer the installed `cursor-go-workflow` binary if available.
2. Otherwise run:
   `go run github.com/drpaneas/hello-service/cmd/cursor-go-workflow openspec validate --target .`
3. If validation fails, create or complete the missing capability specs or change proposals before attempting roadmap planning.
