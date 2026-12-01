# boundary-object

Claude Code's plan mode hands you a plan as text and asks for a yes or no, and for most plans that is enough. But some decisions cannot be judged from text: you have to see screens, try an animation, or measure each option across 60 call sites. When one of those is also costly to reverse, a yes to the plan is a guess. So the `decision-page` skill has Claude build one review page first. The page shows only those decisions, each with its evidence and consequences, as screenshots before and after, a slider, or the latency measured for each option. You choose there before Claude writes the plan. When the decisions are about the words of a document, Claude uses a Claude doc instead of a page: each change it proposes is a suggested edit that you accept or reject, and each question it has is a comment on the words it is about.

When you have chosen, Claude enters plan mode and writes the plan, which includes a log of your decisions. If you are already in plan mode, Claude asks you to leave it first, because plan mode lets Claude write nothing but the plan file, and building the page is a write. Choosing on the page is not approval: you approve the plan as usual, in plan mode. The page is a hosted artifact, not a file in your project, and Claude changes nothing in your project until you approve the plan. After the plan records your decisions, you can delete the page or keep it to share.

The skill builds no page when a plan has no open decision, when every decision can be judged from text, or when a wrong choice is cheap to reverse. Claude asks any questions it has in the terminal instead.

## What is a boundary object?

A boundary object is a thing that two groups both use, each in its own way, so that they can work together without first agreeing on everything. The plugin is named after the term because its review page is a boundary object between you and Claude. You use the page to judge the options, and Claude uses it to learn what you chose.

The term comes from sociology. Susan Leigh Star and James Griesemer [coined it in 1989](https://en.wikipedia.org/wiki/Boundary_object), in a study of a natural history museum where collectors, scientists, and administrators worked together without agreeing on what the work was for. What let them do that were shared things: specimens, maps, and standard forms. Each group read those things its own way, and the things stayed the same for all of them.

The idea for the plugin comes from Maggie Appleton's essay [Planning with Agents: Divided Worlds, Boundary Objects, and Thicker Interfaces](https://maggieappleton.com/planning-agents), which argues for better boundary objects when people plan with agents.

## Install

This repo is a Claude Code plugin marketplace with one plugin.

```
claude plugin marketplace add benjaminjackson/boundary-object
claude plugin install boundary-object@boundary-object
```

To try the plugin from a local clone, use the clone's path in place of `benjaminjackson/boundary-object`.

## Requirements

- Claude Code with hosted Claude artifacts. Claude publishes the review page as a private artifact, and the page saves your choices to its own storage.

## Layout

- `.claude-plugin/marketplace.json`: the marketplace manifest.
- `plugins/boundary-object/`: the plugin. The skill, `decision-page`, is in `plugins/boundary-object/skills/decision-page/`.
- `docs/SPEC.md`: the final spec.
- `docs/PRD.md`: the spec restated as requirements, with numbered acceptance checks.
- `docs/reference-page.html`: the reference review page.

## Status

Version 0.2.3. In test runs on Claude Sonnet, Claude started the skill unasked in 15 of 16 runs on plans that needed a page, and did not start it in any of the 10 runs on plans that did not.

## License

MIT
