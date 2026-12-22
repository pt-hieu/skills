# Skills marketplace

Brian's personal Claude Code skills marketplace. Each plugin lives under `plugins/<name>/` and is registered in `.claude-plugin/marketplace.json`.

## Authoring skills

Before writing or editing a skill, an agent, or a reference file, read `plugins/brian/skills/prompting/SKILL.md` and its `references/skills.md`.

`plugins/brian/skills/scrutinize/references/contract-audit.md` is the registry of literal tokens that one agent emits and another parses. Read it before adding, renaming, or deleting one, and follow its update rule in the same commit.

## Before committing

For every plugin the commit touches, in the same commit:

- **Versions.** Bump `version` in `plugins/<name>/.claude-plugin/plugin.json` and the matching plugin entry in `.claude-plugin/marketplace.json`. Bump the top-level `metadata.version` in `marketplace.json` whenever a plugin version or the marketplace itself changes.
- **Listings.** The top-level `README.md` table and the descriptions in `plugin.json` and `marketplace.json` list the skills under `plugins/<name>/skills/`, and the README names every agent under `plugins/<name>/agents/`.

## After pushing

Once a version bump is pushed, run `claude plugin update <name>` for each plugin it bumped (`claude plugin update brian`), because the installed copy stays on the old version until then. Tell Brian the new version applies after a restart.
