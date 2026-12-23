# TS-62: Make

<!-- 📝 DRAFT -->

<!--
Compact version of TS-62 for AI agents.

Apply when writing Makefiles that expose project automation. You SHOULD consult
the full standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

You MUST NOT invent script paths, supported options, or public targets. You
SHOULD flag unclear command interfaces for clarification.

Source: https://kieranpotts.com/standards/062
Reference implementation: https://www.gnu.org/software/make/
-->

GNU Make provides a language-independent entry point to project scripts.

A Makefile covering the available commands is RECOMMENDED for repositories with
development or operations automation.

## Self-documenting Makefiles

Both `make` and `make help` SHOULD list every public target with a short
description.

Each public target SHOULD carry a single-sentence `##` comment on its
declaration line, as in `test: ## Run the test suite`.

Internal targets SHOULD NOT carry these comments.

Help SHOULD be generated from the declarations.

The help recipe MUST parse `$(MAKEFILE_LIST)`, to cover renamed and included
files.

`.DEFAULT_GOAL := help` is RECOMMENDED.

The description column SHOULD align beyond the longest target name.

Targets MAY be sorted alphabetically, or kept in natural workflow order.

## Passing arguments to recipes

Make consumes its own flags.

To pass flags through to a script, a Makefile SHOULD use a passthrough
variable such as `ARGS`, in `./run/build $(ARGS)`, and invoke it as
`make build ARGS=--push`.

The variable name is a project convention.

A single-purpose target MAY use a specific name, such as `PROMPT`.

Passthrough variables SHOULD default to empty with `ARGS ?=`, so that
environment and command-line assignments take precedence.

Values that contain spaces or shell metacharacters MUST be quoted, both by the
caller and in the recipe, as in `make agent PROMPT="Summarize the README"` and
`./run/agent "$(PROMPT)"`.
