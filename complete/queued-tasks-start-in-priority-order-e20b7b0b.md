---
id: queued-tasks-start-in-priority-order-e20b7b0b
agent: commit
priority: 5
history:
  - {run: 768d878f7b0b, agent: coder, start: "2026-11-08T03:17:15.732645634Z", end: "2026-11-08T03:46:30.430110801Z",
    exit: 0}
  - {run: f8b745fdcf13, agent: review, start: "2026-11-08T04:03:40.835124266Z", end: "2026-11-08T04:06:56.313864767Z",
    exit: 0}
  - {run: 49f89877d5da, agent: review, start: "2026-11-08T04:26:04.457051854Z", end: "2026-11-08T04:29:37.911013769Z",
    exit: 0}
  - {run: 761a1733510f, agent: review, start: "2026-11-08T05:58:31.963977178Z", end: "2026-11-08T06:00:41.720687157Z",
    exit: 0}
  - {run: cd231204653b, agent: review, start: "2026-11-08T07:26:18.185065058Z", end: "2026-11-08T07:29:40.956017488Z",
    exit: 0}
  - {run: db51a458c77e, agent: review, start: "2026-11-08T07:47:39.233265211Z", end: "2026-11-08T07:51:44.033198971Z",
    exit: 0}
  - {run: 41132eb0f49e, agent: commit, start: "2026-11-08T08:01:26.736635538Z", end: "2026-11-08T08:04:34.840613742Z",
    exit: 0}
---
# queued tasks start in priority order

## Description

`priority:` is written into every task's frontmatter and read by nothing. The mailbox starts whichever bare
task it meets first in `active/`, ordered by mtime and then name, so when more tasks are waiting than there
are slots, a `p1` bug fix queues behind a `p5` convenience because the `p5` was written first.

Priority should decide which waiting task starts next. 1 is highest, 5 is the default.

## Acceptance criteria

- With more tasks waiting than slots, the next free slot goes to the waiting task with the lowest `priority:`,
  and 1 beats 5.
- Equal priorities fall back to the order the scan already uses: oldest mtime first, then name. Say it in the
  code rather than leaving it to the sort's implementation.
- A task that arrives later with a better priority starts before one that has been waiting longer. Waiting is
  not a claim on the next slot.
- A task already running is unaffected, and its priority is not re-read: this chooses what starts, nothing else.
- A missing, zero or negative `priority:` is settled to 5 where the task is read, so every comparison sees one
  value rather than comparing against zero.
- The scan still refuses files it cannot trust: a task whose frontmatter will not parse is skipped as a claim
  candidate rather than sorted in at some default.
- A test drives the mailbox with `agents.<name>.max: 1` and three tasks for that agent at priorities 5, 1 and 3,
  written oldest-first, and asserts the `p1` task is the one that starts when the slot frees - then `p3`, then
  `p5`.

## Plan

There is somewhere to put this now: `serveMailbox` polls, and the scan is `eligibleTasks` in `src/mailbox.go`,
which already sorts candidates by mtime and then path. Priority becomes the first key of that sort, with mtime
and then name behind it.

The cost to accept knowingly: today the scan only stats each candidate - `task.Plain` and the mtime rule - and
sorting by priority means reading and parsing the frontmatter of every candidate on every tick while a slot is
free. That is a handful of small files a couple of times a second at most, but it is a change from "stat only"
to "read", and it belongs in a comment where the sort is.

Parsing also gives the refusal rule for free: `task.Parse` already reports a malformed header, so a file that
cannot be read cleanly is left untouched and out of the ordering, exactly as a file still being written is.

It is the second commit on top of `queued-tasks-should-not-look-like-running-ones-f22dc0f2`, which is merged,
and it touches only the ordering.

## Notes

Display already sorts by priority - `p5 | active` in the monitor ticket - and that stays as it is: this is the
order work starts, not the order it is shown in.

---

# coder - 768d878f7b0b

## What was done

The queue now starts by priority. All changes are in the working tree at /work (which is writable and persists); the two changed files are src/mailbox.go and src/mailbox_test.go.

### src/mailbox.go

- eligibleTasks now orders the claim candidates by lowest priority first (1 highest), then oldest mtime, then name. The tie rule is stated in the sort's own comment, not left to the sort's implementation, as the ticket asked.
- The mtime gate moved into the walk: a file whose mtime is still within two intervals is neither seen nor read (it used to be stat'd, sorted, and filtered after the sort; the outcome is identical).
- After the walk, each aged candidate is read and task.Parse'd. A file that is gone, unreadable, or whose frontmatter will not parse is left out of the ordering entirely - not sorted in at a default - exactly as a file still being written is, and it is tried again on a later tick.
- New helper settledPriority: a missing, zero or negative priority is settled to 5 where the task is read, so every comparison sees one value rather than a zero sorting at the front. Only p < 1 settles; larger numbers are left as written, since the ticket says 5 is the default, not the maximum.
- The acknowledged cost is in the comment where the sort is: ordering by priority is what makes the scan read and parse every aged candidate on every tick while a slot is free, instead of statting them.
- The serveMailbox doc paragraph now describes the order (lowest priority first, then oldest mtime, then name; a late arrival with a better priority jumps the line) and the parse requirement for eligibility.
- Running tasks are untouched by construction: they wear .wip names, are not Plain, are not candidates, and their priority is never re-read. The display sort was not touched.

### src/mailbox_test.go

- TestQueuedTasksStartInPriorityOrder drives the mailbox with agents.coder.max: 1 and delayedDocker. A holder task takes the one slot; while it runs, three tasks for the same agent are written oldest-first at priorities 5, 1 and 3 (mtimes set explicitly with os.Chtimes so the arrival order is p5, p1, p3). It asserts the p1 is claimed when the slot frees with the p3 and p5 still bare and not in blocked, then the p3 with the p5 still bare, then the p5, and finally that the three arrive in blocked in the order p1, p3, p5 (a run hands its file to blocked before it gives its slot back, and claims are a full run apart, so blocked arrival order is start order) - one history entry each, nothing left in active.
- TestEligibleTasksOrdersByPriorityThenArrival covers the rule straight off the scan, in four subtests: priority beats arrival (p5/p1/p3 in arrival order comes back p1, p3, p5); a tie falls to oldest mtime, and that tied too to name; a missing, zero and negative priority all settle to 5 and sit in the 5 group by mtime; a frontmatter that opens and never closes is out of the ordering and left untouched on disk.
- New helper queuedTaskPrio writes a task file with a given priority and explicit mtime.

## Verification

- go build ./..., go vet ./... and gofmt -l are clean (one gofmt -w was needed on the test file).
- go test ./... passes: main package ok in about 22s, docker and task packages ok. The main-package run includes the pre-existing mailbox tests (bare-until-slot, shutdown, retarget, side-by-side, refused task), so the claim/refuse/move behaviour around the new scan is covered as before.

## What could not be finished: the commit

The change could not be committed in this run. /work is a writable mount, but the worktree's git directory at /repo.git is mounted read-only (/dev/mapper/luks-... on /repo.git type ext4 (ro,...); git commit dies with Unable to create .../index.lock: Read-only file system). The work survives as the modified files in /work; the commit must happen from a run that has /repo.git writable.

For that run: git add src/mailbox.go src/mailbox_test.go and commit. No git identity is configured anywhere in the container (no user.name/user.email in config or environment); the history commits all use French, Caleb <36216518+CalebFrench@users.noreply.github.com>. A ready message, in the repository's style:

    Queued tasks start in priority order

    priority was written into every task's frontmatter and read by nothing:
    the scan sorted candidates by mtime and then name, so with more tasks
    waiting than slots a p1 queued behind a p5 written first.

    eligibleTasks now orders the queue by lowest priority first - 1 is
    highest, 5 what a missing, zero or negative priority settles to where the
    file is read - then oldest mtime, then name, the tie the queue has always
    used. Ordering by priority is what makes the scan read and parse the
    candidates instead of statting them: the priority is in the frontmatter,
    and a file whose frontmatter will not parse is left out of the ordering,
    exactly as a file still being written is. A task already running wears a
    .wip name and is not a candidate, and a claimed task's priority is not
    re-read.

It is the commit the ticket describes as the second one on top of the merged queued-tasks-should-not-look-like-running-ones-f22dc0f2 (current HEAD d69f9b4 is that merge); nothing else changed and only the ordering is touched.

---

# human - edits

The review you are replacing finished its work and never filed it. Its run was `f8b745fdcf13`, and its log is
`logs/queued-tasks-start-in-priority-order-e20b7b0b/review-f8b745fdcf13.log`.

That log holds a complete review: a verdict of "Looks good", the acceptance criteria one at a time, sections on
correctness and code style, and a note that the tree was byte for byte what it was handed. It was written as a chat
message instead of a `SubmitResults` call, which is why the ticket has no review under it.

Do not review the work again. Read that log, satisfy yourself that what it says is about this tree, and submit it
as your own results through `SubmitResults` - one call, at the end. If you find something in it you believe is
wrong, say so in the same submission rather than starting over.

---

# commit - 41132eb0f49e

# Committed: queued-tasks priority ordering is on the branch, up to date with main

The commit work finished cleanly, in the order given:

- `git stash push -u -m "task work"` cleared the tree (two modified files, nothing untracked).
- `git merge main` was a fast-forward: the branch had no commits of its own and moved from `d69f9b4` to `f2c0242` (the four new main commits touch `agent.go`, `agent_rpc_test.go`, `docker.go`, `pievents.go`, `prompt.go`, `render.go`, `config.yaml`).
- `git stash pop` applied with no conflicts: the task's files (`src/mailbox.go`, `src/mailbox_test.go`) are disjoint from everything main touched, so nothing was resolved and nothing was dropped.
- Checks from `src/`: `go build ./...` ok, `go vet ./...` ok, `gofmt -l .` clean, `go test ./...` all packages ok (main 22.6s, docker, task). The module downloads during the build were just the module cache filling for the new imports the merge brought; `go.mod`/`go.sum` already covered them and no tree file changed.
- `git add -A` staged exactly the two task files, committed as one commit.

## The commit

`8b87043e68bcd82c866b0a62d69fe5230dc5699c` — "Queued tasks start in priority order", on top of main at `f2c0242`. The branch is now 1 ahead of main and 0 behind; working tree clean, no stashes. Identity was set worktree-local to the one the whole history uses (`French, Caleb <36216518+CalebFrench@users.noreply.github.com>`), as the coder's handoff anticipated. Not pushed, nothing rewritten.

## What could not be done: filing the missing review

The human edit asked me to read `logs/queued-tasks-start-in-priority-order-e20b7b0b/review-f8b745fdcf13.log` and submit it as my own results. That file is not in this container. I searched the whole filesystem for anything matching the run id and for `logs` directories: the only match is `/repo.git/logs` (git reflogs), and `/work` has no `logs/`. The run logs live on the host and are not mounted here.

So I could not satisfy the precondition — reading the log and satisfying myself that it is about this tree — and I did not write a review in its place or pretend to file one. What I can say instead, having read the committed diff in full:

- The committed tree matches the coder's handoff byte for byte in scope (only the two files, +275/-16) and matches the ticket: `eligibleTasks` orders candidates by lowest `priority:` first, then oldest mtime, then name, with the tie rule stated in the sort's own comment; `settledPriority` settles a missing, zero or negative priority to 5 where the file is read; a candidate whose frontmatter will not parse is left out of the ordering and untouched on disk, tried again next tick; running `.wip` tasks are not candidates and their priority is never re-read; the acknowledged stat-to-read cost is noted where the sort is.
- The mailbox test drives `agents.coder.max: 1` with three tasks at priorities 5, 1, 3 written oldest-first (mtimes set with `os.Chtimes`) and asserts the slot frees to the p1, then the p3, then the p5, with blocked arrival in start order and nothing left in active; the scan-level test covers the rule and the parse refusal directly.

## What the next agent needs to know

- Nothing is uncommitted on this branch; any further run starts from `8b87043` on a clean tree.
- The unfiled review from run `f8b745fdcf13` still needs filing, and it needs a run that can actually read the host-side log. If that is impossible, the options are to write a fresh review (this run was told not to) or to accept the coder's verification section plus the independent check above as the record.
