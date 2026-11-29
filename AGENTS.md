# Agent Instructions

<Overview>
`align` is a Go CLI for running Git operations across sibling repositories from
a shared parent directory. It helps developers manage a collection of local
repositories with one command.
</Overview>

<TechStack>
- Go 1.26, as declared in `go.mod` and selected by CI.
- `cobra` and `viper` provide the CLI and configuration integration.
- `go-git` supplies SSH authentication; Git operations run through the Git CLI.
- `go-github`, `oauth2`, and `x/time/rate` support GitHub API access.
- `scribe` and `uiprogress` provide structured output and progress indicators.
- `gopkg.in/yaml.v2` parses configuration; `testify` supports tests.
- GitHub Actions runs CI; `golangci-lint` checks Go code; GoReleaser builds releases.
</TechStack>

<BuildValidate>
```sh
go fmt ./...
```

```sh
go vet ./...
```

```sh
go build ./...
```

```sh
go test ./...
```

```sh
golangci-lint run
```
</BuildValidate>

<RepositoryLayout>
| Directory | Purpose |
| --- | --- |
| `cmd/` | Cobra commands and command-specific packages. |
| `client/` | GitHub integration and per-repository Git operations. |
| `client/fanout/` | Bounded worker pool for concurrent Git jobs. |
| `config/` | Read and write `~/.align/config`. |
| `skills/align/` | Source agent guidance exported by the CLI. |
</RepositoryLayout>

<ArchitectureNotes>
- Git operations, including clone, shell out to `git`; `go-git` is used only for SSH authentication.
- Standard operations build jobs for `client/fanout`; it bounds concurrent processes, gathers output, and joins repository failures after other jobs finish. Cancellation stops queued work and cancels active Git processes.
- Non-verbose output uses a progress bar; verbose output prints structured per-repository results. Use verbose mode for scripts.
- `client/context/` carries invocation-scoped settings such as verbosity, exclusions, and concurrency.
</ArchitectureNotes>

<KeyConventions>
- Route new concurrent Git operations through `client/fanout`; keep operations with custom sequential output handling sequential.
- Register Cobra commands and flags in `init()`; keep operational logic out of package initialization.
- Wrap errors with lowercase context using `fmt.Errorf("method: operation: %w", err)`; omit the method segment in top-level functions.
- Propagate cancellation through `context.Context`; do not start unmanaged goroutines.
- Prefer explicit data over callbacks and guard clauses over nested control flow.
- Handle errors explicitly; do not silently discard them with `_`.
- Never edit `vendor/` directly; regenerate it with `go mod vendor`.
</KeyConventions>

<UpdateProtocol>
When changes or conversations reveal durable repository-wide facts or conventions, propose the exact addition, update, or removal and classify it as a hard rule or guideline. Wait for explicit approval before editing this file, and remove stale guidance only within the approved scope.
</UpdateProtocol>
