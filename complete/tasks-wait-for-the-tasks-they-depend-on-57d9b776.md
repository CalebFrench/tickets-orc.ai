---
id: tasks-wait-for-the-tasks-they-depend-on-57d9b776
agent: commit
priority: 4
history:
  - {run: 9a6f823444ae, agent: coder, start: "2026-11-14T03:48:12.318974423Z", end: "2026-11-14T05:00:35.764275475Z",
    exit: 0}
  - {run: 0e4905c309c6, agent: review, start: "2026-11-14T06:15:38.339381018Z", end: "2026-11-14T06:26:14.554221361Z",
    exit: 0}
  - {run: 236bc00b7ce0, agent: coder, start: "2026-11-14T06:30:15.341762355Z", end: "2026-11-14T06:54:39.888557388Z",
    exit: 0}
  - {run: a9ecaa328ad5, agent: review, start: "2026-11-14T06:58:19.343068641Z", end: "2026-11-14T07:13:36.609580691Z",
    exit: 0}
  - {run: 713f78b47fee, agent: commit, start: "2026-11-14T07:15:41.344834502Z", end: "2026-11-14T07:23:58.93154963Z",
    exit: 0}
---
# tasks wait for the tasks they depend on

## Description

Nothing stops two tickets that touch the same code from running at once, and now that two runs
can be in flight they will. The only ordering there is comes from what a person happens to write
first, and every ticket assumes the ones it builds on are already done.

Let a task name what it depends on, and have the mailbox hold it until those are finished.

## Acceptance criteria

- A task carries `depends-on:` in its frontmatter, a list of references, and each one is resolved by
  the same resolver every command uses: a full id, or a pattern with `*`, so
  `depends-on: [*d2e11bf5*, complete-a-task*]` is legal and means what it looks like.
- A reference that resolves to nothing is ignored: it names work that does not exist yet, so it holds
  nothing and nothing is refused or logged for it. A ticket may therefore carry a dependency on a
  task somebody has not written yet without being stuck by its absence.
- A reference that matches several tasks depends on all of them: a pattern is a way of saying
  "everything this touches", so the waiting task starts only when every match is in `complete/`.
- A task whose dependencies are not finished is not claimed: it stays in `active/` as a bare
  `<id>.md`, the shape a slot-queued task already has, holds no slot, blocks nothing, and the log
  says once which dependency it is waiting on rather than once per scan.
- When the last dependency finishes, the waiting task becomes claimable without anyone touching it,
  and the usual order applies from there - priority, then oldest, then name.
- Finished means one thing, written once in the code: the ticket is in `complete/`. A ticket that ran
  and went back to `blocked/` is not finished, because its work is not in `main` yet; a ticket in
  `active/` is not finished either. That is the same end the workflow's last stage produces, so the
  two agree about what done looks like.
- A task that depends on itself is refused, as is a cycle - A waits on B, B waits on C, C waits on A
  - which names the whole loop rather than leaving tickets that look queued and never move. The walk
  is transitive, over the expanded graph, with a visited set: no depth limit, because a limit would
  turn a legitimate chain of six into a false cycle and stop it, and the graph is bounded by the
  number of task files anyway.
- Nothing about this changes a run: no ticket is frozen, no history entry is written for a task that
  is merely waiting, and a wait costs no container.
- A test covers: met dependencies, unmet ones, a reference matching nothing (ignored), a pattern
  matching several tasks (waits for all of them), a self-dependency, a cycle, and a task that becomes
  claimable the moment its last dependency lands in `complete/`.

## Plan

`depends-on` is a `[]string` in `task.Frontmatter`, beside `agent` and `priority`, so it round-trips
through `task.Parse` and the encoder and is visible in the file a person edits. `task new` needs no
flag for it: a dependency is written by hand, like the rest of the header.

The check belongs where a task is claimed, before the run gets a slot - `serveMailbox`'s claim path,
next to where an unnamed agent is already refused - and each reference goes through
`task.Resolve(directories, ref, exts)` in `src/task/naming.go`, across `active/`, `blocked/` and
`complete/`. That is the list-shaped resolver, not `resolveOne`: a dependency means every match, and
`resolveOne` refuses a reference that names more than one task, which here is the common case.

The references are expanded to a set of ids first: no matches contributes nothing, one match
contributes itself, several contribute all of them, and the wait is over when every id in that set is
in `complete/`. Each scan resolves them again, which is only a read of directory entries, and the log
line is emitted when the answer changes rather than on every tick.

## Notes

This is what makes parallel runs useful rather than merely possible: two tickets that must happen in
order can both be queued, and the second will start when the first is done, with no one watching.

It stands on work that is in: `task-refs-resolve-the-same-way-in-every-command-412f44aa` for the
resolver (`44ae318`) and `queued-tasks-should-not-look-like-running-ones-f22dc0f2` for what a waiting
task looks like, and `complete-a-task-with-git-alone-7b406992` for a ticket ever reaching `complete/`
(`097f4d4`). The three are cheap in that order: a name you can type, a queue that holds its shape,
and a queue that holds its order.

`workflows-choose-the-next-stage-575d11c3` is a user of this rather than a prerequisite: its last
stage runs the completion, so it depends on that work, not on this.

---

# coder - 9a6f823444ae

Implemented `depends-on` for mailbox tasks: a task names what it depends on in its frontmatter, and the mailbox holds it in `active/` bare until every task those references resolve to is in `complete/`.

## Changes (all in /work, which is writable here, so they are in the tree)

**`src/task/task.go`** — `Header` gains `DependsOn []string` with yaml tag `depends-on,omitempty`, beside `agent` and `priority`. It round-trips through `task.Parse`/`Encode` (encoded as a `depends-on:` block list; pattern refs are auto-quoted, plain ids are not), and is omitted when empty, like `history`. `task new` is untouched: a dependency is written by hand.

**`src/mailbox.go`** — the gate, in the claim path before a run gets a slot, right next to where an unnamed agent is refused:
- `dependencyGate(cfg, path)` is called from `nextTick` (which now also takes the `waitLog` created once in `serveMailbox`) after the agent check, before the slot check. It answers the unmet dependency ids, or an error when the ticket can never run.
- `dependencyMatches` resolves each reference with `task.Resolve` (the list-shaped resolver, not `resolveOne`) across `mailboxDirs` = `active`, `blocked`, `complete`. No matches → contributes nothing (no refusal, no log — a ticket may name work not yet written). Several matches → all of them (a pattern waits for everything it touches).
- `finished(m, complete)` is the one place "done" is written: the match's dir is `complete/`. `blocked/` (work not in main) and `active/` (queued or running) are not finished.
- `unmetIDs` = matched ids not finished, sorted for the log.
- `dependencyLoop` + `depGraph`: transitive DFS over the expanded graph (edges = each reached ticket's own `depends-on`, read from its file; a gone/unparseable ticket has no edges), with a visited set and no depth limit. A back edge anywhere reachable from the task — self-dependency (loop of one) or a cycle the task sits in or waits on — is refused: `loopError` names the whole loop (`task X depends on itself` / `dependency cycle: a -> b -> c -> a`), the ticket is moved to `blocked/` under its bare name with a log line, like an unnamed agent.
- A waiting task is just skipped: it stays a bare `<id>.md`, holds no slot, blocks nothing (another task for the same agent claims while it waits), costs no container, is never frozen, and gets no history entry.
- `waitLog` (per server, written only by the poll goroutine) remembers per task the unmet set it last logged, so the line `mailbox: <id>.md is waiting on <dep>, <dep>` appears when the set changes, not on every tick.

## Tests

`src/task/task_test.go`: encode round-trip with a pattern and a plain ref, parse of a hand-written list, omission when empty.

`src/mailbox_test.go` (all acceptance criteria, both as unit tests off the filesystem and driving `serveMailbox`):
- met dependencies → claimed on its merits; unmet → held bare with the slot free
- reference matching nothing → ignored, task is claimed
- pattern matching several → waits for every match, one landing at a time (unit + poll-driven)
- self-dependency → refused to `blocked/`, nothing in `active/`, no history (unit + poll-driven)
- cycle A→B→C→A → all three refused, loop named whole; a waiter on the loop is held by it too; a chain of six is not a false cycle
- the full path: held on two deps, a side task for the same agent runs while it waits (no slot held), first dep lands in `complete/` → still held and exactly one new log line, last dep lands → claimed without anyone touching it; the wait wrote no history and the log line count is asserted (once per change of the set, via captured `log` output)

`go build`, `go vet`, `gofmt`, `go test ./... -count=1` and `-race` on the two touched packages all pass.

## Notes for the next run

- Ordering interplay: while *every* agent is at its max, `serveMailbox` does not even list the directory (pre-existing), so a waiter's set is re-resolved and its log line emitted only on ticks where some slot is free. State changes while all slots are held surface on the next tick after one frees.
- The gate re-reads the task file (after `taskAgent`'s own read) each tick, and the cycle walk reads every reachable ticket: reads only, no writes.
- `workflows-choose-the-next-stage-575d11c3` can build on this as a user: its last stage runs the completion, and a workflow ticket whose final stage needs this work is the "ticket depending on a task that will finish in `complete/`" this exists for.

---

# review - 0e4905c309c6

## Review: tasks wait for the tasks they depend on

**Verdict: Does not look good as-is.** There is one race condition in the test code that must be fixed before this can be taken.

---

### 1. Acceptance Criteria — All Met

| Criterion | Status | Evidence |
|---|---|---|
| `depends-on:` in frontmatter as `[]string` | ✅ | `Header.DependsOn []string` with `yaml:"depends-on,omitempty"` in `src/task/task.go` |
| Reference resolving to nothing is ignored | ✅ | `dependencyMatches` skips `task.Resolve` errors; no matches contributes nothing to the done map |
| Reference matching several tasks depends on all | ✅ | `dependencyMatches` adds every match to the `done` map |
| Unmet dependencies → task not claimed | ✅ | `dependencyGate` returns unmet IDs; `nextTick` skips with `continue` |
| Task becomes claimable when last dep finishes | ✅ | Poll re-resolves on each tick; `waitLog` emits a new line when the set changes |
| Finished = in `complete/` (one place) | ✅ | `finished(m, complete)` checks `filepath.Clean(m.Dir) == filepath.Clean(complete)` |
| Self-dependency and cycle refused | ✅ | `dependencyLoop` detects both; `loopError` formats `task X depends on itself` / `dependency cycle: a -> b -> c -> a` |
| No run changes (no slot, no container, no history) | ✅ | Waiting tasks stay bare `<id>.md`; `waitLog.note` only logs; no history written |
| Tests cover all criteria | ✅ | 10 dedicated tests covering met deps, unmet deps, no-match, pattern, self-dep, cycle, chain-of-six, and the full poll-driven path |

---

### 2. Correctness

**Build, vet, format:** All clean. `go build ./...`, `go vet ./...`, `gofmt -d` all pass.

**Tests:** All pass without `-race`. With `-race`, `TestDependsOnHeldUntilEveryDependencyIsComplete` intermittently fails with a data race.

**Race condition (test bug, not production code):**

The race is in `TestDependsOnHeldUntilEveryDependencyIsComplete` at `mailbox_test.go:1414` / `waitingLines()` at line 1447. The test captures `log.SetOutput(&logBuf)` and then reads `logBuf.String()` while the `serveMailbox` goroutine writes to it via `log.Printf()` in `runAgent()` and `claimAndStart()`.

```
WARNING: DATA RACE
Write at 0x... by goroutine 50:
  bytes.(*Buffer).grow() → log.Printf() → runAgent()
Previous read at 0x... by goroutine 9:
  bytes.(*Buffer).String() → waitingLines() → TestDependsOnHeldUntilEveryDependencyIsComplete()
```

**Fix:** Replace the bare `bytes.Buffer` with a mutex-protected wrapper. The test needs:

```go
type syncBuffer struct {
    mu  sync.Mutex
    buf bytes.Buffer
}

func (sb *syncBuffer) Write(p []byte) (int, error) {
    sb.mu.Lock()
    defer sb.mu.Unlock()
    return sb.buf.Write(p)
}

func (sb *syncBuffer) String() string {
    sb.mu.Lock()
    defer sb.mu.Unlock()
    return sb.buf.String()
}
```

Then in the test:
```go
sb := &syncBuffer{}
log.SetOutput(sb)
// ...
if n := waitingLines(sb, waiter); n != 1 {
```

And `waitingLines` takes `*syncBuffer` instead of `*bytes.Buffer`, calling `sb.String()` internally.

This is the only race. The production code (`waitLog`) is single-goroutine (only the poll goroutine writes), so it has no synchronization issue.

---

### 3. Code Style

The code matches the project's style well:

- **Comments:** Extensive block comments on every function, matching the existing pattern (e.g., `eligibleTasks`, `claimAndStart`, `freeze`).
- **Naming:** Consistent with the codebase (`dependencyGate`, `dependencyMatches`, `depGraph`, `waitLog`).
- **Error handling:** Consistent — errors from `task.Resolve` are silently skipped (matching the "nothing is refused" requirement), file read errors in `depGraph.out` are silently skipped (matching "a gone/unparseable ticket has no edges").
- **No unnecessary changes:** Only the 4 files mentioned in the submission were touched. No lockfile changes, no dependency updates.

---

### Summary

The implementation is correct and complete. The only blocker is the race condition in `TestDependsOnHeldUntilEveryDependencyIsComplete`, which is a test bug (concurrent read/write of a `bytes.Buffer` via the shared default logger output). Fixing it requires a mutex-protected buffer wrapper. Once that is done, the code is ready to take.

---

# coder - 236bc00b7ce0

# Fixed the test data race; the feature itself is untouched and passes

The review's one blocker — the data race in `TestDependsOnHeldUntilEveryDependencyIsComplete` — is confirmed, fixed, and verified. No production code changed: the race was in the test's log capture, exactly as the review diagnosed.

## What was done

**Reproduced first:** ran `go test -race -count=1 -run TestDependsOnHeldUntilEveryDependencyIsComplete .` in a loop — it hit `WARNING: DATA RACE` on the 2nd of 8 runs, matching the review's report (write by the `serveMailbox` goroutine through the shared default logger into the buffer the test reads via `buf.String()`).

**The fix (`src/mailbox_test.go` only):** the `main` package already had a mutex-protected buffer for precisely this shape of test — `safeBuffer` in `src/cmd_watch_test.go` (written for the watch test, where a goroutine writes to the captured output while the test reads). Instead of adding a second copy of the type, the test now reuses it:

- `var logBuf bytes.Buffer` → `var logBuf safeBuffer` in `TestDependsOnHeldUntilEveryDependencyIsComplete`
- `waitingLines(buf *bytes.Buffer, id string)` → `waitingLines(buf *safeBuffer, id string)`
- dropped the `bytes` import, which became unused

`log.SetOutput(&logBuf)` and the cleanup are unchanged; `safeBuffer` implements `Write` under a mutex, so the logger's writes and the test's `String()` reads no longer race.

## Verification

- `gofmt -l .`, `go build ./...`, `go vet ./...`: all clean.
- The fixed test under `-race`: **15/15 clean** (pre-fix it raced within 2 runs).
- Full suite: `go test ./... -count=1` and `go test ./... -count=1 -race`, the latter run **twice** — all pass (`github.com/CalebFrench`, `.../docker`, `.../task`), so no other races lurk in the mailbox or task packages either.

## State of the tree

`/work` is writable, so the fix is in the tree at `src/mailbox_test.go`. Nothing has been committed: `git status` shows all four feature files from the earlier run (`src/mailbox.go`, `src/mailbox_test.go`, `src/task/task.go`, `src/task/task_test.go`) as modified against HEAD, and they remain so — the feature from the previous run plus this one-line-class of test fix is the working tree.

## What the next agent needs to know

- The acceptance criteria were already met by the previous run (the review verified each against the code and tests); the only defect was this test race, now gone. As far as this run can see, the task is ready to take.
- No behavioral changes were needed or made: `waitLog` in `src/mailbox.go` is still written only by the poll goroutine and stays unsynchronized by design.
- If the tree gets committed, all four files go in together; the `safeBuffer` reuse means the two log-capturing tests (`cmd_watch_test.go`, `mailbox_test.go`) share one helper, so keep them in the same package if either moves.

---

# review - a9ecaa328ad5

## Verdict: Looks good. Ready to take.

The second coder's fix addresses the single blocker from the first review — the data race in `TestDependsOnHeldUntilEveryDependencyIsComplete` — and the entire feature is correct, complete, and clean.

---

### 1. Acceptance Criteria — All Met

| Criterion | Status | Evidence |
|---|---|---|
| `depends-on:` in frontmatter as `[]string` | ✅ | `Header.DependsOn []string` with `yaml:"depends-on,omitempty"` in `src/task/task.go` |
| Reference resolving to nothing is ignored | ✅ | `dependencyMatches` skips `task.Resolve` errors; no matches contributes nothing |
| Reference matching several tasks depends on all | ✅ | `dependencyMatches` adds every match to the `done` map |
| Unmet dependencies → task not claimed | ✅ | `dependencyGate` returns unmet IDs; `nextTick` skips with `continue` |
| Task becomes claimable when last dep finishes | ✅ | Poll re-resolves on each tick; `waitLog` emits a new line when the set changes |
| Finished = in `complete/` (one place) | ✅ | `finished(m, complete)` checks `filepath.Clean(m.Dir) == filepath.Clean(complete)` |
| Self-dependency and cycle refused | ✅ | `dependencyLoop` detects both; `loopError` formats `task X depends on itself` / `dependency cycle: a -> b -> c -> a` |
| No run changes (no slot, no container, no history) | ✅ | Waiting tasks stay bare `<id>.md`; `waitLog.note` only logs; no history written |
| Tests cover all criteria | ✅ | 10 dedicated tests covering met deps, unmet deps, no-match, pattern, self-dep, cycle, chain-of-six, and the full poll-driven path |

---

### 2. Correctness

**Build, vet, format:** All clean. `go build ./...`, `go vet ./...`, `gofmt -l` all pass.

**Tests:** All pass. `go test ./... -count=1` and `go test ./... -count=1 -race` both pass. The race test `TestDependsOnHeldUntilEveryDependencyIsComplete` was run 5 times under `-race` — all clean (pre-fix it raced within 2 runs).

**The fix (from the previous review, applied by this coder):** `var logBuf bytes.Buffer` → `var logBuf safeBuffer` in `TestDependsOnHeldUntilEveryDependencyIsComplete`, and `waitingLines` takes `*safeBuffer` instead of `*bytes.Buffer`. The `safeBuffer` type is already defined in `cmd_watch_test.go` (same package) and is reused here — no duplication. The race was in the test's log capture (concurrent read/write of a `bytes.Buffer` via the shared default logger output), not in production code. The production `waitLog` is single-goroutine (only the poll goroutine writes) and stays unsynchronized by design.

**No other races:** Full suite under `-race` passes cleanly.

---

### 3. Code Style

- **Comments:** Extensive block comments on every new function (`dependencyGate`, `dependencyMatches`, `dependencyLoop`, `loopError`, `depGraph`, `waitLog`, `mailboxDirs`, `finished`, `unmetIDs`), matching the existing pattern of the codebase.
- **Naming:** Consistent with the codebase (`dependencyGate`, `dependencyMatches`, `depGraph`, `waitLog`, `unmetIDs`, `loopError`).
- **Error handling:** Consistent — errors from `task.Resolve` are silently skipped (matching the "nothing is refused" requirement), file read errors in `depGraph.out` are silently skipped (matching "a gone/unparseable ticket has no edges").
- **No unnecessary changes:** Only the 4 files mentioned in the submission were touched. No lockfile changes, no dependency updates.
- **`depGraph.out`** lazily resolves edges on demand with memoization, which is efficient for the transitive walk.
- **`dependencyLoop`** uses a proper DFS with `open`/`closed`/`unseen` states and a stack, with no depth limit (bounded by the number of task files), exactly as the ticket specified.

---

### State of the tree

The tree at `/work` is unchanged from what the coder left. The 4 modified files are:
- `src/mailbox.go` — dependency gate, loop detection, wait log
- `src/mailbox_test.go` — 10 new tests + `safeBuffer` reuse
- `src/task/task.go` — `DependsOn []string` in `Header`
- `src/task/task_test.go` — 3 new tests for depends-on encode/parse/omit

No files were created or modified by this review. The tree is byte-for-byte what was handed to me.

---

# commit - 713f78b47fee

# Commit and rebase: done

Committed the task's work as one commit on `tasks-wait-for-the-tasks-they-depend-on-57d9b776` and rebased the branch onto main. No conflicts, nothing dropped, working tree clean, no rebase left in progress.

## What was committed

`git status --porcelain` showed exactly the four files the task's work touched and nothing else — no untracked, scratch, or `.devenv/` files, so no filtering was needed:

- `src/mailbox.go` — the dependency gate in the claim path, loop detection, wait log
- `src/mailbox_test.go` — the ten new tests plus the `safeBuffer` reuse from the race fix
- `src/task/task.go` — `DependsOn []string` in `Header`
- `src/task/task_test.go` — encode/parse/omit tests for `depends-on`

Committed once, with a message describing the feature (frontmatter `depends-on`, claim-path gate, `complete/` as the one definition of finished, wait log that fires once per change of the unmet set, self-dependency/cycle refusal with the loop named whole, full test coverage).

The branch was based on `44ae318` (the resolver-task merge) and main had moved on to `c4d9bcb` (the cancel-task merge), so the rebase was doing real work. It replayed the single commit cleanly: **no conflicts at all** — the cancel task touched different code from this task's claim-path gate and `task.Header`.

## Checks, before and after

| check | before rebase (commit cb00032, on 44ae318) | after rebase (commit 8651de3, on c4d9bcb) |
|---|---|---|
| `go build ./...` | pass | pass |
| `go vet ./...` | pass | pass |
| `gofmt -l .` | clean | clean |
| `go test ./...` | pass (all three packages) | pass (all three packages) |

Passed before, passes after: the rebase brought no breakage and none was needed. No fix commit was required.

## Final position

```
8651de3 Mailbox holds a task until the tasks it depend on are complete
c4d9bcb Merge branch 'cancel-a-running-task-8b7b71c4'   <- main
c4c9b3b task cancel: stop the run for a task from the command line
```

`main` (`c4d9bcb`) is an ancestor of `HEAD` (`8651de3`), exactly one commit on top of main's tip, working tree empty, branch still `tasks-wait-for-the-tasks-they-depend-on-57d9b776`. Nothing was pushed.

The branch is ready for whatever takes it from the commit agent — the feature passed two reviews, the test race from the first review was fixed and verified by the second coder, and this run has now made it part of the branch's history on top of current main.
