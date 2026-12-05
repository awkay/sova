# Role pipelines: plan, spec, and what Sova must change

Status: proposal, nothing built. Read against Sova at commit `209b9ae5` (4 December 2026), from the
spec in `.sova/spec/claims/` and the code it names. Nothing here was run. Where a claim is my reading
and not a line I can point at, it says so.

**The short answer on Sova changes: none are required.** In the deployment described below, the
whole pipeline can be an extension. Section 8 lists what would make it better.

How this plan was reached, what was checked, and what a later session needs access to:
[role-pipelines-handoff.md](role-pipelines-handoff.md).

## 1. The goal

Three kinds of people submit work, and all of it can reach production through one automation, with
different amounts of human involvement.

| Role | Steers by | Never needs | Enters the pipeline with |
| --- | --- | --- | --- |
| Product manager | Business concerns: who it is for, what it earns, what users expect | Code, reviews, technical questions | A recorded steering conversation |
| Technical product manager | Removing every ambiguity from a spec | Source code, reviews | A complete spec, sometimes a partial implementation that shows intent |
| Harness developer | Architecture, low-level docs, constraints, checks | Writing features | Changes to the harness itself, and trials that prove them |

The harness developer's job is to make the first two flows succeed more often and more cheaply. That
needs three things from the system:

- Every step leaves a checkpoint whose inputs are fully known.
- Any step can be retried alone from its checkpoint, with one element of the harness changed.
- Any past piece of work can be replayed through the whole automation with a different model, effort
  or harness, and the results compared on outcome and cost.

All three roles use the same screens, see what the automation is doing at every moment, and can
enter it at any phase with state they already have.

## 2. The deployment this plan assumes

- **A master Sova on a dedicated node** runs every chat. Session data is on a shared disk mounted
  everywhere.
- **The code is on another cloud node, never on the master.** The company's own extension proxies
  each tool call there, so an edit or a command goes over the network and the model does not know.
- **Each person runs a local Sova** as their screen. A new session is created on the master over
  the mesh and looks local.
- **Everyone may see everything.** The network is private to the company, so this plan adds no
  permissions of its own.
- **Changes to Sova live in a fork for now**, and should be small and off unless configured.

What follows from that:

- **The pipeline's engine runs on the master.** An extension's key opens its own host's main
  listener only; the peer listener never reads it (`§app.extensions/backend-key`). The chats it
  drives are on the master, so that is where it must be.
- **Everything the automation does to the code is a tool call from a chat.** The proxying happens
  at the tool, so that is the only road to the code. Section 4.1 is how deterministic code makes
  tool calls.
- **Sova's own landing machinery does not apply.** Its tracked worktrees, its "ready to land"
  reading, its project verbs, its merge queue, and its release and deploy verbs all work on a
  repository the master can read. With no checkout there, landing, releasing and deploying are
  steps of the pipeline's own, made of tool calls. So the refusals that stop an extension from
  landing or releasing through Sova never come up.
- **Each person's Sova carries a thin copy of the extension** for the screens. Its local program
  reads run records straight from the shared disk and sends actions to the engine on the master. An
  extension's manifest allows only a loopback backend, so the local program is the relay.

## 3. Terms

- **Work item**: one request moving toward production. It has a submitter, a role and a history.
- **Pipeline**: the project's ordered list of stages, kept as files in the repository.
- **Stage**: a named phase with an entry gate and one or more steps.
- **Entry gate**: facts that must hold for work to start at this stage. Gates read present facts,
  never history, so work that was helped by hand can join at any stage whose gate it meets.
- **Step**: one unit of work inside a stage: scripted, a real model's, or a person's decision.
- **Checkpoint**: the record written before and after a step: everything it was given and everything
  it produced, including the state of the remote workspace.
- **Attempt**: one execution of a step. A step that is retried has several.
- **Harness**: everything that shapes how agents do the work: context files, skills, profiles, the
  pipeline definition, step briefs, checks, and the models and efforts.
- **Trial**: a step or a whole run executed again from recorded checkpoints, in an isolated
  workspace, usually with one harness element changed. A trial never lands anything.

## 4. Three design rules

### 4.1 A deterministic step is a chat on a scripted model

The pipeline's own code has to make tool calls, with the same tools and the same proxying a model
gets. Sova already has the means: **the pipeline's program serves a model.**

- The program listens on a loopback port and speaks the OpenAI-compatible chat protocol.
- The master's `models.json` names it as a provider, as it names any local model server.
- A chat set to that model sends each turn to the pipeline's code. The code answers with text or
  with tool calls, and Sova runs those calls as it would a model's.

Sova's own tests work this way. Every hermetic test server runs its chats on a scripted stand-in
(`scripts/harness-wire-e2e-mock-llm.mjs`, wired up in `server/testing/hermetic-server.ts`), which
answers with `read`, `bash` or any named tool call. So this needs no change to Sova, only the
provider entry on the master.

What it gives the pipeline:

- **Every tool a chat has**, through the company extension's proxying, recorded in the transcript
  like any other call. Checks, merges, releases and deploys are scripted calls of this kind.
- **Deterministic control of teams.** The scripted chat can call `team_create` and `agent_spawn`,
  and each member takes its own `backend`, `model` and `effort`
  (`pi-config/extensions/subagents/README.md`). The script decides who works on what and on which
  model; the members are real models. This is the team-based implementation step, and it is where a
  trial swaps one member's model or effort.
- **The exact input of each of its turns.** The request it receives holds the system prompt, the
  tool definitions and the whole conversation as sent.

A step can mix the two: the script answers the turns it can decide and passes the others to a real
model.

Limits. The scripted model sees only what a model sees, so it cannot answer a dialog or count as
the person. It avoids dialogs by choosing its calls. Settings → Models can turn any model off, this
one included.

### 4.2 Every step starts a fresh chat from an input bundle

A step never continues someone else's conversation. The boundary between two steps is a set of files
plus a workspace state, so the inputs are known exactly, and retrying a step means starting a new
chat on the same bundle. It also avoids what an extension cannot do in Sova: rewind or regenerate a
chat, speak as the person, or fork a chat into another folder.

A step's input bundle holds:

- the workspace checkpoint it starts from (4.3);
- the work item's request record (the steering conversation, reduced to decisions with quotes);
- the outputs of earlier steps that this step declares it reads;
- the step's own definition (script or brief, profile, model, effort, limits), with its hash;
- a manifest of the harness in force: hashes of the context files, skills and pipeline files, plus
  Sova's version.

A step's output record holds: its verdict, the workspace checkpoint it ended on, its report, the ids
of the chats it ran, their cost and time by model, and its log. Bundles and records live on the
shared disk.

### 4.3 A checkpoint includes the remote workspace

Retrying a phase is only faithful if the code node can be put back as it was. Two kinds of state
live there, and each needs its own rule.

- **Files.** At every step boundary the script commits the whole working tree, untracked files
  included, to a checkpoint ref named for the work item, step and attempt. Restoring is a fresh
  workspace checked out at that ref.
- **Running things** (a REPL, containers, a database). These are not in git. The rule is that no
  step may depend on a process left running by an earlier step. A step declares the resources it
  needs and its start rebuilds them from commands in its definition. Data that must survive, such
  as a database's contents, needs a declared save and restore command pair.

This is work in the pipeline definition and the company's own provisioning, not in Sova. It is the
largest piece of new work in the plan, and the one that decides whether a retry means anything.

## 5. Stages

Each project declares its own; this is the default shape.

1. **Intake.** The person's steering chat. The existing recording extension already persists it.
   Output: the request record.
2. **Specify.** An agent turns the request into a spec draft and lists what is still ambiguous.
   Questions go back to the submitter as a card in their chat, worded for their role: business
   questions for a product manager, system questions for a technical one. Gate out: no open
   ambiguity.
3. **Route.** An agent judges how close the request is to existing features and architecture.
   Close enough: continue. Needs new architecture: the item stops in the harness developer's inbox
   with its checkpoints attached. A product manager's item that needs technical decisions is
   offered to a technical product manager.
4. **Implement.** A team-based build on its own branch. The lead chat runs on the scripted model;
   its members are real models.
5. **Verify.** The project's checks, a review, and an agent's judgement of the result against the
   request record.
6. **Land.** A scripted merge onto the newest target, the checks run again on the merged commit,
   then the push.
7. **Release**, then 8. **Deploy.** Scripted steps.
9. **Observe.** Post-deploy checks. The outcome is written back to the work item.

Every failure is classified, because the class decides who hears about it:

| Class | Goes to |
| --- | --- |
| The work is wrong | A new attempt of the step, told what failed; after a set number, a person |
| The request is ambiguous | The submitter, as a card in their steering chat |
| The harness lacked knowledge, a check or a constraint | The harness developer's inbox, with the checkpoint |
| A machine or setup failure | A retry, then the harness developer |

The third row is the product: it turns each stalled item into a specific, replayable harness defect.

## 6. Entering the automation

There are three ways in besides the front door, and all use the same mechanism: build a checkpoint,
check the stage's entry gate against it, start the stage.

- **Retry a phase.** Start a stage again from its recorded checkpoint. In place, it continues the
  work item and the later steps' old attempts are kept as history. As a trial, it runs in an
  isolated workspace and leaves the work item alone.
- **Enter with state you already have.** A person brings a branch on the code node, a spec, or
  both, that the pipeline did not produce. The pipeline adopts them: it records the branch's commit
  as a workspace checkpoint, takes the spec as the request record, and checks the chosen stage's
  gate. If the gate holds, the work item starts there. Earlier stages show as skipped, with "entered
  at Implement". This is how a technical product manager's partial implementation joins, and how
  work an engineer helped with joins at Verify.
- **Take over and hand back.** A person opens an ordinary chat on a work item's workspace at a
  checkpoint, works by hand, and hands the result back by entering with it.

A gate that does not hold says which fact is missing, so the person knows what to supply.

## 7. What everyone sees

All of it is drawn by the extension, in two places: its own page in each person's Sova, and cards in
the chats. The page is ordinary web UI the extension owns, so nothing limits how clear it can be.

**On the extension's page**

- **Board.** Stages as columns, work items as cards: submitter, role, current step, state, age and
  cost so far. The states are running, waiting on a person, failed (with its class) and done.
- **Run view.** One work item drawn as the pipeline's flow. Each step is a node coloured by state:
  done, running, waiting, failed, skipped, not reached. The entry point is marked. A step with
  several attempts shows them stacked. It updates live.
- **Step detail.** What the step was given (each part of its bundle, openable), what ran (its chats,
  each a link that opens the chat in Sova), what it produced (verdict, the diff between its two
  checkpoints, its report), cost and time by model, and its log. Three actions: Retry, Retry With a
  Change, Enter Here.
- **Compare.** Two attempts side by side: verdicts, the difference in what was produced, cost, time.
- **Inbox.** The harness developer's list of items that stopped for a harness reason.

**In the chats**

- **A status card in the submitter's steering chat** that updates in place, such as "Implementing ·
  step 4 of 9", with a table card of the steps and their states.
- **Question cards** when the pipeline needs an answer from the submitter.
- **Every step's own chat is an ordinary chat.** Anyone can open it and read each tool call,
  scripted or not.

Sova draws status, table, checklist, question and button cards itself from data
(`§chat.transcript-cards/data-cards`), and a status card can change in place
(`§chat.transcript-cards/updating-cards`). The plan uses only those, so no extension code has to
cross from the master to a person's Sova.

The same views serve all three roles. A product manager mostly needs the board and the status card;
the harness developer lives in the run view, step detail and compare.

## 8. Sova: what is used, what does not apply, what would help

### 8.1 Used as it is

Verified against the table of closed doors in `server/extension-doors.ts` and the catalogue in
`shared/commands/`.

| Need | How |
| --- | --- |
| Run the engine | The extension's program, started by Sova (`§app.extensions/program`) |
| Make tool calls from code | A chat on the pipeline's scripted model (4.1) |
| Drive a team, a model per member | `team_create` and `agent_spawn`, called by the scripted chat |
| Hear what happens | `/ws/events`: sessions, turns, attention, cards, chats (`§app.events/names`) |
| Start a chat | `session.create` with a folder and a profile |
| Set its model, effort, mode | `session.configure`, which the door table does not close |
| Brief it | `session.send`, labelled "From {extension}" |
| Read every chat | `"reads": ["chats"]`, with a folder of its own in each chat home |
| Show progress and ask a person | Its own data cards in a chat, which it raises, updates and reads |
| Cost and time | `chat.usage`, per chat and per helper, by model |
| Show everything else | Its page at `#/ext/<id>` and a home card, on each person's own Sova |

### 8.2 Does not apply here

With no checkout on the master: Sova's tracked worktrees and "ready to land", its project verbs,
its merge queue, and its release and deploy verbs. Their screens will show nothing for this work.

### 8.3 Would help, none required

Each has a workaround.

**L1. The exact model input of a real model's turn is not readable.** `session.context.view` gives
each part of the context with an estimated size, `session.tools.get` the tools as they are now, and
`session.context.file` a context file's text. I found no read that returns the system prompt and tool
definitions exactly as a past turn sent them, or which Sova version a chat was running then. *I did
not prove there is none.* Workaround: record what is readable at step start, plus the server's
version. The scripted model's own turns are not affected. A further option is to route real models
through the pipeline's endpoint as a recording pass-through; that works only for providers that
speak the OpenAI-compatible protocol, and not for Claude Code chats.

**L2. A trial chat is an ordinary chat.** It appears in the lists and in Needs you. Workaround: tag,
group and archive them.

**L3. An extension cannot answer a chat's dialog.** A real-model member that opens one stalls.
Workaround: profiles whose tools and sandbox ask nothing; watch `attention.changed` and hand a
stalled chat to a person. If this proves common, the smallest fork change is an optional list in the
extension's description file, covered by Sova's existing approval of the extension, that switches
this one refusal off for it.

**L4. Extension screens belong to their own host.** Row chips and session menu entries are never
shown for a session on another host (`§app.extensions/row-chips`, `§app.extensions/session-menu`),
and every working session here is on another host. I did not verify whether an extension's own card
views cross the mesh, which is why section 7 uses only the cards Sova draws from data.

**L5. No place for an extension on Sova's own screens beyond a chat and the home page.** The board
and run view cannot sit inside the project page or a session's side pane. Workaround: the
extension's page.

**L6. The event stream has no event for a helper starting or finishing.** Workaround: the scripted
lead knows, because it made the calls.

## 9. Order of work

No phase needs a change to Sova.

| Phase | Delivers |
| --- | --- |
| 1 | Engine on the master with its scripted model; pipeline files; workspace checkpoints (4.3); scripted steps; records on the shared disk |
| 2 | The page: board, run view, step detail. Status and question cards in chats |
| 3 | Team implementation driven by the scripted chat, with a model per member |
| 4 | Retry a phase, enter with existing state, take over and hand back |
| 5 | Trials in isolated workspaces: variants, compare, cost, experiments |
| 6 | Specify and route stages, questions by role, the harness inbox |
| 7 | Land, release, deploy and observe as scripted steps |

Phases 1 and 2 together are the first thing worth showing: one scripted pipeline, visible end to
end. Phase 4 depends on 4.3 being solid.

## 10. Open questions

1. **How do chats on the master get the repository's context files and skills?** Sova loads them
   from a chat's folder, and the code is not on the master. Whatever supplies them today decides how
   a trial runs with an edited context file, which is the most common harness variant. Sova's own
   remote targets (`pi-config/extensions/remote/`) do not load the far `AGENTS.md` at all; if the
   company extension is the same, the pipeline supplies context itself, as a recorded input.
2. **Can the code node give a fresh, isolated workspace on request?** Trials and "take over" both
   need one at a named checkpoint, and several at once. A container on the code node, reached as a
   remote target of its own, is one candidate.
3. **Which running resources hold state that matters?** Section 4.3 assumes most can be rebuilt
   from commands. Each one that cannot needs a save and restore.
4. **How close is close enough?** The route stage decides whether a product manager's request can
   run unattended. That threshold is a product decision and should start strict.
5. **Worker backends.** In a session on one of Sova's remote targets every worker must be a pi
   worker; other backends are refused. If the company extension shares that rule, a team member's
   `backend` in 4.1 is limited to it.
6. **Sandbox.** A chat with no sandbox entry starts as "Subagents only" as Sova ships, and the
   sandbox is not enforced on a remote target (`§chat.sandbox`). What a chat started by a key gets
   on the master was not checked.
