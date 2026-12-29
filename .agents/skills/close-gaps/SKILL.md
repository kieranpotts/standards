---
name: close-gaps
description: >-
  Close the open coverage gaps recorded in one technical standard's GAPS.md in
  this repository, by writing the missing content into that standard and
  recording each closure against its gap. Use when the user says "close the
  gaps in TS-<N>", "work TS-<N>'s GAPS.md", "close the next batch of gaps in
  TS-<N>", or asks to continue closing gaps. Do not use it to find gaps.
compatibility: >-
  requires Read, Write, Edit, Glob, Grep, WebFetch, Bash (git, python3)
license: CC0-1.0
---

# Close gaps

Take the gaps already recorded in one standard's `GAPS.md`, write the content
that closes a bounded batch of them, and record in that same file exactly what
was written and where. Do not look for new gaps. This skill only closes what an
analysis has already recorded, and it works one standard, in batches, until the
file is exhausted.

## Parameters

Infer the inputs from the conversation, working directory, and environment.
Ask the user if a required input is missing or ambiguous.

- **Target standard (REQUIRED)** — One technical standard, identified as
  `TS-<N>`. Its number zero-padded to three digits identifies its files, so TS-1
  is the page `src/modules/ROOT/pages/001.adoc` plus everything under
  `src/modules/ROOT/partials/001/`. If the user does not name one, and the
  context or the working directory already establishes a standard, treat that as
  the target.

- **Batch (OPTIONAL)** — Which gaps to take in this run, either named
  individually or given as a count. If the user does not say, take at most eight
  actionable items — `## Missing` plus `## Partial` — and stop. Take fewer where
  the batch would run past roughly 300 lines of new prose, and never take the
  whole file just because it is short enough to fit in context. The largest
  file, TS-39, holds 136 actionable items; a run that tries to close them all
  will produce shallow content and an unreviewable diff.

## Success criteria

- Every item in the batch MUST be ticked and annotated in `GAPS.md` with what
  was written and where — the destination file, the section title, and what the
  section actually says. A reader who has not seen the diff can tell from the
  note alone what now exists.

- Every item worked MUST be recorded, including items that turned out to need no
  change and items whose premise was wrong. Items MUST NOT be deleted, and their
  original text MUST NOT be rewritten.

- The `**Status:**` line MUST be updated, every run. It is the first thing a
  resuming agent reads.

- A `GAPS.md` in the legacy format MUST have been converted to the template
  format in the same run that works it, losing nothing — including the
  resolution notes of gaps closed before the conversion.

- Only `## Missing` and `## Partial` items MUST count as the batch's work.
  Ticking an `## Out-of-scope` or `## Unresolved` item MUST NOT be reported as
  closing a gap.

- New content MUST live under `src/modules/ROOT/partials/<NNN>/`, MUST be
  included from `src/modules/ROOT/pages/<NNN>.adoc`, and MUST conform to
  `docs/style-guide.md`, TS-26, and TS-28. `GAPS.md` MUST conform to TS-27.

- The mechanical verification in step 10 MUST have run, and its results —
  including anything that could not be verified, and why — MUST be in the
  report back to the user.

- You MUST NOT stage or commit anything, and MUST NOT modify files outside the
  target standard's page and its `src/modules/ROOT/partials/<NNN>/` directory.

## Step-by-step instructions

1.  Resolve the target from the standards index at
    `src/modules/ROOT/pages/index.adoc`, then read
    `src/modules/ROOT/partials/<NNN>/GAPS.md` in full. If there is no `GAPS.md`,
    there is nothing to close: say so and stop.

2.  Identify which of the two formats the file is in. Use
    `grep -q '^## Missing$'` — anchored at both ends, so that a legacy file
    with a gap titled, say, "Missing retry guidance" is not misread as
    template format.

    - Template format. Flat `- [ ]` checklists under `## Missing`, `## Partial`,
      `## Out-of-scope`, and `## Unresolved`.

    - Legacy format. One `## <gap title>` subsection per gap, each with
      `**Source**`, `**What the source says**`, `**Coverage check**`, and
      `**Gap**` bullets, sometimes `**Cross-references**`, and closed by
      appending a `**RESOLVED**` bullet.

3.  Read the standard in full before writing anything: its page
    (`src/modules/ROOT/pages/<NNN>.adoc`), every file it pulls in via
    `include::`, and any subdirectory under `partials/<NNN>/` carrying its own
    `README.adoc`. Then read the yardsticks — `docs/style-guide.md`,
    `src/modules/ROOT/partials/026/` (prose), `027/` (Markdown, for `GAPS.md`
    itself), `028/` (AsciiDoc), and `template/`.

4.  If the file is in the legacy format, convert it now, following
    [the conversion guide](./references/close-gaps-legacy-format.md). Finish
    the conversion before writing any content.

5.  Select the batch. Count only `## Missing` and `## Partial` items. Prefer
    items that share a destination, so a section gets written once and whole,
    rather than accreting in three passes. Name the selected items to the
    user, then proceed — do not wait for approval on the batch itself. Stop
    and ask only where a decision is genuinely the user's: an item whose
    content belongs in another standard (see the rules below), or an
    out-of-scope item needing a scope call (step 8).

6.  Re-verify each item's premise before acting on it. `GAPS.md` records what
    was true when the analysis ran, and the standard has moved since. Confirm
    the cited `<file>:<line>` still exists and still says what the item claims,
    and grep the standard for the gap's subject in case the content has since
    been written under a different name. Where the item's summary of its
    source is too thin to write from, re-fetch the source. If the source
    cannot be fetched, leave the item open and record why; do not write the
    content from memory.

    Where the item's claim is repository-wide — "no standard addresses X", "this
    is not covered anywhere" — one standard's directory cannot confirm it. Grep
    all of `src/`, and grep the other `GAPS.md` files for the same source URL: a
    gap sourced from one article is often recorded against several standards,
    and another run may already have closed part of it.

    Where you find the claim half-closed, write only the part that belongs to
    your standard and cross-reference the rest. Record it with `**Resolved.**`
    followed by a second paragraph naming the file that closed the other half.
    Do not use `**Withdrawn.**`: the item was real, and part of it was yours to
    write.

7.  Write the content, then record the closure against the item.

    Where the content goes is the highest-leverage decision in the run, and the
    two answers produce very different diffs for the same prose. Default to
    extending an existing partial — adding a new `== ` section inside it, or a
    paragraph within a section it already has — and reach for a new numbered
    partial only when the gap introduces a topic that no existing partial is
    about. Ask which partial a reader would expect to find the material in; if
    that question has an answer, that partial is the destination.

    The default is not neutral. Extending is a pure addition to one file.
    Inserting a new partial anywhere but the end renumbers every file after
    it, and a 67-line section can turn into a diff touching five files for
    no gain in the published page, which reads identically either way.

    A new partial goes into `src/modules/ROOT/partials/<NNN>/` numbered for
    its position, wired into the page with
    `include::partial$<NNN>/<file>.adoc[leveloffset=+1]`.

    - The page's include list is the section order. Appending a new partial is
      the cheap case. Inserting one in the middle means renumbering every file
      after it with `git mv`, highest-numbered first, then rebuilding the
      include list. Where the standard keeps its references in a trailing
      partial (`NN-references.adoc`), new sections go before it, so it is
      renumbered too.

    - Where the page opens with a `.Key requirements` block enumerating its
      sections, give the new section a bullet in it. A page whose summary does
      not mention a section it contains is internally inconsistent, and the
      block is easy to miss because it sits above the include list you are
      editing.

    - Prose follows `docs/style-guide.md`, TS-26, and TS-28: American English,
      RFC 2119 keywords for normative statements, bold lead-ins terminated
      with a period, explicit Arabic numbering, prose hard-wrapped at 80
      columns, language on every code block, long-form admonition blocks, plain
      double quotes. Where the file being extended isn't wrapped this way, wrap
      the new prose anyway, and don't reflow the existing prose.

    - A cross-reference to another standard is
      `xref:NNN.adoc[*TS-N: Title*]`, with the bold tight around the link
      text inside the macro's brackets — never wrapped around the whole
      macro, never a relative path, never a section fragment.

    - Use a cross-reference to another section of the _same_ standard sparingly.
      Add one only where it removes content that the new section and the
      existing one would otherwise both have to carry. Do not link a passing
      mention of a topic the standard covers elsewhere, and do not add "see
      also" signposts — name the topic in plain words. Internal cross-references
      are hard to maintain and add noise to the text, and a standard whose
      sections build on one another does not need them. Where one is justified,
      put an explicit `[#id]` anchor on the target section and link to it with
      `<<id>>`, never with an `xref:` to the standard's own page. Each standard
      is one merged page, so an `xref:` to its own page links the reader to the
      page they are already reading.

    - Where the gap cites a source, add that source to the standard's reference
      list, so the list records every source that fed the standard's content.
      Use the plain author-date form from the style guide's rules for a
      references section. Each entry is one `*` bullet on a single source line,
      with the author and year, then the linked title. Do not add a trailing
      description or annotation, such as a note naming the section the source
      fed. The linked title is enough to identify the source. Omit the year
      where the source states none, rather than guessing one.

      ```asciidoc
      * Allegro Tech (2024). {link-allegro-2024}[_Ten Years of Microservices at Allegro_].
      ```

      The URL is never inlined in the entry. Declare it once as a
      `:link-<slug>:` attribute in `partials/<NNN>/00-attributes.adoc`, which
      holds all of the standard's link attributes in one block sorted by
      slug. Keep the block's column alignment. Add the entry to the list in
      alphabetical order by author, or by organization where there is no
      individual author, and by title where two entries share an author.

      The list lives in its own `partials/<NNN>/99-references.adoc` partial,
      included last on the page, per the style guide. Create it, and its
      `include::` line, if the standard has none. Where a standard's existing
      list still uses an older form, such as bare inline links, add the new
      entry in the plain form without converting the old entries. Converting
      them is not a side effect of closing a gap. Report it.

      Judge a list by what it _is_, not by where it sits. A list of the
      sources that fed the standard's own claims is a reference list,
      whatever the file is called. A curated reading list of books, tools,
      and further material, such as TS-54's `09-useful-links.adoc`, is not.
      It serves the reader rather than recording where the content came
      from. Do not file a source there. Create `99-references.adoc` instead,
      and report the near-miss.

    Then tick the item and append the resolution note as an indented paragraph
    inside the same bullet, leaving the original text untouched:

    ```markdown
    - [x] `__TODO__/031/shell/unix/input.md:39-43` — hidden/silent input for
          passwords is not addressed. [...]

          **Resolved.** Closed by `13-read.adoc`, "Reading a password"
          section. Documents the POSIX-compliant `stty -echo` / `read` /
          `stty echo` sequence, requires the terminal state be restored from
          an `EXIT` trap so an interrupted script does not leave echo off,
          and notes that the reference's `read -s` is a Bashism excluded by
          this standard's POSIX scope. Source added to
          `99-references.adoc`.
    ```

    Two variants, for items that produced no content:

    - `**No change needed.**` — the standard already covers this, at
      `<file>:<line>`, in wording the item's author missed. Say where.

    - `**Withdrawn.**` — the item's premise is wrong or has gone stale. State
      what is actually the case. A finding that was wrong is worth recording;
      deleting it invites the next analysis to find it again.

8.  `## Out-of-scope` items are decisions, not work. Each one is the analysing
    agent's scope call, recorded for a human to confirm or overrule. Never
    action one silently, and never count one toward the batch. At the end of
    the run, list any that are still open with a recommendation for each, and
    let the user decide. When the user confirms an exclusion, tick the item
    and append `**Confirmed out-of-scope.**` with the date and the reasoning.
    When the user overrules it, move the item under `## Missing` or
    `## Partial` and work it like any other actionable item.

9.  `## Unresolved` items are reference resources that failed to fetch when the
    analysis ran. Re-fetch each one in the batch's run. If it now retrieves,
    compare it point by point against the standard, and either add the resulting
    items under `## Missing` / `## Partial` — where they join the backlog rather
    than this batch — or tick it with `**Dismissed.**` and say what the resource
    turned out to contain. If it fails again, leave it unchecked and record the
    new error and the date, so the next agent can see the failure is persistent
    rather than fresh.

10.  Update the `**Status:**` line, then verify mechanically before reporting.
     Each check below exists because its absence has produced a false report.

     - Check that the prose you added to an `.adoc` file is hard-wrapped at 80
       columns. Check that no line break falls inside a bold span, a link macro,
       or an `xref:`, which can silently break its rendering. A line can exceed
       80 columns to keep one of these whole. Table cells are not wrapped.

     - Check line length in `GAPS.md` too. It is Markdown, governed by TS-27,
       and is wrapped. Count characters, not bytes: `awk 'length>80'` counts
       bytes, and an em dash is three bytes in UTF-8, so every em-dash line
       reads two columns wider than it is. Use Python:

       ```python
       for i, l in enumerate(open(fn).read().split('\n'), 1):
           if len(l) > 80: print(f'{fn}:{i} ({len(l)})')
       ```

       A line over 80 characters is only acceptable where a URL cannot be
       broken.

     - Resolve every `xref:`, `include::`, and `link:` target you introduced.
       An `xref:` to another standard's page is `NNN.adoc` — confirm that file
       exists under `pages/`. An `include::` from a page targets
       `partial$NNN/<file>` — confirm that file exists under `partials/NNN/`.
       A bare relative `include::` inside a partial targets a sibling in the
       same subdirectory. A `link:` to another standard is a style-guide
       violation, not a broken link.

       Editing a page fires one IDE diagnostic per include, of the form
       `include file not found: .../pages/partial$NNN/01-….adoc`. Ignore
       them. They are a plain-Asciidoctor resolver failing on Antora's
       `partial$` resource ID, they appear for every page in the repository,
       and no run has ever caused one.

     - Check that every `<<id>>` cross-reference resolves to exactly one `[#id]`
       anchor. Search the whole merged document: the page plus every partial it
       includes. A check built from one file misses references to an anchor in a
       sibling partial, which is where most of them point.

       ```python
       ids = {}            # id -> [file, ...], across page + partials
       for f in [page] + included_partials:
           for i in re.findall(r'\[(?:#|\[)([\w-]+)', open(f).read()):
               ids.setdefault(i, []).append(f)

       for f in [page] + included_partials:
           for t in re.findall(r'<<([^>,]+?)(?:,[^>]*)?>>', open(f).read()):
               if len(ids.get(t, [])) != 1: print("PROBLEM:", f, t)
       ```

     - Only if the previous two checks found a broken reference, confirm whether
       it predates the run before reporting it as your own breakage. Prefer
       reading the committed version — `git show HEAD:<path>` — over
       `git stash`. The run's entire product is an uncommitted working tree, and
       stashing it to satisfy a check is a risk taken for nothing. Where every
       reference resolved, skip this check; there is nothing to attribute.

     - Assert every partial under `partials/<NNN>/` is included exactly once by
       the page, that the include order matches the files' numeric order, and
       that no `.adoc` file is orphaned. The style guide forbids an included
       file that is not on the page, and a page entry with no file.

     - Only if you renumbered a file, check the diff size against expectation.
       Three new sections that report 2,000 changed lines mean a renumbering
       rewrote more than intended. Investigate before proceeding. A run that
       only extended existing partials cannot hit this, and its diff needs no
       such scrutiny.

     - Bound every script with `timeout 60`, and prefer `while IFS= read -r`
       over `for x in $(...)`, which word-splits on spaces and silently
       corrupts multi-word values.

11.  Report: which items were closed and what was written for each, which were
     withdrawn or needed no change, what remains open in the file, the
     out-of-scope items awaiting the user's decision, and any unresolved
     resource that failed to fetch again.

     Then stop. The user reviews the working tree and commits.

## Rules

- You MUST NOT stage or commit anything. The end state of a run is a dirty
  working tree for the user to review.

- You MUST keep scope to the one target standard: its page and its
  `src/modules/ROOT/partials/<NNN>/` directory. Defects you notice elsewhere
  are reported, not fixed.

- Where a gap's content plainly belongs in a different standard, you MUST put
  that to the user with a recommendation, and MUST NOT write into the other
  standard's directory on your own initiative. A unit of work stays within one
  standard. Record the decision, and the reasoning, in `GAPS.md`. Where the user
  agrees, closing those gaps becomes a separate run against the other standard,
  and this file's items are ticked with a note naming the file that closed them.

- You MUST NOT report a batch complete on the strength of `## Out-of-scope` or
  `## Unresolved` items. Neither is content work, and a run that ticks only
  those has closed no gaps.

- You MUST NOT delete an item, rewrite its original text, or drop a prior
  resolution note. `GAPS.md` is an append-only record of what was found and
  what was done about it.

- `GAPS.md` is Markdown and MUST NOT contain AsciiDoc syntax — no `xref:`
  macros, no `<<id>>` references. Name a standard in prose, link it by its
  published URL, and quote a section title rather than referencing it. This
  applies to closure notes as much as to converted items.

- You MUST NOT fabricate source content. Where the item's summary is too thin
  to write from and the source cannot be re-fetched, leave the item open and
  say so. Do not recall the source from memory.

- You MUST re-read a file you drafted in an earlier batch before editing it
  again. The user may have edited it between runs, and if they have trimmed
  your prose you MUST match their wording rather than restoring your own.

- New content MUST be written to the standard's own depth and register. A gap
  is closed by a section that a reader of that standard would expect to find
  there — not by a paraphrase of the reference source, and not by a stub that
  merely names the topic.

- Renaming or renumbering a file MUST use `git mv`, highest-numbered first, so
  Git history follows the file. Afterwards you MUST rebuild the page's
  `include::` list and update any `<file>` reference in `GAPS.md` that the
  renumbering invalidated.

## Edge cases

- If the standard is a stub — a page with a `// TODO` placeholder and no
  `include::partial$` directives — then report this and stop. There is no
  structure to extend, and writing a standard from scratch is a different job
  with different inputs.

- If the `GAPS.md` is already fully resolved, then report that and stop. Do not
  re-open closed items to re-verify them.

- If a gap's premise has gone stale, because a cited line has moved or the
  content already exists, then record the outcome as `**No change needed.**` or
  `**Withdrawn.**` rather than writing content that duplicates what is already
  there.

- If a `TODO.md` review plan sits alongside the `GAPS.md` with tier 1 or tier 2
  open, then report this and ask whether to proceed or to finish those tiers
  first. Structure has to settle before content is added to it, or the new
  content is written into a shape that is about to move.

- If the batch's items all target one section that does not exist yet, then
  write the section once, coherently, and tick every item against it. Do not
  write one subsection per gap: `GAPS.md` items are units of analysis, not units
  of prose.

## Assets

- [GAPS.md worked example](./assets/close-gaps/GAPS.md) — Read in step 7 for the
  form of the resolution notes, and when converting a legacy file. Shows a
  converted file with one batch worked.

## References

- [Legacy format conversion](./references/close-gaps-legacy-format.md) — Read in
  step 4, only if the `GAPS.md` is in the legacy format.
