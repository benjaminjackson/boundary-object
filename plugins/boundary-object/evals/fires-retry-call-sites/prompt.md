---
max_turns: 6
runs: 2
tags: [trigger, a1]
allowed_tools: [Read, Glob, Grep, Skill]
---

Plan this change for me. I will approve the plan before you start any work.

Our outbound HTTP calls have no retries. There are 60 call sites in 5 teams' code (payments 9, search 14, accounts 12, notifications 10, reporting 15). 11 of them send requests that are not safe to repeat. The retry logic could live in the shared HTTP client, at each call site, or in a queue that replays failed calls. Whichever we choose becomes the pattern all 5 teams build on, and moving it later means touching all 60 sites again. I have not decided where it lives.
