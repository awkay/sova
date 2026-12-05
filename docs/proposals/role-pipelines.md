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

- **A master Sova on a dedicated node** runs every chat. Tools are proxied to cloud instances that
  hold the real resources (REPLs, containers). Session data is on a shared disk mounted everywhere.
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
4. **Implement.** A team-based build in its own worktree, with spec mode on.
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

Most of what blocks the goal is a deliberate refusal: Sova will not let an extension act as the
person. For a private deployment the smallest change is to let the operator switch named refusals off
for one named extension, and to leave everything else as it is.

**Extension grants.**

- An extension's description file (the file that already holds `"reads": ["chats"]`) gains an
  optional `grants` list of names.
- It is covered by the approval Sova already has. A changed description makes the extension read
  Changed until the operator approves it again on the master's Settings → Extensions.
- An extension that declares no grants behaves exactly as today, so Sova's rule that nothing moves
  when no extension asks for it still holds.
- The check is made in three places, each of which already asks "is this an extension?":
  `extensionDoorRefusal` (the door table), `yourClickRefusal` and `pageOnlyRefusal` (the click-only
  approvals), and `extensionFrameRefusal` (frames into a chat). Each door or approval names the
  grant that opens it.
- Each rule in this area has a test (`server/extension-doors.test.ts` and its neighbours), and the
  tests change with it.

| Grant | Opens | Solves |
| --- | --- | --- |
| `land` | `merge.add`, and cancelling its own entries | L1 |
| `merge-try` | `merge.try` and stop-try | L7 |
| `release` | Starting and continuing a release | L2 |
| `release-publish` | Publish, which cannot be undone | L2 |
| `deploy` | `deploy.plan`, `deploy.run`, `deploy.rollback` | L2 |
| `coding-start` | Starting a project coding chat with a worktree | L3 |
| `playbook-start` | Start on a playbook run's card | L4 |
| `dialogs` | Answering a chat's dialog | L5 |

In the fork the grants can be unscoped. An upstream version would want each grant limited to chats
the extension started and pinned to the pipeline's files, as schedule approvals are pinned to what
was shown.

### 8.2 The limits those grants remove

**L1. An extension cannot land a branch.** Every merge verb that changes anything is refused for a
key, in the door table and again as a click-only approval. Without the grant the pipeline stops at
"ready" and a person clicks Land.

**L2. An extension cannot release or deploy.** Every changing `release.*` and `deploy.*` verb is
refused: "That is the operator's to do." Without the grant a person clicks.

**L3. An extension cannot start a project's coding chat with a worktree.** `project.coding.start`
sits under the overseer routes, which are closed as a group. Without the grant the extension creates
a plain chat and asks it, in the brief, to make its own worktree.

**L4. An extension cannot start a playbook run.** A playbook's description is the best fit for a
team step: it declares the teams, each member's models in order, the steps and the stop points, and
`playbook.run.edit` already lets anyone set a member's model and effort. But Start passes only on a
person's click at the master's own page. It is not among the clicks a linked computer can prove, so
today nobody can press it from their local Sova either. Without the grant the pipeline uses a
Delegate-mode chat that forms its own teams, and cannot set each member's model.

**L5. An extension cannot answer a chat's dialog.** An unattended chat that opens one stalls.
Without the grant the pipeline uses profiles with alignment off and a sandbox state that asks
nothing, watches `attention.changed`, and hands a stalled chat to a person.

**L6. An extension's message is never the person's word.** `session.send` arrives marked as another
party. No grant is proposed: the design rule in section 4 never needs to speak as the person.

**L7. A dry run of the landing checks is closed.** `merge.try` changes nothing on the target but is
a merge verb. Without the grant the extension runs the checks from `.sova/project.json` itself,
which is a second implementation of the queue's rules and will drift.

### 8.3 Missing features, none needed to start

Each has a workaround, so none belongs in the first fork change.

**L8. The exact model input of a turn is not readable.** `session.context.view` gives each part of
the context with an estimated size, `session.tools.get` the tools as they are now, and
`session.context.file` a context file's text. I found no read that returns the system prompt and tool
definitions exactly as a past turn sent them, or which Sova version a chat was running then. *I did
not prove there is none.* Workaround: record what is readable at step start, plus the server's
version.

**L9. A trial chat is an ordinary chat.** It appears in the lists and in Needs you, and a branch it
makes gets a Land row. Workaround: tag, group and archive them, and run trials on a detached commit.

**L10. The event stream stops at the chat.** `/ws/events` has no events for a merge queue entry, a
branch marked done, a release step or a helper. Workaround: poll `merge.events` and the session
list.

**L11. Extension screens belong to their own host.** Row chips and session menu entries are never
shown for a session on another host (`§app.extensions/row-chips`, `§app.extensions/session-menu`).
In this deployment every working session is on another host, so those two places are unusable. I did
not verify whether reply chips and an extension's own card views cross the mesh; cards Sova draws
from data should. Workaround: status lives on the extension's page and in data cards raised on the
master.

**L12. A project's own minor mode cannot be named when a chat is started.** Profiles and
`session.configure` name only the built-in modes (`agents/modes/overview.md`). Workaround: put a
persona's instructions in a skill or the first message.

**L13. No place for an extension on the project page or the session pane.** The places are: under a
reply, a session row, a home card, a list declaration and the session menu. Workaround: the
extension's page.

### 8.4 Not limitations

- Marking a branch done is the owning chat's act only. The pipeline asks the chat to do it.
- Sova's settings are closed to a key, but project profiles are files in the repository, which is
  where a pipeline's profiles belong.
- Changing Sova's own harness (its mode texts and system prompt) per trial is impossible in one
  server by design. The first version limits variants to models, efforts and the project's own files.

## 9. Order of work

| Phase | Delivers | Needs from the fork |
| --- | --- | --- |
| 1 | Engine on the master, pipeline files, checkpoints on the shared disk, command and agent steps, the run explorer. Work stops at "ready"; a person clicks Land from their own Sova. | Nothing |
| 2 | Retry step and replay run on file and model variants, compare, cost | Nothing |
| 3 | Specify and route stages, questions by role, the harness inbox | Nothing |
| 4 | The grants mechanism, with `coding-start`, `playbook-start` and `dialogs`: team implementation with per-member models | Section 8.1 |
| 5 | `land`, `release`, `deploy`: unattended to production | Grants only, already built |
| 6 | `merge-try`: faithful landing trials | Grants only |

Phases 1 to 3 change nothing in Sova and already serve the harness developer. The fork carries one
change, the grants mechanism, and each later phase only adds a name to an extension's list.

If these are ever offered upstream: Sova's contributing guide asks that behaviour changes start as
an issue and prefers changes that make Sova extensible. The grants mechanism is one such change.

## 10. Open questions

1. **How are tools proxied to the cloud instances?** If through Sova's remote targets, a session
   there cannot be forked, which section 4 already avoids. If through the existing extension, the
   pipeline needs its call for "a fresh workspace at this commit".
2. **Where do the merge queue's checks run?** The queue runs them in a merge copy beside the project
   on the master. If the project's checks need the cloud resources, that has to work from there.
3. **How close is close enough?** The route stage decides whether a product manager's request can
   run unattended. That threshold is a product decision and should start strict.
4. **Approvals in trial copies.** A changed project mode with tools, or a changed `.mcp.json`, waits
   for a click before a chat may use it. A variant that edits either will stall an automated trial.
   I did not verify how this behaves in a linked worktree.
5. **Sandbox.** I did not check which sandbox state a chat started by a key gets.
