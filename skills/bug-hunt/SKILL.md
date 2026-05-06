---
name: bug-hunt
description: Explore the codebase for potential bugs and report proposed surgical fixes without making code changes.
---

Explore the codebase using subagents. Identify potential bugs, for each bug report back a proposed surgical fix.
No code changes, no implementation.
The bug report should include the following:

- Status (critical|high|mid|low)
- Relevance (0-10) -> How relevant the bug is to the reported issue.
  For proposed fix give impact score (0-10, how much the changed fix will impact other code and features in the repo
