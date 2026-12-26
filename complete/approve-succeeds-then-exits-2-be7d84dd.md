---
id: approve-succeeds-then-exits-2-be7d84dd
agent: commit
priority: 2
history:
  - {run: f5435286d57b, agent: coder, start: "2026-11-14T16:26:02.343387972Z", end: "2026-11-14T17:21:26.596692415Z",
    exit: 143, cancelled: true}
  - {run: be93b7375cef, agent: coder, start: "2026-11-15T15:31:47.739666935Z", end: "2026-11-15T15:46:46.419584227Z",
    exit: 0}
  - {run: b83e323b1591, agent: review, start: "2026-11-15T16:02:26.963478311Z", end: "2026-11-15T16:08:10.193694308Z",
    exit: 0}
  - {run: 68cccee0af50, agent: commit, start: "2026-11-15T16:18:40.35278231Z", end: "2026-11-15T16:23:10.893819622Z",
    exit: 0}
---
# approve succeeds then exits 2

## Description

`orc.ai approve <ref> <agent>` does its work and then reports that the command line was wrong:

```
$ orc.ai approve status-shows-the-mailbox-at-a-glance-18281fba coder
/home/cfrench/src/orc.ai/tickets/active/status-shows-the-mailbox-at-a-glance-18281fba.md
exit=2
orc.ai: unexpected argument "approve"
```

The ticket is undrafted and sent - that first line is the path it moved to - and the exit status
says failure. The cause is one missing word: in `main.go` the `case "approve"` runs `runApprove(rest)`
and does not return, so the switch falls through to the flag parsing below with `approve` still in
`argv`, which refuses the leftover argument and exits 2. `task`, `watch` and `complete` each return
from their case; `approve` is the one that does not.

Anything that checks the exit status of a send - a script, an agent, a Makefile - is told the
approve failed when it worked, and anything that retries on failure sends the same ticket twice.

## Acceptance criteria

- `orc.ai approve <ref> <agent>` exits 0 when it approves and sends, and prints only the path it
  moved the ticket to.
- A refusal still exits 1: a draft that cannot be read, an unknown agent, a reference that matches
  nothing or more than one task. Only the success path is wrong today.
- A usage error still exits 2: too few arguments, an unknown flag, a path to a config that does not
  exist.
- A test runs the command end to end the way a shell does - `main`'s dispatch, not `runApprove` alone
  - and asserts the exit status as well as the file's move, so a missing `return` fails it. The
  existing tests call `approveTask` directly and cannot see this bug.
- No other subcommand changes: `task`, `watch` and `complete` already return, and their tests keep
  passing.

## Plan

`src/main.go`'s dispatch gains the `return` under `runApprove(rest)` that its three neighbours have.
The end-to-end test needs a way to run the command without exiting the test process, so `main`'s
subcommand dispatch moves into a function that returns an exit code - `run(args []string) int` - with
`main` calling `os.Exit(run(os.Args[1:]))`. That is the smallest change that makes the dispatch
testable, and it is how `task`, `watch` and `complete` will be tested from now on.

## Notes

Not in the `complete` ticket's diff on purpose: that review found it while checking something else,
and a fix there would have been an unrelated change inside a reviewed merge.

---

# orc.ai - 6584f162ae75

The host running the server went down while this run was in flight. The container exited 255 and
nothing it did reached the user. Its log:
/home/cfrench/src/orc.ai/logs/approve-succeeds-then-exits-2-be7d84dd/coder-6584f162ae75.log


---

# orc.ai (cancel) - f5435286d57b

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: f5435286d57b
Log: /home/cfrench/src/orc.ai/logs/approve-succeeds-then-exits-2-be7d84dd/coder-f5435286d57b.log

---

# coder - be93b7375cef

## Done: `approve` now exits 0 when it approves and sends, plus dispatch-level tests

Tree left uncommitted as asked. Three changes, all in `src/`:

| file | state |
|---|---|
| `src/main.go` | modified — dispatch moved into `run(args []string) int`; `main` is `os.Exit(run(os.Args[1:]))`; `case "approve": return runApprove(rest)` |
| `src/cmd_task.go` | modified — `runApprove` returns an exit code instead of exiting; usage text gained the exit-code block |
| `src/main_test.go` | new (412 lines) — end-to-end command tests through `run`, asserting exit status and the file's move |

## What was already here when this run started

The cancelled run (`f5435286d57b`) had left uncommitted work in this worktree: the `run(args []string) int` refactor, the `return` under `runApprove`, and `runApprove` converted from `os.Exit` to a returned code. I read it against the ticket, kept it (it matches the plan), fixed one regression inside it (below), and wrote the tests it never reached. `git diff` against `cfd7a8d` is the whole change; nothing outside those three files moved.

## The fix

`main.go`'s switch: `case "approve": return runApprove(rest)`, the same shape `task`, `watch` and `complete` already had. `main` is now one line that turns `run`'s return into an exit.

`runApprove` returns the code rather than exiting, because a `flag` set with `ExitOnError` calls `os.Exit` itself and would take the test process down — that change is required for the dispatch to be testable at all, and it is what makes the codes explicit:

- **0** — undrafted and sent; stdout is only the path it moved to.
- **1** — refused: unreadable draft, unconfigured agent, ref matching nothing or more than one, ticket not a draft / wip / frozen.
- **2** — command line wrong: not exactly two arguments, unknown flag, `-config` naming a file that cannot be read or parsed.

**Regression I corrected in the inherited diff.** Switching to `ContinueOnError` changed two things the old `ExitOnError` gave for free, and the inherited version printed the usage a second time and turned `-h` into a failure:

- An unknown flag made the flag package print "flag provided but not defined" + usage, and then `runApprove` called `fs.Usage()` again — the usage text twice on stderr for one mistake.
- `-h`/`-help` used to exit 0 (`ExitOnError` special-cases `ErrHelp`). Under `ContinueOnError` it is just another error, so help became exit 2.

Now: `if err := fs.Parse(args); err != nil { if errors.Is(err, flag.ErrHelp) { return 0 }; return 2 }` — no second usage print (the flag package already printed it), help answered and zero. This is the one thing in the diff the ticket did not spell out; it is here because the `ContinueOnError` change the ticket's plan requires would otherwise be a behavior regression, and it is guarded by tests.

Also worth the reviewer's eye: `-config` pointing at a file that does not exist went from `log.Fatal` (exit 1) to exit 2, because the acceptance criteria list "a path to a config that does not exist" under usage errors. That is an intentional exit-code change on a path other than the success one.

## Tests: `src/main_test.go`

Every case goes through `run(args...)` — `main`'s dispatch — never `runApprove` or `approveTask` directly. A `runCommand` helper swaps `os.Stdout`/`os.Stderr` for files (they are `*os.File`; a pipe would fill and block), runs the line, and hands back the exit code with both streams. `TestMain` in `config_test.go` already keeps the machine's config out, so each test `t.Chdir`s its own temp dir, writes a two-agent config (`coder`, `review`, each with the provider/model `validateAgents` insists on) and drafts with `writeTaskDraft`.

- `TestApproveCommandExitsZeroAndPrintsThePath` — exit 0, stdout exactly `<active>/<id>.md\n`, stderr empty, the plain ticket in active, the draft gone, header agent `coder`, id unchanged.
- `TestApproveCommandRefusalsExitOne` — unconfigured agent (stderr names it and lists `coder, review`), ref matching nothing, ref matching two (both ids listed), a draft with mode 000 that cannot be read, and a ticket already plain (says "not a draft", points at `task send`). Each asserts stdout empty and `assertStillDraft`: still a draft where it was, agent still `human`, nothing in active, no `.frozen` left behind.
- `TestApproveCommandUsageErrorsExitTwo` — no arguments, missing agent, unknown flag, and `-config no-such-config.yaml`; each exit 2 with the reason named, no path on stdout, and nothing sent.
- `TestApproveCommandHelpExitsZero` — `-h` prints the usage once and exits 0.

**Mutation-checked**, on copies of the tree, that the tests bite:

- Drop the `return` (`runApprove(rest)` in the case, the bug as filed) → 6 failures: the success test reports `exit code = 2, want 0` with `unexpected argument "approve"` on stderr after the move, and all five refusal subtests report 2 instead of 1.
- Restore the inherited `fs.Usage(); return 2` parse handler → `TestApproveCommandHelpExitsZero` fails (exit 2) and the unknown-flag subtest fails "the usage should be printed once, found 2".

**Real CLI, not only in-process** (`go build`, then a scratch mailbox with a draft):

```
$ orcai approve -config config.yaml status-demo-18281fba coder
/tmp/demo/tickets/active/status-demo-18281fba.md
exit=0
$ ls tickets/blocked      # empty
$ ls tickets/active
status-demo-18281fba.md
```

## Gates, from `src/`

`go build ./...` ok · `go vet ./...` clean · `gofmt -l .` prints nothing · `go test -count=1 ./...` all three packages ok (~60s) · `go test -race -count=1 ./...` ok. The existing `TestApproveTask` (direct `approveTask` calls) and the task/watch/complete suites pass untouched.

## For the next agent

- `task`, `watch` and `complete` still `os.Exit` inside their own command functions, and `main`'s *top-level* flag set (the serve path) is still `flag.ExitOnError`. So `run` returns real codes for approve and for an unknown subcommand, but a test that drives `run([]string{"task", ...})` down an error path would still kill the test binary. That is the deliberate boundary the ticket drew ("no other subcommand changes"); widening it is a separate ticket.
- No doc changes outside `approveUsage`, which gained the 0/1/2 block. Nothing elsewhere in the repo documents approve's exit codes, so there was nothing else to correct.
- Not touched: the pre-existing quirk that flags before the subcommand (`orc.ai -config x approve ...`) never reach the subcommand, since `run` only strips a leading non-flag word. Out of scope here.

---

# review - b83e323b1591

**Looks good.** All acceptance criteria are met, the code builds cleanly, all tests pass (including race detection), and only the three files the ticket asked for were touched.

## Acceptance Criteria Verification

1. **`orc.ai approve <ref> <agent>` exits 0 on success, prints only the path.** ✅
   - `main.go` line 58: `case "approve": return runApprove(rest)` — the `return` prevents fallthrough to the flag parsing that was the original bug.
   - `runApprove` returns 0 on success and prints the path via `fmt.Println(to)`.

2. **Refusals still exit 1.** ✅
   - `runApprove` returns 1 when `approveTask` returns an error (covers: unreadable draft, unconfigured agent, ref matching nothing or more than one, ticket not a draft).
   - `TestApproveCommandRefusalsExitOne` covers all five refusal sub-paths.

3. **Usage errors still exit 2.** ✅
   - `runApprove` returns 2 for wrong arg count, flag parse errors (except `ErrHelp`), and config load errors.
   - `TestApproveCommandUsageErrorsExitTwo` covers no args, missing agent, unknown flag, and nonexistent config.

4. **End-to-end test through `run`, asserting exit status and file move.** ✅
   - `main_test.go`'s `runCommand` helper calls `run(args...)` (the dispatch), captures exit code, stdout, and stderr via file redirection.
   - Tests assert exit codes, stdout content, stderr content, and file state (draft gone, ticket in active, header agent set).
   - The mutation checks the coder performed (dropping the `return` causes 6 failures) confirm the tests actually catch the bug.

5. **No other subcommand changes.** ✅
   - `task`, `complete`, and `watch` still call their functions and `return 0` — unchanged behavior.
   - Their existing tests pass untouched.

## Correctness

- `go build ./...` — passes
- `go vet ./...` — clean
- `gofmt -l .` — prints nothing
- `go test -count=1 ./...` — all three packages pass
- `go test -race -count=1 ./...` — all pass

Only three files touched: `src/main.go` (dispatch refactored), `src/cmd_task.go` (`runApprove` returns int), `src/main_test.go` (new, 412 lines).

## Code Style

- The `run(args []string) int` refactor is minimal and well-documented. The comment explaining its purpose is clear.
- The `ContinueOnError` + `ErrHelp` handling is correct and well-explained in the code comment. The coder correctly identified that `ExitOnError` would have been a regression (double-usage-print on unknown flags, `-h` becoming exit 2).
- The exit-code change for `-config` pointing at a nonexistent file (from `log.Fatal` → exit 1 to explicit `return 2`) is intentional and matches the acceptance criteria.
- The doc comment on `runApprove` is preserved and augmented with the return-code explanation.
- The `approveUsage` constant gained the exit-code block, consistent with how `taskUsage` documents exit codes for `cancel`.

## Notes for the Next Agent

The coder's notes are accurate: `task`, `watch`, and `complete` still call `os.Exit` internally, so driving `run` down an error path for those subcommands would still kill the test binary. That boundary is deliberate per the ticket. Widening the `run`-return pattern to those commands is a separate ticket.

---

# commit - 68cccee0af50

Committed the task's work and rebased it onto main. Done.

## What was committed

The tree contained exactly the three files the coder reported and nothing else (`git status --porcelain` showed only those; no build output, scratch, or editor leftovers to exclude):

- `src/main.go` — dispatch moved into `run(args []string) int`, `main` is `os.Exit(run(os.Args[1:]))`, and `case "approve": return runApprove(rest)` (the missing `return` that was the bug).
- `src/cmd_task.go` — `runApprove` returns an exit code instead of `os.Exit`-ing; usage text gained the 0/1/2 block.
- `src/main_test.go` — new, 412 lines, end-to-end tests through `run` asserting exit status and the file's move.

Commit: `approve: return from its dispatch case so it exits 0, and test the dispatch end to end`. One commit, nothing else on the branch.

## Checks

Ran the project's four gates from `src/` both before and after the rebase: `go build ./...`, `go vet ./...`, `gofmt -l .` (prints nothing), `go test -count=1 ./...` (all three packages ok, ~62s).

- **Before rebase: passed.**
- **After rebase: passed.**

That is the first outcome in the pairing: done. Nothing to diagnose.

## Rebase

`git rebase main` replayed the single commit with **no conflicts** — main had moved one commit ahead (`8ff3061` "The decision endpoint gets a key, and the agents get a chain" sits on top of the branch's old base `cfd7a8d`), and it touched nothing the approve change touches. No resolutions, no dropped content.

## Final position

```
b3b29bd approve: return from its dispatch case so it exits 0, and test the dispatch end to end
8ff3061 The decision endpoint gets a key, and the agents get a chain
1755a1a Merge branch 'workflows-choose-the-next-stage-575d11c3'
```

`git merge-base --is-ancestor main HEAD` succeeds: one commit on top of main's tip. Working tree clean, no rebase in progress. Not pushed (not asked to).

## For the next agent

Nothing outstanding from this run. The coder's noted boundary still holds as reviewed: `task`, `watch`, and `complete` still `os.Exit` internally, so only `approve` and the unknown-subcommand path return real codes from `run`; widening that is a separate ticket per the review.
