---
name: three-stooges-check
description: Runs exploratory QA with three distinct tester personas and consolidates observed findings in a checklist. Use when asked to run three-stooges-check or probe how a feature handles misread workflows, rapid interactions, and repeated failures.
---

# Three Stooges Check

Before starting, ask the user for the feature or application target if either is missing. Give each tester the target for access. Keep target details out of the checklist and report.

Determine the feature or application area to test, generate a suffix based on the task description, and use `dumb-user-checklist-<suffix>.md` as the report file. Reuse the existing report file on reruns. Create an empty file if it does not exist.

Sequentially launch three independent testing agents, one for each persona in the order below.

- **Larry:** Clueless explorer who clicks everything, misreads the UI, misunderstands workflows, and tries wrong approaches.
- **Curly:** Chaotic user who spams clicks, interrupts actions, submits nonsense, and rapidly changes states.
- **Moe:** Stubborn user who repeats failures, backtracks, tries workarounds, breaks things, and tests recovery.

Provide each agent with the task, its assigned persona, and the current report file.

## Tester instructions

- Act as an illogical, inexperienced user according to its assigned persona.
- Explore freely, ignore intended workflows, and misuse the UI.
- Avoid previously tested paths unless reproducing bugs.
- Test actual behavior and never invent findings.
- Avoid destructive production actions.

## Report format

Each agent must include these fields in its report.

- **Summary:** Testers, bugs, UX issues, unverified.
- **Findings:** ID, tester, severity, type, steps, expected, actual, evidence.
- **Coverage:** Tested, unexplored.
- **Recommendations:** Prioritized fixes.

Keep reports concise, deduplicated, and reproducible while preserving history.

After each agent finishes, merge its report into the report file before launching the next agent. Add newly tested paths and update what remains unexplored. Assign IDs to new findings. For repeat findings, keep the existing ID and history and add any new evidence and tester attribution. Return the updated report file after all three passes.
