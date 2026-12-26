---
id: status-shows-the-mailbox-at-a-glance-18281fba
agent: commit
priority: 3
history:
  - {run: 2268990f3eec, agent: coder, start: "2026-11-14T08:07:28.893410294Z", end: "2026-11-14T12:07:29.333783611Z",
    exit: 143, timeout: 4h0m0s}
  - {run: e787bc11a6c6, agent: coder, start: "2026-11-14T17:21:26.348412739Z", end: "2026-11-14T17:22:14.943506582Z",
    exit: 143, cancelled: true}
  - {run: 53d4c1bb1057, agent: coder, start: "2026-11-15T15:46:46.737747717Z", end: "2026-11-15T15:47:26.545382117Z",
    exit: 143, cancelled: true}
  - {run: 3c75d3b1b77b, agent: coder, start: "2026-11-15T18:27:47.547816855Z", end: "2026-11-15T19:19:20.272908098Z",
    exit: 143, cancelled: true}
  - {run: 8d6faea5562a, agent: coder, start: "2026-11-15T20:15:50.276786471Z", end: "2026-11-15T20:42:30.09750851Z",
    exit: 0}
  - {run: b689deec39d6, agent: review, start: "2026-11-15T22:30:45.854317526Z", end: "2026-11-15T22:30:55.975456758Z",
    exit: 143, cancelled: true}
  - {run: 07896f1bafa1, agent: review, start: "2026-11-16T21:47:34.624931092Z", end: "2026-11-16T22:02:24.436550644Z",
    exit: 0}
  - {run: a3df5d3eee69, agent: coder, start: "2026-11-16T22:25:37.226702597Z", end: "2026-11-16T22:42:29.282293622Z",
    exit: 0}
  - {run: a2b68f144322, agent: coder, start: "2026-11-17T04:32:27.222728044Z", end: "2026-11-17T04:45:24.788907339Z",
    exit: 0}
  - {run: eb61da0eefb1, agent: review, start: "2026-11-17T04:52:41.156450741Z", end: "2026-11-17T05:18:51.646087305Z",
    exit: 0}
  - {run: c8aa3dbaa8be, agent: commit, start: "2026-11-17T05:18:58.479909495Z", end: "2026-11-17T05:28:29.668228353Z",
    exit: 0}
---
# status shows the mailbox at a glance

## Description

Answering "what is going on" takes five commands that have to be remembered: `ls tickets/active`, a
`docker ps` filtered by label, a `grep` over the server log, and a `stat` per run log. The program
already knows every one of those answers.

`orc.ai status` prints what is where, counted. `orc.ai status <bucket>` prints the tasks in one
bucket with the size and age of each one's newest log. It reads the mailbox directories and the
docker labels, starts nothing and writes nothing, so it answers with the server down.

## Acceptance criteria

- `orc.ai status` prints one line per non-empty bucket: the bucket, then a count, aligned so the
  counts read as a column.

  ```
  executing coder     2
  executing review    1
  queued              3
  waiting             1
  draft               6
  blocked             2
  complete           18
  ```

- The buckets are the states a task can be in, and each one means something different to a person:

  - `executing <agent>` - a container is running for it, one bucket per agent that has runs, so two
    coders and a reviewer read as two lines.
  - `queued` - claimed into `active/` and waiting for a slot on its agent.
  - `waiting` - held by a `depends-on` that is not satisfied yet.
  - `stuck` - a `.wip` in `active/` with no container behind it: a run that ended without the server
    recording it. It is the one bucket somebody has to act on.
  - `draft`, `blocked`, `complete` - a `.draft` in `blocked/`, a plain task file there, and one in
    `complete/`.

- `queued` and `waiting` are told apart, not guessed: both are bare `<id>.md` in `active/`, and the
  difference is whether the task's `depends-on` is satisfied, resolved through `task.Resolve` against
  `complete/` the way the claim path does it. A task can be both; it says `waiting` then, because a
  dependency is the longer wait.
- An empty bucket is not printed. If every bucket is empty, one line says so rather than nothing.
- `orc.ai status <bucket>` lists that bucket: id, agent, run id when there is one, the size of the
  task's newest log and when it was last written.

  ```
  login-crash-1a4b3c4d   coder   9a6ce4f1    412.3 KiB   2m ago
  fix-backup-5fb761e4    review  -            88.1 KiB   3h ago
  ```

  A task with no log shows `-` in both columns. `executing` lists every agent's runs with the agent
  named per line; `executing coder` narrows to one. For `waiting`, the dependency still unmet is
  named on the line, because "waiting" without the reason is only half an answer. A bucket that names
  nothing is refused, and the refusal lists the buckets that exist.
- Within a bucket the order is priority, then oldest first, then id, which is the order the mailbox
  would claim them in. `complete` is by id, since priority no longer means anything there.
- Sizes are one decimal and a human unit (`412.3 KiB`, `1.2 MiB`); ages are coarse (`2m ago`,
  `3h ago`, `4d ago`), because the question is the order of magnitude and not the byte.
- Nothing is written and nothing is started: no ticket moves, no history entry, no container, no
  request to the server. The mailbox directories and `docker ps` filtered by `managed-by=orc-ai` are
  the whole input.
- Exit status is 0 when it printed buckets - including an empty mailbox - and 1 when the named bucket
  does not exist. A `stuck` bucket does not change the exit status: reporting is not a failure.
- Tests drive it against a mailbox on disk and a label list supplied by the test: one task in each
  state, a `.wip` with no container, a task held by an unmet dependency, a task held by a satisfied
  one, an empty bucket left out, an unknown bucket refused, a task whose log is missing, an
  `executing` bucket across two agents, and the size and age formats.

## Plan

A command beside `task`, `approve`, `watch` and `complete` in the root package. It reads the three
mailbox directories with the same helpers the server uses - `task.IsTask`, `task.Stem`,
`task.Resolve` - and asks `docker.RunState` what is running, the way `watch` does, so there is no
second way to decide whether a run exists. The label list is behind a package variable like
`runContainer`, so a test supplies its own.

The newest log for a task is `agent.logDir/<id>/`, the directory `runLogPath` writes to: the file
with the latest modification time in it, which needs no guess about which agent ran last. Sizes and
ages are each one small function, tested on its own.

`waiting` costs one resolution per queued task, all against directory entries, so the command stays a
report and not a scan of logs.

---

# orc.ai (timeout) - 2268990f3eec

Timed out after 4h0m0s, the deadline agents.coder.timeout gives this agent's runs. The container was stopped with SIGTERM and, still running, killed 10s later, so the exit code the history records is the kill's rather than an answer.

Agent: coder
Run: 2268990f3eec
Log: /home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/coder-2268990f3eec.log

---

# orc.ai - a22ed14331a0

The host running the server went down while this review was in flight. The container exited 255 and
nothing it found reached the user. Its log:
/home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/review-a22ed14331a0.log


---

# orc.ai (cancel) - e787bc11a6c6

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: e787bc11a6c6
Log: /home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/coder-e787bc11a6c6.log

---

# orc.ai (cancel) - 53d4c1bb1057

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 53d4c1bb1057
Log: /home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/coder-53d4c1bb1057.log

---

# orc.ai (cancel) - 3c75d3b1b77b

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 3c75d3b1b77b
Log: /home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/coder-3c75d3b1b77b.log

---

# coder - 8d6faea5562a

## What was in the tree when this run started

Four earlier runs of this task had already left work here, uncommitted on branch `status-shows-the-mailbox-at-a-glance-18281fba`: `src/cmd_status.go` (577 lines), `src/cmd_status_test.go`, and a 4-line `src/main.go` change (usage line plus the `status` dispatch case). That work built, vetted, formatted and tested clean. So this run was a review-and-complete pass against the acceptance criteria, not a rewrite: I read every criterion back against the code, ran the command for real, closed the gaps I found, and added tests for the branches nothing pinned.

## The command as it now stands

`src/cmd_status.go`, dispatched from `src/main.go` beside `task`, `approve`, `watch` and `complete`.

- `orc.ai status` prints one line per non-empty bucket: label padded to the longest label plus three, count right-justified in a column. Order: the `executing <agent>` lines sorted by agent, then `queued`, `waiting`, `stuck`, `draft`, `blocked`, `complete`. An empty mailbox prints `mailbox is empty` rather than nothing.
- `queued` and `waiting` are told apart by `dependencyMatches`/`unmetIDs` from `mailbox.go`, the same two helpers the claim path's `dependencyGate` uses, so the resolution is `task.Resolve` over active/blocked/complete with "finished" meaning "in `complete/`" and a reference matching nothing holds the task to no one. Any unmet id says `waiting`.
- `stuck` is a `.wip` in `active/` with no container behind it (or no run id in its name to ask about), and it never changes the exit status.
- The agent on an `executing` line is the container's `ai.orc.agent` label, falling back to the file's header.
- `orc.ai status <bucket>` lists id, agent, run id, newest-log size and age, `-` in both log columns where there is no log; `executing` names the agent per line and `executing <agent>` narrows it; `waiting` appends `waiting on <ids>`. A bucket that names nothing, whether misspelt, an agent with no runs, or a state no task is in, is refused with exit 1 and the refusal lists the buckets that do exist.
- Order within a bucket is priority, then oldest mtime, then id; `complete` is by id.
- The newest log is the latest-mtime file in `<agent.logDir>/<task id>/`, the directory `runLogPath` writes to, so no guess is made about which agent ran last.
- `statusRunState` is `docker.RunState` behind a package variable, like `listTaskRuns`, so a test supplies the label answer and no daemon is needed.
- Exit codes: 0 printed, including an empty mailbox; 1 the named bucket names nothing; 2 usage.

## What this run changed

1. `printSummary` count column was hard-coded two wide, so a bucket of 100 or more pushed its count one column past every other line. It is now the wider of two and the widest count, which leaves every documented example byte-identical and keeps `complete 103` in line with the rest. Pinned by `TestStatusKeepsTheCountColumnAlignedPastTwoDigits`.
2. The `mailboxFiles` fingerprint, which is how the suite proves the report writes nothing, carried only file names. It now carries size and mtime too, so "wrote nothing" also means "did not touch".
3. Seven tests added for behavior nothing pinned: a `.wip` whose name carries no run id is stuck and the daemon is not asked at all; the report never creates the log directory it reads (a task with no log is answered with dashes, not with an empty directory); `agent.logDir` unset gives `-` in both columns and still exits 0; `draft` and `blocked` listings; a task file whose frontmatter will not parse is still counted, at the settled priority with `-` for its agent; the newest log across two agents is the latest mtime whoever wrote it; a mailbox whose directories do not exist is an empty one, exit 0, and naming a bucket there is the empty-mailbox refusal. `TestHumanSize`/`TestHumanAge` moved below the behavior tests and the file's header comment now lists what is covered.

## Verification

Run from `src/`, all four gates clean: `go build ./...`, `go vet ./...`, `gofmt -l .` prints nothing, `go test ./...` ok. Also `go test -race ./...` (61s) ok, and the suite passes under exported `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE`. The `/work` mount is writable; the only file-rewriting command I needed was `gofmt -w src/cmd_status_test.go`.

- `cmd_status_test.go` holds 21 tests. Statement coverage of `cmd_status.go`: 100% everywhere except `runStatus` at 0% (the flag-and-exit shell; `runTask`, `runApprove`, `watchCommand` and `runComplete` are all 0% too), `statusReport` 92%, `scanMailbox` 96%, `readTaskEntries` 92%, `taskFromEntry` 90%, `newestLog` 86%, `humanSize` 90%, `humanAge` 86%, the rest being unreadable-entry and oversize arms.
- The acceptance-criteria summary example, counts 2/1/3/1/6/2/18 and all, reproduces character for character. I checked that in a scratch copy of the tree because it needs a container answer per run; that copy is gone, but `TestStatusCountsEveryNonEmptyBucket` and `TestStatusCountsRunsPerAgentNotPerTask` pin the same shape and exact text.
- Real CLI smoke run against a synthetic mailbox with no docker daemon present: summary aligned, `stuck` line read `fix-backup-5fb761e4  coder  0badf00d3344  412.0 KiB  17m ago`, a waiting line read `waiting-task-5555eeee  review  -  -  -  waiting on held-ticket-2222bbbb`, an unknown bucket refused with the existing buckets listed, a pattern dependency naming a task that does not exist held nothing, exit codes came out 0 for buckets, 1 for the unknown bucket and for `executing coder` with no runs, 2 for too many arguments, and the mailbox was left byte for byte as it was with no log directory invented.

## Judgement calls the next agent should know about

- The prose says the input is `docker ps` filtered by `managed-by=orc-ai`; the plan says ask `docker.RunState` the way `watch` does so there is no second way to decide whether a run exists. The code does the latter: one query per `.wip` file, labelled `ai.orc.run`, and it counts a returned container as executing without inspecting its state. That is exactly `watch`'s reading, and `RunContainer` removes its container on exit, so a stopped-but-lingering container is the only way that differs from "running". Deliberate, not an oversight.
- When the daemon cannot be reached the runs the mailbox says are in flight are reported `stuck`, with the reason said once on stderr however many runs it leaves, and the exit status stays 0. `stuck` is the bucket somebody acts on, and a `.wip` is the fact either way.
- Status uses `dependencyMatches` and `unmetIDs` but not `dependencyGate`'s cycle check, so a ticket that depends on itself or sits in a cycle reads as `waiting`. A report has nothing to refuse; the claim path still refuses it and returns it to `blocked/`.
- A `.frozen` in `active/` is mid-claim and counts as queued or waiting. A `.log` or any non-task file in a mailbox directory is in no bucket. `.wip` and `.frozen` in `blocked/` and `complete/` are not counted, because `moveTask` always lands a file there under its plain name.
- A task file that will not parse is still counted, at the priority a missing one settles to, with `-` for the agent, rather than disappearing from the glance.
- Sizes below 1 KiB print as whole bytes (`3 B`); the one decimal applies from KiB up, which is where it carries information.

## Left alone

`main.go` carries only the usage line and the `status` case, which returns so `status` exits through its own code. Pre-existing and unrelated: its `case "approve":` has no `return`, unlike the neighbouring cases, and there is a commit on another branch (b3b29bd) that fixes it; I did not touch it.

Nothing is committed. The tree holds `src/cmd_status.go` and `src/cmd_status_test.go` untracked and `src/main.go` modified, ready for the commit agent.

---

# orc.ai (cancel) - b689deec39d6

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: review
Run: b689deec39d6
Log: /home/cfrench/src/orc.ai/logs/status-shows-the-mailbox-at-a-glance-18281fba/review-b689deec39d6.log

---

# review - 07896f1bafa1

## Verdict

**One thing is in the way, and it is the bucket the ticket says somebody has to act on.** A `.wip` whose container has *exited but was never removed* is counted `executing`, and `status` will never call it `stuck`. Everything else I could check, checks: the acceptance criteria hold one by one, the four gates are clean, the tests do what the submission says they do, and the file is written in this codebase's voice. Fix the container-state arm in `activeInFlight` (with a test, since nothing today pins container state at all) and I would take it.

The `/work` mount is read-only here, so the tree cannot carry my fingerprints: `git status` still shows exactly `M src/main.go`, `?? src/cmd_status.go`, `?? src/cmd_status_test.go`, and the three files md5 `4adc3c8a…`, `ce47b144…`, `8f526812…`. All experiments ran in a scratch copy at `/tmp/scratch`, which is deleted with this container.

## 1. Does it do what the ticket asked

Criterion by criterion, against `src/cmd_status.go` (577 lines) and the `main.go` diff (usage line + `case "status": runStatus(rest); return`, nothing else).

| Criterion | Result |
|---|---|
| Summary: one line per non-empty bucket, count aligned as a column | Yes. `printSummary` pads the label to longest+3 and right-justifies the count in the wider of two and the widest count. I reproduced the ticket's example byte for byte in a scratch copy (2 coder runs, 1 review run, 3 queued, 1 waiting, 6 draft, 2 blocked, 18 complete): all seven lines matched, including `complete           18`. |
| Bucket set: `executing <agent>`, `queued`, `waiting`, `stuck`, `draft`, `blocked`, `complete` | Yes, in that order, `executing` lines sorted by agent (`summaryOrder`, `sortedExecAgents`). |
| `executing <agent>` per agent, two coders + a reviewer read as two lines | Yes, keyed on the container's `ai.orc.agent` label, falling back to the header. `TestStatusCountsRunsPerAgentNotPerTask` pins it. |
| `queued` vs `waiting` told apart through `task.Resolve`, not guessed | Yes: `activeQueued` → `dependencyMatches`/`unmetIDs` (mailbox.go:300, 317), the same two helpers behind the claim path's `dependencyGate`. Both → `waiting`. I confirmed a reference matching nothing holds to no one → `queued`, which is the claim path's reading too. |
| Empty bucket not printed; empty mailbox says so in one line | Yes: `mailbox is empty`, exit 0. Also covered for a mailbox whose directories do not exist. |
| `status <bucket>`: id, agent, run id, newest-log size, age | Yes, plus `-` in both log columns with no log. Scratch run gave `run0-00000000  coder  aaaaaaaaaaaa  412.3 KiB  2m ago` and `…  -  -` beside it. |
| `executing` lists every agent, agent named per line; `executing coder` narrows | Yes. |
| `waiting` names the unmet dependency | Yes: `waiting-22222222  coder  -  -  -  waiting on heldby-11111111`. |
| Bucket that names nothing refused, listing the buckets that exist | Yes, exit 1, including a misspelt name, an agent with no runs, and a state holding nothing — which is what the ticket's "a bucket that names nothing is refused" asks for. |
| Order: priority, oldest, id; `complete` by id | Yes (`byClaimOrder`, `byID`), pinned by `TestStatusOrdersByClaimOrder`. |
| Sizes one decimal + human unit; ages coarse | Yes. Note: under 1 KiB it prints whole bytes (`3 B`), not one decimal. Defensible and documented; the one decimal is meaningless below a KiB. |
| Writes nothing, starts nothing, never asks the server | Yes. `cmd_status.go` contains no `MkdirAll`/`WriteFile`/`Rename`/`Remove`, no `net/http`, no `runContainer`/`stopRun`; `loadConfig` creates nothing either (config.go only `filepath.Abs`). `mailboxFiles` fingerprints name+size+mtime over the mailbox *and* the log dir — and because directory mtimes are in the fingerprint, a file written inside an existing log subdir would be caught too. `TestStatusCreatesNoLogDirectory` asserts the log dir is still `fs.ErrNotExist`. |
| Exit 0 printed (incl. empty), 1 unknown bucket, `stuck` does not change it | Yes; 2 for usage. |
| Tests: mailbox on disk + label answer from the test, all the listed cases | Yes — one task per state, `.wip` with no container, unmet dep, satisfied dep, empty bucket out, unknown refused, missing log, `executing` across two agents, size/age formats. 21 tests, all present. |

Deviations I checked and accept: the input is one `docker.RunState` query per `.wip` (labelled `ai.orc.run`) rather than one `docker ps` filtered by `managed-by=orc-ai`. The plan explicitly chooses this ("so there is no second way to decide whether a run exists"), and `runContainer`/`listTaskRuns` set the precedent for a stubbed package var. Note the cost: `docker.listByLabel` dials a fresh client per call, so N runs is N round trips — irrelevant at `agent.max` 2. Also accepted: full 12-hex run ids where the ticket's example shows 8 (every other command prints the full id; the criterion says "run id"), and a self-dependent/cyclic ticket reading `waiting` where the claim path refuses it (a report has nothing to refuse; it is documented).

## 2. Is it correct

Gates, run from `src/` (module cache and `GOCACHE` are outside the tree, so nothing was written to `/work`):

- `go build ./...` — ok (18.7s cold, it downloads to `/tmp/go/pkg/mod`).
- `go vet ./...` — silent, exit 0.
- `gofmt -l .` — silent, exit 0.
- `go test ./...` — ok, 59.3s, all three packages.
- `go test -race -run 'Status|Human'` — ok, no race on the `statusRunState` package var (no test in this package uses `t.Parallel`).
- Status tests pass with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` exported, per the AGENTS.md rule; nothing in the new code shells out to git.
- Coverage per function matches the submission's claim: 100% except `runStatus` 0% (the flag-and-exit shell, same as `runTask`/`runApprove`/`watchCommand`/`runComplete`), `statusReport` 92.3%, `scanMailbox` 96.2%, `readTaskEntries` 91.7%, `taskFromEntry` 90%, `newestLog` 86.4%, `humanSize` 90%, `humanAge` 85.7%.

Scope: nothing outside the ticket was touched. The `main.go` diff is 4 lines. The pre-existing `case "approve":` missing its `return` was correctly left alone.

### The one real defect

**`src/cmd_status.go:285-305`, `activeInFlight`: a container is counted as executing without looking at its state.** `docker.RunState` lists with `All: true` (docker/docker.go:205 → `listByLabel`), so it answers with exited containers too, and the `default:` arm treats any non-nil answer as in flight. I drove it: a `.wip` whose run's container reports `State: "exited", Status: "Exited (137) 3 hours ago"` produced `executing coder    1` and no `stuck` line at all.

Why this matters rather than being pedantry:

- The ticket's own words are "a container **is running** for it" for `executing`, and `stuck` is "a `.wip` in `active/` with no container behind it: a run that ended without the server recording it". An exited container left by a dead supervisor is that sentence exactly.
- `RunContainer` removes its container on exit, but the removal happens in the server process that started it. Kill the server mid-run — a SIGKILL, a host crash, a daemon restart without live-restore — and the container finishes and stays in the daemon, labelled, forever, until someone prunes. `status` then reports the task as executing, indefinitely, and the one bucket somebody acts on reads empty. This ticket's own history is the demo: the host went down under review run a22ed14331a0, and three coder runs here were stopped with SIGTERM.
- The stated input is `docker ps`, which lists running containers unless you say `-a`.

Right shape: an arm between `info == nil` and `default` that treats a container Docker does not report as running as no container behind it — stuck, with the reason said once on stderr the way the daemon refusal is said at cmd_status.go:292-298, so the person learns why a `.wip` the daemon can see is being called ended. Say in the comment which states are accepted and why: `RunInfo.State` is documented as `created, running, exited, …` (docker/docker.go:186-190), and `created` (start in progress) is the one arguable case — if you keep `created` as executing, write that down rather than leaving it to the reader.

**And add the test**, because nothing in the suite would notice either way: every stubbed `docker.RunInfo` in `cmd_status_test.go` leaves `State` empty, so the field is currently inert in these tests. One case `State: "running"` → executing, one `State: "exited"` → stuck, both through the summary.

### Smaller things, in the order I would fix them

1. **An executing task with no agent name anywhere gets a truncated-looking label.** `cmd_status.go:301-305` keys the bucket map on `t.agent`, which is `""` when the container has no `ai.orc.agent` label and the header has no `agent:`. I confirmed the summary then prints `"executing     1"` — a label that reads as if it got cut off — and the refusal list emits the uncopyable entry `executing `. The listing path already handles this absence with `orDash`. Give the nameless bucket something that reads as a name (say `executing unknown`), or dash it in both places and teach `named` the same spelling; either way don't emit a label that is `executing ` plus nothing.
2. **Two alignment mechanisms in one file.** The summary hand-rolls padding with `%-*s`/`%*s` and the bucket listing uses `text/tabwriter` (the first use of tabwriter in this package — everything else formats lines with `fmt.Fprintf`). Both produce the output the ticket asked for, so this is a taste note, not a defect; if you touch it, make the listing's last column (`waiting on …`) deliberately unaligned rather than tabwriter-padded, since tabwriter pads it as a column and it is a sentence, not a field.
3. **`humanSize` stops at EiB**, so 1.15e18 renders `1024.0 EiB`. Irrelevant for run logs; noted only so nobody "fixes" it into a bug.
4. `humanAge` under a minute is `0m ago` and negatives clamp there. Correct and coarse as asked; a log written in the future by a skewed clock reads `0m ago` rather than lying.

## 3. Is it written the way this code is written

Yes, and unusually closely. `runStatus` mirrors `runComplete` (help short-circuit before config load, `flag.NewFlagSet(..., flag.ExitOnError)`, `fs.Usage`, `os.Exit(code)` from the report's own return). The package-var-behind-a-real-call idiom matches `runContainer` and `listTaskRuns`. `sort.Strings` and `slices.SortFunc` are both what mailbox.go and config.go already use. The claim-order comparator is a deliberate copy of mailbox.go:192-205 with the tie-break on id instead of path, which is what the ticket asked for and is the same order within a bucket since the shapes match. Doc comments carry the house's "why, and what the alternative would have said" style throughout — `stuck` being "the one bucket somebody has to act on", "waiting without the reason is only half an answer".

The judgement-calls section of the previous submission is honest and did the reviewer's job for me on three of the four things I would have questioned (daemon unreachable → stuck with a one-time stderr reason, no cycle check, `.frozen` counting as queued) — each of those I re-derived from the code and agree. The one call in that list I do not agree with is the "no second way to decide whether a run exists" reading, above: `watch` uses a container's presence to mean "keep polling, output may still be arriving", while `status` uses it to name the runs nobody recorded. Same query, different question, and here the question needs the state.

## What the next agent needs

1. Add the container-state arm at `cmd_status.go:285-305`, with the reason said once on stderr, and the two tests (running → executing, exited → stuck).
2. Name the nameless executing bucket instead of printing `executing ` (cmd_status.go:301-305).
3. Re-run the four gates plus `-race`; the four `statusRunState` stubs in `cmd_status_test.go` all need a `State` value once the code reads it.
4. Nothing needs rewriting. The 21 existing tests, the `mailboxFiles` fingerprint, and the count-column fix from the previous run are all good work and should stay.

---

# coder - a3df5d3eee69

## Verdict

The command the previous run left is right and its 21 tests still stand. This run fixed the one defect the review found — a container the daemon reports as **ended** was counted `executing`, so `status` could never call that task `stuck` — plus the nameless `executing ` bucket label it flagged second. Four gates and `-race` are clean, and the ticket's two example outputs reproduce byte for byte.

## What changed

Only `src/cmd_status.go` (577 → 644 lines) and `src/cmd_status_test.go` (952 → 1122 lines). `src/main.go` is untouched: still the 4-line usage line + `case "status"` (md5 `8f526812…`, exactly as the review recorded).

### 1. The container state is now asked, not assumed (`activeInFlight`)

`docker.RunState` lists with `All: true`, so an exited container answers the `ai.orc.run` label query exactly like a live one. The `default:` arm treated any non-nil answer as in flight. There is now an arm between `info == nil` and `default`:

```go
	case !runIsLive(info):
		fmt.Fprintf(warn, "orc.ai status: run %s is not running: %s\n", t.run, endedAs(info))
		b.stuck = append(b.stuck, t)
```

with three new helpers beside it:

- `liveRunStates` / `runIsLive` — the allowlist of states that mean the run is happening: `running`, and `created` (a container made and not yet started — the moment between `ContainerCreate` and `ContainerStart`, where the `.wip` already names a run that has begun), plus `paused` and `restarting` (Docker still has the process; a state that is not an ending is not a run nobody recorded). Everything else — `exited`, `dead`, `removing`, and any word Docker has not invented yet — reads as ended.
- `endedAs` — the container's human line (`Exited (137) 3 hours ago`), the state word where the listing gives no line, and `state unknown` rather than a blank, since that sentence is the whole of what `status` knows about how the run ended.
- The comment records why it is stuck: `RunContainer` removes its own container, so one that stopped and stayed is a container its server outlived — SIGKILL, the host going down, a daemon restarted without live-restore.

### 2. The executing bucket of a run nobody named has a name

A `.wip` whose container carries no `ai.orc.agent` label and whose header names no agent used to key the bucket map on `""`, printing `executing     1` and emitting the uncopyable entry `executing ` in the refusal list. `execBucket` now keys and prints it as `executing unknown` (`statusUnknownAgent`), and `status executing unknown` takes that name back. The task's own agent column still prints `-` via `orDash` — the bucket needs a name; the task has no name to print.

### Tests

`cmd_status_test.go` is 24 tests now.

- `TestStatusCountsOnlyARunningContainerAsExecuting` — three `.wip` files, containers `running` / `created` / `exited`: summary is `executing coder 2` + `stuck 1`, the ended container's line is said once on stderr for its run and no live run is named there, the ended run is listed in `stuck` with its run id and in no `executing` bucket, exit 0 throughout.
- `TestStatusSaysHowTheContainerEnded` — three subtests pin the reason: `exited` with a Status, `dead` with only a state word, and a container with neither, which reads `state unknown` rather than blank.
- `TestStatusNamesARunNobodyGaveAnAgent` — the summary is exactly `executing unknown    1`, and `status executing unknown` lists the task with `-` for its agent.
- The three stubs that returned live containers (`setupStatusMailbox`, `TestStatusCountsRunsPerAgentNotPerTask`, `TestStatusKeepsTheCountColumnAlignedPastTwoDigits`) now carry `State: "running"`; without it the field's new meaning turned every executing bucket into stuck, which is the point of the fix. The file's header comment lists the new coverage.

Nothing existing was rewritten; the `mailboxFiles` fingerprint and the count-column test are unchanged and still pass.

## Verification

Run from `src/`, all clean: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` (59s). Also `go test -race ./...` (60s) ok, and the suite passes with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` exported. The `/work` mount is writable and took the two files; no file-rewriting command was needed (`gofmt -l` printed nothing after the edits).

Coverage of `cmd_status.go`: `activeInFlight`, `runIsLive`, `endedAs`, `execBucket` all 100%; the rest as the previous run reported (`runStatus` 0% — the flag-and-exit shell, like `runTask`/`runApprove`/`watchCommand`/`runComplete`; `statusReport` 92.3%, `newestLog` 86.4%, `humanSize` 90%, `humanAge` 85.7%).

Both example outputs from the ticket were reproduced exactly in a scratch test (a temporary file, deleted; `git status` shows only the three expected paths). Summary with 2 coder runs, 1 review run, 3 queued, 1 waiting, 6 draft, 2 blocked, 18 complete printed the seven lines character for character, and the listing read:

```
login-crash-1a4b3c4d  coder   9a6ce4f11122  412.3 KiB  2m ago
fix-nav-2b2b2b2b      coder   1122334455aa  -          -
sign-off-4c4c4c4c     review  0badf00d3344  -          -
```

Real CLI smoke run against a synthetic mailbox in `/tmp`, no docker daemon present: summary aligned, `stuck` listed `login-crash-1a4b3c4d  coder  9a6ce4f11122  412.3 KiB  2m ago`, `waiting` listed `waiting-task-5555eeee  review  -  -  -  waiting on held-ticket-2222bbbb`, `status -config config.yaml bogus` exited 1 listing the buckets that exist, `executing coder` with no daemon exited 1, three positional args exited 2, and an md5 fingerprint of `tickets/` and `logs/` before and after three invocations was identical.

## Judgement calls the next agent should know about

- **The ended run's reason is said per run, not once.** The review suggested once, like the unreachable daemon's line. Different runs end with different exit codes and different ages, so repeating it is not the repetition that the daemon dedupe was avoiding; the dedupe there stands (one `cannot ask the daemon` line however many `.wip` files it leaves stuck). Said on stderr, exit status still 0.
- **An allowlist of live states, not a denylist of ended ones.** A state Docker adds in some future version therefore reads as ended → stuck, with the state named on stderr so the person sees why. The alternative — treating anything unrecognised as running — is the exact bug that was reported, so the report errs toward "not executing". Docker's own set is closed (`created, running, paused, restarting, removing, exited, dead`) and all seven are decided.
- **A container with no state at all is stuck.** Only a stub can produce that shape today (`listByLabel` always fills it), but the field now means something, so a test that forgets it fails loudly instead of silently asserting "executing". That is why the three existing stubs had to gain a `State`.
- **`created` counts as executing**, as the review asked me to write down: the claim renames to `.wip` before the container is created, so `created` is a run mid-start, not one that ended.
- **Pre-existing, untouched:** every subcommand parses flags before positional arguments (Go's `flag`), so `orc.ai status stuck -config p` exits 2 while `orc.ai status -config p stuck` works. `complete`, `approve`, `task cancel` and `watch` behave the same way; `status` mirrors them rather than inventing a second convention. The `case "approve":` missing its `return` in `main.go` is also still there and still not mine to fix.

## Tree state

Uncommitted, as asked: `M src/main.go`, `?? src/cmd_status.go`, `?? src/cmd_status_test.go`. md5 `0e21e4c0…`, `9773d42a…`, `8f526812…`. Nothing else in the tree was touched and no scratch file survives.

---

# coder - a2b68f144322

## Verdict

The command is finished and correct. **This run changed no code**: the tree already holds the completed work (`src/cmd_status.go` 644 lines, `src/cmd_status_test.go` 1122 lines / 24 tests, plus the 4-line `src/main.go` dispatch), the one blocking defect the last review found is fixed, and I could not produce a case where it answers wrong. What I did was verify it independently rather than trust the previous submission: I re-derived every acceptance criterion from the code, reproduced both example outputs from the ticket, drove the real binary against a synthetic mailbox with no daemon, and ran all four gates plus `-race` and the ambient-git rule.

The three files are byte-identical to what the previous run recorded — md5 `0e21e4c0…` (`cmd_status.go`), `9773d42a…` (`cmd_status_test.go`), `8f526812…` (`main.go`). All my experiments ran in a scratch copy under `/tmp`, now deleted; `/work` carries only `M src/main.go`, `?? src/cmd_status.go`, `?? src/cmd_status_test.go`.

## The fix the last review asked for is right, and I confirmed its cause

`docker.listByLabel` (docker/docker.go:182) lists with `All: true`, so an **exited** container answers the `ai.orc.run` label query exactly like a live one. `activeInFlight` now has an arm between `info == nil` and `default`:

```go
case !runIsLive(info):
    fmt.Fprintf(warn, "orc.ai status: run %s is not running: %s\n", t.run, endedAs(info))
    b.stuck = append(b.stuck, t)
```

`liveRunStates` is an allowlist — `running`, `created` (mid-start: the claim renames to `.wip` before the container starts), `paused`, `restarting`; `exited`, `dead`, `removing`, an unknown future word and an empty state all read as ended. That errs toward "not executing", which is the safe direction for a report, and the ended container's own line (`Exited (137) 3 hours ago`, else the state word, else `state unknown`) is said on stderr so the person sees why. The nameless executing bucket now reads `executing unknown` and takes that name back in `status executing unknown`, while the task's own agent column stays `-`.

## Acceptance criteria, checked against this tree

I drove the report in a scratch copy with the exact shapes the ticket describes.

| Criterion | Result |
|---|---|
| Summary: one line per non-empty bucket, counts in one column | The ticket's example printed **character for character** — counts 2/1/3/1/6/2/18, `complete           18` included. |
| Bucket set and order | `executing <agent>` by agent, then queued, waiting, stuck, draft, blocked, complete. |
| Two coders and a reviewer read as two lines | Yes, keyed on the container's `ai.orc.agent` label, header as fallback. |
| `queued` vs `waiting` through `task.Resolve`, not guessed | Yes — `dependencyMatches`/`unmetIDs` from mailbox.go, the claim path's own helpers, "finished" = in `complete/`; both ⇒ `waiting`. |
| Empty bucket not printed; empty mailbox says so in one line | `mailbox is empty`, exit 0 — also for a mailbox whose directories do not exist. |
| `status <bucket>`: id, agent, run id, newest-log size and age; `-` for both with no log | Verified through the binary: `login-crash-1a4b3c4d  coder  9a6ce4f11122  412.3 KiB  17m ago`. |
| `executing` names the agent per line; `executing coder` narrows | Yes. My reproduction read `login-crash-1a4b3c4d  coder  9a6ce4f11122  412.3 KiB  2m ago` / `fix-nav-2b2b2b2b  coder  1122334455aa  -  -` / `sign-off-4c4c4c4c  review  0badf00d3344  88.1 KiB  3h ago`. |
| `waiting` names the unmet dependency | `waiting-task-5555eeee  review  -  -  -  waiting on held-ticket-2222bbbb`. |
| A bucket that names nothing refused, listing what exists | Exit 1 with `no bucket "bogus"; the buckets that exist are: waiting, stuck, draft, blocked` — same for a misspelt name, an agent with no runs, and a state holding nothing. |
| Order: priority, oldest, id; `complete` by id | Yes (`byClaimOrder` mirrors mailbox.go; `byID` for complete). |
| Sizes one decimal and a unit; ages coarse | `412.3 KiB`, `1.0 MiB` (never `1024.0 KiB`), `2m/3h/4d ago`. Under 1 KiB prints whole bytes (`3 B`) — the one decimal carries no information there. |
| Writes nothing, starts nothing, never asks the server | No write/rename/remove, no `net/http`, no `runContainer`. An md5 fingerprint of `tickets/` and `logs/` across several invocations was identical, and the log directory is never invented for a task that has no log. |
| Exit 0 printed (incl. empty), 1 unknown bucket, `stuck` does not change it | Confirmed on the real binary: 0 for buckets, 0 for `stuck`, 1 for the unknown bucket and for `executing coder` with no runs, 2 for three positional args. |
| Tests: mailbox on disk plus a label answer from the test, all listed cases | All present across 24 tests, including the `.wip` with no container, the unmet and the satisfied dependency, the empty bucket left out, the refused bucket, the missing log, `executing` across two agents and `TestHumanSize`/`TestHumanAge`. |

## Gates

Run from `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` ok; `go test -race ./...` ok (60s); the suite passes with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` exported. Coverage of `cmd_status.go` is 100% except `runStatus` 0% (the flag-and-exit shell — `runTask`, `runApprove`, `watchCommand` and `runComplete` are all 0% too), `statusReport` 92.3%, `scanMailbox` 96.2%, `readTaskEntries` 91.7%, `taskFromEntry` 90%, `newestLog` 86.4%, `humanSize` 90%, `humanAge` 85.7%.

## Judgement calls carried forward (all deliberate, all documented in the code)

- Input is one `docker.RunState` query per `.wip` behind the `statusRunState` package var, not one `docker ps` filtered by `managed-by=orc-ai`: the plan chose this so whether a run exists has one way to be decided, and the var is what lets a test answer without a daemon. Now that the state is read, this is strictly more accurate than a bare `docker ps`.
- Daemon unreachable ⇒ the runs the mailbox says are in flight are reported `stuck`, with the reason said **once** however many `.wip` files it leaves, exit still 0. An *ended* container's reason is said **per run**, since each ends with a different code — that is not the repetition the daemon dedupe avoids.
- No cycle check: a self-dependent or cyclic ticket reads as `waiting` where the claim path refuses it. A report has nothing to refuse.
- Full 12-hex run ids where the ticket's example shows 8, matching every other command.
- `.frozen` counts as queued/waiting; a `.log` or any non-task file is in no bucket; `.wip`/`.frozen` in `blocked/` and `complete/` are not counted; an unparseable task file is still counted, at the settled priority with `-` for its agent.
- `humanSize` stops at EiB (1.15e18 reads `1024.0 EiB`); irrelevant for run logs and left alone on purpose.

## For the next agent

Nothing needs rewriting and nothing needs adding to make this correct. Two notes, neither worth touching the tree for:

1. `newestLog`'s 86.4% is the unreadable-entry and empty-log-directory arms. I checked the empty-directory case by inspection — `!found` returns false, so both columns print `-` — and did not add a test for it, to keep these files stable now that the review's findings are closed.
2. The summary hand-rolls its padding while the listing uses `text/tabwriter`. The previous review called that a taste note, not a defect; both produce the output the ticket asks for, and I verified the listing does not pad the trailing `waiting on …` sentence into a column.

Pre-existing and still untouched, because it belongs to another ticket: `case "approve":` in `main.go` has no `return`, unlike its neighbours (commit b3b29bd on another branch fixes it). Everything is uncommitted, as asked.

---

# review - eb61da0eefb1

## Verdict

**I would take this as it stands.** Every acceptance criterion holds, I could not make the command answer wrong on any case the ticket describes, both of the ticket's example outputs reproduce byte for byte, and the four gates plus `-race` are clean. There is one gap worth a person's decision and three small things for the next agent, none of which is a criterion violation, and none of which I fixed.

The `/work` mount is read-only here, so the tree cannot carry my fingerprints: `git status` still shows exactly `M src/main.go`, `?? src/cmd_status.go`, `?? src/cmd_status_test.go`, and the three files are md5 `8f526812…`, `0e21e4c0…`, `9773d42a…` — identical at the start of this run and at the end, and identical to what the last submission recorded. Everything I ran that needed a writable tree (the binary, a synthetic mailbox, my own probe tests) happened in a scratch copy under `/tmp`, now deleted. No formatter, autofixer or `go mod` command was run anywhere.

## 1. Does it do what the ticket asked

Criterion by criterion, against `src/cmd_status.go` (644 lines) and the `main.go` diff (4 lines: one usage line, one `case "status": runStatus(rest); return`).

| Criterion | Result |
|---|---|
| Summary: one line per non-empty bucket, count aligned as a column | Yes. I reproduced the ticket's example **character for character** in a scratch copy — 2 coder runs, 1 review run, 3 queued, 1 waiting, 6 draft, 2 blocked, 18 complete, `complete           18` included, every line 21 columns. `printSummary` pads the label to longest+3 and right-justifies the count in the wider of two and the widest count. |
| Bucket set and order | Yes: `executing <agent>` by agent, then `queued`, `waiting`, `stuck`, `draft`, `blocked`, `complete`. |
| Two coders and a reviewer read as two lines | Yes, keyed on the container's `ai.orc.agent` label with the header as fallback; `TestStatusCountsRunsPerAgentNotPerTask` pins it. |
| `queued` vs `waiting` told apart through `task.Resolve`, not guessed | Yes — `dependencyMatches`/`unmetIDs` (mailbox.go:300, 317), the claim path's own two helpers, "finished" = in `complete/`; both ⇒ `waiting`. Confirmed a reference matching nothing holds to no one ⇒ `queued`, which is the claim path's reading too. |
| Empty bucket not printed; empty mailbox says so in one line | Yes: `mailbox is empty`, exit 0, also for a mailbox whose directories do not exist. |
| `status <bucket>`: id, agent, run id, newest-log size and age; `-` for both with no log | Yes. Driven through the real binary: `login-crash-1a4b3c4d  coder   9a6ce4f11122  412.3 KiB  2m ago` / `fix-nav-2b2b2b2b      coder   1122334455aa  -          -` / `sign-off-4c4c4c4c     review  0badf00d3344  88.1 KiB   3h ago`. |
| `executing` names the agent per line; `executing coder` narrows | Yes. |
| `waiting` names the unmet dependency | Yes: `waiting2-aaaa1111  coder  -  -  -  waiting on held-66667777, held2-99990000`. |
| A bucket that names nothing refused, listing what exists | Yes, exit 1, for a misspelt name, an agent with no runs, a state holding nothing, and `executing` itself with no runs. Refusal reads `no bucket "bogus"; the buckets that exist are: queued, waiting, stuck, draft, blocked, complete`. |
| Order: priority, oldest, id; `complete` by id | Yes (`byClaimOrder` mirrors mailbox.go:192-205; `byID`). I checked the merged `executing` list too: priority decides across agents, not the agent name. |
| Sizes one decimal and a unit; ages coarse | Yes: `412.3 KiB`, `1.4 MiB`, never `1024.0 KiB`; `2m/3h/4d ago`. Under 1 KiB prints whole bytes (`3 B`). Deviation from "one decimal" accepted — a decimal on a byte count carries nothing — and documented. |
| Writes nothing, starts nothing, never asks the server | Yes. No `MkdirAll`/`WriteFile`/`Rename`/`Remove`, no `net/http`, no `runContainer`/`stopRun` in `cmd_status.go`; `status` returns from `main.go` before `serve`, so `writeMCPConfig` and `writeModelsConfig` (the one HTTP call in the package) are never reached — confirmed by running the binary in a scratch directory that stayed free of `orc-agent/`. The `mailboxFiles` fingerprint (name+size+mtime over the mailbox *and* the log dir) plus `TestStatusCreatesNoLogDirectory` pin it. |
| Exit 0 printed (incl. empty), 1 unknown bucket, `stuck` does not change it | Yes, all confirmed on the real binary: 0 for buckets and for `stuck`, 1 for the unknown bucket and for `executing coder` with no runs, 2 for three positional args. |
| Tests drive it on a mailbox on disk plus a label answer from the test, all listed cases | Yes, 24 tests, all present and passing. I counted them under `-race`: 24 `--- PASS`, no failures. |

**The two findings from the last review are closed and I re-derived them rather than trusting the report.** `activeInFlight` now has the `case !runIsLive(info)` arm; I drove all nine shapes the daemon can answer with and each lands where the comment says: `running`/`created`/`paused`/`restarting` → executing, `removing`/`exited`/`dead`/`"future-state"`/empty → `stuck` with the state named on stderr, and `""` → `state unknown` rather than a blank. The nameless bucket prints `executing unknown`, and `status executing unknown` takes that name back while the task's own agent column stays `-`.

## 2. Is it correct

From `src/` in the scratch copy (module cache and `GOCACHE` live outside the tree):

- `go build ./...` ok; `go vet ./...` silent; `gofmt -l .` silent; `go test ./...` ok (59s, all three packages).
- `go test -run 'Status|Human' -race -count=1 .` ok, no race on the `statusRunState` package var — and no test anywhere in this package calls `t.Parallel`, so the stub-swap idiom is safe.
- The ambient-git rule in AGENTS.md holds: `TestMain` (config_test.go:31-33) unsets `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` for the binary, and nothing in the new code shells out to git.
- Per-function coverage matches the submission's numbers exactly — 100% for `activeInFlight`, `runIsLive`, `endedAs`, `execBucket`, `activeQueued`, `byClaimOrder`, `byID`, `lines`, `printSummary`, `named`, `sortedExecAgents`, `printTasks`, `orDash`; `statusReport` 92.3%, `scanMailbox` 96.2%, `readTaskEntries` 91.7%, `taskFromEntry` 90%, `newestLog` 86.4%, `humanSize` 90%, `humanAge` 85.7%; `runStatus` 0%. I checked that last one against its siblings rather than taking it on faith: `runTask`, `runApprove`, `watchCommand` and `runComplete` are all 0.0% too. The reports have been honest about every number I can check.

Scope: `git diff --stat HEAD` is 4 insertions in `main.go`, plus two new files. Nothing else touched. `main.go`'s pre-existing `case "approve":` missing its `return` is untouched, and `status`'s own case does `return`, so it exits through its own code — correct call, that fix belongs to the other branch.

Deviations I checked and accept: the input is one `docker.RunState` query per `.wip` (labelled `ai.orc.run`) rather than one `docker ps` filtered by `managed-by=orc-ai` — the plan chooses it explicitly, and since `agent.go:578` stamps `managed-by`, `ai.orc.run`, `ai.orc.task` and `ai.orc.agent` on every container, the two queries select the same set; reading the state now makes this strictly *more* accurate than a bare `docker ps`. Full 12-hex run ids where the ticket's example shows 8 (every other command prints the full id, and the criterion says "run id"). No cycle check, so a self-dependent ticket reads `waiting` where the claim path refuses it — a report has nothing to refuse. All re-derived from the code; I agree with each.

## 3. Is it written the way this code is written

Yes, closely. `runStatus` mirrors `runComplete` (help short-circuits before the config load, `flag.NewFlagSet(..., flag.ExitOnError)`, `fs.Usage`, `os.Exit` from the report's own return code); `statusRunState` is the `runContainer`/`listTaskRuns` idiom; the refusal-lists-what-exists shape matches `resolveOne`'s. Doc comments carry the house's "why, and what the alternative would have said" voice (`stuck` as "the one bucket somebody has to act on", "waiting without the reason is only half an answer"). Two notes below, one of which is a genuine asymmetry rather than taste.

## What the next agent needs, in the order I would fix it

1. **A `.frozen` in `blocked/` is in no bucket and is never mentioned — this is the one worth a decision.** `scanMailbox`'s blocked loop (cmd_status.go:208-215) accepts only `.draft` and `task.Plain`, so a frozen file there is counted nowhere and said nothing about. That is not a hypothetical shape: the handback *is* a freeze into `blocked/` — `agent.go:331` renames to `blocked/<id>.md.frozen`, `recordHistory` then rewrites it, `agent.go:363` unfreezes — so a server that dies between the two renames strands the ticket there with no `.wip` left behind, and `status` reports as if it were never there. I confirmed by probe: a mailbox holding only a `.frozen` and a `.draft` in `blocked/` prints `draft 1` and refuses `status blocked`. This ticket's own history is the demo (review run a22ed14331a0: the host went down mid-run), and the code that makes the window calls avoiding the stranding the point — agent.go:358-360, "publish the file … rather than strand it frozen". Three reasons I think it should be said rather than swallowed: it is exactly the ticket's `stuck` sentence ("a run that ended without the server recording it"); every other command *does* acknowledge a frozen file (`stateRefusal` at cmd_resolve.go:58, cmd_task.go:297), and `cmd_watch.go:455-458` looks for them on purpose because `task.Resolve` hides them; and the treatment is asymmetric in this file alone — a `.frozen` in `active/` is counted (cmd_status.go:199-201), a `.frozen` in `blocked/` is invisible, with nothing in the code explaining the difference. **The ticket's bucket list is closed and defines `blocked` as "a plain task file there", so I am not calling this a criterion failure — it needs the person's call.** The two shapes: fold a `.frozen` in `blocked/` into `stuck` with the run id from its name when it carries one, or keep it out of the buckets and say one line on stderr the way the unreachable daemon's line is said. Either way a `.frozen` in `complete/` (moveTask's other destination) deserves the same answer as whatever is chosen. Note the cost of the first shape: `cmd_task.go:178/305` and `mailbox.go:787` also freeze into `blocked/` during ordinary moves, so another command's rename would flash a `stuck` line — the same trade the `.wip`-with-`info == nil` case already makes.
2. **`.frozen` in `active/` is counted and nothing tests it.** I verified the branch is right — a bare `.frozen` reads `queued`, one with an unmet `depends-on` reads `waiting` and names the dependency — but no test in `cmd_status_test.go` pins it, so a future edit to that `case` at cmd_status.go:199-201 would go unnoticed. Cheap to add next to `TestStatusTellsQueuedAndWaitingApart`.
3. **A mailbox directory that cannot be read reads as an empty one, silently.** `readTaskEntries` (cmd_status.go:247-252) returns nil on *any* `os.ReadDir` error; its comment justifies it as "a mailbox can be wiped while the report is running", which is the `ENOENT` case. I set `chmod 000 tickets/active` against the real binary: `queued`, `waiting` and `stuck` vanished, the rest printed, exit 0, nothing on stderr. `cmd_watch.go:455` has the identical shape and near-identical comment, so this is house convention and I would not call it wrong style — the difference is consequence: `watch` is looking for one file, while `status`'s entire answer is the count. Right shape if a person wants it: take the same `warn` writer `scanMailbox` threads through and say once, `orc.ai status: cannot read <dir>: %v`, for errors other than `fs.ErrNotExist`, leaving the missing-directory case quiet so `TestStatusOnAMailboxThatDoesNotExist` still holds.
4. **Two wording nits in `statusUsage`.** It says "the run id when there is one **in flight**", but the listing prints the run id for `stuck` tasks too — which is what the criterion asks for and is the useful behaviour (whoever acts on a stuck run wants the container to look at). Drop "in flight" to "when the file names one". And `executing unknown`, a name the code invented and a person has to be able to type back, is not in the usage block's list of `<bucket>` values; the summary and the refusal do print it, so this is discoverable, but one entry costs nothing.
5. **Taste, not a defect: two alignment mechanisms in one file.** The summary hand-rolls `%-*s`/`%*s` and `printTasks` uses `text/tabwriter`, which is the first tabwriter in this package — nothing else in the non-test code pads columns at all. Both produce what the ticket asks for. I checked the thing I would have worried about in the tabwriter choice and it is fine: the trailing `waiting on …` sentence is not padded into a column, and the mixed 5-versus-6-column case cannot arise inside a bucket because `waiting` always has the sentence and no other bucket ever does. If someone unifies these later, the summary's exact strings are pinned by three tests and the listing's by `strings.Fields`, so the change is cheap.
6. **For the record, so nobody re-litigates it:** `docker.listByLabel` (docker/docker.go:250-258) builds a fresh client per call, so `status` dials the daemon once per `.wip` — irrelevant at `agent.max` 2. The mirror of that design is a real blind spot: because runs are enumerated from `.wip` files, a `managed-by=orc-ai` container that is still running for a task whose file has moved is invisible to `status`. The ticket's prose ("`docker ps` filtered by `managed-by=orc-ai`") describes the one-query shape that would catch it, and an orphan container holding one of two agent slots is squarely "what is going on" material. Out of scope here; a person may want a follow-up ticket.
7. **Carry-forwards I re-checked and agree should stay as they are:** no cycle check; `humanSize` stops at EiB (1.15e18 reads `1024.0 EiB`); `humanAge` clamps negatives and sub-minute to `0m ago`; `newestLog` takes the newest *file* in `<logDir>/<id>/`, which is safe because `runLogPath` is the only writer there and only writes `<agent>-<run>.log` (agent.go:405-414, checked across the whole package); the empty-log-directory arm returning `-`/`-`, which I exercised by probe rather than adding a test for; and `runStatus` at 0% coverage, like every sibling shell. One thing that surfaces here but is **not** a `status` bug: `task.Stem` does not strip an extension whose case differs from the configured one, so a file named `UPPER-11223344.MD` is counted as a task whose id prints as `UPPER-11223344.MD`. That belongs to `task.Stem` (naming.go:177, which trims with a lowercased `ExtOf` result) and the watcher shares it; do not fix it in `cmd_status.go`.

The 24 existing tests, the `mailboxFiles` fingerprint and the two-digit count-column fix are good work and should stay. Nothing needs rewriting.

---

# commit - c8aa3dbaa8be

## Done. One commit, rebased onto main, all four gates clean before and after.

The branch was **behind main by 28 commits** with the work still uncommitted, which is why the rebase had real work to do.

### What I committed

`git status --porcelain` showed exactly three paths, and all three are this task's work, so all three went into one commit — nothing else was in the tree (no build output, no scratch, no editor leftovers):

- `src/cmd_status.go` (new, 644 lines)
- `src/cmd_status_test.go` (new, 1122 lines)
- `src/main.go` (modified, +4: the usage line and the `case "status"`)

    9efd12e status: print the mailbox at a glance
    3 files changed, 1770 insertions(+)

### Checks on the commit as it stood (before anything moved)

From `src/`, at `1a501ee` (the pre-rebase commit, parent `cfd7a8d`):

| Gate | Result |
|---|---|
| `go build ./...` | 0 |
| `go vet ./...` | 0 |
| `gofmt -l .` | printed nothing |
| `go test ./...` | ok — `github.com/CalebFrench` 58.4s, `docker` 0.0s, `task` 0.0s |

So this task's own work was sound going in. That baseline is what makes the after-answer below meaningful.

### The rebase

`git rebase main` — one conflict, in `src/main.go`. Both new files applied cleanly.

**The conflict:** main has since landed `b3b29bd` ("approve: return from its dispatch case so it exits 0, and test the dispatch end to end"), and with it the dispatch moved out of `main()` into `func run(args []string) int` (see `src/main_test.go`, which calls `run(...)` directly to assert exit codes without killing the test process). Every case now returns an `int`. This task's hunk was written against the old void dispatch, where the neighbouring cases ended in a bare `return`, so the textual conflict was `return 0` (main) versus `return` + the new status case (ours).

**Resolution, both sides kept:**

    case "watch":
        watchCommand(rest)
        return 0
    case "status":
        runStatus(rest)
        return 0

- main's `run() int` shape survives intact — no bare `return` left anywhere in the switch.
- This task's `case "status"` and its usage line survive.
- `return 0` rather than `return runStatus(rest)` because `runStatus` still exits through its own report code (`os.Exit(code)`), exactly like `runComplete` and `watchCommand`, which main dispatches the same way. So the commit's exit-code behaviour (0 printed, 1 unknown bucket, 2 usage) is unchanged and the dispatch does not fall through to flag parsing — the very bug `b3b29bd` exists to prevent.
- Nothing dropped from either side. I did not use `--ours`/`--theirs`, and I did not touch `cmd_status.go` or `cmd_status_test.go` to resolve it.

Proof the two new files came across untouched: `git diff 1a501ee 9efd12e -- src/cmd_status.go src/cmd_status_test.go` is empty. The only difference between the pre- and post-rebase patches of `main.go` is `return` → `return 0` on those two lines.

Worth saying: `b3b29bd` is the commit every earlier submission on this ticket flagged as "pre-existing, not mine to fix" — the missing `return` on `case "approve":`. It is on main now, so that note is closed.

### Checks on the rebased tree

Same four gates at `9efd12e`, from `src/`, tests with `-count=1`:

| Gate | Before rebase | After rebase |
|---|---|---|
| `go build ./...` | 0 | 0 |
| `go vet ./...` | 0 | 0 |
| `gofmt -l .` | clean | clean |
| `go test ./...` | ok (58s) | ok (71s, all three packages) |

**Passed before, passed after.** The rebase did not break it, so no fix went into the commit and nothing was pre-broken to leave alone.

Extra confirmation, not required by the gates:

- `go test -race -run 'Status|Human' .` ok, no race on the `statusRunState` package var, and nothing anywhere in the package uses `t.Parallel()` (checked, since main added many new test files).
- The status tests all run: 27 `--- PASS` lines under `-run 'Status|Human'`, 25 under `-run TestStatus` (both counts include subtests).
- main's `d93cd23` "consolidate the test fixtures into `src/harness_test.go`" did **not** collide with `cmd_status_test.go` — no duplicated fixture, no compile error; `go vet` type-checks the test files and is silent.

### The command still behaves, on the rebased binary

Built to `/tmp` and run against a synthetic mailbox in `/tmp` with no docker daemon present:

    orc.ai status: cannot ask the daemon: ... (stderr, said once)
    queued    1
    stuck     1
    draft     1                          → exit 0

    status stuck  → stuck-two-22222222  review  0badf00d3344  412.5 KiB  4d ago   → exit 0
    status queued → queued-one-11111111  coder  -  -  -                           → exit 0
    status bogus  → no bucket "bogus"; the buckets that exist are: queued, stuck, draft → exit 1
    three positional args                                                    → exit 2

Sizes render with one decimal and a unit, ages coarse, `-` where there is no log, the daemon warning once on stderr without changing the exit status. All scratch was under `/tmp`; `/work` is clean (`git status --porcelain` empty).

### Where I ended

    9efd12e status: print the mailbox at a glance
    6633d20 Merge branch 'task-ids-that-are-not-branch-or-path-safe-50cca69f'
    eccffda Run two coders and two reviewers at once

`git merge-base --is-ancestor main HEAD` → 0. `git rev-list --left-right --count main...HEAD` → `0  1`: main is fully contained and there is exactly one commit on top of its tip. main did not move while I worked. No rebase in progress, no rebase directories in `.git`, working tree clean. Nothing pushed, nothing force-pushed, no history before this run rewritten.

### What the next agent needs

- The code is unchanged from what the last two reviews approved, apart from the two-line dispatch adaptation above. The reviews' open items are **still open** and nothing on main addressed them, because I did not touch them (they are not this run's job): the `.frozen` in `blocked/` counted nowhere (the one flagged for a person's decision), a mailbox directory that cannot be read reading silently as empty, `statusUsage`'s "when there is one in flight" wording, and `executing unknown` missing from the usage block's `<bucket>` list.
- One new thing that only matters because of main's change: `status` is the third subcommand whose exit code is invisible to the new end-to-end dispatch tests (`main_test.go`'s `runCommand` calls `run`, and `runStatus`, `runComplete`, `watchCommand` still `os.Exit` internally). If somebody wants `TestStatusCommandExits...` cases in that style, `runStatus` has to return its code instead of exiting — a small change to `cmd_status.go`'s two `os.Exit` calls plus the `flag.ExitOnError` handling, and it should be its own commit, not smuggled into this one.
