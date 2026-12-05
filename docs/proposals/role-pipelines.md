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

## 2. Terms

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

## 3. The design rule that keeps this mostly an extension

**Every agent step starts a fresh chat from an input bundle of files.** A step never continues
someone else's conversation.

This one rule gives the checkpoints for free. The boundary between two steps is a set of files plus a
commit, so the inputs are known exactly, and retrying a step means starting a new chat on the same
bundle. It also avoids the parts of Sova an extension cannot reach: it needs no rewinding or
regenerating of a chat, and no speaking as the user.

A step's input bundle holds:

- the repository commit it starts from;
- the work item's request record (the steering conversation, reduced to decisions with quotes);
- the outputs of earlier steps that this step declares it reads;
- the step's own definition (brief, profile, model, effort, mode, limits), with its hash;
- a manifest of the harness in force: hashes of the context files, skills, project modes and pipeline
  files at that commit, plus Sova's version.

A step's output record holds: its verdict, the commit it produced, its report, the ids of the chats
it ran, their cost and time by model, and its log.

## 4. Stages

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

## 5. What the harness developer gets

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

## 6. What is already possible as an extension

Verified against the table of closed doors in `server/extension-doors.ts` and the catalogue in
`shared/commands/`. An extension's key opens every route the operator's token opens except the ones
that table lists.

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
| Running copies | The instance verbs `create`, `up`, `test` and `down` are not in the door table |
| Read the merge queue | `merge.status`, `merge.logs`, `merge.live`, `merge.events` |
| Show things | Its page at `#/ext/<id>`, a home card, row chips, a session menu entry, reply chips |
| Let an agent trigger it | An MCP server the project declares in `.mcp.json`, approved once |
| Persona tools | A project profile that removes Shell and Edit files for steering chats |

The merge queue's own feedback loop also works unchanged for a chat the extension started: a failed
check goes back to that chat as a request.

## 7. Sova limitations that need to change

Ordered by how much of the goal each one blocks. "Workaround" is what the extension can do today
without the change.

### Blocks reaching production unattended

**L1. An extension cannot land a branch.**
Every merge verb that changes anything, and every write under `/api/merge-queue`, is refused for a
key: "Only the user lands a branch or answers the merge queue."
*Change:* a **pipeline grant**. The operator approves, with their own click on Sova's page, that a
named extension may queue branches for a named project, limited to branches owned by chats that
extension started, at a commit the chat marked done. The grant is pinned to a fingerprint of the
pipeline's files, and a changed pipeline pauses it until approved again. Sova already has both
halves of this pattern: schedule approvals are pinned to what was shown, and an extension can be
allowed to link computers without asking (`EXTENSION_OPENINGS`, `§mesh.lan/proposal-trust`).
*Workaround:* none that keeps the flow unattended. The pipeline stops at "ready" and a person clicks
Land.

**L2. An extension cannot release or deploy.**
Every changing `release.*` and `deploy.*` verb is refused: "That is the operator's to do."
*Change:* the same grant, with separate scopes for starting a release, publishing it, and deploying
to named targets. Publish cannot be undone, so it should be its own scope.
*Workaround:* a person clicks.

**L3. A merge queue decision can only be answered by the user.**
When the queue stops for a decision, `merge.answer` is closed to a key.
*Change:* none proposed. A decision is exactly what should reach a person. The pipeline needs only to
route it to the right role, which needs L11.

### Blocks the team-based implementation step

**L4. An extension cannot start a project's coding chat with a worktree.**
`project.coding.start` sits under the overseer routes, which are closed as a group. Building from an
approved spec draft (`draft-specs/:sid/build`) is closed too.
*Change:* let a key start a coding chat in a project with a tracked worktree, either by moving that
route out from under the overseer door or by adding a worktree option to `session.create`.
*Workaround:* create the chat in the project folder and ask it, in the brief, to make its own
worktree with its `worktree` tool. This depends on the agent doing as asked.

**L5. An extension cannot start a playbook run.**
A playbook's description (`playbook.json`) is the best fit for a team step: it declares the teams,
each member's models in order, the steps and the stop points, and `playbook.run.edit` already lets
anyone set a member's model and effort. But Start is one of the approvals that pass only on the
person's own click in Sova's page (`yourClickRefusal` in `server/playbook-runs/routes.ts`,
`§app.access/your-click`), and it has no catalogue command.
*Change:* allow Start under the grant in L1, for playbooks the grant names. There is a precedent: a
schedule the person approved already starts its playbook with no click.
*Workaround:* a Delegate-mode chat forms its own teams. The pipeline then cannot set each member's
model, which weakens the model and effort trials.

**L6. An extension's message is never an instruction from the chat's principal.**
`session.send` is the only way a key speaks, and it arrives marked as another party. A key cannot
answer a chat's dialog or an alignment question, steer, rewind or regenerate. An unattended chat
that opens any dialog stalls.
*Change:* for a chat an extension started under a grant, let that extension answer the dialog kinds
the grant lists. It would still never count as the user's word for landing.
*Workaround:* profiles with alignment off and a sandbox state that asks nothing; watch
`attention.changed` and hand a stalled chat to a person.

### Blocks faithful trials

**L7. The exact model input of a turn is not readable.**
`session.context.view` gives each part of the context with an estimated size, `session.tools.get`
gives the tools as they are now, and `session.context.file` gives a context file's text. I found no
read that returns the system prompt and tool definitions exactly as a past turn sent them, or which
Sova version a chat was running then. A chat keeps running older code until it reloads, so the
server's version is not the chat's. *I did not find such a read; confirm before building on this.*
*Change:* a snapshot read: for a chat and a turn, the exact prompt, tool definitions, model, effort,
modes and Sova version, or a hash with a way to fetch the text.
*Workaround:* record what is readable at step start and accept that Sova-level changes between
original and trial are invisible.

**L8. A dry run of the landing checks is closed.**
`merge.try` and the dry-run routes change nothing on the target, but they are merge verbs, so the
door table closes them.
*Change:* open `merge.try` and stop-try to a key.
*Workaround:* the extension runs the checks from `.sova/project.json` itself. That is a second
implementation of the queue's rules, reruns and flaky handling, and it will drift.

**L9. A trial chat is an ordinary chat.**
It appears in the lists and in Needs you, raises notifications, and a branch it makes gets a Land
row.
*Change:* a class of chat owned by an extension, kept out of the lists unless asked for and never
offered Land, as the merge queue's own chats are (`§app.merge-queue/chats`).
*Workaround:* tag, group and archive them; run trials on a detached commit so no branch appears.

**L10. A chat can only be forked into its own folder.**
`session.fork` opens the fork in the source chat's folder and refuses while helpers are working.
*Change:* a folder option on fork.
*Workaround:* the design rule in section 3 makes this unnecessary for step retries. It matters only
for retrying from the middle of a step.

### Limits visibility

**L11. The event stream stops at the chat.**
`/ws/events` has no events for a merge queue entry or run, a branch marked done, a release step, or
a helper starting and finishing.
*Change:* add those names. The stream's rule is additions only.
*Workaround:* poll `merge.events`, the session list and the insights reads.

**L12. An extension has five places on Sova's screens.**
They are: under a reply, a session row's chips, a home card, a list declaration and the session
menu (`SCREEN_PLACES`, `MENU_PLACES`). There is no place on the project page, the session's side
pane or the merge queue screen.
*Change:* a project-page tab place and a session-pane section place, under the existing rule that
extension content is data Sova draws or a walled frame.
*Workaround:* the board and the run explorer live on the extension's own page, and a chat shows its
work item as a card.

**L13. A project's own minor mode cannot be named when a chat is started.**
A project can define modes in `.sova/minor-modes/`, but profiles and `session.configure` name only
the built-in ones (`agents/modes/overview.md`). So the pipeline cannot start a steering chat in a
"product manager" mode.
*Change:* let a project profile name a project mode.
*Workaround:* put the persona's instructions in a skill or in the first message.

**L14. Sova has no roles.**
It is built for one local user. A product manager in a chat sees tool calls and diffs like anyone
else. The existing recording extension identifies who typed what; Sova itself draws no role-specific
view.
*Change:* none needed for the goal as stated, since "does not need to look" is not "must not see".
A plain view of an ordinary chat, like the one outsiders get in a gathering session, would be a
separate feature.

### Not limitations

- Marking a branch done is the owning chat's act only. The pipeline asks the chat to do it, and the
  chat should be the one to judge it.
- Yours profiles and Sova's settings are closed to a key, but project profiles are files in the
  repository, which is where a pipeline's profiles belong.
- Changing Sova's own harness (its mode texts and system prompt) per trial is impossible in one
  server by design. A trial of those needs a second Sova, as the A/B cycle playbook already does.
  The first version should limit variants to models, efforts and the project's own files.

## 8. Order of work

| Phase | Delivers | Needs from Sova |
| --- | --- | --- |
| 1 | Engine, pipeline files, checkpoints, command and agent steps, the run explorer. Work stops at "ready"; a person clicks Land. | Nothing |
| 2 | Retry step and replay run on file and model variants, compare, cost | Nothing; better with L7 and L9 |
| 3 | Specify and route stages, questions by role, the harness inbox | Nothing; better with L13 |
| 4 | Team implementation with per-member models | L4, L5, L6 |
| 5 | Unattended landing, release and deploy | L1, L2 |
| 6 | Faithful landing trials, live status in Sova's screens | L8, L11, L12 |

Phases 1 to 3 are extension work alone and already serve the harness developer. The grant in L1 is
the single change the rest of the goal waits on, so it is worth raising with Sova's owner first.

Two ways to get the changes:

- **Upstream.** Sova's contributing guide asks that behaviour changes start as an issue and prefers
  changes that make Sova extensible. Every item in section 7 is an addition to the extension
  contract. They group into three proposals: grants (L1, L2, L5, L6), driving chats (L4, L10, L13),
  and observing (L7, L8, L9, L11, L12).
- **In a fork.** `server/extension-doors.ts` says a door reopens by removing its row, with
  `server/extension-doors.test.ts` changed in the same commit. That opens the door to every installed
  extension, with no grant and no pin, so it suits a private deployment and not a proposal.

## 9. Open questions

1. **Where does the engine run?** This plan assumes the recording extension gives each person a Sova
   in the cloud and that the pipeline's program runs beside it. If several people share one Sova,
   the grant in L1 needs to say whose click approves it.
2. **Who may approve a grant?** The harness developer is the natural owner. Sova knows only "the
   operator".
3. **How close is close enough?** The route stage decides whether a product manager's request can
   run unattended. That threshold is a product decision and should start strict.
4. **Sandbox.** I did not check which sandbox state a chat started by a key gets, or whether a
   sandboxed chat can reach a scratch checkout the extension made.
5. **Approvals in trial copies.** A changed project mode with tools, or a changed `.mcp.json`, waits
   for a click before a chat may use it. A variant that edits either will stall an automated trial
   until someone approves it. I did not verify how this behaves in a linked worktree.
