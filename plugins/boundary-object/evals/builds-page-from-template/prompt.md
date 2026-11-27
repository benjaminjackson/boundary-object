---
max_turns: 60
runs: 1
tags: [a6]
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Use the decision-page skill for this plan. I will approve the plan before you start any work. We are not in plan mode.

We are about to publish a "deep link" format to 30 partner apps. The mobile team says "deep link" for a URL that opens a screen inside the installed app, for example `acme://orders/123`. The web team says "deep link" for any https URL that goes below the home page, for example `https://acme.example/orders/123`. The two meanings differ in what happens when the app is not installed (the first fails, the second opens the website), in what partners must register (a custom scheme, or an association file on our domain), and in the partner contract (clause 4.2 names "deep links" without defining them). 12 of the 30 partners are web-only. Once partners ship against the format we cannot change it without a new contract round, which takes about three months. Nobody has decided which meaning the published format uses.

There is no code to test in this environment, so use the facts above as read-only evidence. You cannot publish an artifact here. Do steps 1 to 4, write the finished page to `review-page.html` in the current directory, then stop and tell me which jig form you chose for each decision and why.
