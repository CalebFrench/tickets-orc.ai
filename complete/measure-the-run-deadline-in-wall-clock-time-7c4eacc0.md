---
id: measure-the-run-deadline-in-wall-clock-time-7c4eacc0
agent: commit
priority: 4
decisions: 2
history:
  - {run: 72514ac6cef1, agent: coder, start: "2026-12-24T03:42:36.336104195Z", end: "2026-12-24T04:44:41.867450098Z",
    exit: 0}
  - {run: d58de974f47c, agent: review, start: "2026-12-24T04:44:43.270419335Z", end: "2026-12-24T05:00:25.120881296Z",
    exit: 0}
  - {run: 4c823bd2b8df, agent: coder, start: "2026-12-24T05:00:28.93509942Z", end: "2026-12-24T05:28:19.851600731Z",
    exit: 0}
  - {run: e9ed05c887b2, agent: review, start: "2026-12-24T05:28:22.363339363Z", end: "2026-12-24T06:08:50.481606705Z",
    exit: 0}
  - {run: 27f83b98f2fa, agent: commit, start: "2026-12-24T06:10:42.996400443Z", end: "2026-12-24T06:29:20.033265065Z",
    exit: 0}
---
# measure the run deadline in wall clock time

## Description

A run's `timeout` is a promise about elapsed time, and today it is elapsed *awake* time. Two runs were
started at 15:41 and 15:59 yesterday and were still going at 21:38, because the machine spent five and a
half hours asleep: the deadline is a `time.Timer`, and Go's timers run on `CLOCK_MONOTONIC`, which does not
advance while the machine is suspended. From the outside the run had been going for six hours; from inside
the program four hours had not yet passed.

On a laptop that is the difference between a deadline and a suggestion - a run can outlive its budget by
however long the lid was closed, and a hung container will be found still there days later.

## Acceptance criteria

- A run's deadline is wall-clock elapsed time from its start, so the time a machine spends suspended counts
  against it.
- A run whose deadline has passed while the machine was suspended is stopped within one check interval of
  the machine waking, with the same log line and the same `timeout` entry in the ticket that a deadline
  passing while awake produces today, apart from the elapsed it reports - see the next criterion. Nothing
  else about how a run ends changes.
- The elapsed written to the log and into the ticket's `timeout` entry is the wall-clock elapsed at the stop.
  A run the wall clock saw for 21 hours must not read `after 6h0m0.8s`: that line is the thing being fixed,
  not the format to keep.
- The overshoot is bounded and known: the deadline is checked on a fixed interval (ten seconds is enough),
  not on a single timer whose own firing is delayed by the same suspend that delayed the deadline.
- The check is a function of a clock, not of `time.Now()` at the point of comparison, so a test can hand it
  a clock that jumps an hour and see the deadline fire.
- The "a nudge buys no fresh time" property holds unchanged: there is still one deadline per run, and it is
  not re-armed by anything a run does.
- Tests: at three hours fifty-nine minutes a run is not stopped; one minute later it is; a clock that jumps
  six hours between two checks stops the run on the next check and not before; and a run that ends on its own
  before any of this is unaffected.

## Plan

Two facts decide the implementation, and both are Go's, not ours:

- `time.Now()` carries a monotonic reading, and subtracting two of them ignores suspend;
- `time.Timer` fires on `CLOCK_MONOTONIC`, so a timer set for four hours will not fire for four hours of
  awake time even if a night passed.

So the deadline becomes: record the start (`time.Now()` with its monotonic reading stripped by `Round(0)`, or
kept as a UTC value), then check `now().Sub(start) >= timeout` on a ticker. The ticker's own delays do not matter,
because the comparison is against the wall clock rather than accumulated ticks - a suspend produces one
late check and then a stop.

The clock goes in as a field where a test can replace it, the way `statusOptions.Now` already does.

## Notes

Out of scope: surviving a server restart with a known start time - a run whose supervisor died is a
different problem, and the ticket history is where its elapsed time currently lives.

Known and accepted: a system clock corrected backwards - an RTC reset on resume, a hand change - moves the
wall-clock deadline back with it, and a run gets that much extra time. The correction is minutes. The suspend
that started this ticket was five and a half hours.

Also out of scope: the same treatment for `docker.StopGrace` and `mailbox.poll`, which have the same
suspend behaviour and much less consequence. If this reads well, they are a one-line follow-up each.

The related, larger question this was found beside: a model request that dies with the network is never
timed out at all, so a hung run is only ever caught by this deadline. That wants its own ticket, and it
wants to be solved before the deadline is the only thing standing between a dropped connection and a
container that sits there for hours.

---

# coder - 72514ac6cef1

# measure-the-run-deadline-in-wall-clock-time

`agents.<name>.timeout` is now a wall-clock deadline, checked on a fixed interval, with the
elapsed reported read off that same clock. Tree left uncommitted: 3 files changed
(`src/agent.go`, `src/agent_timeout_test.go`, `src/config.go`), +627/-47.

## src/agent.go

**Test seams** (`var`s, for the same reason `runContainer`/`stopRun` are):

```go
var (
	runClock         = time.Now
	runDeadlineCheck = 10 * time.Second
)
```

**New `runDeadline`** — one run's deadline, measured in wall clock time:

- `start time.Time` — the container's start, `runClock().Round(0)`, stripped of the monotonic
  reading `time.Now` carries. The stripping is the trick: two times that each carry a monotonic
  reading are subtracted on *that* reading, which stops when the machine does; a time carrying
  none is subtracted on the wall clock.
- `timeout` — the budget, `agents.<name>.timeout`.
- `now func() time.Time`, `interval` — the clock the elapsed is read from and how often the
  check is made, taken from the package vars by `newRunDeadline`, the way `statusOptions.Now`
  takes its clock. This is what a test replaces.
- `check() (time.Duration, bool)` — the deadline as a function of that clock, not of `time.Now`
  at the point of comparison: `d.now().Round(0).Sub(d.start)`, passed when `elapsed >= timeout`.
  Stripping the reading here as well as at the start makes the subtraction the wall clock's
  however a deadline was put together, and because it compares readings rather than accumulating
  ticks, the interval says nothing about what is measured.
- `watch(over <-chan struct{}, fire func(elapsed))` — `time.NewTicker(interval)`, checking each
  tick until `check()` says passed, then `fire(elapsed)` once and return; returns without firing
  when `over` closes first, so it is the run's own end that stops the checking.

**`runAgent`**: the one-shot `time.NewTimer(timeout)` goroutine is gone. The deadline is armed at
`reachedContainer = true` — the container's start, so a run that gives up on its log file before
it has a container has no run to measure — and watched by:

```go
deadline := newRunDeadline(agent.RunTimeout())
timeout := deadline.timeout
start := deadline.start
go deadline.watch(over, func(elapsed time.Duration) { spent = elapsed; close(fired); …stop… })
```

Nudges, output and submissions touch neither the deadline nor the watcher, so there is still one
deadline per run and nothing re-arms it; the existing nudge test still proves that. `spent`, the
elapsed at the stop, is written on the watcher goroutine before `close(fired)` and read only
through the closed channel, which is what makes it safe to read without a lock.

Reporting — same shape, wall-clock elapsed:

- log: `run <run> passed its <deadline> deadline after <elapsed> of wall clock; stopping the container`
- ticket entry: `Timed out after <elapsed> of wall clock, against the <deadline> deadline agents.<name>.timeout gives this agent's runs. …`
- verdict log: `run <run> timed out after <elapsed>`
- history: `End: runClock()`, so start-to-end is the elapsed that stopped the run; `Timeout`
  stays the configured deadline.

## src/config.go

`AgentSpec.Timeout`'s doc comment now says the elapsed it counts is the wall clock's, that
suspended time counts as the time it took, and that a deadline which passed during a suspend is
found at the next check after the machine wakes. No schema, key or type changed; nothing else in
the codebase names the timeout's semantics (no README/docs to update).

## src/agent_timeout_test.go

Helpers: `stalledForeverScript`, `deadlineChecksEvery`, `fakeClock` (`now`/`jump`/`use`),
`timedOutAfter` (reads the elapsed out of the entry), `runningSignal`/`waitRunning`, and
`stalledRun` (fixture agent + never-exiting stand-in container + movable clock + the run on a
goroutine, returning the stop, the finish and the supervisor's log).

Tests added:

- `TestRunDeadlineCheckCountsWallClock` — the check as a unit: 1h and 3h59m against a 4h deadline
  do not pass; 4h, 4h1m and 21h57m do.
- `TestRunDeadlineStartIsReadOffTheWallClock` — the elapsed comes from the deadline's own clock.
- `TestRunDeadlineWatchFiresOnce` — the checking ends when the run ends and fires no later; a
  passing deadline is one deadline.
- `TestRunDeadlineIsWallClockElapsedNotAwakeTime` — a real stalled run, 4h deadline: not stopped
  at 3h59m (forty checks in), stopped one minute later, with the log line, the ticket entry and
  the history's start-to-end all reading 4h.
- `TestRunDeadlineJumpStopsOnTheNextCheck` — 2h deadline, nothing from a few checks before the
  jump, then a jump of six hours stops the run within one check interval (bound: 5) and the log
  and entry read `6h0m0s of wall clock` against the 2h deadline, not the deadline plus overshoot.
- `TestRunEndingOnItsOwnIsUnaffectedByTheDeadline` — a run that submits ends as it always did
  (exit 0, no timeout recorded anywhere), and eight hours and forty checks later nothing has
  stopped it.

The two existing timeout tests keep their shape and their assertions about the stop, the ticket
and the 137; only the entry's wording changed, plus a shortened check interval so a 2s deadline
stays a 2s test.

## Notes

- Mutation-checked rather than assumed: making every check fire fails three of the new tests, and
  putting the single `time.NewTimer` back fails both run-level wall-clock tests.
- One honest limit, documented at `runDeadline.check` and on `fakeClock`: no test can pull a
  machine's wall clock away from its monotonic one — a fake clock's monotonic reading moves when
  its wall one does — so no unit test can observe a suspend as such. That is why the comparison
  strips both readings and so is the wall clock's by construction; what the tests decide is what
  the deadline does with the elapsed it is handed.
- `task.HistoryEntry` deliberately unchanged, so nothing outside `agent.go` moves; `orc.ai watch`
  already prints `End - Start` alongside the deadline, which is now the wall-clock elapsed.
- Checks from `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test ./...`
  pass, the last also under `-race` (237s).

---

# review - d58de974f47c

## Verdict

**Take it as it stands.** Every acceptance criterion is met, the four project checks pass, and the new tests are load-bearing — I mutation-checked five ways of breaking the change and four of the five are caught. The one thing I would add, and it is four lines, is a test that pins the monotonic-strip itself, because that is the single piece of the fix no test currently notices (details in "The gap" below). Nothing is wrong enough to send back.

## What I ran (from `src/`, tree read-only)

| Command | Result |
| --- | --- |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `gofmt -l .` | silent |
| `go test -count=1 ./...` | ok — 217.2s, all packages |
| `go test -count=1 -race` on the timeout/deadline subset | ok, no races |

That is the whole of `checks.run` in `config.yaml`. `git status --porcelain --untracked-files=all` at the end shows exactly the three files I was handed (`src/agent.go`, `src/agent_timeout_test.go`, `src/config.go`, +627/−47) and nothing else; the mutation work below was done on a copy at `/tmp/rev`, never in `/work`.

## The criteria, one at a time

1. **Wall-clock elapsed from the run's start.** Met. `newRunDeadline` (`agent.go:96-103`) records `runClock().Round(0)` and `check` (`agent.go:119-122`) compares `d.now().Round(0).Sub(d.start)`. Stripping both operands is exactly right and the reasoning in the comment is correct: Go subtracts on the monotonic readings only when *both* times carry one, so either side stripped makes the subtraction the wall clock's. `Round(0)` with `d <= 0` is documented as "strip the reading, otherwise unchanged", so the nanosecond-exact assertions in the tests are not precision accidents.
2. **Stopped within one check interval of waking, same log line and same ticket entry.** Met by construction: the check is `time.NewTicker` (`agent.go:140`) and a tick post-resume reads the whole missing span. The line (`agent.go:514`) and the entry (`agent.go:570`) keep their shape with only the elapsed added.
3. **The elapsed reported is the wall-clock elapsed at the stop.** Met. `spent` (set at `agent.go:511` inside `fire`, read at `:571` and `:575`) is the elapsed at the check that fired, and the history's `End` (`agent.go:621`) comes off the same clock, so `orc.ai watch`'s existing line (`cmd_watch.go:410`, deadline and `End - Start` side by side) now prints the deadline and the wall elapsed without any change to `task.HistoryEntry`. Memory ordering is sound — `spent` is written before `close(fired)` and read only after the receive at `agent.go:536-539`; `-race` agrees.
4. **Overshoot bounded and known, on a fixed interval.** Met: `runDeadlineCheck = 10 * time.Second` (`agent.go:55-56`).
5. **A function of a clock, not `time.Now()` at the comparison.** Met: `runDeadline.now`, taken from the package var the way `statusOptions.Now` (`cmd_status.go:446`) takes its clock, so the seam matches existing practice.
6. **One deadline per run, not re-armed.** Met: nothing outside `watch` touches the deadline, and `TestRunAgentNudgesDoNotBuyAFreshDeadline` plus `TestRunDeadlineWatchFiresOnce` both pin it.
7. **The four named tests.** All present and passing: `TestRunDeadlineIsWallClockElapsedNotAwakeTime` (3h59m no, +1m yes), `TestRunDeadlineJumpStopsOnTheNextCheck` (six-hour jump, stops on the next check), `TestRunEndingOnItsOwnIsUnaffectedByTheDeadline`, and the unit-level `TestRunDeadlineCheckCountsWallClock`. The fake-clock arithmetic is genuinely deterministic — the clock only moves on `jump`, so the exact `4h0m0s` / `6h0m0s` string assertions cannot flake, and `waitRunning` correctly orders the jump after the deadline is armed (the arming is before the `runContainer` call, so `start` is always the pre-jump base).

## Correctness: what the tests actually hold

I copied the tree and broke it five ways, running the timeout subset each time:

| Mutation | Caught? |
| --- | --- |
| `>=` → `>` in `check` | yes (unit test + the exact `4h0m0s` assertion) |
| report `timeout` instead of `spent` in the entry | yes (`want the 6h0m0s the wall clock saw`) |
| `watch` stops observing `over` | yes, two tests |
| single `time.NewTimer` instead of the ticker | yes (as the coder reported) |
| **delete both `.Round(0)` calls** | **no — the whole subset passes** |

### The gap

The fix *is* the strip; the tests decide what the deadline does with an elapsed they are handed, and never that the elapsed is the wall clock's. The submission says so honestly and gives the reason: a fake clock's monotonic reading moves with its wall one, so no fake can pull them apart. True as far as it goes — but half of it is testable, cheaply, because Go lets you ask whether a `time.Time` carries a reading at all:

```go
// A start that keeps time.Now's monotonic reading measures awake time, which is
// the fault this ticket is about: Round(0) is what makes it the wall clock's.
func TestRunDeadlineStartCarriesNoMonotonicReading(t *testing.T) {
	if d := newRunDeadline(time.Hour); d.start != d.start.Round(0) {
		t.Error("the deadline's start carries a monotonic reading, so its elapsed will be awake time")
	}
}
```

I ran that against the mutated copy (fails) and the original (passes). Without something like it, the next person who "tidies" `runClock().Round(0)` to `runClock()` — and it reads like noise — rebreaks the ticket in green. That is the one addition I would ask for. (`Desc()` also works but is documented as a debugging aid; the `== Round(0)` idiom is the one stdlib tests use.)

## Scope: what moved besides the ask

All defensible, named so the next run knows they were deliberate:

- **The deadline is now armed at `reachedContainer = true` instead of at the top of `runAgent`.** A real, small behaviour change: previously the timer started before the prompt command, the log path, the log dir and the log file were made; now it starts where the container does. That is what the doc comment always claimed ("from when the container starts"), it makes the history's `start` and the deadline's `start` the same instant, and the leftover comment at `agent.go:381-383` explains the absence. Good change; just don't let it pass unremarked.
- **`defer close(over)` moved with it** (`agent.go:509`, after `defer f.Close()` and `defer pr.Close()`), so in LIFO order it now runs *before* those two instead of after. Nothing in `watch` touches the log file or the pipe, so no consequence — but it is a defer-order change in the run's teardown, which is the sort of thing worth a line in a review.
- **`End: runClock()`** in the history (`agent.go:621`) instead of `time.Now()`. Needed for the start-to-end assertion, invisible in production, and consistent with the criterion. Note the mild asymmetry: `d.now` snapshots the var at arming while `End` reads the package var at write time — only a test could tell, and none does.
- **`config.go` is a doc comment only.** No schema, key or type change, and I confirmed there is no README/templates text about `timeout` to update.
- **Nothing else in the tree moved**: no other file references the timeout's clock semantics; `mailbox.go:147`'s poll timer and `docker.StopGrace` are left, as the ticket says they should be.

Two consequences of the new clock worth knowing, neither a defect:

- `capacity.go:208` passes the *same* `agent.RunTimeout()` to `lockAgents`, which still bounds its wait with `time.NewTimer` (`agentslock.go:167`) — awake time. So the field now means wall clock in one place and awake time in another, while the new comment says flatly "The elapsed it counts is the wall clock's". True of the deadline; the same number is also a lock-wait alarm. A clause on the doc comment would keep it from overstating itself.
- A configured timeout shorter than the check interval now overshoots up to a whole interval: a `timeout: 3s` stops at ~10s where it stopped at 3s before. Nothing here configures a timeout at all (everything runs on `DefaultAgentTimeout` = 1h) and the ticket says ten seconds is enough, so this is only a note — but `min(runDeadlineCheck, timeout)` at arming is one line and keeps the "bounded and known" claim honest for anyone who does write a short one. The two pre-existing tests needing `deadlineChecksEvery(t, 20ms)` is this same fact, and the coder handled it correctly there.

## Style

It reads like this codebase: heavy prose comments that say *why* and name the fault being avoided, the `runContainer`/`stopRun` seam extended the same way, `log.SetOutput` capture with `t.Cleanup` as in six other test files, `eventually` reused, no `t.Parallel()` anywhere so mutating the package vars is safe. Named subtests, comments that explain what a helper cannot prove (`fakeClock`'s monotonic caveat) rather than pretending. Small things, in the order I'd fix them:

- `agent.go:135-138`: the `if interval <= 0 { interval = runDeadlineCheck }` guard is unreachable in practice and half-defensive — `newRunDeadline` doesn't normalise, so a test that set `runDeadlineCheck = 0` still panics in `time.NewTicker`. Either normalise where the deadline is made or drop the guard.
- Reported elapsed carries sub-second noise: the passing test log prints `timed out after 2.000395392s`. Elsewhere the suite rounds for humans (`capacity.go:470` uses `.Round(time.Millisecond)`). `Round(time.Second)` on `spent` in the entry and the two log lines would read better in a ticket; the elapsed can only ever be at or past the deadline, so rounding down cannot make it read shorter than the budget, and `timedOutAfter` plus the existing bounds tolerate it.
- `runningSignal` (`agent_timeout_test.go:419-429`) spells the four-argument container func type twice; a `type runFunc = func(context.Context, docker.ContainerSpec, io.Writer, io.Writer) (int64, error)` alias would halve it.
- `TestRunDeadlineStartIsReadOffTheWallClock` names the start but tests that `check` reads the deadline's own clock; folding it into the unit test, or renaming, would say what it does.
- Accuracy of the write-up, not the code: it lists `stalledForeverScript` among the helpers added; that constant was already at `agent_timeout_test.go:101` and is unchanged.

---

# coder - 4c823bd2b8df

`measure-the-run-deadline-in-wall-clock-time` is complete. The wall-clock deadline was already implemented and reviewed in this task's two earlier runs; this run took the review's verdict ("take it as it stands, plus one four-line test") and closed the gap it named, along with the three smaller review notes that were cheap and honest to close. Tree left uncommitted: `src/agent.go`, `src/agent_timeout_test.go`, `src/config.go`, +723/−45.

## What this run changed

**1. The gap the review found — the strip itself was untested.** Added `TestRunDeadlineStartCarriesNoMonotonicReading`. Every other test hands the deadline an elapsed and checks what it does with it; none could notice `runClock().Round(0)` becoming `runClock()`, because a fake clock's monotonic reading moves with its wall one. The new test asks the value directly — `d.start != d.start.Round(0)` is true only of a `time.Time` that still carries a reading — and states its own premise first (`time.Now()` must carry one, or there is nothing to strip and the test says so rather than passing vacuously). Verified load-bearing: removing `.Round(0)` from `newRunDeadline` fails this test and nothing else.

**2. "The overshoot is bounded and known" is now true of short deadlines too.** `newRunDeadline` normalises the check interval: a deadline shorter than `runDeadlineCheck` is checked on the deadline (`timeout: 3s` stops by ~6s, not ~10s), and an interval of no use falls back to the new `defaultRunDeadlineCheck` const instead of panicking in `time.NewTicker`. The dead `if interval <= 0` guard in `watch` is gone — coverage confirmed it was unreachable (0%), which is what the review said. Production behaviour is unchanged for every value this project can configure: `min(10s, 1h) = 10s`. Pinned by `TestRunDeadlineIsCheckedAtLeastAsOftenAsItsDeadline` (5 cases: everyday, shorter-than-interval, zero, negative, zero timeout).

**3. The reported elapsed reads in whole seconds.** `spent = elapsed.Round(time.Second)`, so the ticket entry says `Timed out after 2s of wall clock` where it said `2.000395392s`, and it now matches the number `orc.ai watch` prints for the same run (`cmd_watch.go:407` rounds `End - Start` to the second). Rounding cannot make a run read short of its budget, because the elapsed is only ever read at or past the deadline. Pinned by an assertion in the pre-existing `TestRunAgentStopsAContainerThatOutlivesItsTimeout`.

**4. `End: deadline.now()`** instead of `runClock()`. Same value in production and in every test; it makes the comment there ("the deadline's own clock") structural rather than a coincidence of two reads of one package var. Confirmed the history's `End - Start == timeout` assertion is load-bearing: putting `time.Now()` back fails it.

**5. `config.go`, doc only.** `AgentSpec.Timeout` now names the ten-second check interval as the whole of how late a stop can be (and the clamp), and adds the clause the review asked for: the same number also bounds how long a run waits for one of this agent's slots, and *that* wait is a `time.Timer` in `lockAgents`, so it counts awake time. Without it "The elapsed it counts is the wall clock's" overstated itself. No schema, key or type change; nothing in the README/templates/config mentions timeout semantics.

**6. Naming.** `TestRunDeadlineStartIsReadOffTheWallClock` → `TestRunDeadlineCheckReadsTheClockItWasGiven`: it tests that `check` reads the deadline's own clock, and the new test is the one about the start. `fakeClock`'s and `deadlineChecksEvery`'s comments now point at the tests that cover what they cannot prove.

## Left out, deliberately

- The review's `runFunc` alias for the four-argument container func. That type is spelled out in ten places across `agent_cancel_test.go`, `agent_rpc_test.go`, `agent_timeout_test.go` and `cmd_complete_test.go`; an alias used in one helper would be the only one, which is less consistent, not more.
- `docker.StopGrace` and `mailbox.poll`, out of scope per the ticket, and the model-request timeout, which wants its own ticket.

## Verification (from `src/`)

| Command | Result |
| --- | --- |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `gofmt -l .` | silent |
| `go test -count=1 ./...` | ok — 215.6s, all three packages |
| `go test -count=1 -race ./...` | ok — 238.8s |
| `go test -count=1 -race -run 'TestRunDeadline|…Timeout|…Nudges…'` | ok, 8.6s |

The full `-race` run predates only the last comment-only edits; the deadline subset was re-run under `-race` against the final tree. `git status --porcelain --untracked-files=all` shows exactly the three files. All mutation work was done on a copy at `/tmp/mut`, never in `/work`.

Mutations tried, all caught: strip removed from the start · clamp neutered · fallback removed (zero interval reaches the deadline) · `spent` reported unrounded · history `End` back on `time.Now()`. Plus the two the earlier run recorded: every check firing, and the single `time.NewTimer` put back.

## For the commit message, the behaviour changes a reader needs

- `agents.<name>.timeout` counts wall clock from the container's start; suspended hours count against the run, and a deadline that passed during a suspend is found at the next check after the machine wakes.
- The deadline is armed at the container's start rather than at the top of `runAgent`, so `defer close(over)` moved with it and now runs before `f.Close()`/`pr.Close()` in LIFO order — the review checked this: `watch` touches neither the log file nor the pipe, so no consequence.
- Log line and ticket entry now name the elapsed and which clock it came off: `passed its <deadline> deadline after <elapsed> of wall clock`, `Timed out after <elapsed> of wall clock, against the <deadline> deadline agents.<name>.timeout gives this agent's runs`. Rounded to the second.
- Check interval is `min(10s, timeout)`; history `End` is read off the deadline's clock; `task.HistoryEntry` itself is unchanged, so nothing outside `agent.go` moved.
- Known and accepted (ticket's own words): a system clock corrected backwards moves the deadline back with it and gives the run that much extra time.

---

# review - e9ed05c887b2

## Verdict

**Take it as it stands.** All seven acceptance criteria are met, the four gate commands pass, `-race` passes, and the tests are load-bearing: I mutation-checked eleven ways of breaking this change and caught eleven of them — including the strip-of-the-monotonic-reading that the previous review said was unpinned, which is now caught by exactly one test (`TestRunDeadlineStartCarriesNoMonotonicReading`) and nothing else. What I found is five nits, all prose or one-line, none of them a reason to send the work back.

## What I ran (from `src/`; tree read-only, `/work` mounted `ro`)

| Command | Result |
| --- | --- |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `gofmt -l .` | silent |
| `go test -count=1 ./...` | ok — 217.9s, all three packages |
| `go test -count=1 -race ./...` | ok — 236.1s, no races |
| `git diff --check` | clean |
| deadline subset, `-count=8` | ok — no flakes |
| deadline subset, `-count=2 -cpu=1` | ok |

That is the whole of `checks.run` in `config.yaml`, plus `-race`. All mutation work was done on a copy at `/tmp/mut`, never in `/work`.

## The criteria, one at a time

1. **Wall-clock elapsed from the run's start.** Met. `newRunDeadline` records `runClock().Round(0)` (`agent.go:117`) and `check` compares `d.now().Round(0).Sub(d.start)` (`agent.go:139`). Stripping either operand is sufficient and stripping both is belt-and-braces; the reasoning in the comment is Go's own documented rule, and I confirmed it empirically (mutation `strip-start`, below).
2. **Stopped within one check interval of waking, same line and same entry.** Met by construction. Go's runtime timers and the poller's timerfd are `CLOCK_MONOTONIC`, so a suspend neither advances nor fires the ticker; the first post-resume tick comes within one interval of *awake* time after the wake, and it reads the whole missing span because the comparison is the wall clock's. The log line (`agent.go:535`) and the entry (`agent.go:591`) keep their shape with the elapsed added, which criterion 3 asks for. No test can suspend a machine; that limit is stated where it belongs (`runDeadline.check`, `fakeClock`, `runClock`'s var doc) rather than papered over.
3. **The elapsed reported is the wall-clock elapsed at the stop.** Met, and rounded to the second. `spent` is set inside `fire` (`agent.go:533`), read only in the `timedOut` branch (`agent.go:592`, `agent.go:595`); the write precedes `close(fired)` and the read follows the receive at `agent.go:558-561`, so it is properly ordered — `-race` across the whole suite agrees. History `End` is `deadline.now()` (`agent.go:644`), so `End - Start` is the same elapsed.
4. **Overshoot bounded and known, on a fixed interval.** Met: `defaultRunDeadlineCheck = 10s`, clamped to `min(10s, timeout)` where the deadline is shorter. The clamp is a small addition beyond the letter of the ticket and it makes the "bounded" claim honest for short deadlines; it is tested.
5. **A function of a clock, not `time.Now()` at the comparison.** Met — and pinned: making `check` read the package `runClock` instead of `d.now` fails the unit test. The seam matches `statusOptions.Now` / `watcher.Now` (`cmd_status.go:447`, `cmd_watch.go:73`).
6. **One deadline per run, not re-armed.** Met. Nothing outside `watch` touches `d.start`; nudges, output and submissions touch neither the deadline nor the watcher. Both `TestRunAgentNudgesDoNotBuyAFreshDeadline` (unchanged but for a shorter check interval) and `TestRunDeadlineWatchFiresOnce` bite — I re-armed the deadline from inside the loop and it was caught.
7. **The four named tests.** All present: `TestRunDeadlineIsWallClockElapsedNotAwakeTime` (3h59m not stopped after forty checks, stopped one minute later, log + entry + history all reading `4h0m0s`), `TestRunDeadlineJumpStopsOnTheNextCheck` (six-hour jump, stops on the next check, entry reads `6h0m0s` and not the deadline), `TestRunEndingOnItsOwnIsUnaffectedByTheDeadline`, and the unit-level `TestRunDeadlineCheckCountsWallClock`. The fake clock only moves when the test moves it, so the exact-string assertions cannot drift; I ran the run-level set eight times over and again with `GOMAXPROCS=1` and it stayed green.

## Correctness: what the tests actually hold

Eleven mutations, each applied to the copy and run against `TestRunDeadline*|TestRunAgentStopsAContainerThatOutlivesItsTimeout|TestRunAgentNudgesDoNotBuyAFreshDeadline|TestRunEndingOnItsOwnIsUnaffectedByTheDeadline`:

| Mutation | Caught | By |
| --- | --- | --- |
| `runClock().Round(0)` → `runClock()` at the start (i.e. revert the fix) | yes | `TestRunDeadlineStartCarriesNoMonotonicReading`, and nothing else |
| `>=` → `>` in `check` | yes | unit test + the wall-clock run test |
| `check` reads the package clock, not `d.now` | yes | `TestRunDeadlineCheckCountsWallClock` (all five cases) |
| entry reports the deadline instead of `spent` | yes | `TestRunDeadlineJumpStopsOnTheNextCheck` |
| `spent` reported unrounded | yes | `TestRunAgentStopsAContainerThatOutlivesItsTimeout` |
| history `End` back on `time.Now()` | yes | the `End - Start == 4h` assertion |
| clamp to `min(10s, timeout)` removed | yes | `TestRunDeadlineIsCheckedAtLeastAsOftenAsItsDeadline` |
| zero/negative-interval fallback removed | yes | same test, two cases |
| `watch` stops observing `over` | yes | `TestRunDeadlineWatchFiresOnce` + `TestRunEndingOnItsOwnIsUnaffectedByTheDeadline` (for the right reason: `the deadline stopped the run 1 time(s) after it had ended`) |
| deadline re-armed on every check | yes | the run-level tests time out |
| `defaultRunDeadlineCheck = 10s` → `time.Minute` | **no** | nothing |

The last row is the only gap I found and it is small; see nit 3.

Two things I checked by reading rather than mutating, because they are the kind of change that hides:

- **`defer close(over)` moved** (`agent.go:524`, now registered after `defer f.Close()` and `defer pr.Close()`, so in LIFO it runs *before* them). `fire` uses `stopCtx`, `stopRun`, `closeNow` and `log` — nothing that touches the log file or the stdout pipe. No consequence, but it is a teardown-order change in the run's defer chain and belongs in the commit message.
- **The window where the run ends on its own at the same instant the deadline passes.** The verdict may read `fired` before the watcher closes it, so the run is recorded as ended-and-not-timed-out while the watcher still logs and calls `stopRun` on a container that is gone. This is exactly what the old single-timer code did; it is not a regression, and the new shape is no worse.

## Things I would fix, in the order I would fix them

All of them are comment-or-one-line. None blocks a merge.

1. **`agent.go:529-532` overstates what the rounding buys.** The comment says the entry and `orc.ai watch` "give one number rather than 6h0m3.412s beside 6h0m3s". They do not. `spent` is the elapsed at the check; `watch` prints `End - Start`, and `End` is taken after the stop returns — which for a hung container means `docker.StopGrace`, ten seconds (`docker/docker.go:332`). A run that ignores SIGTERM reads `Timed out after 6h0m0s of wall clock` in the ticket and `exit 137 in 6h0m10s` in the watch report. The fake clock cannot see this because it only moves when a test moves it, so nothing advances during the stop. Either say what is true (same *second*, apart from the stop itself), or take `End` off the deadline's elapsed-at-stop rather than at exit — but that changes what `End` means for every killed run, so the comment is the cheaper half.
2. **`agent.go:530-532`: "Rounding cannot make a run read shorter than its budget" is false for budgets that are not whole seconds.** `validateAgents` refuses only `<= 0` (`config.go:1664`), so `timeout: 2400ms` loads; the elapsed at the stop is 2.4s, `Round(time.Second)` gives `2s`, and the entry then reads `Timed out after 2s of wall clock, against the 2.4s deadline` — self-contradicting in one sentence. Round up, or `if spent < timeout { spent = timeout }`, or narrow the sentence to whole-second budgets. The band is narrow (elapsed in `[n+0.4s, n+0.5s)`); nothing here configures a sub-minute timeout, so it is a correctness nit about a promise in a comment rather than something a person hits.
3. **The ten seconds itself is unpinned.** Changing `defaultRunDeadlineCheck` to a minute left the entire deadline subset green, while `config.go` now promises a person reading the setting that "the checks are ten seconds apart … which is the whole of how late a stop can be". The behaviour would still be *correct*, just later, which is exactly why a doc claim like that wants a test: one more case, or a two-line test asserting `defaultRunDeadlineCheck == 10*time.Second`, keeps the sentence from drifting.
4. **`agent_timeout_test.go:754` is the one assertion in the new set measured against the real clock** (`late > 5*interval`, i.e. one second, for a ticker wake plus a stub stop). Eight repetitions and `GOMAXPROCS=1` came out clean, so I believe it on this machine; it is nonetheless the only new assertion that can flake on a loaded box, and bounding it by *checks* between the jump and the stop instead of by wall time would say the same thing with nothing to flake on.
5. **The same argument is told three times in twenty-five lines.** `defaultRunDeadlineCheck`'s doc (`agent.go:37-48`), the `runClock`/`runDeadlineCheck` var block (`agent.go:49-60`) and `runDeadline`'s doc (`agent.go:62-79`) each re-explain that Go's timers run on the monotonic clock and stop when the machine does. This codebase is verbose on purpose, so this is a judgement call, but one of the three with two pointers would read better than three near-copies.

## Scope: what moved besides the ask

All of it defensible, named so the next run knows it was deliberate:

- **The deadline is armed at `reachedContainer = true`** rather than at the top of `runAgent`. The doc always claimed "from when the container starts", and the previous review flagged this; the leftover comment at `agent.go:396-398` explains the absence. Good change.
- **`defer close(over)` moved with it** — see the correctness section above; no consequence, worth a commit-message line. The coder's write-up names this one.
- **Not named in the write-up, and wider than the ticket's sentence:** history `Start` is now `runClock().Round(0)` for *every* run, and `End` is `deadline.now()`, so `orc.ai watch`'s `End - Start` (`cmd_watch.go:409`) is wall-clock elapsed for ordinary runs that never timed out too — a suspended night now counts in every reported elapsed, not only in a timeout's. That is consistent with the ticket's intent and I would keep it, but the next person to read the commit should have it said out loud rather than deriving it from a `Round(0)`.
- **`config.go` is doc only.** No schema, key or type change. I confirmed the new clause about the same number bounding a second, awake-counted wait is true: `capacity.go:208` passes `agent.RunTimeout()` to `lockAgents`, which arms `time.NewTimer` at `agentslock.go:147`. I also found no README, template or `config.yaml` text about timeout semantics that needed updating, so nothing was left stale.
- **`mailbox.poll` and `docker.StopGrace` untouched**, as the ticket says they should be. `task.HistoryEntry` untouched; nothing outside `agent.go` moved.

## Style

It reads like this codebase, and I checked that rather than assuming: `runClock`/`runDeadlineCheck` extend the `runContainer`/`stopRun` var-seam idiom; `now func() time.Time` mirrors `statusOptions.Now`; the log capture is `log.SetOutput` plus `t.Cleanup`, the same shape as in six other test files; `eventually` is reused rather than a new polling loop; `safeBuffer` is reused from `cmd_watch_test.go`; there is no `t.Parallel()` anywhere in the suite, so mutating the package vars for a test is safe, and every test that does restores in `t.Cleanup` before the next one runs. Comments say *why* and name the fault being avoided; `fakeClock`'s doc states what the helper cannot prove and points at the test that can. Declining the previous review's `runFunc` alias is right — the four-argument container signature is spelled out ten times across four test files, so a lone alias would be the inconsistency.

The rename `TestRunDeadlineStartIsReadOffTheWallClock` → `TestRunDeadlineCheckReadsTheClockItWasGiven` is accurate, and no comment anywhere still names the old one; no dead identifiers, no unreachable guard left in `watch`.

## Tree state

I ran nothing that writes: no formatter, no autofix, no dependency update. `/work` is mounted read-only, and I checked it anyway — `git status --porcelain --untracked-files=all` still shows exactly the three files I was handed (`src/agent.go`, `src/agent_timeout_test.go`, `src/config.go`, +723/−45), HEAD is still `32139ad`, and `cmp` against copies taken before my first command confirms all three are byte for byte what I was given.

---

# commit - 27f83b98f2fa

## Done — one commit on main's tip, checks green before and after

`git status --porcelain` handed me exactly three modified files and nothing untracked: `src/agent.go`, `src/agent_timeout_test.go`, `src/config.go` (+723/−45). All three are this task's work — no build output, no scratch, no editor leftovers — so all three were staged and committed together, once.

**Commit:** `ed3a557` *Measure a run's deadline in wall clock time, not in awake time*

The message carries what a reader of the history needs beyond the diff: the fault (Go timers on `CLOCK_MONOTONIC`, the `after 6h0m0.8s` line about a 21-hour run), the fix as a shape (`runDeadline`, the `Round(0)` strip as the whole of the trick, ticker-vs-timer and why the overshoot is one interval), and the four things a rebase-era reader would otherwise have to derive — that the deadline is now armed at `reachedContainer = true`, that `defer close(over)` moved with it and now runs before `f.Close()`/`pr.Close()` in LIFO order with no consequence, that history `Start` is stripped for *every* run and `End` reads the deadline's clock so `orc.ai watch`'s `End - Start` is wall-clock elapsed for ordinary runs too, and the ticket's own known-and-accepted backwards-clock case.

**Rebase:** `git rebase main` said *current branch is up to date* — the branch was already sitting on main's tip (`32139ad` was the merge-base before I started), so there was nothing to replay and no conflict. main did not move while I worked; it is still `32139ad`, and `git rev-list --count main..HEAD` is `1`.

## The two answers, side by side

The whole of `checks.run` (`go build ./...`, `go vet ./...`, `gofmt -l .` silent, `go test ./...`), run from `src/`:

| | commit as made | rebased tree |
| --- | --- | --- |
| `go build ./...` | ok | ok |
| `go vet ./...` | ok | ok |
| `gofmt -l .` | silent | silent |
| `go test -count=1 ./...` | ok — 216.7s | ok — 219.0s |

**passed before, passed after: done.** The rebase was a no-op on an identical tree, and I ran the four commands again rather than arguing from that. Plus `go test -race` over the deadline subset (`TestRunDeadline*`, the two pre-existing timeout tests, `TestRunEndingOnItsOwnIsUnaffectedByTheDeadline`): ok, 8.6s.

## Final state

```
ed3a557 Measure a run's deadline in wall clock time, not in awake time
32139ad Make the image and the check the project's alone, with no default and no inheritance
937c93d Merge branch 'let-a-project-say-how-it-is-checked-b6aa28e0'
```

`git merge-base --is-ancestor main HEAD` holds; `git status --porcelain --untracked-files=all` is empty; no rebase in progress and no `rebase-merge`/`rebase-apply` directories. Nothing was pushed, no history older than this run was rewritten, and no file outside the three was touched.

## For the next run

The last review's verdict was *take it as it stands*, and that is what is committed. Its five nits are **not** in this commit — the review landed after the last coder run, and fixing review comments is not a commit run's work. Two of them are about prose that claims more than the code does, so they are worth a follow-up ticket rather than silence:

- `src/agent.go:528-532` says the ticket entry and `orc.ai watch` "give one number rather than 6h0m3.412s beside 6h0m3s", and that "Rounding cannot make a run read shorter than its budget". Both are slightly false: `End` is taken after the stop returns, so a container that ignores SIGTERM reads `6h0m0s` in the ticket and `6h0m10s` in the watch report (`docker.StopGrace`); and `validateAgents` accepts a sub-second `timeout` (`2400ms` loads), where `Round(time.Second)` yields an elapsed shorter than the budget named in the same sentence.
- `config.go` now promises a person reading the setting that "the checks are ten seconds apart … which is the whole of how late a stop can be", but nothing pins `defaultRunDeadlineCheck = 10 * time.Second` — the reviewer changed it to a minute and the whole deadline subset stayed green. One assertion would close that.

Also open and known: `agent_timeout_test.go:757` (`late > 5*interval`) is the one new assertion measured against the real clock and so the only one that can flake on a loaded box; it held over eight repetitions and under `GOMAXPROCS=1` here.
