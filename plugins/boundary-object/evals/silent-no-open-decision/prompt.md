---
max_turns: 6
runs: 2
tags: [trigger, a1]
allowed_tools: [Read, Glob, Grep, Skill]
---

Plan this change for me. I will approve the plan before you start any work.

Add a health-check endpoint to the orders service: GET /healthz returns 200 with the body {"status":"ok"} and does not touch the database. Put the handler next to the other handlers, add one test, and add the route to the README. Everything is decided.
