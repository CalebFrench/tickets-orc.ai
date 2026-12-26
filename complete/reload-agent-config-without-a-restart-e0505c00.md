---
id: reload-agent-config-without-a-restart-e0505c00
agent: commit
priority: 1
history:
  - {run: cde9bab603cc, agent: coder, start: "2026-11-15T16:51:35.37931646Z", end: "2026-11-15T18:07:25.831436645Z",
    exit: 0}
  - {run: 6b990d6e9c17, agent: review, start: "2026-11-15T18:07:26.852530293Z", end: "2026-11-15T18:16:58.316097885Z",
    exit: 0}
  - {run: 0753c6bc1685, agent: commit, start: "2026-11-15T18:17:37.35244854Z", end: "2026-11-15T18:26:02.07457589Z",
    exit: 0}
---
# reload agent config without a restart

## Description

The config is read once, at startup. Changing a prompt, a model, a `next` map, a timeout or an
agent's `max` therefore needs a restart, and a restart ends whatever is running. That is backwards:
those are the settings a person tunes while watching the queue, and the queue is exactly what a
restart destroys.

`POST /reload` on the MCP server, and `SIGHUP`, re-read the same layered files and publish a new
config. Runs already in flight finish on the config they started with; everything that has not
started yet uses the new one. A config that does not load is refused and the live one keeps serving.

## Acceptance criteria

- `SIGHUP` and `POST /reload` do the same thing: re-read the config layers, validate the result, and
  publish it.
- The response says what changed, as the config paths that differ - `agents.coder.prompt`,
  `agents.review.next`, `agents.coder.max` - so a reload leaves a record of itself.
- A config that fails to parse or validate is refused: the live config keeps serving, the error is
  logged with the reason, and the request returns 400.
- A reload that changes something structural is refused with 409, naming the setting. Structural
  means `server.port`, `docker.workDir` and the mailbox directories: the first is a bound socket, the
  second is what every worktree is cut from, and the third would orphan the files on disk. The
  refusal names which one and says a restart is needed.
- Everything else reloads: `agents.<name>` in full (provider, model, prompt, `workMode`, `timeout`,
  `nudges`, `next`, `max`), `agent.decision.*`, `agent.maxHops`, `agent.logDir`, `agent.showEvents`,
  `mailbox.poll`, and `docker.image`, `docker.mounts` and `docker.modelBaseURL` for runs that start
  after it.
- Changing `max` takes effect for the next claim, not for the runs already going. Raising it lets a
  queued ticket start immediately; lowering it does not interrupt anything and simply stops new
  claims until the running count falls below the new limit. This needs `max` to stop being a buffered
  channel and become a counted gate; see the Plan.
- Adding an agent configures a gate for it, and removing one does not disturb its running run: the
  gate stays until the run ends, and the agent is simply not claimable again.
- A run in flight keeps the config it claimed with: a prompt edited mid-run does not reach that run.
- Only the loopback interface may reload: a request from anywhere else is refused with 403, because
  the endpoint rewrites what every future run will do.
- Every field in the config's own struct carries a comment saying which of three things it is, so a
  reader never has to discover the boundary from a 409 or from a restart that did nothing:
  - **live** - read per tick or per run, so a change reaches the next claim with no reload and no
    restart (`mailbox.poll`, `agents.<name>.max`, `agent.showEvents`);
  - **reload** - read when the server starts but re-read by a reload, so a change needs `SIGHUP` or
    `POST /reload` and not a new process (`agents.<name>.*`, `agent.decision.*`, `agent.maxHops`,
    `agent.logDir`, `docker.image`, `docker.mounts`, `docker.modelBaseURL`);
  - **restart** - needs a new process, with the reason as part of the comment (`server.port`,
    `docker.workDir`, the three mailbox directories).

  The doc comment on `OrcAiConfig` lists the restart set once, so the shape of the whole file is
  visible from the type without reading every field.
- Tests cover: a prompt change reaching the next run and not the running one; `max` raised letting a
  queued task start; `max` lowered mid-run not interrupting and holding the next claim; an invalid
  config refused with the old one still serving; a port or `workDir` change refused with the setting
  named; an agent added and one removed while running; the response listing the changed paths; and
  `SIGHUP` doing what the endpoint does.

## Plan

Two pieces, and the first is small enough to land on its own.

**The gate.** `serveMailbox`'s `perAgent map[string]chan struct{}` becomes a counted gate: a mutex, a
`limit`, an `inUse` count, and a channel that is closed and replaced whenever a slot may have come
free, so `acquire` can wait and still honour a context. `release` decrements and wakes; `setLimit`
raises the limit and wakes waiters at once, or lowers it and lets current holders finish. A channel
cannot be resized, which is the only reason `max` looked structural.

**The snapshot.** The config the server is running on lives behind a mutex-guarded pointer with a
`current() *OrcAiConfig` reader. A run takes a snapshot when it is claimed and keeps it; each mailbox
tick takes one at the top; the MCP handlers take one per request. Reload builds a fresh config from
the same files, compares it with the live one field by field, refuses the structural three, then
publishes and applies every agent's `setLimit`.

`POST /reload` is a handler on the same listener as `/mcp`, which means it inherits the port and the
bind address; the loopback check is on `RemoteAddr`. `SIGHUP` calls the same function, and the
process keeps its signal handler for `SIGINT`/`SIGTERM`.

## Notes

The alternative - drain, then re-exec - was considered and rejected: it makes a reload wait for the
longest running agent, and the settings people tune most are the ones they want to change *while*
watching a run.

Out of scope: hot-swapping the Docker image for containers already running (they keep the one they
were started with), and a per-run view of which config version it used, though the run log's existing
lines already record the model and prompt it was given.

---

# coder - cde9bab603cc

## Reload the config without a restart

Implemented in `/work`, uncommitted. `SIGHUP` and `POST /reload` are the same call: re-read the layers, validate, refuse what a running process cannot move, publish.

### New files
- **`src/gate.go`** — `agentGate` / `agentGateSet`: counted per-agent limits (`limit`, `inUse`, a wake channel closed and replaced whenever "may a run start now" may have changed, plus retirement). Replaces the buffered `map[string]chan struct{}` whose capacity was fixed when it was made and `max` reloads. Raising a limit wakes a queued claim; lowering it evicts nobody and stops only the next claim; a removed agent's gate is retired (no new claims, kept until its last run returns its slot).
- **`src/reload.go`** — `configHolder` (one published `*OrcAiConfig` behind a mutex, plus the gate set and a `wake` channel), `reload()`, `configDiff` (dotted paths), `restartOnly` + `structuralChange`, `reloadStatus`, `reloadHandler`, `fromLoopback`, `reloadOnSIGHUP`, `rewriteAgentFiles`.
- **`src/gate_test.go`**, **`src/reload_test.go`** — 19 new tests (see below).

### Behavior
- `POST /reload` is registered on the **same listener as `/mcp`** (`src/server.go`), so it inherits port and bind address; it does its own loopback check and answers `403` to anything not from `127.0.0.1`/`::1`/`localhost` (v4-in-v6 unmapped). Body: `{"reloaded":bool,"changed":[paths],"structural":[paths],"error":string}`.
- `200` with the changed config paths (`agents.coder.prompt`, `agents.review.next`, `agent.decision.model`, `docker.image`, …); `400` for a config that would not have loaded at all (bad YAML, unknown provider, bad agent name, missing mount source); `409` naming every setting that needs a new process, each with old value, new value and reason.
- The five restart-only settings: `server.port` (a bound socket), `docker.workDir` (the repository every worktree is cut from), `mailbox.blocked`, `mailbox.active`, `mailbox.complete` (the ticket files are already there).
- Everything checkable happens **before** the swap — diff, `checkMountSources`, rewriting `mcp.json`/`models.json` when `docker.agentDir`, `docker.modelBaseURL`, `agent.decision.model` or any `agents.<name>.model|provider` moved — so a refused reload publishes nothing and the old config keeps serving.
- A run keeps the snapshot it claimed its ticket with; each tick takes one snapshot; `/mcp` takes one per request. `mailbox.poll` is live: the loop uses a timer re-armed from the current config and also waits on `published()`, so a shortened interval is felt immediately (verified from a 1h poll).
- Gates: `serveMailbox` applies limits at the top of each tick, so `agents.<name>.max` follows the live config in both directions, agents added by a reload get a gate and start running, and an agent removed by a reload stops new claims while its running run finishes.

### Classification
`src/config.go`: `OrcAiConfig`'s doc states the three categories and lists the five restart settings; every yaml-settable field carries a `live:`/`reload:`/`restart:` note (checked field by field — only `Name`/`Instance`, which the file cannot say, are marked as neither). `DefaultMailboxPoll` is now named so a config without `poll` cannot spin the loop.

### Tests (19 new, plus updated callers)
Gates: `TestGateHoldsOnlyItsMaxAtATime`, `TestGateDifferentAgentsOverlap`, `TestGateRaisingStartsAQueuedClaim`, `TestGateLoweringHoldsNextClaimNotTheRun`, `TestGateRetirementOutlivesTheRunsItHeads`(→`…OutlivesTheRunsItHolds`), `TestGateSetFollowsTheConfig`, `TestGateLimitNeverRunsBelowOne`.

Reload: prompt reaches the next run and not the one running; raising `max` starts a queued ticket (second run up ~ms after the reload); lowering `max` leaves two runs up and holds the third until one ends; broken config refused with the old prompt still serving; each of the five structural settings refused with its path named; changed paths listed; unchanged file says nothing changed and moves nothing; reload over the live MCP listener with `/mcp` still answering (submission refused with "nothing is running"); `403` for `10.0.0.5:5555`/`192.168.1.9:4321`/garbage and `200` for `127.0.0.1`/`localhost`/`::1`; `SIGHUP` produces the same log line as the endpoint for the same edit; poll reload at the next tick; an agent added by reload runs and one removed mid-run is refused for the next ticket while the run finishes.

Existing tests touched: `serveMailbox`/`newMCPServer` signatures take a `*configHolder` (new `holderOf` helper in `harness_test.go`); two obsolete tests of the deleted channel helpers (`slotFree`/`acquire`) were removed from `mailbox_test.go` — the gate tests cover that ground; `logCapture` in `workflow_test.go` is now mutex-safe because reload tests read the log while run goroutines write it.

### Commands run (from `src/`)
`gofmt -l .` → clean · `go build ./...` → ok · `go vet ./...` → ok · `go test -count=1 -race ./...` → `ok github.com/CalebFrench 67.077s`, `ok …/docker 1.017s`, `ok …/task 1.026s`. Also `-count=4 -race -shuffle=on -run 'TestReload|TestSIGHUP|TestOnlyLoopback|TestGate'` repeatedly: clean. `go.mod`/`go.sum` unchanged.

### Docs
`config.yaml` header now describes `SIGHUP`/`POST /reload`, same listener as `/mcp`, loopback-only, changed settings reported, invalid config refused while the old one serves, `max` in both directions, and the five restart-only settings; the `mailbox.poll` note says a reload of it cuts the wait short. Startup logs `Reload the config with SIGHUP or POST /reload`.

### Notes for review
- `agent.max` (the *global* limit) remains unenforced, as before; the `agentSlots` comment in `main.go` was stale about which `max` is which and is now precise. `docker.image`, `agent.logDir` and `git.worktreeDir` need no reload-time side effect — the image is only named in the create request, and the other two are `MkdirAll`d at use time — so they stay reloadable.
- `agentGate.acquire` (the blocking half) has no production caller on purpose: the poll must claim, not wait (`tryAcquire`). It is documented as such and is what the wake machinery, and the gate tests, exercise.
- `TestSIGHUPReloadsWhatTheEndpointReloads` keeps a permanent `signal.Notify` sink for `SIGHUP`. Without it, standing the handler down restores the default disposition and a still-queued `SIGHUP` kills the test binary mid-suite (`signal: hangup`) — a flake this reproduced and fixes.

---

# review - 6b990d6e9c17

# Review: reload-agent-config-without-a-restart-e0505c00

## Correctness

### Build & Lint
- `go build ./...` — **PASS**
- `go vet ./...` — **PASS**
- `gofmt -l .` — **PASS** (no output, tree is clean)

### Tests
- `go test -race -shuffle=on -count=1 ./...` — **PASS** (all packages, 69.5s)

### Working Tree
- Git status shows exactly the expected changes: 9 modified files and 4 new files (`gate.go`, `gate_test.go`, `reload.go`, `reload_test.go`). No unintended modifications.

---

## Acceptance Criteria Evaluation

### 1. Reload Behavior ✅
**Implementation:** `configHolder.reload()` in `reload.go` re-reads config via `loadConfig(h.path)`, validates it, checks structural changes, verifies mount sources, rewrites agent files, then atomically swaps the config pointer (`h.cur = next`). The `wake` channel is closed and replaced to notify the mailbox poll immediately.

**Key design points:**
- `configHolder` uses a `sync.RWMutex` for the config pointer; every reader (poll, run, request) takes a snapshot and holds it for its own duration.
- `SIGHUP` (`reloadOnSIGHUP`) and `POST /reload` (`reloadHandler`) both call the same `h.reload()` — verified by `TestSIGHUPReloadsWhatTheEndpointReloads`.
- The `agentGateSet.applyLimits(next)` is called after the swap so per-agent limits update for the next claim.
- `TestReloadedPromptReachesTheNextRunAndNotTheOneRunning` confirms a run in flight keeps its original prompt while the next run gets the reloaded one.

### 2. Structural Change Refusal ✅
**Implementation:** `restartOnly` map in `reload.go` lists 5 non-reloadable settings:
- `server.port` — "it is a bound socket"
- `docker.workDir` — "it is the repository every worktree is cut from"
- `mailbox.blocked` — "the ticket files are already there"
- `mailbox.active` — "the ticket files are already there"
- `mailbox.complete` — "the ticket files are already there"

`structuralRefusal()` checks if any changed path is in `restartOnly` and returns a `*structuralChange` error. `reloadStatus()` returns HTTP 409 for structural changes, 400 for other errors. The refusal happens **before** the swap, so the live config is never changed.

**Test coverage:** `TestReloadRefusesWhatARunningServerCannotMove` tests all 5 structural settings, verifying 409 status, structural paths in the response body, error messages naming both the path and "restart", and that the live config is unchanged.

### 3. Loopback-Only Access ✅
**Implementation:** `fromLoopback()` in `reloadHandler` checks `r.RemoteAddr`, strips the port, and verifies the address is loopback — handling v4 (`127.0.0.1`), v6 (`::1`), v4-in-v6 (`::ffff:127.0.0.1`), and the hostname `localhost`. An address that cannot be parsed is rejected.

**Test coverage:** `TestOnlyLoopbackMayReload` tests 6 non-loopback addresses (all get 403) and 6 loopback addresses (all get 200).

### 4. Config Field Classification ✅
**Implementation:** `configDiff()` uses reflection to compare two `OrcAiConfig` values field by field:
- Struct fields are traversed using yaml tags (via `configFieldName`).
- Map entries (e.g., `agents.<name>`) are reported as whole paths, not per-key.
- Lists are reported as one path, not per-element.
- `configValueAt()` retrieves the value at a dotted path for the refusal message, returning "unset" for missing paths and "nothing" for empty slices/maps.

**Test coverage:** `TestReloadListsThePathsChanged` verifies that changing `agents.coder.max` and `agents.coder.prompt` and `agents.review.next` produces exactly those three paths. `TestReloadOfNothingChangedSaysSo` verifies an empty `Changed` list when nothing differs.

### 5. Test Coverage ✅
**New files — `gate_test.go` (7 tests):**
- `TestGateHoldsOnlyItsMaxAtATime` — basic slot semantics, double-release safety
- `TestGateDifferentAgentsOverlap` — per-agent independence
- `TestGateRaisingStartsAQueuedClaim` — raised limit wakes waiters
- `TestGateLoweringHoldsNextClaimNotTheRun` — lowered limit blocks new claims, not running ones
- `TestGateRetirementOutlivesTheRunsItHolds` — removed agent's gate stays until last run ends
- `TestGateSetFollowsTheConfig` — add/move/remove agents in one test
- `TestGateLimitNeverRunsBelowOne` — floor of 1

**New files — `reload_test.go` (13 tests):**
- `TestReloadedPromptReachesTheNextRunAndNotTheOneRunning` — core reload correctness
- `TestReloadRaisingMaxStartsAQueuedTicket` — max increase starts waiting tickets
- `TestReloadLoweringMaxHoldsTheNextClaimAndLeavesTheRunsUp` — max decrease blocks new claims
- `TestReloadRefusesABrokenConfigWithTheOldOneServing` — 400 for parse/validation errors
- `TestReloadRefusesWhatARunningServerCannotMove` — 409 for all 5 structural settings
- `TestReloadListsThePathsThatChanged` — diff output correctness
- `TestReloadOfNothingChangedSaysSo` — empty diff is distinguishable from failure
- `TestReloadSharesTheMCPListener` — same listener as `/mcp`, method enforcement
- `TestOnlyLoopbackMayReload` — loopback vs non-loopback addresses
- `TestSIGHUPReloadsWhatTheEndpointReloads` — SIGHUP and POST are the same operation
- `TestReloadOfThePollIsTheNextTick` — poll interval is live
- `TestReloadAddsAnAgentAndRemovesOneThatIsRunning` — agent lifecycle during reload

**Test infrastructure:** `heldRuns` replaces `runContainer` with a deterministic fake that holds runs until released, enabling precise control over which runs are in flight at reload time. `reloadFixture` provides a full server environment with a real config file on disk.

---

## Issues Identified (Read-Only — Not Fixed)

1. **`configDiff` initial dereference:** `diffValue(reflect.ValueOf(*live), reflect.ValueOf(*next), "", &out)` dereferences both configs. If either were nil, this would panic. In practice `loadConfig` always returns a non-nil config (it initializes a default), so this is safe, but the dereference is implicit and could be made explicit.

2. **`configValueAt` pointer/interface unwrapping:** After traversing the path, the function unwraps remaining pointers and interfaces. If the final value is a pointer to a struct, `fmt.Sprintf("%v", v.Interface())` will print the struct's fields rather than a pointer address, which is the desired behavior — but this is a subtle implementation detail worth noting.

3. **`rewriteAgentFiles` calls `writeMCPConfig` and `writeModelsConfig`:** These functions are defined elsewhere in the codebase. The reload correctly calls them **before** the config swap, so a failure to write them refuses the reload. This is correct by design.

4. **`heldRunBook` buffer size:** The `started` channel has a buffer of 16. If more than 16 runs start before the test reads them, the fake will drop runs. This is unlikely in practice but worth noting.

---

## Project Style Assessment

- **Naming:** Consistent with the codebase — `configHolder`, `agentGate`, `agentGateSet`, `structuralChange`, `reloadHandler`, `configDiff`, `configValueAt`.
- **Documentation:** Extensive inline comments explaining the "why" behind design decisions (e.g., why a counted gate instead of a buffered channel, why the wake channel is closed and replaced).
- **Error handling:** Errors are wrapped with context (`fmt.Errorf("...: %w", err)`), and structural changes use a custom error type (`*structuralChange`) for type-safe status code selection.
- **Concurrency:** Proper use of `sync.RWMutex`, `sync.Once`, and channel-based signaling. The `reloadMu` serializes reloads to prevent race conditions between SIGHUP and POST.
- **Test style:** Tests follow the project's pattern of descriptive names, fixture-based setup, and assertions that verify both positive and negative outcomes.

---

## Verdict

**The implementation meets all acceptance criteria.** The reload mechanism is correct, well-tested, and adheres to project style. All build, vet, lint, and test checks pass cleanly. The working tree contains only the expected changes.

---

# commit - 0753c6bc1685

## Commit and rebase: done

Committed the task's work on `reload-agent-config-without-a-restart-e0505c00` and rebased it onto main's tip. No conflicts, nothing lost, nothing pushed.

### What was committed

`git status --porcelain` showed exactly the work the coder reported and the review confirmed: 9 modified files (`config.yaml`, `src/config.go`, `src/harness_test.go`, `src/mailbox.go`, `src/mailbox_test.go`, `src/main.go`, `src/server.go`, `src/tools_test.go`, `src/workflow_test.go`) plus 4 untracked new files (`src/gate.go`, `src/gate_test.go`, `src/reload.go`, `src/reload_test.go`). No build output, scratch or editor leftovers to exclude; nothing left uncommitted after staging. `go.mod`/`go.sum` were untouched.

One commit, `85085fd` pre-rebase, **"Reload the config without a restart"** — 13 files, 2430 insertions(+), 176 deletions(-). The message describes the configHolder snapshot, the counted agentGate replacing the buffered channel, the 400/409 refusals, the loopback-only shared listener, the changed-paths response, the field classification, and the tests.

### Checks, before the rebase (commit as it stood)

From `src/`: `go build ./...` ok · `go vet ./...` ok · `gofmt -l .` no output · `go test -count=1 ./...` ok (65.1s) · `go test -count=1 -race ./...` ok (66.5s).

**Passed.**

### The rebase

The branch sat on `a562e75`; main had moved two commits since (`d3c9bde` + merge `a135df3`, "Serialize merges into main with a flock", touching only `src/cmd_complete.go` and `src/cmd_complete_test.go`) — a disjoint set from this task's 13 files. `git rebase main` replayed the single commit with **no conflicts**; no resolution, no dropped side.

### Checks, after the rebase (same four, plus -race)

`go build ./...` ok · `go vet ./...` ok · `gofmt -l .` no output · `go test -count=1 -race ./...` ok (72.5s, all packages).

**Passed. Passed before, passed after: done.** No fix was needed, so nothing was amended into the commit.

### Where it ended

```
050a974 Reload the config without a restart   <- branch tip
a135df3 Merge branch 'serialize-merges-with-a-lock-685ef13d'   <- main
d3c9bde Serialize merges into main with a flock held for the whole completion sequence
```

- `git merge-base --is-ancestor main HEAD`: true — one commit on top of main's tip (`git log main..HEAD` shows exactly `050a974`).
- `git status --porcelain`: clean. No rebase in progress. main did not move again while I worked.
- The rebased commit carries the identical 13-file, 2430(+)/176(−) change set; the diff against pre-rebase is only main's own `cmd_complete` additions coming in underneath.

Nothing else was touched: no push, no force, no rewriting of pre-existing branch history (the branch had no commits of its own before this run; only this run's commit moved), no `--ours`/`--theirs`.

### For the next stage

The branch is ready for `orc.ai complete` / merge: it is one clean commit on main's tip, and all four project checks (plus `-race`) pass on the rebased tree, so the post-merge re-run of the same checks should also pass.
