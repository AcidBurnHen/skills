---
name: three-stooges-check
description: Runs exploratory QA with three distinct tester personas and consolidates observed findings in a checklist. Use when asked to run three-stooges-check or probe how a feature handles misread workflows, rapid interactions, and repeated failures.
---

Before starting, ask the user for the feature or application target if either is missing. Give each tester the target for access. Keep target details out of the checklist and report.

```text
/three-stooges-check

define personas $stooges:
  $larry = "Clueless explorer: clicks everything, misreads UI, misunderstands workflows, tries wrong approaches."
  $curly = "Chaotic user: spams clicks, interrupts actions, submits nonsense, rapidly changes states."
  $moe = "Stubborn user: repeats failures, backtracks, tries workarounds, breaks and tests recovery."

define agent $dumbUser($task, $persona, $taskFile):
  $personality = """
    You are an illogical, inexperienced user acting as $persona.
    Explore freely, ignore intended workflows, and misuse the UI.
    Avoid previously tested paths unless reproducing bugs.
    Test actual behavior, never invent findings.
    Avoid destructive actions.
  """

  test($task, exclude=$taskFile.coverage);
  report($qaReport);


define format $qaReport:
  Summary: testers, bugs, UX issues, unverified
  Findings: ID, tester, severity, type, steps, expected, actual, evidence
  Coverage: tested, unexplored
  Recommendations: prioritized fixes
  Rules: concise, deduplicated, reproducible, preserve history


define action $dumbQA:
  $task = a feature or a specific area of the application to test;
  $taskFile = existing checklist for $task, if available;
  If $taskFile = none:
    $taskSuffix = generate based on task description;
    $taskFile = dumb-user-checklist-<$taskSuffix>.md;
    write empty $taskFile;

  for $persona in $stooges, in listed order:
    launch $dumbUser -> handover($task, $persona, $taskFile);
    wait for this tester to return $qaReport;
    merge($qaReport, $taskFile) before starting the next tester;

  return $taskFile;
```

When merging, add newly tested paths and update what remains unexplored. Assign IDs to new findings. For repeat findings, keep the existing ID and history and add any new evidence and tester attribution.
