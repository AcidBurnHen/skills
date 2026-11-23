# Maintainer's Toolkit

Agent skills for analysis, bug hunting, exploratory QA, and software maintenance.

![Maintainer's Toolkit banner with teal accents and an anime-inspired code reviewer](docs/assets/maintainers-toolkit.png)

Each skill is a small, self-contained `SKILL.md`. Install only the workflows you need, and use them from your coding agent inside the project you want to work on.

## Install

From the project where you want the skills available, run:

```bash
npx skills@latest add AcidBurnHen/skills
```

The CLI will let you choose which skills and agents to install. For a specific choice, pass the skill name and agent:

```bash
npx skills@latest add AcidBurnHen/skills --skill bug-hunt --agent codex
```

Repeat `--skill` when you want to install more than one specific skill:

```bash
npx skills@latest add AcidBurnHen/skills \
  --skill bug-hunt \
  --skill performance-audit \
  --agent codex
```

The CLI installs skills for the selected agent in the current project. For Codex, project skills live under `.agents/skills/`. See the [skills CLI documentation](https://skills.sh/docs/cli) for agent choices and installation options.

After installation, ask your agent to use the skill by name, for example: “Use `bug-hunt` to inspect the request validation flow.” Invocation syntax varies by agent.

## Choose a skill

| Skill | Use it to | Main deliverable |
| --- | --- | --- |
| `bug-hunt` | Investigate a reported issue or inspect a risky code path | Report-only findings with status, relevance, and proposed fixes with impact scores |
| [`dumb-user-check`](skills/dumb-user-check/SKILL.md) | Run three exploratory QA passes as an inexperienced user | A task checklist with findings, evidence, coverage, and prioritized fixes |
| [`three-stooges-check`](skills/three-stooges-check/SKILL.md) | Explore a feature as Larry, Curly, and Moe, each with a distinct testing style | A task checklist with findings attributed to testers, evidence, coverage, and prioritized fixes |
| `performance-audit` | Look for performance or optimization opportunities | Report-only findings with status, relevance, and proposed algorithm changes with impact scores |
| `improve-js-code-readability` | Make JavaScript code easier to scan and maintain | Readability changes following the supplied standards |
| `improve-ts-code-readability` | Improve TypeScript readability and typing | Readability and typing changes following the supplied standards |
| `modularize-css` | Find repeated styling and reusable classes | A file-by-file modular CSS plan scored for criticality, effort, complexity, and bug risk |
| `componentize-repo` | Survey a repository for shared frontend functionality | A scored plan for reusable component extractions |
| `componentize-component` | Review one file for component extraction opportunities | A file-focused plan that checks for existing components and includes scores |

### A simple selection guide

- **Want findings without code edits?** Start with `bug-hunt` or `performance-audit`.
- **Want to test a running feature?** Choose `dumb-user-check` for three general exploratory passes or `three-stooges-check` to probe misread workflows, rapid interactions, and recovery from repeated failures.
- **Want code cleaned up?** Choose the JavaScript or TypeScript readability skill.
- **Want to evaluate an extraction first?** Use `modularize-css`, `componentize-repo`, or `componentize-component`.

The audit skills explicitly ask for no implementation. The extraction skills ask for a scored plan so you can review the proposed boundaries before deciding what to build.

## How to use a skill

Name the skill, describe the task, and give the agent a useful scope such as a file, directory, feature, or reported symptom. You can use the examples below as prompts and replace the paths with your own:

| Skill | Example request |
| --- | --- |
| `bug-hunt` | “Use `bug-hunt` to inspect `src/api/auth` for potential issues. Report findings only; make no code changes.” |
| `dumb-user-check` | “Use `dumb-user-check` to explore onboarding at `<app-url>`.” |
| `three-stooges-check` | “Use `three-stooges-check` on the cart at `<app-url>` with test data.” |
| `performance-audit` | “Use `performance-audit` on `src/search` and identify useful algorithm changes. Do not implement them.” |
| `improve-js-code-readability` | “Use `improve-js-code-readability` on `src/legacy-client.js` and preserve behavior.” |
| `improve-ts-code-readability` | “Use `improve-ts-code-readability` on `src/features/accounts` and follow the existing type architecture.” |
| `modularize-css` | “Use `modularize-css` on `src/components` and return the shared-style plan with proposed module names and scores.” |
| `componentize-repo` | “Use `componentize-repo` to scan the frontend for shared functionality and return a scored extraction plan.” |
| `componentize-component` | “Use `componentize-component` on `src/screens/Account.tsx`. Check for existing components and return the scored plan.” |

The two audit skills are report-only. Readability skills are intended to make code changes. The CSS and componentization skills help map extraction opportunities into plans you can review.

For exploratory QA, supply the application target and the feature to test. Both workflows run testers one at a time and update the `dumb-user-checklist-<task-suffix>.md` after each pass. Reruns continue from the existing checklist, preserving coverage and finding IDs.

## How the collection is organized

```text
skills/
  <skill-id>/
    SKILL.md
docs/
  assets/
    maintainers-toolkit.png
README.md
```

`skills/<skill-id>/SKILL.md` is the canonical source for each skill. The collection has no runtime package dependencies or build step. Skills that ask for subagents work best with an agent that supports delegation.

## Updating an installation

Run the CLI update command from the project where you installed the skills:

```bash
npx skills@latest update
```

Review the resulting Git diff before keeping an update, especially if you have locally customized installed copies.

## Maintaining this repository

- Keep each skill in its own folder under `skills/`.
- Keep the folder name and the `name` in `SKILL.md` frontmatter aligned.
- When the collection changes, update the catalog in this README.
- Check what the CLI discovers from the repository root with:

  ```bash
  npx skills@latest add . --list
  ```

The source layout follows the Vercel Labs `skills` CLI convention. See the [CLI reference](https://github.com/vercel-labs/skills) for source discovery and command details.
