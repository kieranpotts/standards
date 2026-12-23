# TS-15: User Interfaces

<!--
Compact version of TS-15 for AI agents.

Apply when designing, implementing, researching, or auditing user interfaces,
including developer APIs. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent user goals, abilities, or research findings. Flag missing or
ambiguous usage contexts for clarification.

Source: https://kieranpotts.com/standards/015
-->

Usability measures how effectively, efficiently, and satisfyingly a person can
achieve a goal. Design for repeated use and for programmatic clients too.

## Design principles

Reduce clutter and gratuitous motion. Use consistent layouts, familiar
affordances, restrained color, whitespace, and a grid. Information conveyed by
color MUST remain accessible without it. Design SHOULD be inclusive and
mobile-first. Avoid or use carousels cautiously. Test with real assistive
technology.

Help users orient themselves, predict routes, and recognize arrival. Every page
SHOULD link home and to major sections. Offer browsing and search. Prioritize
frequent tasks. Explain consequences before commitment and evaluate trust over
time. Prototype fidelity SHOULD reflect how well the problem is understood.
Sketch unresolved flows first.

## Feedback and communication

Interfaces MUST give timely, truthful feedback and MUST NOT announce premature
success. Each action SHOULD get an immediate perceptible response. Aim for 100
ms for instantaneous results and under 400 ms to sustain productivity. Above
one second, show progress. Use determinate progress when duration is known.
Operations that can take ten seconds MUST show determinate progress and SHOULD
allow cancellation or other work.

Use familiar user language (REQUIRED), real-world conventions, and natural task
order. Every flow MUST have an obvious exit. Offer Undo for potentially
unintended consequences (RECOMMENDED) and Redo alongside Undo.

## Errors

Design out errors. Prevent slips with constraints and safe defaults, correct
misunderstandings with clear guidance, and confirm consequential actions.
Errors MUST help users recognize, diagnose, and recover. A code or stack trace
MUST NOT be the primary message. Identify the precise problem and next step in
active, blame-free language. Group by cause and style consistently.

## Memory and cognitive load

Minimize memory demands (REQUIRED). Keep actions visible, mark visited links,
carry context across steps, and group related items. Miller's Law MUST NOT
justify arbitrary item limits. Remove distractions. Support novices and experts
with discoverable controls, optional shortcuts, and customization. Provide
searchable, task-focused help in context. Follow familiar conventions and help
existing users adapt to deliberate changes.

## Choice and complexity

Limit urgent choices, highlight defaults, split tasks into steps, introduce
complexity gradually, and absorb it where possible. Touch targets MUST be
reliably hittable and adjacent targets MUST be safely spaced. Put frequent
actions near the user's focus.

## Visual perception

Attractiveness can mask problems. Tests MUST NOT rely on satisfaction alone.
Measure success and task time. Place important items first or last. Signal
changes and emphasize sparingly, avoiding ad-like styling. Emphasis MUST NOT
depend solely on color or motion. Group by enclosure, proximity, similarity,
and connection. Gaps SHOULD be larger between groups than within them.

## Motivation and pacing

Show progress and unfinished work. Design for emotional peaks, recovery, and
closure. Bounded tasks SHOULD fit expected durations. Prefill known data.
Prioritize by impact using the 80/20 principle as a heuristic.

## Inputs, context, and bias

Accept reasonable input variants, explain limits, normalization, and rejection,
and produce consistent output. Challenge confirmation bias and exclusion.
Research environments, devices, and prior experience. Consider people facing
the greatest barriers from the outset.

## API design principles

Evaluate utility, simplicity, and elegance. A first call SHOULD require little
setup. Preserve single responsibility. Getters and setters SHOULD have distinct
names. Prefer explicit property syntax where supported.

## Visual rhythm and text

Align related elements. A 12-column grid is RECOMMENDED. Use a common scale for
type, leading, and spacing. Adapt gaps at breakpoints and keep exceptions
local. Give high contrast more space. Button padding can be twice as wide as
tall. Outer padding should at least match inner padding. Inner radii SHOULD
equal outer radii minus the gap.

Prefer one typeface, at most two. Left-align body text at 16 px or larger,
about 60–75 characters per line, with generous relative leading. Tighten large
headings and vary one emphasis parameter at a time.

Tint near-black and near-white slightly. Vary signature colors in brightness.
Buttons MUST have highest contrast. Use at most one primary action with
strongest contrast. Keep decoration subtle. Overlapping backgrounds SHOULD
differ by at most about 12% brightness in dark themes and 7% in light themes.
Borders MUST contrast strongly on both sides and be darker than all adjoining
backgrounds in light themes. Lighten raised elements and soften larger shadows.
Pair busy backgrounds with plain foregrounds.

Keep a consistent voice. Omit final periods in labels and short messages. Use
full prose for longer descriptions and a sincere, direct tone for serious
failures.

## Designing AI experiences

Disclose AI involvement. Help users verify plausible errors, intervene before
consequential actions, and handle delays and failures.

## User research

Plan questions, methods, participants, and success criteria. Obtain informed
consent. Observe realistic tasks without guiding participants and structure
interviews around key moments. Ground diverse personas in evidence.
Periodically audit shipped interfaces for usability, accessibility,
performance, and content quality against these principles, TS-18 for the web,
and stated goals.
