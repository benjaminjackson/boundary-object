# boundary-object: a Claude Code skill

Final spec. All decisions below were made by Benjamin on the review page and settled on 2026-11-26. The review page itself (`reference-page.html`, handed over with this file) is the reference example of what the skill produces. Where this spec and that page disagree, this spec wins and the page is a bug.

## 1. Purpose

Plan mode ends in a wall of Markdown and a yes or no. For the plans that deserve it, this skill replaces that with one page built for the reviewer: each open decision shown with evidence and consequences, in whatever form makes it quickest to judge. The page is a jig. It is thrown away once the decisions are made. The decision log is kept.

## 2. Decisions

| # | Question | Decision | By | When (UTC) |
|---|---|---|---|---|
| 1 | How do decisions travel from the page to the agent? | Comment, plus a check before exit | Benjamin | 17:10 |
| 2 | Where does the page render? | Hosted Claude artifact | Benjamin, in a page comment | 16:37 |
| 3 | What does finishing on the page mean? | The page settles decisions; plan mode's own prompt approves | Benjamin | 17:13 |
| 4 | When does the skill fire unasked? | Automatically, on a strict test | Benjamin | 17:13 |
| 5 | How much may the agent spend on evidence? | Spike what is testable, with a cap | Benjamin | 17:20 |
| 6 | Name | `boundary-object` (asked as a plain question) | Benjamin | 17:20 |

Note attached to decision 5, verbatim: "It should ask for caps before spending real money (not Claude quota, but API tokens or any other paid third-party API) and suggest reasonable estimates based on the workload".

One call the agent made alone was questioned: the set of jig forms. It was answered by two edits to the table in section 7 and a rule to revisit the forms after three real jigs.

## 3. When it fires

During planning, when at least one open decision passes both tests:

1. Text cannot carry it. It has to be seen, felt, or counted across many places, or a term is being used two ways.
2. A wrong choice is costly to reverse.

The first step is a self-check that may conclude no page is needed and hand the decisions to AskUserQuestion. The skill says in one line why a page is or is not warranted.

It stays out of the way when the plan has no open decision, when every decision is a plain preference, or when the change is quick to redo. Skill frontmatter has no "only in plan mode" field, so this test lives in the description and in step 1.

## 4. Lifecycle

1. **Check.** Apply the trigger test. State the result in one line.
2. **Frame.** List the open decisions. Keep at most five for the page. Route plain preferences to AskUserQuestion. List the calls the agent made alone and the options it dropped.
3. **Gather evidence.** Where an option can be tested, build up to three per decision in parallel on separate worktrees and report measured results. Each spike has a time cap. Before a spike spends real money (API tokens or a paid third-party service; Claude plan quota does not count), ask the reviewer for a cap and suggest an estimate based on the workload. Where an option cannot be tested, fall back to read-only evidence and label it a prediction.
4. **Build the jig.** Pick a form per decision from section 7 and build the page.
5. **Publish.** Publish the page as a Claude artifact, private to the reviewer until shared. Choices save to the page's own storage. No local server.
6. **Respond.** The agent reads the saved choices when the reviewer sends a comment from the page or says so in the terminal. A deferral gets researched and answered on the page. A reopened decision invalidates work built on the old choice. A written-in answer becomes a new option with its own evidence. If nothing comes back, the agent waits in plan mode. It does not proceed on its own recommendations.
7. **Finalize.** Before calling ExitPlanMode, read the page again. If a decision is open or deferred, stay in plan mode and say what is outstanding. Otherwise write the decision log into the plan file and exit. The page offers "decisions settled"; Claude Code's own plan prompt remains the only approval. The exit check is a skill instruction in v1.
8. **Dispose.** Once the plan holds the log, the page has done its job. Delete it or keep it to share. A form that a second page reuses is promoted to a template.

## 5. What every page must have

Taken from the reference page. Each item exists there and was reviewed.

- **Top block:** who the page is for and what each party does with it; why a page was warranted; the way back (what returns to the agent, by which channel, and what happens if nothing does).
- **Progress bar:** pinned, one dot per decision showing open, decided or deferred, and whether the set is settled.
- **Decision card**, the same structure every time:
  - the question as the card's heading, and one line on why it matters;
  - a fixed record strip: Choice / By / When, empty while undecided;
  - two to four options, each with its consequences in the open and a fold-out of evidence tagged `ran`, `docs` or `untested`, with the mix shown on the closed fold-out;
  - on the recommended option, the reason and what would change it;
  - a line saying what the spec or plan assumes while undecided;
  - a fold-out showing the plan text this decision changes, as it currently reads;
  - one "Write in or defer" control: use my own answer, defer and ask a question, or attach a note;
  - reopen, once decided.
- **Asked plainly:** answers to plain-preference questions, logged with the rest.
- **Settle control**, directly after the decisions. Any later change unsettles.
- **Decided without you:** every call the agent made alone, each with its reason and a "Question this" control; who built the page, who else it binds, and its lifespan.
- **Considered and dropped:** each dropped option, same card and control.
- **Other readings:** the record as the agent reads it, and the summary a later reader gets.
- **Decision log:** a table of When / Decision / What / Note / By.
- **Fallback:** if a save fails, say so and offer the choices as text to paste.

Design constraints that came out of two design crits: phone width first; five type sizes at most; no uppercase tracked labels; nothing collapsed that the reviewer needs in order to decide; evidence collapsed; the question outranks its options.

## 6. Rules

- Reader attention is the budget. At most five decisions per page.
- Every element serves a named decision, or it is cut.
- Evidence beats prediction.
- No forced answers. Deferring with a question is a full move.
- Decisions can be reopened. History is appended, never overwritten.
- Every decision records who made it, human or agent, and when.
- The decision record is the fixed core: question, options, choice, who, when. The form of the page may change with every decision. The record may not.
- The page carries what a decision needs and no more. It does not narrate the agent's reasoning.
- A standing answer can be saved, so the skill stops asking it.
- A recommendation states its reason and what would change it.
- The reader can write in an answer the agent did not offer.
- Calls the agent made alone, and options it dropped, are listed and can be questioned.
- A decision that binds people who were not asked says so.
- The page is written in one voice for the agent: "Claude", third person.

## 7. Jig forms

| The decision is about | Form | Example |
|---|---|---|
| How much or how many, across many places | Comparison report with counts | Retry strategy over 60 call sites; cost or latency per option |
| Feel or appearance | Tuner | Slider for animation speed and easing |
| Behaviour over time | State explorer | Video player states and transitions |
| A visible change | Before and after board | Screenshots of every affected screen |
| A term used two ways | Side-by-side diagram | Where two meanings of "deep link" collide |
| Structure | Architecture sketch with the change marked | Which services a new queue touches |
| None of these | No jig | A plain question |

This is an inventory of examples, not a taxonomy. Forms may be combined. Revisit after three real jigs. A hosted page cannot call localhost, so a tuner must carry its own copy of what it tunes until the localhost add-on exists.

## 8. Records

- The page's storage holds one record per decision: status (open, decided, deferred), chosen option or write-in, note, who, when.
- An append-only event list keeps every choice, deferral, reopening, question and settle.
- AskUserQuestion answers are written to the same list by the agent.
- At finalize the decisions are copied into the plan file. The plan is the durable record.
- The agent reads a decision again before acting on it and writes back only against the version it read.
- The page carries no secrets or credentials.

## 9. Packaging

One skill folder: `SKILL.md`, a page template derived from `reference-page.html`, and a worked example per jig form as they come to exist. No scripts and no hooks in v1.

Kept as a later add-on, not built now: a localhost server and watcher for jigs that must drive a running app, and a hook on ExitPlanMode to enforce the exit check. Both were prototyped and worked in scripted runs.

## 10. What is known and what is not

Ran in prototypes:
- A hosted page's comments reached an agent session, and the agent read the page's saved choices with a tool call. This was a cloud session, outside plan mode.
- A blocking ExitPlanMode hook and a Monitor-driven watcher both worked against a local server under curl.

Read in documentation, not tested:
- In Claude Code CLI, artifact comments pause in plan mode and need a Team or Enterprise plan.
- Subagents stay in plan mode, so spikes that write code may need a worktree-only phase outside it.
- A skill can declare hooks in frontmatter; they register when the skill is invoked.

Not tested at all:
- Publishing an artifact, saving a choice and receiving a comment from a Claude Code CLI session in plan mode.
- Whether agents choose a good jig form unprompted.

## 11. Build order

1. **Gate: the CLI spike.** In a real Claude Code CLI session in plan mode, publish a one-decision page, have the reviewer click a choice and send a comment, and record whether the agent receives the comment and can read the choice. This needs the reviewer present. Everything after it is blocked on the result.
   - If comments do not arrive in plan mode: test whether the agent can read saved choices on request from the terminal. If it can, the channel becomes "say so in the terminal" and the rest stands.
   - If the page cannot be published or read at all from the CLI: stop and report. The fallback is the localhost add-on, which is a different build.
2. Page template from the reference page, with the storage and fallback behaviour.
3. `SKILL.md`: description and trigger test, lifecycle, rules, forms table.
4. Evidence step: spikes on worktrees with time caps and the spending-cap prompt. Resolve the plan-mode question from section 10 first.
5. Exit check and decision log written to the plan file.
6. Evals from section 12.

## 12. Acceptance

- It stays silent on plans that do not need it. Test with ten plans, five of each kind.
- The reviewer decides from the page without opening the plan Markdown.
- No implementation proceeds on a decision that was reopened.
- A resumed session recovers every decision from the log.
- No spike spends real money without an agreed cap.
- A page built by the skill passes the checklist in section 5.

## 13. Sources

- Maggie Appleton, Planning with Agents: https://maggieappleton.com/planning-agents
- tldraw on disposable software: https://x.com/tldraw/status/2125903741408682051
- GitHub Next, Chopin (inspiration only; not to be copied): https://githubnext.com/projects/chopin/
- Wikipedia, Boundary object: https://en.wikipedia.org/wiki/Boundary_object
- Claude Code hooks reference: https://code.claude.com/docs/en/hooks
- Plannotator with Claude Code: https://docs.plannotator.ai/open-source/agents/claude-code