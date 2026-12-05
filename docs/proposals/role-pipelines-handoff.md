# Role pipelines: analysis so far, and what the next session needs

This is the hand-off for [role-pipelines.md](role-pipelines.md), the plan. Read the plan first. This
file records how the plan was reached, what was checked and what was not, and which pieces a later
session needs access to before any of it is built.

Everything here was read from Sova at commit `209b9ae5` (4 December 2026). Nothing was run. The
session that wrote it could see only this repository: not the company's extension, not the master,
not the code node.

## 1. What was asked for

One automation that carries work from a request to production, for three roles:

- **Product manager.** Steers on business concerns only, which are recorded. Knows nothing useful
  about code. A feature close to existing ones should be able to reach production unattended.
- **Technical product manager.** Writes unambiguous specs without reading code or reviews. May
  enter the automation part-way, for example with a partial implementation that serves as a clearer
  spec.
- **Harness developer.** Watches the other two flows and improves how often and how cheaply they
  succeed, by changing architecture, low-level docs, constraints and checks. Needs a checkpoint
  between every two steps with all inputs known, a "retry that step" action after changing one
  element, a replay of any past work through the whole automation on another model or effort, and
  cost figures for all of it.

Constraints given:

- Everyone uses the same screens. Everything is visible, and everything can be debugged by the
  harness developer. The views must make clear what is happening, and a person must be able to
  enter the automation with state they already have and retry a phase.
- The automation is started by automation or from inside a session.
- Its script has the same tools a chat has, can use models through Sova, and can itself act like a
  model although it is deterministic code.
- It should be an extension as far as possible. Changes to Sova stay in the fork for now, as small
  as possible and off unless configured.

## 2. The deployment, as described

- A master Sova on a dedicated node runs every chat.
- The code and its running resources (REPLs, containers) are on another cloud node. There is no
  checkout on the master. A company extension proxies each tool call to that node over AWS SSM.
- Session data goes to a shared disk mounted everywhere.
- Each person runs a local Sova as their screen and creates sessions on the master over the mesh.
- Everyone may see everything; the network is private.
- The company already has an extension that records everything that happens in sessions.

## 3. How the plan got its shape

Each turn below changed the design. A later reader should not reopen these without new facts.

1. **Not in Sova's core.** The first proposal built pipelines into Sova. The owner of this fork is
   a contributor to Sova, not its maintainer, and wants extension work. Dropped.
2. **Extension first, with a list of refusals to relax.** An extension's key is refused at a fixed
   list of doors (`server/extension-doors.ts`): landing, releasing, deploying, starting a playbook,
   answering a dialog, speaking as the person, rewinding a chat. The second proposal added an
   optional `grants` list to the extension's description file to switch chosen refusals off.
3. **The script must make tool calls itself.** Tools are where the proxying to the code node
   happens, so an extension's program cannot touch the code any other way. Sova's own tests run
   chats on a scripted stand-in model. The same arrangement gives deterministic code a chat's full
   tool set. This became rule 4.1 of the plan and removed most of the grants.
4. **No checkout on the master.** Sova's merge queue, tracked worktrees, project verbs, release and
   deploy all work on a repository the Sova host can read. With none there, they do not apply, and
   landing, releasing and deploying become scripted tool calls. The refusals around them never come
   up. The grants mechanism was dropped altogether; one line about it survives in the plan (L3) as
   a fallback.
5. **Retry needs the far workspace restored.** A checkpoint that holds only chat text cannot retry
   a phase. Rule 4.3 adds the workspace: files as a commit on a checkpoint ref, running resources
   rebuilt from declared commands.

The result: **no change to Sova is required.** Six would help (plan, section 8.3).

## 4. What was established, and where

| Claim | Where to check |
| --- | --- |
| An extension's key works only on its own host's main listener | `.sova/spec/claims/app/extensions.md` (`backend-key`) |
| The doors closed to an extension's key | `server/extension-doors.ts`, whole file |
| Approvals that need the person's own click, playbook Start among them | `server/page-only.ts`, `server/playbook-runs/routes.ts` |
| A click on a linked computer's page can prove some approvals, the merge verbs among them | `server/mesh/click-proof.ts` |
| An extension may create a chat, set its model, effort and mode, send it a labelled message, read its usage | `shared/commands/sessions.ts`; none is in the door table |
| A chat can run on a scripted OpenAI-compatible endpoint named in `models.json` | `scripts/harness-wire-e2e-mock-llm.mjs`, `server/testing/hermetic-server.ts` |
| A team member takes its own backend, model, effort, tools, system prompt and folder | `pi-config/extensions/subagents/README.md` |
| Sova draws status, table, checklist, question and button cards from data, and a status card updates in place | `.sova/spec/claims/chat/transcript-cards.md` |
| Row chips and session menu entries are not shown for a session on another host | `.sova/spec/claims/app/extensions.md` (`row-chips`, `session-menu`) |
| A fork opens in the source's folder only, and is refused for a session on a remote target | `server/session-fork-routes.ts` |
| A chat with no sandbox entry starts as "Subagents only" when the policy file's `defaultOn` is false, which is how it ships; the sandbox is not enforced on a remote target | `.sova/spec/claims/chat/sandbox.md` |

## 5. Found late: Sova already ships remote targets

`pi-config/extensions/remote/` runs a session's tools on another machine. It was read after the plan
was written, and it matters because the company extension may be built on it or beside it.

What it does:

- A target is an entry in the agent directory's `targets.json`: an ssh host, a host reached through
  AWS SSM, a docker container, an incus cell, or one of those reached through another target.
- In a session on a target, `bash`, `read`, `write`, `edit`, `ls`, `find` and `grep` run on the far
  side. The model's prompt names the far folder.
- Sova creates such a session with `POST /api/sessions { target, remoteCwd }`, in a local
  placeholder folder that maps back to the far path. The server reads `targets.json` fresh on each
  use.

What it means for the plan, **if the company extension works this way**:

- **Workers must be pi workers.** In a remote session any other backend is refused; a Claude Code
  member runs as a pi worker on the Claude Code provider. A member's folder is a far path. This
  limits the `backend` choice in rule 4.1 and nothing else.
- **The target's `AGENTS.md` is not loaded into the prompt** (the guide lists it as a known limit).
  That answers part of open question 1: context files do not arrive by themselves. If the same
  holds for the company extension, the pipeline must supply them, which suits the plan: what a step
  is told becomes an explicit, recorded input, and a trial with an edited context file is a
  different input bundle.
- **A container on the code node can be a target of its own**, reached through the node's entry.
  That is a candidate for the isolated workspace a trial needs (open question 2): one container per
  trial, checked out at the checkpoint.
- **Forks and the sandbox** do not apply to remote sessions. The plan uses neither.

Not checked: whether an extension's key may pass `target` and `remoteCwd` to that route (the
catalogue's `session.create` names only `cwd`, `profile` and `prompt`), and whether a session keeps
working when its target's entry changes under it.

## 6. What was not verified

- Nothing was run. The scripted model has precedent in Sova's tests, but it has not been tried with
  the company extension's tools, with `team_create`, or on the master.
- Whether any read returns the system prompt and tool definitions exactly as a past turn sent them.
  None was found (`server/context-tab.ts` gives parts with estimated sizes).
- Whether an extension's own card views show in a chat viewed from another host. The plan avoids
  the question by using only cards Sova draws from data.
- Whether data cards posted on the master show and update for a person viewing over the mesh. The
  spec's wording suggests yes; no line says so.
- Which sandbox state a chat created by an extension's key actually gets on the master.
- Whether a chat on the scripted model can be given the same extensions and tools as a real one in
  every case, including the company extension's.

## 7. What the next session needs

Give it read access to these, in this order of value. For each, the questions it should answer.

**A. The company extension that proxies tools over SSM.**

1. Is it built on `pi-config/extensions/remote/` and `targets.json`, a fork of it, or separate?
2. Which tools does it replace? Do `team_create`, `agent_spawn` and MCP tools also reach the far
   side, or only the file and shell tools?
3. What is a session's folder on the master, and what is in it?
4. How does a session learn which far workspace is its own? Can two sessions have two different
   workspaces on the same node at once?
5. Which worker backends work in its sessions?

**B. How a chat on the master gets its context files and skills.**

1. Where do `AGENTS.md`, the skills and the project's `.sova/` files come from when the repository
   is not on the master: copied to the placeholder, read from the shared disk, injected by the
   extension, or absent?
2. Can they differ per session? A trial with one edited context file depends on it.

**C. The code node's provisioning.**

1. How is a workspace made today: by hand, by a script, per person, per session?
2. Can a fresh one be made at a named commit on request, and several at once?
3. Which running resources does work depend on (REPLs, containers, databases), which hold state
   that a retry would need back, and how is each started?
4. How does code reach production today: the commands for merge, release and deploy, and where
   they run.

**D. The recording extension and the shared disk.**

1. What it records, in which layout, keyed by what.
2. Whether it already captures each turn's request to the model. If it does, limitation L1 is
   solved outside Sova.
3. Whether a local Sova can read the shared disk directly, which the plan's local screens assume.

**E. The master's configuration.** Its `models.json` (providers only, no keys), `targets.json`, the
sandbox policy file, the installed extensions, and how local Sovas are linked to it. No credentials
are needed for any of this; leave them out.

## 8. First steps for the next session

1. Answer sections 7A and 7B. They decide whether rules 4.1 and 4.2 of the plan hold as written.
2. Prove the scripted model on a hermetic server (`pnpm run dev:hermetic`): a provider entry
   pointing at a small endpoint that answers with a `bash` call, then with a `team_create` call.
   This is the plan's one load-bearing assumption and it costs an hour to test.
3. Answer 7C and write the checkpoint and restore commands for one real workspace by hand.
4. Then start phase 1 of the plan's order of work.

Rules for that session: the fork is public, so no keys, hostnames, addresses, account ids or home
paths go into it; work stays on a branch of the fork; a change to Sova itself is proposed to the
fork's owner before it is written.
