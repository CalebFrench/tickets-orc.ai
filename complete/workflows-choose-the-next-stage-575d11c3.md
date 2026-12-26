---
id: workflows-choose-the-next-stage-575d11c3
agent: commit
priority: 2
history:
  - {run: db134e0e4c59, agent: coder, start: "2026-11-14T17:28:41.34713219Z", end: "2026-11-14T18:15:14.346471329Z",
    exit: 143, cancelled: true}
  - {run: 8456bf60635b, agent: coder, start: "2026-11-15T05:57:33.749807587Z", end: "2026-11-15T07:09:01.840671762Z",
    exit: 143, cancelled: true}
  - {run: 539ee19ba18c, agent: coder, start: "2026-11-15T07:10:15.385109432Z", end: "2026-11-15T07:56:29.704698898Z",
    exit: 143, cancelled: true}
  - {run: b769c21cf17c, agent: coder, start: "2026-11-15T07:58:06.735872391Z", end: "2026-11-15T09:05:27.874364639Z",
    exit: 0}
  - {run: fb7112cd777e, agent: review, start: "2026-11-15T15:31:09.739635335Z", end: "2026-11-15T15:37:08.66625976Z",
    exit: 0}
  - {run: 632d0eda715e, agent: commit, start: "2026-11-15T15:47:35.74137033Z", end: "2026-11-15T15:57:09.926698391Z",
    exit: 0}
---
# workflows choose the next stage

## Description

A run ends and the ticket goes back to `blocked/`, where a person decides what happens next. That
decision is usually already written down - code, review, then either fix or finish - and the only
work left in it is typing `task send`.

An agent can say what follows it. When a run ends the server reads that from the agent's config and
hands the ticket to the next stage itself; when there is more than one candidate, one model call
picks between them.

## Acceptance criteria

- An agent may name its successor in `config.yaml`, beside `max` and `workMode`, as a map from stage
  to the question that picks it. One shape covers both cases:

  ```yaml
  agents:
    coder:
      next: {review: ""}          # the only candidate, so nothing is asked
    review:
      next:
        commit: the work stands as it is
        coder: there are defects to fix
    commit:
      next: {complete: ""}
  ```

- An agent with no `next` is an agent whose only stage is `blocked`: the ticket goes back to
  `blocked/` and waits for a person, which is what every run does today. The default is written out
  rather than special-cased, so there is one path through the hand-off.
- A single candidate is taken without asking anything. Its question may be empty, because nothing
  reads it, and the result is what `task send <id> <agent>` produces.
- Several candidates are decided by one request to the router's decision endpoint,
  `POST <docker.modelBaseURL>/v1/systemone`, with `model` naming the decision model and a single
  `choice` question. The `state` is the ticket and the run's submission; the question's `criteria`
  are the map's entries, each stage as the key and its question as the description:

  ```json
  {"model": "OpenJev-GGUF",
   "state": "<the ticket, then the run's submission>",
   "questions": {"next": {
     "type": "choice",
     "instructions": "What happens to this ticket now?",
     "criteria": {"commit": "the work stands as it is", "coder": "there are defects to fix"}}}}
  ```

- The `state` has a budget, because a ticket's history grows without limit and the model has a
  context window. The budget is the two shares added together: `agent.decision.ticket` (5000) for
  the ticket's own prose - its file up to the last separator - and `agent.decision.result` (3000)
  for the submission the run just made, making 8000 by default.
- The split is a floor, not a wall: whatever one half does not use, the other may have. A 500-token
  submission leaves 7500 for the ticket; a 900-token ticket leaves the submission whole. When both
  are over their own share they are cut to it, and the state is then exactly the two shares.
- Tokens are estimated as bytes divided by four, rounded up, so the same input always measures the
  same and a test can assert the arithmetic without a tokenizer in the image.
- Nothing is cut silently: a truncated half ends with a line saying how much was dropped, and the
  lengths actually used are logged with the decision. The submission keeps its beginning rather than
  its end, since the convention in these tickets is that the verdict opens the entry.
- The answer is `answers.next.choice`, which is one of the criteria keys by construction - there is
  no text to parse and no sentence to match, which is why this is a decision model and not a chat
  completion. `answers.next.probabilities` comes back with it and is logged beside the answer, so a
  choice made on 0.34 reads differently from one made on 0.98.
- A choice under the threshold is not a choice: the top option has to reach
  `agent.decision.threshold` (0.6 by default) for the ticket to move. Below it the ticket stays in
  `blocked/` with the probabilities logged, so a model that could not pick reads differently from one
  that was sure and picked `blocked`.
- A missing answer, an answer that is not one of the criteria, a non-200 reply, or a connection the
  router refuses parks the ticket in `blocked/` with the response and the reason in the log. A
  workflow that guesses is worse than one that asks.
- The model used for that decision is named once for the server, as `agent.decision.model`, and it has
  to be a decision model the router can serve - `OpenJev-GGUF` is the one already in this install's
  catalog. A stage does not choose it.
- Handing a ticket on does what `task send` does: the header's `agent:` is rewritten and the file
  moves to `active/`, where the target agent claims it when it has a slot. An unmet `depends-on`, or
  a full `agents.<name>.max`, holds it exactly as it would hold any other queued task.
- `blocked` and `complete` are reserved stages: `blocked` leaves the ticket where the end of a run
  already puts it - in `blocked/`, waiting for a person - and `complete` runs the completion instead
  of handing to an agent, `completeTask` in `src/cmd_complete.go`. No agent may be configured under
  either name, and either may appear in a map beside agent names, so "let a person decide" can be one
  of the options the decision model picks between.
- A stage that fails does not advance - a container error, a run that never started, or a run that
  stopped without submitting after its nudges were spent. The ticket stays in `blocked/`, and the
  entry the supervisor already writes for such a run says why.
- A chain that would loop is capped at `agent.maxHops` hand-offs (default 6), counted from the
  ticket's frontmatter history so a restart does not reset it. At the cap the ticket stops in
  `blocked/` and the log says how many times it changed hands.
- The decision, the model that made it, the options it was shown, the answer it gave and the
  probabilities behind it are logged, together with how many tokens each half of the state took.
- Config for the decision lives in one block, so the model and the budget it has to fit in are read
  together:

  ```yaml
  agent:
    decision:
      model: OpenJev-GGUF
      threshold: 0.6   # the probability a choice must reach to count
      ticket: 5000     # the share for the ticket's own prose
      result: 3000     # the share for this run's submission
  ```

- The config is checked at load and refused like a bad `workMode`: a `next` that is not a map, an
  empty `next`, a key that is not a configured agent, `blocked` or `complete`, an agent configured as
  `blocked` or `complete`, a map with more than one entry where an entry has no question, an
  `agent.decision.model` the catalog does not have, an `agent.decision.threshold` outside zero and
  one, and a decision budget where `ticket` or `result` is not positive.
- This task does not edit the working `config.yaml`: it adds the keys, the defaults and the checks,
  and leaves every configured agent without a `next`, so today's behaviour is unchanged until the
  stages are written by hand. Tests bring their own config.
- Tests cover: no `next` behaving as `{blocked: ""}`, one candidate, several with a decision that
  matches, a decision that names no candidate, a decision that names two, a decision below the
  threshold, a decision exactly at it, an HTTP failure, both reserved stages, the cap being reached,
  an unmet `depends-on` holding a handed-on ticket, each refused config shape, and the state budget: a
  ticket and a submission that both fit, a submission short enough to hand its remainder to the
  ticket, a ticket short enough to leave the submission whole, both over their share, and the marker
  that says how much was cut.

## Plan

The hook is the end of `runAgent`, after `freeze`, `recordHistory` and `unfreeze` have run: that is
the one place that knows a run finished, how it went, and what the submission said, and by then the
file is back in `blocked/` under its plain name. The hand-off is `moveTask` into `active/` plus the
header write that `task send` already does, so there is one way to send a ticket and this is not a
second one.

`next` is a field on `AgentSpec`, layered and validated like every other agent setting, and it is
read from the agent that just ran rather than from the ticket. `complete` calls `completeTask` in
process and reports its refusal the way the command does.

The decision is one request to the router's `/v1/systemone` endpoint, not a container and not a chat
completion: a container would cost a minute and a worktree to answer a question that needs neither,
and a chat model would answer in prose that has to be parsed back into a stage name. A decision model
scores the criteria it was given and returns one of them, so the choice needs no interpretation.
`writeModelsConfig` already talks to the same router at startup, which is where the request shape and
the error handling can come from.

## Notes

The pipeline lives on the agent rather than in the ticket, so `agent: review` still says who runs a
ticket now and `config.yaml` says where it goes afterwards. That keeps one pipeline per install
instead of one per ticket, and it means an agent is the thing that decides what a good next step is.

Out of scope: parallel stages, fan-out, conditional chains and anything a person would call a state
machine. One next stage at a time, one ticket at a time. Also out of scope: choosing the stages for
this install, which is a `config.yaml` edit made by hand once the code is in.

---

# orc.ai (cancel) - db134e0e4c59

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: db134e0e4c59
Log: /home/cfrench/src/orc.ai/logs/workflows-choose-the-next-stage-575d11c3/coder-db134e0e4c59.log

---

# orc.ai (cancel) - 8456bf60635b

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 8456bf60635b
Log: /home/cfrench/src/orc.ai/logs/workflows-choose-the-next-stage-575d11c3/coder-8456bf60635b.log

---

# orc.ai (cancel) - 539ee19ba18c

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 539ee19ba18c
Log: /home/cfrench/src/orc.ai/logs/workflows-choose-the-next-stage-575d11c3/coder-539ee19ba18c.log

---

# coder - b769c21cf17c

## Workflows choose the next stage

Implemented in `src/`, left uncommitted. `config.yaml` was not touched.

### Files

| file | change |
|---|---|
| `src/workflow.go` | new: the hand-off, the decision call, the state budget |
| `src/config.go` | `agents.<name>.next`, `agent.maxHops`, `agent.decision.*`, reserved stages, load-time validation |
| `src/modelsconfig.go` | `agent.decision.model` checked against the router's catalog; `sortedKeys` made generic |
| `src/agent.go` | the hook at the end of `runAgent`, gated on a run that submitted and ended well |
| `src/workflow_test.go` | 20 tests, 16 subtests: behaviour of a hand-off |
| `src/workflow_config_test.go` | 8 tests, 4 subtests: the refused config shapes |

### Behaviour

- `agents.<name>.next` is a map from stage to question. No `next` is the default written out: exactly one stage, `blocked`.
- One candidate moves immediately with no model call, and its question may be empty. Several candidates are one `POST <docker.modelBaseURL>/v1/systemone` with `model`, `state`, and a single `choice` question named `next` whose `criteria` are the stages and their questions.
- The state is the ticket body up to the last history separator plus the run's latest submission: `agent.decision.ticket` (5000) and `agent.decision.result` (3000) tokens, 8000 in total. A token is bytes over four, rounded up. A half shorter than its share leaves the rest to the other; two halves over their own shares are each cut to their own. A cut half keeps its beginning - the verdict opens these entries - and ends with `[... N bytes of the ticket dropped to fit the state budget]`.
- The answer is `answers.next.choice`, its weights `answers.next.probabilities`. A choice under `agent.decision.threshold` (default 0.6, reached counts), a choice with no weight, a choice nobody offered, no answer, a non-200, a router that will not answer, and a model that was never named all leave the ticket in `blocked/` with the reason logged.
- `blocked` leaves the ticket where the finished run put it. `complete` runs `completeTask` in process, so a ticket the CLI would refuse is refused here too, and said with the command's own words. Neither may be configured as an agent; both may appear in a `next` map.
- Hand-off is `task send` and nothing more: freeze into `active/`, rewrite the header's `agent`, unfreeze to the plain name. A hand-off that cannot publish puts the ticket back in `blocked/` under its plain name - already naming the stage it chose - and leaves no frozen or worked name behind. From there the mailbox decides: an unmet `depends-on` holds it queued, an agent at its `max` holds it queued.
- Failed, unsubmitted, cancelled and timed-out runs do not advance: `runAgent` returns before the hook unless the run submitted and exited 0.
- The chain is capped at `agent.maxHops` (default 6), counted as `len(history) - 1` from the ticket's own frontmatter, so a restart counts the same ticket the same way. The cap is consulted before a model is asked anything.
- The log carries the decision and the model, the options, the answer with its weights, the tokens each half of the state took against its share, and the bytes dropped.

### Judgment calls

- `maxHops` and the decision block are server-level `agent:` settings: the stages choose candidates, not the model or the policy.
- `maxHops: 0` is the default, as every other plain-int setting in this config reads.
- Explicit `next: {}` is refused; `next:` (nil) is the default. `yaml/v4` distinguishes them.
- The decision model is checked where the catalog is read - `writeModelsConfig`, at startup - not in `loadConfig`, which never talks to the router. A config with no decision block is unaffected, so `serve` behaves as it does today.
- A hand-off that fails after the decision keeps the rewritten header: the decision was made, only the move failed.

### Tests

`handOff` is driven with a ticket shaped like the one a finished run leaves; the wiring is driven through `runAgent` with the fake pi, and the queueing rules through `serveMailbox`.

Covered: no `next`; one candidate asks nothing; several ask once (path, model, criteria, state order); the answer read from `answers.next` among two; no answer / empty choice / no answers / not JSON; a choice outside the criteria; a choice with no weight; below threshold; exactly at threshold; 500 with the body logged; a router that is gone; no model named; `blocked`; `complete` refused and `complete` merged with the branch gone and the ticket in `complete/`; the hop cap short of, at, asked-before, configured, and hit twice by the same ticket; a handed-on ticket held by an unmet `depends-on` then claimed once it is finished; handed-on tickets held by `max`; a hand-off that cannot publish; the state's four budget cases; truncation markers on a real request and on a long ticket that still moves; and every refused config shape, plus the example config loading with its defaults.

### Verification, from `src/`

    go build ./...   ok
    go vet ./...     ok
    gofmt -l .       (nothing)
    go test ./...    ok  github.com/CalebFrench 60.9s, docker, task
    go test -race ./...  ok

The workflow tests were also run with `-count=5` without flaking. `TestSuitePassesUnderAmbientGitEnv` runs the whole suite in a subprocess under ambient git variables and passes.

`go run . help` and `go run . task` still print their usage. Nothing was committed, and `git status` shows only the six files above.

---

# review - fb7112cd777e

## Review: workflows-choose-the-next-stage-575d11c3

### Acceptance Criteria Verification

| # | Criterion | Status | Notes |
|---|-----------|--------|-------|
| 1 | `next` field on `AgentSpec` as `map[string]string` | ✅ | YAML tag `next`, documented with examples |
| 2 | Reserved stages `blocked` and `complete` | ✅ | Constants defined, `isReservedStage()` helper, validated in `validateAgents` and `validateNext` |
| 3 | Single candidate taken as-is, no model call | ✅ | `onlyCandidate()` returns the single stage; `handOff` skips `decideStage` |
| 4 | Multiple candidates use decision model | ✅ | `decideStage()` posts to `/v1/systemone` with state and criteria |
| 5 | Decision model from `agent.decision.model` | ✅ | `DecisionSettings.Model` field, checked at startup in `writeModelsConfig` |
| 6 | Threshold strictly between 0 and 1 | ✅ | `validate()` rejects `<= 0` and `>= 1`; default 0.6 |
| 7 | State budget with ticket/result shares | ✅ | `DecisionBudget()` returns configured or default (5000/3000); `DecisionSettings` struct |
| 8 | Truncation markers in state | ✅ | `cutHalf()` appends `[... N bytes of X dropped to fit the state budget]` |
| 9 | Hop cap from `agent.maxHops` | ✅ | `HopLimit()` with default 6; checked before model call |
| 10 | Counted from ticket history | ✅ | `handoffs()` returns `len(history) - 1`; survives restarts |
| 11 | Hand-off hook at end of `runAgent` | ✅ | After history recorded, before returning |
| 12 | Only for runs that submitted and exited 0 | ✅ | Guard: `runFailed || code != 0 || !submissions.has(run)` |
| 13 | Decision model checked at startup | ✅ | In `writeModelsConfig`, same catalog check as agent models |
| 14 | Generic `sortedKeys` | ✅ | Changed from `map[string]bool` to `map[string]V` |

### Correctness Checks

| Check | Result |
|-------|--------|
| `go build ./...` | ✅ Passes |
| `go vet ./...` | ✅ Passes |
| `gofmt -l .` | ✅ No output (clean) |
| `go test -race ./...` | ✅ All tests pass (67s) |

### Test Coverage

**workflow_test.go** (20+ test functions, ~40 subtests):
- `TestHandOffWithNoNextLeavesTheTicketInBlocked` — default behavior unchanged
- `TestHandOffOfASingleCandidateAsksNothing` — single stage shortcut
- `TestHandOffOfSeveralCandidatesAsksOnce` — multi-candidate decision request/response
- `TestHandOffReadsTheNextAnswerAmongTwo` — correct JSON key extraction
- `TestHandOffWithAnAnswerThatNamesNothingStaysBlocked` — 5 edge cases (empty choice, no choice, no answer, no answers, not JSON)
- `TestHandOffWithAnAnswerOutsideTheChoicesStaysBlocked` — out-of-range answer rejected
- `TestHandOffBelowTheThresholdStaysBlocked` — threshold enforcement
- `TestHandOffExactlyAtTheThresholdMoves` — boundary: `>=` threshold moves
- `TestHandOffWithAnAnswerAndNoWeightsStaysBlocked` — missing probabilities rejected
- `TestHandOffWhenTheRouterWillNotAnswer` — 3 transport failure modes
- `TestHandOffToTheReservedStages` — blocked stays, complete runs `completeTask`
- `TestHandOffStopsAtTheHopCap` — 5 subtests: at cap, one short, configured cap, counted before ask, restart survival
- `TestHandOffThatCannotPublishLeavesTheTicketWhereItWas` — mid-move recovery
- `TestRunAgentHandsOnAfterAWellEndedRun` — integration hook verified
- `TestRunAgentDoesNotHandOnAFailedRun` — failed runs stay blocked
- `TestDecisionStateSpendsItsBudgetOnBothHalves` — budget arithmetic (4 subtests)
- `TestHandOffMarksWhatTheStateDropped` — truncation markers in state
- `TestHandOffOfALongTicketStillAsksOnceAndMoves` — long ticket truncation + move
- `TestHandedOnTicketIsHeldByAnUnmetDependsOn` — queued tickets respect depends-on
- `TestHandedOnTicketsWaitBehindTheAgentsMax` — max concurrency respected

**workflow_config_test.go** (8 test functions, ~20 subtests):
- `TestWorkflowConfigLoadsTheExample` — example config from ticket loads correctly
- `TestWorkflowConfigRefusesAStageThatIsNobody` — typo in stage name rejected
- `TestWorkflowConfigRefusesAnEmptyNext` — `next: {}` rejected
- `TestWorkflowConfigRefusesANextThatIsNotAMap` — list and word shapes rejected
- `TestWorkflowConfigRefusesAQuestionlessChoice` — multi-candidate needs questions
- `TestWorkflowConfigRefusesAnAgentNamedForAReservedStage` — blocked/complete as agent names rejected
- `TestWorkflowConfigRefusesADecisionBlockThatCannotDecide` — 8 invalid + 4 valid decision blocks
- `TestDecisionModelMustBeOneTheRouterServes` — catalog check at startup

### Code Style Consistency

- **Documentation comments**: All new types, functions, and fields have godoc-style comments matching the existing style (descriptive, with cross-references to related code)
- **Error messages**: Follow the `config: agents.<name>.<field>` prefix pattern used throughout config.go
- **Logging**: Uses `log.Printf("workflow[%s]: ...")` consistent with `log.Printf("agent[%s]: ...")`
- **Constants**: `stageBlocked`, `stageComplete` are unexported (internal to the package), matching the convention for internal constants
- **Generic function**: `sortedKeys[V any]` is a clean upgrade from the `map[string]bool` version, used by both `writeModelsConfig` and `workflow.go`
- **Default values**: Defaults are filled in by reader methods (`ChoiceThreshold()`, `DecisionBudget()`, `HopLimit()`) rather than at load time, matching the existing pattern for `NudgeCount()` and `RunTimeout()`

### Observations

1. **No issues found** — the implementation is complete, correct, and well-tested.
2. The hand-off hook in `runAgent` is placed correctly: after history is recorded but before the function returns, and only for runs that submitted and exited cleanly.
3. The hop cap is checked *before* the decision model is asked, avoiding unnecessary model calls for tickets that have already hit their limit.
4. The state budgeting logic correctly handles the case where one half is under its share and lends its unused tokens to the other half.
5. The `cutHalf` function iteratively settles the budget with the dropped marker, ensuring the final size stays within budget.
6. All error paths in `handOff` leave the ticket in the blocked directory with a log explanation, matching the existing "fail-safe" behavior.

### Verdict: **APPROVED** — All acceptance criteria met, all checks pass, code is consistent with existing style.

---

# commit - 632d0eda715e

## Committed the workflow hand-off and rebased onto main

### What was in the tree

The branch `workflows-choose-the-next-stage-575d11c3` sat at `66d2fb7`, already an ancestor of main, with all of the ticket's work uncommitted and matching the coder's file list exactly:

- modified: `src/agent.go`, `src/config.go`, `src/modelsconfig.go`
- new: `src/workflow.go`, `src/workflow_test.go`, `src/workflow_config_test.go`

Nothing else was in the tree (no build output, scratch or editor files), so all six were staged and committed once as **"Choose the next stage when a run ends"** with a message covering the `next` map, the decision model call, the state budget and its truncation, the reserved stages, the hand-off, the failed-run guard and the hop cap.

### Checks, before and after

The project's four checks, run from `src/`:

| check | before rebase | after rebase |
|---|---|---|
| `gofmt -l .` | clean | clean |
| `go build ./...` | ok | ok |
| `go vet ./...` | ok | ok |
| `go test ./...` | ok (64.4s) | ok (64.4s) |

**Passed before, passed after: done.**

### The rebase

`git rebase main` replayed the single commit with no conflicts. Main had moved three commits (`e58a370`, `5508d0f`, `1117626`) that touched only the working `config.yaml` — coder model and prompt settings — and this task deliberately does not edit that file, so the two sides never met. Nothing was dropped and nothing needed deciding. No rebase was left in progress.

### Where it ended

```
599c573 Choose the next stage when a run ends
1117626 One coder run at a time   <- main's tip
5508d0f Coder moves to Qwen3.8-Flash-Next
```

`git merge-base --is-ancestor main HEAD` holds: exactly one commit on top of main's tip. Working tree is clean. Not pushed.

### For the next stage

Nothing to carry over. The branch is ready for whatever `config.yaml` edit the ticket leaves to a person — the code adds the keys, defaults and checks, and every configured agent still has no `next`, so today's behaviour is unchanged.
