# TS-64: Go

<!--
Compact version of TS-64 for AI agents.

Apply when writing, testing, reviewing, or maintaining Go code. Consult the
full standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

Do not assume goroutine lifetime, race detector support, or dependency safety.
Flag unclear ownership and compatibility requirements for clarification.

Source: https://kieranpotts.com/standards/064
-->

Go conventions promote readable code and safe concurrency. Effective Go
provides background on the core language and predates modules and generics.

## Tooling

Use `go`, `gopls`, `goimports`, `golangci-lint`, and `govulncheck`
(RECOMMENDED). Lint and vulnerability checks MUST gate CI. Teams SHOULD commit
lint configuration. Vulnerability analysis may overreport indirect calls and
miss reflection.

## Code formatting

Code MUST be formatted with `gofmt` or compatible tooling before merge. CI MUST
reject unformatted code. Editors SHOULD format on save. Imports MUST form
groups separated by blank lines with standard packages first, preferably
followed by third-party then local packages. Consider `goimports -local`.

## Naming

Exported names MUST use PascalCase and unexported names camelCase. Use
underscores only in filenames and test or example function names. Keep each
initialism uniformly cased, as in `ServeHTTP` and `urlPony`. Packages MUST have
short, lowercase single-word names. Avoid vague names and repetition such as
`http.HTTPClient`.

Prefer `Owner()` and `SetOwner()`, single-method interfaces like `Reader`,
interface parameters, and concrete returns. Define small interfaces in the
consuming package when a real need arises.

## Error handling

Code MUST check errors. Discard with `_` only with a reason in a comment. Code
MUST return unhandled errors wrapped with contextual `fmt.Errorf` and `%w`.
Inspect via `errors.Is` or `errors.As`. Prefer handling or returning once to
avoid duplicate logs. Offer sentinel errors or custom types when callers need
distinctions.

Error strings SHOULD begin lowercase except proper nouns and acronyms and omit
terminal punctuation. Log messages are separate. Never panic for errors except
unavoidable startup failure. Libraries MUST NOT panic across public APIs.

## Concurrency

Concurrent code MUST be race-safe and other code SHOULD be. Teams MUST always
run `go test -race` and provision CI accordingly. Check platform, cgo, and
compiler support and allow for 5–10× memory and 2–20× runtime.

Each goroutine MUST have a known exit. The code that starts a goroutine owns
its shutdown. Coordinate via contexts, done channels, or wait groups. Use
channels to clarify ownership or mutexes where simpler. Never copy values
containing a mutex.

Applications SHOULD create a root context in `main` or at request entry.
Functions accepting contexts MUST take `ctx` first. Contexts MUST NOT be stored
in structs except in narrow compatibility cases. Remote operations MUST use
timeouts or deadlines. Always invoke returned cancel functions, usually with
`defer`. Context keys MUST use unexported custom key types. Keep values
request-scoped and never hide dependencies or optional parameters there.

## Testing

Place `_test.go` beside code. Prefer table-driven named `t.Run` cases,
`t.Helper()`, independent tests, and `t.Parallel()` where safe. Use small
handwritten fakes implementing consumer interfaces. Failures SHOULD show
function, input, actual, then expected. Teams SHOULD fuzz parsers and decoders
of untrusted input with `go test -fuzz`.

## Modules and dependencies

Teams MUST commit `go.mod` and `go.sum`. They SHOULD run `go mod tidy` first.
Keep private code in `internal/`. Pass dependencies explicitly, avoid mutable
package state, and weigh new dependencies against the standard library or small
duplication.

## Maintenance

Applications MUST use a supported Go release, preferably the latest of the two
supported major releases. Teams SHOULD automate dependency updates. Teams MUST
run `govulncheck` both in CI and on a schedule to catch new advisories between
changes.
