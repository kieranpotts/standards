# TS-64: Go

<!-- 📝 DRAFT -->

<!--
Compact version of TS-64 for AI agents.

Apply when writing, testing, reviewing, or maintaining Go code. You SHOULD
consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT assume goroutine lifetime, race detector support, or dependency
safety. You SHOULD flag unclear ownership and compatibility requirements for
clarification.

Source: https://kieranpotts.com/standards/064
-->

Go conventions promote readable code and safe concurrency.

Effective Go provides background on the core language, but predates modules and
generics.

## Tooling

Teams SHOULD use `go`, `gopls`, `goimports`, `golangci-lint`, and
`govulncheck`.

Lint and vulnerability checks MUST gate CI.

Teams SHOULD commit their lint configuration.

Vulnerability analysis may overreport indirect calls, and may miss reflection.

## Code formatting

Code MUST be formatted with `gofmt` or compatible tooling before merge.

CI MUST reject unformatted code.

Editors SHOULD format on save.

Imports MUST form groups separated by blank lines, with standard packages
first, preferably followed by third-party and then local packages.

Teams MAY consider `goimports -local`.

## Naming

Exported names MUST use PascalCase, and unexported names camelCase.

Underscores SHOULD be used only in filenames, and in test or example function
names.

Each initialism SHOULD be uniformly cased, as in `ServeHTTP` and `urlPony`.

Packages MUST have short, lowercase, single-word names.

Names SHOULD NOT be vague, or repeat their package, as in `http.HTTPClient`.

`Owner()` and `SetOwner()` are RECOMMENDED for accessors.

Single-method interfaces, like `Reader`, are RECOMMENDED.

Functions SHOULD accept interface parameters and return concrete types.

Small interfaces SHOULD be defined in the consuming package, when a real need
arises.

## Error handling

Code MUST check errors.

An error MAY be discarded with `_` only with a reason given in a comment.

Code MUST return unhandled errors wrapped with context, using `fmt.Errorf` and
`%w`.

Callers SHOULD inspect errors via `errors.Is` or `errors.As`.

Code SHOULD handle or return an error once, to avoid duplicate logs.

Code SHOULD offer sentinel errors or custom types when callers need to
distinguish errors.

Error strings SHOULD begin lowercase, except for proper nouns and acronyms.

Error strings SHOULD omit terminal punctuation.

Log messages are separate from error strings.

Code MUST NOT panic for errors, except for unavoidable startup failure.

Libraries MUST NOT panic across public APIs.

## Concurrency

Concurrent code MUST be race-safe.

Other code SHOULD be.

Teams MUST always run `go test -race`, and provision CI accordingly.

Teams SHOULD check platform, cgo, and compiler support, and allow for 5–10×
memory and 2–20× runtime.

Each goroutine MUST have a known exit.

The code that starts a goroutine owns its shutdown.

Goroutines SHOULD be coordinated via contexts, done channels, or wait groups.

Channels SHOULD be used to clarify ownership, and mutexes where simpler.

Code MUST NOT copy values that contain a mutex.

Applications SHOULD create a root context in `main` or at request entry.

Functions that accept contexts MUST take `ctx` as the first parameter.

Contexts MUST NOT be stored in structs, except in narrow compatibility cases.

Remote operations MUST use timeouts or deadlines.

Code MUST always invoke returned cancel functions, usually with `defer`.

Context keys MUST use unexported custom key types.

Context values SHOULD be request-scoped.

Context values MUST NOT hide dependencies or optional parameters.

## Testing

`_test.go` files SHOULD be placed beside the code.

Table-driven tests with named `t.Run` cases, `t.Helper()`, independent tests.

`t.Parallel()` where safe are RECOMMENDED.

Tests SHOULD use small, handwritten fakes that implement consumer interfaces.

Failures SHOULD show the function, input, actual result, and then expected
result.

Teams SHOULD fuzz parsers and decoders of untrusted input with
`go test -fuzz`.

## Modules and dependencies

Teams MUST commit `go.mod` and `go.sum`.

Teams SHOULD run `go mod tidy` first.

Private code SHOULD be kept in `internal/`.

Dependencies SHOULD be passed explicitly, and mutable package state avoided.

Teams SHOULD weigh new dependencies against the standard library, or small
duplication.

## Maintenance

Applications MUST use a supported Go release, preferably the latest of the two
supported major releases.

Teams SHOULD automate dependency updates.

Teams MUST run `govulncheck` both in CI and on a schedule, to catch new
advisories between changes.
