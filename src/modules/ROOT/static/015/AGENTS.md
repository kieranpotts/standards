# TS-15: User Interfaces

<!-- 📝 DRAFT -->

<!--
Compact version of TS-15 for AI agents.

Apply when designing, implementing, researching, or auditing user interfaces,
including developer APIs. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent user goals, abilities, or research findings. You SHOULD flag
missing or ambiguous usage contexts for clarification.

Source: https://kieranpotts.com/standards/015
-->

Usability measures how effectively, efficiently, and satisfyingly a person can
achieve a goal.

Designers SHOULD design for repeated use, and for programmatic clients too.

## Design principles

Designs SHOULD reduce clutter and gratuitous motion.

Designs SHOULD use consistent layouts, familiar affordances, restrained color,
whitespace, and a grid.

Information conveyed by color MUST remain accessible without it.

Design SHOULD be inclusive and mobile-first.

Carousels SHOULD NOT be used, or SHOULD be used with caution.

Designs SHOULD be tested with real assistive technology.

Designs SHOULD help users orient themselves, predict routes, and recognize
arrival.

Every page SHOULD link home and to major sections.

Interfaces SHOULD offer both browsing and search.

Interfaces SHOULD prioritize frequent tasks.

Interfaces SHOULD explain consequences before the user commits to an action.

Teams SHOULD evaluate trust over time.

Prototype fidelity SHOULD reflect how well the problem is understood.

Teams SHOULD sketch unresolved flows first.

## Feedback and communication

Interfaces MUST give timely, truthful feedback.

Interfaces MUST NOT announce success prematurely.

Each action SHOULD get an immediate, perceptible response.

Responses SHOULD aim for 100 ms for instantaneous results, and under 400 ms to
sustain productivity.

Above one second, the interface SHOULD show progress.

Where the duration is known, the interface SHOULD show determinate progress.

An operation that can take ten seconds MUST show determinate progress.

Such an operation SHOULD allow cancellation or other work in the meantime.

Interfaces MUST use familiar user language, real-world conventions, and natural
task order.

Every flow MUST have an obvious exit.

Interfaces SHOULD offer Undo for potentially unintended consequences.

Interfaces SHOULD offer Redo alongside Undo.

## Errors

Designers SHOULD design errors out where possible.

Designs SHOULD prevent slips with constraints and safe defaults, correct
misunderstandings with clear guidance, and confirm consequential actions.

Error messages MUST help users recognize, diagnose, and recover.

A code or stack trace MUST NOT be the primary message.

Messages SHOULD identify the precise problem and next step, in active,
blame-free language.

Messages SHOULD be grouped by cause and styled consistently.

## Memory and cognitive load

Interfaces MUST minimize memory demands.

Interfaces SHOULD keep actions visible, mark visited links, carry context
across steps, and group related items.

Miller's Law, which says people hold about seven items in working memory, MUST
NOT be used to justify arbitrary item limits.

Interfaces SHOULD remove distractions.

Interfaces SHOULD support both novices and experts, with discoverable
controls, optional shortcuts, and customization.

Interfaces SHOULD provide searchable, task-focused help in context.

Interfaces SHOULD follow familiar conventions, and help existing users adapt to
deliberate changes.

## Choice and complexity

Interfaces SHOULD limit urgent choices and highlight defaults.

Tasks SHOULD be split into steps.

Complexity SHOULD be introduced gradually, and absorbed by the system where
possible.

Touch targets MUST be reliably hittable.

Adjacent targets MUST be safely spaced.

Frequent actions SHOULD be placed near the user's focus.

## Visual perception

Attractiveness can mask usability problems.

Tests MUST NOT rely on satisfaction alone.

Tests SHOULD measure success and task time.

Important items SHOULD be placed first or last.

Interfaces SHOULD signal changes, and emphasize sparingly, avoiding ad-like
styling.

Emphasis MUST NOT depend solely on color or motion.

Related items SHOULD be grouped by enclosure, proximity, similarity, and
connection.

Gaps SHOULD be larger between groups than within them.

## Motivation and pacing

Interfaces SHOULD show progress and unfinished work.

Designs SHOULD account for emotional peaks, recovery, and closure.

Bounded tasks SHOULD fit expected durations.

Interfaces SHOULD prefill known data.

Teams SHOULD prioritize by impact, using the 80/20 principle as a heuristic.

## Inputs, context, and bias

Interfaces SHOULD accept reasonable input variants.

Interfaces SHOULD explain limits, normalization, and rejection.

Interfaces SHOULD produce consistent output.

Teams SHOULD challenge confirmation bias and exclusion.

Teams SHOULD research environments, devices, and prior experience.

Designs SHOULD consider people facing the greatest barriers from the outset.

## API design principles

Programming interfaces (APIs) SHOULD be evaluated for utility, simplicity, and
elegance.

A first call SHOULD require little setup.

APIs SHOULD preserve single responsibility.

Getters and setters SHOULD have distinct names.

Explicit property syntax is RECOMMENDED where supported.

## Visual rhythm and text

Related elements SHOULD be aligned.

A 12-column grid is RECOMMENDED.

Type, leading.

Spacing SHOULD use a common scale.

Gaps SHOULD adapt at breakpoints, with exceptions kept local.

High-contrast elements SHOULD be given more space.

Button padding can be twice as wide as tall.

Outer padding SHOULD at least match inner padding.

Inner radii SHOULD equal outer radii minus the gap.

One typeface is RECOMMENDED.

At most two SHOULD be used.

Body text SHOULD be left-aligned, 16 px or larger, with about 60–75 characters
per line and generous relative leading.

Large headings SHOULD be tightened.

One emphasis parameter SHOULD vary at a time.

Near-black and near-white SHOULD be tinted slightly.

Signature colors SHOULD vary in brightness.

Buttons MUST have the highest contrast.

There SHOULD be at most one primary action, with the strongest contrast.

Decoration SHOULD be subtle.

Overlapping backgrounds SHOULD differ by at most about 12% brightness in dark
themes and 7% in light themes.

Borders MUST contrast strongly on both sides.

In light themes, borders MUST be darker than all adjoining backgrounds.

Raised elements SHOULD be lightened, and larger shadows softened.

Busy backgrounds SHOULD be paired with plain foregrounds.

Interfaces SHOULD keep a consistent voice.

Labels and short messages SHOULD omit final periods.

Longer descriptions SHOULD use full prose.

Serious failures SHOULD use a sincere, direct tone.

## Designing AI experiences

Interfaces SHOULD disclose AI involvement.

Interfaces SHOULD help users verify plausible errors.

Interfaces SHOULD let users intervene before consequential actions.

Interfaces SHOULD handle delays and failures.

## User research

Researchers SHOULD plan questions, methods, participants, and success criteria.

Researchers MUST obtain informed consent.

Researchers SHOULD observe realistic tasks without guiding participants, and
structure interviews around key moments.

Diverse personas SHOULD be grounded in evidence.

Teams SHOULD periodically audit shipped interfaces for usability, accessibility,
performance, and content quality.

The audit SHOULD use these principles, TS-18 (Web GUIs) for the web, and the
stated goals as criteria.
