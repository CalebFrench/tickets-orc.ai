---
id: serve-every-project-from-one-server-b75123ed
agent: commit
priority: 3
depends-on:
  - keep-the-project-list-in-the-server-config-09364895
  - pick-the-project-from-the-command-line-3679858d
decisions: 3
history:
  - {run: f2875897c59f, agent: coder, start: "2026-12-19T13:14:40.08046288Z", end: "2026-12-19T14:51:59.710892283Z",
    exit: 0}
  - {run: 4418e78654c9, agent: review, start: "2026-12-19T14:52:00.768194429Z", end: "2026-12-19T15:09:07.21528758Z",
    exit: 0}
  - {run: f6e841eaed98, agent: coder, start: "2026-12-19T15:09:10.810179177Z", end: "2026-12-19T16:30:26.283227381Z",
    exit: 0}
  - {run: ac4a71b24828, agent: review, start: "2026-12-19T16:30:27.629046549Z", end: "2026-12-19T16:50:03.997582947Z",
    exit: 0}
  - {run: 65f192e4a083, agent: coder, start: "2026-12-19T16:50:07.390326225Z", end: "2026-12-19T18:37:43.821723163Z",
    exit: 0}
  - {run: 13a2fe7c4f76, agent: review, start: "2026-12-19T18:37:45.332352405Z", end: "2026-12-19T18:58:15.462999264Z",
    exit: 0}
  - {run: e2aa43ca57f2, agent: commit, start: "2026-12-19T18:58:34.606213337Z", end: "2026-12-19T19:07:53.948767749Z",
    exit: 0}
---
# serve every project from one server

## Description

The point of the four tickets this depends on: one `orc.ai serve`, one port, one set of agent logs, one
place where containers are counted, watching every project in `server.projects` instead of the directory
it was started in. Each project keeps its own work directory, mailbox, agent directory and logs; what the
process has one of, the process keeps one of.

## Acceptance criteria

- `serve` reads `server.projects` and the machine's config, and for every project in the list loads that
  project's `config.yaml` over the machine's layer, writes its `mcp.json` and `models.json` into its own
  `agentDir`, and watches its mailbox.
- A project that fails to load at startup or on a reload is **logged as a warning naming the project and
  the fault, and skipped**: the other projects serve, the fault is not fatal, and the project is tried
  again on the next refresh. That is the minimum this ticket needs to start at all; the marker a person
  sees, the re-check on `project add`, and a project removed while a run is in flight are the ticket after
  this one.
- One MCP listener on the machine's `server.port`. The working directory of the process is not a project:
  `serve` reads nothing from it, and starting it in a directory that has a config changes nothing.
- A submitted result finds its ticket: `SubmitResults` carries only a run id, so the server resolves it
  through the run-to-project map it builds when it claims, with a search across every project's `active/`
  as the fallback for a run that outlived a reload.
- Each project has its own agent gate set, so `agents.<name>.max` limits that project's runs, while
  `agent.max` remains the machine's cap counted from container labels - unchanged, and still true across
  processes if a second server ever runs.
- A reload (`SIGHUP`, `POST /reload`) re-reads the machine's config, the project list and every project's
  config, and its report names the project a change belongs to - `project /path: agent.coder.model` - as
  well as the server's own settings. A project whose file no longer loads keeps serving the config it
  already had and is reported as refused, so a typo does not stop a working queue; a project that has
  never loaded is a case for the ticket after this one.
- Nothing inside one project's work may kill the server: a panic in a mailbox loop is recovered and logged
  against that project, and the other projects keep running.
- Tests: two projects in the list yield two mailbox loops and one listener; each project's `mcp.json` names
  the one port and lands in its own `agentDir`; a run submitted from either project appends to its own
  ticket; the run-to-project map answers when the file has been moved by a reload, and the glob fallback
  answers when it has not; a reload that breaks one project leaves its runs and the other project
  untouched and reports the refusal with the project named; and a panic in one project's loop leaves the
  other serving.

## Plan

`serve` grows a list of holders instead of one: one `configHolder` per project, each with its mailbox
loop, and one server-side context holding the listener, the gates-by-project, the run-to-project map and
the reload machinery. Startup becomes a loop over the list: load, write the two files, start the loop,
record a failure without stopping the others.

The ordering inside startup matters for the invalid-project ticket: every project is loaded and written
before any loop starts, so a project found broken at startup can be set aside without half a server
running.

## Notes

**What this ticket may assume and what it must not build.** It assumes the list, the levels and the
command-line selection are done. It must not build the invalid marker and its re-checks, the removal of a
project that has a run in flight, or the rotation: each is a ticket after it, and the minimum above is
what this one stops at.

Out of scope: what an invalid or removed project does (the next ticket), and which project gets the next
free slot (the one after it). With this ticket, several projects are served, and the order they are
scanned in is whatever the list says.

The label count and `~/.config/orc.ai/agents.lock` stay even though one server no longer needs them: they
are what keeps `agent.max` true if a second server ever exists on this machine, and deleting them would
turn the cap into a promise about one process.

---

# coder - f2875897c59f

## One `orc.ai serve` serving every project in `server.projects`

The server now reads every directory the machine's list holds, watches each one's queue, and answers all of them on the one port. The working directory it was started in is read for nothing.

### New: `src/serve_projects.go` (616 lines)

- `projectServer` — one process's side of the list: the machine's config holder, the projects it holds, the process's shared `submissions` tracker, the `runMap`, and a reload serialiser. It is what the MCP listener is built on and what `SIGHUP`/`POST /reload` call.
- `servedProject` — one project: its directory, its own `configHolder` (machine's file, then that project's `config.yaml` over it, relative paths measured from the project) with its own `agentGateSet`, and the active directory its loop polls.
- `load` / `watch` / `loop` — startup reads the whole list and prepares each project before any queue is polled, then starts one goroutine per project. `runMailboxLoop` is the poll seam.
- `loadProject` — reads the project, makes its three mailbox directories (`prepareProjectMailbox`), writes its `mcp.json` and `models.json` into **its own** `agentDir`, and checks its mount sources. Any fault in that set is one project refused, not the server.
- `pollMailboxOnce` recovers a panic from one project's poll; `loop` logs it against that project with the stack and polls it again after its own interval. The process, the listener and the other queues are unaffected.
- `configForRun` answers "which project is this run in" — first from the record a claim left, then by asking every watched project whether the run is frozen in its active directory. Zero matches is `nothing is running as "<run>"`; two is a refusal naming both, never a coin toss.
- `runMap` / `claimedRuns` — the run-to-project map, written at claim and given back when the run ends, so it holds the runs that are up rather than every run ever started. `nil` map records nothing, which is what a task command's poll passes.
- `listed()` dedupes the list by `projectIdentity`: one directory spelt twice would be two sets of gates for one project.

### Changed

- `src/main.go` — `serve` builds a `projectServer`, loads the projects, binds one listener, then `projects.watch()`. The machine-level writes of `mcp.json`/`models.json`, the machine-level mount check and the machine `./tickets` poll are gone; the machine's cap is logged once (`machineCapWord`). `usage` and the doc comments now say what a server reads.
- `src/mailbox.go` — `serveMailbox` takes the server's `runMap`; `nextTick`/`claimAndStart` take the project's `claimedRuns`. A run is recorded before the container starts and released with it.
- `src/server.go` — `newMCPServer` takes a `serverSide` (machine config + run index + reloader) rather than one holder; the tool set is built with the run's project as a question.
- `src/tools.go` — `submitResultsHandler` resolves the run's project first and refuses a run it cannot place; `errNoRunID` is the no-header refusal, worded as before.
- `src/reload.go` — `reloadResult` gained `Watched` and `Faults`; `reloadHandler`/`reloadOnSIGHUP` take the `reloader`; `describeChange` reports changed settings (`project <dir>: <setting>`), newly watched projects and refused projects; `POST /reload` answers gained `watched` and `refused`.
- `AGENTS.md` — the "which config a command reads" section describes one server serving the list, per-project agent files, per-project `agents.<name>.max` against the machine-wide `agent.max`, and the named-and-skipped fault rule. The paragraph about `agent.logDir`/`docker.mounts` having to be duplicated in `~/.config/orc.ai/config.yaml` is gone: they are read from the project they name.

### Semantics kept

`agent.max` stays the machine-wide cap, counted from container labels under the existing lock — untouched. `agents.<name>.max` stays enforced by the gates, which are now one set per project. Submission format, `.wip` naming, reload refusals (port, mailbox dirs) and the loopback check on `/reload` are unchanged. A reload that refuses a project leaves its holder, its queue and its in-flight runs serving the config they loaded with; a project that left the list keeps its loop.

### Tests: `src/serve_projects_test.go` (850 lines, 9 tests)

`TestOneServerWatchesEveryProjectOnTheList` (two loops, one listener, own holders, own queues, each submission on its own ticket, nothing polled from the start directory), `TestEachProjectWritesItsOwnAgentFilesForTheOnePort` (both `mcp.json` name the machine's port, two distinct files, nothing written under the working directory), `TestTheModelCatalogOfEachProjectIsWrittenFromItsOwnConfig` (one project's catalog from the shared router, the other set aside and named for the model it refused), `TestWatchingAProjectMakesItsQueue`, `TestASubmissionFindsItsProjectByTheRunItNames` (map hit, glob fallback, both-projects refusal, unknown-run refusal), `TestTheRunMapHoldsTheProjectUntilTheRunIsOver`, `TestAProjectThatWillNotLoadIsSetAsideAndNamed` (no `config.yaml`, unparseable, missing directory), `TestReloadReloadsEveryProjectAndNamesTheOneThatFailed` (change reported per project, new project watched and polling, one project refused and still serving, its in-flight run still submitting, its loop never stopped), `TestAPanicInOneProjectsLoopLeavesTheOtherRunning`.

Also updated: `project_scope_test.go` — `TestServeStartsFromADirectoryThatIsNoProject` now expects each listed project's own queue and agent files, plus a new `TestServeReadsNoConfigFromTheDirectoryItStandsIn` that plants a disagreeing `./config.yaml` where the server is started and asserts none of it (port, project list, mailbox, agentDir) is read or written. `capacity_test.go`, `mailbox_test.go`, `workflow_test.go`, `tools_test.go`, `reload_test.go` follow the new signatures.

### Verification, from `src/`

- `go build ./...` — ok
- `go vet ./...` — ok
- `gofmt -l .` — prints nothing
- `go test -count=1 ./...` — `ok github.com/CalebFrench 203.7s`, `ok .../docker`, `ok .../task` (run three times as the change settled)
- `go test -race -count=1 -run '<the nine new tests>'` — all pass, no data races

### Deliberately not done (later tickets)

No invalid marker for a removed project, no re-check on `project add`, no handling of a project removed while its run is in flight (it keeps its loop), and no policy for which project takes the next free machine slot.

The tree is left uncommitted. Two empty writability probes (`/work/.wtest`, `/work/src/.wtest2`) were removed; `git status` shows only the files above.

---

# review - 4418e78654c9

Not as it stands. The functional work is right and everything passes, but the prose this change writes about `agents.<name>.max` states a capacity rule the unchanged code contradicts, and AGENTS.md is the file future agents are told to obey. That plus the narrow double-loop window at startup are what I would want changed; details and the rest of the list below.

## What I ran (read-only; /work is mounted `ro`, and I wrote nothing to it)

From `src/`:

- `go build ./...` — ok
- `go vet ./...` — ok
- `gofmt -l .` — prints nothing
- `go test -count=1 ./...` — `ok github.com/CalebFrench 203.971s`, `ok .../docker`, `ok .../task`
- `go test -race -count=1 ./...` — `ok 221.509s`, no data races
- `go test -race -count=1 -run '<the nine new tests>|<the two serve subprocess tests>' -v` — all pass individually

Final `git status --short` is byte-for-byte what I was handed: 12 modified files, 2 untracked (`src/serve_projects.go`, `src/serve_projects_test.go`), no `.wtest`/`.orig`/`.rej`, no `go.mod`/`go.sum` churn. The submission's claim about the probes removed checks out.

## 1. Against the acceptance criteria, one at a time

**Reads `server.projects` + machine config; each project's `config.yaml` over the machine's layer; its own `mcp.json`/`models.json` in its own `agentDir`; watches its mailbox — met.** `loadProject` (`serve_projects.go:234`) opens with `openProject(ps.machineFile, dir, projectConfigRequired)`, so the machine layer is the base and the project's paths are measured from the project; `load()` walks `listed()`; `watchProject` starts one loop each. Covered by `TestOneServerWatchesEveryProjectOnTheList`, `TestEachProjectWritesItsOwnAgentFilesForTheOnePort`, `TestTheModelCatalogOfEachProjectIsWrittenFromItsOwnConfig`, `TestWatchingAProjectMakesItsQueue`, and by the real binary in `TestServeStartsFromADirectoryThatIsNoProject`.

**Broken project is a warning naming it, skipped, not fatal, retried on refresh — met.** `logProjectFault` logs `warning: project %s: %v`; `load()` continues past it; on reload `find` misses so `loadProject` is tried again, which is the retry the criterion asks for. Covered for all three fault shapes (no `config.yaml`, unparseable, missing directory). Small gap: nothing exercises "refused at startup, then reads fine at the next reload" — `gamma` in the reload test was never on the list before, so it tests *new to the list*, not *previously refused and now recovered*.

**One listener on the machine's port; the working directory is read for nothing — met.** One `net.Listen` in `serve`; `newMCPServer` takes the address from `s.current()`, which on a `projectServer` is the machine holder. `TestServeReadsNoConfigFromTheDirectoryItStandsIn` is the right test and it is a good one: it plants a `./config.yaml` under the start directory carrying a different port, its own project list, its own mailbox and its own `agentDir`, and asserts none of the four is honoured and nothing written to `./underfoot`.

**A submitted result finds its ticket — met.** `runMap.record` at claim (`mailbox.go:803`, before the run goroutine and after the file carries the run id), `finish` when the run ends; `configForRun` answers from the map then `searchForRun` over every served project's `active/`; two matches refuse naming both projects, zero refuse with the existing `nothing is running as %q`. Gap worth closing: the criterion says *the map answers when the file has been moved*, but in both map-hit cases the `.wip` is still on disk, so nothing demonstrates the map doing anything the glob could not. Add the case where the run is recorded and its `.wip` renamed away, and `configForRun` still resolves it.

**Per-project gates; `agent.max` unchanged — implemented, and the machine half genuinely untouched** (`capacity.go`, `agentslock.go` not in the diff; the label count and lock still decide `agent.max`; the cap is now logged once as `Machine cap:`). But the *documentation* of `agents.<name>.max` that this change writes is wrong — see finding 1, which is the reason for the "not as it stands".

**Reload re-reads machine, list and every project; report names the project; a broken project keeps its config and is reported refused — met.** `projectServer.reload` (`serve_projects.go:371`) reloads the machine first and stops if that is refused (correct: every project is merged onto that layer); `projectChange` renders `project <dir>: <setting>`; `reloadResult` gained `Watched`/`Faults` and `POST /reload` gained `watched`/`refused`. `TestReloadReloadsEveryProjectAndNamesTheOneThatFailed` covers the per-project change report, the new project taken on and polling, beta refused while its holder, queue, in-flight run and loop all keep serving. Gap: nothing asserts the HTTP body's `watched`/`refused` — `postReload` in `reload_test.go` is only ever pointed at a bare holder — so `refusedBody` and the JSON shape are unverified.

**A panic in one project's loop leaves the others running — met for the poll.** `pollMailboxOnce` recovers, `loop` logs `warning: project %s: its mailbox loop panicked` with `debug.Stack()` and re-polls after that project's own interval, which is the right anti-spin choice. Caveat for the next agent, not a miss against this ticket's bullet: the goroutine started in `claimAndStart` (`mailbox.go:810`, `runAgent`) is still unrecovered, so a panic there still ends the process — and now that ends every project's queue and the one listener with it. The header comment's "nothing inside it can reach the others" is true of `loop` and only of `loop`.

**The listed tests** are all present, except the two sub-cases above (map answering where the glob cannot; the reload JSON body).

## 2. Correctness findings, in the order to fix them

**1. `agents.<name>.max` is documented as a project's own limit. It is still a machine-wide one, and this ticket did not change that.** Three places now say it is per project: `AGENTS.md:37-39` ("`agents.<name>.max` is one project's limit on its own runs; `agent.max` stays the machine-wide cap, counted from the containers rather than from any project's gates"), the file header at `serve_projects.go:10-13` (same claim), and `agentSlots`' comment in `main.go` ("`agents.<name>.max` is that project's limit on its own runs and the gates that enforce it are the project's own"). The gates are not the only thing enforcing it: `capacity.reserve` still refuses a claim at `capacity.go:236` via `agentFullAt`, which counts `counts.ByAgent[name]` over every `managed-by=orc-ai` container labelled `ai.orc.agent` — and there is no project label (`docker/docker.go:20-25` is `managed-by`, `ai.orc.run`, `ai.orc.task`, `ai.orc.agent`). That is deliberate and already tested: `TestAgentCapCountsWhatAnotherServerRuns` (`capacity_test.go:213`) asserts another server's coder container fills this agent's cap, and the log line it produces says `%s is at its machine cap` (`capacity.go:522`). So the real consequence for a person listing two projects that both run `coder` at `agents.coder.max: 2` is two coder containers *in total*, the second project's coder queue stalling while the log calls it a machine cap — precisely the situation the new AGENTS.md sentence says cannot happen. Keep the code (the ticket says the label count stays) and fix the prose to what actually moved: each project now has its own set of gates, so one project's runs no longer queue behind another project's slots, but `agents.<name>.max` is still counted from that agent's containers machine-wide and is shared between projects until the ticket that decides which project gets the next free slot lands. Related: `newServerConfigHolder`'s gate set is now never claimed from on a `serve` at all — only project holders' gates are — so the machine layer's `agents.*` maxima bind only through the container count. Say that, or move it into the follow-up.

**2. A SIGHUP in the window before `watch()` can put two mailbox loops on one project.** `main.go:308` starts `go reloadOnSIGHUP(ctx, projects)`; `main.go:322` calls `projects.watch()`. A SIGHUP landing between them reaches `reload`, which for a listed project not yet held does `ps.add(p)` then `ps.watchProject(p)` (`serve_projects.go:~408`); `watch()` then snapshots `serving()` — which now includes it — and starts a second loop. Two loops on one `active/` is exactly the fault `listed()`'s dedupe comment describes: two gate sets for one project and two claimers guessing about each other's renames. The window is narrow (`POST /reload` cannot hit it, because `srv.Serve` is not yet accepting when `watch()` runs), but it is the invariant `watch`'s own comment promises: "starts one mailbox loop for every loaded project, and one only." Right looks like either moving `go reloadOnSIGHUP` after `projects.watch()`, or making it structural — mark the project watched under `ps.mu` inside `watchProject` and return early if already running, which also makes `watch()` and `reload` order-independent. No test covers it; the test is `watch()`, add a project, `reload()`, `reload()`, then assert one loop per project.

**3. `/work/config.yaml:14-22` now says the opposite of the change.** It still reads "`orc.ai serve` does not read this file… so until the ticket that makes a server read each project it lists lands, anything a *server* needs belongs in that machine's file, not here. For this repository that is `agent.logDir` and the two `docker.mounts` below - a run this server starts would have no log directory and no way to reach the model provider or to submit." This ticket is the one that was awaited. `AGENTS.md:31-35` was rewritten to say "nothing of that has to be copied into `~/.config/orc.ai/config.yaml`" and the config's own header — the paragraph a person editing this repository reads first — was not, so it now instructs readers to duplicate settings that would be applied a second time through the project layer. Rewrite it the way AGENTS.md was.

**4. `servedProject.name` is dead.** Declared at `serve_projects.go:63` "for the prose that has to say which project it means in words a person can type", assigned at `:276`, and read nowhere in the package. Every message uses `p.dir`: `projectChange`, `logProjectFault`, `watchProject`, and `searchForRun`'s both-projects refusal. Either use it where a name is the spelling someone would type (the refusal is the natural place, though note AGENTS.md's own warning that two projects can share a directory name) or drop the field; a field that states a purpose and has no reader is the kind of thing the next agent trusts.

**5. The "where does the agent file go" rule is now written twice per file.** `mcpConfigPath`/`modelsConfigPath` (`serve_projects.go:600-616`) re-derive what `writeMCPConfig` (`mcpconfig.go:42-45`) and `writeModelsConfig` (`modelsconfig.go:53-57`) compute internally, no-op guards included. They agree today; the day one gains a subdirectory, `loadProject` logs a path nothing was ever written to. Have the writers call the helpers, or return the path they wrote, so there is one answer.

**6. `prepareProjectMailbox` duplicates `ensureProjectMailbox`'s rule.** `serve_projects.go:300-320` copies the check-all-three-then-make-all-three shape and the `cannot make the mailbox directory %s: %w` message from `project.go:735-754`. The comment's reason for not calling `ensureProjectMailbox` is sound — that one derives the directories from a directory, this one has a config already resolved — but the half they share is a loop over a list of directories, and the repo's habit is to keep such a rule in one function the way `mailboxTargetUsable` is shared. One `makeMailboxDirs(dirs []string) error` both call. No behaviour difference; one fewer rule with two keepers.

Minor, in passing:

- `describeChange` (`reload.go:395`) now describes newly-watched projects and refusals as well as changes; `describeReload` would match what it returns.
- `tools.go:41` logs a resolve refusal with `log.Printf("%v", err)` where the sibling branch uses `log.Printf("submit: %v", err)`; output coincidentally matches because the error is pre-prefixed. Pick one shape.
- The submission names `TestAPanicInOneProjectsLoopLeavesTheOtherRunning`; the test is `...TheOthersRunning`.
- `AGENTS.md:38-40` says "the project that failed keeps serving the config it loaded with and the runs it started under it", which reads oddly for the startup case where nothing was loaded. Splitting the startup sentence from the reload sentence would keep the distinction the code actually makes.
- The plan's ordering claim holds and is worth preserving: `load()` runs the whole list before `watch()` starts any loop, so a project broken at startup is set aside with nothing half-running, and no project's `mcp.json` is missing when its first agent is started.

Nothing outside the ticket was touched. The signature churn in `capacity_test.go`, `mailbox_test.go`, `workflow_test.go`, `reload_test.go` and `tools_test.go` is mechanical (`serveMailbox` taking the map, `postReload` taking a `reloader`, `oneProject(cfg)` for the single-project resolver) and each is the minimal edit.

## 3. Is it written the way this code is written

Largely yes, and in places a model of the house style: a file header that says why the file exists before what is in it, per-function prose that justifies a decision rather than restating the code, a `type (...)` block for `runIndex`/`reloader`/`serverSide` each with its reason, test names as sentences, fixtures (`servedPair`, `polling`) documented by what they exist to prove, and a nil-tolerant `claimedRuns` pair so every existing mailbox test passes `nil` and stays honest about there being nobody to tell. `projectChange`/`projectFault` as the single spelling of "which project" is the right shape, and `runMailboxLoop = serveMailbox` as a test-only seam matches how the suite makes seams elsewhere; the `-race` run is clean.

It diverges in two ways worth naming. First, prose that states more than the code keeps — findings 1 and 2 are both of that shape ("one project's limit on its own runs", "and one only"), and in AGENTS.md that is the expensive kind of divergence. Second, rules with two keepers — findings 5 and 6 — where the repo's habit is one function owning one answer.

---

# coder - f6e841eaed98

# One `orc.ai serve` serving every project in `server.projects`

Done. `serve` now reads the machine's list and serves all of it from one process on one port: one
mailbox loop per project, one config holder per project (the machine's file, then that project's
`config.yaml` over it, each with its own agent gates), per-project `mcp.json`/`models.json`, run-id
resolution across the list, and a reload that reports per project. A project that will not load is
set aside by name at startup and kept on its last good config at reload; a panic inside one
project's poll no longer takes the listener down.

The tree is left uncommitted, as the ticket asked: `src/serve_projects.go` (691 lines) and
`src/serve_projects_test.go` (1083 lines, 12 tests) are new, and 16 files are modified.

## What runs now

`src/serve_projects.go` (new) — `projectServer` and `servedProject`:

- `load()` reads every entry of `server.projects` (`listed()` dedupes by `projectIdentity`, so a
  symlinked or twice-spelled directory is not watched twice), writes that project's `mcp.json` and
  `models.json` into its own `docker.agentDir`, makes its three queue directories, and sets it down
  ready to watch. A project that cannot be read is a `warning: project <dir>: <fault>` line and the
  rest are served — the fault that used to stop the process is now one line about one project.
- `watch()` starts one loop per loaded project. `watchProject` decides everything about the loop
  under the list lock — the poll it runs, the context it ends on, its entry in the count of running
  loops — so `watch()` and a reload cannot put two loops on one mailbox.
- `reload()` reloads the machine's file first, and a refusal there stops the reload: every project
  is merged onto that layer. Then each project's holder; a project that fails keeps the config,
  gates and queue directories it loaded with and keeps serving submissions for the runs it has up.
  An entry that joined the list since startup is read here, given its agent files and watched, so a
  typo at startup is an edit rather than a restart. A project that left the list keeps its loop —
  said outright in the comment: taking a watched project away with runs in flight is its own
  question.
- `stop()` ends every loop and waits for it, so `serve` cannot return with a poll halfway through a
  claim (a `.wip` whose container nobody starts). It ends loops, not runs.
- `configForRun` answers a submission: the `runMap` record written at the claim answers first and
  for as long as the run is up; the search across the watched projects' active directories is the
  fallback for a run this process did not start. Two projects holding that run id is a refusal
  naming both, not a coin toss.
- `runMap`/`claimedRuns` are that record: `serveMailbox`, `nextTick` and `claimAndStart` take the
  project's recorder, `record` runs at the claim and `finish` when the run's goroutine ends. Nil
  means "no server behind this loop" (the mailbox tests, the task commands) and records nothing.

Wiring: `newMCPServer` takes a `serverSide` (the machine's live config, run resolution, reload) and
`newAgentServer` a `runConfig` func, both answered by `projectServer` when there is a list and
trivially by a single `configHolder` when there is not; `reloadOnSIGHUP`/`reloadHandler` take a
`reloader`. `reloadResult` gained `Watched` and `Faults`, `POST /reload` answers `changed`,
`watched` and `refused: [{project, error}]`, and `describeReload` puts the refused projects last on
the log line. Changed settings are spelled `project <dir>: <setting>`, with server-level settings
standing alone and skipped in the per-project diffs: every project is merged onto the machine layer,
so reporting them per project said "four projects changed `server.projects`".
`mcpConfigPath`/`modelsConfigPath` are now the single answer to where those two files go, used by
the writers and by the reporting, and `makeMailboxDirs` is the queue-making that `project add` and a
server taking a project on now share.

`main.go`: no machine-level `mcp.json`/`models.json` and no machine-level mount check — the machine
has no agent directory, each project has its own — then `projects.load()`, `Machine cap: …`, the
bind, `projects.watch()`, and `projects.stop()` after `Serve` returns. The machine's own `./tickets`
is no longer polled, and the log says so rather than printing a queue none of the watched projects
owns: every queue polled belongs to a listed project, and a directory belongs to whoever happens to
be standing there. It is still where a command run without `-C` looks, which is exactly why a server
polling it would be running an unlisted project's work from a config it deliberately does not read.
`AGENTS.md` and `config.yaml` gained the same rule from the person's side.

## Things worth a reviewer's eye

- **`agents.<name>.max` was already machine-wide.** `capacity` counts that agent's *containers*, and
  a container carries no project label, so per-project gates change only whose runs wait behind
  whose: two projects both saying `coder: 2` get two coder containers between them, not two each.
  Splitting that number per project, and deciding which project takes the next free slot once
  several queues are ready, are left as the follow-up; `AGENTS.md`, `config.yaml`, `agentSlots` and
  the package comment all say so, so the next reader does not rediscover it. The existing capacity
  tests are where a project label would change the answer.
- **A listed project whose queue is in the way is refused.** The server makes queue directories now,
  through `mailboxTargetUsable`, so `…/tickets/active` standing as a file is a refused project named
  in the log while the others are served. That is a new consequence of a server building mailboxes.
- **Still out of scope, each marked in a comment**: taking a project off the list while it has runs;
  a panic inside a *run* (`claimAndStart` starts it on its own goroutine, and recovering there means
  deciding what happens to the claimed ticket and the held slot); per-project slot allocation.

## Tests

`src/serve_projects_test.go` (helpers `newServedPair`, `writeServedProjectFile`, `newListProject`,
`rewriteMachine`, `listener`, `mcpSubmit`, `runningTicket`, the `polling` counter and two loop stubs)
and 12 tests cover: two queues polled by one process whose submissions land on their own projects'
tickets through the one listener (that ticket moves once a run starts, so a mid-run submission is
following the file and not a directory); one loop per project, however `watch()` and a reload may
overlap; each project's `mcp.json` naming the one port, nothing written for a project directory that
is not on the list, and each project's model catalog written from its own router; `watch()` making a
listed project's queue exist; a submission resolved by the record after its ticket left the active
directory (so only the record can answer), resolved for a `.wip` this server never started, refused
when two projects have the run id, refused when none does; the record living exactly as long as the
run; startup setting aside an empty directory, an unparseable file and a missing one while serving
the rest; a reload where one project's file went bad (its submissions still find its live config and
its ticket, its loop keeps polling, the other project's change still publishes); a project refused at
startup being taken on at the next reload; what `POST /reload` answers with; and a poll that panics —
caught, logged against its project with a stack, restarted — leaving the other project's queue
polled.

Every `serveMailbox` call in `mailbox_test.go`, `capacity_test.go` and `workflow_test.go` gained the
recorder argument (`nil`: a loop with no server behind it). `reload_test.go`'s `postReload` takes a
`reloader`, so the holder-based reload tests go on asserting against a one-project server next to the
list ones, including `TestReloadRefusesAProjectFileThatSetsAServerSetting` — which is the rule the
per-project diff follows when it skips the machine's own settings.

Two data races showed up under `-race` and are fixed as design rather than as test suppression: a
loop used to read the package-level seam every tick, so a test restoring it fought a running loop. A
loop now keeps the poll its project started with (which also makes a stub installed after a watch
meaningless, said where the stubs are documented), and every loop has a context of its own that
`stop()` ends — `newServedPair` stops its server with the test, before the temp directories go.

## Checks, run from `src/`

    go build ./...                      ok
    go vet ./...                        ok
    gofmt -l .                          (nothing)
    go test -count=1 ./...              ok (204s)
    go test -race -count=1 ./...        ok (222s)

---

# review - ac4a71b24828

# Review — serve every project from one server

**Not taken as it stands, one thing in the way:** a reload still writes the machine's own agent files under the process's working directory — `rewriteAgentFiles` at `src/reload.go:193`, reached from `projectServer.reload` at `src/serve_projects.go:461` — which is the one directory this ticket says `serve` must neither read nor act on. Everything else here I would take as it stands, including all six findings from the first review, which are fixed — the two behavioural ones with a test that would fail without the fix.

## Checks I ran, and what they said

All from `/work/src`, none of which writes to the tree (`/work` is mounted `ro`; `go build`, `go vet`, `gofmt -l` and `go test` write only to `GOCACHE`/`TMPDIR`). The binary and the scratch copy I built went to `/tmp`.

| check | result |
| --- | --- |
| `go build ./...` | pass |
| `go vet ./...` | pass |
| `gofmt -l .` | prints nothing |
| `go test -count=1 ./...` | pass — `github.com/CalebFrench` 204s, `docker` 1.0s, `task` 1.0s |
| `go test -race -count=1 ./...` | pass — 222s / 1.0s / 1.0s, no race reports |
| the 12 new tests + the 2 `serve` subprocess tests, `-race -count=1` | all 14 pass |

Beyond the suite I ran the real thing (`go build -o /tmp/orcai .`) over a machine file listing two projects under `/tmp/exp`: it logged both projects read, wrote each project's `mcp.json` under that project's own `agentDir`, printed the machine cap once, started one polling line per project, and left the start directory empty. A `SIGHUP` after editing `docker.agentDir` in the machine's file produced `docker.agentDir`, `project …/alpha: docker.agentDir`, `project …/beta: docker.agentDir` — and a new `mcp.json` **in the cwd**. Adding a third project to the list and signalling again read it, wrote under its own directory, and reported it as newly watched. `SIGTERM` shut it down clean.

Tree integrity: `git -C /work status --short` is exactly what was handed over — 16 modified files plus `src/serve_projects.go` and `src/serve_projects_test.go` untracked — no `.wtest`, nothing ignored, and `find /work -newermt` since I started finds nothing. I ran no formatter, no `go mod tidy`, no `-w` of any kind. The stress test I mention under "Smaller things" was run on a copy at `/tmp/copy`, never here.

## The acceptance criteria, one at a time

1. **`serve` reads `server.projects`, each project's `config.yaml` over the machine's, relative paths measured from the project.** Met. `serveConfig` (`main.go:231`) is defaults plus the machine's file with no project layer; `loadProject` → `openProject(machineFile, dir, projectConfigRequired)`; `newProjectConfigHolder` re-reads the same pair on reload. Confirmed by hand: `docker.agentDir: orc-agent-two` in the machine's file landed at `<project>/orc-agent-two/` under each project, not under the start directory.
2. **Each project gets its own `mcp.json`/`models.json` in its own `agentDir`, and its own mailbox watcher.** Met. `loadProject` writes both and logs each path; `watch()` starts one loop per project. `TestEachProjectWritesItsOwnAgentFilesForTheOnePort`, `TestTheModelCatalogOfEachProjectIsWrittenFromItsOwnConfig` (the second project is refused because its router does not serve that model, which is the proof the catalog is built per project), `TestWatchingAProjectMakesItsQueue`, `TestOneServerWatchesEveryProjectOnTheList`.
3. **A project that will not load is a warning naming it and the fault, skipped, non-fatal, retried at the next refresh.** Met. `logProjectFault` (`serve_projects.go:653`) says `warning: project <dir>: <err>`; `TestAProjectThatWillNotLoadIsSetAsideAndNamed`, and `TestAProjectRefusedAtStartupIsTakenOnWhenItsFileReadsAgain` covers the retry through the reload path.
4. **One MCP listener on the machine's `server.port`; the directory the process stands in is not a project.** Startup: met, and pinned hard — `TestServeStartsFromADirectoryThatIsNoProject` now asserts `pair.plain` is *empty* afterwards, and `TestServeReadsNoConfigFromTheDirectoryItStandsIn` puts a `config.yaml` underfoot naming a different port, a different list, a different mailbox and `agentDir: ./underfoot`, then checks none of it shows and `underfoot` was not made. **Reload: not met.** See "What is in the way".
5. **A submission carries only a run id and resolves to the right project, map first, search across every `active/` as the fallback.** Met. `configForRun` → `runMap.lookup` → `searchForRun`; `searchForRun` refuses rather than guessing when two projects hold the id, which is the right call. `record`/`finish` are placed correctly in `claimAndStart`: the container is *created* by `caps.reserve` but not started until `runStarted`, so there is no window in which a run could submit before it is recorded — the comment's claim holds.
6. **Per-project gates, `agent.max` still machine-wide from container labels.** Met, and now true in the prose too. Each `servedProject` gets its own `configHolder` with its own `agentGateSet`; the machine-wide truth is still `capacity.reserve`, which takes the machine's agents lock and re-counts *inside* it before creating, so two loops in one process are no looser than two processes were. `machineCapWord` says so on the startup line and AGENTS.md and `config.yaml` now spell it the same way.
7. **SIGHUP and `POST /reload` reload machine file, list and every project; per-project change names and refusals; a broken project keeps its last good config and keeps polling.** Met. `projectServer.reload` refuses the whole reload if the machine layer is refused (right: every project merges onto it), names each project's change as `project <dir>: <path>`, skips `serverLevel` settings so one machine change is not repeated per project, and a project that fails keeps its holder, its `root` and its loop. `TestReloadReloadsEveryProjectAndNamesTheOneThatFailed`, `TestReloadAnswersWithTheProjectsItWatchedAndRefused`.
8. **A panic in one project's loop does not take the server down.** Met. `pollProject` recovers and `loop` logs it against the project; `TestAPanicInOneProjectsLoopLeavesTheOthersRunning` checks the other queue is still being polled afterwards.
9. **Tests.** Met — 12 in `serve_projects_test.go`, all listed behaviours covered and the run-map test moves the ticket file so it proves the map is answering rather than the glob. The loop-counting stub is restored on cleanup, and the ambient-git rule is respected.
10. **Docs.** Met in substance; one sentence is wrong for the wrong reason (below).

## What is in the way

**The machine config holder still rewrites the machine's agent files, and the machine's config has no base to measure them from.** `configHolder.reload` calls `rewriteAgentFiles(live, next, changed)` (`reload.go:193`) whenever a machine-layer change touches `docker.agentDir`, `docker.modelBaseURL`, `agent.decision.model` or any `agents.*.model|provider`. For a *project* holder that is exactly right, and I verified it works: each project's file is rewritten under its own directory. For the *machine* holder it is the leftover of the old design — `serveConfig` loads with an empty project base (`loadLayers(machineFile, "", "", projectConfigNone)`), and `resolvePathsIn` says plainly what an empty base means: "the working directory … and what a server still means" (`config.go:1326`). So the machine's default `docker.agentDir` (`./orc-agent`, `config.go:1044`) resolves to `<cwd>/orc-agent`, and the reload creates it and writes `mcp.json` there.

That is the directory this ticket goes out of its way to disown. It is worse than a stray file when a person does the obvious thing and runs `cd /srv/orc.ai && orc.ai serve`: the reload then overwrites *that checkout's* `orc-agent/mcp.json` with the machine's config, i.e. the standing directory is acted on as a project, and its runs get a machine-built file rather than their own. The asymmetry is the tell — `main.go:274` states the rule for startup ("Nothing here writes the machine's own agent files"), and startup does keep it; the reload half kept the old call.

Correct looks like: a list server's machine holder writes no agent files at all, and says so where it is built. `newServerConfigHolder` (`reload.go:115`) already exists, already carries the sibling admission ("The gate set it opens is never claimed on a server that serves a list"), and is used by `main.go:266` and one test only — so a flag on the holder that skips `rewriteAgentFiles`, set there, is the narrow fix; project holders keep the call. Then extend `TestServeReadsNoConfigFromTheDirectoryItStandsIn` (or the `…ThatIsNoProject` one, which already asserts the start directory stays empty) to change `docker.agentDir` in the machine's file, signal, and assert the directory is still empty — the assertion that would have caught this, and which today only ever checks the process before its first reload.

## Smaller things, in the order I would fix them

1. **`stop()` can be waiting while `watchProject` adds a loop** (`serve_projects.go:222` adds under `ps.mu`; `stop` at `:246-259` calls `ps.loops.Wait()` with no lock and no stopped flag). A reload in flight during shutdown can therefore `Add` while `Wait` is parked and the counter is zero — which `sync.WaitGroup` documents as misuse, the panic being `Add called concurrently with Wait` — and can start a mailbox loop after `serve` has returned. The comment above `stop` asserts "nothing starts a loop after stop has returned"; nothing enforces it. Practical severity is low (the process exits moments later), and I want to be straight that I could not provoke it: 8 attempts in a scratch copy with 200 projects being taken on while `stop()` drained, using a stub poll that leaves immediately, never hit the window. The argument is the contract, not the repro. Fix: a `stopped bool` under `ps.mu`, set in `stop()` before it cancels, checked in `watchProject` — then the comment is a fact.
2. **`config.yaml:14-19` gives the right advice for a reason that is not true.** "putting it there would apply it twice, measured from wherever the server happened to be started": mount lists merge by target and the upper layer's entry replaces the one at the same target whole (`mergeMountLists`, `config.go:365`), so nothing is applied twice; and a machine-layer *relative* directory is re-based onto each project that inherits it, so it would be measured from every listed project's own directory, not from the start directory. The accurate reason is that these paths name this checkout, and a machine-level copy would hang under every other listed project too. `AGENTS.md` is instructions to the next agent; a wrong reason there gets repeated. (The "measured from wherever the server started" half is true of exactly one thing — the machine holder's own config — which is the blocker above.)
3. **A refused project is reported twice on SIGHUP**: `logProjectFault` logs `warning: project X: …` inside `reload()`, and `describeReload` then appends `; N project(s) refused: project X: …`. `POST /reload` logs only the warning and answers with the body, so the double line is SIGHUP's. Either is defensible; if it is deliberate, one sentence should say so. While there: `logProjectFault` hand-rolls the same line `projectFault.String()` exists to spell (`serve_projects.go:642` vs `:653`) — `log.Printf("warning: %v", projectFault{dir, err})` is one spelling instead of two.
4. **"A project that leaves the list keeps its loop" is a code comment with nothing pinning it** (`serve_projects.go:455-458`). Deliberate and reasonable, but it is invisible in AGENTS.md and no test names it, so it reads like an oversight to whoever picks up the removal ticket. One sentence in AGENTS.md and one test that drops a project from the list and asserts it is still polled would make the boundary explicit.

## The first review's findings

- **`agents.<name>.max` prose** — fixed. AGENTS.md now says the gates are per project while `agents.<name>.max` is still counted from that agent's containers machine-wide ("two projects that both say `coder: 2` get two coder containers between them rather than two each", `AGENTS.md:41-43`), same in `config.yaml`, `machineCapWord` and the package header, and it names per-project splitting as the next ticket. The code and the docs now agree.
- **Startup/reload could give one project two loops** — fixed by the `watching` mark taken under `ps.mu` in `watchProject`, with `TestOneMailboxLoopPerProjectHoweverTheReloadAndStartupOverlap` (the stub counts loops per project, so it fails without the mark).
- **Dead `servedProject.name`** — gone.
- **`mcpConfigPath`/`modelsConfigPath` unused by the writers** — now the single answer, used by both writers and both log lines.
- **Duplicated queue-directory rule** — `makeMailboxDirs` is shared with `ensureProjectMailbox`, and `prepareProjectMailbox` is the config-shaped half the loader uses, with a comment explaining why the loader cannot use the directory-shaped one.
- **Missing tests** — 12, listed above; all pass under `-race`.

## Style

House style, and it reads like it: interfaces named for the question they answer (`serverSide`, `runIndex`, `mailboxLoopFunc`), helpers introduced by why they exist rather than what they do, comments carrying the consequence of getting it wrong instead of restating the code, refusals naming what was refused. `grep` finds no `TODO`/`FIXME`. Long lines are normal here (`mailbox.go` is longer than anything in the new files), so line length is not a note. The new `projectServer` file is 691 lines with a clear top-to-bottom order — list, holder, loop, resolve, report — and `main.go`'s `serve` got shorter and clearer for it. The two test helpers (`newServedPair`, the blocking `stubMailboxLoop`) restore state on cleanup, so nothing leaks into the rest of the package.

## Order for the next agent

1. Stop the machine holder rewriting agent files (`reload.go:193` / `reload.go:115`), and add the reload case to the standing-directory test.
2. `stopped` flag in `projectServer` so `watchProject` cannot add after `stop()`; the comment at `stop()` then describes what happens.
3. Correct the `config.yaml` sentence about applying paths twice; keep the advice.
4. Decide the double fault line on SIGHUP, and let `logProjectFault` use `projectFault.String()`.
5. One AGENTS.md sentence plus one test for "off the list keeps its loop", so the removal ticket inherits a named boundary rather than a guess.

After 1 and 2 I would take this as it stands.

---

# coder - 65f192e4a083

## What this ticket changed

One `orc.ai serve` process now serves **every** project in the machine's `server.projects` list,
on one port, with one listener, one mailbox loop per project, and per-project config, mailbox,
agent files and logs.

### New: `src/serve_projects.go`

The whole multi-project server lives in one file, with two types:

- **`servedProject`** — one project on the list: its directory, its own `configHolder` (machine
  config with that project's `config.yaml` over it), its own mailbox queue, its own `mcp.json`
  and `models.json` written under its own `docker.agentDir`, its own agent gates, and a `watching`
  / `stop` pair so the loop it owns can be cancelled.
- **`projectServer`** — the server's list of `servedProject`, plus the machine `configHolder`, the
  one listener's `submissions`, the `runMap`, and a `stopped` flag.

Behaviour it implements:

| Concern | How it works now |
| --- | --- |
| Startup | `load()` reads the machine list, then `loadProject(dir)` per directory. A project that will not load is set aside and named as a warning; the server still comes up and watches the rest. |
| One port | `serve` builds one listener and hands the same `submissions` to every project. Nothing per-project opens a socket. |
| One loop per project | `watch()` starts `loop` for each loaded project; `watchProject` is idempotent (`p.watching`), so overlap between startup and reload cannot start a second loop for one project. |
| Submission routing | `runMap` records run-id → the project holder that claimed it, `finish` drops it when the run ends. `configForRun` answers from the map first and falls back to `searchForRun`, which looks through each project's claimed tickets — so a submission reaches its own ticket through the one listener. |
| Reload | `reload()` reloads the machine holder and every project holder, returning a `reloadResult` that names what changed (machine lines plus `project <dir>: <path>` lines), what was newly watched, and what was refused. A refused project keeps the config it loaded with. |
| Panic isolation | `pollProject` recovers, so a panic in one project's loop is a fault naming that project and leaves the others running. |
| Shutdown | `stop()` sets `ps.stopped` under `ps.mu`, cancels every loop and waits. `watchProject` returns early on `ps.stopped`, so a reload in flight during shutdown cannot add to a `WaitGroup` already being waited on or start a loop after `serve` returned. |

### Changed files

- **`src/reload.go`** — `configHolder` gained `noAgentFiles`. The machine holder
  (`newServerConfigHolder`) sets it, because it has no project directory to resolve a relative
  `docker.agentDir` against, and the fallback would be the process working directory. So a
  machine reload reports changed `docker.agentDir` and moves each project's agent files under
  that project, but writes nothing underfoot. Project holders still write their own files.
  `describeReload` lists refused projects by directory only, since `logProjectFault` already logs
  the full fault once when the reload reaches it.
- **`src/main.go`** — `serve` builds the `projectServer` instead of a single mailbox loop; the
  reload handler and SIGHUP path go through `projectServer.reload`. `serve` reads the machine's
  file and `server.projects`, never `./config.yaml`: the directory a server was started in is
  where a person happened to stand.
- **`src/mailbox.go`, `src/server.go`, `src/tools.go`, `src/project.go`, `src/mcpconfig.go`,
  `src/modelsconfig.go`** — threaded the per-project holder/root through the mailbox loop, the
  agent-file writers, the model-catalog writer and the tool surface, so a run of a project reaches
  this process and finds its own ticket.
- **`AGENTS.md`** — documents which config a command reads (project vs machine), that each project
  gets its own watcher/gates/`mcp.json`/`models.json`, that a project that will not load is a
  warning and never a server that stops, and the two deliberate current limits below.
- **`config.yaml`** — comments now explain why `agent.logDir` and `docker.mounts` belong in this
  checkout's project file: a project's file applies whole over the machine's, so a machine-level
  copy of a project setting would hang under every project on the list.

## Tests

`src/serve_projects_test.go` (new, 15 tests):

- `TestOneServerWatchesEveryProjectOnTheList`
- `TestOneMailboxLoopPerProjectHoweverTheReloadAndStartupOverlap`
- `TestNothingIsPolledAfterTheServerHasStopped`
- `TestEachProjectWritesItsOwnAgentFilesForTheOnePort`
- `TestReloadOfTheMachineConfigWritesNoAgentFilesUnderfoot`
- `TestTheModelCatalogOfEachProjectIsWrittenFromItsOwnConfig`
- `TestWatchingAProjectMakesItsQueue`
- `TestASubmissionFindsItsProjectByTheRunItNames`
- `TestTheRunMapHoldsTheProjectUntilTheRunIsOver`
- `TestAProjectThatWillNotLoadIsSetAsideAndNamed`
- `TestReloadReloadsEveryProjectAndNamesTheOneThatFailed`
- `TestAProjectRefusedAtStartupIsTakenOnWhenItsFileReadsAgain`
- `TestAProjectThatLeavesTheListKeepsItsLoop`
- `TestReloadAnswersWithTheProjectsItWatchedAndRefused`
- `TestAPanicInOneProjectsLoopLeavesTheOthersRunning`

`src/project_scope_test.go` — `TestServeReadsNoConfigFromTheDirectoryItStandsIn` now witnesses the
reload from the child process's side: it edits the child's real machine file, POSTs `/reload`, and
asserts the answer names `docker.agentDir` plus `project <alpha>: docker.agentDir` and
`project <beta>: docker.agentDir`, that each project's `mcp.json` moved under that project
(measured from the project), and that nothing appeared under the directory the server was started
in. New helpers `reloadAnswer` and `reloadingMachine`; the latter must be given the machine file
`writeGlobal` returned, not a separate fixture path, since `writeGlobal` moves the default location
by changing `XDG_CONFIG_HOME`.

Existing serve tests (`TestServeStartsFromADirectoryThatIsNoProject`,
`TestServeRunsNoProjectThatStandsWhereTheServerStands`) still pass, along with the touched
`capacity_test.go`, `mailbox_test.go`, `reload_test.go`, `tools_test.go`, `workflow_test.go`.

## Verification (all from `src/`)

- `gofmt -l .` — prints nothing
- `go vet ./...` — clean
- `go test -count=1 ./...` — `ok github.com/CalebFrench 204.292s`, `ok .../docker 0.002s`,
  `ok .../task 0.006s` (`/tmp/test_final2.log`; earlier full runs `/tmp/test_plain2.log`
  `204.313s`, `/tmp/test_final.log` `204.715s`)
- `go test -race -count=1 ./...` — `ok github.com/CalebFrench 222.691s`, `ok .../docker 1.018s`,
  `ok .../task 1.019s` (`/tmp/test_race2.log`)
- Focused serve/reload set (`TestServe|TestAProject|TestNothing|TestReload|TestOne|TestTheModel|
  TestEachProject|TestASubmission|TestTheRunMap|TestWatching|TestProject`) — `ok 2.561s`

Tree left **uncommitted** as handed over: 18 entries in `git status --porcelain` (16 modified,
`src/serve_projects.go` and `src/serve_projects_test.go` untracked), HEAD still
`8ee899c Merge branch 'pick-the-project-from-the-command-line-3679858d'`.

## Deliberate current behaviour, and what is left for later tickets

- **A project that comes off the list keeps its loop.** Stopping it would strand an in-flight run,
  a claimed ticket file, or a submission that has nowhere to land. `TestAProjectThatLeavesTheListKeepsItsLoop`
  pins this: after the project leaves the machine list, reload reports it as neither refused nor
  newly watched, it stays held and polled from the same queue with the same holder, and a run
  belonging to it still resolves and submits to its own ticket. Taking such a project away cleanly
  is the next ticket.
- **`agents.<name>.max` and `agent.max` are still machine-wide.** A container carries no label
  saying which project started it, so two projects both saying `coder: 2` get two coder containers
  between them rather than two each. Splitting the cap per project, and deciding which project
  takes the next free slot, is deferred.
- Not in scope here and not implemented: invalid markers, and project removal while runs are in
  flight.

## Notes for the next agent

- The machine `configHolder` has `noAgentFiles` set on purpose. Do not "fix" it by letting it
  rewrite agent files: it has no project base for a relative `docker.agentDir`, and the fallback
  is the server's working directory, which the tests assert stays untouched.
- `stop()` must keep setting `stopped` before it waits. Without it a reload racing shutdown can add
  to a `WaitGroup` already being waited on, which is a panic, not a failure.
- A refused project at reload keeps its previous holder and loop; only its file is re-read at the
  next reload.
- Faults are said once per reload: `logProjectFault` logs the full `projectFault`, and
  `describeReload` names refused directories only. The POST `/reload` JSON still carries the
  project/error detail.
- Any new test that shells out to git must set up its own environment the way `gitEnv` in
  `src/git_test.go` does — the suite must not depend on ambient `GIT_DIR`/`GIT_WORK_TREE`/
  `GIT_INDEX_FILE`.

---

# review - 13a2fe7c4f76

# Review: serve-every-project-from-one-server-b75123ed

## Verdict

**Take it as it stands.** Nothing in the ticket is unmet, the four commands the project asks for pass
(including `-race`), and the change stays inside what the ticket asked for. The one thing that blocked
this in the previous round - a machine-layer reload writing agent files under the directory the server
happens stands in - is fixed and pinned by a test, and I confirmed the fix both from the test and by
hand against a running server.

One behaviour this change turns into a wart is worth a ticket of its own (F1 below). It is a false
refusal that fails safe, it is outside this ticket's wording, and I would not hold the merge for it.
Everything else is nits.

## 1. Against the acceptance criteria

**One server watches every directory in `server.projects`.** Met. `serve` builds a `projectServer`
(`src/serve_projects.go`) and, per listed directory, `loadProject` then holder then `watchProject`.
Verified live: a machine file listing `/tmp/exp/alpha` and `/tmp/exp/beta`, started from a third
directory, logged

```
Watching 2 projects: /tmp/exp/alpha, /tmp/exp/beta
project /tmp/exp/alpha: polling /tmp/exp/alpha/tickets/active every 500ms (...)
project /tmp/exp/beta:  polling /tmp/exp/beta/tickets/active every 500ms (...)
```

and created each project's own `tickets/{active,blocked,complete}`.
`TestOneServerWatchesEveryProjectOnTheList` pins two loops, and
`TestOneMailboxLoopPerProjectHoweverTheReloadAndStartupOverlap` pins that it stays two and not four -
which is the real fault this shape invites: two sets of gates for one project.

**One MCP listener on the machine's `server.port`.** Met - the single `MCP server listening
@:18081/mcp` line above, and the same test asserts one listener.

**The working directory is not a project, and starting in a directory with a config changes
nothing.** Met, and this is the part I did not take on faith. `serveConfig` loads with
`projectConfigNone`, and the machine holder carries `noAgentFiles` so `rewriteAgentFiles` is skipped
for it (`src/reload.go:212`). Manual test: started in `/tmp/exp/checkout`, which holds a `config.yaml`
and an `orc-agent/mcp.json` planted with `{"planted":"keep me"}`. After startup, and after a SIGHUP
that moved `docker.agentDir` to `./elsewhere`, the planted file still read `{"planted":"keep me"}`, no
`orc-agent` and no `elsewhere` appeared under the start directory, and the two files landed in
`/tmp/exp/alpha/elsewhere/mcp.json` and `/tmp/exp/beta/elsewhere/mcp.json`. Pinned by
`TestServeStartsFromADirectoryThatIsNoProject` and
`TestServeReadsNoConfigFromTheDirectoryItStandsIn` (`src/project_scope_test.go:1166`, `:1258`).

**Each project's `mcp.json` names the one port and lands in its own agent directory.** Met - visible
in the manual run above; `TestEachProjectWritesItsOwnAgentFilesForTheOnePort`,
`TestTheModelCatalogOfEachProjectIsWrittenFromItsOwnConfig`, and `TestWatchingAProjectMakesItsQueue`
for the mailbox directories.

**A run submitted from either project appends to that project's ticket.** Met at the seam.
`projectServer.configForRun` answers from the `runMap` first and only walks the projects' mailboxes
when the map has nothing. `TestASubmissionFindsItsProjectByTheRunItNames` is the one that matters: it
asks the map and the glob apart (a run whose frozen ticket has been moved out of `active` still
answers from the map, and the test asserts the glob cannot answer it), places an unmapped run by the
ticket it froze, and then submits through the endpoint and reads the ticket back to check the words
landed on that project's file. `TestTheRunMapHoldsTheProjectUntilTheRunIsOver` covers two recorders
writing one map, `finish` taking the entry with the run, unknown and blank ids, and a recorder with no
map behind it. Reading `claimAndStart`: `rec.record(run)` sits after the rename to `.wip` and before
the goroutine that starts the container, and `finish` runs in that goroutine's teardown, so there is
no window in which a run can submit unrecorded and no entry left behind.

**A reload re-reads machine file, list, and every project's config, and reports per project.** Met.
Live log: `reload: 3 setting(s) changed: docker.agentDir, project /tmp/exp/alpha: docker.agentDir,
project /tmp/exp/beta: docker.agentDir`; a list change reports as `server.projects` once, not once per
project. Covered by `TestReloadReloadsEveryProjectAndNamesTheOneThatFailed`,
`TestAProjectThatLeavesTheListKeepsItsLoop` and
`TestReloadAnswersWithTheProjectsItWatchedAndRefused`. I checked `POST /reload` by hand too:
`{"reloaded":true}`, and with a broken project
`{"reloaded":true,"refused":[{"project":"/tmp/exp/beta","error":"the config does not load: ..."}]}`.

**A project whose file no longer loads keeps serving what it had, keeps its runs, and is reported with
the project named.** Met. Live: a SIGHUP with a malformed `beta/config.yaml` logged the warning and
`reload: nothing changed; 1 project(s) refused: /tmp/exp/beta` - the fault once, the summary naming
the project without repeating it. Alpha kept polling. Covered by
`TestAProjectThatWillNotLoadIsSetAsideAndNamed`,
`TestAProjectRefusedAtStartupIsTakenOnWhenItsFileReadsAgain` and the reload-failure test.

**A panic in a mailbox loop is recovered and logged against that project, and the others keep
serving.** Met. The recover sits at the poll seam (`pollProject`), which is the right narrowness - a
panic in the loop's own bookkeeping is not swallowed. `TestAPanicInOneProjectsLoopLeavesTheOthersRunning`
asserts the other project's poll count keeps rising. See N3 for the one thing I would change about it.

**Untouched on purpose:** `agents.<name>.max` still counts that agent's containers machine-wide and
`agent.max` is still the machine's cap. `capacity.go` is not in the diff at all, and `reserve` still
takes the machine lock and re-counts inside it, so two loops in one process are no looser than two
processes ever were. The `capacity_test.go` change is the new `serveMailbox` argument and nothing
else.

## 2. Does it build, and do the tests say what they claim

Run from `src/`:

- `go build ./...` - clean
- `go vet ./...` - clean
- `gofmt -l .` - prints nothing
- `go test -count=1 ./...` - `ok github.com/CalebFrench 204.773s`, `ok .../docker 0.005s`,
  `ok .../task 0.008s`
- `go test -race -count=1 ./...` - `ok 222.851s / 1.014s / 1.026s`, no races reported
- The 15 new and changed serve tests re-run with `-race -count=2`: pass, 2.7s. The four
  subprocess-backed `serve` tests re-run `-count=3`: pass every time, ~50ms each (they witness the
  port rather than sleeping), so they are not a flake waiting to happen.

The tests are real, not tautological - I checked each of the three new regression tests against the
fault it is supposed to pin: without the `watching` mark the blocking-poll test counts two loops;
without the `stopped` flag `TestNothingIsPolledAfterTheServerHasStopped` sees gamma's count move;
without `noAgentFiles` the start-directory assertion finds an `elsewhere`. The package-level
`runMailboxLoop` stub is restored with `t.Cleanup`, and no test in these files calls `t.Parallel`, so
the swap cannot leak.

**Limits of what I could prove here:** there is no Docker socket in this environment, so no run of a
real agent container - the submission routing is proven at the handler seam and through the map, and
the "two projects do not loosen the caps" claim is from reading `reserve`, not from watching two
containers.

**Scope.** 16 files modified, 2 added, +609/-172 plus 719 and 1267 new lines. `project.go` (the
`makeMailboxDirs` extraction), `mcpconfig.go`/`modelsconfig.go` (path helpers), `tools.go`
(resolve-first, one `errNoRunID`) and `server.go` (`serverSide`) are all load-bearing for the criteria
or were asked for in round one; `AGENTS.md` and `config.yaml` are the documentation the last review
required. Nothing in `capacity.go`, `agentslock.go`, `docker/` or `task/` moved. No `.orig`, no
`.rej`, no `.wtest`; the tree is byte-for-byte as handed over - I took an md5 manifest of every
tracked and untracked file before starting and compared it after, identical, and read-only checks are
all I ran (no `gofmt -w`, no `go mod tidy`).

## 3. Style

It reads like the rest of the repository. Comments explain why rather than what and carry the
consequence ("two sets of gates for one project and two claimers guessing about each other's
renames"); log lines are prefixed with the project so a list stays readable; `projectFault.String()`,
`projectChange` and `describeReload` keep the startup warning and the reload summary one sentence,
which I confirmed live. The nil-tolerant `runMap`/`claimedRuns` with the reason written next to them,
the seam at `runMailboxLoop`, and refusing a project rather than stopping a server all match existing
habits. `noAgentFiles` is the right shape for the problem - a holder that says what it cannot do - and
the interfaces (`runIndex`, `reloader`, `serverSide`) are small and justified. Two placement quibbles,
neither worth changing on its own: `(*configHolder).configForRun` lives in `serve_projects.go` while
the holder lives in `reload.go`; and the fact that `servedProject.poll` is fixed at watch time is
something a reader has to go find in a helper's comment.

## 4. Findings

**F1 (next ticket, not blocking): settings the machine's file no longer means anything still veto every
reload, and the refusal quotes a path under the working directory.** The machine holder still runs
`structuralRefusal` over `mailbox.active/blocked/complete` and `docker.workDir`. A list server polls no
machine mailbox and cuts no worktree from the machine's `workDir`, so the veto protects nothing - and
because a machine-layer refusal returns before the project loop, it blocks every project with it.
Reproduced with the built binary: editing only `mailbox.active` in the machine file gave

```
reload: refused: mailbox.active changes from /tmp/exp/checkout/tickets/active to
/tmp/exp/checkout/tickets2/active: the ticket files are already there, so a reload cannot
move it - restart orc.ai
```

and while that edit stood, a later SIGHUP carrying a genuine project change (`agents.coder.model` in
alpha) was refused as well. So tidying the machine file stops the whole fleet from reloading, with a
message pointing at a directory the server neither polls nor creates - the last place the server still
reads the directory it stands in as if it were a project. Before this ticket the machine's mailbox was
what got polled, so the refusal was right; it is this change that hollowed it out, and `configHolder`
already has the seam for the idea in `noAgentFiles`. It fails safe, which is why it is not blocking.

Nits, in the order I would deal with them:

- **N1** The write-up names `TestServeRunsNoProjectThatStandsWhereTheServerStands`; there is no such
  test in the tree. The two that do the job are `TestServeStartsFromADirectoryThatIsNoProject` and
  `TestServeReadsNoConfigFromTheDirectoryItStandsIn`. The coverage is there; the sentence is not.
- **N2** `listed()`'s dedupe by `projectIdentity` has no test. The comment stakes a claim ("Once is not
  a detail") and one loop per project is a criterion, but only one direction is pinned - the
  reload/startup overlap. Two spellings of one directory in the machine file (a real path and a symlink
  to it) are untested.
- **N3** A poll that panics logs a fresh warning plus a full stack every interval, forever - two lines a
  second at the default 500ms, for a loop that will panic again next tick. The house rule elsewhere is
  to say a repeating fault once and stay quiet (`waitLog`, `planFailures`, `capacity.createSaid`). The
  criterion only asks for a recovery logged against the project, so this is a taste call, but a
  deterministically panicking project will fill a log.
- **N4** `loadProject` creates the mailbox directories and writes both agent files before its last
  check, so a project refused at startup can leave an `mcp.json` and a `tickets/` tree behind. The
  model-catalog test only asserts `models.json` is absent for the refused project. Startup had this
  order already; a line of comment would be enough if it stays.
- **N5** Moving a project's `docker.agentDir` leaves the old files behind - I saw
  `/tmp/exp/alpha/orc-agent/mcp.json` still sitting next to the new `elsewhere/mcp.json`. Pre-existing
  `rewriteAgentFiles` behaviour, unchanged here, inert in practice.
- **N6** A project taken off the list is reported nowhere: no log line, no field, `Watched` and `Faults`
  both empty. `AGENTS.md` documents the behaviour and the next ticket owns it, but a `dropped:` word
  would be cheap and would save someone a puzzle.
- **N7** `AGENTS.md`: "a project's file applies whole over the machine's, so a setting written there
  would be the whole machine's version of it" - the layering is per setting (and mount lists merge by
  target), so that *because* is looser than the one beside it, which is the real reason ("hanging under
  every project on the list"). The advice is right; only the reasoning sentence wobbles.

---

# commit - e2aa43ca57f2

## Committed, and the branch already sat on main

The task's work was uncommitted in the worktree at the start; it is now one commit, and `main` was already its parent, so nothing had to move.

**Commit:** `1d05e59` — *"Serve every project in server.projects from one server, on one port"* — on `serve-every-project-from-one-server-b75123ed`, parent `8ee899c` (main's tip). One commit, no merge, no empty commit.

### What was staged

`git status --porcelain` showed exactly 18 entries, all of them this task's work, and all 18 went into the commit:

- new: `src/serve_projects.go` (719 lines), `src/serve_projects_test.go` (1267 lines)
- modified: `AGENTS.md`, `config.yaml`, `src/main.go`, `src/mailbox.go`, `src/server.go`, `src/tools.go`, `src/reload.go`, `src/project.go`, `src/mcpconfig.go`, `src/modelsconfig.go`, and the tests `capacity_test.go`, `mailbox_test.go`, `project_scope_test.go`, `reload_test.go`, `tools_test.go`, `workflow_test.go`

Total 2595 insertions / 172 deletions. Nothing was left out and nothing extra was added: no build output, no scratch file, no editor leftovers, no `.orig`/`.rej`/`.wtest` anywhere in the tree, and `go.mod`/`go.sum` did not move. The module cache in this container was cold, so the first `go build` downloaded deps — into `GOMODCACHE=/tmp/go/pkg/mod`, not the tree — and `go.mod`/`go.sum` already covered every import, so no resolution happened mid-run and no file changed as a side effect. `/work` is mounted `rw`, and the tree is writable; nothing needed a `gofmt -w` or `go mod tidy`.

### The checks, before and after

Run from `src/`, the four the project's instructions name:

| check | on the commit, before the rebase | on the rebased tree |
| --- | --- | --- |
| `go build ./...` | rc 0 | rc 0 |
| `go vet ./...` | rc 0 | rc 0 |
| `gofmt -l .` | prints nothing | prints nothing |
| `go test -count=1 ./...` | ok — `github.com/CalebFrench` 204.571s, `docker` 0.002s, `task` 0.007s | ok — 204.847s, 0.004s, 0.004s |

**Passed before, passed after: done.** Nothing was broken by this run and nothing was inherited broken from main.

### The rebase

`git rebase main` answered *"Current branch serve-every-project-from-one-server-b75123ed is up to date."* — main was `8ee899c`, already the parent of the new commit, so the replay was empty. There were no conflicts, so there was nothing to resolve and nothing was dropped from either side. No remote is configured (`git remote -v` is empty), so `main` cannot move on its own; it was re-checked at the end of the run and is still `8ee899c`.

### Where it ended

- `git log --oneline -3`: `1d05e59` on top of `8ee899c Merge branch 'pick-the-project-from-the-command-line-3679858d'`, then `14bf299`.
- `git merge-base --is-ancestor main HEAD` → rc 0, and `git rev-list --count main..HEAD` → `1`. One commit on main's tip, as expected.
- `git status --porcelain` is empty; no rebase in progress (`git rebase --show-current-patch` has nothing to show); nothing under `main` was rewritten, pushed or forced — the only history created here is `1d05e59`.

### For the next agent

The commit is exactly the code the last review took as it stands; no line of it was changed by this run. The review's non-blocking findings are therefore still open and are **not** in this commit: **F1** (the machine holder still runs `structuralRefusal` over `mailbox.*` and `docker.workDir`, so an edit to a setting a list server no longer acts on vetoes every project's reload, with a message quoting a path under the working directory — fails safe, wants its own ticket) and nits N1–N7, including that `agents.<name>.max` per-project splitting and the removal of a project with a run in flight are the two tickets after this one.

One gap in what was verified here: `-race` is not among the four checks the project lists, so this run did not re-run it. The coder and reviewer runs each report a clean `go test -race -count=1 ./...` on this same content (222s), and the content is unchanged since.
