---
title: "Go conventions"
type: guideline
description: "Structure, test, and build personal Go applications with a small standard toolchain."
status: active
---

# Go conventions

## Layout and modules

- `cmd/<name>/main.go` is the entry point and contains wiring, not domain logic.
- `internal/<package>/` contains implementation that other modules must not import.
- Keep tests beside the implementation as `*_test.go`.
- Commit `go.mod` and any generated `go.sum`. Do not invent an empty checksum file.
- Anchor binary ignores to the repository root: `/<name>`, not `<name>`. The latter
  can accidentally ignore `cmd/<name>/` while library-only builds still pass.

The Go compiler enforces the `internal/` import boundary. Keep the Go version,
any `toolchain` directive, local tooling, and CI compatible. Resolve an actual
supported stable release when bootstrapping; do not copy a stale version from
this documentation.

## Command-line interfaces

Use the standard library for a single operation, an environment-driven action
helper or a flat set of operations with straightforward arguments. Use
[`flag.FlagSet`](https://pkg.go.dev/flag#FlagSet) if the tool needs flags. For
example, a release action can invoke `package`, `publish` and `cleanup` with
inputs supplied by the workflow.

Choose [Cobra](https://cobra.dev/docs/) when a human-facing command tree benefits
from generated help, shell completion or flags shared across subcommands. Base
the choice on the interface people use. A small public CLI can keep the standard
library when its help and argument parsing stay simple.

Keep argument parsing and command wiring in the entry point. Put the work in
packages that can be tested independently. Preserve existing commands, flags
and exit codes when changing the parser, and follow the
[terminal output standard](terminal-output.md) for user-facing output.

## Readability

Apply the [shared readability guidance](coding.md#readability) using Go idioms.
Keep domain logic in focused functions and prefer direct control flow with early
error returns. Keep related concerns together in the repository's package layout.
Introduce packages for clear namespaces or independent domains. Start with concrete
types and introduce new interfaces at the consumer when it needs interchangeable
implementations.

Use domain-specific names when a reader needs them to understand a value.
Conventional short names such as `i`, `err`, `ctx` and method receivers remain
appropriate in clear local scopes. Give names more context as their scope grows.
A name such as `data` or `item` needs a more specific name when its role is unclear.

Treat `gocognit`, `nestif` and `funlen` as optional review signals. Start with
report-only checks, calibrate them against the repository's code and review the
findings before adopting a gate. Go has no fixed function length limit. A longer
linear function can be easier to read than deeply nested code or a chain of tiny
helpers. See the [Go code review guidance](https://go.dev/wiki/CodeReviewComments)
and [spf13's Go skill](https://github.com/spf13/go-skills).

## Tests

Use table-driven cases and `t.Run` where several inputs exercise the same behavior. Put a package's
expensive shared setup, such as migrating a schema or starting a server, in `TestMain` or behind a
`sync.Once` fixture, so it runs once per package as [test strategy](test-strategy.md#shared-setup-runs-once)
requires. A test function creates only its own rows or resources. Run evidence with `-count=1`, as
[testing](testing.md#read-the-evidence) requires.

## Standard toolchain

Use `go build`, `go test ./...`, `go vet ./...`, and `gofmt`. Use `goimports`
where import organization needs it. The lint configuration uses `golangci-lint`
v2 with `version: "2"`; validate it with `golangci-lint config verify` and run it
with `golangci-lint run`. Keep formatter settings under `formatters` and linter
settings under `linters.settings`, not obsolete v1 keys.

Prefer the standard library. Use `net/http`, `http.ServeMux`, and
`net/http/httptest` when suitable. Add a dependency for a concrete need, not a
default architecture. Put test, vet, and lint gates before publication in CI.

Run `govulncheck ./...` from each affected Go module for known vulnerabilities
in callable code. Use the build tags and platform of the artifact when they
change which code is compiled. Pin the scanner through the repository's
[tool update policy](delivery.md#pinning-and-updates) and run it through the
existing local or hosted checks for that repository.

## Runtime contracts

Use `log/slog` with structured JSON logs in production. Pass context through
operations that can block, cancel, or time out. Use bounded HTTP client/server
timeouts and graceful shutdown for long-running services. Treat timestamps
crossing a service boundary as UTC.

Configuration comes from environment variables or a thin typed loader. Validate
required values at startup and keep secrets out of error messages and logs.
Wrap errors with useful context while preserving the cause; do not log and
return the same error at every layer. Write the context as a gerund phrase with no prefix:
`fmt.Errorf("getting object %q: %w", key, err)`. Wrapping concatenates, so a `failed to` prefix at
every level produces `failed to read log: failed to get object: ...`. Change existing messages on lines
you touch rather than in a sweep.

## Binaries and containers

Build a static Linux service with `CGO_ENABLED=0` when its dependencies support
that model. Select `GOARCH` for the target platform rather than hardcoding one
architecture for all images. Use `-trimpath`; only inject version fields that
actually exist in the application.

A static Go service uses the required digest-pinned distroless static Debian
`nonroot` runtime, such as `gcr.io/distroless/static-debian13:nonroot`, running
as its non-root user. A CGO dependency needs a compatible runtime and an explicit
reason for the exception, not a broken static-image assumption. See
[containers](containers.md).

For a new application, start with the public
[Go template](https://github.com/michielvha/template-go-app) and follow the
[bootstrap guide](../guides/bootstrap-go-project.md). A template is a starting
point; its current choices do not override these conventions.
