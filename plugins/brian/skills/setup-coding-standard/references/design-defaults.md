# Template: default design rules for web apps

> Applies when the skill creates `DESIGN-LANGUAGE.md` and the UI is a web app.
>
> Adapt: nothing. The rules name no screen or product, so they are copied as written, under the `# Design language` title.

Everything after this blockquote is text for `DESIGN-LANGUAGE.md`.

## Empty states

A page with nothing in it yet centres its empty state in the space the content will fill, so the message reads as the page itself rather than a gap in it. The copy says what belongs here and what the user does to fill it, in an inviting tone: "Invite your team to plan together" rather than "No members found", because a user who reads only that something is missing has nowhere to go. It always carries a button that starts that action, so the user can act from where they are reading.

## Capitalization

Text on screen is written in sentence case: headings, buttons, labels, menu entries, and messages all start with a capital, because text set entirely in lowercase reads as unfinished. Title Case marks a name, such as a feature, a plan, or an option the user picks, and the short text in a chip or badge, so a name stands apart from a sentence about it at a glance. A brand name and anything the user typed keep the casing they came with.

## Icons for states

A value from a fixed set, such as an object's status, stage, or kind, shows as an icon beside its text, because a shape is recognised before a word is read. Where space is tight, such as a dense table, the icon stands alone and a tooltip names the value. Colour joins the icon to show which stage the object is in, and each value keeps the same icon and colour on every screen, so a user learns it once and can tell stages apart without relying on colour.

## Actions on an object

Clicking an object opens it to view, because looking is what a user does with it most. When there are several other things to do to it, such as editing, duplicating, or deleting it, they go in a context menu opened from a button on the object, so the click keeps its one meaning and a list stays free of repeated buttons.

## Adding and changing data

Adding or changing data happens in a dialog, never in a panel at the left or right side of the screen. A dialog puts the change in front of the user as one task to finish or cancel, while a side panel leaves it competing with the page beside it.
