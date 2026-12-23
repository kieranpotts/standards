# TS-62: Make

<!--
Compact version of TS-62 for AI agents.

Apply when writing Makefiles that expose project automation. Consult the full
standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

Do not invent script paths, supported options, or public targets. Flag unclear
command interfaces for clarification.

Source: https://kieranpotts.com/standards/062
Reference implementation: https://www.gnu.org/software/make/
-->

GNU Make provides a language-independent entry point to project scripts. A
Makefile covering available commands is RECOMMENDED for repositories with
development or operations automation.

## Self-documenting Makefiles

Both `make` and `make help` SHOULD list every public target with a short
description. Add a single-sentence `##` comment on the declaration line, as in
`test: ## Run the test suite`. Internal targets SHOULD NOT carry these
comments.

Generate help from the declarations. The recipe MUST parse `$(MAKEFILE_LIST)`
to cover renamed and included files. Set `.DEFAULT_GOAL := help` (RECOMMENDED).
The description column SHOULD align beyond the longest name. Sort
alphabetically or retain natural workflow order.

## Passing arguments to recipes

Make consumes its own flags. Use a passthrough variable such as `ARGS` in
`./run/build $(ARGS)` and invoke `make build ARGS=--push`. The name is a
project convention. A single-purpose target MAY use a specific name such as
`PROMPT`.

Passthrough variables SHOULD default to empty with `ARGS ?=` so environment and
command-line assignments take precedence. Values containing spaces or shell
metacharacters MUST be quoted both by the caller and in the recipe, as in
`make agent PROMPT="Summarize the README"` and `./run/agent "$(PROMPT)"`.
