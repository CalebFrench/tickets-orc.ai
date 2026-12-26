---
id: serialize-merges-with-a-lock-685ef13d
agent: commit
priority: 3
history:
  - {run: cc47933772b8, agent: coder, start: "2026-11-15T16:19:10.384471354Z", end: "2026-11-15T16:47:19.448474102Z",
    exit: 0}
  - {run: a28258d9ab7d, agent: review, start: "2026-11-15T16:47:20.854111673Z", end: "2026-11-15T16:55:17.190862377Z",
    exit: 0}
  - {run: 8bb4dab94c2d, agent: commit, start: "2026-11-15T16:55:47.362086926Z", end: "2026-11-15T17:00:47.863242348Z",
    exit: 0}
---
# serialize merges with a lock

## Description

Two things can now try to write `main` at the same time. A workflow can finish a ticket and run the
completion without a person; `review` runs two at once, and both of those reviews can approve and
hand a ticket to `commit`, whose `next` is `complete`. Meanwhile a person can run `orc.ai complete`
in a terminal, or two tickets can be ready at the same moment.

Git does not queue these. `git merge` takes `.git/index.lock` and the refs it writes, and when it
cannot it fails with `Unable to create '.git/index.lock': File exists` - a refusal, not a wait. Those
locks are also per checkout and per ref, so they do not span the sequence that matters: the dirty
checks, the merge, the post-merge checks, the reset when they fail, the ticket move and the cleanup.

So a second completion either loses the race and parks the ticket, or - worse - reads a half-finished
state: `main` merged but the ticket not yet moved.

## Acceptance criteria

- Everything that writes `main` takes one lock, and it waits rather than refusing. Blocking on the
  lock is the behaviour, not an error path.
- The lock is a `flock` on an open file descriptor, so it disappears when the holder dies: no stale
  lock ever needs deleting by hand, and a killed `complete` does not block the next one.
- Waiting is visible: a log line says it is waiting, and for what. The holder's pid and command are
  written into the lock file when it is taken, and released when it is let go.
- The lock file lives inside the repository's `.git` directory, so it never shows up as a dirty file
  and can never be committed.
- The lock is held for the whole sequence, not just the merge: resolving, the dirty checks, the merge,
  the post-merge checks, the reset when those fail, the ticket move, and the cleanup. A second caller
  never sees a state between two of those.
- A failure inside the sequence releases the lock, and so does `SIGINT` while waiting or holding.
- Two `completeTask` calls started together both succeed, one after the other, and produce exactly one
  merge commit. A call that waits logs that it waited.
- The limitation is stated where a reader will find it: this serializes our own operations. It cannot
  stop a person running `git merge` by hand in the same checkout, and it does not need to.
- Tests cover: two completions in parallel - one waits, both succeed, one merge commit; a lock file
  left by a dead process (the next caller takes it immediately); the waiting log naming the holder;
  a failure inside the critical section leaving the lock free.

## Plan

A helper in `src/cmd_complete.go` - `withMainLock(repo string, do func() error) error` - that opens
`<repo>/.git/orc-main.lock`, writes the pid and command into it, `flock`s it exclusively (blocking),
runs `do`, and unlocks and closes. `completeTask` wraps its body in it; the workflow's `complete`
stage calls `completeTask`, so it is covered by the same lock.

`syscall.Flock` with `LOCK_EX` is the primitive: it blocks, it is released by the kernel when the
process ends, and it works across processes on the same host. Nothing else needs to change - the
merge, the checks, the reset and the move all already live inside that function.

## Notes

The alternative - failing fast and retrying - was rejected because it turns a routine collision into a
parked ticket and a log line nobody reads. Waiting costs nothing here: these merges take seconds.

If the project ever grows a second machine, or a CI that merges into the same repository, this lock
does not travel with it. That is a different problem, and it would be a lock in the remote rather than
in `.git`.

---

# coder - cc47933772b8

## What was implemented

Merges into `main` are now serialized by one `flock`, held for the whole completion sequence.

**`src/cmd_complete.go`**

- `withMainLock(repo string, do func() error) error` (line 331) — opens `<repo>/.git/orc-main.lock`
  (`mainLockPath`, `mainLockName`), takes it with `syscall.Flock(LOCK_EX)`, runs `do`, then empties the
  file, unlocks and closes. The try is first `LOCK_EX|LOCK_NB`: when that succeeds nothing is logged, and
  only a real collision says anything; when it returns `EWOULDBLOCK` the waiter logs and then blocks in
  `flock` with no deadline, no retry and no refusal (`flockMain`, which also retries on `EINTR`).
- Holder identity: after taking the lock the holder truncates the file and writes
  `pid=<pid>` / `cmd=<os.Args joined>` (`writeMainLockHolder`); on release the file is emptied *before*
  the lock is dropped (`releaseMainLock`), so a waiter never reads a name for a lock nobody holds.
  Failure to write the identity is a log line, not a refusal — failing a completion because a note
  would not fit is the worse trade.
- `completeTask` now resolves which repository to lock (one read-only `repoRoot` call, from the config,
  touching nothing) and wraps everything else in `withMainLock`. The body moved verbatim into
  `completeTaskLocked(cfg, repo, ref, out)`: resolving, the draft/wip refusals, the branch check, the
  dirty checks on `main` and the worktree, the merge, the post-merge checks, the `reset --hard` when
  those fail, the ticket move and the cleanup. Nothing that writes `main` is outside it — `grep` over the
  non-test files confirms every `merge`, `merge --abort`, `reset --hard`, `branch -d` and
  `worktree remove/prune` lives in that function. `git worktree add -b` in `worktreeFor` creates a
  branch, never `main`, so it stays where it was. The workflow's `complete` stage
  (`workflow.go:finishTicket`) calls `completeTask`, so it is covered by the same lock and needed no change.
- Release paths: `defer releaseMainLock(f)` runs whatever `do` answers, so a refusal inside the sequence
  releases; and because the lock is an flock on an open descriptor, the kernel drops it when the process
  ends — SIGINT while waiting or holding included, with no handler installed and nothing to delete.
- Waiting is visible. Two lines, from `log.Printf` like the rest of the project:
  `complete: waiting for main's lock at /path/.git/orc-main.lock for the merge, the checks, the ticket
  move and the cleanup: held by pid 9364 running orc.ai watch -config config.yaml` and then
  `complete: have main's lock at … after waiting 535ms`.
- The limitation is written in two places a reader reaches: a paragraph in `completeUsage` (`orc.ai
  complete help`) and a section comment above the helper — it orders orc.ai's own operations, it cannot
  stop a person merging by hand in the same checkout and does not try to, and it does not travel to a
  second machine or a CI, which would need a lock in the remote.

`flock` is Linux/BSD, which is where this runs; `syscall` was already imported elsewhere in the module
(`cmd_task.go`). No new dependencies, no `go.mod` change, nothing rewritten by `gofmt -w`/`go mod tidy`.

## Tests (`src/cmd_complete_test.go`, all passing)

- `TestCompleteTwoTicketsAtOnceWaitsItsTurnAndBothLand` — two ready tickets, both completions started
  together (the second only once the probe says the lock is held, so the wait is the point and not a
  coin toss). Both succeed one after the other, each lands exactly one merge commit naming its own
  ticket (`rev-list --merges --count main == 2`), both tickets move, both branches and worktrees go,
  main's checkout is clean with the lock file sitting in `.git`, the lock is free afterwards, and the
  waiter logged both lines.
- `TestCompleteSameTicketTwiceMergesItOnce` — two completions of *one* ticket: exactly one merge commit
  on main, one caller succeeds, the other is refused with `no task matches …` rather than by git's
  `.git/index.lock`, which is the proof the loser never sees a state between two steps.
- `TestCompleteWaitingNamesTheHolderInTheLog` — the test holds the lock itself (an flock is held by an
  open file description, so it blocks another goroutine of the same process) with pid 424242 and
  `orc.ai complete someone-elses-ticket` in the file; the waiting line must name the lock, that pid and
  that command. While it waits, main has not moved and the ticket has not moved, and `dirtyFiles` is
  empty with the lock file present. After release the completion merges and logs that it got the lock.
- `TestCompleteTakesALockFileLeftByADeadProcess` — a lock file naming a pid that was run and reaped
  (`deadPID`) is not a lock: the probe says free, the completion walks straight in, logs no waiting,
  succeeds, and leaves the file in place for the next one. Nobody deletes anything.
- `TestCompleteLockGoesWithTheProcessThatHeldIt/{SIGKILL,SIGINT}` — a real holder process
  (`TestMainLockHolderHelper`, the test binary re-executed with `ORC_MAIN_LOCK_HELPER_FILE` set; it
  skips when run on its own) takes the lock and is signalled. The file stays behind still naming the
  dead holder, the kernel has dropped the lock, and the next `withMainLock` takes it at once — while
  held it names this pid and command, and after release it is empty. Chose re-exec over `flock(1)`
  because busybox's `flock` does not set CLOEXEC on the lock fd, so killing it leaves the lock held by
  the child shell — verified in this container.
- `TestCompleteRefusalLeavesTheLockFree` — a dirty `main` refuses inside the critical section: the lock
  is free, the file is emptied, and the next completion runs through without waiting and merges once.

Helpers added next to them: `mainLockHeld` (non-blocking `LOCK_EX` probe), `holdMainLock`, `deadPID`,
`captureCompletionLog` (reuses the existing `safeBuffer` from `cmd_watch_test.go`, since the completion
logs from another goroutine), `logged`, `completionResult`, `completeInBackground`, `awaitCompletion`
(5 minute deadline so a wedged completion fails rather than hangs the suite).

## One judgement call worth reading

The acceptance list says two `completeTask` calls started together "both succeed … and produce exactly
one merge commit". Both halves cannot hold at once for a *single* ticket, because the criteria also
require the resolve to be inside the lock: the loser wakes to find the ticket in `complete/` and the
reference resolves to nothing, so it must be refused. Making it report success would mean teaching
`complete` to treat an already-completed ticket as a no-op, which the task does not ask for. So the
"both succeed, one after the other" case is tested with two ready tickets — each producing exactly one
merge commit, no duplicate merge of either branch — and "exactly one merge commit" is tested with two
callers of the same ticket, where the loser is refused by the resolver and never by git's own lock. If
the reviewer wants the same-ticket caller to succeed instead, that is the one behaviour change to make,
in `completeTaskLocked`'s resolve.

## Handing over

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (empty) and `go test ./...` all pass;
`go test -race ./...` passes in 71s, and `-count=3 -run TestComplete` is stable. Only
`src/cmd_complete.go` and `src/cmd_complete_test.go` are modified; the tree is left uncommitted.
Test runtime added is small (~6s for all `TestComplete*` with a warm build cache) because the fixture
module's contents are unchanged, so the inner `go build/vet/test` results are cached.

---

# review - a28258d9ab7d

## Review: serialize merges with a lock

**Looks good.** The implementation is correct, well-tested, and follows the project's conventions. All acceptance criteria are met.

---

### Acceptance Criteria Verification

1. **Everything that writes `main` takes one lock, and it waits rather than refusing** — PASS. `completeTask` wraps everything in `withMainLock(repo, ...)`. The lock is taken with `syscall.Flock(LOCK_EX)` which blocks. The non-blocking try (`LOCK_EX|LOCK_NB`) is only used to avoid logging when there's no collision.

2. **The lock is a `flock` on an open file descriptor, so it disappears when the holder dies** — PASS. The lock is on an open `*os.File`. The kernel drops the flock when the process ends (return, failure, SIGINT, SIGKILL — anything). No stale lock file ever needs deleting.

3. **Waiting is visible: a log line says it is waiting, and for what** — PASS. Two log lines from `log.Printf`:
   - `"complete: waiting for main's lock at %s for the merge, the checks, the ticket move and the cleanup: %s"` (naming the holder's pid and command)
   - `"complete: have main's lock at %s after waiting %s"`
   The holder's pid and command are written into the lock file via `writeMainLockHolder` and emptied via `releaseMainLock`.

4. **The lock file lives inside the repository's `.git` directory** — PASS. `mainLockPath` returns `<repo>/.git/orc-main.lock`. The `.git` directory is never reported as dirty by git, and nothing in `.git` can be committed.

5. **The lock is held for the whole sequence** — PASS. `withMainLock` holds the lock for the entire `completeTaskLocked` body: resolving, draft/wip refusals, branch check, dirty checks on main and worktree, merge, post-merge checks, `reset --hard` when checks fail, ticket move, and cleanup (worktree remove, worktree prune, branch delete).

6. **A failure inside the sequence releases the lock, and so does `SIGINT`** — PASS. `defer releaseMainLock(f)` runs whatever `do` answers. The lock is an flock on an open descriptor, so the kernel drops it when the process ends — SIGINT included, with no handler installed.

7. **Two `completeTask` calls started together both succeed, one after the other, and produce exactly one merge commit** — PASS (with a noted design decision). Two different tickets both succeed, each producing one merge commit. Two completions of the same ticket: one succeeds, the other is refused with "no task matches" (because the ticket was already moved by the first). The coder's judgement call is correct — making the resolve inside the lock means the second caller of the same ticket must be refused; making it succeed would require treating an already-completed ticket as a no-op, which the task does not ask for.

8. **The limitation is stated where a reader will find it** — PASS. Stated in two places: the `completeUsage` help text and the comment block above the lock functions in `cmd_complete.go`.

9. **Tests cover all required scenarios** — PASS. Six dedicated tests:
   - `TestCompleteTwoTicketsAtOnceWaitsItsTurnAndBothLand` — two tickets, both succeed, one waits, one merge commit each
   - `TestCompleteSameTicketTwiceMergesItOnce` — same ticket twice, exactly one merge commit
   - `TestCompleteWaitingNamesTheHolderInTheLog` — waiting line names the holder's pid and command
   - `TestCompleteTakesALockFileLeftByADeadProcess` — dead process lock file is taken immediately
   - `TestCompleteLockGoesWithTheProcessThatHeldIt` — SIGKILL and SIGINT (re-executes test binary for a real process)
   - `TestCompleteRefusalLeavesTheLockFree` — failure inside critical section leaves lock free

---

### Build and Test Validation

- `go build ./...` — PASS
- `go vet ./...` — PASS
- `gofmt -l .` — PASS (no output)
- `go test ./... -count=1 -timeout 5m` — PASS (70s)
- `go test -race -count=1 -run "TestComplete" -timeout 5m` — PASS (7.3s)

### Files Modified

Only `src/cmd_complete.go` and `src/cmd_complete_test.go` — exactly what the task asked for. No other files touched.

### Code Quality

The code follows the project's conventions:
- Uses `log.Printf` for logging (consistent with the rest of the project)
- Error handling with `fmt.Errorf` and `%w` wrapping
- Comments are thorough and explain the "why"
- The lock file naming convention (`orc-main.lock`) is consistent
- Test helpers follow the same patterns as existing tests (`safeBuffer` reused from `cmd_watch_test.go`, `eventually` from `harness_test.go`)
- The `gitEnv()` function properly strips ambient git variables for test isolation
- EINTR retry in `flockMain` is correct for signals arriving mid-wait
- `releaseMainLock` empties the file before unlocking — the correct order so a waiter never reads a name for a lock nobody holds

### One Minor Observation (not a bug)

The `postMergeCheck` function runs `go test ./...` which could be slow for large test suites. This is the existing behavior and is not changed by this implementation. The 5-minute timeout in `awaitCompletion` is generous enough to handle this.

### Verdict

**Take as-is.** No issues found. The implementation is correct, complete, and well-tested.

---

# commit - 8bb4dab94c2d

## Committed and rebased

**Commit.** `git status --porcelain` showed exactly the two files this task touched — `src/cmd_complete.go` and `src/cmd_complete_test.go` — and nothing else (no build output, scratch or editor leftovers), matching the coder's and reviewer's reports. Staged just those and made one commit, `959d4fe` pre-rebase: "Serialize merges into main with a flock held for the whole completion sequence". The message covers the lock, its scope (resolve, dirty checks, merge, post-merge checks, reset, ticket move, cleanup), the kernel-drops-it-on-death semantics, the visible waiting log, and the test coverage.

**Check before the rebase** (from `src/`, per the project instructions): `go build ./...`, `go vet ./...`, `gofmt -l .` (empty) and `go test ./... -count=1` — all passed, test suite green in ~71s.

**Rebase.** `git rebase main` replayed the single commit with no conflicts — main had moved on (its tip was `a562e75`, "approve: return from its dispatch case…", not the `8ff3061` the branch was based on), but the approve change touches different code from the lock work, so nothing overlapped. No files were dropped, no judgement calls needed. The rebased commit is `d3c9bde`.

**Check after the rebase**, same four commands from `src/`: all passed again (suite green in ~72s). Passed before, passed after — done; the rebase broke nothing and there was nothing for main to fix.

**Final position.** `git log --oneline -3` shows:

```
d3c9bde Serialize merges into main with a flock held for the whole completion sequence
a562e75 Merge branch 'approve-succeeds-then-exits-2-be7d84dd'
b3b29bd approve: return from its dispatch case so it exits 0, and test the dispatch end to end
```

`git merge-base --is-ancestor main HEAD` succeeds: exactly one commit on top of main's tip. `git status --porcelain` is clean and no rebase is in progress. Nothing was pushed or forced, and nothing this task did not change was touched.
