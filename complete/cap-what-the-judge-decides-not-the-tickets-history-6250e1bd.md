---
id: cap-what-the-judge-decides-not-the-tickets-history-6250e1bd
agent: commit
priority: 3
history:
  - {run: a936b9ee4a98, agent: coder, start: "2026-11-18T18:57:02.798589746Z", end: "2026-11-18T19:51:24.909685063Z",
    exit: 0}
  - {run: 0df0a6a078b9, agent: review, start: "2026-11-18T19:51:26.084165774Z", end: "2026-11-18T20:12:07.566451091Z",
    exit: 0}
  - {run: dd332eb2d37b, agent: coder, start: "2026-11-18T20:12:10.622502882Z", end: "2026-11-18T20:32:26.056178578Z",
    exit: 0}
  - {run: 2e670970c492, agent: review, start: "2026-11-18T20:32:27.507728271Z", end: "2026-11-18T20:58:00.661498782Z",
    exit: 0}
  - {run: 3899c36ecb9c, agent: commit, start: "2026-11-18T20:58:08.505667409Z", end: "2026-11-18T21:05:11.724548809Z",
    exit: 0}
---
# cap what the judge decides, not the ticket's history

## Description

`agent.maxHops` is meant to stop a ticket bouncing between stages for ever. It counts
`handoffs(header.History)`: every run in the ticket's history after the first one. So it counts
runs a person sent, runs a person cancelled, runs that timed out, and runs that died with an
empty log - none of which are the workflow deciding anything. A ticket that has been interrupted
a few times is capped out before it ever loops, and then it parks for good.

The ticket this was found on, `status-shows-the-mailbox-at-a-glance-18281fba`, has seven history
entries. Six of them counted against a cap of six, and the six were: a four-hour timeout, a run
with a zero-byte log, a run killed mid-edit, the run that looped on `echo submit` and was
cancelled, one good run, and a review cancelled ten seconds in. It had made exactly **one**
hand-off of its own, the coder to review, when the cap refused the second.

The cap belongs on the decision, not on the file: how many times has this ticket's judge been
asked and answered about it. A person sending a ticket is not the judge looping. Neither is a
timeout, a cancel, or a crashed container.

## Acceptance criteria

- The ticket records how many times the decision model has been asked about it, and `maxHops` is
  compared against that count rather than against the length of the history.
- Exactly the hand-offs that ask a model increment it: a two-candidate stage that gets an answer
  above the threshold. Nothing else does - not `task send`, not `task approve`, not
  `task cancel`, not a timeout, not a run that ended without submitting, not a single-candidate
  hand-off that no model was asked about.
- The count is written to the ticket when the decision is made, before the next run starts, so a
  server that is restarted between the decision and the run still holds it. It survives a reload
  and a restart; a ticket written by hand without the field counts as zero.
- The refusal names what was counted and the cap, in the terms a person reads: what has happened
  to this ticket six times, and that it stays in `blocked` as a result. It does not say "changed
  hands", which is what made the old message misleading.
- A ticket sent by hand six times and never decided by a model is never capped.
- Tests: six answered decisions park the ticket and five do not; a `task send` between decisions
  changes nothing; a cancelled run and a timed-out run change nothing; a single-candidate hand-off
  changes nothing; the counter survives a server restart and a reload; a hand-written ticket
  without the field is not capped on its first decision.

## Plan

A field on the header - `decisions: 3` - written where the hand-off is decided, which is already
a place that freezes the file, rewrites it and renames it back, so the write is one more setting
in a step that exists rather than a new one. `handoffCount` replaces `handoffs`, and
`hopLimit` compares against the header's number.

Counting in the header rather than in the history keeps it honest across a restart, which is the
reason the old count read the file in the first place; it is the same argument, with a counter
that means what its name says.

## Notes

Considered and not chosen: counting per pair of stages (so `review -> coder` can happen six times
independently of `coder -> review`). It is a finer loop detector, but a ticket that alternates
two stages is one loop, and per-pair counting would let it run six times around each edge.

Out of scope: changing the default of six, and any question about what the judge should decide -
this ticket is only about what gets counted.

---

# coder - a936b9ee4a98

# Cap what the judge decides, not the ticket's history

`agent.maxHops` now caps the number of times a decision model has been asked about a ticket and given an answer the workflow acted on. That count is a field on the ticket, not a reading of its history.

## What changed

**`src/task/task.go`** — new header field:

```go
Decisions int `yaml:"decisions,omitempty"`
```

`omitempty`, so a ticket nobody has decided anything about keeps the frontmatter it has today. Absent reads as zero; a hand-written ticket is therefore an undecided ticket.

**`src/workflow.go`** — `handoffs(history []task.HistoryEntry) int` is gone; `decisionCount(header task.Header) int` reads `header.Decisions` (negative read as zero) and is what `handOff` compares against `cfg.Agent.HopLimit()`, still *before* any model is asked. The increment happens once, after `decideStage` returns a stage the workflow acts on, and is written as part of the same move:

- hand-off to an agent → `handTo(..., decisions)` → `setTaskHandoff` writes agent and count in the one rewrite of the frozen file, before `unfreeze` publishes it for the next run;
- an answered decision that leaves the ticket where it was (`blocked`, or `complete` when the complete command refuses) → `recordDecisions`, the same freeze / rewrite / publish inside the directory it is already in;
- single-candidate hand-off, refused decision, under-threshold answer, an unparseable answer, no decision model, and every path that returns before the switch (failed, cancelled, timed out, never-submitted runs — `runAgent` does not call `handOff` for those) leave the count alone.

Nothing holds the count in process memory, so a restart reads the same number off the file.

Refusal wording, before → after:

> it has changed hands %d time(s), which is the cap agent.maxHops sets: it stays in %s for a person

> a model has already decided what happens to it %d time(s), which is the cap agent.maxHops sets: it stays in %s for a person

**`src/cmd_task.go`** — `setTaskAgent` now delegates to a new `setTaskHeader(path, exts, edit func(*task.Header))`, which keeps the existing id/name guard and the verbatim body. Added `setTaskHandoff` (agent + count) and `setTaskDecisions` (count only). `task send` and `task approve` write the agent and nothing else.

**`src/config.go`** — `agent.maxHops` doc now says what is counted (the model's answers, kept on the ticket as `decisions`) and what is not (runs a person sent, cancelled or timed out). Default is untouched at `DefaultMaxHops = 6`. The judge's prompt, candidates, threshold and budget are untouched.

## Tests

`src/workflow_test.go`
- `TestHandOffStopsAtTheHopCap`, rewritten to carry `Decisions` rather than history: one decision short still moves; at the cap it stays in blocked; the log gives the count, what was counted and `agent.maxHops`, and a sub-assertion fails if the refusal ever says "changed hands" again; the cap is consulted before anything is asked (router asked 0 times); a configured cap of 2; the same ticket hits the cap twice across fresh dirs.
- `TestHopCapCountsTheDecisionsAndNothingElse`, new, with helpers `selfLoopAgents` (coder's two candidates: coder, blocked), `loopingRouter`, `ticketHeader`, `landedIn`, `backToBlocked`, `decidedRound`, `sentByHand`, `decidedConfigFile`/`loadDecidedConfig`/`rewriteDecidedConfig`:
  - six answered decisions park it and five do not (six rounds move and record 1…6; the seventh hand-off parks it, names the count and the cap, and asks the model nothing more);
  - a run writing its own history keeps the count (`recordHistory` between rounds);
  - a send between decisions counts for nothing (`setTaskAgent` freeze/rewrite/publish, as `task send` does);
  - an approve between decisions counts for nothing (real `approveTask` on a draft);
  - a cancelled run, a timed out run and a dead run count for nothing — a ticket with seven history entries carrying `Timeout`, `Cancelled`, exit 137/143 and a zero-log run moves and records exactly 1 after one answered decision (the old count capped it at once);
  - a single candidate hand-off counts for nothing — twelve coder↔review rounds, router asked 0, and the frontmatter carries no `decisions:` key at all;
  - an answer under the threshold counts for nothing;
  - an answered decision that parks the ticket counts as well;
  - a ticket written without the count is not capped on its first decision (hand-written frontmatter, ends at `decisions: 1`);
  - the count outlives a restart (five rounds on a config loaded from disk; a second `loadConfig` sees five, makes the sixth move, and refuses the next);
  - the count outlives a reload (two rounds, `maxHops` edited to 2, `configHolder.reload()`, cap applied to the count already on the ticket, count unchanged).
- `TestRunAgentHandsOnAfterAWellEndedRun` now also asserts a one-candidate hand-off leaves no count.

`src/task/task_test.go` — `TestEncodeRoundTripDecisions`, `TestParseTicketWithoutDecisions`, `TestEncodeOmitsZeroDecisions`.

`src/agent_cancel_test.go`, `src/agent_timeout_test.go`, `src/agent_rpc_test.go` — the cancelled run, the timed-out run and the run that ended without submitting each assert the ticket's count is still zero after the real supervisor path.

Mutation checks (scratch copy at `/tmp/mut`, deleted after): dropping the count from the move fails 10 sub-tests, counting history instead fails 15, recording a count for an answer that was never acted on fails the under-threshold sub-test.

## Verification (run from `src/`)

```
go build ./...   ok
go vet ./...     ok
gofmt -l .       (nothing)
go test ./...    ok  github.com/CalebFrench 86.2s
                 ok  github.com/CalebFrench/docker
                 ok  github.com/CalebFrench/task
```

`go test ./... -race -count=1` also passed on the code as it stood a few edits earlier (90s, clean).

## Judgement calls worth a look

- An answered decision that picks `blocked` **does** count. The rule is "a two-or-more-candidate hand-off that got an above-threshold answer", and `blocked` is such an answer; the ticket holds still, so the count is written in place rather than travelling with a move (`recordDecisions`).
- The same is done before an attempted `complete`, so a ticket the complete command refuses carries the decision that sent it there.
- If the count cannot be written on a parked ticket, it is said in the log and the ticket is still published under its plain name: a count one short costs one more round of a loop, a stranded `.frozen` loses the work.
- The `decisions` key stays out of the frontmatter while it is zero, so tickets nobody decided are byte-for-byte what they are today.
- Single-candidate chains are still uncapped by design — no model is asked, so nothing counts, exactly as the ticket says. A `coder ↔ review` pair with one candidate each loops forever; only a stage with two or more candidates can now reach the cap.
- No `gofmt -w`, `go mod tidy` or `go get` was needed. The tree is writable, all four gates pass from `src/`, and the change is left uncommitted (9 modified files: `src/workflow.go`, `src/cmd_task.go`, `src/config.go`, `src/task/task.go`, `src/workflow_test.go`, `src/task/task_test.go`, `src/agent_cancel_test.go`, `src/agent_timeout_test.go`, `src/agent_rpc_test.go`).

---

# review - 0df0a6a078b9

# Review: cap what the judge decides, not the ticket's history

**Verdict: I would take this as it stands.** Every acceptance criterion is met, the four gates pass plus `-race`, and the tests have teeth (I confirmed with mutations in a scratch copy). What I would hand back is two small things, neither of which blocks the merge: one branch of the new code is untested, and one doc comment still describes the cap in the old, misleading terms and now promises loop protection that no longer exists for the commonest loop shape.

`/work` is a read-only mount here, so I ran everything read-only (Go caches to `/tmp`) and did mutation work in a scratch copy at `/tmp/mut`. The tree I was handed is the tree I leave: `git status` still names the same 9 modified files, nothing untracked, `git diff | sha256sum` = `bce2c957c6301895480f84ab20a809b94b6f83b77f482fc718e80b3124a9dfd1` before and after. I ran no formatter, no `-w`, no `go mod` command.

## 1. Against the acceptance criteria

| Criterion | Where | Verdict |
|---|---|---|
| Ticket records how many times the model was asked; `maxHops` compares against that, not history length | `src/task/task.go:45` (`Decisions int \`yaml:"decisions,omitempty"\``), `src/workflow.go:449` `decisionCount`, compared at `src/workflow.go:156`; `handoffs` is gone | met |
| Exactly the answered two-candidate hand-offs increment; send, approve, cancel, timeout, never-submitted, single-candidate do not | increment gated on `answered` (`workflow.go:171`), which is only set when `decideStage` returns ok — and that requires a parsed choice **and** `prob >= threshold` | met |
| Written when the decision is made, before the next run; survives reload and restart; absent reads as zero | moves carry it in the same freeze/rewrite/publish (`setTaskHandoff` in `handTo`, before `unfreeze` publishes into active); parked answers via `recordDecisions`; nothing in process memory; absent and even negative read as zero | met |
| Refusal names what was counted and the cap, and does not say "changed hands" | `workflow.go:157` now reads "a model has already decided what happens to it %d time(s), which is the cap agent.maxHops sets: it stays in %s for a person"; `git grep "changed hands"` finds nothing outside the test that forbids it | met |
| Six hand-sends and no model decision is never capped | `setTaskAgent` (send and approve) touches `Agent` only. Verified empirically: I wrote a throwaway test in the scratch copy doing six real `sentByHand` rounds then one decided round — ticket moved, `decisions: 1`, router asked once. Not in the suite as its own sub-test; the mechanism is covered by "a send between decisions counts for nothing" | met |
| The listed tests | all present and running: 16 sub-tests across `TestHandOffStopsAtTheHopCap` (5) and `TestHopCapCountsTheDecisionsAndNothingElse` (11), none skipped, plus `TestEncodeRoundTripDecisions`, `TestParseTicketWithoutDecisions`, `TestEncodeOmitsZeroDecisions`, and `Decisions != 0` assertions in `agent_cancel_test.go`, `agent_timeout_test.go`, `agent_rpc_test.go`, `TestRunAgentHandsOnAfterAWellEndedRun` | met |

The ticket's own example is reproduced almost exactly by the "a cancelled run, a timed out run and a dead run count for nothing" sub-test: seven entries with a 4h timeout, a zero-log run, exit 137, two cancels, and it moves with exactly 1 recorded.

## 2. Correctness, with the runs behind it

From `src/`: `go build ./...` ok, `go vet ./...` ok, `gofmt -l .` silent, `go test ./...` ok (87.5s / 0.006s / 0.010s). In the scratch copy: `go test -count=1 -race ./...` ok in 2m18s, and `-count=5` on the hop-cap tests shows no flakiness. Nothing in the new tests depends on ambient git vars.

I checked the tests kill their mutants rather than passing by construction (each mutation applied in `/tmp/mut`, never in `/work`):

- `setTaskHandoff` drops the count → 8 failures across 8 sub-tests.
- `decisionCount` reads `len(header.History)-1` (the old behaviour) → 17 failures, including `TestHandOffStopsAtTheHopCap` in all five of its sub-tests and the seven-entry interrupted ticket.
- `setTaskAgent` (send/approve) increments → the send sub-test and the approve sub-test both fail.
- increment forced on when no model was asked → the single-candidate sub-test and `TestRunAgentHandsOnAfterAWellEndedRun` both fail.
- `recordDecisions` deleted from `case stageBlocked:` → "an answered decision that parks the ticket counts as well" fails.
- `recordDecisions` deleted from `case stageComplete:` → **nothing fails.** See finding 1.

I read the failure paths rather than trusting them. `recordDecisions` publishes the ticket back under its plain name on every branch except a failed publish, so a refused id-guard or a stale `.frozen` leaves the ticket where it was with its old count, which is the right trade and matches what its comment claims. `setTaskDecisions`/`setTaskHandoff` go through `setTaskHeader`, which preserves body and every untouched field, so the count survives `recordHistory`, `setTaskID` (rename) and a person's `task send` — all of them parse-then-encode on the same struct, so nothing can silently drop the field.

**Scope:** nothing was touched that the ticket did not ask for. `cmd_task.go`'s `setTaskAgent` → `setTaskHeader` split is the minimum that gives send, approve, hand-off and count-only one id guard and one verbatim-body rewrite, and `task send`/`approve` semantics are unchanged (verified by mutation above). `config.go` is a doc-only edit — necessary, since the comment was asserting the history was the counter. No prompts, thresholds, templates, status output or the default of 6 were touched.

## 3. Is it written like this code

Yes, and closely enough that I looked for the seams. `handTo(cfg, id, stage, taskPath, decisions)` and `recordDecisions(cfg, id, taskPath, decisions)` share an argument shape; `handTo`/`setTaskHandoff` and `recordDecisions`/`setTaskDecisions` keep the house split where the mailbox steps live in `workflow.go` and the header rewrite lives in `cmd_task.go`; freeze/rewrite/publish and `plainName` are reused rather than reinvented; `path/filepath` was the only new import. The log lines keep the `workflow[%s]: ...` voice, and the prose comments ("said out loud", "a count one short costs one more round of a loop, where stranding the ticket under the editing name strands the work") match the surrounding density rather than imitating it loosely.

One thing to note for the next agent as context, not as a defect: the assertions added to `agent_cancel_test.go`, `agent_timeout_test.go` and `agent_rpc_test.go` are weak by nature. Those paths never reach `handOff` at all, so `header.Decisions != 0` can only ever fire if someone later counts runs in `agent.go`. They are a fence, not a proof; the real proof for the interrupted ticket is the fabricated-history sub-test. Keeping them is right.

## What to fix, in the order someone should fix it

**1. `workflow.go:189` — the count written before `complete` is untested.** Deleting `recordDecisions` from `case stageComplete:` breaks nothing in the suite (I verified by mutation). The existing `complete` tests in `TestHandOffToTheReservedStages` both use a single-candidate `next`, so `answered` is false and the branch never runs; the submission even calls this a judgement call ("the same is done before an attempted `complete`") without a test for it. The behaviour is correct — I wrote a scratch test: `next: {complete, blocked}`, router answers `complete` on 0.9, ticket with no branch so `completeTask` refuses, then assert the ticket is still in blocked and `header.Decisions == 1`; it passes as written. Right shape for the suite: that test as a twelfth sub-test of `TestHopCapCountsTheDecisionsAndNothingElse`, with the `exec.LookPath("git")` skip the existing refused-completion test uses, so the claim "a ticket the complete command refuses stays for a person holding the decisions it has" is a claim the suite defends.

**2. `config.go:288` — the `MaxHops` doc still says what the ticket says is wrong, and now over-promises.** The first sentence is still "how many times one ticket may be handed from one stage to the next on the workflow's say-so", and the example is still "It caps a chain that would loop - coder, review, coder, review". Under the new rule that exact chain — each stage naming one next stage — is **never** capped and never will be, because no model is asked. That is exactly what acceptance criterion 2 mandates ("not a single-candidate hand-off that no model was asked about") and the new sub-test asserts it for twelve rounds, so the code is right; the doc is the thing that is now misleading, and it is the same class of misleading that produced the "changed hands" message. Right looks like: say the cap applies where more than one candidate is on offer and a model is asked, keep the "not counted" list, and say plainly that a chain of single candidates is uncapped by design so a person who wants that bounded gives the stage two candidates. Same sentence-level nit at `config.go:395` ("HopLimit is the cap on one ticket's hand-offs"), and the new paragraph at `workflow.go:16` would carry the warning well: it says "It counts answers, not runs" but not that no answer means no bound.

**3. Small, only if the above is being touched anyway.** (a) `Header.Decisions`' doc does not tell a person the escape hatch: once parked at the cap, a `task send` keeps the count (by design), so the way back is editing `decisions:` out of the frontmatter. One sentence. (b) When a hand-off's move fails (`handTo` → `returnToFrozen`), the answered decision is not recorded, which is defensible — the workflow did not act on it — but is nowhere stated; a clause on `handTo` would settle whether that is intent. (c) `recordDecisions`' two failure paths are untested, in line with `handTo`'s equally untested ones; lowest value of the three.

## Housekeeping for the next run

The change is uncommitted at 9 modified files: `src/workflow.go`, `src/cmd_task.go`, `src/config.go`, `src/task/task.go`, `src/task/task_test.go`, `src/workflow_test.go`, `src/agent_cancel_test.go`, `src/agent_timeout_test.go`, `src/agent_rpc_test.go`. No `gofmt -w`, `go mod tidy` or `go get` is needed for either fix above.

---

# coder - dd332eb2d37b

# Cap what the judge decides: the review's two findings, plus one test the criteria asked for directly

The implementation was already in the tree from the earlier coder run (header `decisions:` field, `decisionCount`/`handoffs`, `setTaskHeader`/`setTaskHandoff`/`setTaskDecisions`, the rewritten refusal). This run did the follow-ups the review asked for and nothing else. Nine files still modified, uncommitted, no new files: `src/workflow.go`, `src/cmd_task.go`, `src/config.go`, `src/task/task.go`, `src/workflow_test.go`, `src/task/task_test.go`, `src/agent_cancel_test.go`, `src/agent_timeout_test.go`, `src/agent_rpc_test.go`. `git diff | sha256sum` = `9d1316efaa182f387119f532952ae96b24e27f5589b77ce4ab208006fb069382`.

## 1. The untested branch: the count written before `complete`

New sub-test `TestHopCapCountsTheDecisionsAndNothingElse/a_decision_to_complete_that_the_completion_refuses_counts_as_well` (`src/workflow_test.go:1216`), the shape the review specified:

- `coder` with `next: {complete: "the work is done and can be merged", blocked: "a person should read it first"}` — two candidates, so a model is asked;
- router answers `complete` on 0.9;
- a real git repo for `docker.workDir` and a ticket id with no branch, so the real `completeTask` refuses; `exec.LookPath("git")` skip, as the sibling refused-completion test does;
- asserts the completion was attempted in the log, the ticket is in neither `active/` nor `complete/`, it is still plain in `blocked/`, `header.Decisions == 1`, and the router was asked exactly once.

Mutation proof (scratch copy, deleted): deleting the `recordDecisions` call from `case stageComplete:` now fails exactly that sub-test and nothing else (`a decision to complete that the completion refused left 0 decisions, want 1`). Before this run that mutant was green, which was the finding.

## 2. Docs that still described the old, misleading cap

- `src/config.go` `MaxHops`: no longer "how many times one ticket may be handed from one stage to the next on the workflow's say-so", and the `coder, review, coder, review` example is now explicitly the multi-candidate chain rather than a single-candidate one. It says the cap applies where more than one stage was on offer and a model answered, that the answers are the ticket's own `decisions` count, keeps the not-counted list (sent, approved, cancelled, timed out), and states plainly that a single-candidate chain is uncapped by design and that bounding it means giving the stage a second candidate.
- `src/config.go` `HopLimit`: "the cap on one ticket's hand-offs" → "the cap on how many times a model may have decided what happens to one ticket".
- `src/workflow.go` package header: the existing "It counts answers, not runs" paragraph is followed by the edge it implies — a stage with one next stage asks nobody, so nothing is counted and such a chain may circle for ever; bound it by adding a candidate.

## 3. The smaller items

- (a) `Header.Decisions`' doc in `src/task/task.go` now names the escape hatch: nothing but a decision moves it, `task send` and `task approve` leave it as they found it, so a ticket parked at the cap is released by editing `decisions:` out of the frontmatter.
- (b) `handTo`'s doc now states the intent for both ways a move can stop: one that never reached the rewrite leaves the count alone; one whose publish is refused comes back holding the rewrite it got, count among it — which is what `TestHandOffThatCannotPublishLeavesTheTicketWhereItWas` already asserts about the chosen agent.
- (c) Not done: `recordDecisions`' two failure paths stay untested, as the review ranked them lowest value and they match `handTo`'s equally untested ones. Say the word if they should be covered.

## Extra test, because an acceptance criterion was only covered indirectly

Criterion "a ticket sent by hand six times and never decided by a model is never capped" was met but defended only by "a send between decisions counts for nothing". Added `six sends by hand and never a decision leave it uncapped`: six real `sentByHand` freeze/rewrite/publish rounds (count still 0 in the frontmatter), then one decided round — it moves, records 1, and asks the model once. Mutation proof: making `setTaskAgent` increment now fails three sub-tests — this new one, the send sub-test, and the approve sub-test.

`TestHopCapCountsTheDecisionsAndNothingElse` is now 13 sub-tests; `TestHandOffStopsAtTheHopCap` is unchanged at 5.

## Verification, run from `src/` on the final tree

```
go build ./...   ok
go vet ./...     ok
gofmt -l .       (nothing)
go test ./...    ok  github.com/CalebFrench 87.2s / docker 0.016s / task 0.035s
```

`go test -race -count=1 ./...` passed (89.7s / 1.0s / 1.1s) on the tree one step before the last two wording-only edits — a sub-test name and two `t.Errorf` message strings; the non-race suite passed after them. `TestSuitePassesUnderAmbientGitEnv` re-ran the whole suite green under `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE`, which covers the new git-using sub-test. No `gofmt -w`, `go mod tidy` or `go get` was needed; `/work` was writable and nothing outside the nine files changed. Scratch mutation copy at `/tmp/mut` deleted.

## For the next agent

Nothing here changes behaviour, only docs and tests, on top of behaviour that the previous run shipped and the review verified. One thing worth a person's eye when they read the whole change together: with the cap counting model answers, a `coder ↔ review` pair that each names one next stage loops without bound, by design and now said in three places (`config.go` MaxHops, the `workflow.go` header, and the twelve-round sub-test). If that is judged unacceptable later, it is a workflow-shape decision, not a counting one, and out of this ticket's scope.

---

# review - 2e670970c492

# Review: cap what the judge decides, not the ticket's history

**Verdict: I would take this as it stands.** Every acceptance criterion is met, the four gates plus `-race` pass on the exact tree I was handed, and the tests defend the claims made for them — I re-checked the important ones with my own mutants. What is left is two passages of documentation that can be read as promising more than the code does, and coverage gaps the submission already names. None of it changes behaviour and none of it blocks a merge.

`/work` is a read-only mount here, so I ran everything read-only (Go build/module caches in `/tmp`); the mutation work was done in copies at `/tmp/mut` and `/tmp/mut2`, both deleted. I ran no formatter, no `-w`, no `go mod` command. The tree I leave is the tree I was handed — last section.

## 1. Against the acceptance criteria, one at a time

| Criterion | Where | Verdict |
| --- | --- | --- |
| The ticket records how many times the decision model has been asked about it, and `maxHops` compares against that count, not the history length | `src/task/task.go:62` (`Decisions int`, `yaml:"decisions,omitempty"`); `src/workflow.go:161` compares `decisionCount(header)` with `cfg.Agent.HopLimit()`; `handoffs(history)` is gone — `git grep handoffs` finds nothing | met |
| Exactly the answered multi-candidate hand-offs increment; send, approve, cancel, timeout, never-submitted and single-candidate do not | increment at `workflow.go:181-184` is gated on `answered`, set only when `decideStage` returns ok — which needs a parsed choice **and** `prob >= agent.decision.threshold` (`workflow.go:253-263`); `setTaskAgent` (send at `cmd_task.go:645`, approve at `:445`) touches `Agent` only | met |
| Written when the decision is made, before the next run starts; survives reload and restart; a hand-written ticket counts as zero | the move carries it in the same freeze/rewrite/publish, on the frozen file inside `active/` before `unfreeze` publishes (`workflow.go:484-495`); parked answers get `recordDecisions` (`workflow.go:187-199`, `:509`); nothing holds the number in process memory; absent reads as zero, and so does a negative (`workflow.go:454-459`) | met |
| The refusal names what was counted and the cap in the terms a person reads, and does not say "changed hands" | `workflow.go:162`: "a model has already decided what happens to it %d time(s), which is the cap agent.maxHops sets: it stays in %s for a person". `git grep "changed hands"` finds the phrase only inside the test that forbids it (`workflow_test.go:785`) | met |
| A ticket sent by hand six times and never decided by a model is never capped | new sub-test `six sends by hand and never a decision leave it uncapped` (`workflow_test.go:1049`): six real freeze/rewrite/publish sends leave the count at 0, then one decided round moves it, records 1 and asks once | met |
| The listed tests | all present, all running, none skipped — 13 sub-tests in `TestHopCapCountsTheDecisionsAndNothingElse` (`workflow_test.go:947`), 5 in `TestHandOffStopsAtTheHopCap` (`:746`), plus `TestEncodeRoundTripDecisions`, `TestParseTicketWithoutDecisions`, `TestEncodeOmitsZeroDecisions` and `Decisions != 0` assertions in `agent_cancel_test.go:214`, `agent_timeout_test.go:193`, `agent_rpc_test.go:395`, `TestRunAgentHandsOnAfterAWellEndedRun` | met |

The ticket's own example is reproduced near-exactly by `a cancelled run, a timed out run and a dead run count for nothing` (`workflow_test.go:1111`): seven history entries carrying a 4h timeout, a zero-log run, exit 137 and two cancels — the ticket moves and records exactly 1.

## 2. Is it correct — with the runs behind it

From `src/` on the tree as handed: `go build ./...` ok, `go vet ./...` ok, `gofmt -l .` silent, `go test ./...` ok (81.5s / 0.007s / 0.015s); `-count=2` on the three hop-cap tests is stable. In a copy of the same tree: `go test -race -count=1 ./...` ok, exit 0 (99.1s / 1.0s / 1.0s) — which closes the gap the submission flagged, where `-race` had been run one edit earlier. `TestSuitePassesUnderAmbientGitEnv` re-runs the whole suite under `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` and passed, so the new git-using sub-test is inside that proof.

I killed the mutants myself, each in a scratch copy, never in `/work`:

- `recordDecisions` deleted from `case stageComplete:` → fails exactly `a decision to complete that the completion refuses counts as well` (plus the ambient-git meta-test, which mirrors any failure). Before this run that mutant was green: the previous review's finding 1 is closed. I also confirmed the sub-test is genuine, not vacuous — dumping its captured log shows the router answering `complete` on 0.900 and the real `completeTask` refusing with "ticket no-branch-1a2b3c4d has no work to merge: branch ... does not exist".
- `setTaskAgent` made to increment → 3 sub-tests fail (send, six-sends, approve).
- `setTaskHandoff` writing the agent but dropping the count → 9 sub-tests fail.
- increment removed altogether → 10 sub-tests fail.
- increment made unconditional, so hand-offs nobody was asked about count → 4 sub-tests fail, including `a single candidate hand-off counts for nothing`, plus `TestRunAgentHandsOnAfterAWellEndedRun`.
- `decisionCount` reading `len(header.History)-1` (the old rule) → 13 sub-tests fail, the interrupted-ticket one among them.

Two things I checked by reading, because they are the ones that could most easily have been wrong:

- **Ordering against the history write.** `agent.go` records the run's history (`:360`) and publishes the ticket back to `blocked/` (`:366`) *before* calling `handOff` (`:380`, gated on `!runFailed && code == 0 && submissions.has(run)`), so the count write always lands after the history write and neither clobbers the other. Every other header write in the tree goes parse→encode on the same struct (`recordHistory`, `setTaskID`, `setTaskHeader`), so nothing can silently drop `decisions` — including a `task rename` or a person's `task send`.
- **Both `recordDecisions` branches are reachable.** `onlyCandidate` is `len(next) != 1`, so a stage offering `{coder, blocked}` or `{complete, blocked}` does ask a model, and the model can answer `blocked` or `complete` — the two answers that leave the ticket where it was, which is exactly why the count needs its own write. Neither branch is dead code, and each now has a sub-test.

`recordDecisions` re-encodes the frontmatter, which drops comments and any key the struct does not model. That is not new exposure: `recordHistory` already re-encodes the same file after every run, and the hand-off always did it through `setTaskAgent`. Its failure paths publish the ticket back under its plain name, so a refused id guard or a taken name leaves the ticket where it was with its old count rather than stranded `.frozen` — the trade its comment claims, and the right one.

## 3. Did it touch anything the ticket did not ask for

No. The nine files are the four the change needs (`workflow.go`, `task/task.go`, `config.go`, `cmd_task.go`) and five test files. The `setTaskAgent` → `setTaskHeader` split is the minimum that gives send, approve, hand-off and count-only one id guard and one verbatim-body rewrite, and `task send`/`task approve` semantics are unchanged — the increment-there mutant proves the tests would notice if they were. `config.go` is doc-only. The default of 6, the prompts, the candidates, the threshold and the budget are untouched.

## 4. Is it written like this code

Yes. `handTo(cfg, id, stage, taskPath, decisions)` and `recordDecisions(cfg, id, taskPath, decisions)` share a shape; the mailbox steps stay in `workflow.go` and the header rewrite in `cmd_task.go`; `freeze`/`unfreeze`/`plainName` are reused rather than reinvented; `path/filepath` is the only new import in `workflow.go`, and `os/exec`/`strconv` were already imported by the test. Log lines keep the `workflow[%s]: ...` voice, failures say what happened and where the ticket is left, and the comments carry the density of their neighbours. The helper names (`selfLoopAgents`, `loopingRouter`, `landedIn`, `decidedRound`, `sentByHand`) read like the existing fixtures, and `sentByHand` reproduces `task send` step for step (freeze into `active/`, one header rewrite, publish) rather than approximating it.

## 5. What to fix, in the order someone should fix it

**1. `src/config.go:293-298` and `src/workflow.go:22-26` — "uncapped by design" overstates it, in a way a person can be burned by.** The new text says a hand-off with a single candidate is not counted and "such a chain is uncapped by design" / "may circle for ever". That is true of a chain that is *only* single candidates from the start. It is not true of a ticket that arrives already carrying the cap's number: the cap check at `workflow.go:161` sits before the single-candidate shortcut, so a one-candidate hand-off **is** refused once `decisions` reaches `maxHops` — exactly what `TestHandOffStopsAtTheHopCap/at_the_cap` (`workflow_test.go:765`) asserts with `coder: {next: {review: ""}}` and `Decisions: 6`. Right looks like: a chain of single candidates never *reaches* the cap because it never adds to the count, and a ticket already holding the cap's count is held wherever it is next asked, single candidate or not.

Same passage, related: `config.go:291-292` still offers `coder, review, coder, review` as the capped chain three lines before saying a single-candidate chain is uncapped — and that alternation *is* a single-candidate chain in the shape most people write, including this project's own `config.yaml`, where only `review` offers two candidates (`{coder, blocked}`, line 73) and so only review's answers ever count. Name the example as the multi-candidate version, or a reader will look for a cap that is not there.

**2. `src/workflow.go:509` — `recordDecisions`' two failure paths stay untested.** The submission says so and ranks them lowest; `handTo`'s equivalents are equally untested and I agree that is the weakest of the three. If someone does cover them, the interesting one is the second: an `unfreeze` that fails there strands the ticket under `.frozen` *and*, on the complete path, leaves `finishTicket` with nothing to find.

**3. Small, only if the above is being touched anyway.** (a) `workflow.go:161` and `:181` compute `decisionCount(header)` twice; the second could reuse the first. (b) `setTaskHeader(path, exts, edit)` is the one helper in its family that does not put `exts` last, unlike `setTaskAgent`, `setTaskHandoff` and `setTaskDecisions`. (c) `TestHandOffStopsAtTheHopCap/one decision short` reaches `active/` through a single-candidate hand-off, so nothing is asked on that round; the "answered" in its name lives in the header rather than the round, which a reader could take the wrong way.

## 6. Two notes so nobody re-litigates them

- The assertions in `agent_cancel_test.go`, `agent_timeout_test.go` and `agent_rpc_test.go` are weak by construction: those paths return at `agent.go:377-379`, before `handOff` is ever reached, so `header.Decisions != 0` can only fire if someone later starts counting runs in `agent.go`. They are a fence, not a proof; the proof for the interrupted ticket is the fabricated-history sub-test. Keeping them is right — just do not read them as carrying that criterion on their own.
- Nothing surfaces the count in `task status` or the CLI, and the ticket did not ask for it. `Header.Decisions`' doc names the escape hatch (edit `decisions:` out of the frontmatter), which is the right minimum. If a person ever complains that a parked ticket gives them no number to look at, that is a status-output ticket, not a counting one.

## 7. Tree state

The change is uncommitted at 9 modified files, nothing untracked, no new files: `src/workflow.go`, `src/cmd_task.go`, `src/config.go`, `src/task/task.go`, `src/workflow_test.go`, `src/task/task_test.go`, `src/agent_cancel_test.go`, `src/agent_timeout_test.go`, `src/agent_rpc_test.go`.

`git diff | sha256sum` = `9d1316efaa182f387119f532952ae96b24e27f5589b77ce4ab208006fb069382`, matching the submission, both when I started and now. No `gofmt -w`, `go mod tidy` or `go get` is needed for any of the three items above.

---

# commit - 3899c36ecb9c

## Committed, and the branch was already on main

The task's work was uncommitted at 9 modified files and nothing else. It is now one commit, `3820350`, sitting directly on main's tip (`27c9b14`). No rebase was needed: main had not moved, so `git rebase main` answered `Current branch ... is up to date` — no conflicts, nothing resolved, nothing dropped. Working tree is clean, no rebase in progress, nothing pushed or forced, no history rewritten.

## 1. What was staged

`git status --porcelain` named exactly nine modified files and no untracked ones — no build output, no scratch, no editor leftovers — so all nine are the task's work and all nine went in:

```
src/workflow.go  src/cmd_task.go  src/config.go  src/task/task.go
src/workflow_test.go  src/task/task_test.go
src/agent_cancel_test.go  src/agent_timeout_test.go  src/agent_rpc_test.go
```

863 insertions, 55 deletions. The commit message is house style and describes the change itself: `decisions:` on the header, `decisionCount` replacing `handoffs`, the count written at the decision before the ticket is published, exactly which hand-offs increment, the `setTaskHeader` split, the new refusal wording, the single-candidate chain being uncapped by design, and the tests behind each claim.

`git diff main HEAD | sha256sum` = `9d1316efaa182f387119f532952ae96b24e27f5589b77ce4ab208006fb069382`, which matches what the last coder run and the last review both recorded for the tree they handed over. The commit is exactly the reviewed change — nothing added to it, nothing left out.

## 2. The checks, before and after

All four run from `src/`, as `AGENTS.md` describes them. `/work` is writable here (`ext4 rw`), and nothing needed `gofmt -w`, `go mod tidy` or `go get`.

| Gate | Before the rebase (the commit as it stood) | After (the rebased tree) |
| --- | --- | --- |
| `go build ./...` | rc 0 | rc 0 |
| `go vet ./...` | rc 0 | rc 0 |
| `gofmt -l .` | silent | silent |
| `go test ./...` | rc 0 — `ok github.com/CalebFrench 93.4s`, `ok .../docker 0.008s`, `ok .../task 0.019s` | rc 0 with `-count=1` — `ok github.com/CalebFrench 92.4s`, `ok .../docker 0.013s`, `ok .../task 0.013s`, zero `--- FAIL` lines |

**Passed before, passed after: done.** The "after" run was forced with `-count=1` rather than taken from the cache, so it is a real execution and not a cache hit. Note that `go build` fetched module deps into `GOMODCACHE` on the first run; `go.mod`/`go.sum` were not touched — the tree stayed clean through all of it. `-race` was not re-run here; the review run covered the same tree with `-race -count=1 ./...` and it passed.

## 3. Where it ended

```
$ git log --oneline -3
3820350 Cap the answers a ticket's judge has given, not the runs it has been through
27c9b14 Set agent.max, and cut the config's comments to what is not obvious
3962274 Merge branch 'rename-a-task-21fcffb0'

$ git merge-base --is-ancestor main HEAD   -> main IS an ancestor of HEAD
$ git rev-list --count main..HEAD          -> 1
$ git status                               -> nothing to commit, working tree clean
```

One commit on top of main's tip, main at `27c9b14` unchanged at the end as at the start, so no second rebase was triggered.

## 4. For the next agent

- This run changed no code and no wording — it committed and confirmed. The content is byte-identical to what the last review signed off as "I would take this as it stands".
- The review's three remaining items were left exactly where they were, all judged non-blocking and none of them a merge blocker: (1) `config.go` / `workflow.go` package header say a single-candidate chain is "uncapped by design", which reads as over-promising — the cap check sits *before* the single-candidate shortcut, so a ticket that already holds the cap's number is held even on a one-candidate hand-off, and the `coder, review, coder, review` example is still written in the shape most people write as a single-candidate chain (in this repo's own `config.yaml` only `review` offers two candidates); (2) `recordDecisions`' two failure paths stay untested, the interesting one being an `unfreeze` failure that strands the ticket under `.frozen`; (3) three nits — `decisionCount` computed twice in `handOff`, `setTaskHeader` not putting `exts` last unlike its family, and the `one decision short` sub-test reaching `active/` through a single-candidate hand-off. If someone picks these up, (1) is doc-only and (3a) is a one-line reuse.
- Nothing here touched `git push`, and the branch has not been shared by this run.
