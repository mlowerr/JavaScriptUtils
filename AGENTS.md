# Repository agent guidance

This repository currently contains lightweight browser-console JavaScript utilities.

## Scope and documentation

- Keep `README.md` as the single source of truth for script inventory and usage.
- Avoid duplicating detailed usage instructions inside individual script files unless required.

## Script conventions

- Scripts should be copy/paste-ready for DevTools Console execution.
- Prefer self-invoking functions to avoid leaking globals.
- Keep selectors and output fields easy to read and modify.

## When updating scripts

- Ensure README script descriptions still match behavior.
- If output columns or filtering rules change, update README notes in the same change.
