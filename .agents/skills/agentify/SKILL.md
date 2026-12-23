---
name: agentify
description: >-
  Create or update the compact AGENTS.md for one technical standard in the
  standards repository. Use when the user says "agentify TS-2", asks for an
  agent edition of a standard, or wants to sync an existing AGENTS.md with
  its TS.
compatibility: >-
  requires Read, Write, Edit, Glob, Grep, Bash (mkdir, wc, git diff)
license: CC0-1.0
---

# Agentify

Summarize one technical standard (TS) for agents applying it to their work.
Preserve the context needed to make decisions and the structure needed to
find details in the full standard.

## Parameters

Determine the following information from the session context, the current
working directory, and the local environment, if possible. If you're uncertain
about the required parameters, prompt the user for clarification.

- **Target codebase — REQUIRED.** The standards repository. If the current
  working directory sits inside a Git worktree, that worktree is the target.
  Otherwise identify the target repository from the session context, eg. a path
  the user named. In a bare repository with worktrees, the target is the
  worktree the context names, else the `default` worktree. In a plain
  repository, the target is its checked-out branch. The target MUST already
  exist on disk — do not clone an upstream repository.

- **Target standard — REQUIRED.** Identify one TS from the request, selected
  file, or working directory. Use its number as `N` and its three-digit,
  zero-padded number as `NNN`, eg. `1` and `001` for TS-1.

## Success criteria

- `src/modules/ROOT/static/NNN/AGENTS.md` MUST exist and identify the target
  TS by its exact title and published URL.

- The summary's level 2 headings MUST match the wording and order of the
  standard's substantive top-level sections.

- Every significant point in the TS MUST be covered, and every claim about
  the standard MUST be traceable to the current source.

- The summary MUST be free of template placeholders, unresolved AsciiDoc
  markup, and whitespace errors introduced by the edit.

- The summary MUST be readable in its own right, MUST use only RFC 2119
  requirement terms, and MUST put one point in each paragraph.

- The run MUST leave all other files and the Git index unchanged.

## Step-by-step instructions

1.  Work from `src/modules/ROOT/` in the target worktree. Read
    `pages/NNN.adoc`, including inline content. Follow AsciiDoc includes in
    order through nested sections. Resolve attributes, links, anchors, and
    heading offsets to reconstruct the published structure.

2.  Outline the main point, guidance, exceptions, and rationale of each
    section. Check subsections, examples, and tables for details that affect
    decisions. Exclude editorial notes, gap analyses, and unreferenced files.

3.  Read `static/NNN/AGENTS.md` if present. Compare it with the entire outline.
    Identify missing guidance, obsolete claims, and sections that moved,
    changed names, or disappeared. For a new summary, create the destination
    directory with `mkdir -p static/NNN` if needed.

4.  Use the opening template — see "Assets", below — to compose or check the
    title and comment. Substitute the TS number, title, tasks, scope, and a
    specific caution about assumptions an agent might make. Use the padded
    number in the source URL. Include the reference implementation line only
    when the TS identifies one, resolving its URL from the source.

5.  Write a short, unheaded introduction explaining the purpose and key terms.
    Follow it with unnumbered `##` headings. Fold subordinate material into
    its parent section and omit the bibliography. On updates, edit only the
    passages that need to change.

6.  Check the summary against the outline in both directions. Verify the
    opening, links, headings, and requirement levels against the source.
    Confirm that it reads standalone, uses only RFC 2119 terms, and has one
    point per paragraph. Review the complete file, especially for new files
    that Git omits from the diff. Run these checks with the target number
    substituted.

    ```sh
    wc -w static/NNN/AGENTS.md
    git diff --check -- static/NNN/AGENTS.md
    git diff -- static/NNN/AGENTS.md
    ```

    Correct discrepancies and repeat the affected checks.

7.  Report the path, outcome (created, updated, or unchanged), word count,
    and any unresolved source issues.

## Rules

- You MUST use the local TS, including uncommitted changes, as the authority.
  The published page may lag behind the worktree.

- You MUST preserve the force, scope, conditions, and exceptions of RFC 2119
  requirements. You MUST NOT turn recommendations, examples, or agent-specific
  cautions into obligations imposed by the TS.

- The summary MUST be readable in its own right. Understanding MUST NOT depend
  on the reader being familiar with the source content. Define terms, spell
  out acronyms on first use, and state conditions and rationale in full
  instead of pointing the reader to the full standard for them.

- You MUST express requirements using only this subset of RFC 2119: MUST,
  MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, NOT RECOMMENDED,
  MAY, and OPTIONAL. You MUST NOT use non-standard requirement phrasing, such
  as "do not", "don't", "never", "avoid", "always", or "must not be". Rewrite
  imperatives such as "Avoid vague terms" as "Requirements SHOULD NOT use
  vague terms".

- You MUST write one point per paragraph. When a paragraph makes two or more
  distinct points, split it.

- You SHOULD combine direct instructions with principles, rationale,
  trade-offs, and best practices. Keep concrete conventions, identifiers,
  lifecycle states, and brief examples where they help an agent apply the TS.

- You SHOULD aim for less than 1,000 words, excluding the opening comment,
  but do not trim where doing so will lose important guidelines. Scale the
  length to the source.

- You SHOULD keep paragraphs short, usually one or two sentences, and wrap
  prose at about 80 columns. You MUST NOT split inline Markdown constructs.

- You MUST preserve accurate user edits and unrelated notes. You SHOULD avoid
  cosmetic churn and MUST leave an up-to-date summary untouched.

## Edge cases

- If the target repository is missing, then stop and alert the user.

- If a required include is missing, then report its path and stop before
  writing a partial summary.

- If the TS contradicts itself, then flag the conflicting passages and avoid
  inventing a resolution.

## Examples

- For "Agentify TS-1", the expected output is
  `src/modules/ROOT/static/001/AGENTS.md`. Use its layout as a style example
  for other standards, deriving their content and links from their own sources.

## Assets

- [Opening template](./assets/agentify/opening.md) \
  Load in step 4 when creating or checking the summary's title and comment.
