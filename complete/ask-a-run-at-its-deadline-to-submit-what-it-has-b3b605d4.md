---
id: ask-a-run-at-its-deadline-to-submit-what-it-has-b3b605d4
agent: commit
priority: 3
depends-on:
  - measure-the-run-deadline-in-wall-clock-time-7c4eacc0
decisions: 2
history:
  - {run: e1cc5702dc68, agent: coder, start: "2026-12-24T07:33:22.843794245Z", end: "2026-12-24T10:19:01.199431099Z",
    exit: 0}
  - {run: f776f2cc78c3, agent: review, start: "2026-12-24T10:19:02.520153135Z", end: "2026-12-25T03:24:46.576944316Z",
    exit: 0}
  - {run: c8e1e4d50850, agent: coder, start: "2026-12-25T03:24:50.116223491Z", end: "2026-12-25T05:11:02.719918815Z",
    exit: 0}
  - {run: a80e40037fb9, agent: review, start: "2026-12-25T05:11:03.897358324Z", end: "2026-12-25T05:42:39.926344582Z",
    exit: 0}
  - {run: 10e6ce928130, agent: coder, start: "2026-12-25T05:42:43.625399577Z", end: "2026-12-25T05:43:17.067753429Z",
    exit: 143, cancelled: true}
  - {run: bfcc5dcdf791, agent: commit, start: "2026-12-25T05:43:32.173132779Z", end: "2026-12-25T05:53:58.891229932Z",
    exit: 0}
---
# ask a run at its deadline to submit what it has

## Description

When a run passes its `timeout` it is stopped immediately: `docker.StopRun`, SIGTERM, ten seconds of
grace, kill. Anything it had not submitted is lost with the container - the ticket goes back to `blocked`
with a `# orc.ai (timeout)` entry and no work in it.

The nudges do not cover this. They fire when a turn ends without submitting, they are bounded in number,
and - this is the part that matters - they share the run's deadline, so a nudge cannot buy time past it.
A run that is still working when the clock runs out is never asked for anything.

It should be asked. Two runs this week died at the wall holding real work: a review that had written its
whole verdict (all criteria checked, the tree verified byte-for-byte) and never called `SubmitResults`,
and a coder that had a green tree. Both went back to `blocked` with nothing attached.

## Acceptance criteria

- At the deadline the run is told, in one message, to call `SubmitResults` now with what it has -
  including a half-done result - and to start nothing new. Then it is given a bounded window to do it
  in, and only then stopped.
- A submission inside the window is the run's result: the entry is recorded, the history says both that the
  run timed out and that the work arrived after it, and where the ticket goes next is decided by
  `goal_completed` and not by the timeout. A run that hands in finished work was interrupted rather than
  unsuccessful, and its stage's `next` runs as usual.
- A submission that says the goal was **not** completed does not consult `next` at all: it goes back to the
  human, in `blocked` with the partial work attached, and nothing sends it on by itself. The rule is not
  special to the deadline - `goal_completed` reaches the workflow on every submission, so a run that stops
  early and calls its work unfinished lands in the same place. The flag has been recorded since it was added
  and read by nothing in the workflow; this is the reading, and it is why the ask asks for `false`.
- What ends the grace is whichever comes first: the window, or a turn that ends without submitting. A turn
  boundary is the only place a submission can come from once the ask has gone out, so an empty turn means
  nothing more is coming and the container stops then rather than sitting out the rest of the window. Either
  way it is one stop, no further nudges, the existing `# orc.ai (timeout)` entry.
- **The message asks for `goal_completed: false`**, which is what the field exists for: the run is being
  asked to hand in work it has not finished. A submission inside the window is recorded like any other,
  so the entry says `(goal not completed)` and the history says the work arrived after the deadline -
  both facts, not one replacing the other. A run that turns out to have finished anyway may say `true`,
  and is routed on its `next` like any finished run: the ask asks for `false`, it does not assert it.
- The window is `agent.gracePeriod`, default 3m: one number for every stage, read per run and live on a
  reload, where zero or less turns the mechanism off - never ask, stop at the deadline exactly as today. Not
  per-agent, because nothing needs two different values yet and one key is cheaper to validate, document and
  test than a tree; the day a stage needs its own number is the day it moves under `agents.<name>`.
- The window is measured from the deadline, not from the moment the ask is written. A machine that wakes with
  the window already spent stops the run at once, because a window that restarted on wake would lengthen the
  deadline by whatever the lid was closed. That makes `measure-the-run-deadline-in-wall-clock-time` the other
  half of this: it lands first, and the window is measured on the elapsed time that ticket defines.
- The window is spent inside the run's slot: the container counts against `agents.<name>.limit` and the
  machine's `agent.max` for as long as it is being asked to hand work in. That is the price of the mechanism
  and the reason the default is minutes. What it does not cost is router capacity - an idle session is evicted
  there - so the bill is one orc.ai slot plus, if eviction happened, the tokens of a transcript replayed on
  the grace turn.
- The log says which of the three happened: asked and submitted, asked and not answered within the
  window, or never asked because the container was already gone.
- Tests: a run that submits finished work when asked keeps its work and its `next`; a run that submits work
  it calls unfinished keeps its work and is parked rather than handed on; a run that submits unfinished work
  without being asked - an early stop, no deadline in sight - is parked the same way; a run that ignores the
  request is stopped exactly when the window ends; a deadline missed while suspended arrives with the window
  spent and stops the run without asking; a container that has already exited when the deadline passes is
  stopped without a request being written; and the existing "nudges buy no fresh time" test still holds, since
  this is a different mechanism with a deadline of its own.

## Plan

The deadline goroutine in `runAgent` already owns the `stopRun` call and the `fired` channel. It gains
one step before stopping: write the grace prompt down the same stdin the nudges use, then wait on the same
two things the run normally waits on - a submission, or the container exiting - bounded by
`agent.gracePeriod`.

The ask carries its own prompt name, `<run>-grace`, rather than the next number in the nudge counter. The
events log and `agent.showEvents` read that name, and a stop recorded as `nudge-3` is a timeout that looks
like a nudge in every log afterwards.

**The trap is the turn boundary.** pi reads stdin at the start of a turn, not during one, so a message
written while the model is mid-turn is only seen when that turn ends. The window therefore has to cover
the rest of the current turn, which is why the default is minutes rather than seconds: the turn in
progress when the deadline fires is the one that has already been running for a while.

The message is deliberately narrower than `nudgePrompt`: that one leaves both doors open ("carry on, or
submit") because a stopped turn is not necessarily a finished one. At the deadline the clock has run out,
so it says submit, now, with whatever is there, `goal_completed: false`, and do not start anything new.

## Notes

Out of scope: changing what `timeout` means - the run still has exactly the time it was given, and the window
is a stop that happens after that time rather than a longer run - and the timeout entry's wording beyond
saying the work arrived after the deadline.

Where unfinished work goes is settled rather than open: `blocked` is the human's mailbox, so that is where it
lands, and no directory is invented for it. What tells it from a run that refused the work is the submission
heading, `(goal not completed)`, and the results themselves, which say what is missing.

Alternative considered: extend the deadline by the window rather than adding a second one. Rejected
because it makes the setting say two different things - how long a run may work, and how long it may
overrun - and every log line about the deadline would then be ambiguous.

---

# coder - e1cc5702dc68

## ask a run at its deadline to submit what it has

A run that passes its `agents.<name>.timeout` is now asked, once, to hand in what it has before its container is taken away, and gets a bounded window to do it in.

### `agent.gracePeriod` (src/config.go)

- `AgentSettings.GracePeriod *time.Duration` (`gracePeriod`), in the reserved `agent` block, documented in the file's `reload:` house style.
- `const DefaultGracePeriod = 3 * time.Minute`, with the reason for three minutes written down.
- `func (a AgentSettings) GraceWindow() time.Duration` — nil means the default; a named `0` or negative means the mechanism is off, so disabling is explicit rather than silently falling back to the default.
- Read once, with the deadline that arms it, so a reload reaches the next run's window and leaves a running window the length it started with.

### the ask and the window (src/agent.go)

- `const gracePromptSuffix = "-grace"` and `gracePrompt(left)`: the request goes down the same stdin as the nudges under id `<run>-grace`, so a log line can tell the deadline's ask from `nudge-1`. It asks for `SubmitResults` now with whatever exists, to say what is missing, to start nothing new, and for `goal_completed false` unless the work really is finished.
- `onRunOver` checks `asked` before the nudge loop, so a run that has been told to hand in what it has is never also told to carry on.
- The deadline's fire now: records `early` (work already filed when the deadline passed), logs the deadline line, then decides with three pure helpers:
  - `graceRemaining(window, elapsed, timeout)` — the window measured from the deadline, not from the noticing, so a suspended machine cannot hand a run its sleep back as extra deadline;
  - `runUp(containerOver)` — whether there is a container to talk to (`containerOver` closes the moment `runContainer` returns);
  - `whyNotAsked(window, left, containerGone)` — the one sentence naming which of the three endings this is.
- The window ends on whichever comes first: `graceTurn` (a turn ended with the ask out), `containerOver`, or the remaining length. Then exactly one stop, re-reading `runUp(containerOver)` so a run that filed and left is not stopped.
- `runAgent` now waits for its deadline goroutine (`deadlineOver`, deferred ahead of `close(over)` so it runs after the close): the stop, the ask and the stdin close belong to the run, and the slot is not handed back with them still out standing. This also removed a real race the tests found on the package's `stopRun`.

### what is recorded and where the ticket goes

- `task.HistoryEntry.Late bool` (`late: true`, only beside `timeout`), and the timeout entry a run gets after being asked and answering nothing now says it was asked and let the window run out — with the sentence keyed to `askLanded`, so a request that failed to arrive is not reported as a request the run ignored.
- `orc.ai watch` prints, beside the timeout line, that the run handed in results after the deadline and they are on the ticket — and says nothing of the kind for a run that handed in nothing.
- Hand-off: `submissions.goalCompleted(run)` is read once. Not submitted → return. Submitted with `goal_completed false` → `next` is not consulted; the ticket stays in `blocked` with the partial work and the log says so. Submitted and finished → the run gets its next stage even when the exit code is non-zero, because on a timed-out run that code is the stop's.

### logs, five ways

asked-and-submitted (`was asked and submitted inside the window: <how>`), asked-and-ignored (`was asked and handed in nothing: <how>`), and the three never-asked cases in one sentence with the reason from `whyNotAsked`: the setting turned off, the window spent before the deadline was noticed, the container already gone.

### tests

New `src/agent_grace_test.go`: finished work handed in at the deadline goes to the next stage; unfinished work at the deadline does not (and unfinished work filed *before* the deadline does not either); a run that ignores the ask is stopped when the window ends, with the timeout entry and no `late`; no ask when the window was spent before the notice; no ask when `agent.gracePeriod` is off, with the ticket keeping its original entry; plus tables for `whyNotAsked`, `graceRemaining`, `runUp` and `GraceWindow()`. `src/cmd_watch_test.go` gained `TestWatchSaysLateResultsRatherThanALostRun`. The pre-existing deadline tests in `src/agent_timeout_test.go` now set the window to 0 explicitly, since what they test is a stop at the deadline with nothing asked.

Existing semantics kept: the `# orc.ai (timeout)` entry, the `timeout` value in history, and `agents.<name>.timeout` itself, which the window does not extend.

### gates

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test -count=1 ./...` all pass (`ok github.com/CalebFrench 222s`, `docker`, `task`). Also `go test -race -count=1 ./...` clean, and `-race -count=2/3` over the grace, deadline, timeout, nudge, cancel, late, submitted, workflow and watch tests.

Tree left uncommitted: modified `src/agent.go`, `src/agent_timeout_test.go`, `src/cmd_watch.go`, `src/cmd_watch_test.go`, `src/config.go`, `src/task/task.go`; new `src/agent_grace_test.go`.

---

# review - f776f2cc78c3

## Verdict

I would not take this as it stands. One thing is in the way, and it is the mechanism itself: **the grace ask is written to the run as a bare `prompt` command, and pi refuses a second `prompt` while a turn is running** — so in the case the ticket was written for (a run still working when the clock runs out) the run never sees the ask, and the supervisor's own handling of the refusal **closes its stdin and kills it inside a few hundred milliseconds**, with the ticket then claiming the run was asked and let the whole window run out. Every "asked" test passes because its fake pi models a capability pi does not have.

Everything else is in good shape: the setting, the window arithmetic, the routing on `goal_completed`, the history's two facts, and the prose all match the ticket and the house style.

I ran: `go build ./...` (clean), `go vet ./...` (clean), `gofmt -l .` (silent), `go test -count=1 ./...`, `go test -race` over the grace/deadline/timeout/nudge/cancel subset (clean), plus one experiment of my own in a scratch copy.

## 1. The blocking defect: the ask cannot reach a run that is mid-turn

`src/agent.go:1400` `promptCommand` writes `{"id","type":"prompt","message"}` with no `streamingBehavior`. Against the pi the image actually installs (Dockerfile installs `@earendil-works/pi-coding-agent` unpinned; 1.5.0 here and in the agent image):

- `dist/modes/rpc/rpc-mode.js:298` passes `streamingBehavior: command.streamingBehavior` (unset) into `session.prompt`.
- `dist/core/agent-session.js:1684` — `if (this.isStreaming) { if (!options?.streamingBehavior) throw new Error("Agent is already processing. Specify streamingBehavior ('steer' or 'followUp') to queue the message."); }`, and `rpc-mode.js:314` catches that and emits `error(id,"prompt",msg)`, i.e. `success:false`.
- pi does **not** hold stdin until a turn boundary: `dist/modes/rpc/jsonl.js` `attachJsonlLineReader` puts a `data` handler on stdin and hands lines straight to `handleInputLine`. So the plan's premise ("pi reads stdin at the start of a turn, not during one") is wrong in a way that matters — the write succeeds immediately, and pi answers it with a refusal rather than queueing it.
- On stdin EOF, `rpc-mode.js:642` `onInputEnd → shutdown()` exits the process.

Supervisor side: `pievents.go` decodes *any* `success:false` response as `PromptRejected`, and `render.go:57` calls `onRunOver(false)`, which lands in `agent.go:551` (`endedByUs = true`) and `closeNow()`.

**Experiment.** I copied the tree to `/tmp/review` and added one test: fixture with `gracePeriod` 30s, `timeout` 300ms, and a fake pi that behaves as pi 1.5 does — turn open, second command answered `{"type":"response","command":"prompt","success":false,"error":"Agent is already processing..."}`, turn carries on, leaves when stdin closes. Result:

```
ELAPSED: 325ms   (deadline 300ms, window 30s)
STOPS: 0
run a1b2c3d4e5f6 passed its 300ms deadline after 0s of wall clock
run a1b2c3d4e5f6 is asked to submit what it has within 30s and to start nothing new
run a1b2c3d4e5f6 was asked and handed in nothing: its container went
container exited with code 0
```

and the ticket entry reads *"It was asked at the deadline to submit what it had within 30s and to start nothing new, and that window ran out with nothing submitted."* Nothing ran out; no SIGTERM was ever sent (`stops == 0`), so the same paragraph's "stopped with SIGTERM and, still running, killed 10s later" is false too. The deadline's ask makes the run die **faster** than today's stop, which is the opposite of the ticket.

Note this also makes `askLanded` (agent.go:675) mean "a line went down the pipe", not "the run was told" — and the ticket entry is written from exactly that weaker fact.

**What right looks like, in this order:**

1. Send the ask in a form pi accepts while streaming — `streamingBehavior` on the command (`"followUp"` matches the ticket's mental model of a turn of its own; `"steer"` lands at the next tool boundary and suits "start nothing new" even better). Once it is queued, the existing turn-boundary logic is actually correct: `agent-session.js:1580` says *"The low-level loop drains both queues before agent_end"*, so the first `agent_settled` after the ask really is the end of the grace turn.
2. Stop a refused *extra* command from ending the run. `PromptRejected` carries no command id, so `render` cannot tell "the run's own prompt was refused, no run started" from "your grace ask was not wanted right now". Give `PromptRejected` the `id`, and only fire `onRunOver(false)` for the run's own prompt id (or at minimum not while a grace window is open). This hazard is pre-existing for nudges and worth fixing for both.
3. Observe acceptance. pi answers a queued prompt with `disposition: "queued"|"started"`; `pievents.go` throws successful responses away. Reading that is what would let `askLanded` mean what the ticket entry says, and let the window not open on a refusal.

## 2. Acceptance criteria, one at a time

- **Asked in one message, then a bounded window, then stopped** — message text is right (agent.go:1369: submit now, say what is missing, start nothing new, `goal_completed false`); the window and stop are right in code; **fails in practice** per §1 for a mid-turn run, which is the normal case.
- **A submission inside the window is the run's result; history says timed out *and* late; `next` decided by `goal_completed`** — implemented and tested (`Late` + `Timeout` both recorded, `TestRunAgentHandsFinishedWorkInAtTheDeadlineToTheNextStage` moves the ticket to the next stage). Correct as far as the tests reach.
- **`goal_completed: false` never consults `next`, on any submission** — yes: `agent.go:898` reads the claim once, `agent.go:933` returns before `handOff` regardless of the deadline, and `TestRunAgentKeepsUnfinishedWorkFiledBeforeTheDeadlineOffTheWorkflow` covers the early-stop case. This is the strongest part of the change.
- **Grace ends on the window or an empty turn, whichever first; one stop; no further nudges** — structurally right (`graceTurn`/`containerOver`/timer at agent.go:705ish, single `stopContainer` guarded by a re-read of `runUp` at agent.go:743, `asked` checked before the nudge loop at agent.go:528). Two caveats: the first settle after the ask closes stdin, so if the ask was refused or dropped the run is killed at that boundary rather than at the window's end; and the `asked`-before-nudges guard is untested (see §4).
- **The message asks for `false`, a submission is recorded like any other, `true` is routed on `next`** — yes, all three, with the heading `(goal not completed)` asserted in a test.
- **`agent.gracePeriod`, default 3m, per run, live on reload, ≤0 off, not per-agent** — yes. `DefaultGracePeriod` and `GraceWindow()` sit beside `RunTimeout`/`NudgeCount` in `config.go`; `window := cfg.Agent.GraceWindow()` (agent.go:655) is read once per run from `holder.current()`, so a reload is the next run's and a running window keeps its length; nil is default and a named 0/negative is off.
- **Measured from the deadline, not the ask** — `graceRemaining(window, elapsed, timeout)` is the right arithmetic, table-tested, and the suspended-machine test asserts no ask is written.
- **The window costs a slot** — yes: the container is up, and both the mailbox's `defer release()` and `submissions.release` sit outside the wait, so the slot is held for the whole window. No router cost, as the ticket says.
- **The log says which of the three happened** — the five sentences are there and read well; but see §3 item 3 for a case where it reports "asked and submitted" for a submission that predates the ask.
- **Tests** — the seven listed cases are present in name; two are weaker than they look (§4).

## 3. Correctness, build and tests

`go build`, `go vet`, `gofmt -l .` all clean from `src/`. `-race` on the grace/deadline/timeout/nudge/cancel subset clean.

One failure in the full suite, and it is **not this change's**: `TestSuitePassesUnderAmbientGitEnv` (git_test.go:844) re-runs the suite, and inside that re-run `TestRunAgentStopsAContainerThatOutlivesItsTimeout` failed with "timed out after **16h46m15s**" and "the run took 7.63s". This review container's clock jumped ~16h47m mid-run (log timestamps go `2026-12-24 10:21` to `2026-12-25 03:08`); the elapsed matches the jump exactly, the outer run of the same test passed, and it passes standalone. Worth knowing it exists before someone chases it — it is the price of the deadline now being wall clock, and this test is sensitive to a clock step by construction.

Smaller correctness findings, in the order I would fix them after §1:

1. **A run that already submitted is asked again, and the log then misreads it.** `whyNotAsked` never looks at `early`, so a run that filed its results and was still mid-turn at the deadline gets "Call SubmitResults now", and the window's `if submissions.has(run)` test logs "was asked and submitted inside the window" for a submission that predates the ask. `submitResults` (tools.go:84) appends unconditionally, so answering the ask a second time writes a second entry on the ticket. The nudge loop guards exactly this (`if submissions.has(run) … nudgeSpent`); the window should too — either don't ask when `early`, or don't credit the ask with the submission that was already there.
2. **The timeout entry can state two things that did not happen.** Beyond §1: the entry asserts SIGTERM and a kill even when `stopContainer` was skipped because the container had gone. Pre-existing wording, but `askLanded`-driven text now sits next to it and compounds the falsehood. Consider writing the asked-sentence from "the ask was accepted" and, separately, only claiming the kill when one was made.
3. **`gracePrompt` can say "stopped in 0s"**: `left.Round(time.Second)` on a window with under 500ms left. The ask is only sent when `left > 0`. Round up, or word it as "at most".

Scope: the six modified files and one new file are all in the ticket's remit. Two things I'd flag as judgment calls rather than overreach — dropping `"; stopping the container"` from the deadline log line is necessary now that a deadline may not stop anything, but the two `agent_timeout_test.go` assertions that were loosened to match now assert only a prefix and say nothing about what follows the deadline line; and the `cmd_watch.go` late line is keyed on `e.Late` alone, which is safe only because `MarshalYAML` refuses to write `late` beside a zero `Timeout` — `finish`'s neighbour branch reads `e.Timeout` directly.

## 4. Where the tests do not reach

- **The fake pi models a protocol pi does not have.** `fakePiAskedScript` and `fakePiIgnoresTheAskScript` sit at a `read -r cmd` with the turn open and act on whatever arrives. Real pi answers that command `success:false`. So the three tests that exercise the ask pass on a path production cannot take, and `TestRunAgentStopsARunThatIgnoresTheAskWhenTheWindowEnds` measures a window that would never have opened. The fix should come with a fake that refuses a mid-turn prompt the way `agent-session.js:1684` does, and with the accepted-ask fake asserting a *queued* disposition.
- **The "container already gone at the deadline" criterion is covered only as arithmetic.** `whyNotAsked(..., gone: true)` and `runUp` are table-tested; no run reaches that branch. The file explains the race honestly, but the ticket asked for the behaviour, and the experiment in §1 shows the branch is reachable for real and reports something misleading when it happens.
- **The nudge/window interaction is untested.** The two deadline tests now call `withWindow(t, cfg, 0)`, so nothing tests that a run already nudged one or two times is *asked* at the deadline and not nudged again — the `asked.Load()` guard at agent.go:528 has no test. With the default window now on, that guard is on the hot path.

## 5. How it reads

Consistent with the file: the pure helpers (`graceRemaining`, `runUp`, `whyNotAsked`) each carry the reason they exist, `GraceWindow()` sits with its siblings, the `reload:` note is in house style, `DefaultGracePeriod` argues for three minutes instead of asserting it, test names are sentences, and `Late`'s doc in `task/task.go` says why two facts are not one. The `late:` marshal guard and the `withWindow` "off is spelled -1, not nil" comment are the kind of thing this codebase does well.

Nits:

- `asked` / `askLanded` / `askedOut` are three near-identical names for three different facts (a request was attempted; it reached the pipe; the window opened). The local one is used twice. Rename to what each means, and fix `askLanded`'s meaning per §1.
- agent.go:791 prints "handed in work after the deadline" *above* the "container exited with code N" line — this file's habit is the fact first and the interpretation after.
- The five-line `late` block at agent.go:776-778 and the separate log block at 786-792 are the same fact told twice a screen apart; one home for it would read better.

## For the next agent

Fix delivery first (§1 steps 1-2), then re-run the ask tests against a fake that refuses mid-turn prompts. Expect `TestRunAgentStopsAContainerThatOutlivesItsTimeout` to fail only under a clock step, and to be green standalone. The routing half of this change — `goal_completed` reaching the workflow, `late` beside `timeout` in history, the watch line — is sound and should not need rework.

---

# coder - c8e1e4d50850

## What the run did

A run that reaches `agents.<name>.timeout` is now asked for its work before it is taken away, given a bounded window to hand it in, and routed on what it says — and the ask is written in the one form a mid-turn `pi` will actually take.

### The ask

At the deadline, one message goes down the same stdin the nudges used (`src/agent.go`):

> *Your run has passed its deadline. Its container is stopped in 2m30s whatever happens next. Call `SubmitResults` now with what you have. Say what is missing and set `goal_completed` false… If the work is in fact finished, say true. Start nothing new… Submit, then stop.*

`gracePrompt` is narrower than `nudgePrompt`: one thing to do, no time for anything else.

### The window is the deadline's, not the ask's

`graceRemaining(window, elapsed, timeout)` answers `window - (elapsed - timeout)`, so the seconds between the deadline passing and a suspended machine noticing it are **spent, not added**. `whyNotAsked` names the four reasons nothing is asked — window off in a config file, results already filed, window spent before the deadline was noticed, container already gone — in the order a person can act on, and the log says which it was.

### A submission inside the window is the run's result

`history` gets `Timeout` **and** the new `Late` (`task.HistoryEntry.Late`, yaml `late`, printed only beside `timeout`), and routing follows `goal_completed`: `true` → `agents.<name>.next` like any finished run (the run's exit code is the deadline's, not the run's); `false` → no `next` consulted, ticket stays in `blocked` with the partial work on it. `orc.ai watch` says both facts: the timeout line plus `run <id> handed in results after the deadline; they are on the ticket`.

### The window ends on the first of

its own length · a turn ending (answered or ignored) · the container going. A container still up is then stopped once — SIGTERM, kill after `docker.StopGrace`.

### Setting

`agent.gracePeriod` (`*time.Duration`, `AgentSettings`), default `DefaultGracePeriod = 3 * time.Minute`; zero or negative turns the mechanism off and no ask is written. Read once per run, so a reload is the next run's and a running window keeps its length. It is spent inside the run's slot — documented on the field.

## The protocol defect this exposed (and fixed)

`pi` 1.5.0 rpc mode refuses a prompt written while a turn is streaming: *"Agent is already processing. Specify streamingBehavior ('steer' or 'followUp') to queue the message."* A bare ask would have been refused — and worse, `render` treated **any** `PromptRejected` as "no run ever started" and ended a healthy run, so the ask would have killed the runs it was written to save. Verified against the installed pi (`core/agent-session.js`, `modes/rpc/rpc-mode.js`): dispositions are `started`/`queued`/`handled`, responses are `{id, type:"response", command, success, data|error}`, and `agent_settled` fires only when the run loop has nothing left — so a steer is delivered inside the turn and the settle is the honest end of the window.

- `PromptAccepted{ID, Disposition}` is a new event; `PromptRejected` now carries the **command id**.
- `render(..., runID, onRunOver, onPromptAnswer)` — only a refusal of the run's *own* prompt id ends the run; every answer is forwarded by id.
- `promptCommand(id, prompt, behavior)`: the run's prompt carries none, **nudges carry `followUp`** (they go out at a turn boundary), **the ask carries `steer`** (it must land as early as it can).
- "Was the run told" is `pi`'s answer, not a pipe write: `askSent` (bytes reached stdin) vs `runWasTold` (`pi` took the message). The timeout entry only claims the run was asked when it was, and only claims a SIGTERM/kill when `containerStopped` is true.
- The ask's write is **bounded by its own window** (`landed` channel + `closeNow` on give-up): an `io.Pipe` blocks on a reader that reads nothing, and this goroutine owns stopping the container — an unbounded write would hold a run the deadline promised to stop, holding a slot.

## Tests (`src/agent_grace_test.go`, new, 1179 lines; plus 1 watch test)

A harness (`askedRun`) runs the real `runAgent` against shell fakes that hold the real rpc rule — a command naming `streamingBehavior` is accepted (`queued`), a bare one is refused — and records every command written, so the ask is asserted to be a *steer*, not merely "a message". Stubs stand in for `runContainer`/`stopRun` (SIGTERM, then kill), and the **stop count** is a first-class assertion.

- `TestRunAgentAsksAMidTurnRunAndHandsItsAnswerToTheNextStage` — finished work at the deadline → `active/`, agent `review`, `Timeout && Late`.
- `TestRunAgentKeepsUnfinishedWorkOffTheWorkflow` — `goal_completed false` at the deadline → stays `blocked`, `Decisions == 0`.
- `TestRunAgentKeepsUnfinishedWorkOffTheWorkflowWithoutADeadline` — the routing is the answer's, not the clock's.
- `TestRunAgentStopsARunThatIgnoresTheAskWhenTheWindowEnds` — one stop, at deadline+window, and the entry says it was asked and let the window go.
- `TestRunAgentStopsWithoutAskingWhenTheDeadlineWasMissed` — checked 1s against a 1.5s deadline and 100ms window: stopped with no ask, log says the *machine* spent the time.
- `TestRunAgentStopsNothingWhenTheContainerGoesBeforeItAnswers` — nothing stopped, and the entry recites no kill that never happened and no ask `pi` never took.
- `TestRunAgentDoesNotAskARunWhoseResultsAreAlreadyFiled`, `TestRunAgentStopsAtOnceWhenTheRunWasNeverTold`, `TestRunAgentAsksAtTheDeadlineAfterANudge` (prompt, nudge `followUp`, ask `steer`, in that order, nothing after), `TestRunAgentKeepsTheGraceWindowOutOfTheWayWhenTheRunEndsOnTime`.
- Units: `gracePeriod` read from a config file, default, zero/negative-off; `graceRemaining` table; `wholeSeconds` (a promise never says `0s`); `whyNotAsked` table; `TestARefusedNudgeEndsNothing` and `TestTheRunOwnRefusalStillEndsIt`.
- `TestRunAgentNudgesDoNotBuyAFreshDeadline` and the wall-clock deadline tests still hold, with the window explicitly off and a note saying which test covers what is between the deadline and the stop.

## Checks

From `src/`: `gofmt -l .` prints nothing; `go build ./...`, `go vet ./...` clean; `go test ./...` ok (231s); `go test -race .` ok (254s), zero `DATA RACE`. Tree left uncommitted (9 files modified, 1 added).

## One thing deliberately left out

"Container gone *before* the deadline was noticed" is covered by the decision function (`whyNotAsked`, both orderings) and end-to-end by a container that goes *at* the ask, not by an end-to-end early-exit case: a container that exits before the deadline is judged a **cancel** by the pre-existing verdict, and the race between the verdict and the checker cannot be made deterministic through a fake process without changing what an early exit means.

---

# review - a80e40037fb9

**Taken as it stands.** The blocking protocol defect from the earlier round is fixed and independently verified against the pi that is actually installed, every acceptance criterion in the ticket is met and tested, and build/vet/gofmt/`go test ./...` (plain and `-race`) are green on these bytes. What is left is four wording/robustness nits, none blocking.

**Which bytes this review describes.** The branch is `ask-a-run-at-its-deadline-to-submit-what-it-has-b3b605d4`, HEAD `f8d0547 Merge branch 'measure-the-run-deadline-in-wall-clock-time-7c4eacc0'`, work uncommitted. An earlier version of this work was on disk at the start of this session and was replaced by the version reviewed here (`src/agent.go` mtime `2026-12-25 04:58:59`); everything below describes only the content hashed here, and every command was run against it:

- `git diff | sha256sum` = `c103b587b43416475f54dc62601063642691614309e965c3ead5d864640e0cf8`
- `md5sum src/agent.go` = `b4b6e16a174bc1819b7ba0eae9852f95`, `src/agent_grace_test.go` = `83bb4ed8438f79f4f9e12cced9febb02`

Both hashes re-checked after the last test run: identical.

## 1. Does it do what the ticket asks

| Criterion | Where | Verdict |
|---|---|---|
| At the deadline the run is told once, in one message: submit now with what you have, including half-done work, start nothing new | `agent.go:739 askForResults` → one `promptCommand(run+"-grace", gracePrompt(left), steer)`; `gracePrompt` (`agent.go:1559`) says "Call SubmitResults now with what you have", "set `goal_completed` false", "If the work is in fact finished, say true", "Start nothing new: no edits, no commands, no new files, no new reading" | met; `TestRunAgentAsksAMidTurnRunAndHandsItsAnswerToTheNextStage` asserts the ask's id, its text and that the fake took exactly two commands |
| A bounded grace window, and only then be stopped | `left = graceRemaining(window, elapsed, timeout)`; `end := time.NewTimer(left)` armed *before* the write; `if runUp(containerOver) { containerStopped = true; stopContainer() }` after the window | met |
| A submission inside the window is the run's result; the entry is recorded; history says both `timeout` and `late` | `late = !early && submissions.has(run)` (`agent.go:958`), `entry.Timeout`/`entry.Late`; `task.MarshalYAML` writes `late` only beside a non-zero `timeout` | met; asserted on the ticket read back from disk (`h.Timeout == 0 \|\| !h.Late`) in both the finished and unfinished cases |
| Where the ticket goes next is decided by `goal_completed`, not by the timeout | `if runFailed \|\| code != 0 { if !timedOut { return } ; log "…stopped by its deadline after submitting: the exit code is the stop's, so its next stage runs" }` then `handOff` | met; `…HandsItsAnswerToTheNextStage` checks the ticket lands in `active/` naming `review` despite exit 137 |
| `goal_completed: false` never consults `next` — for any submission, not only the deadline grace | `if !completed { log; return }` ahead of the exit-code gate (`agent.go:1113`) | met. **This is the one change with reach beyond the deadline path**: at HEAD the routing gate was `runFailed \|\| code != 0 \|\| !submissions.has(run)` and `completed` was written to history only, so an on-time run submitting `false` *was* handed on. That reversal is what the ticket asks for, and `TestRunAgentKeepsUnfinishedWorkOffTheWorkflowWithoutADeadline` pins it. No pre-existing test asserted the old routing (`TestRunAgentRecordsAnUnfinishedSubmission` runs with no `next`), so nothing was quietly rewritten to match |
| The window ends on whichever comes first: its length, a turn ending without submission, the container going | the `told` select on `graceTurn` / `containerOver` / `end.C`, and the inner wait when the run filed and is leaving | met; all three endings have a test and a distinct log phrase |
| One final stop, no further nudges after the ask | `pastDeadline.Store(true)` at the top of the fire callback gates `nudge()` (`agent.go:525`); `askSent` gates `onRunOver`; the single `stopContainer` is re-guarded by `runUp` so a run that filed and left is not stopped | met; `TestRunAgentAsksAtTheDeadlineAfterANudge` asserts prompt / `-nudge-1` / `-grace` and *nothing after*; the stop stub counts and tests assert 0 or exactly 1 |
| `agent.gracePeriod`, default 3m, read per run, live on reload for the next run, zero or less disables, not per-agent | `config.go:525` (`*time.Duration`, `yaml:"gracePeriod"`, `reload:` note "read when a run's deadline is armed"), `GraceWindow()`, `DefaultGracePeriod = 3 * time.Minute`, `window := cfg.Agent.GraceWindow()` read once inside `runAgent` | met; `TestGraceWindowIsTheDefaultWithoutAConfigSetting` even pins the default to the three minutes the ticket names |
| The window is measured from the deadline, not from when the ask is noticed | `graceRemaining` (`agent.go:135`); the timer is armed for `left`, not `window` | met; `TestTheWindowIsMeasuredFromTheDeadlineNotTheAsk` + end-to-end `TestRunAgentStopsWithoutAskingWhenTheDeadlineWasMissed` |
| The container still counts against agent and machine limits during the window | the window runs inside `runAgent`, which returns only after the stop; documented on the setting ("The window is spent inside the run's slot…") | met by construction. No test — nothing in the ticket's test list asks for one, and the slot's lifetime is not the window's code |
| The log distinguishes asked-and-submitted / asked-and-not-answered / never-asked-because-gone — and here also disabled, already-filed, window-spent | `whyNotAsked` (`agent.go:181`, four reasons, ordered "the thing a person can change first"), `report()`'s two endings, the refusal line "the ask was refused - …", "handed in work after the deadline, inside the %s window", and `watch`'s new "handed in results after the deadline; they are on the ticket" | met, one wording wart in (b) below |
| Required tests, incl. "nudges buy no fresh time" still holds | all seven present; `TestRunAgentNudgesDoNotBuyAFreshDeadline` keeps its shape with `withWindow(t, cfg, 0)` and still asserts one nudge, one deadline, one stop | met |

## 2. Is it correct

Commands, all run from `/work/src`, none of which writes to the tree:

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — printed nothing
- `go test -count=1 ./...` — `ok github.com/CalebFrench 231.1s`, `ok .../docker`, `ok .../task`; no `FAIL`, no `SKIP`
- `go test -race -count=1 ./...` — `ok 250.2s`, zero `DATA RACE`
- `go test -race -count=2` over the grace/deadline/nudge/cancel/watch set — `ok 58.4s`

**The thing the previous round blocked on is genuinely fixed.** I checked the installed `@earendil-works/pi-coding-agent@1.5.0` rather than trusting the run's account:

- `dist/mode-rpc.js` reads `streamingBehavior` off the `prompt` command; `agent-session.js:1684-1694` throws `Agent is already processing. Specify streamingBehavior ('steer' or 'followUp') to queue the message.` when `isStreaming` and the field is absent, and `_queueSteer`/`_queueFollowUp` return the disposition, answered as `success(id,"prompt",{disposition})` — exactly the shape `wireEvent.Data.Disposition` now decodes.
- `steer` for the ask and `followUp` for nudges are the right choice for their timing, and both are now *required* to be non-refused mid-turn: `askForResults` uses `steerBehavior`, `nudge()` uses `followUpBehavior`, and the run's own prompt carries none (`omitempty`), which is correct since nothing is streaming before it.
- The window's premise — "a turn boundary is the only place a submission can come from once the ask has gone out" — holds: `agent-loop.js:191` drains steering after `turn_end` and before `agent_end`, and `agent-session.js` keeps continuing while `agent.hasQueuedMessages()` (lines 1557/1582), so a steer queued near the end of a turn still gets its run before `agent_settled`. `isStreaming` is cleared in `_emitAgentSettled` *before* the record is written, so a nudge written at a settle starts its own turn rather than being refused — which is also a latent pre-existing nudge bug this closes.
- `render` now ends the run only on a refusal whose id is the run's own, and hands every answer up keyed by id; `onAskAnswer` drops everything but `<run>-grace` and cannot block the renderer. `TestARefusedNudgeEndsNothing` and `TestTheRunOwnRefusalStillEndsIt` cover both halves, and the fake pi scripts now implement the real rpc rule instead of accepting anything.

**Concurrency.** The handoff discipline is stated and used consistently: `pastDeadline`/`askSent`/`runWasTold` are atomics; `spent`/`early` are published by `close(fired)` and everything the window writes (`askedFor`, `containerStopped`) by `close(checked)`, both read only inside the `timedOut` guard; `containerOver` is a separate channel from `over` precisely so the window doesn't wait on the verdict. `defer func(){ <-deadlineOver }()` is registered ahead of `close(over)` (so it runs after it) and every wait inside the fire callback is bounded by the window's timer or the stop's own context, so `runAgent` cannot strand a goroutine or hand back a slot over a container still being stopped. The `-race -count=2` run over these tests is clean.

**Robustness details I checked and liked:** `askSent` is stored before the write and left stored on failure, so no nudge can contradict the ask in any branch; the ask's write is bounded by the window (`landed` + `closeNow()`), so a container that is up but reading nothing cannot leave the deadline goroutine blocked holding a run it promised to stop; `pendingAnswer()` exists because the runtime cannot rank two ready select cases and "was the run told" is what the ticket entry is written from; the timeout entry no longer asserts a SIGTERM-and-kill or an ask that may not have happened.

**Residual risk, not a defect of this change:** the mechanism now depends on pi's `streamingBehavior`/`disposition` field names, and `Dockerfile` installs pi unpinned. If pi renames them the ask degrades to "refused → stopped at the deadline" — today's behaviour, and the log says `the ask was refused`, so the failure mode is safe and legible. There is also an inherent sliver in pi's own loop (a steer queued between the loop's last `hasQueuedMessages()` and `agent_settled` would be taken and never shown); the supervisor reports that honestly as "the turn it was asked in ended" and stops.

## 3. Is it in the style of the rest of the codebase

Yes, closely. Rationale-first comments in the house voice, including the "what this is *not*" framing (`gracePromptSuffix` "is not a nudge number because it is not a nudge"); the new setting carries the `reload:` note the other 30-odd settings carry; the decisions are pulled into one purpose-named helper each (`graceRemaining`, `runUp`, `wholeSeconds`, `whyNotAsked`, `askForResults`, `report`) so the fire callback reads as a narrative; the happens-before arguments are written down the way the deadline code already did it; the log and ticket sentences name the setting and the number a person would act on (`agent.gracePeriod is 0s, which turns the window off`); tests are named as claims about behaviour and assert on the ticket read back from disk. No new globals, no new dependencies, no `os.Environ()`-into-git hazard introduced (the one `os.Environ()` is the fake-pi stub, and `TestSuitePassesUnderAmbientGitEnv` still passes).

## 4. Scope

Nine modified files plus `src/agent_grace_test.go`, all in remit: `agent.go` (mechanism), `config.go` (setting), `task/task.go` (`late`), `cmd_watch.go` (6 lines reporting it), `pievents.go`/`render.go` (the ask's delivery and id-keyed refusals — not named by the ticket, but they *are* "the ask reaches the run", and the change is additive), and three test files. No `config.yaml`, `Dockerfile`, `AGENTS.md` or unrelated churn; no dead code, no `TODO`, no stray printing.

## 5. What I would change (none of it blocking; I changed nothing)

- **(a) one flake window in `TestRunAgentStopsWithoutAskingWhenTheDeadlineWasMissed`.** interval 1s, timeout 1.5s, window 100ms: the test is only right while the firing tick lands ≥1.6s after the start. A tick delayed ~500-600ms fires with `0 < left ≤ 100ms`, the ask goes out, and `len(lines) != 1` fails. I'd cut the window to ~20ms (a 10ms-wide bad interval instead of 100ms) or state the timeout as a multiple of the interval; the fake-clock helper can't be used here because a real window has to be waited out.
- **(b) `report()`'s label.** "was asked and handed in nothing: its container went before it answered the ask" is self-contradicting — that path is the ask written and never taken. I'd let the not-told endings read `the ask went out and nothing answered it: …`, keeping "was asked and …" for endings after pi took the message.
- **(c) `cmd_watch.finish` keys the new line on `e.Late` alone**, so a hand-edited `late: true` with no `timeout` prints "after the deadline" under "finished". `e.Timeout > 0 && e.Late` matches what `MarshalYAML` will write and what `runAgent` can set.
- **(d) a small coverage trade** in `agent_timeout_test.go`: dropping `"; stopping the container"` from two assertions leaves the replacement sentence (`is stopped without being asked to hand in what it has: agent.gracePeriod is 0s…`) unasserted end-to-end. The stop itself is still asserted via `stopAsked` and the reason is unit-tested, so this is thin rather than missing; one `strings.Contains` in `TestRunAgentStopsAContainerThatOutlivesItsTimeout` closes it.
- **(e)** an optional line in `Dockerfile`'s comment noting that the rpc `prompt` protocol — `streamingBehavior` and `disposition` — is now part of what the unpinned pi install has to keep providing.

## 6. Tree state

Unchanged, byte for byte, as handed. `/work` is mounted read-only (`/dev/mapper/luks-088d5434-… on /work type ext4 (ro,relatime)`, so nothing here *could* be written); `git status --porcelain` shows the same nine ` M` entries and the one `??` (`src/agent_grace_test.go`) as when the run started; HEAD is still `f8d0547`; the diff and file hashes above are identical before and after the test runs. No formatter, autofixer, `go mod tidy`/`go get`, or lockfile update was run — nothing was changed anywhere, and nothing was written back.

---

# orc.ai (cancel) - 10e6ce928130

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 10e6ce928130
Log: /home/cfrench/src/orc.ai/logs/ask-a-run-at-its-deadline-to-submit-what-it-has-b3b605d4/coder-10e6ce928130.log

---

# commit - bfcc5dcdf791

## Committed and on top of main — one commit, checks green before and after

### 1. What the tree held, and what was staged

`git status --porcelain` at the start showed exactly ten paths, all of them this task's work and nothing else — no build output, no scratch file, no editor leftovers:

```
 M src/agent.go            M src/cmd_watch.go       M src/pievents.go   M src/task/task.go
 M src/agent_timeout_test.go  M src/cmd_watch_test.go  M src/render.go   M src/render_test.go
 M src/config.go           ?? src/agent_grace_test.go
```

All ten staged, none left behind. `/tickets/`, `/logs/`, `/orc-agent/`, `/bin/` are gitignored and none of them appeared. `git status --porcelain` after the commit, and again after the checks, prints nothing.

### 2. The commit

`14f0a28 Ask a run at its deadline to hand in what it has before its container goes` — one commit on `ask-a-run-at-its-deadline-to-submit-what-it-has-b3b605d4`, 762 insertions / 66 deletions over the ten files. The message records the mechanism (`agent.gracePeriod`, `DefaultGracePeriod`, `GraceWindow()`; `graceRemaining`, `runUp`, `wholeSeconds`, `whyNotAsked`; the `<run>-grace` ask, `gracePrompt`, the three-way end of the window, the single re-guarded stop), the rpc-protocol half (`PromptAccepted{ID, Disposition}`, `PromptRejected.ID`, `render(..., runID, onRunOver, onPromptAnswer)`, `streamingBehavior` — steer for the ask, `followUp` for nudges, none for the run's own prompt), what is recorded (`HistoryEntry.Late`, `late` only beside a non-zero `timeout`, the timeout entry now claiming a stop only when one was made and an ask only when `runWasTold`, the `watch` line), the routing on `goal_completed`, and the test file.

### 3. The commit as it stood, before anything moved

From `src/`, the four commands `config.yaml`'s `checks.run` names:

| check | result |
|---|---|
| `go build ./...` | clean (it did resolve modules into `GOCACHE=/tmp/.cache/go-build`; nothing written to the tree) |
| `go vet ./...` | clean |
| `gofmt -l .` | printed nothing |
| `go test -count=1 ./...` | `ok github.com/CalebFrench 229.220s`, `ok .../docker 0.002s`, `ok .../task 0.008s` |

### 4. Bringing the branch onto main

`main` had not moved: it was already `f8d0547`, the parent of the new commit — the branch was sitting on main's tip with its work uncommitted. `git rebase main` therefore printed `Current branch ask-a-run-at-its-deadline-to-submit-what-it-has-b3b605d4 is up to date.` No commit was replayed, no conflict surfaced, nothing was resolved, nothing was dropped. HEAD is the same commit object before and after (`14f0a28`), which is the strongest possible form of "the rebase changed nothing".

No rebase left in progress (`rebase-merge` and `rebase-apply` both absent from the worktree's gitdir), and the tree is clean.

### 5. The rebased tree, checked the same way

| check | before the rebase | after the rebase |
|---|---|---|
| `go build ./...` | clean | clean |
| `go vet ./...` | clean | clean |
| `gofmt -l .` | silent | silent |
| `go test -count=1 ./...` | ok (229.2s) | ok (229.1s) |

**Diagnosis: passed before, passed after — done.** Nothing to attribute to main, and nothing of this task's breakage to hand on.

### 6. Where it ended

```
$ git log --oneline -3
14f0a28 Ask a run at its deadline to hand in what it has before its container goes
f8d0547 Merge branch 'measure-the-run-deadline-in-wall-clock-time-7c4eacc0'
ed3a557 Measure a run's deadline in wall clock time, not in awake time

$ git merge-base --is-ancestor main HEAD   -> main IS an ancestor of HEAD
$ git rev-list --count main..HEAD          -> 1
$ git status --porcelain                   -> (nothing)
```

One commit on top of main's tip, main checked again at the end and still `f8d0547`, so no second rebase was needed. Nothing was pushed, nothing was forced, no history that predates this run was rewritten, and no file outside this task's ten was touched.

### 7. What the next agent needs to know

- **The review's four non-blocking nits are still in the code, deliberately.** The last review verdict was "Taken as it stands" with (a) a flake window in `TestRunAgentStopsWithoutAskingWhenTheDeadlineWasMissed` (interval 1s against a 1.5s deadline and a 100ms window — a ~500ms tick delay makes the ask go out and `len(lines) != 1` fails), (b) `report()`'s self-contradicting label "was asked and handed in nothing: its container went before it answered the ask" on the path where the ask was written and never taken, (c) `cmd_watch.finish` keying the new line on `e.Late` alone rather than `e.Timeout > 0 && e.Late`, and (d) the two loosened assertions in `agent_timeout_test.go` leaving the "agent.gracePeriod is 0s…" sentence unasserted end-to-end. A commit run fixes conflicts, not nits, so none was edited.
- **One known sensitivity, pre-existing in this shape and not seen in either run here:** `TestRunAgentStopsAContainerThatOutlivesItsTimeout` measures the deadline in wall clock now, so a system-clock step during the run makes it fail (an earlier review caught one failing with a 16h46m elapsed after the container's clock jumped). It passes standalone and passed in both of the runs above.
- `orc.ai complete` will re-run these same four commands in a container from `docker.image` with the repository mounted read-only at `/work`; both here were green from `src/` with a cold-ish build cache, so nothing in the check depends on this container's state.
