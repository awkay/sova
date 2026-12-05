# Automation platform: decisions, evidence and what is unverified

Companion to [role-pipelines.md](role-pipelines.md), the overview. Read the overview first. This
file records how the design was reached, where each fact can be checked, and what nobody has run.

Sova was read at commit `4d26c9ab` (5 December 2026). The company's repositories were read at their
remote branch heads on the same day. **Nothing was run.**

This repository is public. The company's hostnames, account ids, addresses and repository locations
are deliberately left out; the people reviewing this know where those repositories are.

## 1. What the earlier proposal got wrong

The first version of the plan was written from Sova alone. Reading the company's repositories
changed it.

| Earlier assumption | What is there | Effect on the design |
| --- | --- | --- |
| A company extension proxies each tool call | Sova's own remote targets do it; the company extension writes one target per task box | Remote-session limits apply for certain: pi workers only, far `AGENTS.md` not loaded |
| A recording extension captures everything | Only Sova's sender recording is on. Transcripts are on the shared drive | The exact model input of a past turn is still not recorded |
| Each person's Sova reads run records from the shared drive | Laptops cannot mount the drive | The page goes through the join door |
| A chat the automation starts can run tools | The master's guard blocks it twice: no owning person, and no person's mark on the message | A new guard rule is the first thing to build |
| Tool calls are the only road to the code | The master can run a command on a box through its target | Checkpoint and restore use that directly |
| The master is a box | It is a plain cloud host with a service manager, a client of the box service | Host setup can add a model provider and install add-ons |
| There is no existing automation | The product repository has a mature software factory | The first automation is a port, and its lessons are available |
| Stages, roles and failure routing are the platform's | The owner wants all policy in the automation | The platform is mechanisms only |
| The tracker issue is the work item | Trackers are not to be coupled | The work item is the platform's own record |

## 2. Decisions, in order

1. **Not in Sova's core; an extension.** The fork's owner is a contributor, not the maintainer.
2. **Runs execute as the submitter**, not as a shared bot identity. Each person has an identity and
   sign-in defined in the cloud.
3. **The existing factory is ported to be the first automation.** Its object-storage artifacts are
   dropped in favour of the shared drive.
4. **The automation is the only gate**, source-control host included. It may ask for a person. Sova
   is not a gatekeeper.
5. **Models are whatever is configured**, selectable per step. No hard dependency on one vendor.
6. **Token source for now: any usable login in the pool**, with usage recorded against the submitter
   and the work item. A central pool with allocation rules comes later.
7. **A model gateway is out of scope for now.** The design leaves room for one.
8. **Who is asked is the automation's decision.** The platform delivers role-targeted messages and
   does not choose roles.
9. **General.** Trackers are for people's visibility and may be inputs, but nothing in the platform
   is coupled to one. Entry points, and the skipping of steps, are features of the automation.
10. **Sova supplies the model integration.** The platform adds artifact tracking, which Sova lacks.
11. **An automation is a statechart in the Fulcrologic statecharts library.**
12. **Expressions are interpreted**: Clojure through SCI, with host functions as the hooks into the
    platform, and JavaScript or TypeScript as an opt-in. Expressions may live in files. Iteration
    without compilation is a hard requirement.
13. **A decision model such as Jev is a candidate step kind.**

Withdrawn along the way: a change to Sova so that an extension's page could open a chat on another
computer. The change would be in the page's code, so every laptop would need a patched Sova. The
page shows the transcript instead.

## 3. Where each fact can be checked

### In Sova (this repository)

| Fact | Where |
| --- | --- |
| An extension's key may create a remote session; only a first prompt is refused | `server/app.ts`, `POST /api/sessions`, the `target` branch |
| The doors closed to an extension's key | `server/extension-doors.ts` |
| A chat started by a key is recorded as started by `extension:<id>`; a key's send carries no member mark | `server/session-senders.ts` (`callerOf`, `memberOfSend`) |
| In a remote session every worker is a pi worker; far `AGENTS.md` is not loaded | `pi-config/extensions/remote/README.md` |
| Sova runs the statecharts library compiled to JavaScript, with a durable engine | `statecharts/SPIKE.md`, `statecharts/src/sova/statecharts/engine/API.md`, `server/vendor/statecharts.js` |
| A chart can be registered at run time as a plain tree | `statecharts/src/sova/statecharts/engine/js_statechart.cljs` |
| The Claude Code CLI as a provider, several logins with failover, a pool across linked computers | `pi-config/extensions/claude-code/README.md`, `server/claude-pool/` |
| A chat can run on a scripted OpenAI-compatible endpoint | `scripts/harness-wire-e2e-mock-llm.mjs`, `server/testing/hermetic-server.ts` |
| Sova draws status, table, question and button cards from data, and a status card updates in place | `.sova/spec/claims/chat/transcript-cards.md` |
| An extension that reads chats gets a folder in each chat's home; a chat's usage on request | `.sova/spec/claims/app/extensions.md` (`reads-chats`, `chat-usage`) |
| Sova has no general artifact tracking | The word appears in the spec only for tours and organisation history |

### In the company extension's repository

| Fact | Where |
| --- | --- |
| The master is a plain host; its start-up steps; no personal identity allowed | Its host and infrastructure READMEs, and the spec for task boxes |
| One marked remote target per box, ssh over the session manager | The extension's target writer |
| The guard's four checks, and that it fails closed | The guard's decision module and its pi add-on |
| Session owner and sharing, read from Sova's sender records | The access module |
| Boxes are created on behalf of a member's email; a cap of three per person | The boxes module |
| Member requests ride the join door | The door and member-API modules |
| A box is held awake while a session uses it | The keep-alive module |
| An extension's page cannot open a chat on a peer | The extension's upstream-requests note |

### In the box service's repository

| Fact | Where |
| --- | --- |
| Service users, acting on behalf of a person, identity required | Its machine API document |
| What an external session manager may use | Its plan for session-manager clients |
| The shared drive is mounted on every box | Its sessions document |
| Hibernation measurements; leases, warm pool, callbacks and profiles are plans | Its refactor plan |
| The box's own configuration file | Its agent-config plan |

### In the product repository

| Fact | Where |
| --- | --- |
| The factory's phases | The workflow script's `meta.phases` |
| Its issue state machine, experiments, levers, replay, human-attention ledger | Its factory documents |
| The orchestrator: launch, fleet view, shepherd, experiments, close-out | The orchestrator skill |

## 4. Prior art that was assessed

### The statecharts library on its own

Assessed by a separate reviewer reading the library's repository.

- Runs on Babashka, the JVM and ClojureScript.
- Working memory is plain data and can be saved and resumed in another process.
- Ships only in-memory stores and queues. Delayed events do not survive a restart. Nothing restarts
  an in-flight invocation. Saved sessions have no versioning.
- No public way to start in a non-initial configuration. The idiomatic route is an initial routing
  state with guarded transitions over supplied data.
- The execution model, data model, event queue, store and invocation processors are all protocols.

The reviewer, not knowing about Sova's engine, judged a hand-written state machine cheaper. That
judgement does not hold once Sova's engine is counted: it already supplies snapshots, migrations, a
durable queue and pending effects on top of the same library.

### Escapement

The owner's earlier library for running agent workflows as statecharts. Assessed by a separate
reviewer.

- A working library, Babashka-first, last touched 30 September 2026.
- **Not used as the engine**, for four reasons: it owns the agent loop and the providers, which
  duplicates Sova; its tools run on the local filesystem; it has no daemon and a run ends when
  nothing is in flight; and waiting on a person needs a live process.
- **Ideas taken from it**: typed verdicts from a forced structured answer; the model moving the
  workflow only through declared events; a state as a context boundary; records laid out by step,
  visit and turn with enough to feed a turn again; recording both the requested and the reported
  model id; an error edge on every step; a "resumed" event instead of replaying entry actions.
- Sova's own durable event queue is a copy of escapement's.
- Two projects built on escapement are closer prior art than escapement itself. They were not read.

### Jev

Known only from a web search, not from use. A decision model that returns a typed answer with a
probability. Open alternatives exist. A paper reports that it judges one record at a time and
follows a stale summary ([arXiv 2610.24929](https://arxiv.org/pdf/2610.24929)). Speed and price
figures found were the vendor's side.

## 5. What is not verified

Nothing was run. Beyond that:

- A scripted model in a remote session, with the company extension's guard and with `team_create`.
- A key-created remote session driven end to end on a real box.
- Data cards raised on the master showing and updating on a laptop over the mesh.
- An `AGENTS.md` in a target's placeholder folder being loaded into a remote session's prompt. This
  is an inference from the guard being linked into that folder.
- How cleanly Sova's statechart engine separates from its own charts. Its API carries their
  concepts.
- SCI's size in the bundle and its cost per event.
- The login pool lending across links made by the company extension.
- Whether the master has the Claude Code CLI installed.
- What is inside a real chat home on the master. The description comes from Sova's documents and the
  company extension's notes.
- What the REPL and the front-end watcher do after an in-place switch to a checkpoint.
- The product's deploy path. It was not read.

## 6. First steps for whoever builds this

1. Run the four proofs in the overview's section 17. The scripted model in a remote session and the
   guard rule decide whether sections 8 and 12 hold as written.
2. Lift Sova's engine into a bundle of its own with an SCI execution model, and measure it.
3. Write the checkpoint and restore commands for one real box by hand.
4. Then start phase 1.

Rules for that work: this repository is public, so no keys, hostnames, addresses, account ids or
home paths go into it; the platform's code belongs in the company's extension repository, not here;
and no change to Sova is made without the fork owner's agreement.
