# Automation platform: overview for review

Status: design agreed in outline on 5 December 2026, nothing built. This replaces the earlier "role
pipelines" proposal in this file. That proposal was written without access to the company's own
repositories, and several of its assumptions were wrong.

What was read, what was decided and why, and what is still unverified:
[role-pipelines-handoff.md](role-pipelines-handoff.md).

## 1. Summary

- **A platform and automations.** The platform is a Sova extension that provides mechanisms. An
  automation is a statechart plus files that a team writes on top. Every policy lives in the
  automation: roles, entry points, gates, who is asked, what merges, what is posted to a tracker.
- **An automation is data, interpreted at run time.** It is a statechart in the Fulcrologic
  statecharts library, with its expressions in files, run by a Clojure interpreter (SCI). Changing
  an automation needs no build.
- **Sova supplies the models.** Every model call is a Sova chat. The platform holds no provider code
  and no keys.
- **Records live on the shared drive.** Sova already writes every chat there. The platform adds an
  index, each step's inputs, and a checkpoint of the code at every step boundary.
- **The first automation is a port of the existing software factory.** It is a starting point, not
  the shape of the platform.
- **No change to Sova is needed.**

## 2. The goal

One system carries software work from a request to production, for three kinds of people, with
different amounts of human involvement.

| Role | Steers by | Never needs | Typically enters with |
| --- | --- | --- | --- |
| Product manager | Business concerns | Code, reviews, technical questions | A steering conversation |
| Technical product manager | Removing ambiguity from a spec | Source code, reviews | A complete spec, or a partial implementation that shows intent |
| Harness developer | Architecture, low-level docs, constraints, checks | Writing features | Changes to the automation, and trials that prove them |

The harness developer's job is to make the other two flows succeed more often and more cheaply. That
needs:

- a checkpoint between every two steps, with all inputs known;
- a retry of one step from its checkpoint after changing one element;
- a replay of any past work through the whole automation on another model or effort;
- cost figures for all of it.

Everyone uses the same screens. Everything is visible, and a person can enter the automation with
state they already have.

These roles are an example. The platform has no fixed list of roles: an automation defines its own.

## 3. Principles

Decided by the owner. A reviewer should not reopen these without new facts.

1. **The platform provides mechanisms; the automation holds policy.** The platform knows nothing
   about specs, trackers, product managers or merge rules.
2. **General, not one company's process.** Design it as something any team could use. Nothing is
   coupled to a tracker. If an automation wants to mirror its state to one, its scripts do that.
3. **People live in Sova.** A steering chat can become any kind of work: a high-level request, a
   technical spec, or an implementation pushed through the final checks. Which entries exist, and
   which steps an entry skips, is part of the automation.
4. **The automation is the only gate.** It has the power to merge and deploy, and its protections
   are built into it. It may ask for a person. Sova is not a gatekeeper.
5. **Work runs as the person who submitted it**, on their workspace and under their identity.
6. **No hard dependency on one model vendor.** Model and effort are settings of a step.
7. **Sova supplies the model integration.** An automation never talks to a provider.
8. **Iteration speed comes first.** Changing an automation must not need a compile or a deploy.
9. **Extension only.** No change to Sova.

## 4. The deployment it runs in

Read from the company's repositories; see the companion file for where.

- **A master Sova on its own cloud host** runs every chat. It holds no checkout and no personal
  credentials.
- **Each person runs a local Sova** as their screen. The company extension joins it to the master
  through a join door, with proof of the person's company sign-in.
- **Tools run on task boxes.** A task box is a dedicated cloud machine for one piece of work, owned
  by one person and carrying that person's source-control identity. The company extension creates
  boxes through a box service and writes one Sova remote target per box (ssh over the cloud
  provider's session manager). The proxying is Sova's own remote targets feature.
- **A guard on the master** blocks every tool call unless the chat runs on its owner's own box and
  the latest message came from the owner or someone they shared the chat with.
- **A shared network drive** is mounted on the master and on every box. Sova's chat homes are on it.
  Laptops cannot mount it.
- **The master is a client of the box service**: it holds a service token that creates boxes on
  behalf of a named person and sees only the boxes it created.

What follows from that:

- In a remote session every worker is a pi worker, and the far side's `AGENTS.md` is not loaded into
  the prompt (`pi-config/extensions/remote/README.md`). The platform therefore passes context files
  to a step explicitly, which also makes them a recorded input.
- A person's page reaches the platform through the join door, never through the drive.
- Sova's own merge queue, worktrees, project verbs, release and deploy all need a checkout on the
  Sova host. There is none, so they do not apply. Merging and deploying are steps of the automation.

## 5. Layers

| Layer | Owns | Where it lives |
| --- | --- | --- |
| Sova | Chats, models and logins, tools, transcripts, usage, the mesh, cards | Upstream, unchanged |
| Company extension | Who people are, their boxes, remote targets, the guard, the join door | The company's extension repository, already built |
| **Platform extension** (new) | The statechart engine, steps, checkpoints, records, asking people, retry and trial, the screens | The same repository, as a second extension |
| Workspace provider | Acquire, checkpoint, restore and release a workspace | An interface in the platform; task boxes are the first provider |
| **Automation** | The chart, expressions, briefs, scripts, roles, gates | Any repository; for the first one, the product's own |

The platform is a second extension, not part of the company extension, because the company
extension holds the join door and loses its link trust on every new version, while the platform
will be deployed often.

## 6. What an automation is

### 6.1 A statechart, as data

An automation is a statechart for the Fulcrologic statecharts library
(`com.fulcrologic/statecharts`), written as a data file.

- **A state is a step and a context boundary.** Entering it starts one unit of work; leaving it ends
  that work.
- **Events** are step results, people's answers, timers and platform signals.
- **Guards are the gates.**
- **Hierarchy** lets one transition on a parent state handle an error or a cancel for every step
  inside it.
- **Parallel regions** run several reviewers or builders at once.
- **Delayed events** give timeouts and reminders.

Rule for authors: every step needs an error edge. A step whose worker dies with no error transition
hangs the run silently. The platform should refuse to load a chart that has one.

### 6.2 Expressions are interpreted, and live in files

The library's execution model is pluggable (`ExecutionModel`, one method). The platform supplies
one that interprets expressions at run time.

- **Clojure through SCI is the default.** An expression sees the run's data and the functions the
  platform hands it. Those functions are the hooks back into the platform, so the set handed over is
  the whole of what an expression can do.
- **JavaScript or TypeScript is an opt-in per automation**, for sources the operator trusts. It is
  evaluated in the engine's own process and is not confined.
- **An expression can be a file.** The chart names `gates/close_enough.clj` instead of holding a
  string, so expressions are edited, reviewed and diffed like any other code.

Nothing is compiled when an automation changes. The only build is the platform's own engine bundle.

### 6.3 Step kinds

A state does its work by emitting an effect. The platform performs it and answers with an event.

| Kind | What it does | Answers with |
| --- | --- | --- |
| **Agent** | A fresh Sova chat from an input bundle, on a named model and effort, with a named tool set | A typed verdict |
| **Script** | Deterministic code that makes tool calls on the workspace | Exit facts the platform measured |
| **Ask** | A question or a notice to a role or a person, with a wait that may last days | The answer |
| **Decide** | A bounded, typed choice with a probability, from a decision model or a rule | The choice and its probability |
| **Checkpoint** | Records the workspace at this point | The checkpoint's id |

### 6.4 Entry points

An automation declares its entry points: a name, the state it starts in, and the inputs it needs
(for example a spec, or a branch). The chart starts in a routing state whose guarded transitions
read the supplied inputs. A steering chat offers the entries its current state satisfies. An entry
that is refused says which input is missing.

### 6.5 Roles

An automation defines its roles and who holds them. `ask` and `notify` take a role or a person. The
platform delivers the message, records it and waits. It does not decide who should hear about what.

### 6.6 Where an automation's files come from

A run names a repository and a commit. At the start of a run the platform copies the automation's
files at that commit into the run's record. So the automation in force is a known input, a run is
never changed by a later push, and "retry with a changed automation" is a retry that names another
commit.

## 7. The engine

- **The library, compiled to JavaScript, in the platform's Node process.** Sova already does this:
  `statecharts/` in this repository builds the same library into one file the server loads
  (`server/vendor/statecharts.js`), with an engine of about 4,400 lines of ClojureScript including
  tests that imports nothing from Sova. The platform copies that recipe into its own bundle. A JVM
  is needed only to rebuild the bundle.
- **What that engine already provides** (`statecharts/src/sova/statecharts/engine/API.md`):
  sessions saved as snapshots and reloaded; chart versions with migrations; a durable queue for
  delayed events; effects that stay pending under a unique key until the host answers, with a second
  answer dropped; charts registered at run time as plain data.
- **Restarts.** A pending effect is in the snapshot. Sova's chats run in their own processes and
  outlive a server restart, so after a restart the platform finds the chat for each pending key and
  carries on. The chart gets a "resumed" event; entry actions are not replayed, because replaying
  them would start work twice.
- **A run pins its chart.** A retry on an edited chart is allowed when the saved state names only
  states the new chart still has. The platform checks that on load.

## 8. Steps in detail

### 8.1 Agent steps

- **Always a fresh chat.** A step never continues another conversation. Its input bundle holds: the
  workspace checkpoint it starts from, the work item's request, the outputs of earlier steps it
  declares it reads, its brief, its model, effort and tool set, and the context files with their
  hashes.
- **Created by the platform's key** with `POST /api/sessions { target, remoteCwd }`, configured,
  then briefed with `session.send`. An extension may do all three.
- **Ends with a typed verdict**, a structured answer the model is made to give, never parsed prose.
  The likely means is a small pi add-on that gives the chat a "submit verdict" tool.
- **Teams.** A step that needs several agents is either several agent steps in a parallel region, or
  one chat that calls `team_create`, where each member takes its own model and effort.
- **Any model.** A step names `provider/model`. Whatever the master's Sova has configured is
  available, including the Claude Code CLI provider and its pool of logins.

### 8.2 Script steps

The owner's requirement: an automation's code has the same tools a chat has, and can act like a
model although it is deterministic.

- **A chat on a scripted model.** The platform serves an OpenAI-compatible endpoint on a loopback
  port, named as a provider in the master's `models.json`. A chat set to that model sends each turn
  to the automation's script, which answers with tool calls. Sova runs them as it would a model's,
  on the workspace, in a transcript anyone can open. Sova's own tests run chats this way
  (`scripts/harness-wire-e2e-mock-llm.mjs`).
- **Direct commands, for plumbing only.** The master can already run a command on a box through its
  target. The platform uses that for checkpoint and restore, which must work even when a chat is
  stuck. Each command and its result is written to the run's record.

### 8.3 Ask steps

- Delivered as a card in the person's steering chat, and listed on the platform's page.
- The run's state is saved while it waits. Nothing has to stay running, and the workspace can be
  released and taken again later.
- A timeout is a delayed event the chart handles like any other.

### 8.4 Decide steps

- For bounded choices: is this request close enough to existing features to run unattended, which
  class of failure is this, does this need a person.
- **An interface, not a vendor.** Behind it sits a rule, a decision model such as Jev or an open
  alternative, or an ordinary chat with a typed answer.
- **The probability is compared to a threshold in a guard.** The threshold is a setting the harness
  developer can change and replay past runs against.
- **Fed only measured facts.** Published limits of such models: they judge one record at a time, and
  they follow a summary they are given even when it is stale
  ([arXiv 2610.24929](https://arxiv.org/pdf/2610.24929)). So the input is never an agent's own
  summary of its work.
- Plain rules come first. Where a guard over measured facts settles the question, no model is used.

## 9. Workspaces and checkpoints

- **The provider interface**: acquire a workspace for a person at a commit, checkpoint it, restore
  it, hold it awake, release it. Task boxes are the first provider, through the company extension.
- **Files.** At each step boundary the whole working tree, untracked files included, is committed to
  a checkpoint ref and saved as a git bundle on the shared drive under the work item, step and
  attempt. It needs no push and survives the box.
- **Running things** (a REPL, containers, a database) are not in git. No step may depend on a
  process an earlier step left running. A project's box hooks already rebuild them at start. Data
  that must survive needs a declared save and restore pair.
- **Restore in place**: switch to the checkpoint, clean, run the project's hook. Fast, and it keeps
  warm caches.
- **Restore elsewhere**: a fresh workspace at the base commit plus the bundle. Used for trials and
  for work resumed after its box is gone.
- **Waiting costs nothing.** While a run waits on a person the platform releases its hold and the
  box stops or hibernates.

## 10. Records and artifacts

Sova already writes every chat's transcript to the shared drive, with who started it and who typed
each message. The platform adds four things.

| Record | Holds |
| --- | --- |
| **Index** | Per work item: each step, visit and attempt, its chat ids, times, verdict, checkpoint ids |
| **Input bundle** | What each step was given (8.1), with hashes |
| **Checkpoint bundle** | The code at each step boundary (9) |
| **Usage** | Tokens and time per chat by model, workspace hours, per step, person and work item |

Rules:

- **Layout by step, visit and turn**, with enough stored to feed a turn again, not only to show it.
- **Two model ids per turn**: the one requested and the one the provider reported. Comparisons use
  the reported one.
- **A hash for each record in the index.** Every box can write the whole drive, so a record a gate
  depends on must be checkable.
- **Anything else a step wants kept, it writes to the drive.** A box's own disk goes with the box.

Not recorded: the exact request a real model received. Sova keeps the conversation, not the system
prompt and tool definitions as sent. A scripted step's own turns are known exactly. A model gateway
that all traffic passes through would close this for API providers; it is out of scope for now.

## 11. Retry, entry, take-over and trials

All four are the same mechanism: a checkpoint, an entry condition, a start.

- **Retry a step.** Start it again from its checkpoint, unchanged or with one element changed: the
  brief, a context file, the model, the effort, a threshold, the automation's commit. Earlier
  attempts are kept.
- **Enter with state you already have.** A person brings a spec, a branch, or both. The platform
  records the branch as a checkpoint and starts the chosen entry point. Skipped steps show as
  skipped.
- **Take over and hand back.** A person works by hand in an ordinary chat on the run's workspace,
  then hands the result back by entering with it.
- **Trial.** A step or a whole past run executed again in its own workspace, usually with one
  element changed. A trial never merges. Two attempts are compared on verdict, what they produced,
  cost and time.

## 12. Identity, the guard and model tokens

- **Runs execute as the submitter.** The workspace is acquired on their behalf and carries their
  source-control identity. A trial is owned by whoever started it. Everyone who submits work needs
  an identity in the box service.
- **The guard needs one new rule.** A chat the platform starts has no person as its starter, and a
  message the platform sends carries no person's mark, so the guard blocks both today. New rule: a
  chat registered by the platform as a run on behalf of a person counts as owned by that person. A
  person who then types in it is checked as now.
- **Workspace limits.** The cap on boxes per person must count automation workspaces separately, or
  parallel items and trials are refused.
- **Model tokens.** A run may spend any usable login in the pool. Usage is recorded against the
  submitter and the work item. Allocation rules come later, with a central pool. Sova records which
  login ran each chat, and pools the logins of linked computers when the mesh is on.
- **Merge rights.** A merge happens under the submitter's own identity. Since the automation is the
  only gate, the source-control host must let every submitter's identity merge.

## 13. Gates and merging

- **A gate decides only on what the platform measured**: a command it ran and the exit code it saw,
  a result it fetched, a decision it asked for. Never a report file an agent wrote. Every box can
  write the shared drive, so an agent could otherwise pass its own gate.
- **Merge, release and deploy are script steps** behind the automation's own gates.
- **The automation may stop for a person** at any gate, through an ask step.
- **Every failure has a class the automation chooses**, and the class decides which role hears of
  it. A failure the automation classifies as "the harness lacked something" is the harness
  developer's input: a specific defect with a checkpoint to replay.

## 14. Screens

All drawn by the platform, from whatever the automation declares.

- **Board.** Work items by state: who submitted, current step, running, waiting on a person, failed,
  done, cost so far.
- **Run view.** One work item as its chart: each state coloured by what happened, the entry point
  marked, attempts stacked. Live.
- **Step detail.** What it was given, the chats it ran with their transcripts, what it produced, the
  difference between its two checkpoints, cost and time. Actions: Retry, Retry With a Change, Enter
  Here.
- **Compare.** Two attempts or two runs side by side.
- **Inbox.** What waits for you, by role.
- **In chats.** A status card in the steering chat that updates in place, and question cards. Sova
  draws these from data.

How they reach a person: the page is the platform extension's page on the person's own Sova. Its
local program asks the master through the join door, which already carries each member's requests.

Opening a step's chat: a page cannot yet open a chat that lives on another computer. The page shows
the transcript read-only. To steer, the person opens the chat from Sova's own list under the
company host, where every chat on the master appears, titled by work item and step.

## 15. The first automation: the software factory, ported

The product repository already has a software factory: a workflow script of about twenty phases
(intake, investigate, plan, partition, implement, review, fixes, verify, deliver, browser tests with
recorded evidence, reflection), driven from issues in a tracker, with experiments, tunable levers,
replay of recorded runs and a ledger of human attention. It runs as Claude Code sessions on one
operator's machine, and the operator merges every result.

What the port changes:

| Factory today | As an automation |
| --- | --- |
| One long workflow script | A statechart; each phase a state or a small group of states |
| Prompts inside the script | Briefs as files |
| Claude Code Workflow tool, Remote Control, `.claude/` skills, fixed model ids | Agent steps on any configured model; nothing vendor-specific |
| Tracker labels as the state | The platform's work item; the automation's scripts mirror to the tracker if wanted |
| Run artifacts uploaded to object storage | Records on the shared drive |
| Resume by positional cache | Retry any step from its checkpoint |
| Experiments with arms, a scoreboard, replay of gate formulas | Trials and compare; thresholds as settings |
| The operator merges | The automation merges behind its own gates, and may ask |
| A shape-up on an issue as the only way in | Entry points: a steering chat, a spec, a partial implementation |
| Babashka scripts | Kept, as what script steps run on the workspace |

The bulk of the work is here, in the product repository, not in the platform.

## 16. What changes where

| Where | Change |
| --- | --- |
| Sova | None |
| Company extension | The guard's rule for registered runs; a loopback API for the platform (acquire a workspace for a person, register a run, look up a member); join-door routes that forward to the platform; a separate count for automation workspaces |
| Platform extension | New: everything in sections 6 to 14 |
| Master host setup | The scripted model as a provider in `models.json`; the verdict add-on installed beside the guard |
| Product repository | The automation: chart, expressions, briefs, scripts, roles |
| Box service | Nothing required. Would help: leases in place of the keep-running flag, a warm pool, state-change callbacks |

## 17. Order of work

**First, four short proofs.** Each tests an assumption nothing here has run.

1. A chat on a scripted model in a remote session, calling `bash` and then `team_create`.
2. A chat created by an extension's key on a real box, briefed with `session.send`, passing the
   guard under the new rule.
3. A status card raised on the master, seen and updated on a laptop over the mesh.
4. A checkpoint and an in-place restore on a real box, including what the REPL and the front-end
   watcher do after the switch.

Also to measure early: SCI's cost in the engine bundle, and how cleanly Sova's engine separates from
its own charts.

**Then:**

| Phase | Delivers |
| --- | --- |
| 1 | Guard rule and loopback API in the company extension |
| 2 | Engine: statechart bundle with the SCI execution model, run records, agent and script steps, checkpoints. One small automation end to end |
| 3 | The page: board, run view, step detail. Cards in chats |
| 4 | Ask steps and roles; retry, entry points, take over |
| 5 | Port the factory's phases, up to a delivered change |
| 6 | Trials and compare; decide steps |
| 7 | Merge, release and deploy steps behind the automation's gates |

Phases 2 and 3 together are the first thing worth showing.

## 18. Open questions

1. **How does an agent step return a typed verdict?** A pi add-on tool is the likely answer; not
   tried.
2. **How does a step get its context files?** An `AGENTS.md` placed in the target's placeholder
   folder on the master may be loaded by itself. If not, the brief carries them.
3. **Which running resources hold state a retry needs back**, and what is the save and restore pair
   for each?
4. **Does the login pool lend across links made by the company extension**, which carry the "Use
   chats" grant?
5. **Is the Claude Code CLI installed on the master?** Its setup script does not install it.
6. **How will token capacity be allocated** once there is a central pool?
7. **How is the JavaScript opt-in granted**, and by whom?
8. **How does a model gateway, if built, learn which chat a request belongs to?**
9. **What does a decide step cost and how well does it do** on this work's real decisions? Published
   speed and price figures are the vendor's.
10. **How should an automation build the context for a model call?** Appendix A has a proposal. It
    is the least settled part of this design.

## Appendix A. Building context for a model call

Status: ideas, not agreed. The owner raised this as an open research question.

**The need.** A step often wants to call a model with a chosen slice of what came before: the output
of one earlier tool call, a targeted summary of something, a few files, a skill. Doing that must be
easy to write inside an automation's expressions, and reliable enough that a retry or a trial gets
the same context, or the same context with one part changed.

### A.1 The proposal: context is a value, not a string

An expression does not build prompt text. It builds a **context spec**: an ordered list of parts,
each a reference to something the platform has recorded, with an optional transform. The platform
resolves the spec when the step starts, and stores the resolved result in the step's input bundle.

Functions the platform would hand to SCI, as a sketch:

```clojure
(ctx/build
  (ctx/text "Review this change for correctness only.")
  (ctx/request)                                   ; the work item's request
  (ctx/verdict :plan)                             ; a prior step's typed verdict
  (ctx/diff :from (ctx/checkpoint :plan) :to :here)
  (ctx/tool-result :verify {:tool "bash" :match #"kaocha" :pick :last :tail 200})
  (ctx/summary (ctx/transcript :implement)
               {:focus "decisions that changed the plan" :max-tokens 800})
  (ctx/file "docs/ai/date-time-conventions.md")
  (ctx/skill "clojure"))
```

What each kind of part is:

| Part | Source | Notes |
| --- | --- | --- |
| Text | The automation's own files | A brief, or a fragment of one |
| Request, verdict | The work item's records | Already structured |
| File, diff | The workspace at a named checkpoint | A path, a range, or the difference between two checkpoints |
| Tool result | A prior step's chat transcript | Chosen by tool, by a match on the command, by position; trimmed by head, tail or a pattern |
| Transcript | A prior step's chat | Rarely passed whole; usually the input to a summary |
| Summary | A model call over other parts | A derived part; see A.3 |
| Skill, context file | The automation's commit, or the product's | By name and version |

A spec can live in a file (`contexts/review.clj`) and be named by several steps.

### A.2 Why a spec and not a string

- **Known inputs.** Each resolved part is stored with its source and its hash, so "what was this
  step told" has an exact answer.
- **Retry with one part changed.** Remove a part, swap a file's version, change a summary's focus,
  then run the step again from the same checkpoint. This is the harness developer's main loop.
- **Ablation for free.** "Does this part earn its tokens?" is a trial with the part removed,
  compared on verdict and cost.
- **Preview.** The step detail screen can show the resolved context, part by part with sizes,
  before the step runs.
- **Compare.** Two attempts' contexts can be compared part by part, not as two walls of text.

### A.3 Summaries are derived parts with their own record

- A summary is itself a model call, so it gets a record: its inputs, its instruction, the model and
  the output.
- **Cached by the hash of its inputs and instruction.** The same summary is not paid for twice, and
  a retry sees the same text unless something upstream changed.
- **Tied to a checkpoint.** A summary of the code or of a transcript is valid for the state it was
  made from. If its source has changed, the platform marks it stale and rebuilds it. This guards
  against the failure reported for decision models, which follow a stale summary without noticing.
- The summariser's model and effort are settings like any step's.

### A.4 A budget, and what happens on overflow

- Each part has a size estimate. A spec may declare a total budget and a priority per part.
- On overflow the spec says what to do with each part: drop it, truncate it, summarise it, or fail
  the step. Failing is the default, so a context never shrinks silently.
- The resolved bundle records what was dropped or cut.

### A.5 Inline, attach or point

Not everything belongs in the prompt. Each part has a delivery mode:

- **Inline**: in the message the model reads first.
- **Attach**: written as a file where the step's chat can read it, with one line in the message
  saying it is there. Good for large tool output the model may need only part of.
- **Point**: only a path in the workspace, for things the model should read with its own tools.

The choice is a setting, so it can be compared in trials like anything else.

### A.6 What the platform can and cannot control

A step's chat is a Sova chat, so its full prompt is: Sova's own system prompt and tool definitions,
the profile's additions, whatever context files Sova loads from the chat's folder, then the message
the platform sends.

- **Fully controlled**: the message, the profile, the model and effort, the tool set.
- **Possibly controlled**: context files, by what the platform places in the chat's folder. Not
  verified (open question 2).
- **Not controlled**: Sova's own system prompt and how it renders tools. They change with Sova's
  version, so the input bundle records Sova's version, and `session.context.view` can be read at
  step start to record what Sova assembled, with estimated sizes.

For a call that needs a tightly controlled prompt (a summary, a classification), the step uses a
profile with no tools and no context files.

### A.7 Questions to answer by experiment

1. Which parts are better inlined, attached or pointed at, for which kinds of step?
2. How faithful are targeted summaries, and how is that measured? One method: a trial that replaces
   a summary with its full source and compares verdicts.
3. Is choosing tool results by tool, match and position enough, or do steps need to label the
   results they want kept when they produce them?
4. Should a step declare the parts it will accept, so that a chart edit which feeds it something
   unexpected is refused at load time?
5. How much of Sova's own prompt varies between versions, and does that variation show up in
   results?

Prior art: escapement stores, for every visit to a step, a seed record holding the resolved
parameters, the opening messages and the tool list, which is enough to feed the step again. Its
steps build their system prompt and opening message with functions over the run's data. The spec
above is that idea with the parts kept separate and named.
