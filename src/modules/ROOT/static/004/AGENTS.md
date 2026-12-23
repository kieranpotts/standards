# TS-4: Modeling

<!--
Compact version of TS-4 for AI agents.

Apply when modeling software systems and choosing diagram types, abstraction
levels or rendering tools. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent components, dependencies or multiplicities. Flag missing or
ambiguous relationships for clarification.

Source: https://kieranpotts.com/standards/004
-->

A model abstracts functionality and data flow for a particular audience. Choose
the viewpoint first, then the notation and tool.

## Modeling levels

Use conceptual views for major components and interactions accessible to
non-technical stakeholders. Logical views show functions and information flows.
Development views show static organization, artifacts and dependencies. Process
views show concurrency and runtime communication. Physical views map these to
deployment infrastructure. Technical views identify concrete languages, runtimes
and system software. Trace significant end-to-end scenarios across views.

## Text-to-diagram modeling tools

Text diagrams support version control and review but limit layout control.
Default to Mermaid for browser SVG rendering and native GitHub and GitLab
Markdown support. Graphviz and PlantUML are alternatives. PlantUML needs local
Java or a rendering service.

In VS Code, enable Kroki for AsciiDoc, set the preview's `kroki-server-url` to
the hosted or local server and use PlantUML literal blocks. For Markdown, prefer
a dedicated PlantUML server, a compatible extension and `plantuml` fences. Set
`plantuml.server` and select `PlantUMLServer` for `plantuml.render`. Markdown
Kroki is another option. Verify the editor preview.

## Notations

Use only the UML subset needed for clarity, adapting detail to the audience and
purpose. Class diagrams show static structure. Sequence diagrams show
interactions. Use cases work across programming paradigms. Sketch prospective
designs or document implementations. Keep living models aligned with code.
One-off models SHOULD be labeled as snapshots.

Divide classes into name, attributes and operations. Mark public, private,
protected and package-private members with `+`, `-`, `#` and `~` respectively.
Label interfaces, italicize abstract elements and underline static members.

Use plain lines for association, hollow diamonds at the whole for aggregation
and filled diamonds for composition with dependent lifetimes. Hollow triangles
point to parents. Dashed open arrows show dependency. Reflexive links MAY
connect a class to itself. Mark multiplicity at each end, for example `0..1` or
`1..*`.

Connect stick-figure actors to goal ovals. Use dashed arrows for mandatory
inclusion and conditional extension, hollow triangles for specialization. Keep
textual use case analysis separate.
