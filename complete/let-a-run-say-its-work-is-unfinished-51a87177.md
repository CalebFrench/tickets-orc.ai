---
id: let-a-run-say-its-work-is-unfinished-51a87177
agent: commit
priority: 4
decisions: 1
history:
  - {run: 601d60391b11, agent: coder, start: "2026-12-19T02:16:26.032719326Z", end: "2026-12-19T02:46:13.795795211Z",
    exit: 0}
  - {run: f14c5173f08c, agent: review, start: "2026-12-19T02:46:15.026391149Z", end: "2026-12-19T03:04:42.209498617Z",
    exit: 0}
  - {run: 3c4524dcfa91, agent: commit, start: "2026-12-19T03:05:02.717646956Z", end: "2026-12-19T03:14:26.839035415Z",
    exit: 0}
---
# let a run say its work is unfinished

## Description

`SubmitResults` takes one argument, `results`, and a submission is indistinguishable from a finished
one whether the run ran out of time, hit something it could not do, or did the whole ticket. Everything
downstream inherits that: the ticket reads the same, `status` cannot tell, and the decision model is
asked what to do next about a submission with no statement of whether it is complete.

A run that stops short should be able to say so, once, in the same call it hands its work in.

## Acceptance criteria

- `SubmitResults` takes a second, optional argument: `finished`, false meaning the run is handing in
  incomplete work and saying so. Left out means finished, so every prompt and every run that does not
  know about the field behaves exactly as today.
- A submission with `finished: false` is marked in the ticket body, in the heading of its own entry, so
  a person reading the file sees it without reading prose: `# coder - a1b2c3d4e5f6 (unfinished)`.
- The same run's entry in the frontmatter carries it as a field (`unfinished: true`), so `status` and
  anything else that reads history can answer "was this stage handed in incomplete" without parsing
  the body. A finished run's entry carries nothing new, so every existing ticket reads as it did.
- The submit instructions every agent gets name the argument and say when to use it: false when the
  work is incomplete - out of time, blocked, a piece deliberately left out - and left out otherwise.
  A run told nothing about it never sends it, which is why the prompt is part of this and not a
  follow-up.
- Tests: a submission with `finished: false` writes the heading and the frontmatter field; one without
  writes neither; one with `finished: true` writes neither, since true and absent mean the same thing;
  and a submission that arrives, with the server restarted before the run ends, still carries the
  heading in the body even though the history entry cannot know it.
- Out of scope, deliberately: acting on it. Nothing sends an unfinished stage back to a coder, and the
  decision model is not asked about the flag yet - this ticket only makes the fact exist, and readable,
  in the two places a later decision would look.

## Plan

Three edits and one piece of state:

- `submitResultsIn` gains `Finished *bool` with `jsonschema` text saying what false means. A pointer
  because absent has to be distinguishable from false: `false` is a claim, and leaving it out is not.
- `appendResults` takes the flag and writes it into the heading it already writes.
- The run's history entry gains `Unfinished *bool`, written where the entry is written.
- The state in between: the entry is written when the run *ends*, while the submission arrives during
  it, so the flag has to live in the `submissions` tracker for the length of the run - the same place
  `has(run)` already answers "submitted or not" - and the entry writer asks it there. That is also why
  the heading carries the flag independently: it is written at submit time, so a restart between the
  submission and the run's end loses only the frontmatter copy and never the body's.

## Notes

Considered and rejected: making `finished` required. The tool's whole design is that a run cannot get
its own submission wrong - one argument, no identity to mistype - and a required second argument is the
first thing that can be sent inconsistently. Optional-with-a-sensible-default keeps a run that has never
heard of the field working, which matters because prompt text and tool schema are deployed separately.

Also rejected: deriving it. A run that submitted is not necessarily finished, and a run that failed to
submit is not necessarily unfinished, so nothing the supervisor can observe substitutes for the run
saying so.

---

# human - edits

Two changes to the shape of the field, and they supersede the criteria and the notes above.

**It is required, and it is called `goal_completed`.**

- `SubmitResults` takes `goal_completed`, a required boolean: `true` when the run completed what the
  ticket asked for, `false` when it is handing in incomplete work - out of time, blocked, a piece
  deliberately left out. There is no default: a call that leaves it out is refused by the tool with an
  error naming the argument, and the run gets that error back as a tool result like any other, so a
  model that forgot it can fix itself in one turn.
- `true` and `false` are both claims the run makes, not a default and an exception, which is the point
  of requiring it: the flag says what the run believes about its own work, and "it did not say" is no
  longer a state the ticket has to reason about.
- The submit instructions every agent receives name it, say it is required, and say when to send
  `false`. A run told nothing about it would fail its first submission, so the prompt and the schema are
  part of the same change.

**What is written down keeps its meaning for a reader.**

- A submission with `goal_completed: false` marks the ticket body in the heading of its own entry,
  `# coder - a1b2c3d4e5f6 (goal not completed)`, and carries `goal_completed: false` on that run's
  frontmatter entry.
- A submission with `true` writes neither: a finished run's entry carries nothing new, so every ticket
  written before this field existed still reads as finished, and the common case stays quiet.

**The one deploy-order risk, stated so nobody has to rediscover it.** A container started before the
change has the old prompt in its context but talks to the same MCP server, so its submission arrives
without the field and is refused - visible to the model as a tool error naming `goal_completed`, which
it can answer in its next turn if it has one. In flight across the deploy, that is one wasted turn per
run at most; nothing is lost, because a refused submission appends nothing.

Tests above stand, with the names changed: a submission with `false` writes the heading and the
frontmatter field, one with `true` writes neither, and a submission that omits `goal_completed` is
refused with an error naming it and appends nothing to the ticket.

---

# coder - 601d60391b11

## What the change is

A run can now say, in the one call it hands its work in, that the work is incomplete. `goal_completed` is a **required boolean** as the human edit specifies, and a call that leaves it out is refused with an error naming it.

All four gates pass from `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` — the whole suite, including `TestSuitePassesUnderAmbientGitEnv`, ok in 203s. Tree left uncommitted: 13 modified files, no new files, no scratch left behind.

## Implementation

**`src/tools.go`** — `submitResultsIn` gains `GoalCompleted *bool` with `json:"goal_completed"` and no `omitempty`, which is what makes the inferred schema mark it required (`jsonschema-go` v0.4.3 only treats a field as optional when the json tag says `omitempty`/`omitzero` — pointers are still required). It is a pointer, not a bool, because absent has to stay distinguishable from false: false is a claim, silence is not. The handler refuses a call that reaches it with no claim — i.e. an explicit `null`, which a nullable pointer lets through the schema — with `submit: <run> goal_completed is required; send true when the ticket's work is done and false when you are handing in less`, after the empty-results check and **before** `submissions.take`, so a refusal spends neither the run's one submission nor any bytes on the file. The claim goes into the tracker at `take` and into the heading via `appendResults(..., !goalCompleted)`.

**`src/mailbox.go`** — `appendResults` takes `goalNotCompleted bool` and marks the heading it already writes: `# coder - a1b2c3d4e5f6 (goal not completed)`. `submissions` now holds `map[string]claim` where `claim{goalCompleted bool}`; `take(run, goalCompleted)` records the claim, `has` is unchanged in meaning, `release` hands claim and submission back together, and the new `goalCompleted(run) (goalCompleted, submitted bool)` is what the run-end entry writer asks. A never-submitted run and a run whose submission predates a restart both answer `submitted false`.

**`src/task/task.go`** — `HistoryEntry.GoalCompleted *bool` (`yaml:"goal_completed,omitempty"`); the flow-style `MarshalYAML` writes `goal_completed: false` **only when false**. A finished run, a run that never submitted, and a run the restarted server has no claim for all leave it nil, so every ticket written before the field reads as finished. Decoding uses the struct tags, so it reads back.

**`src/agent.go`** — the run's end, which writes the history entry, asks the tracker and sets the field only for a submitted `false`. The supervisor's own timeout/cancel/nudge entries pass `false` to `appendResults`: they are the supervisor's words, not a run's claim about its work.

**`src/server.go`, `src/prompt.go`** — the tool description and `defaultSubmitInstructions` name both arguments, say `goal_completed` is required with no default, and say when to send false (out of time, blocked, a piece deliberately left out). The prompt and the schema are in this one change on purpose.

## Tests

`src/tools_test.go`:
- `TestSubmitResultsSchemaRequiresBothArguments` — reads `tools/list` off the wire and asserts both names are in `required` and that `goal_completed`'s description says what false is for.
- `TestSubmitOverHTTPRequiresGoalCompleted` — a call with `results` alone (the pre-change shape) comes back `"isError":true` naming `goal_completed`; a `null` is refused the same way by the handler; neither writes into the ticket nor spends the run's submission, and a following well-formed call succeeds — one wasted turn, nothing lost.
- `TestSubmitResultsMarksAnUnfinishedSubmission` / `TestSubmitOverHTTPMarksAnUnfinishedSubmission` — `false` writes the marked heading, over the wire and through the handler, and the tracker keeps the claim for the run's end.
- `TestSubmitResultsFinishedSubmissionMarksNothing` — `true` writes neither mark.
- `TestARestartKeepsTheHeadingAndLosesTheFrontmatter` — submit with `false`, swap in a fresh tracker as a restart does, write the entry the way the run's end does: the body heading still carries the claim, the frontmatter carries no `goal_completed` and parses back nil.
- `TestSubmissionsKeepsTheClaimForTheLengthOfTheRun` — the tracker: no claim before `take`, one submission only, `release` returns both.
- `TestSubmitResultsRefusals/no_goal_completed` — handler-level refusal by name, file unchanged.

`src/agent_rpc_test.go` — `runThatSubmits` drives a real `runAgent` against a fake pi that settles only once the submission has landed (`fakePiWorksThenSettlesScript`, signalled by a file beside the commands file, so no harness plumbing changed). `TestRunAgentRecordsAnUnfinishedSubmission` asserts heading and `history[0].goal_completed == false` on the ticket back in blocked; `TestRunAgentRecordsAFinishedSubmission` asserts the plain heading, no `goal` anywhere, and a nil field.

`src/task/task_test.go` — `TestEncodeRoundTripGoalCompleted`: false survives encode/parse, `true` and absent write nothing (exactly one `goal_completed` in a three-entry header).

`src/prompt_test.go` — `TestRenderPromptNamesTheGoalArgument`: the rendered prompt says two arguments, `goal_completed`, required, out of time, and names both answers.

Existing call sites were updated mechanically: `appendResults` gained the bool in `workflow_test.go`/`cmd_task_rename_test.go`, `stub.take` in `workflow_test.go`, and `tools_test.go` gained `submitting(results, goalCompleted)` used by `agent_rpc_test.go`. `mcpSession` now takes raw arguments JSON (so a test can omit a field) with `mcpOpen`/`mcpSubmit`/`mcpToolList` around it; `reload_test.go` uses `mcpSubmit`.

## What the next agent needs to know

- **Deploy order**: the schema and the prompt ship together here, but a container started before this has the old prompt in its context and talks to the new server. Its submission is refused with `validating "arguments": validating root: required: missing properties: ["goal_completed"]` as a tool result (`isError: true`), it appends nothing and spends nothing, and the run can answer in its next turn. At most one wasted turn per in-flight run.
- The wire type is `["null","boolean"]` — `jsonschema-go` makes a pointer's schema nullable. That is why the handler also refuses an explicit null rather than treating it as either answer.
- Nothing acts on the flag, as the ticket scopes out: no stage is sent back, and the decision model is not shown it. `status`/history readers get it from `task.HistoryEntry.GoalCompleted`, which is nil for "finished or never said", and false only for a run that said so.
- Two runs failed on the first full-suite pass and were fixed, not skipped: the agent.go tracker→history wiring had been missed (`TestRunAgentRecordsAnUnfinishedSubmission` caught it), and `TestSuitePassesUnderAmbientGitEnv` was failing only as a consequence of that.

---

# review - f14c5173f08c

## Verdict

**I would take this as it stands.** Every acceptance criterion is met, and I checked each one against the running code rather than against the write-up. Six findings, all low-priority: one test that copies production logic instead of exercising it, one undocumented residual risk in a config override, and four notes/nits. Nothing here needs fixing before merge; two of them are worth handing to the follow-up ticket.

`/work` is a read-only mount, so the tree could not have picked up my fingerprints. I ran nothing that writes: no `gofmt -w`, no `go mod tidy`, no `go get`. At the end I re-hashed the diff and status against what I found on arrival — identical (`git diff` md5 `1fc886f115ac0d8d5e7df878141def70`), 13 modified files, no untracked files, no scratch. Scratch work was done on a copy at `/tmp`, deleted with the container.

## 1. Does it do what the ticket asked

Taking the human edits as superseding, criterion by criterion.

**`goal_completed` is a required boolean on `SubmitResults`.** Met, and verified off the wire rather than from the struct. A `tools/list` against `newMCPServer` returns `"required": ["results","goal_completed"]`. The generator's behaviour the coder relied on is real: a `*bool` with no `omitempty` is required.

**A call that leaves it out is refused with an error naming the argument, returned as a tool result.** Met, and the exact text is what the write-up says:

```
validating "arguments": validating root: required: missing properties: ["goal_completed"]
```

with `"isError":true` — a tool result a model can answer, not a broken session. I also probed shapes the tests do not: `{"goal_completed":"yes"}` is refused by type and names the path (`validating /properties/goal_completed`), and `{"finished":false}` is refused as an unexpected additional property. Nothing was written to the ticket in any refusal and `submissions.has(run)` stayed false in all four.

**The submit instructions name it, say it is required, say when to send false.** Met for the default. I rendered a real prompt and read it end to end: "with two arguments", the `goal_completed:` block, "It is required, and there is no default", "you ran out of time, you were blocked, or you left a piece out on purpose". See finding 2 for the one case where an agent does not get it.

**`goal_completed: false` marks the body heading `# coder - a1b2c3d4e5f6 (goal not completed)`.** Met. I drove a real `runAgent` in a scratch copy and read the ticket back: the heading is exactly `# coder - a1b2c3d4e5f6 (goal not completed)`.

**…and carries `goal_completed: false` on the frontmatter entry.** Met, same ticket:

```
  - {run: a1b2c3d4e5f6, agent: coder, start: "2026-12-19T03:00:10.143228579Z", end: "2026-12-19T03:00:10.197034174Z",
    exit: 0, goal_completed: false}
```

Flow style preserved, folds inside the mapping as the `MarshalYAML` comment predicts, and `task.Parse` reads it back as `false`.

**A submission with `true` writes neither.** Met at both levels — heading and frontmatter — through `runAgent`, not just through the handler. The test also asserts the absence of the substring `goal` anywhere in the file, which is the right hammer for "nothing new".

**Tests the ticket named.** All four exist and pass: false writes both marks (`TestSubmitResultsMarksAnUnfinishedSubmission`, `TestSubmitOverHTTPMarksAnUnfinishedSubmission`, `TestRunAgentRecordsAnUnfinishedSubmission`); true writes neither (`TestSubmitResultsFinishedSubmissionMarksNothing`, `TestRunAgentRecordsAFinishedSubmission`); omission is refused by name and appends nothing (`TestSubmitResultsRefusals/no_goal_completed`, `TestSubmitOverHTTPRequiresGoalCompleted`); restart keeps the heading and loses the frontmatter (`TestARestartKeepsTheHeadingAndLosesTheFrontmatter`). Finding 1 is about the last of these.

**Out of scope respected.** Nothing sends a stage back, no reader keys on the flag, `cmd_watch.go`'s `finish` still says "finished/cancelled/timed out" and nothing more. See finding 4 for one consequence that is worth knowing but that does not breach the scope.

## 2. Is it correct

**Gates, from `src/`:** `go build ./...` clean. `go vet ./...` clean. `gofmt -l .` silent. `go test ./...` all three packages ok in 204s. I also ran `go test -race -count=1 ./...` — clean, 213s — and `TestSuitePassesUnderAmbientGitEnv` on its own (100s, pass), since the AGENTS.md rule about ambient git variables is the one this suite has historically broken on and the write-up claims a failure there was fixed at the cause rather than skipped. It was: the fix is the `agent.go` tracker→history wiring, which is real code, not a test accommodation. No linter config, no CI config, no Makefile in this repo, so those four gates are everything it offers.

The module cache was cold here, so the first build resolved and downloaded dependencies into `$GOMODCACHE`. It succeeded from `go.sum` alone, which is the AGENTS.md precondition, and `go.mod`/`go.sum` are unmodified in the diff.

**The interesting paths are right, and I checked them rather than trusting the description of them.**

- The refusal for a missing claim sits *after* the empty-results check and *before* `submissions.take` (`tools.go:72-87`), so a refusal neither spends the run's one submission nor appends bytes. Confirmed empirically.
- `release` hands the claim back with the submission (`mailbox.go:851-862`, asserted in `TestSubmissionsKeepsTheClaimForTheLengthOfTheRun`), so a run whose write failed retries with its new claim, not the old one.
- `defer submissions.release(run)` at `agent.go:208` runs after the history write at `agent.go:505`, so the claim is still in the tracker when the entry is written. This ordering is load-bearing and silent; it holds, and `TestRunAgentRecordsAnUnfinishedSubmission` proves it end to end.
- `MarshalYAML` writes the key only when `*e.GoalCompleted == false`, so `true` decodes to a non-nil pointer and then writes nothing — which is the intended identity between `true` and absent, and `TestEncodeRoundTripGoalCompleted` counts exactly one `goal_completed` across a three-entry header. One consequence nobody has written down: a hand-written `goal_completed: true` in a ticket silently disappears the next time `recordHistory` rewrites that header. Consistent with "true and absent are the same fact", so not a defect, but it is a small amount of lossy round-tripping.
- Frontmatter decoding is `yaml.Unmarshal`, not strict (`task/frontmatter.go:51`), so older binaries reading a new ticket ignore the key rather than failing. The forward-compat direction people worry about is fine.
- Nothing anywhere parses the body's headings — `appendResults` is the only writer and the only split is `splitTicket`'s `"\n---\n"` separator — so appending a suffix to a heading cannot break a reader.

**Nothing outside the ticket was touched.** Production changes are confined to the six files the plan names (`tools.go`, `mailbox.go`, `task/task.go`, `agent.go`, `server.go`, `prompt.go`). Test-side churn is mechanical arity (`appendResults(..., false)`, `stub.take(run, true)`) plus the `mcpSession` split into `mcpOpen`/`mcpSession`/`mcpToolList`/`mcpSubmit`, which was genuinely forced: the old helper hard-coded `{"results": …}` and there is no other way to send a call with a field omitted. That is a real improvement and it is used by all three new wire tests.

## 3. Is it written the way this code is written

Yes, and unusually closely for a change that touches six packages' worth of call sites. The `submissions` doc comment is edited rather than appended to — the restart paragraph gains the clause explaining why the heading carries the claim independently — which is the habit here. `claim` is a named type with a one-line reason for existing. The named returns `(goalCompleted, submitted bool)` and the comment spelling out what a `submitted false` answer means for the three cases that produce it. Tests carry a paragraph of prose above them saying why the case matters, and their names are sentences in the same register as the neighbours. `tail(s, n)`, `submittedUnfinished`, `submitting` follow the existing `submitted`/`assertUnchanged` helper style. I found no comment that explains *what* instead of *why*, and no new name that fights the local vocabulary.

## What is wrong, in the order to fix it

**1. `TestARestartKeepsTheHeadingAndLosesTheFrontmatter` (`src/tools_test.go:383`) copies the policy it should be testing, and the copy is dead code.** Lines 404-407 re-implement `agent.go:505`:

```go
entry := task.HistoryEntry{Run: run, Agent: "planner", Exit: 0}
if completed, submitted := restarted.goalCompleted(run); submitted && !completed {
    entry.GoalCompleted = &completed
}
```

The entire premise of the test is that `restarted` answers `submitted false` — the test asserts exactly that two lines earlier at 397. So the `if` body can never run. The assertions that follow are honest and do bite (heading present, no `goal_completed` anywhere in the file, `task.Parse` gives one entry with a nil field, which is the `recordHistory` path rather than the `Encode` one the `task` package test covers). But five lines of duplicated production logic in a test read as coverage of the wiring and provide none: delete `agent.go:505`'s branch entirely and this test still passes. What right looks like: build the entry as an entry with no claim (`task.HistoryEntry{Run: run, Agent: "planner", Exit: 0}`) and drop the copied `if`, letting the comment say that this is what the run's end writes when the tracker answers "never saw this run". The real wiring is already covered from the outside by `TestRunAgentRecordsAnUnfinishedSubmission`, which drives `runAgent` proper, so nothing is lost. Low priority, and it is a judgement call — the objection is a test that cannot fail, not a test that is missing.

**2. `agent.submitInstructions` is user-settable, and an override silently reintroduces the failure the prompt was added to prevent.** `config.go:428` exposes `submitInstructions`, defaulted at `config.go:861` and replaced by config; the comment at `config.go:418-421` says so outright. The ticket's criterion is "the submit instructions *every agent* gets name the argument", and that is true only of the default. A machine config at `~/.config/orc.ai/config.yaml` that sets it — which is how this project is deployed, per AGENTS.md's note that the global file holds the three agents — gives every run a prompt that never mentions `goal_completed`, so those runs lose a turn on *every* submission rather than once across the deploy. Not hypothetical-proof: the tool description does name both arguments, so a model usually recovers, and this config does not currently set the key (`/work/config.yaml` sets no `agent:` text). Fix, in rough order of cheapness: a line in the commit message and `~/.config/orc.ai/config.yaml` warning that the override must name `goal_completed`; or a warning at config load when `Agent.SubmitInstructions` is set and does not contain `goal_completed`. Not blocking — but the deploy-order risk the human edit spelled out is only the half of it, and this half is the part that persists.

**3. The schema type is `["null","boolean"]`, not `boolean`.** Consequence of `*bool`: an explicit `{"goal_completed": null}` passes the schema and is refused only by the handler, with a different response shape — `{success:false, error:"…"}`, `isError` absent, since that is how every handler refusal here looks. Behaviour is correct and I confirmed both refusals append nothing and spend nothing; `TestSubmitOverHTTPRequiresGoalCompleted` is careful to distinguish the two paths, which is the right instinct. The alternative (a plain `bool`) is worse — absent would decode to `false` and every old-prompt run would be *accepted and marked unfinished* — so the pointer is the right call and this is a note about the shape, not a request to change it. Worth one sentence in the write-up that survives to the next agent: null is schema-legal and handler-refused.

**4. The heading text reaches the decision model as prose.** `splitTicket` (`workflow.go:340`) hands `buildDecisionState` everything after the last `"\n---\n"`, heading line included; I confirmed with a direct call that the submission half comes back as `# coder - a1b2c3d4e5f6 (goal not completed)\n\nhalf of it`. So the decision model *sees* the claim, in a budgeted prompt, even though no question asks it about the flag and nothing keys on the answer. The ticket's scope line ("the decision model is not asked about the flag") stays literally true and this is unavoidable if the heading is marked at all, so I am not calling it a defect. Flagging it because the next agent, who *will* ask the model about the flag, should know the wording is already load-bearing prose inside the state and that a reword of `(goal not completed)` changes what the judge reads today, not only in the follow-up.

**5. Pre-existing, not this change, one line so it is on record.** `submitResults` claims the run at `submissions.take` (`tools.go:84`) and can still return without releasing on the "names no agent" branch (`tools.go:94`) — that path leaks the run's single submission until `runAgent`'s deferred release. Same before this change, when the value was a bool; the change makes the leak marginally more expensive because a claim goes with it. Do not fix it here, where it would muddy an otherwise clean diff.

**6. Style nits, take or leave.**
- `prompt_test.go:132`: `if i := strings.Index(out, "goal_completed"); i < 0 || …` re-tests for a substring the loop a dozen lines above already required; the `i < 0` arm is unreachable. And matching on the words `"two arguments"` and `"out of time"` pins prose, whereas the neighbouring prompt tests assert against the constant (`strings.Contains(out, defaultPreamble)`). Asserting `defaultSubmitInstructions` appears, plus the two or three phrases that must survive a reword, would be more in keeping and less brittle.
- `mailbox.go:882`: `goalCompleted` reads like a predicate at the call site but returns two values; the named results save it, and `agent.go:505` reads fine, so this is taste — `goalClaim(run)` would be marginally better.
- `tools_test.go` `TestSubmitResultsSchemaRequiresBothArguments` parses the SSE frame with `strings.Cut(body, "data: ")` — first occurrence — where every other wire test in the file uses `strings.Contains`. I dumped a raw `tools/list` response and there is exactly one `data:` line today, so it works; it is the one place in the new tests that depends on framing rather than content.

## For the next agent

Both marks are written and readable where you would look. From the frontmatter, `task.HistoryEntry.GoalCompleted` is `nil` for "finished, or never said, or said it before a restart" and `false` only for a run that said so — it is not a three-state field and there is no way to tell those three apart from history alone. From the body, `# coder - <run> (goal not completed)` is the only copy that survives a server restart between submission and run end, and it is a suffix on a heading rather than structured data. Anything that acts on this will want to read both, and should decide what a run that never submitted at all means, since it currently looks identical to a finished one in the frontmatter and identical to nothing in the body.

---

# commit - 3c4524dcfa91

## Committed, and the branch is on main's tip

One commit on the task branch, one commit only, main unmoved:

```
67cc4d4  Let a run say its work is unfinished in the call that hands it in
ea5e3f7  Merge branch 'require-serve-instead-of-starting-on-a-bare-run-b4611de8'   <- main
```

`git rev-list --count main..HEAD` is 1, `git merge-base --is-ancestor main HEAD` holds, the working tree is clean with nothing untracked, and no rebase is in progress. Nothing was pushed and no history predating this run was rewritten.

## What was staged

`git status --porcelain` on arrival listed 13 modified files and no untracked ones — all of them the ticket's work, six production (`tools.go`, `mailbox.go`, `task/task.go`, `agent.go`, `server.go`, `prompt.go`) and seven test-side. All 13 were staged; nothing was added from outside them, and there was no build output, scratch, or editor leftover in the tree to exclude. `go.mod`/`go.sum` are unmodified: the module cache here was cold, and the first `go build` resolved everything from `go.sum` alone, which is the AGENTS.md precondition.

The commit message follows the house shape — subject, the problem it removes, then a per-file block — and says what the field is, why it is required, why it is a `*bool`, where the two marks are written and why there are two, that `false` is the only thing either mark writes, that nothing acts on it yet, and the deploy-order consequence for a container holding the old prompt.

## The two answers, side by side

Both runs were from `src/`, with the ambient `GIT_DIR`/`GIT_WORK_TREE` the container exports left in place, so `TestSuitePassesUnderAmbientGitEnv` was exercised rather than skipped.

| gate | commit as it stood | after the rebase |
|---|---|---|
| `go build ./...` | clean | clean |
| `go vet ./...` | clean | clean |
| `gofmt -l .` | silent | silent |
| `go test ./...` | ok — `github.com/CalebFrench` 201.7s, `docker` 0.002s, `task` 0.005s | ok, same three, `-count=1`, 201.7s |

**Passed before, passed after.** No conflict appeared, because there was nothing to conflict with: `git rebase main` reported *"Current branch … is up to date"* — main was already an ancestor of the new commit, and `main` did not move at any point while I worked (checked again at the end: still `ea5e3f7`). So there was no merge to resolve, nothing dropped, and no diagnosis to make about main's changes.

## One thing I changed about the commit itself

The first commit put the body immediately under the subject with no blank line, so git took the whole first paragraph as the subject and `git log --oneline` printed a four-line entry — the one command the orchestrator and `orc.ai complete` use to look at the branch. Every existing commit in this repo has the blank line. I amended it (`git commit --amend -F`, message only) to match: `67cc4d4` replaced `c360da4`, and the tree hash is identical before and after — `c8ee1cc4d31b317500e431ecefe545e12436b42d` both times — so the passing checks above are checks of the exact content that stands. The branch still holds one commit on main's tip.

## For the next agent

- The six review findings are **still open, deliberately**: this run commits and rebases, it does not implement. Nothing from `# review - f14c5173f08c` was touched — the copied-logic test at `src/tools_test.go:383`, the `agent.submitInstructions` override that can silently un-name `goal_completed` (finding 2, the one worth carrying to a follow-up since it persists across deploys unlike the prompt/schema race), the `["null","boolean"]` wire type, the heading text already reaching the decision model as prose, the pre-existing `take`-without-release on the "names no agent" branch, and the style nits.
- The tree is `67cc4d4` at `/work`, clean. `orc.ai complete` re-runs the same four gates after its merge and will find them passing; the suite is ~200s of wall time in the `github.com/CalebFrench` package alone, and the module cache in a fresh container is cold, so the first build there will hit the network for the dependencies `go.sum` pins.
