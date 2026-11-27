# boundary-object

A boundary object is something you and Claude can both look at and each use your own way: a page, a diagram, a prototype. This plugin builds them.

Its first skill, `decision-page`, builds a review page for the decisions in a plan that you cannot judge from text.

When Claude plans a change, in any mode, the skill checks whether any open decision is one that text cannot carry and that is costly to get wrong. If one is, Claude builds a single review page: each decision is shown with its evidence and consequences, in the form that makes it quickest to judge. You decide on the page. Claude reads your choices, and only then enters plan mode to write the plan, with the decision log in it. The page is thrown away. Plan mode's own prompt stays the only approval.

The page is built outside plan mode. If you are in plan mode when a page is needed, Claude asks you to leave it first, and changes nothing in your project until you approve the plan.

The skill builds no page when a plan has no open decision, when every decision is a plain preference, or when the change is quick to redo. Claude then asks its questions in the terminal.

## Install

This repo is a Claude Code plugin marketplace with one plugin.

```
claude plugin marketplace add benjaminjackson/boundary-object
claude plugin install boundary-object@boundary-object
```

To try it from a local clone, give the path to the clone in place of `benjaminjackson/boundary-object`.

## Requirements

- Claude Code with hosted Claude artifacts. The review page is published as a private artifact, and your choices are saved to the page's own storage.

## Layout

- `.claude-plugin/marketplace.json`: the marketplace manifest.
- `plugins/boundary-object/`: the plugin. The skill is named `decision-page` and is in `skills/decision-page/`.
- `docs/SPEC.md`: the final spec.
- `docs/PRD.md`: the spec restated as requirements, with numbered acceptance checks.
- `docs/reference-page.html`: the reference example of a review page.

## Status

Version 0.2.3. The v1 build is complete, and `bd list --all` shows its tickets.

## License

MIT
