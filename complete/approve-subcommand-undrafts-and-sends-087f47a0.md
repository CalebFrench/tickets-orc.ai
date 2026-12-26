---
id: approve-subcommand-undrafts-and-sends-087f47a0
agent: commit
priority: 2
history:
  - {run: 468d997e576c, agent: coder, start: "2026-11-07T09:28:39.898926484Z", end: "2026-11-07T09:48:46.323228431Z",
    exit: 0}
  - {run: 172c897fbf63, agent: review, start: "2026-11-07T09:49:11.387159764Z", end: "2026-11-07T10:09:31.210775703Z",
    exit: 0}
  - {run: 6959b7c46134, agent: commit, start: "2026-11-13T20:45:52.614845125Z", end: "2026-11-13T20:47:58.635530173Z",
    exit: 0}
---
# approve subcommand undrafts and sends

## Description

Promoting a draft is two steps that always happen together: rename `<id>.md.draft` to `<id>.md`,
then `task send <id> <agent>`. Forgetting the first is an error message about a draft, and doing
the first without the second leaves a ticket that nothing will ever pick up - both have happened
tonight.

`orc.ai approve <ref> <agent>` does both: it undrafts the ticket and sends it in one step. The
agent is an argument every time, so approving is always a deliberate statement about who runs it.

## Acceptance criteria

- `approve <ref> <agent>` takes the ticket out of draft and puts it in flight, exactly as the
  rename and `task send` would have done one after the other: the file loses `.draft`, gains
  its run stamp, and the server claims it as it would any other.
- The agent is required: `approve <ref> <agent>`, and a missing agent is a usage error. The
  header is not consulted, because `human` is what a new draft carries and it is not an agent.
- An unknown agent is refused before anything is renamed, naming the agent and listing the
  configured ones.
- A ticket that is not a draft fails: it says the ticket is not a draft and points at
  `task send`, rather than being renamed and sent a second time.
- The reference resolves the way every other task command resolves one: by id or by unique
  prefix, in the blocked directory, honouring `mailbox.taskExt`.
- The id in the frontmatter is filled or checked by the same guard `task send` uses, so a file
  whose name and id disagree is refused rather than renamed into an inconsistency.
- Nothing is left half-done when a step fails: if the rename succeeds and the send does not,
  the ticket is renamed back rather than left as an unsent plain ticket.

## Plan

A third command beside `set` and `send` in `src/cmd_task.go`, sharing their helpers: `Resolve`
to find the file, `setTaskAgent` for the header, and whatever `task send` already does to
publish a ticket to the active directory. The draft suffix is already a constant in `task`.

Order: resolve, check it is a draft and fail if not, validate the agent against `cfg.Agents`,
set the header, rename off `.draft`, publish. The rollback case is the one to write carefully -
the ticket must be findable as it was if the publish refuses.

## Notes

Not `task approve` - it is a top-level verb, `orc.ai approve`, because it is what a person does
between writing a ticket and watching it run, and `task` holds the commands that work on a
ticket's contents.

---

# coder - 468d997e576c

## What was done

Implemented `orc.ai approve <ref> <agent>` as a top-level verb, in the tree at /work (which was writable):

- **src/cmd_task.go**
  - `runApprove`: flag parsing (`-config`), usage error (exit 2) unless exactly two arguments — the agent is required, never defaulted, and the header is not consulted. Prints the published path on success, like `task send`.
  - `approveTask(cfg, ref, agent)`: the testable core, in the order the ticket prescribes:
    1. `task.Resolve(cfg.Mailbox.Blocked, ref, exts)` — same id / unique-prefix resolution in the blocked directory, honouring `mailbox.taskExt`, as every other task command.
    2. Draft check: anything not ending in `task.DraftSuffix` is refused with "<file> is not a draft; use task send to send a ticket that is already plain" and nothing is touched.
    3. Agent check against `cfg.Agents` before anything is renamed: the error names the agent and lists the configured ones (sorted; a distinct message when none are configured).
    4. `setTaskAgent` — the exact id guard `task send` uses, run on the draft, so a file whose frontmatter id and name disagree is refused while still a draft, byte-for-byte unchanged.
    5. `freeze` into the active directory, then `unfreeze` under the plain name — the same two-step publish `task send` uses, so the watcher claims it exactly as it claims any other ticket (the run stamp/wip is the watcher's, as with send).
  - `restoreDraft`: the rollback. If the publish refuses after the ticket has already left the draft name (e.g. the plain name already exists in active), the frozen file is renamed back to the original draft path; a copy covers the cross-device case `freeze` handles. A failed restore is reported alongside the publish error.
  - `agentNames`: sorted configured agent names for the error.
  - `approveUsage` text in the style of `taskUsage`.
- **src/main.go**: dispatches the `approve` subcommand to `runApprove`; usage text gained an `orc.ai approve <id> <who>` line; the stale "only two commands" comment was updated.
- **src/cmd_task_test.go**: `TestApproveTask` with six subtests, each in its own temp tree: promotion to active as a plain ticket (header agent set, draft gone, no .frozen residue); resolution by task name; non-draft refusal (ticket untouched, nothing lands in active); unknown-agent refusal (agent named, configured agents listed, draft untouched); id/name disagreement refused while still a draft; and the rollback case — a colliding plain ticket in active makes the publish fail and the draft comes back, with the pre-existing active ticket unharmed.

## Verification

- `go build ./...`, `go vet`, `gofmt` all clean.
- All task/mailbox tests pass (`go test ./task/...` and the cmd_task tests). Nine tests in the module (TestWorkSourceFor, TestRepoRoot, TestBranchExists, TestWorktree*, TestGitEnvWorksInAWorktree, TestRunAgentSendsAnUntreeableTaskBack) fail, but I confirmed in a pristine `git archive HEAD` copy that they fail identically before my change — they are pre-existing environment failures (git worktree/docker dependent), not regressions.
- End-to-end CLI smoke test with a scratch config: `task new` then `approve` moved the draft to `tickets/active/<id>.md` with the agent header set; missing agent gives the usage error (exit 2); unknown agent gives "…is not a configured agent; the configured agents are coder, review"; approving an already-plain blocked ticket gives the not-a-draft message pointing at task send.

## For the next agent

- No open items on this ticket that I could see. One deliberate choice: after a failed publish the draft comes back with the agent header already updated (the header write precedes the rename, per the prescribed order); re-running approve after fixing the collision works unchanged.
- `task send` still does not validate the agent against `cfg.Agents` — approve now does. If the ticket's "same guard" intent is ever extended, send could share `agentNames` too; I did not touch send because the ticket scoped the change to the new command.

---

# review - 172c897fbf63

**Verdict: I would take this as it stands.** All seven acceptance criteria are met, each verified against the built binary; nothing is broken and nothing outside the ticket was touched. Six things are worth improving, in the order below. Only the first is more than a nit, and it is an invariant wrinkle the coder disclosed and the ticket's own plan prescribed rather than a defect, so it does not block.

## 1. Does it do what the ticket asked, criterion by criterion

I ran the built binary against scratch trees and scratch configs in /tmp, never against /work.

- **Undraft and put in flight exactly as rename + `task send`: met, exactly.** Two identical drafts: `approve same-task coder` on one, `mv` then `task send same-task coder` on the other. The published files are **byte identical**. Lands as `active/<id>.md`, draft gone, no `.frozen` residue. The run stamp (`.wip` plus run id) belongs to the watcher at claim time, exactly as with send; approve must not stamp it and does not.
- **Agent required, missing agent a usage error, header not consulted: met.** Zero, one and three arguments, and an undefined flag, all give the usage text with exit 2. A draft whose header said `agent: review`, approved with `coder`, publishes `agent: coder`. The header is written, never read.
- **Unknown agent refused before anything is renamed, naming it and listing the configured ones: met.** `orc.ai approve: "sprint" is not a configured agent; the configured agents are coder, review` (sorted), exit 2, draft bytes unchanged, nothing in active. Separate message when no agents are configured.
- **A ticket that is not a draft fails and points at `task send`: met.** `parked-1111aaaa.md is not a draft; use task send to send a ticket that is already plain`, exit 2, file untouched, nothing lands in active.
- **Resolves like every other task command, in blocked, honouring `mailbox.taskExt`: met** by construction (`task.Resolve`, the same call send uses) and verified: full id, task name (`plain-one` finding `plain-one-3333dddd`) and bare filename all resolve; two drafts sharing a name pass Resolve's own ambiguity error through; with `taskExt: [.md, .task]` a `.task.draft` publishes as `.task`.
- **Same id guard as send, disagreement refused rather than renamed into an inconsistency: met.** The guard runs on the draft, both ids appear in the error, the draft is still there under its own name and no plain copy appeared.
- **Nothing left half-done when a step fails: met in the sense asked.** With a colliding plain file already in active, the publish refuses, the draft comes back at its original path, the pre-existing active ticket is unharmed, no `.frozen` survives. The caveat is finding 1: the returned draft is not byte-identical to the one that went in.

Scope: the diff is `src/cmd_task.go` (approveUsage, runApprove, approveTask, restoreDraft, agentNames, plus the const-block comment now naming approve), `src/main.go` (dispatch, one usage line, a stale comment), and `src/cmd_task_test.go`. Nothing else. `task send` is deliberately untouched, which is right: AC3 asks approve to validate and says nothing about send.

## 2. Is it correct as written

- `go build ./...` and `go vet ./...` are clean; `gofmt -l .` lists no files. **I ran no formatter, no -w or --fix variant, no dependency update.** /work is read-only in this container (I checked with touch, as AGENTS.md says to), so all building and testing happened in copies at /tmp/review and /tmp/pristine. **/work is byte for byte what I was handed** - all 40 file hashes re-taken at the end and identical.
- `go test ./...` fails 9 tests: TestWorkSourceFor, TestRepoRoot, TestBranchExists, TestWorktreeForCases, TestWorktreeForWithoutRepository, TestWorktreeForReusesAnExistingDirectory, TestWorktreeRoot, TestGitEnvWorksInAWorktree, TestRunAgentSendsAnUntreeableTaskBack. **Confirmed pre-existing**: the same 9 fail on a pristine `git archive HEAD` at /tmp/pristine; every one of them wants to write to /repo.git, which is read-only here. The coder's claim holds.
- `TestApproveTask`: 6 of 6 subtests pass, and it also passes under `-race` and with `-count=2`. Nothing in the module calls `t.Parallel`, so the per-subtest `t.Chdir(t.TempDir())` is safe.

## 3. Findings, in the order someone should fix them

1. **cmd_task.go:143 - the header write lands on the draft while it still sits in the blocked directory.** `setTaskAgent(from, agent, ext)` rewrites a file where a person is working, which is the one thing this codebase promises not to do: taskSend says it out loud at cmd_task.go:229-232 ("Freeze first ... Nothing is ever rewritten while it sits where a person is working"), and freeze's doc repeats it at mailbox.go:236-244. Measured consequence: after the rollback the draft is back but re-encoded - `agent:` changed from `human` to the approved agent, and a hand-written draft with no priority field has gained `priority: 0` (Encode writes the zero value; inert today, since nothing orders the queue by priority). Not a bug, and the ticket's plan literally ordered it this way ("set the header, rename off `.draft`"), so the coder followed orders. What right looks like if you want all three invariants at once: check the id read-only on the draft (task.Parse, compared against task.Stem - that is exactly the guard minus the write), then freeze, then setTaskAgent on the frozen file, then unfreeze, letting the existing restoreDraft undo either of the two later steps. AC6 still holds because the guard still precedes the rename, AC7 gets stronger because the draft comes back byte-identical, and the freeze rule is respected. If you keep the current order, at least pin it in the rollback subtest: cmd_task_test.go:452 only asserts that the draft exists again, never what is in it, so the mutation currently reads as an accident rather than a decision.
2. **cmd_task.go:122 - `ext := cfg.Mailbox.TaskExt` gives a []string the name `ext`.** Everywhere else in this module `exts` is the list and `ext` is one extension; taskSend writes `exts := cfg.Mailbox.TaskExt` at cmd_task.go:242, and task/naming.go and mailbox.go keep the same convention. Rename it to `exts`.
3. **cmd_task.go:147-151 - the freeze/unfreeze pair duplicates `moveTask` (mailbox.go:336-341), which is precisely "publish under the plain name".** It cannot call moveTask only because the rollback needs the `frozen` path back. One comment saying so - "moveTask, split open so the publish can be undone" - stops the next reader from tidying it into moveTask and quietly losing the rollback.
4. **cmd_task.go:132-138 and 182-191 - `agentNames` re-implements the sorted-name loop already in `agentSlots` (main.go:151-166).** Leaving main.go alone is defensible because the ticket did not ask, but two copies of "sorted configured agent names, or say none configured" will drift; agentSlots should call agentNames, and agentNames is arguably a config concern that belongs next to agentSlots rather than in cmd_task.go.
5. **cmd_task.go:156 - the combined error wraps the wrong half.** `fmt.Errorf("%v; and the draft could not be restored: %w", err, rbErr)` keeps the rollback error's identity and drops the publish error's, so `errors.Is(err, fs.ErrExist)` on an approveTask result no longer answers "the name was already taken". Only the CLI prints it today, so nothing breaks; if anything ever branches on it, wrap the publish error and mention the rollback with %v.
6. **Coverage gaps, all minor, all beyond what the test file claims to cover.** AC2 (agent required is a usage error) has no test: it lives in runApprove, untested exactly as runTask and taskNew are untested in this codebase - I verified it by hand instead. AC5's taskExt leg has no test either, also verified by hand, with Resolve's own tests carrying that logic. The "no agents are configured" message at cmd_task.go:134 and the cross-device branch of restoreDraft (cmd_task.go:171-175) are untested; the latter needs two filesystems and mirrors freeze's equivalent, which is untested too - and copyFile's O_EXCL is correct there precisely because freeze already removed the draft.

## 4. Is it written the way the rest of this code is written

Yes, and closely. The comments carry the why in the house voice ("The order is load-bearing"), and the one that matters most - that only the publish can find a ticket already undrafted - sits on approveTask where a maintainer needs it. Error strings match their neighbours (`orc.ai approve: %v` beside `orc.ai task send: %v`); approveUsage is aligned to the same description column as the other lines in main.go's usage and its -config line matches taskUsage's; `sort.Strings` follows config.go, main.go and modelsconfig.go rather than slices; and the `if ... return ... else return` shape in the agent check has precedent at main.go:82-84. The test subtests use the same full-sentence names, and the same `loadConfig("")` in a temp tree, as TestMoveTask and TestWriteTaskDraft. One inconsistency of no consequence: approve exits 2 for a failed publish where task send exits 1 via log.Fatalf. Approve is the more consistent of the two, so if it is ever changed, change send.

## 5. For whoever picks this up next

- Nothing blocks merging. Findings 2, 3 and 5 are a five-minute pass; finding 1 is a judgement call that should be made deliberately and then asserted in the test either way.
- The 9 git/docker-dependent failures are pre-existing in this environment (/repo.git is read-only). Do not chase them.
- `task send` still does not validate its agent against `cfg.Agents`; approve now does, and serveMailbox still bounces a task naming an unconfigured agent back to blocked. That asymmetry is what the ticket asked for, not an oversight.

---

# commit - 6959b7c46134

Committed the approve work and brought the branch up to date with main. Nothing was lost and nothing was rewritten.

## What was done

1. **Stash**: the tree had three modified files (src/cmd_task.go, src/cmd_task_test.go, src/main.go) and no untracked files; cleared with `git stash push -u -m "task work"`.
2. **Merge**: `git merge main` was a fast-forward, 60de461 -> 6d8e620. Main's changes were the watch subcommand (new src/cmd_watch.go, src/cmd_watch_test.go, deleted src/watcher.go and src/watcher_test.go), a big mailbox rewrite, per-agent poll/log changes, and a 9-line addition to TestRunLogPath in src/cmd_task_test.go.
3. **Stash pop**: conflicts in src/main.go only; src/cmd_task.go and src/cmd_task_test.go auto-merged cleanly. The main.go conflict was "both sides added a subcommand" - main's `watch` and this task's `approve`. All three hunks (usage text, the subcommand comment, the dispatch switch) were resolved with both commands surviving: usage gained both lines, the comment now reads "the file-level task commands, the approve and the watch", and the switch carries both `case "approve"` and `case "watch"`. I verified both sides' other changes survived the auto-merge too: main's TestRunLogPath additions are in the merged test file, and the task's TestApproveTask is intact.
4. **Checks** from src/: `go build ./...`, `go vet ./...`, `gofmt -l .` (empty) all clean; `go test ./...` passes in all three packages, including all six TestApproveTask subtests. Notably, the 9 git/docker-dependent failures (TestWorkSourceFor, TestRepoRoot, etc.) that the coder and review runs reported did NOT reproduce here - they pass in this container, so no pre-existing failures needed to be noted.
5. **Commit**: e569d8b "orc.ai approve <ref> <agent>: undraft a blocked ticket and send it to an agent in one step", 3 files, +332/-2 - exactly the task's work on top of main, with the conflict resolution described in the message. Nothing else went in; tree is clean and the branch is exactly one commit ahead of main. Not pushed.

## For the next agent

- The stash entry "task work" (stash@{0}) is still there: git keeps the stash when a pop hits a conflict, and I left it in place deliberately rather than drop anything. Its entire content is now contained in commit e569d8b - it is a redundant duplicate, safe to `git stash drop` when convenient.
- The review's findings 2, 3 and 5 (exts naming, a comment on the freeze/unfreeze pair, the wrapped-error choice in approveTask) are unaddressed; this run only merged and committed, it made no code changes beyond the main.go conflict. Finding 1 (header written on the draft before the freeze) remains the review's judgement call, unchanged.
- The reviewer's note that approve exits 2 where task send exits 1 stands; the merge did not touch either.
