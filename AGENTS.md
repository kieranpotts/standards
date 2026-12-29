# Technical Standards

This repository contains a set of general-purpose technical standards for
software development, curated to support the creation of high-quality software
products. The standards are written for a technical audience — software
engineers, architects, and technical leads. They are reference material, not
tutorials.

Content changes MUST preserve the established document structure, writing style,
and formatting conventions described below.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **AsciiDoc** files (`.adoc`) for all standard content, arranged in a native
  [**Antora**](https://antora.org) module. This becomes a content source for
  [kieranpotts.com](https://kieranpotts.com). See the adjacent
  `kieranpotts/website` repository, which aggregates all the content and builds
  and deploys the site.

## Project structure

- **`src/antora.yml`** — The Antora component descriptor.

- **`src/modules/`** — The source content, organized into Antora modules.

- **`docs/`** — Repository meta-documentation, including the style guide
  at `docs/style-guide.md`.

- **`template/`** — A representative entry for a new technical standard, with
  lorem-ipsum body text that demonstrates the established document structure,
  formatting, and conventions. Copy this directory as the starting point for a
  new technical standard.

The Antora `modules` directory structure is shown below.

```
src/modules/ROOT/
├── pages/
│   ├── index.adoc
│   └── NNN.adoc                 ← Entry point for TS-N.
├── partials/
│   └── NNN/
│       ├── GAPS.md
│       ├── 01-<topic>.adoc
│       ├── 02-<topic>.adoc
│       ├── ...
│       └── NN-<group>/          ← Used when a topic warrants its own
│           ├── README.adoc      ←   section with multiple files.
│           ├── 01-<item>.adoc
│           └── ...
└── images/
    └── NNN/                     ← Referenced images and diagrams.
```

There is only one Antora module named "ROOT". It contains pages, partials,
and images. There is one page per technical standard, plus the `index.adoc`
file. Each page includes content from partials using the `include::` directive.
The partials are organized into directories that map to the technical standards
that they're imported into. The images directory captures images and diagrams,
also organized by the technical standards that use them.

The `examples/` subdirectory, sometimes included under `partials/<NNN>/`, is
reserved for standalone example files, such template reports and worked
examples, that are referenced inline from prose, but not included via
`include::` directives.

The file `src/modules/ROOT/nav.adoc` defines the Antora component's navigation
menu. It lists every standard, in numeric order.

Any `.adoc` file may cross-reference another, using Antora's `xref:` syntax.
Cross-references MUST only target pages, never partials. Relative link paths,
eg. `link:../NNN/...`, MUST NOT be used, either.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

The language, formatting, file-naming, and content-structure conventions for
authoring standards are defined in `docs/style-guide.md`. Those
conventions are normative for all content under `src/`.

Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing this
repository. See the `README` file in that directory for descriptions of the
available skills and the situations when you should use them.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.s.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
