# Role pipelines: plan, spec, and what Sova must change

Status: proposal, nothing built. Read against Sova at commit `209b9ae5` (4 December 2026), from the
spec in `.sova/spec/claims/` and the code it names. Nothing here was run. Where a claim is my reading
and not a line I can point at, it says so.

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

All three roles use Sova's own screens and see results there.

## 2. The deployment this plan assumes

- **A master Sova on a dedicated node** runs every chat. The company's own extension proxies each
  tool call to cloud instances that hold the real resources (REPLs, containers), so an edit or a
  command goes over the network and the model does not know. Session data is on a shared disk
  mounted everywhere.
- **Each person runs a local Sova** as their screen. A new session is created on the master over
  the mesh and looks local.
- **Everyone may see everything.** The network is private to the company, so this plan adds no
  permissions of its own.
- **Changes to Sova live in a fork for now**, and should be small and off unless configured.

What follows from that:

- **The pipeline's engine runs on the master.** An extension's key opens its own host's main
  listener only; the peer listener never reads it (`§app.extensions/backend-key`). The chats it
  drives are on the master, so that is where it must be.
- **Each person's Sova carries a second, thin copy of the extension** for the screens. Its local
  program reads run records straight from the shared disk and sends actions to the engine on the
  master. An extension's manifest allows only a loopback backend, so the local program is the relay.
- **The automation must use the same tools as a chat.** Because the proxying happens at the tool, a
  step only reaches the cloud resources by making tool calls from inside a chat. Section 4.1 is how
  deterministic code does that.
- **Trials need isolated cloud workspaces.** A trial's isolation is a fresh workspace at a recorded
  commit. The existing extension that provisions the cloud instances has to offer that as a call.

## 3. Terms

- **Work item**: one request moving toward production. It has a submitter, a role and a history.
- **Pipeline**: the project's ordered list of stages, kept as files in the repository.
- **Stage**: a named phase with an entry gate and one or more steps.
- **Entry gate**: facts that must hold for work to start at this stage. Gates read present facts,
  never history, so work that was helped by hand can join at any stage whose gate it meets.
- **Step**: one unit of work inside a stage. Four kinds: a command, an agent step (a fresh chat with a
  brief), a Sova action (land, release, deploy), or a person's decision.
- **Checkpoint**: the record written before and after a step: everything it was given and everything
  it produced.
- **Harness**: everything that shapes how agents do the work: context files, skills, project modes,
  profiles, playbooks, the pipeline definition, checks, the review kit, and the models and efforts.
- **Trial**: a step or a whole run executed again from recorded checkpoints, in isolation, usually
  with one harness element changed. A trial never lands anything.

## 4. The design rule that keeps this mostly an extension

**Every agent step starts a fresh chat from an input bundle of files.** A step never continues
someone else's conversation.

This one rule gives the checkpoints for free. The boundary between two steps is a set of files plus a
commit, so the inputs are known exactly, and retrying a step means starting a new chat on the same
bundle. It also avoids the parts of Sova an extension cannot reach: it needs no rewinding or
regenerating of a chat, no speaking as the user, and no forking, which Sova refuses for a session on
a remote target.

A step's input bundle holds:

- the repository commit it starts from;
- the work item's request record (the steering conversation, reduced to decisions with quotes);
- the outputs of earlier steps that this step declares it reads;
- the step's own definition (brief, profile, model, effort, mode, limits), with its hash;
- a manifest of the harness in force: hashes of the context files, skills, project modes and pipeline
  files at that commit, plus Sova's version.

A step's output record holds: its verdict, the commit it produced, its report, the ids of the chats
it ran, their cost and time by model, and its log. Bundles and records live on the shared disk.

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

- **Every tool a chat has**, through the company extension's proxying, under the chat's sandbox,
  recorded in the transcript like any other call.
- **Deterministic control of teams.** The scripted chat can call `team_create` and `agent_spawn`,
  and each member takes its own `backend`, `model` and `effort`
  (`pi-config/extensions/subagents/README.md`). The script decides who works on what and on which
  model; the members are real models. This is the team-based implementation step, and it is where a
  trial swaps one member's model or effort.
- **Sova's own bookkeeping.** The scripted chat can call `worktree` to make a tracked worktree and to
  mark its branch done, and `project_verbs` to run the project's tests.
- **The exact input of each of its turns.** The request it receives holds the system prompt, the
  tool definitions and the whole conversation as sent.

A step can mix the two: the script answers the turns it can decide and passes the others to a real
model.

Limits. The scripted model sees only what a model sees, so it cannot answer a dialog or count as
the person. It avoids dialogs by choosing its calls. Settings → Models can turn any model off, this
one included.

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
4. **Implement.** A team-based build in its own worktree, with spec mode on. The lead chat runs on
   the scripted model (section 4.1); its members are real models.
5. **Verify.** The project's checks, a review, the spec's evidence, and an agent's judgement of the
   result against the request record.
6. **Land.** Sova's merge queue, unchanged.
7. **Release**, then 8. **Deploy.** Sova's release and deploy verbs, unchanged.
9. **Observe.** Post-deploy checks. The outcome is written back to the work item.

Entry points: a product manager enters at 1. A technical product manager enters at 2 or 3, or at 4
with a branch that already holds a partial implementation. Work an engineer helped with enters at 5.

Every failure is classified, because the class decides who hears about it:

| Class | Goes to |
| --- | --- |
| The work is wrong | The step's own chat, as a request it answers Fixed, Needs you or Can't |
| The request is ambiguous | The submitter, as a card in their steering chat |
| The harness lacked knowledge, a check or a constraint | The harness developer's inbox, with the checkpoint |
| A machine or setup failure | A retry, then the harness developer |

The third row is the product: it turns each stalled item into a specific, replayable harness defect.

## 6. What the harness developer gets

- **Run explorer.** Every work item as a timeline of steps. Each step shows its inputs, outputs,
  verdict, cost, time and the chats it ran.
- **Retry step.** Runs one step again from its checkpoint, on the current harness or on a variant.
- **Replay run.** Runs a past work item again from any stage, with a variant applied to every step.
- **Variants.** A variant is a change to one harness element: a model or effort for one step or one
  team member, an edited context file or skill, a different check, a different step brief.
  File-based elements are a commit on a scratch branch; model and effort are parameters.
- **Compare.** Original against trial, or two trials: verdicts, the difference in what was produced,
  cost and time. A trial can repeat N times so noise is visible before a conclusion is drawn.
- **Experiments.** A fixed set of past work items used as a regression suite for a harness change.
- **Promote.** A variant that wins becomes a branch that lands through the merge queue like any
  other change.

In a trial the land, release and deploy steps run as dry runs or are skipped.

## 7. What is already possible as an extension

Verified against the table of closed doors in `server/extension-doors.ts` and the catalogue in
`shared/commands/`. An extension's key opens every route the operator's token opens except the ones
that table lists and the approvals that need a person's own click (`server/page-only.ts`).

| Need | How |
| --- | --- |
| Run the engine | The extension's program, started by Sova (`§app.extensions/program`) |
| Hear what happens | `/ws/events`: sessions, turns, attention, cards, chats (`§app.events/names`) |
| Start a chat | `session.create` with a folder and a profile |
| Set its model, effort, mode | `session.configure`, which the door table does not close |
| Brief it | `session.send`, labelled "From {extension}" |
| Make tool calls from code | A chat on the pipeline's scripted model (section 4.1) |
| Drive a team, a model per member | `team_create` and `agent_spawn`, called by the scripted chat |
| A tracked worktree, a branch marked done | The `worktree` tool, called by the scripted chat |
| Read every chat | `"reads": ["chats"]`, with a folder of its own in each chat home |
| Ask a person | Its own transcript card types, which it raises and whose answers it reads |
| Cost and time | `chat.usage`, per chat and per helper, by model |
| Read the merge queue | `merge.status`, `merge.logs`, `merge.live`, `merge.events` |
| Show things | Its page at `#/ext/<id>` and a home card, on each person's own Sova |
| Let an agent trigger it | An MCP server the project declares in `.mcp.json`, approved once |
| Persona tools | A project profile that removes Shell and Edit files for steering chats |

Two things already work in this deployment without any change:

- **A person can land from their own Sova.** A click on Land in a local Sova is proven to the master
  and passes there (`server/mesh/click-proof.ts`). The same holds for a merge queue decision.
- **The merge queue's feedback loop reaches chats the extension started.** A failed check goes back
  to that chat as a request, as for any chat.

## 8. Sova limitations

### 8.1 One optional mechanism covers the safety limits

With the scripted model, what still blocks the goal is a short list of deliberate refusals: Sova
will not let an extension land, release or deploy. For a private deployment the smallest change is
to let the operator switch named refusals off for one named extension, and to leave everything else
as it is.

**Extension grants.**

- An extension's description file (the file that already holds `"reads": ["chats"]`) gains an
  optional `grants` list of names.
- It is covered by the approval Sova already has. A changed description makes the extension read
  Changed until the operator approves it again on the master's Settings → Extensions.
- An extension that declares no grants behaves exactly as today, so Sova's rule that nothing moves
  when no extension asks for it still holds.
- The check is made in two places, each of which already asks "is this an extension?":
  `extensionDoorRefusal` (the door table) and `pageOnlyRefusal` (the click-only approvals the merge
  queue's routes use). Each door or approval names the grant that opens it.
- Each rule in this area has a test (`server/extension-doors.test.ts` and its neighbours), and the
  tests change with it.

| Grant | Opens | Solves |
| --- | --- | --- |
| `land` | `merge.add`, and cancelling its own entries | L1 |
| `release` | Starting and continuing a release | L2 |
| `release-publish` | Publish, which cannot be undone | L2 |
| `deploy` | `deploy.plan`, `deploy.run`, `deploy.rollback` | L2 |
| `merge-try` | `merge.try` and stop-try | L3 |

In the fork the grants can be unscoped. An upstream version would want each grant limited to chats
the extension started and pinned to the pipeline's files, as schedule approvals are pinned to what
was shown.

### 8.2 The limits those grants remove

**L1. An extension cannot land a branch.** Every merge verb that changes anything is refused for a
key, in the door table and again as a click-only approval. Without the grant the pipeline stops at
"ready" and a person clicks Land.

**L2. An extension cannot release or deploy.** Every changing `release.*` and `deploy.*` verb is
refused: "That is the operator's to do." Without the grant a person clicks.

**L3. A dry run of the landing checks is closed.** `merge.try` changes nothing on the target but is
a merge verb. Without the grant the extension runs the checks from `.sova/project.json` itself,
which is a second implementation of the queue's rules and will drift.

### 8.3 Limits the scripted model removes

These were on the list before section 4.1. None needs a change now.

- **Starting a project's coding chat with a worktree** is closed to a key
  (`project.coding.start`). The scripted chat calls the `worktree` tool instead.
- **Starting a playbook run** needs a person's click at the master's own page, which a linked
  computer cannot prove. The scripted chat forms the team itself, with a model per member.
- **Answering a chat's dialog** is closed to a key. The scripted chat chooses calls that open none.
  A real-model member can still open one; the pipeline watches `attention.changed` and hands a
  stalled chat to a person.
- **An extension's message is never the person's word.** The pipeline never needs it to be.

### 8.4 Missing features, none needed to start

Each has a workaround, so none belongs in the first fork change.

**L4. The exact model input of a real model's turn is not readable.** `session.context.view` gives
each part of the context with an estimated size, `session.tools.get` the tools as they are now, and
`session.context.file` a context file's text. I found no read that returns the system prompt and tool
definitions exactly as a past turn sent them, or which Sova version a chat was running then. *I did
not prove there is none.* Workaround: record what is readable at step start, plus the server's
version. The scripted model's own turns are not affected. A further option is to route real models
through the pipeline's endpoint as a recording pass-through; that works only for providers that
speak the OpenAI-compatible protocol, and not for Claude Code chats.

**L5. A trial chat is an ordinary chat.** It appears in the lists and in Needs you, and a branch it
makes gets a Land row. Workaround: tag, group and archive them, and run trials on a detached commit.

**L6. The event stream stops at the chat.** `/ws/events` has no events for a merge queue entry, a
branch marked done, a release step or a helper. Workaround: poll `merge.events` and the session
list.

**L7. Extension screens belong to their own host.** Row chips and session menu entries are never
shown for a session on another host (`§app.extensions/row-chips`, `§app.extensions/session-menu`).
In this deployment every working session is on another host, so those two places are unusable. I did
not verify whether reply chips and an extension's own card views cross the mesh; cards Sova draws
from data should. Workaround: status lives on the extension's page and in data cards raised on the
master.

**L8. A project's own minor mode cannot be named when a chat is started.** Profiles and
`session.configure` name only the built-in modes (`agents/modes/overview.md`). Workaround: put a
persona's instructions in a skill or the first message.

**L9. No place for an extension on the project page or the session pane.** The places are: under a
reply, a session row, a home card, a list declaration and the session menu. Workaround: the
extension's page.

### 8.5 Not limitations

- Marking a branch done is the owning chat's act only. The scripted chat owns its branch, so it marks it.
- Sova's settings are closed to a key, but project profiles are files in the repository, which is
  where a pipeline's profiles belong.
- Changing Sova's own harness (its mode texts and system prompt) per trial is impossible in one
  server by design. The first version limits variants to models, efforts and the project's own files.

## 9. Order of work

| Phase | Delivers | Needs from the fork |
| --- | --- | --- |
| 1 | Engine on the master with its scripted model, pipeline files, checkpoints on the shared disk, command and agent steps, the run explorer. Work stops at "ready"; a person clicks Land from their own Sova. | Nothing |
| 2 | Team implementation driven by the scripted chat, with a model per member | Nothing |
| 3 | Retry step and replay run on file and model variants, compare, cost | Nothing |
| 4 | Specify and route stages, questions by role, the harness inbox | Nothing |
| 5 | The grants mechanism with `land`, `release` and `deploy`: unattended to production | Section 8.1 |
| 6 | `merge-try`: faithful landing trials | A name on the list |

Phases 1 to 4 change nothing in Sova and already serve all three roles up to "ready". The fork
carries one change, the grants mechanism, and it is needed only for the last unattended steps.

If these are ever offered upstream: Sova's contributing guide asks that behaviour changes start as
an issue and prefers changes that make Sova extensible. The grants mechanism is one such change.

## 10. Open questions

1. **Where does the repository live?** If edits go over the network to a cloud instance, the working
   tree is there and not on the master's disk. Sova's worktrees, its "ready to land" reading and its
   merge queue all work on a repository the master can read. If the master has no such checkout,
   landing cannot go through Sova's merge queue at all: it becomes a step of the pipeline's own,
   made of tool calls, and the `land` grant is not needed.
2. **Are Sova's merge queue, release and deploy in use on the master today?** The grants in section
   8.1 matter only for the ones that are.
3. **How close is close enough?** The route stage decides whether a product manager's request can
   run unattended. That threshold is a product decision and should start strict.
4. **Approvals in trial copies.** A changed project mode with tools, or a changed `.mcp.json`, waits
   for a click before a chat may use it. A variant that edits either will stall an automated trial.
   I did not verify how this behaves in a linked worktree.
5. **Sandbox.** I did not check which sandbox state a chat started by a key gets.
