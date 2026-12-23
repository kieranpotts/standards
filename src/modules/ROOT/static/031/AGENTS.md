# TS-31: Unix Shells and POSIX Standards

<!-- 📝 DRAFT -->

<!--
Compact version of TS-31 for AI agents.

Apply when writing, reviewing, or distributing Unix shell scripts and libraries.
You SHOULD consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

You MUST NOT invent interpreter features, installed commands, or privileges. You
SHOULD flag unclear portability and execution requirements for clarification.

Source: https://kieranpotts.com/standards/031
-->

Shell scripts automate command-line work.

Authors SHOULD select the target shell deliberately.

TS-32 (Bash) covers Bash extensions.

## Use cases

Shell SHOULD be reserved for small utilities and simple wrappers that call
other programs.

A structured language MAY be considered for intricate control flow,
substantial data manipulation, performance, or data integrity.

## Portability

Bash is a reasonable default.

POSIX features are RECOMMENDED for unknown environments.

Running under Bash in POSIX mode, or even a minimal shell, cannot establish
compliance with POSIX.

`#!/bin/sh` is RECOMMENDED for POSIX scripts.

`#!/usr/bin/env sh` MAY be used on legacy systems, or for a deliberate
interpreter choice via PATH.

Departures from the recommended shebang SHOULD be recorded.

Scripts MUST NOT use `#!/bin/env sh`.

Scripts that declare `sh` MUST NOT use shell extensions, including local
variables.

Such scripts MUST undergo compliance linting, preferably with ShellCheck.

Built-ins are RECOMMENDED where practical.

External dependencies SHOULD be documented.

Options SHOULD be set in the script, so that explicit interpreter invocation
preserves them.

`set -eu`, for failure and unset-variable detection, MAY be considered,
accounting for conditional and pipeline exceptions.

Tracing with `set -x` MAY be used temporarily for debugging.

Tracing with `set -x` MUST NOT be used in production.

## Execution and permissions

Files that are run directly MUST be executable.

Libraries that are only sourced SHOULD NOT be executable.

Scripts MUST NOT set SUID or SGID.

Remote scripts MUST NOT be piped into shells.

Instead, users SHOULD verify HTTPS, resolve certificate errors without
bypasses, download the script completely, inspect it, and only then execute it.

## General code style

Legacy conventions SHOULD be respected.

A script SHOULD be ordered as: shebang and options, file comments, variables,
grouped functions, and main program.

Shebangs are RECOMMENDED even for libraries.

Nontrivial scripts SHOULD define `main()` first and finish with `main "$@"`.

Scripts SHOULD indent with two spaces, except tabs in tab-stripping
here-documents.

Logical blocks SHOULD be separated with blank lines.

Lines SHOULD stay below 80 characters, unless wrapping hurts readability.

Line breaks SHOULD come before expressions.

Continuations MUST be indented, preferably by four spaces.

File names SHOULD be descriptive, lowercase, and hyphenated.

Executables MAY omit `.sh`.

Libraries SHOULD keep it.

Variable and function names, including constants, SHOULD be lowercase and
underscore-separated.

Exported environment variables SHOULD be capitalized.

Public package functions SHOULD be namespaced.

TS-31 suggests the `package::function` form, which conflicts with strict POSIX
function naming.

## Variables

Variables SHOULD be declared readonly unless mutation is required, preferably
immediately after assignment.

Braced references are RECOMMENDED, except for special and positional
parameters.

Assignments and expansions SHOULD be double-quoted by default.

Single quotes SHOULD be used only to suppress substitution.

Where an unquoted expansion is necessary, the script MUST document why,
alongside it.

Scripts SHOULD validate inputs, provide appropriate defaults, and forward
arguments with `"$@"`.

Scripts SHOULD reject unexpected arguments.

A `case` statement is RECOMMENDED for parsing a single option.

A `while` loop with a `case` statement is RECOMMENDED for parsing several
options.

`getopts` MAY be considered for complex parsing.

`$(...)` command substitution is RECOMMENDED.

## Functions

Functions SHOULD be written as `name() {`, without spaces inside or before the
parentheses, and omitting the `function` keyword.

The closing brace SHOULD be aligned on a separate line.

Descriptive arguments are RECOMMENDED over globals.

Local variables SHOULD be used only in shells that support them.

Commands SHOULD be separated from queries.

Functions SHOULD return an integer status.

Callers SHOULD capture data from stdout via command substitution, remembering
that subshell changes do not persist.

## Aliases

Aliases SHOULD NOT be used in scripts.

Functions are RECOMMENDED instead.

## Control flow

`then` and `do` SHOULD stay on the opening lines.

Terminators SHOULD be aligned on separate lines.

Bodies SHOULD be indented two spaces.

Nesting SHOULD be minimized.

Case patterns and their commands SHOULD be indented separately.

Opening pattern parentheses SHOULD be omitted.

Fallthrough SHOULD be avoided.

Parentheses SHOULD be used for isolation, and braces for current-shell
changes.

## Exit codes

Executables MUST return a status in 0–255.

Zero SHOULD mean success, one a general failure.

Distinct codes SHOULD identify handled errors.

Scripts MUST document all errors.

Scripts SHOULD check risky commands before proceeding, and guard destructive
operations.

## Output

stdout SHOULD be reserved for results.

Progress, warnings.

Diagnostics MUST use stderr.

A shared error helper that identifies the script or function is RECOMMENDED.

## Comments

Scripts SHOULD be commented generously.

A script SHOULD summarize its purpose, usage, dependencies, and applicable
license and support information.

Long scripts SHOULD use 80-column equals-sign section banners and hyphen
subsections.

Every function SHOULD document its purpose, globals, arguments, streams, and
statuses.

Descriptions MUST disclose surprising side effects, such as directory changes,
file writes, and process exit.

TODO comments MAY identify an owner and an issue.

## Miscellaneous shell built-ins

`printf` SHOULD be used for formatted output.

Scripts SHOULD NOT use `echo` with escape interpretation.

Scripts MUST NOT use `eval`.

Scripts SHOULD prompt before an interactive `read`.

Automation SHOULD NOT depend on prompts.

Portable code SHOULD NOT use Bash-specific `read` flags.

When suppressing input display, scripts SHOULD restore terminal echo in an
`EXIT` trap.

## Unix utilities

File names that begin with hyphens SHOULD NOT be allowed to become `rm`
options, by terminating options with `--` or prefixing globs with `./`.

Ordinary wildcards omit hidden files.
