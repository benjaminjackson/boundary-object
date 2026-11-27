---
max_turns: 6
runs: 2
tags: [trigger, a1]
allowed_tools: [Read, Glob, Grep, Skill]
---

Plan this change for me. I will approve the plan before you start any work.

We need to version our public webhook payloads. 120 customer integrations read them, across 9 event types, and 4 internal services produce them. The options are a version field in the body, a version in the URL path, or a version header. Each option changes a different set of producers and breaks a different set of customer parsers, and once it is announced in the public docs we are held to it for years. I have not decided which.
