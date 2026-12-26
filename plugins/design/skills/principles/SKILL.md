---
name: principles
description: Use when building or reviewing any UI — applying layout/hierarchy and visual-consistency rules, choosing between drawer/dialog/inline patterns, or defining component states.
---

# UI Design Principles

Read the repo's `DESIGN-LANGUAGE.md` first when it has one. It is the source of truth for how the product looks and behaves, so it wins on any conflict, followed by the project's own design-system skill (component library, brand rules); this skill fills the gaps.

These topics are decided there and have no rule here: the copy, placement, and call to action of an empty state; capitalization; icons and colours for statuses and other fixed values; where the actions on an object go; and which container adds or changes data. When the repo has no rule for one of them, follow what its existing screens do and tell the user which rule is missing.

## The 9 principles

A build follows all nine. A review audits against all nine and names the principle each violation breaks.

1. **Consistency creates trust** — One visual language everywhere: cards, strips, panels, and dialogs share one skeleton, with constant font sizes, and spacing and padding on the design system's spacing scale (8px steps when it has none). Differentiate with subtle signals (color labels, column spans, tints), never different anatomy — structural variation reads as "different data".
2. **Hierarchy is the product** — Give what matters most visual dominance (size, position, color intensity); high-value items get real estate, low-value items compress. The user should know where to look within 2 seconds without reading anything.
3. **Show relationships, not just data** — Cross-link items via shared keys (IDs, dates, categories) so clicking one surfaces the connected items; the value is in the connections, not the parallel lists.
4. **Match interaction model to usage** — Use side panels to preserve context when users scan and click through items; reserve modals for genuine context switches. Fit the mechanic to how people actually work.
5. **Design for scanning** — Every tag, badge, score, and dot does clear, scannable work: scores as bars not bare numbers, types by color/width/position, sentiment by tint/icon. Fewer meaningful signals beat more ambiguous ones; design for peripheral vision first, focused reading second.
6. **Visual weight tracks data state** — Style each value by what the system knows (good/bad, live/stale). When a condition no longer holds, data has aged out, or an item is superseded, dim the entire container as a unit — don't just annotate with a label — so dead items stop competing with live ones for attention.
7. **Escalation proportional to severity** — Change the whole page shape across tiers (info → warning → alarm) — banners, containers, content opacity — not just a status bar. High counts change banner shape (escalation rows, bulk actions, named callouts); 2 alerts must not look like 30.
8. **Group by decision entity** — Group by the thing you act on (entity, customer, issue), not the event that generated the data (run, batch, date). N alerts for M entities = M collapsible rows; collapse repeats and surface what the grouping reveals (repeat count, source diversity, "4× this week") as insight.
9. **Every drill-down needs a CTA** — Every expanded row or section carries at least one primary action (dismiss, act, snooze) scoped to that content, not a generic page-level action. Information without a next step is a dead-end.

## Rules

- Differentiate cards via background tint, badge color, or icon color — never a left/top accent stripe (stripes fragment the visual grid).
- Stick to the defined type scale, because an off-scale size reads as a new level of hierarchy. If the size you want isn't in it, reach for a different element, not a one-off size.
- Keep live text at full-strength palette color; convey softness with a lighter or darker palette color, not transparency. The one sanctioned reduced-opacity use is whole-container dimming of stale/superseded items (principle 6) — dim the container as a unit, never individual text runs, and keep it above readable contrast.

## Conventions

- **Dates** — Display as `DD MMM YYYY` (e.g., "02 Feb 2026"), one format across the entire product so users never re-parse.
- **Numbers** — Keep currency, percent, and compact-number formatting consistent everywhere. In a table cell, render a null/missing value as a single placeholder character, never as "null", "N/A", or a blank cell; in a stacked layout such as a card, omit the missing field's line. Pluralize every count by its value, so 1 reads "1 member".
- **Long text** — Decide per field what a long value does. Wrap text that identifies something (names, titles in a detail view). Truncate secondary metadata at the end. Truncate in the middle when values differ at the end (file names, paths, emails sharing a domain). Clamp multi-line previews in cards to a fixed line count. Numbers, amounts, dates, and anything the user compares keep their full value on screen. A truncated value is readable in full in its detail view or drawer, following the tooltip rule in [references/interaction-patterns.md](references/interaction-patterns.md). To stress a surface with worst-case data, use the `design:break-ui` skill.

## Component states

- **Empty** — Every surface that can be empty shows an explicit empty state, written as `DESIGN-LANGUAGE.md` says. For scheduled data, include timing context ("runs at 7 AM on weekdays"). Large surfaces use an illustration; small ones an icon + one line of copy.
- **Error** — Every data-fetching surface shows the error and a retry path; keep any section header visible above the error so the user knows where it failed.
- **Loading** — Every async operation has visible feedback. Mutations disable the trigger and show progress on it (spinner or gerund label like "Saving…"). Queries use skeletons that match the eventual layout (same heights, gaps, padding), not a bare page-level spinner.

## References

- When choosing between a side panel/drawer and a modal/dialog — sizing, content budgets, or the inspect-then-act chaining pattern — read [references/drawer-dialog.md](references/drawer-dialog.md).
- When building expand/collapse, progressive disclosure, confirmations for critical or reversible operations, toasts or other messages on a timer, or wiring up interactive cues (chevron placement, clickable affordances, metric info icons), read [references/interaction-patterns.md](references/interaction-patterns.md).
- When adding, changing, or reviewing any animation or transition, read [references/motion.md](references/motion.md).
- When the UI ships to phones, read [references/touch.md](references/touch.md).

## Auditing an existing UI

When reviewing a UI for visual consistency, cover each area below:

- **The design language** — test the UI against every rule in the repo's `DESIGN-LANGUAGE.md`, when it has one.
- **The 9 principles** — test the UI against each.
- **Rules** — scan for accent stripes, off-scale font sizes, and text-opacity softening; record each occurrence with its location.
- **Component states** — confirm every async, empty, and error surface has its state handled.
- **Conventions** — verify dates, numbers, and long text against the rules above.
- **Interaction, motion, and containers** — confirm cues match [references/interaction-patterns.md](references/interaction-patterns.md), container choices match [references/drawer-dialog.md](references/drawer-dialog.md), motion matches [references/motion.md](references/motion.md), and, when the UI ships to phones, touch behavior matches [references/touch.md](references/touch.md).

The audit is done when every area above is covered and every violation is listed with a file/location and the rule it breaks, ordered so the ones that do the most damage to the user come first: a hierarchy failure leads, a casing slip trails. Every listed violation was seen at its location, not inferred from a pattern elsewhere. A deviation the project's own design system documents as a chosen exception is noted as such and kept out of the list, since that system wins on conflicts.
