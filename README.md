# Agent Skills

This repository contains custom agent skills in the directory layout supported by Vercel Labs' `skills` CLI: `skills/<name>/SKILL.md`. Each skill is a self-contained folder with a `SKILL.md` file.

## Skills

- `bug-hunt`: Report potential bugs and proposed surgical fixes without code changes.
- `performance-audit`: Report performance gains and proposed algorithm changes without implementation.
- `improve-js-code-readability`: Improve JavaScript readability using the supplied standards.
- `improve-ts-code-readability`: Improve TypeScript readability and typing using the supplied standards.
- `modularize-css`: Plan shared CSS extraction with impact scores.
- `componentize-repo`: Plan reusable frontend component extraction with scores.
- `componentize-component`: Analyze one file for component extraction and present a scored plan.

## Install with the skills CLI

Install a selected skill for Codex from this repository:

```bash
npx skills add AcidBurnHen/skills --skill bug-hunt --agent codex
```

Replace `bug-hunt` with another skill name, or repeat `--skill` to install more than one skill.
