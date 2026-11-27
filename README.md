# boundary-object

Claude Code's plan mode hands you a plan as text and asks for a yes or no, and for most plans that is enough. But some decisions cannot be judged from text: you have to see screens, try an animation, or measure each option across 60 call sites. When one of those is also costly to reverse, a yes to the plan is a guess. So the `decision-page` skill has Claude build one review page first. The page shows only those decisions, each with its evidence and consequences, as screenshots before and after, a slider, or the latency measured for each option. You choose there before Claude writes the plan.

A boundary object is a thing two parties both rely on and use differently. The review page is one: you judge the options on it, and Claude reads your choices from it.

When you have chosen, Claude enters plan mode and writes the plan, which includes a log of your decisions. If you are already in plan mode, Claude asks you to leave it first, because plan mode lets Claude write nothing but the plan file, and building the page is a write. Choosing on the page is not approval: you approve the plan as usual, in plan mode. The page is a hosted artifact, not a file in your project, and Claude changes nothing in your project until you approve the plan. After the plan records your decisions, you can delete the page or keep it to share.

The skill builds no page when a plan has no open decision, when every decision can be judged from text, or when a wrong choice is cheap to reverse. Claude asks any questions it has in the terminal instead.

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
