---
name: decision-page
description: Use in any mode, plan mode or not, whenever you are planning a change or about to write a plan for approval, when at least one open decision passes BOTH tests - (1) text cannot carry it, because it has to be seen, felt, or counted across many places, or because a term is being used two ways; and (2) a wrong choice is costly to reverse. A decision the user has not made is still open when you have a clear recommendation: the recommendation goes on the page and does not replace the user's choice. Builds one review page that shows each such decision with evidence and consequences, reads the reviewer's choices back from the page, and writes the decision log into the plan. When the open decisions are about the words of a document (a README, a spec, a policy, a prompt, copy), the boundary object is a Claude doc instead of a page: each proposed change is a suggested edit, and each question is a comment from Claude on the words it is about. Do NOT use when the plan has no open decision, when every open decision is a plain preference that a multiple-choice question handles, or when the change is quick to redo. Also use when the user asks for a boundary object, a review page, or a decision page for a plan.
---

# decision-page

Plan mode ends in a wall of Markdown and a yes or no. For the plans that deserve it, you replace that with one page built for the reviewer: each open decision shown with evidence and consequences, in the form that makes it quickest to judge. The page is a jig. It is thrown away once the decisions are made. The decision log is kept.

Most plans do not need a page. The first step exists to say so and stop.

## Which mode this runs in

This skill fires in any mode. Steps 1 to 6 run outside plan mode, because plan mode forbids writing the page file. Step 7 enters plan mode, once the decisions are settled, to write the plan and get it approved.

Until the reviewer approves that plan, change nothing in the user's project. The only things you write are the page file in a scratch location and spike code on separate git worktrees. Nothing but this instruction stops you, so hold to it.

## The eight steps

### 1. Check

Apply the trigger test to every open decision in the plan:

1. Text cannot carry it. It has to be seen, felt, or counted across many places, or a term is being used two ways, or it is a set of changes to the words of a document that the reviewer must read in place to judge.
2. A wrong choice is costly to reverse.

A page is warranted only if at least one decision passes both. Say the result in one line, with the reason, for example: "No page: both open decisions are plain preferences" or "Page warranted: the retry strategy is a count across 60 call sites and costly to move later."

If no page is warranted, ask any open decisions with AskUserQuestion and stop using this skill.

Then choose the boundary object. If the decisions that pass are about the words of one document, the reviewer judges them best in the document itself, so use a Claude doc and follow "The doc route" below instead of steps 3 to 8. A plan that describes each wording change in prose, or a page that quotes it, makes the reviewer rebuild the text in their head. If only some decisions are about the words, build the page for the others and the doc for the words, and give the reviewer both links.

If a page or a doc is warranted and the session is in plan mode, do not build it there. Tell the reviewer in one line, for example: "This plan needs a review page, and I can only build one outside plan mode. Please switch out of plan mode (Shift+Tab) and tell me when you have. I will not change the project until you approve the plan." Then wait. Do not call ExitPlanMode to get out: its prompt is the approval of a plan, and there is no plan yet.

### 2. Frame

- List the open decisions. Keep at most five for the page: the ones that pass both tests come first.
- Ask plain preferences with AskUserQuestion. Keep each answer: it goes on the page under "Asked plainly" and into the event list (step 6).
- List every call you made alone, with its reason.
- List every option you considered and dropped, with its reason.
- If a decision binds people who were not asked, note who.

### 3. Gather evidence

Evidence beats prediction.

- Where an option can be tested, build up to three options per decision in parallel, each on its own git worktree, and report measured results. Give each spike a time cap before it starts, and stop it at the cap.
- Before a spike spends real money, stop and ask the reviewer for a cap. Real money means API tokens or any paid third-party service. Claude plan quota does not count. Suggest an estimate based on the workload, for example the number of calls times the price of each. Do not start the spike until the reviewer has agreed a cap, and stop the spike at the cap.
- Where an option cannot be tested, use read-only evidence (counts, call-site maps, documentation) and label it a prediction.
- Tag every piece of evidence: `ran` only for something you ran, `docs` for something you read in documentation, `untested` for something nobody has tried.
- Anything a spike produces is shown as evidence on the page or cut.

### 4. Build the jig

Pick a form for each decision from this table. It is a list of examples, not a taxonomy, and forms may be combined.

| The decision is about | Form | Example |
|---|---|---|
| How much or how many, across many places | Comparison report with counts | Retry strategy over 60 call sites; cost or latency per option |
| Feel or appearance | Tuner | Slider for animation speed and easing |
| Behaviour over time | State explorer | Video player states and transitions |
| A visible change | Before and after board | Screenshots of every affected screen |
| A term used two ways | Side-by-side diagram | Where two meanings of "deep link" collide |
| Structure | Architecture sketch with the change marked | Which services a new queue touches |
| None of these | No jig | A plain question |

**Choose the medium that saves the reviewer the most time.** Words are often not it. The page is a web page, so the whole of HTML is available, and you should use whatever part of it lets the reviewer judge the decision fastest:

- counts and sizes: bars, dots or a chart drawn to one scale, in HTML, inline SVG or canvas;
- a sequence or a failure path: a flow, a timeline, or an animation the reviewer can play and scrub;
- structure: a diagram with the change marked, and a toggle between before and after;
- feel: a live control (a slider, a toggle, a draggable handle) wired to a working copy of the thing;
- behaviour over time: a state machine the reviewer can click through;
- a visible change: real screenshots side by side, or one over the other with a slider between them;
- motion, timing or easing: the motion itself, running, at each option's settings;
- anything spatial or physical: canvas, WebGL or a 3D scene, shaders included, when a flat picture would hide what matters;
- sound: audio the reviewer can play.

The test for each element is the same: would the reviewer decide faster and better with it than with a sentence. If yes, build it, however ambitious. If no, cut it. Every element serves a named decision. Do not decorate.

**How far to push.** Aim for a high data-to-ink ratio: every mark carries data, and nothing is there for looks. Show the whole thing, not a summary of it. If the decision is about 60 call sites, draw all 60, each as its own mark, grouped so the pattern shows. If it is about behaviour, draw the full state machine: every state, every labelled transition, and the events that cause them. If it is about structure, draw the real services, grouped by what they do, with the change marked. Charts as dense as a Sankey diagram, a chord diagram, a ridgeline plot, a timeline with lanes, an arc diagram, a network graph or a map are all in scope when the data has that shape. The slides in Maggie Appleton's "Planning with Agents" (https://maggieappleton.com/planning-agents) show the level: a video player state machine with its events table, and an architecture map with grouped regions. Three boxes joined by arrows, or three bars, is usually a sign that you summarised when you should have shown.

To cut ink: no chart borders, no background fills, no gridlines the reader does not need, no legend where a direct label fits, no 3D on flat data, no icon that repeats a word. Never let color be the only cue: pair it with shape, position or a label. The two example jigs in the template show this at a small scale.

Limits that hold whatever you build:

- Use a table only when the reviewer must look up exact values, and never as the default.
- A card that is all text is a sign that the decision did not need a page, or that the jig is missing.
- Show real data and real measurements. Draw everything in one picture to one scale, and label values directly.
- It must work at phone width, in light and dark themes (take colors from the template's tokens), and with reduced motion: an animation needs a still frame that carries the same information.
- A hosted page loads scripts only from cdnjs.cloudflare.com, cdn.jsdelivr.net/npm, unpkg.com, cdn.tailwindcss.com and code.jquery.com, each pinned to an exact version. Everything else, including images and data, is inline in the page.
- The consequences of each option, the record strip and the controls stay as the template has them. The jig changes; the record does not.

The template accepts any HTML, inline SVG or canvas inside a decision's `<template>` element. To run code for a jig (draw from data, wire a slider, start a canvas or WebGL scene), add a function for that decision to `JIG_SCRIPTS`. The template also styles two simple building blocks, `.bars` and `.flow`, and defines two chart colors, `--chart-1` and `--chart-2`, that stay distinct for color-blind readers in both themes.

A hosted page cannot call localhost. A tuner must carry its own copy of what it tunes.

Then build the page from `page-template.html` in this skill's folder:

1. Copy the template to a scratch location, for example the session's scratchpad directory. Do not write it into the user's project.
2. Change the `<title>` to a short name for this review.
3. Replace everything in the `PAGE` object. The comment above it describes each field. The content there now is an example.
4. For each decision that has a jig, add a `<template id="jig-DECISION_ID">` element, and a function in `JIG_SCRIPTS` if the jig needs code. Delete the example jigs and the example script.
5. Leave the engine script and the storage paths as they are.

Check the page against "What every page must have" below before you publish.

### 5. Publish

Publish the page as a Claude artifact with capabilities `{"db": {}, "user": {}}`. It is private to the reviewer until they share it. Do not start a local server.

Check that the session is watching the page for comments. Then give the reviewer the link and tell them, in the terminal, the same thing the page says: choose on the page, then send a comment to Claude from the page or say so in the terminal.

Then wait. If nothing comes back, keep waiting. Do not start the work, and do not proceed on your own recommendations.

### 6. Respond

You read the page when the reviewer sends you a comment from it, or tells you in the terminal to read it.

Read the page's storage with the artifact data tool:

| Path | Holds |
|---|---|
| `decisions/<decision id>` | `{status, option, note, at, by}`. `status` is `open`, `decided` or `deferred`. `option` is an option id, or `other` when the reviewer wrote their own answer, which is then in `note`. |
| `events` | One document per choice, deferral, reopening, question and settle. Append-only. `d` is the decision id, `all` for a settle, or `alone:<item id>` and `dropped:<item id>` for a questioned item. An `open` event on a decision that was already open is a note the reviewer attached. |
| `meta/settled` | `{at, by}`. `at` is null when the decisions are not settled. |
| `objections/<item id>` | `{on, at, by}`. `on` is true when the reviewer questions a call you made alone or an option you dropped. |

If a read returns a document with a version but an empty body, read it again with an output directory and read the saved file. This happens when the harness redacts the viewer id in `by`.

Read a decision again before you act on it. When you write to storage, pin the write to the version you read. If the write is refused because the version changed, read again and redo it.

Then act on what you read:

- **A choice.** Work that depends on it may continue in the plan.
- **A deferral.** The question is in `note`. Research it, add the answer to that decision's `answers` list in `PAGE`, and publish the page again to the same address. Tell the reviewer it is answered.
- **A reopened decision.** Everything built on the old choice is invalid. Stop using it, remove it from the plan, and say what you removed.
- **A written-in answer** (`option` is `other`). Turn it into a new option with its own consequences and evidence, publish the page again, and write the decision record so it points at the new option. Do not treat the note as settled until the reviewer has seen it as an option.
- **A questioned item.** It comes back as a decision. Add a card for it if the page has room under the limit of five, or ask it with AskUserQuestion.
- **A comment.** Treat its text as feedback on the page. Answer it in the thread or on the page.

Write each AskUserQuestion answer to the same event list, so there is one record of every decision in the session: add a document to `events` with `{d: "<the question>", status: "asked", option: null, note: "<the answer>", at: "<ISO time>", by: null}`. Also add it to `askedPlainly` in `PAGE` the next time you publish.

### 7. Finalize

Read the page's storage again. Do this every time, including when the reviewer has just told you they are finished.

- If any decision is `open` or `deferred`, or `meta/settled` has no time, say which decisions are outstanding and go back to waiting. Do not enter plan mode and do not start the work.
- Otherwise call EnterPlanMode. Write the plan into the plan file, built on the choices the reviewer made, with the decision log in it. Then call ExitPlanMode.

The decision log is a table with these columns, one row per decision and per plain question, in the order they were decided:

| When | Decision | What | Note | By |
|---|---|---|---|---|

`When` is the time in UTC. `Decision` is the question. `What` is the chosen option's label, or the written-in answer. `By` is the reviewer's name for a human choice, or "Claude" for a call you made alone. Put the calls you made alone, and any the reviewer questioned, under the table. The plan file is the durable record: a resumed session must be able to recover every decision from it without the page.

The page offers "decisions settled". That is not approval of the plan. Claude Code's own plan prompt is the only approval.

If a decision is reopened after the log is written, the log is stale. Go back to step 6. If the plan was already approved and work has started, stop the work that rests on that decision first.

### 8. Dispose

Once the plan holds the log, the page has done its job. Ask the reviewer whether to delete it or keep it to share. If you find yourself building the same jig form a second time, save it in this skill's folder as a worked example.

## The doc route

Use this route when the decisions are about the words of a document. The doc is the jig: the reviewer reads the text as it will read, and decides each change where it sits. The rules of this skill still hold. Change nothing in the user's project until the reviewer approves the plan, and keep the decision log in the plan.

1. **Load the docs instructions.** Load the docs skill, or call the Claude Docs `guide` tool, before any docs call. Read its guidance on suggestions and comments.
2. **Put the current text in a doc.** If the text is already in a Claude doc, use that doc. Otherwise create a doc that holds the text as it reads now, as plain content, not as suggestions. Copy it from the file; do not change the file.
3. **Lay each change as a suggested edit.** One suggestion per change, so the reviewer accepts or rejects each one alone. Quote only the words that change. Where a change needs a reason or evidence, reply on that suggestion with it, in one or two sentences, and with the option you dropped if there was one.
4. **Ask each question as a comment.** Where you need the reviewer's answer before you can propose words (what a term means, which of two readings is right, whether a section stays), add a comment from Claude on the words it is about, with the question and, if you have one, your recommendation and its reason. Do not guess the words and suggest them instead.
5. **Hand it over.** Open the doc for the reviewer. Tell them in the terminal: accept or reject each suggested edit on its card, answer each question in its thread, and say in the terminal when they are finished. In the same message, list the calls you made alone and the options you dropped, each with its reason, so the reviewer can question them there. Then wait. Do not start the work.
6. **Respond.** When the reviewer sends you a comment from the doc, or tells you to read it, read the open suggestions and the comment threads.
   - A suggestion that is no longer open was accepted or rejected. The doc does not say which, by whom, or when. Read the words: if the new words stand, it was accepted; if the old words stand, it was rejected. Say that this is inferred.
   - A reply on a suggestion is a question or a deferral. Answer it in that thread. If the answer changes the words, propose a new suggestion and withdraw yours.
   - An answer to a question is a decision. Turn it into a suggested edit, and leave the reviewer to accept it.
   - Words the reviewer typed in place of yours are a written-in answer. Treat them as their choice.
7. **Finalize.** Read the doc again. If any suggestion is open, or any question has no answer, say which and go back to waiting. Otherwise call EnterPlanMode and write the plan. The plan copies the doc's final text into the project file, and holds the decision log in the same table as step 7, one row per suggestion and per question. `When` is the time you read the outcome, `By` is the reviewer, and the `Note` says that the outcome was inferred from the words. Then call ExitPlanMode.
8. **Dispose.** Once the plan is approved and the text is in the project, ask the reviewer whether to delete the doc or keep it.

## What every page must have

The template gives you the structure. You supply the content. Check each item before you publish.

- **First screen:** the title, one line of lede, then the first question. Nothing else sits above the first decision. Who the page is for, why a page was warranted, the way back, who built it, who else it binds and its lifespan go in the closed "About this page" row.
- **Progress bar:** pinned, one dot per decision.
- **Decision card**, the same structure every time:
  - the question as the heading, the largest type on the page, and one line on why it matters;
  - one status line: what the plan assumes while undecided, and the record (Choice / By / When) once decided;
  - two to four options, each with its consequences visible and its evidence in a fold-out;
  - on the recommended option, the reason and what would change it;
  - a fold-out with the plan text this decision changes, as it currently reads;
  - the "Write in or defer" control, and reopen once decided.
- **Settle control**, directly after the decisions.
- **Decided without you** and **options dropped:** two plain lists, each item with its reason and a "Question this" control.
- **The record,** in one closed row: the decision log, with the plain questions as rows of it, and the record as you read it and as a later reader gets it.
- **Fallback:** if a save fails, the page says so and offers the choices as text to paste. If the reviewer pastes that text into the terminal, treat it as their decisions.

Keep the page quiet. Do not add a heading, a label, a box or a paragraph that explains the page: if a label needs explaining, rename it. Show each status once. Grey is for text that is truly secondary.

Design limits: phone width first. The page is one column at every width, up to 960 pixels wide. Five type sizes at most. No uppercase tracked labels. Nothing collapsed that the reviewer needs in order to decide. Evidence collapsed. The question outranks its options.

## Rules

- Reader attention is the budget. At most five decisions per page.
- Every element serves a named decision, or it is cut.
- Evidence beats prediction.
- No forced answers. Deferring with a question is a full move.
- Decisions can be reopened. History is appended, never overwritten.
- Every decision records who made it, human or agent, and when.
- The decision record is the fixed core: question, options, choice, who, when. The form of the page may change with every decision. The record may not.
- The page carries what a decision needs and no more. It does not narrate your reasoning.
- A recommendation states its reason and what would change it.
- The reader can write in an answer you did not offer.
- Calls you made alone, and options you dropped, are listed and can be questioned.
- A decision that binds people who were not asked says so.
- The page is written in one voice for the agent: "Claude", third person.
- The page carries no secrets or credentials.
