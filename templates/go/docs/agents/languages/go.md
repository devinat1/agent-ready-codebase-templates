# Go Agent Guidance

Use this guidance for Go modules and services.

## Defaults

- Treat `go.mod` as the module boundary.
- Keep package APIs small and explicit.
- Prefer standard library features before adding dependencies.
- Preserve existing layout conventions such as `cmd/`, `internal/`, and package
  boundaries.
- Do not move code across package boundaries unless the request requires it.

## Go Style

- Return errors with context using `fmt.Errorf("...: %w", err)`.
- Keep interfaces at the consumer boundary when the codebase follows that
  pattern.
- Use table-driven tests when adding meaningful test coverage.
- Avoid package-level mutable state unless the surrounding package already uses
  it intentionally.
- Keep goroutines, channels, and background work owned by explicit lifecycle
  boundaries.

## Verification

Run the narrowest relevant checks first:

```bash
go test ./...
go vet ./...
gofmt -w <changed-go-files>
```

If a repository has `make test`, `make lint`, or custom scripts, prefer those
when they are the established local path.
