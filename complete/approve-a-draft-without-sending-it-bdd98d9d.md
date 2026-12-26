---
id: approve-a-draft-without-sending-it-bdd98d9d
agent: commit
priority: 3
history:
  - {run: 2e6c05a4f091, agent: coder, start: "2026-11-15T19:58:12.651641444Z", end: "2026-11-15T20:15:50.107488116Z",
    exit: 0}
  - {run: 2633adfff74c, agent: review, start: "2026-11-15T20:15:51.276883016Z", end: "2026-11-15T22:30:45.553348249Z",
    exit: 143, cancelled: true}
  - {run: c9b424d59b56, agent: review, start: "2026-11-16T05:37:59.543966603Z", end: "2026-11-16T05:56:03.425910636Z",
    exit: 143, cancelled: true}
  - {run: 55696e94b52c, agent: review, start: "2026-11-16T22:02:24.631801755Z", end: "2026-11-16T22:17:37.577657538Z",
    exit: 0}
  - {run: afca5842c7df, agent: commit, start: "2026-11-16T22:25:53.248564055Z", end: "2026-11-16T22:32:42.951642164Z",
    exit: 0}
---
# approve a draft without sending it

## Description

`orc.ai approve <ref> <agent>` does two things at once: it takes a ticket out of draft and hands it
to an agent. There are moments when only the first half is wanted - a draft that has been read and
agreed with, which should be ready to send but must not start running yet, because the queue is full,
because it waits on another ticket, or because the person wants to send it in the morning.

Today that is a `mv` by hand, and it is the one task-file operation with no command behind it.

`orc.ai approve <ref>`, with no agent, takes the ticket out of draft and leaves it in `blocked/`.

## Acceptance criteria

- `orc.ai approve <ref> <agent>` behaves exactly as it does today: the draft suffix goes, the agent is
  written into the header, and the ticket moves to `active/` where the mailbox claims it.
- `orc.ai approve <ref>`, with one argument, removes the draft suffix and leaves the ticket in
  `blocked/` with its header untouched - including the agent it already names. Nothing starts.
- Both forms print the path the ticket ends up at, and nothing else.
- An agent that is not configured is refused before anything is renamed, in the two-argument form, as
  it is today.
- A ticket that is not a draft is refused in both forms, naming the state it is in, because approving
  something already approved is a mistake worth hearing about rather than a silent `mv`.
- A reference that matches nothing, or matches more than one task, is refused with the ids listed, the
  same as every other task command.
- The usage text says both forms and what each does, since the difference between "approved" and
  "approved and sent" is the whole point of the command.
- Tests cover: the two-argument form sending; the one-argument form leaving the ticket in `blocked/`
  with its header byte-identical; a non-draft refused in both forms; an unconfigured agent refused in
  the two-argument form with nothing renamed; and an unknown reference refused.

## Plan

`runApprove` in `src/cmd_task.go` takes one or two arguments instead of exactly two. With two it calls
`approveTask` as it does now. With one it calls a second, smaller function - `undraftTask(cfg, ref)` -
that resolves through the shared resolver, refuses anything that is not a draft, and renames
`.draft` away in the directory it found.

The comment above the argument check currently says the agent is always an argument, "so approving is
always a deliberate statement about who runs it". That reasoning stops being true here and the
comment should say why the second argument is optional: it separates "this is worth doing" from
"start it now".

## Notes

This is the other half of `approve`, and it makes the two states a person actually uses explicit:
approved, and approved-and-sent. `depends-on` already covers "do not start this yet"; this is for the
case where nothing but the person's own timing says so.

Out of scope: a way to un-approve (put a ticket back into draft). If that turns out to be wanted, it is
its own argument, and it needs a story about what happens to a ticket that has already run.

---

# coder - 2e6c05a4f091

## What was implemented

`orc.ai approve <ref>` (one argument) now undrafts a ticket and leaves it in `blocked/`; `orc.ai approve <ref> <agent>` is unchanged and still sends. Tree is left uncommitted, four files modified.

**`src/cmd_task.go`**

- `runApprove` accepts one or two positional arguments (`fs.NArg() < 1 || fs.NArg() > 2` is the usage error). Two → `approveTask(cfg, ref, agent)` as before; one → the new `undraftTask(cfg, ref)`. Both paths print exactly the returned path on stdout and nothing else, exit 0; refusals are 1 on stderr; the config-missing and bad-flag paths are still 2.
- The comment above the argument check was rewritten as the task asked: it now says the second argument separates "this is worth doing" from "start it now", and that there is still no agent to *default* to — the optional argument is a choice, not a fallback.
- New `undraftTask(cfg, ref)`: resolves through `resolveOne` over `cfg.Mailbox.Blocked` only (same directory set as `approveTask`, so the same references and the same zero-match/multi-match refusals with ids listed), refuses anything that is not a draft, then renames `.draft` away in the directory it found the ticket in (`m.Dir`) via `freeze`/`unfreeze`, with `restoreDraft` on a refused publish so no `.frozen` is stranded. It writes no bytes, so the header — agent included — stays byte-identical, and `setTaskAgent`'s id guard is deliberately not on this path.
- New `notUndraftable(path, exts)` holds the `.wip`/`.frozen` refusals with the exact wording `approveTask` used before; both forms call it, so the two agree. `approveTask`'s plain-ticket message is untouched ("… use task send …"); the undrafting form's is `<id> is not a draft: it is approved already, plain in <dir>, waiting for task send`.
- `approveUsage` now lists both forms and says what each does (approved vs. approved-and-sent, header untouched vs. agent written, blocked vs. active), plus the non-draft refusal and the exit codes. The file-top draft comment now names the middle state.

**`src/main.go`** — the one-line usage entry became `orc.ai approve <ref> [<who>] undraft a task; with <who>, send it to that agent`. No other top-level change.

## Tests

`src/cmd_task_test.go` — new `TestUndraftTask` (own temp tree and config per subtest, no agents configured on purpose): draft becomes the plain name where it stood with bytes identical, nothing in `active/`, no `.frozen` residue; pattern resolution; unknown reference refused and nothing renamed; already-plain refused with the id and the directory named and the file untouched; `.wip` and `.frozen` refused; and a `.frozen` sitting beside the draft refused with the draft intact.

`src/main_test.go` — new `TestApproveWithoutAgentUndraftsWithoutSending`: exit 0, stdout exactly the new blocked path plus newline, stderr empty, ticket byte-identical to the draft, draft name gone, `active/` empty of it, no frozen residue, header still `agent: human`. Added to `TestApproveCommandRefusalsExitOne` (all one-argument form, all exit 1 with empty stdout): no match, more than one match with ids listed, already-plain with the ticket unwritten, and a `.wip` refused naming its state. Added to `TestApproveCommandUsageErrorsExitTwo`: "more than one agent" (three positional words) is exit 2 and neither sends nor undrafts.

Two existing expectations had to move, both because the task changes the rule they encode:

- `TestApproveCommandUsageErrorsExitTwo/the agent is missing` asserted that one argument is a usage error. That is now the new valid form, so the subtest was replaced by "more than one agent"; the zero-argument case still asserts exit 2. The reason string is now `needs a task, and optionally the agent to send it to`.
- The "usage printed once" check counted `orc.ai approve [-config file]`, which the usage now contains twice (two forms). It counts the whole `approveUsage` block instead, in `assertUsage`, the unknown-flag subtest and the help test; the help test additionally asserts both forms are present. Same guarantee, still one printing.

Verified the new tests bite, by mutating a scratch copy: adding a `setTaskAgent` write to `undraftTask` fails the byte-identical assertions in both the unit and command tests; reverting the argument check to `!= 2`, and dropping the state refusal, each fail the new one-argument tests.

## Gates and manual check

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (empty), `go test ./...` all pass; `go test -race ./` passes. Also drove the built binary in a temp mailbox: one-arg approve printed the blocked path and created no `active/` directory at all; a second approve and an unknown-agent approve on that ticket were both refused with exit 1; `task send` then sent the approved ticket with the agent named at send time; `-h` prints the two-form usage once and exits 0.

## Notes for the next agent

- The id guard is not applied to the one-argument form. Filling or checking the frontmatter id is a *write*, and "header untouched, byte-identical" is the acceptance criterion here; a ticket whose name and id disagree is still caught the moment it is sent. Worth knowing if a later task wants the check on every path.
- The `restoreDraft` in `undraftTask` is nearly unreachable: the resolver prefers the plain name over the draft for the same id, so `unfreeze` can only collide through a race. It stays because a killed command between the two renames would otherwise leave a `.frozen` in `blocked/`, and because it mirrors `approveTask`. The reachable freeze failure — a `.frozen` already beside the draft — is covered by a test.
- No un-approve was added, per the task's out-of-scope note. Nothing else in the repo (docs, templates, MCP tools) mentions `approve`, so no other text needed updating.

---

# orc.ai (cancel) - 2633adfff74c

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: review
Run: 2633adfff74c
Log: /home/cfrench/src/orc.ai/logs/approve-a-draft-without-sending-it-bdd98d9d/review-2633adfff74c.log

---

# orc.ai (cancel) - c9b424d59b56

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: review
Run: c9b424d59b56
Log: /home/cfrench/src/orc.ai/logs/approve-a-draft-without-sending-it-bdd98d9d/review-c9b424d59b56.log

---

# review - 55696e94b52c

## Verdict

**I would take this as it stands.** Every acceptance criterion is met, all four project gates pass, and the behaviour holds up when driven end to end as well as under the tests. What I have is five minor notes, all in test strength or wording, none of which blocks a merge. Nothing in the diff touches a file or a behaviour the ticket did not ask for.

## What I ran

`/work` is a read-only ext4 mount (`touch .wtest` → Read-only file system), so nothing here could rewrite the tree, and nothing did: an md5 manifest of all 65 tracked-and-untracked files taken before and after is identical, and `git status --porcelain` still names exactly the four modified files with no untracked residue. I ran no formatter, no `-w`, no `go mod` command.

From `src/`: `go build ./...` ok, `go vet ./...` clean, `gofmt -l .` empty, `go test ./...` ok (`github.com/CalebFrench` 70.9s, docker and task subpackages ok), `go test -race -count=1 ./` ok (72.6s). Module cache and build cache resolve under `/tmp`, so the dependency downloads the first build triggered went nowhere near the tree. No linter beyond vet is installed (no staticcheck, no golangci-lint, no config for either).

Beyond the gates I did two things. First, I built the binary to `/tmp` and drove it against a temp mailbox (results under the criteria below). Second, I copied the tree to `/tmp/scratch` and mutation-tested the new code: eleven mutations, each applied to a fresh copy with the approve tests run against it. Nine were caught:

| mutation | caught by |
|---|---|
| argument check back to `!= 2` | `TestApproveWithoutAgentUndraftsWithoutSending`, four refusals subtests |
| one-arg form writes the agent (`setTaskAgent`) | `TestUndraftTask`, `TestApproveWithoutAgentUndraftsWithoutSending` |
| `undraftTask` drops `notUndraftable` | only `TestApproveCommandRefusalsExitOne/a ticket that is running, with no agent` |
| `undraftTask` drops the already-plain refusal | both the unit and the command already-plain subtests |
| `undraftTask` freezes into `active/` instead of staying put | four subtests |
| command prints something besides the path | the stdout-equality assertions |
| send form skips the configured-agent check | `TestApproveTask/an unknown agent…`, its command-level twin |
| usage loses the second form | `TestApproveCommandHelpExitsZero` |
| returns the old path and rewrites the ticket | five subtests |

Two survived, and both are covered under the notes below: widening `undraftTask`'s resolve list to include `active/`, and deleting its `restoreDraft` branch.

## The acceptance criteria, one at a time

**Two-argument form unchanged.** Met. `approveTask` still resolves in `blocked`, still refuses `.wip`/`.frozen` before anything else, still refuses a plain ticket with the same sentence, still checks `cfg.Agents` before the rename, still runs `setTaskAgent` on the draft, then freeze/unfreeze into `active`. The only edit inside it is that the inline `switch` moved into `notUndraftable`, and the two messages are byte-for-byte the strings it used before ("`%s is running; stop it first`", "`%s is being edited; try again`"). Verified live: `approve <id> coder` printed the active path, exit 0, header rewritten to `agent: coder`, draft gone, no `.frozen` anywhere.

**One-argument form undrafts in place, header untouched, nothing starts.** Met, and this is the criterion I checked hardest because "byte-identical" is easy to claim and easy to miss. `undraftTask` (src/cmd_task.go:259) resolves in `cfg.Mailbox.Blocked`, refuses non-drafts, then does the single `freeze`/`unfreeze` pair inside `m.Dir`; it never opens the file for writing. Live check with a hand-authored draft carrying `agent: review`, `priority: 2`: exit 0, stdout exactly `/tmp/e2e/tickets/blocked/hand-authored-1a2b3c4d.md`, and the file came back with `agent: review` and `priority: 2` intact. Nothing created `tickets/active/` at all - the directory did not exist after the approve, which is stronger than the tests assert and matches "nothing starts". Nothing else in the package scans `blocked/`: `serveMailbox` is handed `cfg.Mailbox.Active` and only that, and mailbox.go:272 says so out loud.

**Both forms print the path and nothing else.** Met. Both branches assign to `to` and fall to the one `fmt.Println(to)`; the refusals go to stderr. My `prints-extra-line` mutation died on the `stdout == path + "\n"` equality assertions.

**Unconfigured agent refused before anything is renamed, in the two-argument form.** Met, unchanged code, and covered by both `TestApproveTask/an unknown agent is refused before anything is renamed` and the command-level twin. The one-argument form has no agent to check, and `TestUndraftTask` deliberately loads a config with no agents at all to prove that, which is the right way to pin it.

**A non-draft refused in both forms, naming its state.** Met. `.wip` and `.frozen` share wording through `notUndraftable`; the plain case differs per form, and correctly so - the sending form points at `task send`, the undrafting one says which directory the ticket is sitting in. Live: `approve <approved-id>` → "`fix-backup-ca9f2225 is not a draft: it is approved already, plain in /tmp/e2e/tickets/blocked, waiting for task send`", exit 1. One wording quibble under note 4.

**Unknown or ambiguous reference refused with the ids listed.** Met via the shared `resolveOne`, so the wording, the `Suggest` hint and the per-line id list are identical to every other command. `TestUndraftTask` and two new command subtests cover zero-match and multi-match for the one-argument form.

**Usage says both forms and what each does.** Met. `approveUsage` lists both, separates "approved and sent" from "approved only", says where each lands and whether the header is written, and the exit-code block now names "is not a draft". The main.go line went from one form to `orc.ai approve <ref> [<who>]`. Incidentally that fixes an alignment bug: the old `approve` entry put its description one column off the rest of the list, the new one lands on the same column as `task send`.

**Tests cover the five named cases.** Met, with the strength caveats in notes 1 and 2. Two-arg sending is covered by the pre-existing `TestApproveCommandExitsZeroAndPrintsThePath` and `TestApproveTask`; the other four by `TestUndraftTask` (src/cmd_task_test.go:514) plus the five new subtests in `main_test.go` (:348, :365, :390, :423, :467).

## About the two existing expectations that moved

Both moves are legitimate and each replaced assertion is still asserted somewhere, which is what I went looking for:

- `TestApproveCommandUsageErrorsExitTwo/the agent is missing` asserted that one argument is a usage error - the exact thing this ticket makes valid, so it had to go. It was replaced by "more than one agent", which asserts exit 2, empty stdout, and that neither the send nor the undraft happened. The zero-argument case is untouched and still asserts exit 2 plus the reason line (now matched on the prefix "needs a task", which is a substring of the new sentence, so it still pins the message's opening).
- The "usage printed once" count switched from `"orc.ai approve [-config file]"` to the whole `approveUsage` block. That guarantee is unchanged and the block match is the only one that works now that two lines start that way; it appears in `assertUsage`, in the unknown-flag subtest and in the help test, and the help test additionally asserts both forms are present. The help test's second-form probe is `"<ref>\n"` (main_test.go:541), which is a loose way to say "there is a line ending in `<ref>`"; asserting the two-line usage prefix as one string would say it more directly. Taste, not a defect.

## Notes, in the order I would fix them

1. **src/cmd_task_test.go:643 - `a running or half-edited ticket is refused` does not check what it looks like it checks.** It asserts only that the error is non-nil and contains the id. The fallback refusal that `undraftTask` would give without the state check - "`%s is not a draft: it is approved already…`" - also contains the id, because `task.Stem` strips `.wip`/`.frozen` back to the id. So this subtest passes with the state refusal deleted; the only thing in the suite that notices is the command-level `.wip` subtest, and no test at all notices for `.frozen`. Right looks like: assert the state words per suffix - `is running` for `task.WIPSuffix`, `is being edited` for `task.FrozenSuffix` - the way `TestApproveCommandRefusalsExitOne/a ticket that is running, with no agent` already does. Same fix closes the missing command-level `.frozen` case at main_test.go:423. Low severity: the behaviour is correct and is caught, only the unit test is softer than it reads.

2. **Neither form of approve is pinned to `blocked/`.** Adding `cfg.Mailbox.Active` to `undraftTask`'s `resolveOne` list survives the whole suite. I ran the same mutation against `approveTask` and it survived too, so this is a pre-existing gap that the new code inherits rather than one it introduces - noted so the next agent does not spend time deciding whether to fix it here. It is not worth a test of its own; both forms resolve one directory, and the refusal for anything else is "no task matches … in `<blocked>`", which is the same answer `approve` has always given.

3. **`undraftTask`'s `restoreDraft` branch (src/cmd_task.go:284) is unreachable and uncovered.** The coder flagged this and I confirmed it: `formRank` (src/task/naming.go:292) ranks the plain name above the draft, so a reference that had both in `blocked/` resolves to the plain one and is refused before the freeze; a collision at `unfreeze` therefore needs a race. The genuinely reachable failure - a `.frozen` already beside the draft - is covered by `a frozen name in the way is refused with the draft intact`, which is the right substitution. I would keep the branch exactly as it is (it mirrors `approveTask` and a killed command between the two renames would otherwise strand a `.frozen` in `blocked/`), and not chase a test for it; it is simply lines the suite cannot reach.

4. **Wording nit on the one-argument refusal.** "`X` is not a draft: it is approved already, plain in `<dir>`, waiting for task send" asserts history that is not always true. A plain file in `blocked/` also means the watcher bounced it back - an unresolvable or unconfigured agent, a dependency cycle (mailbox.go:270-290) - or that `task cancel` returned it (agent.go:66, agent.go:84). In those cases "approved already" reads wrong, while "plain in `<dir>`" and "waiting for task send" are both right. If you want the criterion - name the state - without the claim, something like "`X` is not a draft: it is plain in `<dir>`, waiting for task send" keeps the useful half and drops the guess. Purely wording; no test depends on "approved".

5. **Two style observations, neither worth changing in this diff.** (a) `notUndraftable` (src/cmd_task.go:299) is now the second state-refusal helper in package main, sitting next to `stateRefusal` (src/cmd_resolve.go:55), which refuses draft plus the same two states and is dead code - I checked it against `HEAD`, it is unused there too, so this diff did not orphan it. The two also disagree on wording ("stop it first" versus "stop the run first"), and `notUndraftable` reads as a predicate while returning an error where the convention for that shape here is a noun (`stateRefusal`). Folding them is a fine job for whoever touches state refusals next; doing it here would have changed `approveTask`'s existing messages, which is a worse trade. (b) `approveTask` calls `notUndraftable(m.Path, ext)` one line before `from := m.Path`, while `undraftTask` calls it on `from` - cosmetic inconsistency between the two otherwise-symmetric functions. The extraction of `notUndraftable` itself is a refactor the ticket did not ask for, but it is the kind it implies - the criterion says the two forms must agree - and it is behaviour-preserving, so I count it as in scope.

## Scope and housekeeping

Only the four files the submission names are modified, and all four are in scope: `cmd_task.go` for the command and the two functions, `main.go` for the one-line usage entry, and the two test files. I grepped the rest of the repo for `approve` - the hits are pi's own `--approve` CLI flag (agent.go:642 and its tests) and a comment in cmd_complete.go - so there was no doc, template or MCP tool text left stale by the change, and `tools.go` exposes no approve tool. The new tests add no `t.Parallel` (the package uses none) and no git state, so the ambient-git rule in AGENTS.md is not implicated.

---

# commit - afca5842c7df

## Result

Committed the task's work as one commit and rebased it onto `main`. The rebase was clean — no conflicts, nothing dropped — and the project's four gates pass both before and after. The branch is one commit on top of main's tip with a clean working tree.

```
ae1990c Approve a draft without sending it   <- HEAD (approve-a-draft-without-sending-it-bdd98d9d)
b2fe643 Decide with qwen3.5-2b, on 4500 tokens of the submission   <- main
cbd388c Decide on the verdict alone, cut to a thousand tokens
```

`git merge-base --is-ancestor main HEAD` succeeds, and `git rev-list --left-right --count main...HEAD` is `0 1`: nothing behind, exactly one commit ahead. `git status --porcelain --untracked-files=all` is empty. No rebase in progress.

## What was staged

`git status --porcelain` at the start named exactly four modified files and no untracked residue — the four the coder's submission and the review both name. All four are this task's work, so all four went into the commit and nothing else was touched:

- `src/cmd_task.go` — `runApprove` accepting one or two arguments, new `undraftTask`, new `notUndraftable`, the rewritten argument-check comment and `approveUsage`
- `src/main.go` — the one-line usage entry
- `src/cmd_task_test.go` — `TestUndraftTask`
- `src/main_test.go` — `TestApproveWithoutAgentUndraftsWithoutSending` and the new subtests

`git diff --stat main HEAD` is the same four files and 497 insertions / 40 deletions, so the rebased commit carries exactly the work and no stray build output, scratch file or formatter leftover. No `gofmt -w`, no `go mod tidy`, no `go get` were run; `go build` resolved the module downloads into the cache under `/tmp` and left `go.mod`/`go.sum` untouched (verified with `git status` immediately after).

The commit message is prose in the repo's style: the subject `Approve a draft without sending it`, then why the one-argument half was wanted, what each form does, and the non-draft refusal.

## The gates, before and after

Run from `src/`, with `HOME=/tmp` (so `GOCACHE` is under `/tmp`) and no `TMPDIR` override (`/tmp`), on the commit as it stood and again after the rebase:

| gate | before rebase | after rebase |
|---|---|---|
| `go build ./...` | ok | ok |
| `go vet ./...` | clean | clean |
| `gofmt -l .` | empty | empty |
| `go test ./...` | ok — `github.com/CalebFrench` 70.7s, `docker` 0.002s, `task` 0.010s | ok — `github.com/CalebFrench` 70.7s (not cached, it really re-ran), `docker` cached, `task` cached |

**Passed before, passed after: done.** Nothing here was broken when the run started and nothing the rebase brought in broke it. I also ran `go test -race -count=1 ./` on the rebased tree, which the coder had run: `ok github.com/CalebFrench 72.5s`.

## The rebase

Before the commit, `git rev-list --left-right --count main...HEAD` was `6 0` — the branch tip was an ancestor of `main`, carrying its work only in the uncommitted tree. So this replayed a single commit over six that landed on `main` while the review runs were being cancelled and re-run:

```
8679c37 Ask the router for its model catalog with the configured key
23732fa Run every agent on Flash-Next and decide with Laya
56f8c5f Cut the ticket half of a decision to 3000 tokens
5c19597 Ask a decision under letters, and let a budget half be zero
cbd388c Decide on the verdict alone, cut to a thousand tokens
b2fe643 Decide with qwen3.5-2b, on 4500 tokens of the submission
```

Those six touch `config.yaml`, `src/config.go`, `src/modelsconfig.go`, `src/modelsconfig.go`'s tests, `src/workflow.go` and its tests — the decision-model and router-config work. None of them touch `cmd_task.go`, `main.go`, or either test file this task edits, so there was no textual overlap at all and no file needed a resolution. `git rebase main` reported `Successfully rebased` on the first try; nothing was added mid-rebase, nothing was dropped, and no conflict ever surfaced, so there is no decision of mine in the result — both sides survived untouched.

The overlap that could have mattered was behavioural rather than textual, and it is not there: main's changes are to how agents and decisions are configured and to `workflow.go`, and neither form of `approve` reads any of that. `approveTask` and `undraftTask` resolve through `resolveOne` over `cfg.Mailbox.Blocked` and check `cfg.Agents`; `Mailbox` and `Agents` are fields main's diff does not reshape. That the root package's tests re-ran rather than served from cache after the rebase is the confirmation I wanted — main's `config.go`/`workflow.go` changes and this task's `cmd_task.go` changes were compiled and exercised together, and passed.

## For the next agent

Nothing to decide and nothing left half-done; this is ready for `orc.ai complete`.

The review's five notes are all still open, because none of them is a merge blocker and fixing any of them is a change to the work rather than a change to where it sits. They are the coder's next conversation, not this run's:

1. `src/cmd_task_test.go:643` (`a running or half-edited ticket is refused`) is softer than it reads — it asserts only that the error mentions the id, and the id survives `task.Stem` on the fallback refusal, so the subtest passes with the state check deleted. Assert the state words per suffix (`is running` / `is being edited`), which also closes the missing command-level `.frozen` case at `src/main_test.go:423`.
2. Neither form of `approve` is pinned to `blocked/` — adding `active/` to the resolve list survives the suite. Pre-existing in `approveTask`, inherited rather than introduced; the review's judgement was that it is not worth a test.
3. `undraftTask`'s `restoreDraft` branch (`src/cmd_task.go:284`) is unreachable and uncovered (the resolver ranks the plain name above the draft, so a collision needs a race). Keep it; do not chase a test for it.
4. Wording: `"... it is approved already, plain in <dir> ..."` asserts history that is not always true — a plain file in `blocked/` also means the watcher bounced it or `task cancel` returned it. Dropping "approved already" keeps the useful half. No test depends on the word.
5. `notUndraftable` sits next to the now-dead `stateRefusal` in `src/cmd_resolve.go:55` (dead at `HEAD` too — this diff did not orphan it), and the two disagree on wording. Folding them belongs to whoever touches state refusals next, not to this diff.
