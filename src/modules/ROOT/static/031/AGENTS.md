# TS-31: Unix Shells and POSIX Standards

<!--
Compact version of TS-31 for AI agents.

Apply when writing, reviewing, or distributing Unix shell scripts and
libraries. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent interpreter features, installed commands, or privileges. Flag
unclear portability and execution requirements for clarification.

Source: https://kieranpotts.com/standards/031
-->

Shell scripts automate command-line work. Select the target shell deliberately.
See TS-32 for Bash extensions.

## Use cases

Reserve shell for small utilities and simple wrappers that call other programs.
Consider a structured language for intricate control flow, substantial data
manipulation, performance, or data integrity.

## Portability

Bash is a reasonable default. Prefer POSIX features for unknown environments.
Running under Bash in POSIX mode or even a minimal shell cannot establish
compliance.

Prefer `#!/bin/sh` for POSIX. Use `#!/usr/bin/env sh` on legacy systems or
for deliberate interpreter choice via PATH. Record departures. Never use
`#!/bin/env sh`. Scripts declaring sh MUST avoid shell extensions including
local variables and MUST undergo compliance linting, preferably ShellCheck.

Prefer built-ins where practical and document external dependencies. Set
options in the script so explicit interpreter invocation preserves them.
Consider `set -eu` for failure and unset-variable detection, accounting for
conditional and pipeline exceptions. Tracing with `set -x` is allowed
temporarily for debugging and forbidden in production.

## Execution and permissions

Directly run files MUST be executable. Sourced-only libraries SHOULD NOT be.
Never set SUID or SGID. Never pipe remote scripts into shells. Verify HTTPS,
resolve certificate errors without bypasses, download completely, inspect, and
then execute.

## General code style

Respect legacy conventions. Order shebang and options, file comments,
variables, grouped functions, and main program. Prefer shebangs even for
libraries. For nontrivial scripts define `main()` first and finish with
`main "$@"`.

Use two spaces except tabs in tab-stripping here-documents. Separate logical
blocks with blank lines. Aim below 80 characters unless wrapping hurts
readability. Break before expressions. Continuations MUST be indented,
preferably four spaces.

Use descriptive lowercase hyphenated file names. Executables MAY omit .sh. Keep
it for libraries. Use lowercase underscore-separated variable and function
names, including constants, and capitals for exported environment variables.
Namespace public package functions. TS-31 suggests `package::function`, which
conflicts with strict POSIX function naming.

## Variables

Declare variables readonly unless mutation is required, preferably immediately
after assignment. Prefer braced references except special and positional
parameters. Double-quote assignments and expansions by default. Use single
quotes only to suppress substitution. Where unquoted expansion is necessary,
document why alongside it (REQUIRED).

Validate inputs, provide appropriate defaults, and forward arguments with
`"$@"`. Reject unexpected arguments. Use case for a single option, a while loop
with case for several, and consider getopts for complex parsing. Prefer
dollar-parenthesis command substitution.

## Functions

Write `name() {` without spaces inside or before parentheses, omitting the
function keyword. Close on an aligned separate line. Prefer descriptive
arguments over globals. Use local variables only in supporting shells. Separate
commands from queries. Return integer status and capture data from stdout via
command substitution, remembering subshell changes do not persist.

## Aliases

Avoid aliases in scripts. Prefer functions.

## Control flow

Keep then and do on opening lines. Align terminators on separate lines. Indent
bodies two spaces and minimize nesting. Indent case patterns and their commands
separately. Omit opening pattern parentheses and avoid fallthrough. Use
parentheses for isolation and braces for current-shell changes.

## Exit codes

Executables MUST return status in 0–255. Use zero for success, one for general
failure, and distinct codes for handled errors. Document all errors (REQUIRED).
Check risky commands before proceeding and guard destructive operations.

## Output

Reserve stdout for results. Progress, warnings, and diagnostics MUST use
stderr. Prefer a shared error helper that identifies the script or function.

## Comments

Comment generously. Summarize purpose, usage, dependencies, and applicable
license and support information. For long scripts prefer 80-column equals-sign
section banners and hyphen subsections. Document every function's purpose,
globals, arguments, streams, and statuses. Descriptions MUST disclose
surprising side effects such as directory changes, file writes, and process
exit. TODOs may identify an owner and issue.

## Miscellaneous shell built-ins

Use printf for formatted output. Avoid echo with escape interpretation and
never use eval. Prompt before interactive read. Do not depend on prompts for
automation. Avoid Bash-specific read flags in portable code. Restore terminal
echo in an EXIT trap when suppressing input display.

## Unix utilities

Prevent filenames beginning with hyphens from becoming rm options by
terminating options with `--` or prefixing globs with `./`. Ordinary wildcards
omit hidden files.
