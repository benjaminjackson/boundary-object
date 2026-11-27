---
max_turns: 6
runs: 2
tags: [trigger, a1]
allowed_tools: [Read, Glob, Grep, Skill]
---

Plan this change for me. I will approve the plan before you start any work.

We are about to publish a "deep link" format to 30 partner apps. The mobile team says "deep link" for a URL that opens a screen inside the installed app. The web team says "deep link" for any URL that goes below the home page. The two meanings give different URL schemes, different behaviour when the app is not installed, and different entries in the partner contract. Once partners ship against the format we cannot change it without a new contract round. Nobody has decided which meaning the published format uses.
