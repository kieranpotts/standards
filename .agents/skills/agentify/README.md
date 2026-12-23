# Agentify

Create or update the compact edition of one technical standard for AI agents.
The agent reads the local AsciiDoc source, including uncommitted changes, and
follows the standard's section order. It keeps the rules, exceptions, and
practical guidance that agents need to apply the standard.

## Interactivity

The skill is interactive. The agent asks for clarification if it cannot
identify the standards worktree or the target standard from context.

## How to invoke

> Agentify TS-2.

> Sync the TS-1 AGENTS.md with the current standard.

## Outcomes

The agent creates or updates `src/modules/ROOT/static/NNN/AGENTS.md`, where
`NNN` is the three-digit standard number. It leaves an up-to-date summary
untouched. Changes remain unstaged.

The agent reports the file path, whether it created, updated, or left the
summary unchanged, the word count, and any unresolved source issues.

## Recommended models

Use a model with strong technical reading and reasoning skills. It needs to
reconcile guidance across sections and preserve the distinction between
obligations, recommendations, and exceptions.

## Suggested workflows

Run after drafting or revising a standard so you can review the summary
alongside the source changes.
