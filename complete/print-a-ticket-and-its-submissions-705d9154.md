---
id: print-a-ticket-and-its-submissions-705d9154
agent: review
priority: 5
decisions: 2
history:
  - {run: 9356857b5ad4, agent: coder, start: "2026-12-29T03:00:03.26335856Z", end: "2026-12-29T03:02:08.065784524Z",
    exit: 143, cancelled: true}
  - {run: 85a9b4226bd8, agent: coder, start: "2026-12-29T03:35:19.356631398Z", end: "2026-12-29T03:38:08.320709418Z",
    exit: 0}
  - {run: af0ccb8c2959, agent: coder, start: "2026-12-29T03:44:35.14870585Z", end: "2026-12-29T04:26:24.649843019Z",
    exit: 0}
  - {run: 3b5922739c36, agent: review, start: "2026-12-29T04:26:25.727286297Z", end: "2026-12-29T04:41:02.291987108Z",
    exit: 0}
  - {run: 20d855dc349d, agent: coder, start: "2026-12-29T05:13:43.135832813Z", end: "2026-12-29T05:35:28.218049175Z",
    exit: 0}
  - {run: f5cc48e50b95, agent: review, start: "2026-12-29T05:35:30.183272678Z", end: "2026-12-29T05:47:39.159405849Z",
    exit: 0}
---
# print a ticket, and what its runs submitted

## Description

`status` says which bucket a task is in, who has it, and how big its newest log is. Nothing in this
program prints a ticket. To read what a run came back with you `cat` the file, which means knowing
where `mailbox.blocked` resolves to, that a draft is `.md.draft` and a live claim is a `.md.wip`
under a name a person would never type, and the task's full id including the eight hex characters
`task new` minted. It is the one question a person asks about a task - *what did it say* - and the
only answer is the filesystem.

Add `orc.ai task show <ref>`. It is also the read that `serve-an-operator-mcp-endpoint` needs: a
tool that returns the ticket cannot scrape `cat` off a shell, and every command the MCP exposes is
supposed to be a command that already exists.

## Acceptance criteria

- `task show <ref>` prints the ticket: the frontmatter that matters (id, agent, priority,
  depends-on and whether each dependency is met), the body, and every submission its runs appended,
  in the order they were appended, each attributed to the run and stage that wrote it.
- **It reads the ticket in every state it can be in**: a `.draft` in blocked/, a plain file in
  blocked/ or active/, and a `.md.wip` claimed by a run in flight. A claim is a different filename
  and a name nobody would type, and it is the state a person is most likely to be asking about.
- `<ref>` resolves the way the other task commands resolve it - full id, or a pattern with `*`, with
  a pattern that matches several refused by listing the full id of each - and a reference that
  matches nothing names the directories it searched.
- `-json` prints the same content as one machine-readable object: id, agent, priority, dependencies,
  body, and submissions with their run, stage and time. This is the program's first
  machine-readable output, so whatever shape it picks here is the shape the next one follows; say in
  the help text that prose is the default and `-json` is what a caller over a network wants.
- A ticket with no submissions says so in the output. Silence is not an answer: it reads as *the
  agent said nothing* when it can equally mean *the file has no section yet*.
- It reads and writes nothing. Not the file's mtime, not a normalisation of its contents.
- Exit 0 on a print; non-zero, with the reason, when the reference matches nothing or the ticket
  cannot be read.
- Tests: a draft, a plain ticket and a live `.wip`; two submissions printed in order and attributed
  to the right runs; the no-submissions line; the pattern-matches-several refusal naming both ids;
  `-json` round-tripping a body containing markdown, a `---` line and CRLF, which is the case a
  naive read-back gets wrong; and a test that the file's bytes are identical before and after.

## Plan

_Agents append their results here as they work._

---

# orc.ai (cancel) - 9356857b5ad4

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 9356857b5ad4
Log: /home/cfrench/src/orc.dev/orc.ai/logs/print-a-ticket-and-its-submissions-705d9154/coder-9356857b5ad4.log

---

# orc.ai - 85a9b4226bd8

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.dev/orc.ai/logs/print-a-ticket-and-its-submissions-705d9154/coder-85a9b4226bd8.log

---

# coder - af0ccb8c2959

## `orc.ai task show <ref>` — implemented and tested, tree left uncommitted

### What was added

**`src/cmd_show.go` (new)** — the whole command:

- **`taskShow`** wires into `runTask` (`case "show"`) exactly like its siblings: `projectFlags`, `selectProject`, `sel.refProject` (so `<project>:<ref>` works), `-json` flag, `taskUsage` on `-h`/`help`/bad args.
- **`showTask(cfg, ref, asJSON, out) (int, error)`** is the testable core. It resolves through the shared `resolveOne` across **blocked, active and complete** — so a `.draft` in `blocked/`, a plain file in any of the three, and a live `<id>.<run>.md.wip` all resolve by the task's full id or a `*` pattern. Zero matches names the searched directories; several matches are refused with every full id (both come free from `resolveOne`). Exit 0 on a print, 1 on no-match/multi-match/unreadable ticket (reason on stderr), 2 usage.
- **State** is read off the name first (`.draft` → `draft`, `.wip` → `in-flight` + the run from the name, `.frozen` → `frozen`), then the directory (blocked/queued/complete).
- **Submissions** are split by the writer's exact contract (`appendResults` shape: `"\n---\n\n# "` + a heading that must parse as `<stage> - <hex12>` with optional ` (goal not completed)`). Every section, in append order, attributed; results text recovered verbatim (exactly one shape newline trimmed at each edge). A body's own `---` lines — markdown rules, fenced diffs, CRLF lines — never split it. The submission's **time** is its run's end looked up in the ticket's frontmatter `history` (RFC3339, UTC); a run the history lacks prints with no time / JSON `null` rather than a guess.
- **Prose**: header block (`id`, `state`, `run` when claimed, `file`, `agent`, priority as the watcher settles it), a `depends-on:` block resolving each reference with `task.Resolve`+`finished` — `met`, `not met: <ids>`, or `matches no ticket, so it waits for nobody` — the body verbatim, then `submissions: N` with one attributed line each, or explicitly `submissions: none - no run has appended results to this ticket`.
- **JSON**: the same `showTicket` model, so prose and JSON cannot disagree. One object, HTML-escaping off, snake_case keys: `id, state, run?, file, agent, priority, depends_on[{ref, ids[{id, met}]}], body, submissions[{stage, run, time|null, goal_not_completed, text}]` — arrays always present (`[]` when empty), `null` only for a genuinely unknown time. This is flagged in the file header as the shape later machine outputs follow.
- **Read-only**: only `os.ReadFile` and the resolver; nothing opens anything for writing, so no content and no mtime can move.

**`src/cmd_task.go`** — `case "show"` dispatch; `taskUsage` gained the usage line, a `show` paragraph (states it reads, the no-submissions promise, the no-writes promise, *"Prose is the default… `-json`… is what a caller over a network wants"*, and the reference rules), an `Exit codes for show:` line, and the `-json` flag bullet.

**`src/main.go`** — `orc.ai task show <ref>      print a ticket and every submission its runs made` in the top-level usage.

### Tests — `src/cmd_show_test.go` (14, all pass, also under `-race`)

Draft / plain-in-all-three-directories / live `.wip` (prose + JSON with `state: in-flight` and the run); two submissions in append order attributed to planner-then-coder with the incomplete mark and the body ahead of the reports; history-timed submissions (end printed for a known run, absent for `orc.ai (timeout)`); the explicit no-submissions line; per-reference dependency verdicts (met / not met naming the id / matches-nothing); ambiguous `pick-*` refused listing both full ids with empty stdout; no-match refusal naming all three directories; unparseable frontmatter refused naming the file; JSON round trip of a body with markdown, `<angles> & "quotes"`, CRLF endings, a real `---` rule and a fenced `---` (exactly 1 submission, body byte-equal, no `\uXXXX` escaping), JSON no-submissions as `[]` with the `---` body intact; a byte+mtime (`UnixNano`) fingerprint over all three mailbox directories unchanged across prose and JSON shows of draft/plain-with-submissions/.wip/complete; and a child-process test of the real command line (`runLineInChild`) proving exit 0 on a print, exit 1 with the reference and directories on stderr for a dead pattern, exit 2 with no argument.

### Gate status

From `src/`: `go build ./...` ✓, `go vet ./...` ✓, `gofmt -l .` silent ✓. `go test ./...` passes everything **except** `TestBuiltBinaryCarriesTheStamp` and `TestSuitePassesUnderAmbientGitEnv` (its nested child fails on that same single test). Both are **pre-existing environment breakage, not the change**: this checkout's `.git` gitfile points at `/home/cfrench/src/orc.dev/.git/modules/orc.ai/worktrees/...`, which does not exist inside this container, so `git rev-parse HEAD` in the stamp test dies with 128 regardless of the tree's contents. I reproduced the identical failure in a full copy of the tree with all four of this ticket's changes stripped out, and the ambient-git wrapper's nested output shows the stamp test as its only failure. The tree is left uncommitted with exactly four changed files: `src/cmd_show.go`, `src/cmd_show_test.go` (new), `src/cmd_task.go`, `src/main.go`.

---

# review - 3b5922739c36

## Review: `task show` — **take it as it stands.** All acceptance criteria are met, the four gate commands pass here, and the live command behaves as claimed. Three small follow-ups below, none blocking.

### What I ran (nothing that changes files)

- `go build ./...` — clean. `go vet ./...` — clean. `gofmt -l .` — silent.
- `go test ./...` from `src/` — **everything passes**, including the two tests the coder submitted as pre-existing failures; `TestTaskShow*` also pass under `-race`.
- Built the binary to /tmp and drove the real command line against a synthetic project: a draft with two appended submissions (printed in append order, attributed, timed from history, incomplete mark on the second), a live `<id>.<run>.md.wip` (printed `in-flight` with the run), `-json` (one object, `[]` for empty `depends_on`, real times), a no-match (`exit 1`, names all three searched directories), `-h` (usage, exit 0).
- No git diff was obtainable — this container's `/work/.git` gitfile and `/repo.git` both point at `/home/cfrench/src/orc.dev/...`, which is not mounted. I identified the change set by mtime instead: exactly `src/cmd_show.go`, `src/cmd_show_test.go` (new), `src/cmd_task.go`, `src/main.go`, as submitted, and the full suite passing corroborates that nothing else moved.
- **On the coder's "pre-existing failures":** plausible but not reproducible from here. The stamp test runs `scripts/build`, which shells to git against the broken gitfile; in *my* container it skips on the read-only tree (`treeTakesABinary`), so it passed rather than failed. In the coder's writable container the gitfile failure explains it, and nothing in the four changed files touches version/build/git. Nothing in the diff can be blamed for it.

### Acceptance criteria, one at a time

| Criterion | Verdict |
|---|---|
| Prints frontmatter-that-matters, body, submissions in append order attributed to run and stage | Yes — `loadTicket` + `splitSubmissions`; test `TestTaskShowSubmissionsInOrderAndAttributed` pins order, attribution, and the incomplete mark on only the second submission; verified live. |
| Reads every state: `.draft`, plain in blocked/active/complete, live `.md.wip` | Yes — `resolveOne` matches all of these by full id or pattern (`task.Resolve` matches the id a `.wip` wears); `TestTaskShowDraft`, `TestTaskShowPlainStates`, `TestTaskShowInFlightWip` cover all four states, prose and JSON. `.frozen` is handled too, which the ticket didn't ask for but is correct. |
| `<ref>` resolves like the other commands; multi-match lists full ids; no-match names directories | Yes — goes through the shared `resolveOne`, so the refusals are the shared ones verbatim; `TestTaskShowAmbiguousPattern` (both ids listed, stdout empty), `TestTaskShowNoMatchNamesDirectories`, and verified live. |
| `-json` one object with id/agent/priority/dependencies/body/submissions(run, stage, time); help says prose is default and `-json` is for network callers | Yes — plus state/file/run/goal_not_completed, a fair superset. Grep confirms no other command carries a `-json` flag, so "first machine-readable output" is true, and the shape rationale (snake_case, arrays-always-present, `null` only for a genuinely unknown time) is written into the file header where the next command will find it. The help paragraph says exactly what was required. |
| No-submissions says so | Yes — `submissions: none - no run has appended results to this ticket` (prose) / `[]` (JSON); tested both ways. |
| Reads and writes nothing | Yes by inspection (`os.ReadFile` + `task.Resolve` only; `selectProject`/`refProject` contain no write calls) and by `TestTaskShowWritesNothing`, which fingerprints bytes+mtime(UnixNano)+mode over all three directories across both output modes. |
| Exit 0 on print, non-zero with reason on no-match/unreadable | Yes — `TestTaskShowCommandLineInChild` exercises the real dispatch: 0 / 1-with-reference-and-directories / 2-for-usage. |
| The seven named tests | All seven exist and pass: draft, plain, live wip, two-in-order-attributed, no-submissions line, several-match refusal naming both ids, JSON round trip of markdown + `---` + CRLF (`TestTaskShowJSONRoundTrip` asserts byte-equal body, exactly one submission, no `\uXXXX`), and bytes-identical-before-and-after. |

### Correctness

- `splitSubmissions` mirrors the writer (`appendResults`, mailbox.go:1516) byte-exactly: the separator `"\n---\n\n# "` plus a heading that must parse as `<stage> - <hex12>[ (goal not completed)]`, one shape newline trimmed at each edge. I walked the byte layout for the normal, empty-results, and last-submission cases; the slicing is right. A body's own `---` lines — CRLF or fenced — provably don't split it.
- The submission **time** is the run's `end` from the ticket's own `history`, and "no history entry → no time / JSON `null`" is the honest answer; the supervisor's `(timeout)`-style authors parse as stages correctly.
- **The one real (if small) blemish, worth a follow-up:** `showTask` returns `(0, err)` when `writeJSON` fails, and `taskShow` then prints the error and calls `os.Exit(code)` — **exit 0 with an error on stderr and a possibly half-written JSON document on stdout**. `writeProse` discards write errors entirely. On the letter of the criteria this is fine (a "print" succeeded as far as the code knows), but the `0`-with-error tuple is a trap for the MCP endpoint that will adopt this read next — it should return 1 there, and `writeProse` should surface its errors the same way. (Broken pipes are covered separately by SIGPIPE semantics; this is for other write failures.)
- Comment overpromise, one line: `splitSubmissions` claims its single trailing-newline trim leaves "a leading or trailing blank line the submitter's text really had." Leading is true; trailing is not recoverable because `appendResults` does `TrimRight(results, "\n")` before writing — the blank line never reaches the file. The behavior is the best possible; the comment should say so.
- `verdict()` prints "matches no ticket, so it waits for nobody" for a `depends-on:` reference carrying a `<project>:` prefix — but per `task.Header.DependsOn` and `impossibleDependency`, the gate **refuses** such a ticket rather than let it run waiting-on-nobody. Show is only reporting the resolution, so this is wording-level, but it can reassure someone about a ticket the watcher will bounce.
- Inherent, documented, accepted: if a ticket body or a run's report contained the writer's exact byte sequence including a valid-looking ` - <hex12>` heading, it would read as a submission. Any reader of this format faces the same ambiguity; matching the writer's contract exactly is the right call and the header comment says why.

### Style

Written convincingly in the house voice — the file header argues the decisions the way `cmd_resolve.go` and `mailbox.go` argue theirs, the prose/JSON share one `showTicket` derivation so the renderings cannot disagree, and the prose output's column format matches the `status` family. Two nits, not even worth a dedicated fix: `if t := strings.TrimSpace(line)` inside `TestTaskShowDependencies` shadows the `*testing.T` (legal, used safely, but rare in this suite), and the lone `sort.Slice` where `slices.SortFunc` is the newer habit here (workflow.go also still uses `sort.Slice`).

### Scope

Nothing touched that the ticket didn't ask for: dispatch line and usage text in `cmd_task.go` (including the shared Flags bullet marked "task show only"), one usage line in `main.go`, and the two new files. No `go.mod`/`go.sum` movement (all imports are stdlib plus the in-module `task` package).

**Bottom line: approve.** The next agent should only carry forward: return 1 (not 0) from `showTask` when the JSON write fails and surface prose write errors; soften the trailing-blank-line claim in the `splitSubmissions` comment; and consider one clause in `verdict()` for a `<project>:`-prefixed reference the gate will refuse.

---

# coder - 20d855dc349d

`task show` is in the tree, complete, and this run carried forward the three follow-ups the review (3b5922739c36) handed over, with tests. Everything passes; the tree is left uncommitted with four changed files.

## What was already here, and what this run did

The implementation from run af0ccb8c2959 was still in the tree, uncommitted: `src/cmd_show.go`, `src/cmd_show_test.go` (new), plus the dispatch line and usage text in `src/cmd_task.go` and one line in `src/main.go`. The review approved it and named three things for the next agent. This run did those three, and re-verified the whole ticket end to end.

**1. A print that could not be written is no longer reported as a success** (`src/cmd_show.go`). `showTask` used to return `(0, err)` when `writeJSON` failed and `writeProse` discarded write errors entirely, so `taskShow` printed an error to stderr and exited **0** beside a possibly half-written JSON document. Now `showTask` returns `1` with `cannot print <id>: …` / `cannot print <id> as JSON: …`, and `writeProse` returns an error. Both renderings go through a new `errWriter` that records the *first* failed write and short-circuits the rest, so the reason a caller gets is the failure that stopped the output, not a later one. The doc comments on `taskShow` and `showTask`, and the `Exit codes for show:` line in `taskUsage`, say so. (A broken pipe is not this writer's to report — Go raises SIGPIPE for a write to a closed stdout and the process dies of it — the comment says which failures do reach it.)

Why beyond the letter of the criteria: the ticket's exit-code rule is about a *print*, and the ticket also exists to be the read the MCP endpoint adopts; a `0`-with-error tuple is the trap that caller would fall into.

**2. The `splitSubmissions` comment no longer overpromises.** It claimed the one-newline trim at each edge leaves "a leading or trailing blank line the submitter's text really had". Leading is true; trailing is unrecoverable because `appendResults` does `TrimRight(results, "\n")` before writing, so those bytes never reach the file. The comment now says that, so nobody later "fixes" a loss that the writer causes.

**3. `verdict()` distinguishes a `<project>:`-prefixed `depends-on` reference.** Such a reference matches no ticket here, and it used to print the same "matches no ticket, so it waits for nobody" as a pattern written before its dependency was drafted — but `dependencyGate`/`impossibleDependency` *refuses* that ticket rather than start it waiting on nobody, so show was reassuring someone about a ticket the next poll hands back to blocked. It now reads: `names a project, and a dependency reaches no other project: the watcher refuses this ticket rather than run it as though it waited on nobody`. The JSON shape is deliberately unchanged (the colon is in `ref`, `ids` is empty either way) and the comment says why.

Also, in the test file only: the `t :=` shadow of `*testing.T` the review nitted is gone — the per-reference verdict reading is now a `dependencyVerdicts` helper reused by the new project-prefix test. `sort.Slice` was left alone (the review called it a non-fix and `workflow.go` still uses it).

## Tests

16 `TestTaskShow*` tests pass, and pass under `-race`. Two are new:

- `TestTaskShowAFailedPrintIsNotAPrint` — a `cutWriter` that lets 8 bytes through and then fails (`io.ErrShortWrite`, then `io.ErrClosedPipe`); asserts non-zero code, a non-nil reason naming the ticket, and `errors.Is` through to the write failure, in **both** prose and JSON. Both halves fail against the old code (prose returned `0, nil`; JSON returned `0, err`).
- `TestTaskShowDependencyNamingAProject` — the project-prefixed reference gets the refusal sentence, a `ghost-*` reference on the same ticket still gets "matches no ticket, so it waits for nobody", and the JSON still carries the ref with an empty `ids` array.

The seven tests the ticket named are all present and passing: draft, plain-in-each-directory, live `.wip` (prose and JSON, `state: in-flight` + the run), two submissions printed in append order and attributed (planner then coder, the incomplete mark on the second only), the explicit no-submissions line, the `pick-*` refusal listing both full ids with empty stdout, the `-json` round trip of a body holding markdown, `<angles> & "quotes"`, CRLF endings, a real `---` rule and a fenced `---` (exactly one submission, byte-equal body, no `\uXXXX`), and bytes+mtime(`UnixNano`)+mode identical over all three mailbox directories across both output modes.

## Gate

From `src/`: `go build ./...` ok, `go vet ./...` clean, `gofmt -l .` silent. `go test ./...` passes everything except `TestBuiltBinaryCarriesTheStamp` and `TestSuitePassesUnderAmbientGitEnv` (whose nested child fails on that same single test) — `version_test.go:124: git rev-parse HEAD: exit status 128`. This checkout's `.git` gitfile points at `/home/cfrench/src/orc.dev/.git/modules/orc.ai/worktrees/…`, which is not mounted, and `GIT_DIR` points at `/repo.git/worktrees/…`, where `/repo.git` is a file, not a directory. Environmental, unchanged from the run before mine, and none of the four files touches version, build or git. I ran the full suite twice — before this run's edits and after — with identical results, so nothing here moved those two.

## Driven live, not just under test

Built the binary to `/tmp` and ran the real command line against a synthetic project (a submitted ticket with a body containing a `---` rule and a fenced `---`, two appended reports, a `.wip`, a `.draft`, a ticket in `complete/`):

- prose: header block, the three dependency verdicts, body verbatim, `submissions: 2` with the timed report (`ended 2026-12-29T01:07:12Z`) and the untimed `orc.ai (timeout)` one marked `(goal not completed)`; exit 0.
- `-json`: one object, `depends_on`/`submissions` arrays present, `time: null` for the run the history lacks, HTML characters unescaped; exit 0.
- `.wip` printed as `in-flight` with its run, named by the claimed path; `.draft` printed with `submissions: none - no run has appended results to this ticket`.
- `pick-*` refused listing both full ids, exit 1; a dead reference refused naming all three searched directories, exit 1; unparseable frontmatter refused naming the file, exit 1; no reference at all, exit 2 with the usage.
- md5 and mtime of every ticket in the mailbox identical before and after all of the above.

## Tree and what the next agent needs

Four files changed, uncommitted: `src/cmd_show.go`, `src/cmd_show_test.go` (new), `src/cmd_task.go`, `src/main.go`. No `go.mod`/`go.sum` movement — every import is stdlib plus the in-module `task` package. The empty `/work/bin/` that `TestBuiltBinaryCarriesTheStamp` probes with was removed afterwards, so the tree is as it was found apart from those four.

For `serve-an-operator-mcp-endpoint`: the read is `showTask(cfg, ref, asJSON, out)`, and it now honors its exit code — `0` only when the whole document reached the writer, `1` with the reason otherwise, so the handler can map it straight onto a tool error. The JSON shape (`id, state, run?, file, agent, priority, depends_on[{ref, ids[{id, met}]}], body, submissions[{stage, run, time|null, goal_not_completed, text}]`, snake_case, arrays always present, `null` only for a genuinely unknown run end) is the one the next machine-readable output should follow; the reasoning is in the file header. One inherent limit worth knowing before exposing it: a submission is recognised by the writer's exact byte shape (`\n---\n\n# <stage> - <hex12>`), so a ticket body containing that sequence verbatim would read as a report — matching the writer exactly is the deliberate choice, argued in the comment above `submissionSep`.

---

# review - f5cc48e50b95

## Review: `task show` — **take it as it stands.** Every acceptance criterion is met, all four gate commands pass in this container, and I verified the live command line independently, not just the tests.

### What I ran (nothing that changes files; the tree is mounted read-only, and my copy of every check ran out of `/tmp`)

- `go build ./...` — clean. `go vet ./...` — clean. `gofmt -l .` from `src/` — silent.
- `go test ./...` — **everything passes** (226 s), including the two tests run 20d855dc349d submitted as pre-existing environmental failures: `TestSuitePassesUnderAmbientGitEnv` **passes** here and `TestBuiltBinaryCarriesTheStamp` **skips** ("tree will not take bin/orc.ai (mounted read-only?)"). This container mirrors what `orc.ai complete`'s `checks.run` gate gets (repo read-only, HOME/GOCACHE/TMPDIR under /tmp), so the completion gate passes on this tree.
- `go test -race -run TestTaskShow` — all 16 tests pass.
- Built the binary to `/tmp` and drove the real command line against a synthetic project: a submitted ticket (body containing a bare `---` rule and a fenced `---`, three depends-on references, history entry for one run, two appended reports one marked incomplete), a live `<id>.<run>.md.wip`, a `.draft`, plus refusals. All behaved as the submission describes: prose header block and verdicts (`met` / `not met: <id>` / `matches no ticket, so it waits for nobody`), body verbatim with both `---` lines intact, `submissions: 2` in append order, `ended 2026-12-29T01:07:12Z` on the history-timed report only, `(goal not completed)` on the second only, exit 0; `-json` one object, `"depends_on"` with an `ids: []` for the unmatched ref, `"time": null` for the run the history lacks, exit 0; `.wip` printed `in-flight` with its run and the claimed path; `submissions: none - no run has appended results to this ticket` on draft and wip; `*-*` refused listing all five full ids, exit 1; dead ref refused naming all three searched directories, exit 1; no ref, exit 2; `help` and `-h` exit 0. md5+mtime of every pre-existing ticket identical before and after all of it (the only fingerprint delta was a draft I myself created with `task new` during setup).
- No git diff is obtainable — `/work/.git` points at `/home/cfrench/...` (not mounted) and `$GIT_DIR` at `/repo.git/worktrees/...` where `/repo.git` is a plain file. As in the earlier runs, I identified the change set by mtime: exactly `src/cmd_show.go`, `src/cmd_show_test.go` (new), `src/cmd_task.go`, `src/main.go`, and nothing else under `/work` is newer than the baseline. `go.mod`/`go.sum` untouched. The tree is byte-identical to what I was handed (it is read-only; nothing I ran could touch it).

### Acceptance criteria, one at a time

| Criterion | Verdict |
|---|---|
| Prints frontmatter-that-matters (id, agent, priority, depends-on with per-dependency verdict), body, every submission in append order attributed to run and stage | Yes — verified live and by `TestTaskShowSubmissionsInOrderAndAttributed`, which pins order, attribution, the mark on only the incomplete submission, and the body ahead of the reports. |
| Reads every state: `.draft`, plain in blocked/active/complete, live `.md.wip` | Yes — `TestTaskShowDraft`, `TestTaskShowPlainStates`, `TestTaskShowInFlightWip`, `TestTaskShowWritesNothing`, all four states driven live. `.frozen` is also recognised, which is a freebie from the suffix table and correct. |
| `<ref>` resolves like the siblings; several-match refused listing every full id; no-match names the searched directories | Yes — goes through the shared `resolveOne`, so the refusals are the shared messages verbatim; tested (`TestTaskShowAmbiguousPattern` with empty stdout, `TestTaskShowNoMatchNamesDirectories`) and verified live. |
| `-json` one machine-readable object with id/agent/priority/dependencies/body/submissions(run, stage, time); help says prose is default and `-json` is what a network caller wants | Yes — plus state/file/run/goal_not_completed, a fair superset. The `show` paragraph in `taskUsage` says the required sentence nearly verbatim ("Prose is the default… which is what a caller over a network wants"), and the shape rationale (snake_case, arrays always present, `null` only for a genuinely unknown run end) is written in the file header where the next machine output will find it. |
| A ticket with no submissions says so | Yes — prose line tested in both prose and the live drive; JSON gives `[]`, which `TestTaskShowJSONNoSubmissions` pins as a value rather than a missing key. |
| Reads and writes nothing — not mtime, not a normalisation of contents | Yes by inspection (`os.ReadFile` plus `task.Resolve`; `selectProject`/`refProject` contain no write syscall — I grepped `project_pick.go` for `MkdirAll|WriteFile|Create|OpenFile` and it has none) and by `TestTaskShowWritesNothing`, which fingerprints bytes+mtime(UnixNano)+mode over all three directories across both modes — and by my live md5/stat comparison of the full command line. |
| Exit 0 on a print; non-zero with reason on no-match or unreadable ticket | Yes — 0/1/1/2 all driven live; `TestTaskShowCommandLineInChild` pins the real dispatch, `TestTaskShowUnreadableTicket` names the file. |
| The seven named tests | All present and passing: draft; plain in each directory; live `.wip`; two submissions in order attributed; the no-submissions line; the several-match refusal naming both ids; `-json` round trip of markdown + `---` + CRLF (`TestTaskShowJSONRoundTrip`: byte-equal body, exactly one submission, no `\uXXXX`); and bytes-identical-before-and-after. |

### Correctness

- I re-derived `splitSubmissions` against `appendResults` (mailbox.go:1516) byte for byte: separator `\n---\n\n# `, heading `\n` then blank line then `TrimRight(results,"\n")` then `\n`. The one-newline-trim-each-edge is exactly right, including the two cases that break naive readers: the trailing newline of one report is consumed as the next separator's leading newline (so no phantom blank line), and an empty submission yields empty text. A body's own `---` — rule, fenced, or CRLF (`\n---\r` never matches `\n---\n`) — provably stays text; the fenced and bare-rule cases were driven live.
- The heading regex requires 12 lowercase hex before line end, so `# Step 1 - Overview` in ticket prose is not read as a report; non-greedy stage with the `$` anchor backtracks correctly for a stage containing ` - `.
- The three follow-ups from review 3b5922739c36 are all actually in, and pinned by tests: `showTask` returns 1 (not 0) with a wrapped reason when either rendering fails to write — `TestTaskShowAFailedPrintIsNotAPrint` fails against the old code in both modes and asserts `errors.Is` through to the write failure; the `splitSubmissions` comment now tells the truth about the trailing blank line (`appendResults` TrimRights it away before it ever reaches the file); `verdict()` distinguishes a `<project>:`-prefixed ref from a drafted-later pattern, matching what `dependencyGate`/`impossibleDependency` will do to the ticket, and the JSON deliberately does not change shape (the test pins `ids: []` and the colon inside `ref`).
- `errWriter` short-circuits after the first failure, so the reported reason is the write that stopped the output; the comment is honest that a broken pipe kills the process via SIGPIPE before this writer sees it.
- The inherent ambiguity (a report body containing the writer's exact byte sequence would split) is real, documented in the header, and unavoidable while matching the writer's contract; correctly flagged for the MCP endpoint in the submission.

### Scope

Nothing the ticket did not ask for: dispatch line plus usage text in `cmd_task.go` (the shared Flags bullet marks `-json` as "task show only", which is honest since no other command carries it), one line in `main.go`'s top-level usage, and the two new files. No dependency movement; every import is stdlib plus the in-module `task` package.

### Style

Written in the house voice — the file header argues its decisions the way `cmd_resolve.go` and `mailbox.go` argue theirs; prose and JSON derive from the one `showTicket` so the renderings cannot disagree; the usage paragraphs match the shape of `remove`/`rename`. The earlier `t :=` shadow nit is gone (replaced by the `dependencyVerdicts` helper); the remaining `sort.Slice` is the same precedent `workflow.go` sets. Nothing further.

### What the next agent needs

Nothing is blocking. For `serve-an-operator-mcp-endpoint`: the read is `showTask(cfg, ref, asJSON, out)` and it now honors its code — 0 only when the whole document reached the writer, 1 with the reason otherwise — and the JSON shape (`id, state, run?, file, agent, priority, depends_on[{ref, ids[{id, met}]}], body, submissions[{stage, run, time|null, goal_not_completed, text}]`) is the contract later machine outputs should follow; its rationale is in the `cmd_show.go` header.
