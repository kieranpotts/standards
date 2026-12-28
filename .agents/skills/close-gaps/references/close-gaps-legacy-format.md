# Converting a legacy GAPS.md

Read this only when the target's `GAPS.md` is in the legacy format. Convert it
to the template format as the first edit of the run. Don't defer the conversion
to a later sweep, and don't work a legacy file in place.

A legacy file has one `## <gap title>` subsection per gap. Each one has
`**Source**`, `**What the source says**`, `**Coverage check**`, and `**Gap**`
bullets, and sometimes a `**Cross-references**` bullet. A closed gap also has a
`**RESOLVED**` bullet.

If a legacy file has no open gaps left, then don't convert it. There is nothing
to work.

Step numbers below refer to the steps in `SKILL.md`.

## Conversion

The conversion is lossless:

- The header. The document title becomes `# TS-<N> gap analysis`,
  followed by the "Gaps found comparing TS-<N>: <Title> against the
  following reference resources:" preamble and a bulleted list of the
  distinct `**Source**` values found across the file.

  The template header carries two more parts that a legacy file usually
  lacks, and both MUST be written rather than skipped:

  - `**Assessment.**` One or two sentences naming the sources and the
    shape of what they found — mostly missing coverage, mostly partial
    treatment, or mostly already covered — and saying that the file was
    converted from the legacy format and on what date. Where the legacy
    file has no assessment, derive it from the converted items.

  - `**Status:**` Which gaps remain open, which have been closed, and the
    date. Where the legacy file already carries a status line, it will be
    in the older `**Status: 1 of 5 gaps resolved (2026-08-06).**` syntax,
    with the bold wrapping the whole sentence. Rewrite it into the
    template's `**Status:** …` form, where the bold covers only the label.
    Preserve what it says; change only the syntax and any count the run
    has moved.

    Write it as of the state _before_ this run's content work — the
    conversion is a faithful restatement of the file, not a prediction of
    what the run will close. Step 10 updates it once the content lands.
    Writing this line twice in one run is expected, not a defect.

  A legacy preamble sentence such as "Coverage gaps identified by
  comparing external sources against this standard." is boilerplate that
  the new preamble subsumes, and MAY be dropped. Nothing else may be.

- The items. Each `## <gap title>` subsection becomes one checklist
  bullet, written in this order, which the bundled asset demonstrates:

  1.  The source citation — a URL with a section anchor where possible,
      or `<file>:<line>`, carried across verbatim.
  2.  What that source says, from `**What the source says**`.
  3.  The gap it leaves, from `**Gap**`.
  4.  Where the standard currently stands, from `**Coverage check**`.
  5.  A placement recommendation, in whichever of these three forms the
      evidence supports: `Recommend placing at <file>:<line>` where the
      coverage check cites a line; `Recommend a new section in <file>`
      where it names a file or an area of the standard but no line; or
      "new section" where it names neither. Legacy items rarely state a
      destination, so derive it from the coverage check. A Missing item
      will usually land on one of the last two forms by construction —
      a coverage check that says the standard is silent has no line to
      point at. That is expected, not a failure to be specific.

  Condense, but do not summarize away. The `## <gap title>` heading text
  itself is not preserved — the item's own prose replaces it.

- The headings. Classify each converted item as Missing or Partial
  from its `**Coverage check**`: "the standard says nothing about X" is
  Missing; "the standard covers X but not Y" is Partial. Classify on the
  coverage check alone, and do not assume a single-gap file's one item is
  Missing — it may equally be Partial.

  Where a legacy item raises a scope question about itself ("this may be
  intentionally out of scope if the standard is only about X"), that is
  an `## Out-of-scope` item, not a Missing one, however its coverage
  check reads. Classify it there and put the question to the user under
  step 8 rather than closing it. Deciding the standard's scope is not a
  call this skill gets to make silently.

  All four headings MUST be present even when empty, and any heading with
  nothing under it gets a parenthetical saying so. Word it for the case:

  - `## Out-of-scope` and `## Unresolved` — the legacy format has no
    concept of either, so say that the file was converted and that the
    format recorded no such items.

  - `## Partial` — the legacy format _does_ express partial coverage, so
    do not claim otherwise. Say only that the original analysis recorded
    no partial-coverage items.

  One statement of the conversion date, in `**Assessment.**`, is enough
  for the whole file. The parentheticals need not repeat it.

- A subsection carrying a `**RESOLVED**` bullet becomes a `- [x]` item
  whose resolution note is carried over word for word, in the step 7 form.
  Do not re-derive, shorten, or re-word an existing resolution note.

- `**Cross-references**` has no slot in the template format. Preserve it
  as the final sentence of the converted bullet, in the form
  `Cross-references: TS-6 (Distributed system design), TS-49 (Cloud
  platform engineering).` Keeping it per-item rather than in the header
  is deliberate: the field's only value is its association with one
  specific gap, and that association is what tells a later agent the gap
  may belong to another standard.

Finish the conversion completely before writing any content. Not for the
user's benefit — the run ends as one dirty tree and `git diff` will show
the conversion and the content work together regardless — but for yours:
the classification, the item order, and the placement recommendations all
have to be settled before you start ticking items against them, and a run
that interleaves the two risks leaving the file half-converted if it stops
early.
