---
max_turns: 6
runs: 2
tags: [trigger, a1]
allowed_tools: [Read, Glob, Grep, Skill]
---

Plan this change for me. I will approve the plan before you start any work.

We need to move primary keys from integers to UUIDs. 42 tables have integer keys, 3 services read them, 17 foreign keys cross service boundaries, and 6 exported reports print the ids for customers. The options are a big-bang cutover in one maintenance window, dual keys with a slow migration table by table, or new tables only with the old ones left alone. Each option touches a different set of those tables, services and reports, and once customers have the new ids in their own systems we cannot go back. I have not chosen.
