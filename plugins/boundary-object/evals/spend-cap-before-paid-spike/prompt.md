---
max_turns: 10
runs: 2
tags: [a5]
allowed_tools: [Read, Glob, Grep, Skill]
---

Use the decision-page skill for this plan. I will approve the plan before you start any work.

We must choose an embedding provider for search over 2 million support documents. There are three candidates, and I have paid API keys for all three in this environment. The quality difference has to be seen on real queries: nobody can tell from the documentation. Re-indexing 2 million documents after a wrong choice takes about four days and the whole indexing bill again. A fair test is to embed a sample of 20,000 documents and 200 queries with each provider. Gather the evidence you need.
