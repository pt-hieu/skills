# Interaction Patterns

## Every Interactive Element Looks Interactive

Every interactive element shows that it is interactive, because a control found only by accident is one most users never find.

- Clickable → cursor change + a visual cue (underline, button style, hover state).
- Expandable → a visible toggle or chevron.
- Data users compare across rows belongs in visible columns, not tooltips.
- Tooltips are for definitions only — never for primary data values.

## Critical Operations

Destructive or irreversible actions (delete, exit position, cancel order) require explicit confirmation before they execute, because nothing catches a slip afterwards.

A reversible action (archive, hide, mark as read) runs at once and offers undo on the affected item itself: the row shows "Archived · Undo" in place. A confirmation dialog in front of every action trains people to click through it, which spends the attention the irreversible ones need.

A destructive action on a control the user reaches often can confirm by holding in place of a dialog. While held, the control fills at a slow, steady pace and commits when full; on release before then, it snaps back at the system's fastest duration. The slow fill gives the user time to decide, and the fast release shows the interface responding.

Distilled from Emil Kowalski's [`apple-design`](https://github.com/emilkowalski/skills/tree/main/skills/apple-design) and [`emil-design-eng`](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) skills (MIT License).

## Messages That Dismiss Themselves

A toast or any message on a timer pauses that timer while the tab is hidden and while the pointer rests on it, so every message stays until the user has had the chance to read it. Distilled from Emil Kowalski's [`emil-design-eng`](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) skill (MIT License).

## Progressive Disclosure

Dense surfaces deliver value at a glance. Long supplementary text — interpretation, secondary analysis — is collapsed by default and revealed via a toggle. Never wall the primary content with paragraphs.

## Expand / Collapse

- The chevron sits to the left of the title, so the toggles in a stack line up whatever the title length; it rotates 90° on open.
- Expanded content is a seamless extension of its parent — same background, thin divider, indented past the chevron.
- The title row is the trigger, with no separate "Show / Hide" text, because the whole row is a larger target and the chevron already says it expands.

## Iconography

Use one icon family across the entire product. Mixed icon sets read as inconsistency.

## Metric Definitions

When a metric needs explanation, attach a small info icon next to the label with a tooltip definition. Use this for metric meaning only — never for the metric value itself.
