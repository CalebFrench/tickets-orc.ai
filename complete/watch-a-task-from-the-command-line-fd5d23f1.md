---
id: watch-a-task-from-the-command-line-fd5d23f1
agent: commit
priority: 5
history:
  - {run: e656efd0da31, agent: coder, start: "2026-11-07T09:44:02.076820975Z", end: "2026-11-07T09:52:01.367078774Z",
    exit: 0}
  - {run: d30e0e8a40d4, agent: review, start: "2026-11-07T10:03:32.491428904Z", end: "2026-11-07T10:14:28.11344805Z",
    exit: 0}
  - {run: a75b11c90ab2, agent: coder, start: "2026-11-08T03:15:43.461334451Z", end: "2026-11-08T03:58:43.795585941Z",
    exit: 0}
  - {run: c82415d5d989, agent: review, start: "2026-11-08T04:03:40.834733751Z", end: "2026-11-08T04:09:15.385956051Z",
    exit: 0}
  - {run: 5410eb497ce8, agent: review, start: "2026-11-08T04:26:04.457679801Z", end: "2026-11-08T05:54:21.64979168Z",
    exit: 0}
  - {run: 65647fef91da, agent: merge, start: "2026-11-08T06:39:03.69142981Z", end: "2026-11-08T06:40:05.020864892Z",
    exit: 137}
  - {run: 9cd3f6905c11, agent: review, start: "2026-11-08T06:47:58.887239627Z", end: "2026-11-08T06:57:00.384761792Z",
    exit: 0}
  - {run: 2ae27ae20beb, agent: review, start: "2026-11-08T07:26:17.686531675Z", end: "2026-11-08T07:32:33.635612391Z",
    exit: 0}
  - {run: 8802a6c76ef7, agent: review, start: "2026-11-08T07:47:38.734959726Z", end: "2026-11-08T07:53:55.634807586Z",
    exit: 0}
  - {run: 461a1bbb0fb2, agent: commit, start: "2026-11-08T08:07:14.733439135Z", end: "2026-11-08T08:13:14.911552454Z",
    exit: 0}
---
# watch a task from the command line

## Description

Once a ticket is sent, the only way to know how it is going is to tail the log file by name and
remember which run id you are looking at. `orc.ai watch <ref>` should wait for that task and say
something useful while it waits: which run it is, that it started, that it is still going, and
how it ended.

One task, printed to stdout, nothing written.

## Acceptance criteria

- `orc.ai watch <ref>` follows one task by id or unique prefix until it is no longer in flight,
  then exits. It does not have to be started after the task - a task already finished prints its
  outcome and returns.
- It follows the task, not a path: a task moves from `blocked/` to `active/<id>.<run>.md.wip` and
  back, and the command has to keep up with the renames rather than watch a file that stops
  existing. fsnotify on the mailbox directories is already in `main`.
- A task that is queued - bare `<id>.md` in `active/`, no run id yet - says so and keeps waiting.
- The container's state comes from its labels (`ai.orc.run`), not from the file suffix, so a run
  whose container has gone is not reported as running.
- On exit it prints how it ended - exit code, elapsed time - and the last run's log path.
- Nothing is written: no rename, no send, no container touched.
- The exit status is usable in a shell: 0 when the run succeeded, non-zero when it did not, and
  something distinguishable when the task could not be found or never started.

## Plan

A command in the root package beside `task` and `serve`: resolve the reference with `task.Resolve`,
work out the state from the name, watch the mailbox directories for the renames, and read
`ai.orc.run` from Docker for the container's own answer.

## How progress is reported

This is the part that isn't settled. Two candidates, and they are not exclusive:

- **Log size as a stand-in.** `stat` the run log every few seconds and print bytes and a rate: it
  is cheap, needs no parsing, and says almost nothing - a model that is thinking and a model that
  is stuck both look like silence, and one long tool call looks like 40 KB.
- **The last line of the log, every N seconds.** More informative, since the log is the rendered
  event stream (`pievents`/`render.go` already turn it into text), and it is what a person would
  be doing by tailing the file - at the cost of printing a lot of half-finished sentences if the
  interval is short.

My leaning: print a line when something *changes state* - claimed, container started, first
output, container exited - and in between, at most one heartbeat every 10 seconds carrying the
elapsed time and the last complete line of the log. No heartbeat when there is nothing new.

## Open questions

- One task or several? `watch` with no reference could follow everything in the mailbox, which is
  what the monitor ticket does in a TUI.
- Does it stop at the end of the run, or wait for the *ticket* to leave the mailbox - a task that
  finished and went back to `blocked/` is done, but one that has been re-sent is running again with
  a new run id.
- What to do with a `.wip` whose container no longer exists: report it, keep waiting, or give up
  after a timeout. That is the stuck-task problem in miniature.

---

# coder - a75b11c90ab2

# watch implemented: orc.ai watch <ref>

First, the check the review demanded: /work is writable this run (touch /work/.wtest succeeded; /work is an rw ext4 mount). The work is in the working tree on the task branch. It is NOT committed: the git index and refs live under /repo.git, which is read-only here (git add fails with "Unable to create '/repo.git/worktrees/.../index.lock': Read-only file system"). The first agent must commit from a run where /repo.git is writable; everything else below stands on the tree as left.

## What was built

New top-level command orc.ai watch [-config file] [-timeout d] <ref>, wired into main() next to task and serve, with a usage line in the root usage const and its own watchUsage block.

Core: src/cmd_watch.go, shaped per the review's testability trap F:

- watchTask(ctx, cfg, ref, watchOptions{Timeout, Now, RunState, Beat}, out io.Writer) (int, error) - context-cancelled tests, injectable clock, injectable container query (no daemon needed), writer to assert lines on. watchCommand() is the thin CLI wrapper (flag parsing, loadConfig, signal.NotifyContext, os.Exit).
- A task is followed by its id, never by a path: taskFileIn(dir, id, exts) re-locates the file by task.Stem on every look, in whatever state it is in - including .frozen, which task.Resolve deliberately hides. task.Resolve is used only for the initial resolution (active, then blocked).
- The wait: fsnotify over the active and blocked directories (flat, non-recursive, dedicated loop - the existing Watch in watcher.go was not reused, for exactly the three reasons the review gave: it filters through task.Plain, it drops gone paths, and its os.MkdirAll would violate "nothing is written"). Any event wakes an eval; a 1s tick re-looks anyway, and syncWatches re-adds a mailbox directory if it is deleted and recreated mid-watch. fsnotify failure degrades to pure polling rather than breaking.
- Container liveness comes from docker.RunState (the ai.orc.run label), not the .wip suffix: a .wip whose container is gone prints "run <run> has no container; it just ended, or its server died - waiting for the file to come back", once. An unreachable daemon prints one warning on stderr and the watch goes on.
- Outcome comes from the history (trap A, as the review settled it): the exit code, agent and elapsed (End.Sub(Start), the HistoryEntry's own definition) come from the last entry whose Run matches the watched run; the log path is named with that entry's agent, which the file name never carries. agent.logDir unset prints "log discarded, agent.logDir unset", the same words agent.go uses.
- Output, per the ticket's leaning: one line per state change (watching <id> at <path>; queued, no run yet; claimed, running as <run>; container started (<short id>); first output: <line>; no-container; file is back but has no record yet) plus at most one heartbeat per beat (default 10s) carrying elapsed time and the last complete line of the log, and no heartbeat when nothing is new. Last complete line means up to the last newline (render writes unbuffered, so a torn tail is not quoted). Progress on stdout, errors on stderr.
- Exit codes, documented in the usage text: 0 run exited 0; 1 run exited non-zero; 3 no task matched the ref, or it never started; 4 -timeout elapsed while still in flight (default 0 = wait forever, the ticket's answer to the stuck-task question); 130 interrupted (Ctrl-C, same as the server). 2 stays usage, as it already is.
- Nothing is written: the watch only ReadDir/ReadFile's the mailbox, reads history, and asks the daemon. No rename, no send, no mkdir.

Decisions made out loud (the review asked):

1. "Unique prefix" means the task name (the id minus its -<8 hex> suffix), exactly what task.Resolve and task send already accept - Resolve was NOT changed, so watch and send agree. A bare fragment like login-cr against login-crash-1a2b3c4d is refused as not found. This is stated in the usage text and in resolveRef's comment.
2. Open question 2 (stop at end of run, or wait for the ticket to leave the mailbox): watch stops at the end of the run - the handback into blocked. A re-sent ticket is a new watch.
3. Orphaned .wip (open question 3): report it in words, keep waiting, escape via -timeout. No file rename (that would be a write).
4. A queued task that leaves active without being claimed (moved to blocked - e.g. its agent is not configured, the mailbox's own handback path - or deleted) exits 3 with "never started" / "left the queue without starting a run".
5. Multi-task watch-with-no-reference stays open, per the ticket: one task only.

## Supporting changes

- src/docker/docker.go: exported label constants (LabelManagedBy, LabelRun, LabelTask, LabelAgent) - previously the spellings lived in agent.go and the test file; RunInfo and RunState(ctx, run) (*RunInfo, error), promoted from the runContainers shape in labels_test.go, with the comment the review asked for: RunContainer force-removes on exit, so (nil, nil) means "no live container", not a failure, and the finished outcome lives in history. Internal listByRun keeps the test's multiple-match check working.
- src/docker/labels_test.go: runContainers now delegates to listByRun; unused client import dropped. The daemon test still needs DOCKER_TEST=1 and was not run here (no daemon in the container).
- src/agent.go: runLogPath split per the review's criterion 6 - it now answers the path without touching the filesystem, and runAgent makes the directory as its own step (the only caller that writes one). containerSpec's label map now uses the docker.Label* constants (cosmetic, one line, keeps the spelling in one file).
- src/cmd_task_test.go: TestRunLogPath gained an assertion that runLogPath creates no directory, and makes the directory itself before its os.Create, since it used to lean on the mkdir that is now the caller's step.
- src/main.go: case "watch" in the subcommand switch, one usage line, and the "only two commands" comment fixed.

## Tests

New src/cmd_watch_test.go, ten tests, house style (t.Chdir(t.TempDir()), loadConfig("") for absolute defaults, sentence failures):

- TestWatchReportsAFinishedTask: already-finished task in blocked prints the run, exit 0, 2m0s elapsed and the discarded-log line, returns 0, and the container seam is provably never asked (counter).
- TestWatchExitsNonZeroOnAFailedRun: recorded exit 7 -> command exit 1, "exit 7 in 2m0s" printed.
- TestWatchWaitsOnAQueuedTask: plain in active says "queued, no run yet" and holds until the context is cancelled (exit 130).
- TestWatchRefusesAnUnknownRef: exit 3 with the reason on the error path.
- TestWatchReportsANeverStartedTask: plain in blocked, no history -> exit 3, "never started".
- TestWatchFollowsARunThroughTheHandback (the review's trap B, for real): .wip in active with a fake live container; the fake is switched off while the file is still .wip (orphan line), then the test does the actual handback - rename into blocked as .frozen, a 200ms sleep so the watch sees the file mid-handback while the history is still absent, write the history entry into the frozen file, unfreeze to plain. The watch follows the id through the whole window and exits 0 with claimed / container started / no container / exit 0 lines.
- TestWatchHeartbeatsOnNewLogLines: stopped clock injected; first output line, then one heartbeat ("11s elapsed, run <run>: ran the tests") when a new log line arrives after the beat, then 60 more seconds of clock with no new line and exactly one heartbeat total; cancel -> 130.
- TestWatchGivesUpOnATaskThatLeavesTheQueue: queued, then renamed to blocked -> exit 3, "never started (no run was taken up)".
- TestWatchGivesUpOnADeletedTask: queued, then deleted -> exit 3, "left the queue without starting a run".
- TestWatchWritesNothing: walk of the whole temp tree before and after is byte-identical, and no log directory appears even with agent.logDir set (criterion 6, the style watcher_test.go already uses).

A test-only safeBuffer (mutex around bytes.Buffer) is used for the captured output, because watchTask writes on its own goroutine while the test reads - without it -race reports the race in the test itself.

Commands run, from src/ (module github.com/CalebFrench, go 1.26.10):

- gofmt -l . - clean; go vet ./... - clean; go build ./... - clean.
- go test -count=1 -race -run 'Watch' . - all ten new tests pass, plus the pre-existing TestWatchIgnoresForeignFiles.
- go test -count=1 -run 'Task|Log|Move' . - the task/log tests pass, including the updated TestRunLogPath; the only failure in that set is TestRunAgentSendsAnUntreeableTaskBack, which I verified fails identically on a pristine tree (checked out HEAD's agent.go, cmd_task_test.go and main.go into a scratch copy): it is one of the pre-existing container failures, not caused by this work.
- go test -count=1 ./... - the root package fails with exactly the same nine tests the review listed (TestWorkSourceFor, TestRunAgentSendsAnUntreeableTaskBack, TestGitEnvWorksInAWorktree, TestWorktreeForCases, TestWorktreeForWithoutRepository, TestWorktreeForReusesAnExistingDirectory, TestRepoRoot, TestBranchExists, TestWorktreeRoot - all the git / read-only /repo.git family belonging to the-suite-cannot-pass-inside-a-container-afa37b4c). github.com/CalebFrench/docker and github.com/CalebFrench/task both pass.

CLI smoke test of the built binary against a fake mailbox in /tmp (scratch, gone with the container): watch help; no args -> usage on stderr, exit 2; finished task by name ref -> outcome lines, exit 0; name fragment (demo vs demo-task) -> not found, exit 3; unknown ref -> exit 3; queued with -timeout 3s -> "queued, no run yet", "still going after 3s; giving up", exit 4; two refs -> exit 2; .wip with DOCKER_HOST pointed at nothing -> "claimed, running as ...", one "cannot ask the daemon" warning on stderr, timeout, exit 4.

## What was not done

- The changes are uncommitted and unstageable here (read-only /repo.git); committing is the next run's job.
- The DOCKER_TEST daemon test for labels/RunState was not run (no daemon in this container); the query shape is the one labels_test.go already exercised.
- Open questions deliberately left open, as the ticket allows: watch with no reference following the whole mailbox, and waiting for the ticket to leave the mailbox rather than for the run to end.

---

# commit - 461a1bbb0fb2

The branch watch-a-task-from-the-command-line-fd5d23f1 is now committed and up to date with main. The tree I was handed was not the one the instructions assumed, so here is what actually happened and why the end state is safe.

## What I found

A previous merge run (65647fef91da, killed, exit 137) had already done part of this job before dying:

- It committed the task's work onto the branch as ad6c535 "watch a task from the command line: orc.ai watch <ref>" (all seven files: cmd_watch.go, cmd_watch_test.go, agent.go, cmd_task_test.go, docker.go, labels_test.go, main.go).
- It then started git rebase main, where main's tip at that moment was 07533a7, and was killed mid-rebase. The tree was left dirty (07533a7's contents plus the applied pick), HEAD detached, and rebase-merge/ state present.
- Meanwhile main advanced five more commits, to d34b7d4, so the half-done rebase was onto a stale main.

So step 1 (stash) had nothing to do: the work was already committed on the branch, and after the abort the tree is clean.

## What I did

1. Verified before touching anything that all seven worktree files are byte-identical to ad6c535's versions (hash check on each, all SAME), i.e. the dirty tree held nothing beyond the branch commit. Copies also went to a scratch backup.
2. git rebase --abort, restoring the branch to ad6c535 with a clean tree. It first refused because the untracked cmd_watch files sit at paths the target commit tracks; since both were verified identical to the commit's blobs, I moved them aside and the abort completed cleanly. No history was rewritten: ad6c535 is untouched and still the work commit on the branch.
3. git merge main (d34b7d4). One conflict, in src/docker/docker.go, an adjacent-edits case: this branch inserted the RunInfo/RunState/listByRun container query directly before writeStdin, and main's rpc-transport commit (f8e1ec4) rewrote writeStdin to take closed/done channels. The resolution keeps both sides: the task's RunState query on top of main's new writeStdin comment and signature, which is the one the merged RunContainer calls. src/agent.go auto-merged with both intents intact: main's rpc transport (runContainer seam, StdinClosed, promptCommand) on top of this branch's runLogPath split and the docker.Label* constants.
4. Committed the merge as 719a873 on the branch (parents ad6c535 and d34b7d4). No push, no force, nothing else in it.

## Checks (from src/)

- go build ./... clean, go vet ./... clean, gofmt -l . clean.
- go test -count=1 ./... passes everywhere: root package, github.com/CalebFrench/docker, github.com/CalebFrench/task. Notably the previously failing git/worktree test family (TestWorkSourceFor, TestRunAgentSendsAnUntreeableTaskBack, TestGitEnvWorksInAWorktree, TestWorktreeFor*, TestRepoRoot, TestBranchExists, TestWorktreeRoot) passes in this run, because /repo.git is writable here - that was an environment limitation, not a code problem. No pre-existing failures remain to report.
- go test -count=1 -race . also passes (the watch code is concurrent).
- Post-merge tree diffed against main is exactly the task's seven-file diff: nothing from either side was dropped.

## State for the next agent

- Branch tip 719a873 (merge) on top of ad6c535 (the work), main (d34b7d4) is an ancestor, tree clean, no rebase or merge in progress, nothing untracked.
- If the workflow wants the work committed as a single non-merge commit on top of main (the repo's merge agent policy, 07533a7, rebases task branches onto main), that would rewrite ad6c535 and was not done here, per the commit-agent instruction not to rewrite history that is already there. The branch as it stands satisfies: work committed, main merged in, both sides' changes preserved.
