---
id: agents-time-out-5f0b6efd
agent: commit
priority: 1
history:
  - {run: 9a9ce4f161f6, agent: coder, start: "2026-11-13T22:09:00.896005973Z", end: "2026-11-13T23:30:03.557083287Z",
    exit: 0}
  - {run: 5c49fb89cd0b, agent: review, start: "2026-11-13T23:30:04.882095598Z", end: "2026-11-13T23:34:21.516653921Z",
    exit: 0}
  - {run: a8f2817e4a2d, agent: commit, start: "2026-11-13T23:37:39.384887248Z", end: "2026-11-13T23:49:14.203023928Z",
    exit: 0}
---
# agents time out

## Description

Nothing stops a run that never finishes. One sat for fourteen hours tonight: a model call was terminated, pi
retried, and the retry waited with no response until it returned, leaving a container and a `.wip` behind for
nobody. The server only ever learns a run is over when the container exits, so a container that never exits holds
its slot and its ticket forever.

Each agent gets a timeout. When a run passes it, the container is stopped and the task says so.

## Acceptance criteria

- `agents.<name>.timeout` is a duration (`30m`, `1h30m`), defaulting to one hour. Unset means the default, not no
  timeout; an invalid or non-positive value is refused at load like a bad `workMode`.
- The clock starts when the container starts and runs to the end of the whole run, not the end of a turn. A nudge is
  another turn on the same run, so it does not buy a fresh hour: a run that is nudged twice and ignored both times
  still stops at the one deadline, and a model that keeps talking cannot outlast the limit by talking.
- Output is not what keeps a run alive: a container that has said nothing for the whole timeout is stopped exactly
  like a chatty one, so the check is a clock rather than a gap between lines.
- A run that exceeds it is stopped: `SIGTERM` first, then killed if it is still there after a grace period, so a
  model mid-tool-call gets the chance to end cleanly. Stopping closes the run's stdin with it, so the supervisor
  cannot nudge a container it has just killed: the nudge loop ends with the run and no "ended without submitting"
  entry is written over the timeout entry.
- The task gains an entry saying it timed out: the agent, the run id, the timeout that was exceeded, and the path
  of that run's log, in a form a person can copy. It is written the way a submission is - frozen, appended, the
  orchestrator's separator - because a second writer on a live file is what the freeze windows exist to prevent.
- The entry is distinguishable from an agent's own submission at a glance, so nobody reads "timed out" as
  something the agent said. The heading says who wrote it.
- History records the run as it ended, with the exit code the kill produced; the entry explains why the code is
  that and not a real answer.
- `orc.ai watch` on that task says it timed out rather than that the run finished normally: the state line names the
  timeout and the run id, so a person watching sees the reason without opening the log.
- The slot is released and the ticket goes back to `blocked/`, exactly as any finished run does, so a timed-out
  run costs one slot for the length of the timeout and no more.
- A test uses a container that outlives its timeout and asserts: the run is stopped, the ticket comes back
  carrying an entry naming the timeout and the log path, and the history entry has the killed run's code. A second
  test drives a fake pi that stalls after its first turn, gets nudged, stalls again, and asserts the run still ends
  at the one deadline rather than one timeout per turn.

## Plan

`runAgent` already holds the context that stops a run at shutdown; the timeout is a `context.WithTimeout` around
it, or a `select` on the same channel, whichever keeps `docker.RunContainer` unchanged. Stopping the container is
the docker client's `ContainerStop` with a grace period - the same call `cancel-a-running-task-8b7b71c4` will
want, so whichever lands second should share it.

The deadline wraps the whole of `runAgent`, which is what makes the nudge loop inside it: the nudges are sent on
that run's stdin within that context, so the same cancellation that stops the container also ends the loop.

Appending the entry needs the same helper the submission path uses; today that lives in `tools.go` behind the
MCP call, so the write side should be lifted somewhere both can reach rather than duplicated.

## Notes

One hour is a starting point, not a measurement: tonight's coder runs were two to nine minutes when the router
was clear and sixteen when it was not, and reviewers were ten to twenty. If the timeout becomes a nuisance, it is
one config value per agent.

Out of scope: retry after a timeout, and noticing a run whose *container* has gone but which never returned -
that is the stuck-task problem, and it needs the sweep rather than a clock.

---

# coder - 9a9ce4f161f6

Implemented per-agent run timeouts for the orc.ai task runner, end to end: config → stop → task entry → history → watch → handback.

## Changes

**`src/config.go`** — `agents.<name>.timeout` as a duration (`AgentSpec.Timeout *time.Duration`, yaml `timeout`). Unset means `DefaultAgentTimeout` (1h), not no timeout; `validateAgents` refuses zero or negative values at load (`config: agents.<name>.timeout is 0s, must be a positive duration such as 30m or 1h30m`) and unparseable values fail the same place as any bad duration. `RunTimeout()` returns the configured value or the default.

**`src/docker/docker.go`** — new `StopRun(ctx, run, grace)`: looks the run's container up by its existing `ai.orc.run` label, `ContainerStop` with SIGTERM and a grace (constant `StopGrace` = 10s, so still-running containers get SIGKILL), then `ContainerWait` to report the exit code the container ends with. Errors when the run has no container (already gone).

**`src/agent.go`** — each run starts a deadline from container start: one `time.NewTimer` (stopped on return, so short runs don't pin timer resources until a 1h deadline) and a watcher goroutine that, on the deadline, calls the run's stop and closes the run's stdin — a supervisor cannot nudge a container it has just killed, and the nudge loop ends with the run. A nudge is a turn on the same run, so it buys no fresh time; the check is the clock, not a gap between lines. After the run returns, the verdict is the clock: if the deadline had passed, the task gets a timeout entry under the heading `orc.ai (timeout) - <run id>` (distinguishable from agent submissions and from the `orc.ai` "ended without submitting" entry), naming the timeout, the agent, the run, and the run's log path; and the history entry carries a new `Timeout` field plus the kill's exit code. Slot release and ticket handback run the existing finished-run path unchanged. `stopRun` is a package var next to `runContainer` so tests can replace it.

**`src/mailbox.go` / `src/tools.go`** — `appendResults` lifted from tools.go to mailbox.go: it is now the shared write side for the MCP submission path and the supervisor's own entries (nudge entry, timeout entry), so a live task file never has two writers.

**`src/task/task.go`** — `HistoryEntry.Timeout time.Duration` (zero = ended on its own), marshaled in the existing flow style, only when set.

**`src/cmd_watch.go`** — the watch's state line for such a run reads `run <id> timed out after 1h0m0s: exit 137 in <elapsed>` instead of `finished:`.

## Tests

- `agent_timeout_test.go` (new) — `fakeStallingProcess` stands in for a hung container: a process that traps SIGTERM and only dies on the stop's SIGKILL, with the stop installed before `runAgent` and the process handed over a channel (the stop runs on the run's own goroutine; `-race` caught the naïve shared-variable version).
  - `TestRunAgentStopsAContainerThatOutlivesItsTimeout`: container outlives a 2s deadline → stop is asked for, ticket back in `blocked/` with the `orc.ai (timeout)` entry naming the timeout and the log path (log exists there), no "without submitting" entry, history has the kill's code (137) and the deadline, and the run lasted no less than the deadline and no more than deadline-plus-stop.
  - `TestRunAgentNudgesDoNotBuyAFreshDeadline`: a fake pi that runs a turn, settles without submitting, takes one nudge, ends the turn, then stalls for good. The nudge is verified on the wire (second command, id `<run>-nudge-1` — the same run's, not a new one's), and the run ends at the one original deadline: elapsed in `[timeout, 2*timeout)`, ticket back with the timeout entry, history exit 137 + deadline.
- `config_test.go` — `TestAgentTimeout`: unset → 1h default, `1h30m`/`30m` kept, and `0s`/`0`/`-5m`/`soon` all refused at load with the value named.
- `cmd_watch_test.go` — `TestWatchSaysTimedOutRatherThanFinished`: a history entry with a timeout prints the timed-out state line naming the deadline and run id, exits non-zero, and is not reported as `finished:`.

## Verification

- `go build`, `go vet`, `gofmt -l` clean; `go test -race -count=1 ./...` all green (main 43s, docker, task); the two timing-sensitive tests also pass at `-count=5` with no flakes.

## Notes

- No docker daemon exists in this environment, so `docker.StopRun`'s daemon-side calls were not exercised against a real daemon; the stop contract (SIGTERM → grace → SIGKILL, kill's exit code) is tested through the fakes at the `runAgent` level, which is how this codebase's tests already drive runs.
- Behavior choices: the timeout entry is written only for runs that never submitted (a submitted run that lingered past its deadline is a success — no entry — but its history still records the deadline); the stop proceeds on `context.WithoutCancel` with a 2×grace bound, so a shutdown during a timeout still gets the stop finished; a run that submits exactly as the deadline lands is recorded with the deadline in history but no timeout entry.

---

# review - 5c49fb89cd0b

# Review: agents time out (run 9a9ce4f161f6)

**Verdict: Looks good.** The implementation is correct, well-tested, and consistent with the codebase style. All acceptance criteria are met.

---

## Acceptance Criteria Review

### 1. `agents.<name>.timeout` is a duration, defaulting to one hour; invalid/non-positive values refused at load

**Met.** `AgentSpec.Timeout *time.Duration` with `yaml:"timeout"`. `DefaultAgentTimeout = time.Hour`. `validateAgents()` rejects `<= 0` and unparseable values (yaml decoder error propagates). `RunTimeout()` returns the configured value or the default. Tests in `config_test.go` cover unset → 1h, `1h30m`/`30m` kept, and `0s`/`0`/`-5m`/`soon` all refused.

### 2. Clock starts when container starts, runs to end of whole run; nudges don't buy fresh time

**Met.** The timer is created right before `runContainer` is called. The nudge loop runs inside `runAgent` on the same context, so it shares the deadline. The timer is a wall-clock timer (`time.NewTimer`), not a gap-based check.

### 3. Output is not what keeps a run alive; clock, not gap between lines

**Met.** The timer fires on `timer.C`, not on any I/O activity. A silent container and a chatty one are treated identically.

### 4. Run exceeding timeout is stopped: SIGTERM first, then killed after grace; stdin closed

**Met.** `stopRun` calls `ContainerStop` with SIGTERM and grace, then `ContainerWait`. The stop goroutine calls `closeNow()` which closes stdin. The nudge loop checks `closeStdin` via `spec.StdinClosed`, so it ends when the run is killed. The stop uses `context.WithoutCancel(ctx)` with a 2×grace bound, so shutdown during a timeout still gets the stop finished.

### 5. Task gains a timeout entry: agent, run id, timeout exceeded, log path

**Met.** The entry is written under `# orc.ai (timeout) - <run id>` with the timeout duration, agent name, run id, and log path. It uses `appendResults` (shared with the MCP submission path), so it's frozen, appended, with the orchestrator's separator.

### 6. Entry distinguishable from agent submission

**Met.** The heading is `orc.ai (timeout)` vs `orc.ai` (nudge) vs the agent name (submission). The entry body starts with "Timed out after..." which is clearly different from agent prose.

### 7. History records the run with exit code and timeout

**Met.** `HistoryEntry.Timeout time.Duration` is set when timed out. The exit code is the kill's (137). The history entry is written via `recordHistory` in the same flow as any finished run.

### 8. `orc.ai watch` says it timed out

**Met.** `cmd_watch.go` `finish()` checks `e.Timeout > 0` and prints `timed out after <duration>: exit <code> in <elapsed>` instead of `finished:`.

### 9. Slot released, ticket back to blocked/

**Met.** The slot release (`submissions.release(run)`) runs in a `defer`. The ticket is frozen, history recorded, and unfrozen back to blocked — the same path as any finished run.

### 10. Tests: container outlives timeout; nudge doesn't buy fresh deadline

**Met.** Two tests in `agent_timeout_test.go`:
- `TestRunAgentStopsAContainerThatOutlivesItsTimeout`: fake stalling process, 2s deadline, asserts stop asked, ticket back in blocked with timeout entry naming timeout and log path, no "without submitting" entry, history exit 137 + deadline, elapsed in `[timeout, 2*timeout)`.
- `TestRunAgentNudgesDoNotBuyAFreshDeadline`: fake pi stalls after first turn, gets nudged, stalls again, asserts run ends at one original deadline (elapsed in `[timeout, 2*timeout)`), nudge verified on wire with correct run id, ticket back with timeout entry, history exit 137 + deadline.

Plus `TestWatchSaysTimedOutRatherThanFinished` in `cmd_watch_test.go` and `TestAgentTimeout` in `config_test.go`.

---

## Code Quality Review

### Build, vet, fmt: clean
All pass. `go build`, `go vet`, `gofmt -l` all clean.

### Tests: all green, no flakiness
`go test -race -count=1 ./...` passes. Timing-sensitive tests pass at `-count=5` with no flakes.

### Style consistency
The implementation follows the existing codebase patterns:
- Package-level vars (`stopRun`, `runContainer`) for testability
- `time.NewTimer` (not `time.After`) for resource efficiency
- `close(fired)` (not send) for one-shot signaling
- `context.WithoutCancel` for stop context
- Shared `appendResults` for the submission contract
- Flow-style YAML for history entries
- Comments explain the "why" not just the "what"

### Minor observations (not blocking)

1. **Timer start vs container start**: The timer starts a few microseconds before the container starts (it's created before `runContainer` is called). In practice this is negligible (nanoseconds vs seconds), and the tests pass. If strictness matters, the timer could be started right after `runContainer` returns, but then the stop goroutine would need to handle the case where the container already exited.

2. **`appendResults` moved from `tools.go` to `mailbox.go`**: Correct — `mailbox.go` is the shared write side. The imports (`io`, `strings`) are present. No issues.

3. **`stopRun` package var**: The test replaces `stopRun` with a fake that installs its own stop logic. The fake's stop runs on the test's goroutine, and the process is handed over a channel. The `-race` detector caught the naïve shared-variable version (noted in the coder's notes), and the current implementation uses a channel, which is correct.

4. **Grace period in tests**: The fake stop uses 500ms grace instead of the real 10s (`StopGrace`). This is fine for testing — it makes the tests faster. The test asserts `elapsed < 2*timeout`, which accounts for the stop overhead.

---

## Summary

The implementation is complete, correct, and well-tested. All acceptance criteria are met. The code follows the existing patterns and style. No issues found that would block taking this as-is.

---

# commit - a8f2817e4a2d

Committed the task's work and brought the branch up to date with main. Nothing was lost and nothing was rewritten.

## What I did

1. **Stash**: `git stash push -u -m "task work"` captured the uncommitted work (9 modified files + untracked `src/agent_timeout_test.go`).
2. **Merge main**: `git merge main` fast-forwarded `agents-time-out-5f0b6efd` from `75d9802` to `097f4d4` (the branch had no commits of its own, the usual case). main's contribution was only the complete subcommand: `src/cmd_complete.go`, `src/cmd_complete_test.go`, and a small change to `src/main.go`.
3. **Stash pop**: clean, **no conflicts** — main touched none of the files this task changed. Nothing was dropped, nothing required a decision.

## Verification (from src/)

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — no files
- `go test -count=1 ./...` — all green: main package 46.7s, docker, task

(The first build downloaded modules into the cache; go.mod/go.sum already covered every import, so nothing was resolved or rewritten.)

## Commit

One commit on the branch, `3d44ba5` on `agents-time-out-5f0b6efd`, parent `097f4d4` (main's tip):

> **Stop agent runs that outlive their timeout**
> 10 files changed, 633 insertions(+), 37 deletions(-)

The message describes the timeout config, the whole-run deadline (nudges buy no fresh time, output doesn't keep a run alive), the SIGTERM→grace→kill stop with stdin closed, the `orc.ai (timeout) - <run id>` task entry written via the `appendResults` helper lifted to `mailbox.go`, history with the kill's exit code, the watch's timed-out state line, slot/ticket handback, and the tests. It also notes the fast-forward had no conflicts.

`git status` is clean; the branch now sits one commit ahead of main. Nothing was pushed. Working tree is left committed, ready for review or merge.
