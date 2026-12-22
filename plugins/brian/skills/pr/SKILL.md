---
name: pr
description: "Use when writing or updating a pull request description."
---

# PR

`pr` writes a description that lets the reviewer decide whether to merge: what changed at a glance, the evidence that it works, and what merging puts at risk.

## The description

```markdown
## Summary

<the smallest view of the change, beside the sentence it supports>

## Evidence

- **Before:** <screenshot, output, or failing test>
  **After:** <screenshot, output, or passing test>

## Merge Danger

**Door:** <one-way or two-way>, <why, when it is not obvious>

**Blast radius:** <what could break, and for whom>
```

Start at the first heading and keep the prose brief, because the reviewer reads this before the diff. Use the terms in the repo's `GLOSSARY.md` when it has one. When a caller such as `brian:autopilot` hands over content of its own, include all of it, placed where the caller says.

**Summary.** The view table in `${CLAUDE_PLUGIN_ROOT}/skills/show-me/SKILL.md` matches each kind of point to a view. Every view there works except the HTML file, which a PR description cannot hold. Most PRs change something that already exists, so a `diff` block shaped like the topic is often the clearest. Keep only the calls, files, props, and states the change touches.

**Evidence.** Show the behavior before and after. Use screenshots for a visual change when the app can run, and otherwise the test that failed and now passes, or the command and its output. Everything shown comes from a real run. Where one side was never captured or a check was not run, say so in its place, because the reviewer treats this section as proof.

**Merge Danger.** A two-way door can be undone by reverting the PR. A one-way door cannot: a destructive migration, deleted data, a published API, a message already sent. The blast radius covers everything the change can reach, such as other consumers of the code, stored data, layout, and mobile screens.

## Verify

- All three sections are present, and the Summary has a view.
- Every screenshot, test, and output under Evidence came from a run of this change or of the code before it, and every gap is named.
- The description matches the final diff, with no trace of an approach the branch dropped.

---

Distilled from [mattpocock/skills · pr](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md) by Matt Pocock (MIT License), whose Summary section draws on [humanlayer/skills · show-me](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) by Dex Horthy.
