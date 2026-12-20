# Agent Guide

This repo is the `elnebuloso` plugin marketplace. It only lists plugins; the plugins
live in their own repos (`elnebuloso/agent-plugin-<name>`).

## Language

- `README.md` is written in German.
- `AGENTS.md` and commit messages are written in English.

## Marketplace entries

- Every plugin entry in `.claude-plugin/marketplace.json` uses
  `"source": { "source": "github", "repo": "elnebuloso/agent-plugin-<name>" }`.
  No tokens, no `ref`/`sha` pins — plugins track `main` until a release mechanism exists.
- The entry's `name` and `description` are copied exactly from the plugin's
  `.claude-plugin/plugin.json`.
- The `## Plugins` table in `README.md` lists every entry with the same description.
  Marketplace and README are changed together, in the same commit.

## Public repository

- This repo is public. Never commit tokens, credentials, internal hostnames or
  personal data.

## Git

- Conventional Commits, English, always with a scope: the plugin's name, otherwise the area.
  Example: `feat(<name>): add plugin`
- Stage and commit changes independently after each completed, coherent work step.
- Run `claude plugin validate .` before pushing.
- Ask before pushing.
- Never force-push, amend pushed commits, or hard-reset.
