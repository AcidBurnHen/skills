---
name: performance-audit
description: Audit the codebase for performance and optimization gains, reporting algorithm changes without implementation.
---

Explore the codebase using subagents. Identify potential performance/optimization gains, for each gain report back the algorithm change.
No code changes, no implementation.
The performance audit should include the following:

- Status (critical|high|mid|low)
- Relevance (0-10) -> How relevant the bug is to the reported issue.
  For proposed algorithm change give an impact score (0-10, how much the changed algorithm will impact other code and features in the repo)
