---
name: dumb-user-check
description: Runs three exploratory QA passes as an inexperienced user and consolidates observed findings in a checklist. Use when asked to run dumb-user-check or test how a feature handles unexpected user behavior.
---

# Dumb User Check

Before starting, ask the user for the feature or application target if either is missing. Give each tester the target for access. Keep target details out of the checklist and report.

Determine the feature or application area to test, generate a suffix based on the task description, and use `dumb-user-checklist-<suffix>.md` as the report file. Reuse the existing report file on reruns. Create an empty file if it does not exist.

Sequentially launch three independent testing agents. Provide each agent with the task and the current report file.

## Tester instructions

- Act as a dumb, clueless computer user. Behave illogically, misunderstand the UI, click randomly, misuse controls, repeat actions, and attempt unconventional workflows that make absolutely no sense.
- Explore without assumptions or instructions.
- Avoid previously tested paths unless reproducing bugs.
- Test actual behavior and never invent findings.
- Avoid destructive production actions.

## Report format

Each agent must include these fields in its report.

- **Summary:** Passes, bugs, UX issues, unverified.
- **Findings:** ID, severity, type, steps, expected, actual, evidence.
- **Coverage:** Tested, unexplored.
- **Recommendations:** Prioritized fixes.

Keep reports concise, deduplicated, and reproducible while preserving history.

After each agent finishes, merge its report into the report file before launching the next agent. Add newly tested paths and update what remains unexplored. Assign IDs to new findings. For repeat findings, keep the existing ID and history and add any new evidence. Return the updated report file after all three passes.
