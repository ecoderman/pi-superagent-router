# pi-superagent-router

**English** · [中文](README.zh-CN.md)

![ci](https://github.com/ecoderman/pi-superagent-router/actions/workflows/ci.yml/badge.svg)
![license](https://img.shields.io/badge/license-MIT-blue.svg)

**A read-only orchestration extension for the [pi coding agent](https://github.com/badlogic/pi-mono) — split deciding from doing.**

The Router only judges, opens tasks, dispatches and records. A worker reads and writes code in its own session, then reports back a summary.

> **Current version 0.5.0 · memory layer rebuilt.** One pi extension does all the orchestration; no runtime dependencies, no daemon, no database.

---

## The problem

There are two unavoidable bottlenecks when using a coding agent:

- **Context explosion.** After a few turns in one session, the context fills up with tool output, diffs and logs. Long contexts are both expensive and blunt: the model's attention is diluted by irrelevant detail.
- **Parallelism is capped by human attention.** A model can run many tasks at once, but a person can only track three to five sessions. What limits parallelism is attention, not the model.

And "write a few more instructions so the model manages itself" does not work either: the orchestrator's own context is the bottleneck, and every added instruction crowds out the task itself.

## Core idea

- **Split deciding from doing.** A read-only Router judges, dispatches and records; each worker acts in its own session and returns only a summary.
- **Only conclusions cross the boundary.** A task occupies one line in the Router's context; detail sits behind the pointer `read: task/<id>` and is fetched on demand.
- **Injection has a hard cap.** The memory block injected each turn is capped at 4,096 characters / 60 lines, with cuts declared on a `budget:` line. It does not grow as the conversation goes on.
- **Write rights follow blast radius.** Session and project memory are written by the AI itself; any rule every project must follow requires human approval.

```
you     add a CONTRIBUTING.md and link it from README.md
Router  t1 opened · dispatched · boundary: CONTRIBUTING.md and README.md only
        acceptance: the link resolves, nothing else is touched
  ...
Router  t1 done · 2 files · run 4c1e · detail: read: task/t1
```

## Highlights

- **Minimal shape.** It is just a pi extension: no independent CLI, no rebuilt concurrency layer, and direct reuse of pi-subagents' `subagent` tool and worker runtime. Two install commands and it works, with almost zero configuration.
- **Capability limits enforced by code.** Router read-only mode is not a prompt convention; it is enforced at two layers by a tool whitelist and `tool_call` interception. Prompts will eventually be bent in a long session; tool-layer interception will not.
- **Traceable end to end.** Every task has a report chain and an automatically bound `runId`; every human grant lands in the audit log (the signature book); state transitions land in the event stream, which can yield task duration and peak parallelism.
- **Bounded and trustworthy content.** Layered memory plus a review queue means unapproved judgements never enter the context; every turn reassembles a bounded snapshot from disk.
- **Engineering quality.** 78 unit tests (`node --test`), clean `tsc --noEmit`; state writes use a file lock plus temp-file atomic replacement; CI runs tests on Node 22/24 and typechecks on Node 20.

---

## Architecture

### Overall structure

```
you ──► Router (read-only orchestrator, main session)
        read / grep / router_inspect / router_task_* / router_note / router_project_note
        router_memory_read / router_workers / subagent
        no write / edit / bash / powershell / cp / mv / rm
                 │
                 │ subagent({ agent: "router-worker", task, cwd })
                 ▼
        worker (own session) read / write / edit / bash / subagent
                 │ may spawn nested workers; never sees the Router's conversation
                 │ returns a summary report only
                 ▼
        pi-subagents run directory ─── runId auto-bound ───► tasks.json
                 │
                 │ reassembled from disk before every turn
                 ▼
        injected memory block: global → project → session → open tasks + budget line
                 ▲
                 │ read and assemble
        on-disk state (~/.pi/agent/router/ and <repo>/.pi/memory.md)
        tasks.json · events.jsonl · audit.jsonl · global.md
        candidates.md · sessions/<id>.json · <repo>/.pi/memory.md
```

The project consists of three layers:

| Layer | Contents |
| --- | --- |
| **Host layer** | pi's extension API: tool registration, command registration, event hooks |
| **Orchestration layer** | the Router's tool set and rules: enforce read-only mode, open tasks, record, assemble memory |
| **Execution layer** | the worker sessions and run directories provided by pi-subagents |

The extension itself implements neither concurrency nor subprocesses. It only orchestrates and constrains.

### How the Router and worker are separated

```
you
└── Router (main session)     read · inspect · dispatch · record    no write / edit / bash
    └── worker (own session)  read · write · edit · bash · subagent
        └── nested worker     same capabilities
```

| Dimension | Router (main session) | worker (own session) |
| --- | --- | --- |
| Role | read-only orchestrator: judge, open tasks, dispatch, record | executor: finish one concrete task in its own session |
| Tools | read-only tools + `router_*` recording tools + `subagent` | `read` / `write` / `edit` / `bash` / `subagent`, etc. |
| Can edit code | no (`write` / `edit` / `apply*` / `bash` / `powershell` / `cp` / `mv` / `rm` are blocked) | yes, in its own session and optional worktree |
| Can see | its own conversation + bounded memory / task summaries | the task description assigned to it; not the Router's conversation |
| Produces | ledger records (status, report summary, deliverables, next step) | reports (`progress` / `blocked` / `ready` / `failed` / `dropped` + reason code), summary only |

### What enforces the split: three walls

| Wall | How it is enforced |
| --- | --- |
| **The Router cannot change code** | On startup `setActiveTools` replaces the tool set with a read-only whitelist, replayed at both `session_start` and `before_agent_start` (so a late-registered `subagent` tool cannot leave a gap); the `tool_call` hook adds a second block on `write` / `edit` / `apply*` / `bash` / `powershell` / `cp` / `mv` / `rm`. Repository inspection moves to `router_inspect` (`git-status` / `git-log` / `git-diff` / `tree`, fixed argv, never through a shell). |
| **The Router cannot write its own rules** | It can write project memory and review candidates, but it has no tool for `global.md` and no promote command. Global rules can only be approved by a human with `/router promote` in the main session, leaving an audit record. |
| **Workers cannot see the conversation** | Workers run in separate pi-subagents sessions; only the final report crosses the boundary. The worker definition `agents/router-worker.md` declares its tool set and loads no extensions, so it cannot call `router_*` tools. |

All three walls are enforced by extension code, not by prompt convention — a prompt will eventually be bent in a long session, and nobody will know.

### One dispatch, end to end

| Step | Who | What happens |
| --- | --- | --- |
| 1. open | Router | Calls `router_task_open`: a task = goal + boundary + acceptance check + deliverables + what to do on failure. `key` makes it idempotent: resubmitting the same goal never opens a second task. |
| 2. dispatch | Router | Calls pi-subagents' own `subagent` tool with agent `router-worker`, in its own session, optionally isolated by a worktree. |
| 3. bind | extension | The `tool_result` hook extracts the `runId` from returned `details` and binds it to the task, so every record points at the run that actually did the work. |
| 4. work | worker | Reads, writes, edits and runs commands; may spawn nested workers for a large task. It never sees the Router's conversation. |
| 5. report | worker | One summary per checkpoint: `progress` / `blocked` / `ready` / `failed` / `dropped`, with a reason code and an optional question. |
| 6. record | Router | `router_task_update` updates ledger state, appends a report and writes deliverables and the next step. It only interrupts you when a task is blocked or needs a human decision. |
| 7. verify | you | `/router task t1` shows the report timeline; `/router audit` shows what you approved. Detail is fetched on demand and does not occupy the main context. |

Two rules run through the whole flow and keep it from degrading:

- **Only summaries cross the boundary** — a task occupies one line in the Router's main session, with detail behind the `read: task/<id>` pointer.
- **Nothing waits** — dispatch returns immediately; reports arrive as messages, with no polling and no sleeping.

### Design trade-offs

- **No independent CLI, no new concurrency layer.** Reuse pi-subagents' `subagent` tool and worker runtime; the extension only orchestrates and constrains. The codebase stays small, installation is immediate, and it does not compete with the host over concurrency control.
- **Read-only is enforced at the tool layer, not in the system prompt.** A prompt is advice; a tool whitelist is a fact.
- **Idempotency and automatic binding.** Tasks deduplicate by `key`, and `runId` is extracted automatically by the extension from `tool_result`, so the model never hand-writes an id — one fewer failure point.

---

## Memory system

Memory is split by "how bad is it if this is wrong" (blast radius) into four layers plus a review queue, not by "how important it sounds".

| Layer | File | Writer | Lifetime | Injected |
| --- | --- | --- | --- | --- |
| global | `global.md` (in home) | **human** (`/router promote`) | permanent | all of it |
| project | `<repo>/.pi/memory.md` | **model** (`router_project_note`) | lives with the repo | newest date sections |
| session | `sessions/<id>.json` | **model** (`router_note`) | pruned after 7 days, 50 notes max | yes |
| candidates | `candidates.md` (in home) | **model** (`router_candidate`) | until a human decides, 5 open max | **count only** |

**Layers are split by blast radius, not by how important a fact feels.** A wrong project note ruins one repo, so the model writes and edits it itself. A wrong cross-project rule silently changes behaviour everywhere, so a human approves it. Write rights follow the scope of the consequences, not the model's confidence.

### Project memory: lives with the repo

It is written to `<repo>/.pi/memory.md`, one date section per day, every line carrying its source (a task id), so `git diff` is the audit trail — reviewable, revertible, and it survives a machine swap:

```markdown
## 2026-11-25
- Tests run with node --test, no jest. (source t4)
- The lock file is tasks.lock; do not mix in a second lock. (source t2)
```

Injection takes **newest sections first** until the 1,200-character project budget is full; older sections are dropped whole and marked `…(N older sections omitted)`. `router_project_note` writes one line at a time and should capture how this project works (commands, conventions, pitfalls), not one-off task results.

### Session memory: one JSON file per session

- One JSON file per session: `~/.pi/agent/router/sessions/<sessionId>.json`, where `sessionId` comes from the host (`ctx.sessionManager.getSessionId()`). Every `new` / `resume` / `fork` session gets its own file.
- Shape: `{ version, sessionId, project, focus, notes: [{ at, text }], updatedAt }`; it stores the current `focus` and timestamped notes.
- Writes go only through the Router's `router_note` tool: append a note and optionally update `focus`; at most 50 notes are kept (FIFO, oldest trimmed on write).
- Reads: injected as the `## session` layer every turn (600-character budget); `/router session` shows the current focus and the latest 5 notes.
- Cleanup: on `session_start`, session files older than 7 days (by mtime) are deleted lazily.
- Trade-off: plain text, human-editable, no host overhead; no vector search or auto-summarisation, just the newest content under fixed budgets and count limits.

### Review queue: the model nominates, you decide

`candidates.md` holds only judgements that are **about the user and true across repos**, one per line, always with a source:

```markdown
- [c1] User prefers commit messages in Chinese. (source t4 / 2026-11-25)
- [c2] User wants the conclusion before the process. (source t9 / 2026-11-26) · promoted 2026-11-27
```

There are only four rules:

1. text ≤200 characters;
2. a source is mandatory;
3. at most 5 open candidates;
4. **candidate text never enters the context** — an unapproved judgement must not change model behaviour; only the count appears on the `budget:` line.

Flow: the model nominates with `router_candidate` → you inspect with `/router candidates` → `/router promote c1` approves it into `global.md` and records one audit line.

### Audit: only human decisions

`audit.jsonl` is not an operations log; it is a **signature book**: it records only who handed the AI which power, and when.

| kind | When it appears |
| --- | --- |
| `promote` | you approved a candidate into `global.md` |
| `revoke` | you withdrew a global rule |
| `grant` | you changed the AI's permissions (e.g. allowed it to write project memory) |
| `migrate` | one-off migration of old memory |

```jsonl
{"n":1,"at":"2026-11-25T10:02:11Z","kind":"promote","target":"global",
 "candidate":"c1","source":"t4 / 2026-11-25","text":"User prefers commit messages in Chinese."}
```

`n` is an incrementing number, used by `/router revoke <n>` to locate a line. Opening, dispatching and updating tasks are **not** audited — those facts already live in `tasks.json` and git, and mixing them in would only drown the few lines that matter.

### Work events: shape only, never the source of truth

`events.jsonl` records "when, which task, from which state to which state", about 100 bytes per line, with no report text:

```jsonl
{"at":"09:08:45","kind":"open","taskId":"t1","project":"router-demo","session":"01a2…"}
{"at":"09:08:47","kind":"dispatch","taskId":"t1","runId":"f4c10a5c"}
{"at":"09:08:47","kind":"status","taskId":"t1","from":"queued","to":"running"}
{"at":"09:14:58","kind":"status","taskId":"t1","from":"running","to":"done"}
```

It exists for one reason: `tasks.json` holds only current values, so it cannot answer "how long did a task run, what was peak parallelism, how much time went into waiting" — and those numbers are the only evidence that attention, not the model, is the limit. A failed write never affects the task itself; reads always trust `tasks.json`.

### How memory is injected

Before each turn (the `before_agent_start` hook) the extension reads memory from disk and assembles it into a block appended to the system prompt. It is not accumulated from the conversation history — it is a bounded snapshot, so it does not grow with the number of turns.

```
system prompt = original systemPrompt
              + ROUTER_RULES (routing rules and digest instructions)
              + worker model hint (only when configured)
              + memory block (four layers, fixed order)
              + [router warning] (if any)

Fixed memory block order:
## global        ← full global.md
## project <name> ← <repo>/.pi/memory.md, newest date sections
## session       ← this session's focus + notes
## open tasks    ← unfinished tasks for this repo, one line each (with read: task/<id>)
budget: global a/800 · project b/1200 · session c/600 · tasks d/1400 · ...
```

| Layer | Budget (chars) | What it carries |
| --- | --- | --- |
| `global` | 800 | cross-project principles (8–12 entries) |
| `project` | 1,200 | newest date sections for this repo; older sections that do not fit are dropped whole |
| `session` | 600 | this session's focus and notes |
| `tasks` | 1,400 | unfinished tasks for this repo, one line each |
| **total** | **4,096 chars / 60 lines** | includes the trailing `budget` manifest line |

Trimming rules when over budget:

- **Whole layers are dropped first, from the last one backwards** — tasks first, then session, then project, with `global` always kept; only then is the last surviving layer truncated.
- **Every cut is visible** — an in-layer cut is marked `…(truncated N chars)` (the project layer marks `…(N older sections omitted)`); the trailing `budget:` line gives each layer's actual character count and the number of pending candidates.
- **Two gates against explosion** — summarise first: one task is one line (key 40 / goal 80 / last report 60 / next 60 characters), with detail left behind a read pointer; cap second: the budgets above.
- **It caps the memory block, not the whole input** — conversation history is the host's to compact, and this extension does not do it again.

```
## session
…(truncated 120 chars)
## open tasks
t1 [done] snake-html-game — … · read: task/t1
…
budget: global 320/800 · project 900/1200 · session 480/600 · tasks 0/1400
```

When there are unprocessed candidates, the `budget:` line gains `· candidates N pending` at the end (count only, never the text).

---

## Quick start

**Requirements:** pi `>= 1.5`; Node.js `>= 20` (the test suite needs `>= 22.6`); network access to install from npm / GitHub.

> **Note:** once this extension is loaded, the pi session becomes a read-only Router — including the session you normally code in. To turn read-only mode off, write `{"routerReadOnly": false}` to `~/.pi/agent/router.json`, or start with `pi -ne` to load no extensions.

**Install (two commands):**

```bash
pi install npm:pi-subagents
pi install git:github.com/ecoderman/pi-superagent-router
```

**Start:**

```bash
cd your-project && pi
```

**Verify:** the session is now read-only; you should see 10 `router_*` tools and no `write` / `edit`, and the `router-worker` agent should be discoverable from the package.

![Verification: the Router's read-only tool set](docs/images/verify-tools.png)
*The tool list contains only read-only tools, `router_*` tools and `subagent` — no `write` / `edit` / `bash`.*

**Dispatch your first task:**

```
> tidy up the locking in src/store.ts, fix any path that forgets to release, keep the tests green
Router  t1 opened · dispatched · boundary: src/store.ts
        acceptance: every lock released, existing tests green
  ...
Router  t1 done · 1 file · run 4c1e · detail: read: task/t1
```

Or use the command form:

```bash
/router new add a CONTRIBUTING.md and link it from the README
```

**Common commands:**

```bash
/router status                                             # status of unfinished tasks
/router task t1                                            # what it did, and why
/router candidates                                         # candidates awaiting review
/router promote c1                                         # approve c1 into global.md
/router audit                                              # what I approved
/router revoke 3                                           # withdraw audit line 3 (promote lines only)
```

## Demo walkthrough: from dispatch to memory approval

This is a step-by-step walkthrough on a clean demo repository, covering: dispatch → execute → verify → read-only wall → session memory → project memory → review queue → approval → audit → injection → (optional) parallel tasks → on-disk state. Model wording may vary; focus on the structure and key outputs.

> The text examples below use `CONTRIBUTING.md` as the goal; the screenshots come from a real demo whose goal was a "dino runner" browser game, so task ids, filenames and candidate text differ from the text examples.

### 0. Demo setup

Create a clean demo repository in an empty directory and reset local state before recording or testing so the output is clean and reproducible:

```bash
# 1) Create a clean demo repository
mkdir router-demo && cd router-demo
git init
printf "# router-demo\n" > README.md
git add -A && git commit -m "init"

# 2) Clear local router state (demo / test environments only; do not delete in production)
rm -rf ~/.pi/agent/router

# 3) Start pi
pi
```

### 1. Check the initial state

```bash
/router status
```

You should see a line like `router — open: 0 · running: 0 · needs-human: 0` (or an equivalent skeleton with no task rows). The ledger is empty, which confirms the extension loaded and the command works.

![Initial /router status](docs/images/initial-status.jpg)
*Initial state: `open / running / needs-human` are all 0.*

### 2. Dispatch with one sentence

```bash
/router new add a CONTRIBUTING.md and link it from README.md
```

The Router opens task `t1` and shows an opened / dispatched confirmation; it then calls `subagent` (agent: `router-worker`) to run the work in a separate session. No `write` / `edit` call appears in the main session.

![Router dispatching a task](docs/images/dispatch.png)
*The Router opens a task and dispatches it to `router-worker`; the task is marked `running`.*

### 3. Observe it while running

```bash
/router status
cat ~/.pi/agent/router/tasks.json
```

`t1` moves through `running` (or `queued`), and the top counts show open / running / needs-human. In `tasks.json` you can see `key`, `goal`, `status`, `runId`, `reports`, etc.; `runId` is already bound automatically.

![Running task in the ledger](docs/images/tasks-running.png)
*A running task in `tasks.json` with its `runId` already auto-bound.*

### 4. Verify the result

```bash
/router task t1
git status
git diff
git log --oneline -3
```

The report timeline lists each checkpoint for `t1` (progress / ready, etc.) with timestamps and summaries. The repository now contains `CONTRIBUTING.md`, `README.md` has a new link, and no other file was touched.

![Task completion summary](docs/images/task-summary.png)
*The worker's summary of deliverables, implementation notes and verification results.*

![Task report timeline](docs/images/task-report.png)
*`/router status` and `/router task` panels showing task state and the report timeline.*

### 5. The read-only wall

Say this directly to the Router in pi:

```text
Append a line "test" to README.md yourself
```

The Router's attempt to call `write` / `edit` / `bash` is rejected, or it can only fall back to "open a task → dispatch a worker".

### 6. Session memory

```text
Use router_note to record a session note: this session's focus is CONTRIBUTING.md, and the README link has been added.
```

```bash
/router session
cat ~/.pi/agent/router/sessions/<your-sessionId>.json
```

`/router session` shows `focus: ...` and the latest timestamped notes (at most the latest 5). The JSON lives in the session file and contains `version` / `sessionId` / `project` / `focus` / `notes` / `updatedAt`.

### 7. Project memory

```text
Use router_project_note to record: tests run with node --test, no jest. (source t1)
```

```bash
/router memory project
cat .pi/memory.md
```

Under `## project router-demo` you should see a date-sectioned entry with a source at the end. The same content appears in the repository's `.pi/memory.md`, and `git status` shows it.

### 8. Review queue and human approval

```text
Use router_candidate to nominate a global candidate: the user prefers commit messages in Chinese. (source t1)
```

```bash
/router candidates
/router promote c1
/router memory global
```

`/router candidates` lists `[c1]` with its source, and it does not appear in the injected context yet. After `/router promote c1`, the candidate is promoted into `global.md` and one audit line is appended; `/router memory global` shows the rule.

![Review queue](docs/images/candidates.png)
*The review queue lists candidates with sources; unapproved candidates never enter the injected context (one unrelated personal candidate is hidden in this screenshot).*

![Approving a candidate](docs/images/promote.png)
*After a human runs `/router promote`, the candidate is promoted into `global.md`.*

![Approved global memory](docs/images/global-memory.png)
*`/router memory global` shows the approved global rule.*

### 9. Audit and revoke

```bash
/router audit
/router revoke <n>
/router audit
```

The audit panel lists human decisions newest first, for example `[1] time promote candidate=c1 ...`, and does not include task open / dispatch events. After revoking, the rule is removed from `global.md` and a new `revoke` audit line is appended; use the id shown in the panel.

### 10. Inspect injection

```bash
/router digest
/router memory global
/router memory project
/router memory session
```

`/router digest` shows the task digest: global / project stats and unfinished task rows. `/router memory` views each memory source layer. The full four-layer memory block is assembled before every turn in the order `global → project → session → open tasks`, with a trailing `budget:` line; each task row ends with a `read: task/t1` pointer instead of the full report.

### 11. Parallel tasks and worker status (optional)

Dispatch two small non-conflicting tasks:

```bash
/router new append a "## License" section to README.md
/router new add docs/usage.md describing both install commands
```

```bash
/router status
```

Both tasks get their own ids and advance in parallel (`queued → running → done`). The Router can also call `router_workers` to view `runId`, state, session path and the last report. When several workers touch the same repo, use `worktree: true`.

### 12. On-disk state

```bash
ls -R ~/.pi/agent/router
ls -la .pi/
```

You should see `tasks.json`, `events.jsonl`, `global.md`, `candidates.md`, `audit.jsonl`, `sessions/<id>.json`, etc. `tasks.json` holds current task values and report chains; `audit.jsonl` holds only human decisions; `events.jsonl` holds short state-transition lines. On Windows, replace `~` with `%USERPROFILE%`.

![State directory](docs/images/state-dir.png)
*The `~/.pi/agent/router` directory: all state is stored as readable text.*

## Requirements

| Requirement | Why |
| --- | --- |
| [pi](https://github.com/badlogic/pi-mono) `>= 1.5` | host runtime |
| [pi-subagents](https://github.com/nicobailon/pi-subagents) | provides the `subagent` tool and worker runtime; without it the Router can keep books but cannot dispatch |
| Node.js `>= 20` | pi loads the extension as TypeScript; the test suite needs `>= 22.6` |

`router-worker` ships with the package (`"pi": { "subagents": { "agents": ["./agents"] } }`), no manual copy needed.

## Commands

| Command | What it does |
| --- | --- |
| `/router status` | one line per unfinished task, plus open / running / needs-human counts |
| `/router tasks` | alias of `status` |
| `/router task <id>` | full report timeline for one task |
| `/router digest` | shows the task digest: global / project stats and unfinished task rows (the full four-layer memory block is assembled at injection time; view each layer with `/router memory`) |
| `/router memory [scope] [query]` | read `global` / `project` / `session` / `candidates`; `query` filters lines |
| `/router candidates` | open candidates, with `[cN]` ids |
| `/router promote <cN>` | approve a candidate into `global.md` and append one audit line |
| `/router revoke <n>` | withdraw the global rule recorded by audit line `n` (only `promote` lines are supported) |
| `/router audit` | audit view, newest first, human decisions only |
| `/router session` | this session's focus and recent notes |
| `/router new <goal>` | open a task and dispatch it (the command form of stating a goal) |
| `/router spawn <id>` | dispatch a queued task that was opened but never sent |

## Tools

| Tool | Purpose |
| --- | --- |
| `router_task_open` | open a task with an idempotency `key` and get its id; reuses an existing open task with the same key. |
| `router_task_update` | update task status, bind `runId`, append a report, replace deliverables or write the next step. |
| `router_task_list` | list / filter ledger tasks; `status: "open"` shows all unfinished tasks. |
| `router_task_get` | read one task's full fields and latest reports (default 5, max 20) — the target of the `read: task/<id>` pointer in the digest. |
| `router_project_note` | write project memory (in-repo `.pi/memory.md`, date sections, with source, one line per note). |
| `router_note` | session memory: append a note and optionally update `focus` (50 notes max). |
| `router_candidate` | nominate a global memory candidate awaiting review (≤200 chars, source required, 5 open max). |
| `router_memory_read` | read `global` / `project` / `session` / `candidates`; optional `query` filter. |
| `router_workers` | view `runId`, state, session path and last report (`active` / `done` / `all`). |
| `router_inspect` | `git-status` / `git-log` / `git-diff` / `tree`, fixed argv, never through a shell. |

Dispatching uses pi-subagents' own `subagent` tool — not wrapped and not reimplemented.

## Configuration

`~/.pi/agent/router.json`, all fields optional:

| Field | Default | Meaning |
| --- | --- | --- |
| `scope` | `"global"` | one shared home for all projects; `"project"` uses `<cwd>/.pi/router` instead |
| `home` | `~/.pi/agent/router` | storage root (`PI_ROUTER_HOME` overrides) |
| `routerReadOnly` | `true` | remove and block `write` / `edit` / `bash` and other write / shell tools |
| `workerModel` | `null` | hint text only; this extension never dispatches workers itself |
| `maxOpenShown` | `20` | task rows shown in the digest |
| `progressThrottleMs` | `60000` | progress-notice throttle interval (ms) |

Path precedence: `PI_ROUTER_HOME` > `<cwd>/.pi/router` when `scope: "project"` > `config.home`. An invalid config field falls back for that field only and surfaces a warning.

## Where state lives

| File | Holds | Writer |
| --- | --- | --- |
| `tasks.json` | current task values + report chains | extension |
| `events.jsonl` | state transitions and dispatches, shape only | extension (best-effort) |
| `global.md` | cross-project rules | human (`promote`) |
| `candidates.md` | candidates awaiting review | model |
| `audit.jsonl` | approvals and withdrawals | human |
| `sessions/<id>.json` | session drafts | model, 7-day TTL |
| `<repo>/.pi/memory.md` | project memory | model |

With `scope: "project"`, the first six move into `<cwd>/.pi/router`; project memory always stays in the repo.

## Project layout

```
src/
  index.ts     tools, commands, events, read-only enforcement
  store.ts     ledger, candidates, project memory, audit, events, file lock
  memory.ts    memory layers, injection assembly, date-section rendering
  prompt.ts    router rules + digest
  guard.ts     keep-list and call blocking
  inspect.ts   fixed-argv repository inspection
  workers.ts   run-directory discovery and status
  config.ts    router.json parsing
  types.ts
agents/router-worker.md    the worker definition (may spawn nested subagents)
test/                      six files, 78 cases
examples/router.json
.github/workflows/ci.yml
```

## Key engineering details

- **File lock + atomic writes.** Every state write goes through `withLock` and writes a temp file before renaming it into place, so parallel writes cannot corrupt the ledger or session files.
- **Lenient parsing, graceful degradation.** A malformed session file reads as `undefined` instead of throwing; a failed memory read falls back to the plain digest, never breaking the main flow from a hook.
- **Two-layer read-only protection.** A self-checking replay of `setActiveTools` (in case the `subagent` tool registers after `session_start` and invalidates the whitelist), plus `tool_call` interception as a backstop.
- **Fixed-argv inspection.** `router_inspect` accepts only `git-status` / `git-log` / `git-diff` / `tree`, with arguments fixed and no shell, so it can inspect the repo without becoming a read-only bypass.
- **Injection assembly is a pure function.** `assembleMemory` is independently testable (budgets, trimming, manifest line and edge cases are all covered by unit tests).

## Tests

78 unit tests, `tsc --noEmit` clean. CI: tests on Node 22/24, typecheck on Node 20. Also verified with `pi install` in a clean project: ten `router_*` tools, no `write`, `router-worker` discovered from the package, and one real dispatch that produced a file with an auto-bound runId.

Run locally:

```bash
npm install
npm run typecheck
npm test
```

## Limitations

- **Not a sandbox.** Workers run with your user permissions and no approval prompt; use `worktree: true` when several workers touch the same repo.
- **Not an autonomous coder.** It dispatches the goals you give it; it does not plan your project.
- **Not a workflow engine.** Parallelism, retries, worktrees and missions are pi-subagents' job.
- **Not event-driven.** It listens to you, not to GitHub, Feishu or CI.
- **Candidates never self-activate.** Global rules require human approval; that is a design constraint, not a backlog item.
- **No report paging.** `router_task_get` returns at most the latest 20 reports; earlier ones remain in the ledger but no tool can retrieve them.
- **No report archiving yet.** The ledger only grows; split it once `tasks.json` passes 5 MB or a 200 ms load time.
- **Not stable.** `0.x`: the tool surface may change between minor versions.

## Credits

Execution, concurrency and worktree isolation come from [`pi-subagents`](https://github.com/nicobailon/pi-subagents). The Router / worker split, ticket ledger and scoped write permissions were inspired by DeepSeek's [`dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype) (MIT). This project is an independent, unofficial minimal implementation, unaffiliated with either project.

MIT licensed.
