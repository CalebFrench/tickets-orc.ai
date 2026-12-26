---
id: queued-tasks-should-not-look-like-running-ones-f22dc0f2
agent: review
priority: 5
history:
  - {run: 72f791ea6bbb, agent: coder, start: "2026-11-07T09:48:46.351497094Z", end: "2026-11-07T10:07:53.855872483Z",
    exit: 0}
  - {run: b0e9285e7877, agent: review, start: "2026-11-08T00:42:36.792258042Z", end: "2026-11-08T01:03:15.880932922Z",
    exit: 0}
  - {run: af0f75095cfa, agent: coder, start: "2026-11-08T01:29:06.54197035Z", end: "2026-11-08T01:33:44.060071301Z",
    exit: 0}
  - {run: 55438335a3fe, agent: review, start: "2026-11-08T01:37:01.539106803Z", end: "2026-11-08T02:03:23.046763654Z",
    exit: 0}
  - {run: 238ff4cc6b49, agent: coder, start: "2026-11-08T02:10:40.083716315Z", end: "2026-11-08T02:26:53.32808431Z",
    exit: 0}
  - {run: ba1607aa02ac, agent: review, start: "2026-11-08T02:39:18.588013339Z", end: "2026-11-08T02:52:17.395325359Z",
    exit: 0}
---
# queued tasks should not look like running ones

## Description

`serveMailbox` claims a task before it waits for a slot. Claiming mints the run id, freezes the
file and publishes it as `active/<id>.<run id>.md.wip` - which is the suffix for a run in
progress - and only then does the goroutine block on the agent's semaphore. A third coder task
with `agents.coder.max: 2` therefore sits in `active/` looking exactly like the two that are
running, with a run id it will not use until a slot frees, and with no container behind it.

`.wip` means a container is working on this. Queued means nothing is happening and nothing
should claim otherwise.

## Acceptance criteria

- A task waiting for a slot sits in `active/` as a bare `<id>.md`, with no run stamp and no
  suffix. It looks the same as it does before the mailbox notices it.
- `.wip` appears only when a slot has been taken and the run is about to start - the rename and
  the stamp happen at that moment, not before.
- No run id is minted for a task that never gets a slot: a shutdown with one queued leaves a
  bare `<id>.md` behind and no history entry.
- Two tasks naming different agents still run side by side, and a third naming an agent at its
  max still waits - the queueing behaviour is not being changed, only what a queued task looks
  like.
- The claim stays a claim: nothing double-runs a task. This is the part to get right, because
  the `.wip` rename is currently what stops a second event for the same file becoming a second
  run.
- A test drives the mailbox with an agent at max 1 and two tasks for it, and asserts that the
  second is still a bare `.md` while the first is `.wip`, and that it becomes `.wip` only after
  the first finishes.

## Plan

Move the acquire to before the claim, and keep a set of paths this server is already waiting
on, so a second notification for the same file does not queue a second run. Claim, freeze,
stamp and publish then happen inside the slot, which is where they belong.

The set can live beside `submissions` - the same shape of per-run bookkeeping, held for a short
critical section - and has to be emptied on every path that leaves the goroutine: started,
refused, context cancelled.

## Notes

This changes the order of two things that the comments in `mailbox.go` describe at length: "the
claim opens the first of two freeze windows" and "a claimed task runs on its own goroutine". Both
sentences will need rewriting, and the freeze-window reasoning survives - it just opens later.

Out of scope: a queued task that outlives a shutdown, and the stuck-task recovery the `.wip`
suffix implies. This ticket makes queued look queued; it does not make stuck recoverable.

---

# coder - 72f791ea6bbb

# Result

Done. Queued tasks no longer take the .wip name: the slot is taken before the claim, so the run id is minted and the rename to <task id>.<run id>.<ext>.wip happen at the moment a run is about to start. A task waiting for a slot stays a bare <task id>.<ext>, a refused task goes to blocked under its bare name, and a shutdown that finds a task still waiting leaves the bare file, with no run id and no history entry.

## What changed

src/mailbox.go:

- serveMailbox claim is now: record the path in a new waiting set, then a goroutine reads the agent, takes the per-agent slot (context-aware), and only then claims - mint the run id, freeze, publish as .wip. The freeze-window comment survives, relocated to where the claim actually opens the window, inside the slot.
- waiting (beside submissions) is the claim while the file is still a bare name, which is what a notification answers to: a second notification for the same file (a rewrite after the debounce, or backlog and watcher both seeing it) finds the path taken and queues nothing. Every path out of the goroutine empties the set: the run starts (from then on the .wip name answers), the task is refused, or the context ends while it waits. Between servers the rename still answers, since only one rename of a file can succeed.
- Doc comments rewritten: "a claimed task runs on its own goroutine" is now "a notified task runs on its own goroutine", and a queued-but-not-claimed task is named for what it is.

src/main.go: creates the waiting set once per serve and passes it in; the active-directory comment now says a bare file is waiting for a slot or for notice.

src/mailbox_test.go (new tests, all passing, -race clean):

- TestQueuedTaskStaysBareUntilItsSlot: agent max 1, two tasks. The first is claimed with its run stamp at the moment it takes the slot and is .wip while in flight; the second, arriving while the slot is held, stays a bare .md with no run name and no suffix. A rewrite of the waiting file (a second notification) queues nothing: after a restart the second task gets its slot, becomes .wip only then, and comes back with exactly one history entry. Shutdown with the second still waiting leaves it bare, out of the set, with no run id minted and no history entry.
- TestDifferentAgentsRunSideBySide: two agents with a free slot run at once, and a third task whose agent is at its max waits bare; shutdown leaves it bare.
- TestRefusedTaskLeavesTheSet: a task naming an unconfigured agent goes to blocked under its bare name, with no history and nothing left in the set.

Test plumbing: a dead Docker socket (accepts, never answers) holds a started run in its first request until context end, so a run is .wip and slot-holding with no daemon; the config sets a Docker image so the run reaches the container call instead of failing at spec; cleanGitEnv strips the ambient GIT_* variables for the test, because a container that runs in a worktree exports GIT_DIR and GIT_WORK_TREE and a git subprocess inherits the wrong repository.

## Verification

go build, go vet, gofmt clean; go test -race clean for the new and mailbox tests. Full suite: only the nine git-based tests fail, and they fail identically on pristine HEAD in this container - it exports GIT_DIR=/repo.git/worktrees/<task> and the tests' git subprocesses hit the read-only repo. Unrelated to this change; they pass where GIT_* is not exported.

---

# review - b0e9285e7877

## Verdict

Not as it stands. The design is right and the ordering move is done correctly, but the change silently breaks an invariant the old ordering guaranteed: **the agent a run is built from is read from the bare file before the slot wait (src/mailbox.go:69), so a task retargeted while it queues runs under the agent it had when it was noticed.** I reproduced it: a task rewritten from `coder` to `review` while queued ran with coder's spec, and the task file ends up naming `review` while its history entry says `coder`. Everything else is close; the rest of this is that one fix plus the test gaps around it.

## What I ran (nothing that writes)

The tree is a read-only mount (`/work ... (ro,relatime)`), so nothing I ran could leave fingerprints. Verification was `go build`, `go vet`, `gofmt -l`, and `go test` / `go test -race` with `GOCACHE=/tmp/.cache/go-build`, plus mutation probes in /tmp copies of the tree. Final tree state is byte for byte what I was handed: `git diff | sha256sum` = `70b029f5038ad11af255a4834bd333f130d7185fe295b8a6e61d3b796eb94c59`, three modified files, unchanged from when I started.

- build, vet, gofmt: all clean.
- New tests: pass; stable over 20 iterations with `-race`; no data races anywhere in the package.
- Full suite: exactly nine failures, all git-based, and they fail identically on a pristine `git archive` of HEAD in this container (`GIT_DIR=/repo.git/worktrees/<task>`, `GIT_WORK_TREE=/work`, repo read-only). The coder's claim here checks out. HEAD == main == the branch tip, so the working-tree diff is the whole submission.

## Acceptance criteria, one at a time

1. **Queued task sits in `active/` as a bare `<id>.md`** — met. Nothing touches the file until the slot arrives; content, name and mtime are untouched.
2. **`.wip` and the stamp appear only when the run is about to start** — met. `NewRunID`, `freeze` and `unfreeze` are all inside the slot (src/mailbox.go:96-127).
3. **No run id for a task that never gets a slot; shutdown leaves a bare file and no history** — met in code and tested. The test does not actually read the bare file's header to prove "no history entry"; it proves it indirectly via "not in blocked" and "no run name". Cheap to add, worth adding.
4. **Side-by-side agents still run; a third at max waits** — met, and I confirmed it independently (see the live-handoff probe below).
5. **The claim stays a claim** — met, but not for the reason the comments give. See "the waiting set is not the guard" below.
6. **The required test (max 1, two tasks, second bare while first is `.wip`, `.wip` only after the first finishes)** — present, but the last clause is only demonstrated across a restart, and the naming assertions are unreachable under a regression. Details below.

## What to fix, in order

**1. src/mailbox.go:69 — the header is read before the wait, so the run can be built for the wrong agent.**
`taskAgent(cfg, path)` resolves the agent from the live bare file, then the goroutine blocks on that agent's slot for as long as it takes. The file stays writable the whole time (that is exactly what criterion 1 asks for), so `agent` can be stale by the time the slot lands: the container is built from the old agent's model, prompt, `workMode` and `gitDir`, while the file that gets published as `.wip` names another. That is a permissions mismatch, not just a cosmetic one.

Evidence: a probe with coder max 1 and review max 1, task A running, task B queued for coder and rewritten to `agent: review` while it waits. Result, every run: `file names agent "review"; history says it ran as "coder"`.

The old ordering could not do this: it froze first and read the frozen bytes, so the header acted on was byte-identical to the header run. This is the invariant the ticket's "freeze-window reasoning survives" line was protecting, and it does not survive the move as written. Note also src/tools.go:71-72, which resolves the submission heading from the in-flight file's header ("the one written when the run claimed it") — after this change that can disagree with the `agent:` field of the history entry written by `recordHistory`.

Right looks like: re-resolve from `frozen` inside the slot, after the freeze, and treat the frozen bytes as authoritative. If the header now names a different agent, give the file back (`unfreeze` to the bare name, release the slot, release the path) — that rename is itself a watcher event, so the next pass resolves the fresh header and takes the right slot; it converges in one bounce. If it names no agent, take the refuse path from the frozen file, which `moveTask` already handles. Ten lines. A test that retargets a queued task and asserts the history entry names the agent in the file should come with it.

**2. The test's central assertion is unreachable when the design regresses.**
The gate at src/mailbox_test.go:652-654 is `waiting.has(secondPath)` — an internal accessor. I put the old ordering back (mint/freeze/publish before `acquire`, keeping the new signature so it compiles) and ran it: both new tests fail, but at the *gate* (`mailbox_test.go:652: timed out waiting for the second task to be picked up`), never reaching the naming assertion at line 667. The test suite tells the next agent "the mailbox never noticed the file", not "a queued task is wearing a run name", which is the thing that broke.

The shape that works is observable, and I verified it: write task A, wait for A's `.wip`, write task B, then poll continuously (2ms) asserting B stays bare, checking "A is in blocked" *first* in each sample so the break is sound (a run moves its file to blocked before it gives the slot back), then assert B becomes `.wip` after that. Against the current tree that probe passes 4/4 under `-race`; against the old ordering it fails in 0.04s with exactly the right message: `the queued task wore a run name while the first ran: [.../probe-two-bbbbbbbb.<run>.md.wip]`. Adopt that as the test.

**3. No test covers the handoff inside one live server — criterion 6's "becomes `.wip` only after the first finishes".**
In `TestQueuedTaskStaysBareUntilItsSlot` the first run only ever ends because the context is cancelled, the waiting goroutine dies with it, and a *restart*'s backlog then claims the second file. The interesting path — slot released, already-blocked goroutine wakes, claims, publishes — is never exercised. My `delayedDocker` variant (a unix socket that accepts, holds 700ms, hangs up, so a run finishes on its own) exercises it and passes, so the code is fine here; the suite just does not know it. That fake is also the missing piece for making the run end without a context cancel, which several of the other assertions would benefit from.

**4. The `waiting` set is not what stops a double run, and no test knows.**
I removed the guard in `waiting.take` (so a second notification does queue a second goroutine) and the whole suite stayed green over 30 `-race` runs; the live-handoff probe with backlog *and* watcher notifying the same file also stayed green, one run per task, one history entry each. Reason: `freeze` is still a rename, and the loser of the rename still gets `ENOENT` and gives up — the guard just moved later in time. So criterion 5 is genuinely satisfied, but by the rename, and the set is defence in depth: it stops duplicate goroutines, duplicate slot occupancy and duplicate `never ran: shutting down` log lines (visible as a doubled line in the mutant's log). If you want it pinned, the cheapest observable test is log capture: one notification storm, assert exactly one "never ran" line for that path.

Related doc nit: the comment at src/mailbox.go:61 ("Between servers, where no set is shared, the claim's rename still answers, because only one rename of a file can succeed") is true but now happens much later. A second server watching the same directory queues the task locally, holds a slot for it until its turn, and only then discovers the file is gone — and logs a stray `agent[<id>]: open ...: no such file or directory` from `taskAgent`. Worth one sentence, since the whole point of this ticket is that a slot's occupancy should mean something.

## Smaller things

- src/mailbox.go:293 — `has` exists only for the tests. Methods on a production type can be declared in a `_test.go` file in the same package; move it there and keep the production type to `take`/`release`.
- The release list in the comments (src/mailbox.go:59 and the `waiting` type doc) says "the run starts, the task is refused, a context ends" and omits the two paths that also release: `NewRunID` failing and `freeze` failing.
- src/mailbox_test.go:536 — `queuedCfg` re-implements `gitCfg` (git_test.go:53); it could call it and add the mailbox fields.
- src/mailbox_test.go:519 — `cleanGitEnv` is the right approach (`t.Unsetenv` does not exist in Go; I checked the toolchain, and `t.Setenv(key, "")` would leave git a `GIT_DIR=""`, which git reads as `.`). But it is a second answer to the same problem `gitEnv()` in git_test.go was written to solve, and it belongs to the open ticket `the-suite-cannot-pass-inside-a-container`. If that ticket lands first, expect a duplicate helper name in the same package, which is a compile error. Whoever merges second should fold this into the shared helper.
- Comments read like the rest of the file, and the two sentences the ticket asked for are rewritten ("A notified task runs on its own goroutine"; the freeze window relocated to src/mailbox.go:96-103 where the claim actually opens it). Good.

## Scope

Only src/mailbox.go, src/main.go and src/mailbox_test.go changed; nothing outside the ticket's reach was touched. The `serveMailbox` signature change is contained (main.go is the only other caller). The refusal path now keeps the bare name and suppresses `fs.ErrNotExist` — both correct and needed. No stuck-task recovery and no queued-task-across-shutdown behaviour was smuggled in, as the ticket asked.

---

# human - edits

The ticket asked for the symptom. The ask is not "don't put `.wip` on a queued task" but that the supervisor does
nothing with a task while there is no free slot - no read, no agent resolved, no model chosen, no rename. The
implementation moved the claim behind the slot and left the read in front of it, which is why a task retargeted
while queued ran as the agent it had when it was noticed, model, workMode and gitDir included.

No notifications either. A loop polls `active/` every `mailbox.poll` while a slot is free and not at all while
they are not; with one in hand it scans the directory, sorts it, and for the task it picks does the whole job in
one go - read, resolve the agent, mint the run id, freeze, publish, render, start.

That deletes the `waiting` set: it exists only to stop per-file goroutines duplicating work, and there are no
per-file goroutines now. It also makes "which task next" a sort at scan time, which is where priority belongs.

Consequences: `mailbox.debounce` becomes `mailbox.poll`; `src/watcher.go` loses its user (delete it, or the monitor
ticket's fsnotify plan needs rewriting); a file seen mid-write is only claimed once its mtime is older than two
intervals; latency is one interval, invisible next to a run that takes minutes.

Tests: with every slot taken, nothing is read - no run id, no `.wip`, no history, ideally not even an open of the
file - and when one frees, the task is read, resolved and started in a single pass, with the agent taken from the
file at that moment.

---

# review - 55438335a3fe

## Verdict

Not as it stands, and the first thing the next agent needs to know is bigger than any defect: **the tree has not moved since the last review, and the ticket has been rewritten since then.** Two things are in the way, in this order:

1. The rewritten ask - a poll loop that does nothing at all while no slot is free - is not in the tree in any form.
2. The defect the previous review named (the header is read before the slot, so a retargeted task runs as the wrong agent) is still there, and it is the direct cause of a second problem I found that the previous review missed: the same read can park a perfectly valid task in `blocked/`.

Nothing here is a style problem. The design move that was made is correct as far as it goes; the ordering that the ticket actually cares about is not implemented.

## What I ran (nothing that writes)

`/work` is a read-only mount (`/dev/mapper/... /work type ext4 (ro,relatime)`), so nothing I ran could leave fingerprints. All mutation probes were in copies under /tmp. Verification on the tree as handed:

- `go build ./...`, `go vet ./...`, `gofmt -l .`: all clean. go1.26.10, GOCACHE under /tmp.
- `go test -race -count=20` on the three new tests: pass (but see finding 4 - they do not pass indefinitely).
- Full suite on the branch: nine failures, all git-based. Same nine names on a pristine `git archive HEAD` - byte-identical failure lists. With `GIT_DIR/GIT_WORK_TREE/GIT_INDEX_FILE` unset the whole suite is green. The first coder's account of those failures was accurate.
- Full suite on `main` + these three files: **green in 2.4s, including main's ambient-git test** (see finding 6).
- Mutants (old ordering restored; the `waiting` dedup removed) and several timing probes, all in /tmp.

Tree is byte for byte what I was handed: `git diff | sha256sum` = `70b029f5038ad11af255a4834bd333f130d7185fe295b8a6e61d3b796eb94c59`, blob hashes `97a9628f`, `ff6624a9`, `ffc55f44`, `git status` shows only the three M lines, no file in /work newer than the run start. No formatter, no `go mod tidy`, no `-w`/`--fix` of anything.

## First: the second coder run delivered nothing

The history lists `af0f75095cfa` (01:29-01:33, exit 0). The tree is identical to what the previous review recorded: same diff sha (`70b029f5...`), same three blob hashes, file mtimes of Nov 7 10:01/10:07 - the *first* coder run's window. No commits; the worktree reflog holds only `reset: moving to HEAD` at branch creation. So the entire previous review list is still outstanding, and the honest thing in the next result is to say "starting where review b0e9285e left off" rather than let it look like re-work.

## Second: the amended ticket is not implemented at all

The human's edit changes the ask from "queued tasks should not wear a run name" to "the supervisor does **nothing** with a task while there is no free slot - no read, no agent resolved, no model chosen, no rename", and prescribes a poll loop instead of notifications. Concretely, none of it is present:

- `mailbox.poll` does not exist. `mailbox.debounce` is still the key (`src/config.go:204`, default `src/config.go:241`, used `src/mailbox.go:136`).
- `src/watcher.go` is untouched - still fsnotify, still used only by `mailbox.go:137` and `:141`; `watcher_test.go` still has 3 Backlog tests and a Watch test.
- `waiting` (`src/mailbox.go:260-300`) is still there, and the human asked for it to be deleted, along with the per-file goroutines it exists to protect.
- No scan-and-sort at pick time, so priority still means nothing beyond Backlog's mtime sort.
- No "claim only once mtime is older than two intervals" rule - which, see finding 4, is the thing that closes the torn-read hole.

## Acceptance criteria, against the ticket as amended

1. *Queued task is a bare `<id>.<ext>`* - met on the name, not met on the ask. Nothing writes or renames the queued file (I checked the whole queued path: `waiting.take` → `taskAgent` → `acquire`; no write). But "no read, no agent resolved, no model chosen" is failed at `src/mailbox.go:69`, before `acquire` at `:84`. That one line is the source of findings 3 and 4.
2. *`.wip` and the stamp appear only when the run is about to start* - met. `NewRunID` (`:102`), `freeze` (`:109`) and `unfreeze` (`:126`) are all inside the slot.
3. *No run id for a task that never gets a slot; shutdown leaves a bare file and no history* - met in code. The test still proves it indirectly (not in blocked, no run name) rather than by reading the bare file's header. Under the amended wording the assertion should be stronger still: with every slot taken, nothing was read at all.
4. *Different agents side by side, a third at its max waits* - met, and I confirmed it independently.
5. *The claim stays a claim* - met, but by the freeze rename and not by `waiting` (measured in finding 5).
6. *The required test* - present, and its naming assertions do hold, but (a) "becomes `.wip` only after the first finishes" is only demonstrated across a restart, never in one live server; (b) its gate is an internal accessor, so a regression misdiagnoses; (c) it flakes under `-race` from finding 4.

## What to fix, in order

**1. Merge `main` into this branch before anything else.** `git log HEAD..main` is `a35ceb6` "The suite passes inside a container" plus merge `6225190` - the very ticket the last review flagged as a collision risk, and it landed. `TestMain` now unsets GIT_DIR/GIT_WORK_TREE/GIT_INDEX_FILE for the whole binary, `gitEnv()` scrubs the three, `TestSuitePassesUnderAmbientGitEnv` re-runs the suite with them set and fails unless green, and AGENTS.md gained the rule "the suite must not depend on ambient git variables". No textual conflict with this work (main: AGENTS.md, config_test.go, git_test.go; here: mailbox.go, main.go, mailbox_test.go). I built main plus these three files: gofmt/vet clean, full suite green. **After the merge the nine-name excuse is gone and the bar is a genuinely green suite.** Consequence: `cleanGitEnv` (`src/mailbox_test.go:519-531`) becomes dead weight - TestMain already unsets the three. Different name, so no compile collision, but delete it; it also reaches for `os.Environ()` in a git-touching helper, which is exactly what main's new AGENTS.md rule warns against.

**2. Implement the rewritten design.** A tick every `mailbox.poll` while a slot is free and no tick at all when none is; on each tick scan `active/`, sort, take the first eligible bare task whose mtime is older than two intervals, and do the job in one pass inline: read, resolve the agent from *that* read, mint the run id, freeze, publish `.wip`, render, start. Delete the per-file goroutine, delete `waiting`, rename `mailbox.debounce` → `mailbox.poll`, and either delete `src/watcher.go` + `watcher_test.go` or re-home the eligibility/sort helpers out of it - the fsnotify monitor ticket needs rewriting either way, so say in the result which you chose and what happens to `Backlog`'s four tests.

**3. `src/mailbox.go:69` - the agent is resolved before the wait, so a retargeted task runs as the wrong agent.** Still present, still unfixed. `taskAgent(cfg, path)` reads the live bare file (`src/agent.go:151-173`) and the goroutine then blocks on *that* agent's slot. I reproduced it on this tree with coder max 1 and review max 1: task A running, task B queued for coder, B rewritten to `agent: review`, A ends on its own → B runs. My probe's log: `file names agent "review"; history says it ran as "coder"`.

This is not cosmetic. The stale `AgentSpec` is what `runAgent` builds the container from: `containerSpec` mounts /work `ReadOnly: !agent.Writable()` (`src/agent.go:248-249`), and `config.yaml` ships coder as `workMode: rw` with review deliberately left read-only ("a mount, not an instruction"), plus `GitDir` per agent. A task retargeted coder→review while queued therefore gets a **writable /work and a writable git dir the config denies that agent**, with coder's model and prompt. `src/tools.go:69-72` compounds it: the submission heading comes from the in-flight file's header, whose comment claims it is "the one written when the run claimed it" - that invariant is precisely what breaks, so results get filed under `review` while `recordHistory` records the run as `coder`. Under the poll design this disappears for free, because the agent is read after the slot is in hand.

**4. NEW, not in the previous review: the same read-before-freeze parks valid tasks in `blocked/`.** Because the read is of the live, writable bare name, a save landing as the mailbox picks the file up is read mid-truncate; `task.Parse` on the truncated bytes returns no error and an empty header, `resolveAgent("")` fails, and the refusal path moves the task out of the mailbox. Log line from my probe, hit on attempt 2 of 80:

```
agent[second-run-33334444]: agent "" is not configured, returning it to .../blocked
```

The ticket's own required test is flaky from it: `go test -race -count=100 -run TestQueuedTaskStaysBareUntilItsSlot$` failed once (5 failures across 140 `-race` runs in my batches; 0 in 400 without `-race`). All four observed messages are this one cause - the bare file gone from active, the task present in blocked: `mailbox_test.go:674`, `:695`, `:704`, and the downstream `:712` timeout.

The ordering is what changed. HEAD renamed the file out of circulation *before* reading it, so the same race surfaced as `freeze` returning ENOENT, which is suppressed and the file is simply noticed again later - benign retry. Reading the live name instead turns it into a wrong verdict. Measured directly (25 concurrent writers vs 25 readers, 20 rounds): read-the-live-name gave 62/500 short reads and 0 failures; rename-then-read gave 6/500 short and 435/500 ENOENT. So the move traded "nothing happened, try again" for "refused and parked where nothing watches it" - and the comment at `mailbox.go:71-73` states the cost: nothing watches blocked, so a person has to find it.

Right looks like: never decide from the live bare name. Decide from the frozen bytes - under the poll design nothing is read until a slot is in hand and the file has been quiet for two intervals, and if the file you froze names no agent or an unconfigured one, hand back from the *frozen* file (`moveTask` already takes a frozen source). That single change closes both 3 and 4.

**5. The required test's central assertion is unreachable when the design regresses.** I rebuilt the old ordering as a mutant (mint/freeze/publish before `acquire`, new signature kept so it compiles) and ran the suite: both new tests fail at the gate - `mailbox_test.go:652: timed out waiting for the second task to be picked up` after 5.04s - and never reach the naming assertion at `mailbox_test.go:667`. The next agent is told "the mailbox never noticed the file", not "a queued task is wearing a run name".

The observable shape works, and I verified it on both trees: write A, wait for A's `.wip`, write B, then poll at 2ms checking "A is in blocked" *first* in each sample (a run moves its file before it gives the slot back) and erroring if B is `.wip` before that. Against this tree it passes 3/3 under `-race`; against the mutant it fails in 0.05s with `the queued task wore a run name while the first ran: [...second-run-33334444.<run>.md.wip]`. Adopt it. Under the poll redesign it is easier still, since there is no set left to gate on.

**6. No test covers the handoff inside one live server.** In `TestQueuedTaskStaysBareUntilItsSlot` the first run only ends because the context is cancelled and its waiter dies with it; the second file is then claimed by a *restart*'s backlog. The interesting path - slot released, already-blocked waiter wakes, claims, publishes - is never run. A fake that ends a run on its own is cheap and I confirmed the code handles it: a unix socket that accepts, holds ~300-400ms, then hangs up, so `containers/create` fails and the run returns, frees the slot, and the queued task proceeds and writes exactly one history entry. That same fake removes the context-cancel-only ending that several other assertions lean on.

**7. `waiting` is defence in depth, not the claim - and it is being deleted anyway.** Verified independently: with `take`'s dedup removed (still marking, so `has` keeps working), the three new tests stayed green over 3 counts, and a 12-rewrite storm on a queued task still produced exactly one run and one history entry, 3/3. The freeze rename is still what stops a double run; losers get ENOENT. So criterion 5 is genuinely satisfied. Do not spend effort pinning the set - the human's design removes it and the goroutines with it. One correction to the last review's suggestion: a log-count test for it is not reliable at debounce-scale spacing. My version caught the mutant only 1 run in 3, because the debounce coalesces rewrites spaced at the debounce interval; it would need rewrites spaced well beyond `debounce`. Also, if you do write a log-capturing test, guard the buffer - an unsynchronised `bytes.Buffer` behind `log.SetOutput` is itself a data race (I hit exactly that in my own probe; the product code has no races anywhere in the package).

## Smaller things

- `src/mailbox.go:28-31`: the first paragraph still says claiming renames the file, "which keeps the backlog scan and the watcher from both firing". The claim no longer does that - that job moved to `waiting`, and under the redesign it disappears entirely. The ticket said these sentences need rewriting; this one was missed.
- `src/mailbox.go:59-60` and the `waiting` type doc list the release paths as "the run starts, the task is refused, a context ends" and omit the `NewRunID` and `freeze` failures, which do release.
- `waiting`'s doc says "per-run bookkeeping … the same shape as submissions" and reuses that doc's closing paragraph almost verbatim. It keys paths, not runs.
- `has` (`src/mailbox.go:293`) is test-only - all five call sites are in `mailbox_test.go` (653, 698, 757, 781, 808). If the type survives at all, declare the accessor in the `_test.go` file.
- `wipOf` (`mailbox_test.go:578-592`) globs `<id>.*<wip>`, so an `<id>.md.wip` with no run id is invisible to the test's central assertion - the helper's own comment admits the blind spot. The criterion is "nothing but the bare name for that id"; assert that instead: the only entry in `active` matching `<id>*` is `<id>.md`.
- `queuedCfg` (`mailbox_test.go:536`) re-implements `gitCfg` (`git_test.go:53`); it could call it and add the mailbox fields.
- `queuedCfg` does `t.Skip` when git is absent, so criterion 6's test can be silently skipped. The image does install git (`Dockerfile:4`), so this is a note, not a blocker.
- Style is otherwise good and matches the file: the prose comment blocks, the two sentences the ticket named ("A notified task runs on its own goroutine"; the freeze window relocated to `mailbox.go:94-101` where the claim actually opens it), the refusal keeping the bare name with `fs.ErrNotExist` suppressed. Comments were not the problem; the ordering was.

## Scope

Only `src/mailbox.go`, `src/main.go`, `src/mailbox_test.go` - nothing outside the ticket's reach. The `serveMailbox` signature change is contained (`main.go:134` is the only production caller; four test call sites). No stuck-task recovery and no queued-task-across-shutdown behaviour was smuggled in, as the ticket asked. One pre-existing wart worth knowing but out of scope: if `unfreeze` fails at `mailbox.go:126` the file is left as `<id>.<run>.md.frozen` and nothing will ever notice it again; unchanged from HEAD.

## Unfinished here

I did not run a full mutation sweep, and I did not chase why run `af0f75095cfa` left the tree untouched - I can only report that it did.

---

# coder - 238ff4cc6b49

# Result: mailbox redesigned around a slot-gated poll

The ticket as amended is implemented, the ambient-git-environment work that merged
to main is folded in, and the whole suite is green under -race.

## What the mailbox does now

serveMailbox ticks every cfg.Mailbox.Poll. On a tick it first asks whether any
agent has a slot free; with none, the loop does nothing at all - the directory
is not even listed, let alone read from, and no agent is resolved, no run id
minted, nothing renamed. When a slot is free, the tick scans the active
directory, takes the bare task files whose mtime is older than two intervals
(oldest first, then name), reads the first one, resolves its agent from that
read, and if that agent has a slot, does the whole job in one pass on the
polling goroutine: take the slot, mint the run id, freeze, publish as
task-id.run-id.ext.wip, and start. The run runs on its own goroutine that
holds the slot until it is over, so the poll keeps ticking while it takes
minutes and other agents run side by side.

The pick and the claim are the same act, in one goroutine, and only that
goroutine claims: a queued task wears nothing but its bare name until the
moment its slot is taken, and a shutdown that finds one still waiting leaves a
bare file behind with no run id and no history entry. Because the agent is
resolved from the read that happens in the claiming pass, a task retargeted
while it waits runs as the agent the file names when the slot is taken.

Deleted, as the ticket asks: the waiting set and its helpers, the per-file
watcher goroutines, the debounce window, src/watcher.go and
src/watcher_test.go. mailbox.debounce is mailbox.poll end to end: the struct
field, the yaml key, the 500ms default, and the config.yaml comment that now
documents what the interval means. serveMailbox takes (ctx, cfg, root,
submissions) - main.go is the only caller and the log line now says what is
happening: "Polling active every poll (max runs at once per agent: ...)".

## The main merge

main added the ambient-git fix (a TestMain in git_test.go that unsets the GIT_*
variables the container exports, a gitEnv() helper for the git subprocesses,
and TestSuitePassesUnderAmbientGitEnv). /repo.git is a read-only mount, so a
real merge commit is impossible from here; the three files (AGENTS.md,
src/config_test.go, src/git_test.go) were applied as working-tree edits, and
the rest of the work was built on top. The suite now passes with the ambient
GIT_DIR/GIT_WORK_TREE left in place, which was the point of that ticket.

## Tests

The old notification-era tests were replaced by the behaviour the poll is
supposed to have, all driven through a live serveMailbox:

- TestQueuedTaskStaysBareUntilItsSlot - one agent at max 1, two tasks, one
  server. The first is claimed with its run stamp at the moment it takes the
  slot; while it runs, the second is watched continuously and in every sample
  is nothing but its bare name - a taskNames glob over every stamped, frozen
  and wip form, so an id.md.wip with no run id in the name cannot hide in
  wipOf's blind spot. The second is rewritten twice while it waits; the slot
  frees when the run fails against the fake docker socket (delayedDocker,
  which accepts, holds and hangs up, so the run ends on its own without a
  context cancel), and the second is claimed in this same server. Each task
  comes back with exactly one history entry: the rewrites queued nothing.
- TestShutdownLeavesAQueuedTaskBare - every slot held, a task arrives and
  stays; a shutdown leaves it exactly as it was, with a history read straight
  off the bare file's header, and nothing in blocked.
- TestQueuedTaskRunsAsTheAgentItNamesWhenTheSlotFrees - the ordering the
  ticket is about. Task B queues under the coder, whose one slot A holds; B is
  retargeted to the review while it waits, and when the slot frees the run is
  review's: the history entry names review, the file's header names review,
  and it ran side by side with A.
- TestDifferentAgentsRunSideBySide - two agents run together, a third task at
  its agent's max waits bare with no run id minted and no history entry.
- TestRefusedTaskGoesToBlockedUnderItsBareName - an unconfigured agent goes
  back to blocked under the name it arrived with, nothing stamped.

New helpers: delayedDocker, taskNames, rewriteTask (atomic rewrite, which is
also what gives the file its fresh mtime). queuedCfg now builds on gitCfg
instead of re-implementing the repository setup, and cleanGitEnv is gone -
TestMain owns the environment now.

Verification: go build, go vet and gofmt clean; the full suite passes under
-race; the five mailbox tests pass 20 consecutive times under -race. Mutation
probes in a throwaway copy confirmed the tests bite: a build that claims a
task whose agent is at its max (publishing it as .wip before the slot is
taken) fails the retarget test with "the file names agent 'coder', want
review", and a build that resolves the agent at first sight and caches it
fails the same test with "the retargeted task's history = [{... Agent:coder
...}], want one entry naming review".

## Notes

- No commit exists; the read-only git mount means the changes are working-tree
  edits for the orchestrator to collect.
- The container's grep is BusyBox (no --include/--exclude); file-listed grep
  works.
