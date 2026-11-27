# boundary-object: product requirements

Source: `docs/SPEC.md` (final, settled 2026-11-26) and `docs/reference-page.html`. This document restates the spec as requirements that can be built and checked. It makes no new decisions. Where it and the spec disagree, the spec wins. Each requirement names the spec section it comes from.

One item here is not in the spec: section 9.2, the plugin marketplace layout. Benjamin asked for it on 2026-11-26 when he started the build.

Updated on 2026-11-26 for spec decision 8: section 7 describes the simpler page.

Updated on 2026-11-26 for spec decision 7: the skill fires in any mode, the page is built and reviewed outside plan mode, and plan mode is entered only once the decisions are settled.

## 1. Problem

Plan mode in Claude Code ends with a long Markdown plan and a yes or no. Some plans hold decisions that text cannot carry: the reviewer has to see, feel or count something to judge it, and a wrong choice is costly to reverse. For those plans the reviewer either reads a wall of text or approves without really deciding. (Spec 1)

## 2. Product

A Claude Code skill named `boundary-object`. During planning it builds one page for the reviewer. The page shows each open decision with its evidence and consequences, in the form that makes it quickest to judge. The reviewer decides on the page. The agent reads the decisions, writes them into the plan, and the page is thrown away. The decision log is kept. (Spec 1, decision 6)

## 3. Users

- **The reviewer.** The person who approves the plan. They decide on the page and approve in Claude Code's own plan prompt.
- **The agent.** Claude, while it plans a change. It builds the page, gathers evidence, reads the decisions, and writes the log.
- **A later reader.** Someone who resumes the session or reads the plan afterwards. They get every decision from the log without the page.

## 4. Goals and non-goals

Goals:

- The reviewer decides from the page without opening the plan Markdown.
- The skill stays silent on plans that do not need it.
- Every decision has a record: question, options, choice, who, when.
- Evidence is measured where it can be, and labelled a prediction where it cannot.

Not in v1 (Spec 9):

- A localhost server and watcher for jigs that must drive a running app.
- A hook on ExitPlanMode that enforces the check in 6.7. In v1 that check is a skill instruction.
- Scripts or hooks of any kind in the skill folder.

## 5. Trigger

Source: Spec 3, decisions 4 and 7.

- 5.1 The skill fires without being asked, in any mode, while the agent plans a change, when at least one open decision passes both tests: text cannot carry it (it must be seen, felt, or counted across many places, or a term is used two ways), and a wrong choice is costly to reverse.
- 5.2 The first step is a self-check. It may conclude no page is needed and hand the decisions to AskUserQuestion.
- 5.3 The skill says in one line why a page is or is not warranted.
- 5.4 The skill does nothing when the plan has no open decision, when every decision is a plain preference, or when the change is quick to redo.
- 5.5 The test lives in the skill description and in step 1 of the lifecycle.
- 5.6 The page is built and reviewed outside plan mode. If the session is in plan mode when a page is warranted, the skill says so in one line and asks the reviewer to leave plan mode. It does not go on until they have.

## 6. Lifecycle

Source: Spec 4, decisions 1, 2, 3, 5 and 7.

- 6.1 **Check.** Apply the trigger test. State the result in one line. Apply 5.6. From here to 6.6 the agent changes nothing in the project. Spikes on separate worktrees are the only code it writes.
- 6.2 **Frame.** List the open decisions. Keep at most five for the page. Send plain preferences to AskUserQuestion. List the calls the agent made alone and the options it dropped.
- 6.3 **Gather evidence.** Where an option can be tested, build up to three per decision in parallel on separate worktrees and report measured results. Each spike has a time cap. Before a spike spends real money (API tokens or a paid third-party service; Claude plan quota does not count), ask the reviewer for a cap and suggest an estimate based on the workload. Where an option cannot be tested, use read-only evidence and label it a prediction.
- 6.4 **Build the jig.** Pick a form for each decision from section 8 and build the page.
- 6.5 **Publish.** Publish the page as a Claude artifact, private to the reviewer until shared. Choices save to the page's own storage. No local server.
- 6.6 **Respond.** The agent reads the saved choices when the reviewer sends a comment from the page or says so in the terminal. A deferral is researched and answered on the page. A reopened decision invalidates work built on the old choice. A written-in answer becomes a new option with its own evidence. If nothing comes back, the agent waits. It does not start the work, and it does not proceed on its own recommendations.
- 6.7 **Finalize.** Read the page again. If a decision is open or deferred, or the set is not settled, say what is outstanding and wait. Otherwise call EnterPlanMode, write the plan with the decision log into the plan file, and call ExitPlanMode. The page offers "decisions settled". Claude Code's own plan prompt is the only approval.
- 6.8 **Dispose.** Once the plan holds the log, delete the page or keep it to share. A form that a second page reuses is promoted to a template.

## 7. The page

Source: Spec 5 and 6, decision 8. The page template in the skill folder is the worked example. Every page the skill builds has all of the following.

- 7.1 **First screen and "About this page".** The title, one line of lede, then the first question. Nothing else sits above the first decision. One closed row under the lede holds: who the page is for and what each party does with it; why a page was warranted; the way back (what returns to the agent, by which channel, and what happens if nothing does); who built the page, who else it binds, and its lifespan.
- 7.2 **Progress bar.** Pinned. One dot per decision showing open, decided or deferred, and whether the set is settled.
- 7.3 **Decision card.** The same structure every time:
  - the question as the heading, the largest type on the page, with one line on why it matters;
  - the jig, directly under the question;
  - two to four options, each with its consequences in the open and a fold-out of evidence. Each evidence line says in plain words whether Claude ran it, read it in documentation, or nobody tested it. The closed fold-out shows the mix;
  - on the recommended option, the reason and what would change it;
  - one "Write in or defer" control, directly after the options: use my own answer, defer and ask a question, or attach a note;
  - one status line: what the plan assumes while undecided, and the record (Choice / By / When) in its place once decided;
  - a fold-out showing the plan text this decision changes, as it currently reads;
  - reopen, once decided.
- 7.4 **Asked plainly.** Answers to plain-preference questions are rows of the decision log. They have no card of their own.
- 7.5 **Settle control.** Directly after the decisions, with the way back said in the open. Any later change unsettles.
- 7.6 **Decided without you.** Every call the agent made alone, as a plain list, each with its reason and a "Question this" control.
- 7.7 **Options dropped.** Each dropped option, with the same list and control.
- 7.8 **Other readings.** The record as the agent reads it, and the summary a later reader gets. Both are inside the closed record row of 7.9.
- 7.9 **The record.** One closed row at the end. It holds the decision log, a table of When / Decision / What / Note / By, and the readings of 7.8. An empty log is not shown.
- 7.10 **Fallback.** If a save fails, say so in one line and offer the choices as text to paste. A working page shows no banner.
- 7.11 **Design constraints.** Phone width first. Five type sizes at most. No uppercase tracked labels. Nothing collapsed that the reviewer needs in order to decide. Evidence collapsed. The question outranks its options and everything else on the page. Each status is shown once. No heading, label, box or paragraph that only explains the page. Grey is for text that is truly secondary.
- 7.12 **Rules the page obeys** (Spec 6):
  - at most five decisions per page;
  - every element serves a named decision, or it is cut;
  - evidence beats prediction;
  - no forced answers, and deferring with a question is a full move;
  - decisions can be reopened, and history is appended, never overwritten;
  - every decision records who made it, human or agent, and when;
  - the record (question, options, choice, who, when) is fixed, and the form of the page may change around it;
  - the page carries what a decision needs and does not narrate the agent's reasoning;
  - a recommendation states its reason and what would change it;
  - the reader can write in an answer the agent did not offer;
  - calls the agent made alone, and options it dropped, are listed and can be questioned;
  - a decision that binds people who were not asked says so;
  - the page speaks of the agent as "Claude", third person, in one voice.

## 8. Jig forms

Source: Spec 7.

| The decision is about | Form | Example |
|---|---|---|
| How much or how many, across many places | Comparison report with counts | Retry strategy over 60 call sites; cost or latency per option |
| Feel or appearance | Tuner | Slider for animation speed and easing |
| Behaviour over time | State explorer | Video player states and transitions |
| A visible change | Before and after board | Screenshots of every affected screen |
| A term used two ways | Side-by-side diagram | Where two meanings of "deep link" collide |
| Structure | Architecture sketch with the change marked | Which services a new queue touches |
| None of these | No jig | A plain question |

- 8.1 The table is a list of examples, not a taxonomy. Forms may be combined.
- 8.2 Revisit the table after three real jigs.
- 8.3 A hosted page cannot call localhost. Until the localhost add-on exists, a tuner carries its own copy of what it tunes.
- 8.4 A jig uses whatever part of HTML lets the reviewer judge fastest: charts, diagrams, animation, live controls, canvas, WebGL and 3D included. Words are not always the most efficient medium, and the goal is to save the reader's time. Each element must still serve a named decision. (Not in the spec. Benjamin said this on 2026-11-26 during the build.)

## 9. Records and packaging

### 9.1 Records

Source: Spec 8.

- 9.1.1 The page's storage holds one record per decision: status (open, decided, deferred), chosen option or write-in, note, who, when.
- 9.1.2 An append-only event list keeps every choice, deferral, reopening, question and settle.
- 9.1.3 The agent writes AskUserQuestion answers to the same list.
- 9.1.4 At finalize the decisions are copied into the plan file. The plan is the durable record.
- 9.1.5 The agent reads a decision again before acting on it, and writes back only against the version it read.
- 9.1.6 The page carries no secrets or credentials.

### 9.2 Packaging

Source: Spec 9, plus Benjamin's instruction of 2026-11-26 to build this as a plugin marketplace repo.

- 9.2.1 One skill folder: `SKILL.md`, a page template derived from `reference-page.html`, and a worked example per jig form as they come to exist.
- 9.2.2 No scripts and no hooks in v1.
- 9.2.3 The repo is a Claude Code plugin marketplace. It holds a marketplace manifest at the root and one plugin, `boundary-object`, that contains the skill folder. A user adds the marketplace and installs the plugin to get the skill.

## 10. Acceptance checks

Source: Spec 12. Tickets cite these by number.

- **A1.** The skill stays silent on plans that do not need it. Test with ten plans, five of each kind.
- **A2.** The reviewer decides from the page without opening the plan Markdown.
- **A3.** No implementation proceeds on a decision that was reopened.
- **A4.** A resumed session recovers every decision from the log.
- **A5.** No spike spends real money without an agreed cap.
- **A6.** A page built by the skill passes the checklist in section 7 (Spec 5).

## 11. What is known and what is not

Source: Spec 10. No build step may rely on an untested item until it has a recorded result.

Ran in prototypes:

- A hosted page's comments reached an agent session, and the agent read the page's saved choices with a tool call. That was a cloud session, outside plan mode.
- A blocking ExitPlanMode hook and a watcher driven by Monitor both worked against a local server under curl.

Ran in the gate on 2026-11-26, in a CLI session in plan mode with Benjamin present:

- The agent published a page, read the saved choice and received the comment. Only the automatic reply to the comment was paused.
- It worked because Benjamin asked for it directly. It does not show that an agent in plan mode will write and publish a page when only the skill asks. Spec decision 7 removes the need.

Read in documentation, not tested:

- 11.1 Artifact comments in the Claude Code CLI need a Team or Enterprise plan.
- 11.2 Subagents stay in plan mode. Spikes now run outside plan mode (decision 7), so this no longer blocks the evidence step.
- 11.3 A skill can declare hooks in frontmatter, and they register when the skill is invoked.

Not tested at all:

- 11.4 The flow of decision 7 in a fresh session: the skill fires unasked, asks to leave plan mode when it starts there, builds and publishes outside plan mode, holds back from the work, then enters plan mode once the decisions are settled.
- 11.5 Whether agents choose a good jig form unprompted.

## 12. Build order

Source: Spec 11. One ticket per step. Every later step depends on step 1.

- **12.1 Gate: the CLI spike.** In a real Claude Code CLI session in plan mode, publish a one-decision page, have the reviewer click a choice and send a comment, and record whether the agent receives the comment and can read the choice. The reviewer must be present.
  - If comments do not arrive in plan mode: test whether the agent can read saved choices on request from the terminal. If it can, the channel becomes "say so in the terminal" and the rest stands.
  - If the page cannot be published or read at all from the CLI: stop and report. The fallback is the localhost add-on, which is a different build.
- **12.2 Marketplace layout.** The repo structure from 9.2.3, so the later steps have a place to put their files. (Not a spec step; added for 9.2.3.)
- **12.3 Page template** from the reference page, with the storage and fallback behaviour.
- **12.4 `SKILL.md`:** description and trigger test, lifecycle, rules, forms table.
- **12.5 Evidence step:** spikes on worktrees with time caps and the spending-cap prompt. Spikes run outside plan mode.
- **12.6 The check before entering plan mode,** and the decision log written to the plan file.
- **12.7 Evals** for the acceptance checks in section 10.
- **12.8 Fresh-session test** of the flow in 11.4. It comes before the evals.

## 13. Sources

See Spec 13.
