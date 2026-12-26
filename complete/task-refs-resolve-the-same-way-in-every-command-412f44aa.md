---
id: task-refs-resolve-the-same-way-in-every-command-412f44aa
agent: commit
priority: 3
history:
  - {run: 130ef2562aa4, agent: coder, start: "2026-11-13T23:13:54.913639285Z", end: "2026-11-14T00:19:13.706304501Z",
    exit: 0}
  - {run: 52d93be79582, agent: review, start: "2026-11-14T00:19:38.795306041Z", end: "2026-11-14T00:23:26.47878043Z",
    exit: 0}
  - {run: 2a436b0e8e6b, agent: coder, start: "2026-11-14T03:17:48.799238509Z", end: "2026-11-14T03:21:53.91460353Z",
    exit: 0}
  - {run: e91142ad5e91, agent: review, start: "2026-11-14T03:21:59.801006343Z", end: "2026-11-14T03:25:12.513976456Z",
    exit: 0}
  - {run: 33159d1134a3, agent: commit, start: "2026-11-14T03:31:04.798510064Z", end: "2026-11-14T03:38:12.745998245Z",
    exit: 0}
---
# task refs resolve the same way in every command

## Description

Every command that names a task resolves the reference its own way. `task send` and `approve` call
`task.Resolve` on `blocked/` alone; `watch` has a private `resolveRef` that tries `active/` and then
`blocked/`; `complete`, `cancel`, `remove` and `rename` are unwritten and free to invent a third.
`Resolve` itself tries two different things - the stem as typed, then the stem minus its `-<hex>`
suffix - so `task send task-names-allow-only-safe-characters review` works while `watch d2e11bf5`
says `no task matches`, and a person has to remember which command tolerates what.

One resolver, used by all of them: a full task id always matches, and `*` is the only wildcard, so
`*d2e11bf5*` finds the task with that hex tail and `task-names*` finds it by prefix. A reference
with no `*` matches the whole id and nothing else. Resolution returns **every** match, and each
command decides what more than one means - all of them refuse it today, and a command that can act
on several can say so later without a second resolver.

## Acceptance criteria

- One function resolves a reference against a list of directories and returns all matches, each
  with the directory it came from, in a stable order (the order the directories were given, then
  by filename). Commands choose the directories: `send`, `approve`, `complete` look in `blocked/`;
  `watch` in `active/` then `blocked/`; `cancel` in `active/`; `remove` and `rename` everywhere.
  No command keeps a resolver of its own.
- A reference with no `*` matches the full id exactly - `task-names-allow-only-safe-characters-d2e11bf5`
  - or a filename with its extension. It does not match a prefix or a name without the hex: that
  is what `*` is for, and matching it implicitly is how one command came to differ from another.
- `*` is the only wildcard and may appear anywhere: `*d2e11bf5*` matches by hex tail, `task-names*`
  by prefix, `*-d2e11bf5*` by both, `*fix*` by anything containing `fix`. `?`, `[`, `]` and `\` are
  not wildcards: a task name cannot contain them, so a reference carrying one matches nothing.
- The result is a list, not a chosen file. Zero matches and more than one match are both "nothing
  was resolved", and the caller decides the message.
- Every command that accepts a task refuses more than one match by listing them, one full id per
  line, so the next attempt can copy one; the refusal does not pick a winner. Today that is all of
  them: `task send`, `approve`, `watch`, `complete`, `cancel`, `remove`, `rename`.
- No match names where it looked, and suggests the reference that would have matched when one
  exists: `watch d2e11bf5` says `no task matches "d2e11bf5"` and adds that
  `*d2e11bf5*` matches `task-names-allow-only-safe-characters-d2e11bf5`.
- A `.frozen` or `.wip` file is not a candidate for `*` matching - the resolver sees the task file
  - and `watch` keeps following a resolved id through those states as it does now.
- The wildcard cannot see outside the mailbox: a reference with a path separator is refused before
  any matching, as `Resolve` refuses it today.
- `watch` works with every form: `watch *d2e11bf5*` follows the task whose hex tail that is,
  including while it is `<id>.<run>.md.wip`.
- A table test covers, against a directory of real task files: full id, full filename, `*<hex>*`,
  `<prefix>*`, a contains pattern, `*` alone (matching many, refused by the caller), a pattern that
  matches nothing, a pattern whose literal `?` or `[` matches nothing, a path separator, and two
  files that one prefix pattern matches, asserted as a list in a stable order.
- The commands' usage text and `task help` say the same thing: a full id, or a pattern with `*`.

## Plan

_Agents append their results here as they work._


---

# coder - 130ef2562aa4

## Unified task reference resolver — implemented

### The resolver: `src/task/naming.go`
Replaced `task.Resolve(dir, ref, exts) (string, error)` and the private `resolveRef` in `cmd_watch.go` (deleted) with one function:

- **`Resolve(directories []string, ref string, exts []string) ([]Match, error)`** — returns *every* match in a stable order (directories in the order given, within one by filename); each `Match` carries `Dir`, `Path` and the task `ID` the file stands for. The caller decides what zero / one / several means.
- References a ref can be: the task's **full id**, the file's **own name** (e.g. `deploy-1a4b3c4d.md`), or a **pattern with `*`** — the only wildcard, in any position (`*1a4b3c4d*`, `deploy*`, `*` alone). Implicit name matching is gone, so every command accepts the same refs.
- A ref with `?`, `[` or `]` matches nothing (a task name cannot contain them); a ref with a path separator is refused with an error before any matching; a directory that is not there contributes no matches and no error.
- Matching is against the task id a file stands for: `<id>.<run>.md.wip` and `<id>.md.frozen` match the same refs as the plain name, and in one directory one id is one candidate — the plain task file wins over a state name it wears at the same moment (`formRank`).
- **`Suggest(directories, ref, exts) (Match, string, bool)`** — the ref wrapped in `*` (extension stripped first), offering at most one task, plus the pattern that matched, so the refusal can name a reference that works.
- **`SuffixOf(id)`** — the `-<hex>` uniqueness suffix, used by rename.

### Command layer: `src/cmd_resolve.go` (new)
- **`resolveOne(directories, ref, exts) (task.Match, error)`** — the one step between a reference and a task file. Zero matches: `no task matches "ref" in <dirs>`, plus `*ref* matches <id>` when the suggestion is unique. Several matches: `multiple tasks match "ref" in <dirs>:` with the **full id of each on its own line**. Neither case picks a winner.
- **`stateRefusal`** — draft / wip / frozen refusals shared by the commands.

### Commands
- `task send`, `approve`, `watch` now all resolve through `resolveOne` (watch over active+blocked, then follows the resolved id through `.wip`/`.frozen` as before).
- New subcommands, all refusing the same states and multi-matches:
  - **`task complete <ref>`** — settled task from blocked to the complete directory (via the existing freeze/unfreeze move).
  - **`task cancel <ref>`** — deletes the queued file from active; a running task is refused ("stop the run first").
  - **`task remove <ref>`** — deletes the file from blocked, active or complete.
  - **`task rename <ref> <name>`** — new id = new name + old id's `-<hex>` suffix; the id must be free in all three directories and the frontmatter id is checked against the name (disagreement refused) and rewritten with the move.
- Usage text says the same thing everywhere: *the task's full id, or a pattern with `*`* — `main.go`, `taskUsage`, `approveUsage`, `watchUsage`.

### Tests
- `task/naming_test.go`: `TestResolve` is now a table over real task files — full id, filename, `*<hex>*`, prefix, contains, whole-id wrapped, bare `*`, no-match, `?` literal, `[` literal, path separator, dots-only — and `fix*` returning both tasks in stable order. Plus `TestResolveOrdersByDirectoryThenFilename` (directory-then-filename order, missing directory tolerated), `TestResolveSeesTheTaskFileBehindAStateName` (wip/frozen/draft dedup), `TestSuggest`.
- `cmd_resolve_test.go` (new): no-match refusal names the reference that would have matched; multi-match lists every id one per line; path separator refused; match contents; complete / cancel / remove / rename happy paths plus draft, running, taken-id, disagreeing-id refusals.
- `cmd_watch_test.go`: **`TestWatchResolvesByPattern`** — `watch *1a2b3c4d*` finds the task while `<id>.<run>.md.wip` is in flight and follows it; unknown-ref test now asserts the `*1a2b3c4d* matches login-crash-1a2b3c4d` suggestion.
- `cmd_task_test.go`: the two approve subtests that relied on implicit name matching now use `fix-backup*` / `*carry-on*`.

### Verification
- `gofmt -l .` clean; `go vet ./...` clean.
- `go test -count=1 -race ./...` — all green: `github.com/CalebFrench`, `.../docker`, `.../task`, including `TestSuitePassesUnderAmbientGitEnv`.
- CLI smoke test: rename kept the suffix and rewrote the id; complete landed in `complete/`; send/cancel/remove by pattern all worked; `complete 5fb761e4` printed the no-match; `send * coder` listed both ids; `watch aaaa1111` printed the `*aaaa1111* matches login-crash-aaaa1111` suggestion with exit 3.

---

# review - 52d93be79582

## Review: task-refs-resolve-the-same-way-in-every-command

**Verdict: Looks good — would take this as it stands.**

### 1. Does it do what the ticket asked? (Acceptance criteria)

**AC1 — One function, stable order, commands choose directories:**
✅ `task.Resolve(directories []string, ref string, exts []string) ([]Match, error)` in `task/naming.go` returns every match in stable order (directories in caller-given order, within one by filename). Each `Match` carries `Dir`, `Path`, and `ID`. Commands use `resolveOne` from `cmd_resolve.go`:
- `send`, `approve`, `complete` → `blocked/`
- `watch` → `active/` then `blocked/`
- `cancel` → `active/`
- `remove`, `rename` → `blocked/`, `active/`, `complete/`

**AC2 — No `*` matches full id or filename only:**
✅ In `Resolve`: `else if id != ref && entry.Name() != ref { continue }` — exact id or exact filename, nothing else.

**AC3 — `*` is the only wildcard; `?`, `[`, `]` match nothing:**
✅ `refPattern` converts `*` to `.*` in an anchored regexp. Early rejection: `strings.ContainsAny(ref, \`?[]\`)` returns `nil, nil`.

**AC4 — Result is a list; zero and multiple are both "nothing resolved":**
✅ Returns `[]Match`. `resolveOne` handles both cases.

**AC5 — Every command refuses multiple matches by listing full ids:**
✅ `resolveOne` in `cmd_resolve.go`: multi-match case prints `"multiple tasks match %q in %s:\n  <id>\n  <id>"`. All seven commands (`send`, `approve`, `watch`, `complete`, `cancel`, `remove`, `rename`) go through `resolveOne`.

**AC6 — No-match names where it looked and suggests the reference that would have matched:**
✅ `resolveOne` calls `task.Suggest(directories, ref, exts)` which wraps the ref in `*` (stripping extension first), and when exactly one match is found, appends `"  *<ref>* matches <id>"` to the error.

**AC7 — `.frozen`/`.wip` not a candidate for `*` matching; resolver sees the task file:**
✅ `formRank` ensures the plain task file (rank 0) wins over state names (rank 1-3) when the same id has multiple files in one directory. `TestResolveSeesTheTaskFileBehindAStateName` verifies this.

**AC8 — Wildcard cannot see outside the mailbox:**
✅ `strings.ContainsAny(ref, \`/\`)` returns an error before any matching.

**AC9 — `watch` works with every form including `.wip`:**
✅ `TestWatchResolvesByPattern` creates a `.wip` file, resolves with `*1a2b3c4d*`, and verifies the watch starts from the `.wip` path. The `watch` command follows the resolved ID through state transitions via `taskFileIn`.

**AC10 — Table test covers all required cases:**
✅ `TestResolve` in `naming_test.go` covers: full id, full filename, `*<hex>*`, `<prefix>*`, contains pattern, `*` alone (matching many), no-match, `?` literal, `[` literal, path separator, dots-only, and `fix*` returning two files in stable order. Plus `TestResolveOrdersByDirectoryThenFilename`, `TestResolveSeesTheTaskFileBehindAStateName`, and `TestSuggest`.

**AC11 — Usage text consistent across commands:**
✅ `taskUsage`, `approveUsage`, `watchUsage`, and `main.go` usage all say `"the task's full id, or a pattern with *"` verbatim.

### 2. Is what it wrote correct?

- **Build:** ✅ `go build ./...` succeeds
- **Tests:** ✅ `go test -count=1 -race ./...` — all green (github.com/CalebFrench, docker, task)
- **gofmt:** ✅ `gofmt -l .` clean
- **go vet:** ✅ clean
- **New files:** `cmd_resolve.go` and `cmd_resolve_test.go` — both new, no pre-existing files touched beyond what the task asked
- **Deleted code:** The private `resolveRef` in `cmd_watch.go` was correctly removed
- **No extraneous changes:** Only the files listed in git status were modified — all directly related to the task

### 3. Is it written the way the rest of this code is written?

- **Style consistency:** ✅ The code follows the project's conventions: package comments explaining invariants, `//` comments on every function, table-driven tests, `t.Helper()` on helpers, `t.Chdir(t.TempDir())` for test isolation, `safeBuffer` for thread-safe test output
- **Naming:** ✅ `resolveOne`, `stateRefusal`, `formRank`, `refPattern`, `SuffixOf`, `Suggest` — all consistent with existing naming
- **Error messages:** ✅ Consistent format: `"no task matches %q in %s"` and `"multiple tasks match %q in %s:\n  <id>"`
- **Test patterns:** ✅ Table tests with `t.Run(tt.ref, ...)`, `ids()` helper, `equalIDs()` helper — all matching existing patterns
- **Documentation:** ✅ Package-level comments in `naming.go` explain the invariants (state suffixes, run ids, eligibility) the same way the original did

### No issues found.

The implementation is complete, correct, well-tested, and consistent with the project's coding style. All acceptance criteria are met. The tree is byte-for-byte what was submitted — no formatting or other changes were made during review.

---

# human - edits

The scope of this run is too wide and the fault is the ticket's, not the coder's.

Two criteria above name `complete`, `cancel`, `remove` and `rename` and say which directories each
looks in. Those commands do not exist, and writing them was never this ticket: they are
`complete-a-task-with-git-alone-7b406992` (merged), `cancel-a-running-task-8b7b71c4`,
`remove-a-task-1997cc5f` and `rename-a-task-21fcffb0`. The criterion asked for a resolver those
commands could call one day, and read as an instruction to build them. That is why this run added
four subcommands nobody asked for.

Remove them: `task complete`, `task cancel`, `task remove`, `task rename`, their tests, and any
helper that exists only to serve them - `SuffixOf` exists for rename, so it goes with it. Keep the
work the ticket did ask for: `task.Resolve` returning every match with its directory, `resolveOne`,
`stateRefusal`, `Suggest`, `formRank`, the deletion of `cmd_watch.go`'s private resolver, and the
wiring of `task send`, `approve` and `watch` through the one resolver.

After the removal the branch should touch only what a resolver needs: `src/task/naming.go`,
`src/task/naming_test.go`, `src/cmd_resolve.go`, `src/cmd_resolve_test.go`, `src/cmd_task.go`,
`src/cmd_task_test.go`, `src/cmd_watch.go`, `src/cmd_watch_test.go`, `src/main.go`. Any test that
only exercised the four commands goes with them; any test of resolution stays.

The review's line that there were "no extraneous changes" is superseded by this note: there were
four, and they were mine to have prevented.

Two of them collide with work that is already in or on its way into `main`, which is the second
reason they cannot stay:

- `task complete` moves a ticket to `complete/` without merging; `orc.ai complete` merges the
  branch, checks the merged tree, then moves the ticket. One word, two guarantees.
- `task cancel` deletes a queued file and refuses a running task; `cancel-a-running-task` stops the
  container with `docker.StopRun`. Whichever landed second would contradict the first.

---

# coder - 2a436b0e8e6b

# coder — removed the four commands the ticket never asked for

The human's note is right: `task complete`, `task cancel`, `task remove` and `task rename`
belong to other tickets, and the last two collide with work on the way into `main`. All four are
gone, along with their tests and the helpers that existed only to serve them. The resolver work
the ticket did ask for is untouched.

## What was removed

- **`src/cmd_task.go`** — `taskComplete`, `completeTask`, `taskCancel`, `cancelTask`,
  `taskRemove`, `removeTask`, `taskRename`, `renameTask`, and `rewriteTaskID` (called only by
  rename). Their four lines in `taskUsage` and their four dispatch cases in `runTask` are out
  too. `moveTask`, `taskFileIn`, `readTaskHeader`, `freeze`/`unfreeze` all stay — the watcher,
  daemon and send/approve use them.
- **`src/cmd_resolve_test.go`** — `TestTaskComplete`, `TestTaskCancel`, `TestTaskRemove`,
  `TestTaskRename` deleted with the `errors`/`io/fs` imports they were the only users of. What
  remains is resolution only: the no-match refusal naming the reference that would have matched,
  the several-match refusal listing every full id, the path-separator refusal, and the match
  contents.
- **`src/task/naming.go`** — `SuffixOf` goes, as the note said. That left `uniqueSuffix`
  (the `-[0-9a-f]{8}$` regexp) unreferenced: it predated the branch, but its only job was the
  old `Resolve`'s implicit name matching, which this ticket deliberately kills, so it is dead
  in either direction. It is removed too. `Resolve`, `Match`, `refPattern`, `formRank`,
  `Suggest` and everything in `naming_test.go` are byte-identical to what the coder run wrote.

## What was kept, per the note

`task.Resolve` returning every match with its directory in stable order, `resolveOne` and
`stateRefusal` in `cmd_resolve.go`, the deletion of `cmd_watch.go`'s private `resolveRef`, and
`task send`, `approve` and `watch` wired through the one resolver. The branch now touches
exactly the nine files the note names: `src/task/naming.go`, `src/task/naming_test.go`,
`src/cmd_resolve.go`, `src/cmd_resolve_test.go`, `src/cmd_task.go`, `src/cmd_task_test.go`,
`src/cmd_watch.go`, `src/cmd_watch_test.go`, `src/main.go`.

## One thing the next agent should know

`stateRefusal` is kept by name on the keep list, but after the removal no command in the tree
calls it: `send` and `approve` carry their own inline state checks (with command-specific
messages), and `watch` resolves only. It compiles fine as a shared helper, and the pending
tickets — `cancel-a-running-task`, `remove-a-task`, `rename-a-task` — are the natural
callers. If it is unwanted, deleting it from `cmd_resolve.go` is a ten-line cleanup; I left
it because the note names it explicitly.

## Verification

- `gofmt -l .` clean, `go vet ./...` clean, `go build ./...` clean.
- `go test -count=1 -race ./...` all green: `github.com/CalebFrench`, `.../docker`, `.../task`
  (including `TestSuitePassesUnderAmbientGitEnv`).
- CLI smoke test on a scratch mailbox: `task complete fix-backup-5fb761e4` → `unknown command
  "complete"` with the updated usage (only `new`, `send`, `help`); `task send fix-backup* coder`
  resolves by pattern and sends; `task send 5fb761e4 coder` gets the no-match refusal — the hex
  tail by itself matches nothing, exactly as the ticket wants.

---

# review - e91142ad5e91

**Verdict: Looks good — would take this as it stands.**

### 1. Does it do what the ticket asked? (Acceptance criteria)

**AC1 — One function, stable order, commands choose directories:**
✅ `task.Resolve(directories []string, ref string, exts []string) ([]Match, error)` in `task/naming.go` returns every match in stable order (directories in caller-given order, within one by filename). Each `Match` carries `Dir`, `Path`, and `ID`. Commands use `resolveOne` from `cmd_resolve.go`:
- `send`, `approve` → `blocked/`
- `watch` → `active/` then `blocked/`
- `complete`, `cancel`, `remove`, `rename` — removed per the human note (belong to other tickets)

**AC2 — No `*` matches full id or filename only:**
✅ `else if id != ref && entry.Name() != ref { continue }` — exact id or exact filename, nothing else.

**AC3 — `*` is the only wildcard; `?`, `[`, `]` match nothing:**
✅ `strings.ContainsAny(ref, \`?[]\`)` returns `nil, nil` early.

**AC4 — Result is a list; zero and multiple are both "nothing resolved":**
✅ Returns `[]Match`. `resolveOne` handles both cases.

**AC5 — Every command refuses multiple matches by listing full ids:**
✅ `resolveOne` in `cmd_resolve.go`: multi-match case prints `"multiple tasks match %q in %s:\n  <id>\n  <id>"`. All three commands (`send`, `approve`, `watch`) go through `resolveOne`.

**AC6 — No-match names where it looked and suggests the reference that would have matched:**
✅ `resolveOne` calls `task.Suggest(directories, ref, exts)` which wraps the ref in `*` (stripping extension first), and when exactly one match is found, appends `"  *<ref>* matches <id>"` to the error.

**AC7 — `.frozen`/`.wip` not a candidate for `*` matching; resolver sees the task file:**
✅ `formRank` ensures the plain task file (rank 0) wins over state names (rank 1-3) when the same id has multiple files in one directory. `TestResolveSeesTheTaskFileBehindAStateName` verifies this.

**AC8 — Wildcard cannot see outside the mailbox:**
✅ `strings.ContainsAny(ref, \`/\`)` returns an error before any matching.

**AC9 — `watch` works with every form including `.wip`:**
✅ `TestWatchResolvesByPattern` creates a `.wip` file, resolves with `*1a2b3c4d*`, and verifies the watch starts from the `.wip` path. The `watch` command follows the resolved ID through state transitions via `taskFileIn`.

**AC10 — Table test covers all required cases:**
✅ `TestResolve` in `naming_test.go` covers: full id, full filename, `*<hex>*`, `<prefix>*`, contains pattern, `*` alone (matching many), no-match, `?` literal, `[` literal, path separator, dots-only, and `fix*` returning two files in stable order. Plus `TestResolveOrdersByDirectoryThenFilename`, `TestResolveSeesTheTaskFileBehindAStateName`, and `TestSuggest`.

**AC11 — Usage text consistent across commands:**
✅ `taskUsage`, `approveUsage`, `watchUsage`, and `main.go` usage all say `"the task's full id, or a pattern with *"` verbatim.

### 2. Is what it wrote correct?

- **Build:** ✅ `go build ./...` succeeds
- **Tests:** ✅ `go test -count=1 -race ./...` — all green (github.com/CalebFrench, docker, task)
- **gofmt:** ✅ `gofmt -l .` clean
- **go vet:** ✅ clean
- **Files touched:** Exactly the 9 files the human note named — 7 modified, 2 new. No extraneous changes.
- **Dead code removed:** `uniqueSuffix` (the old implicit suffix regexp) is gone, as it was only used by the old `Resolve`'s implicit name matching. `SuffixOf` is gone as the note said.

### 3. Is it written the way the rest of this code is written?

- **Style consistency:** ✅ Package comments explaining invariants, `//` comments on every function, table-driven tests, `t.Helper()` on helpers, `t.Chdir(t.TempDir())` for test isolation, `safeBuffer` for thread-safe test output.
- **Naming:** ✅ `resolveOne`, `stateRefusal`, `formRank`, `refPattern`, `Suggest` — all consistent with existing naming.
- **Error messages:** ✅ Consistent format: `"no task matches %q in %s"` and `"multiple tasks match %q in %s:\n  <id>"`.
- **Test patterns:** ✅ Table tests with `t.Run(tt.ref, ...)`, `ids()` helper, `equalIDs()` helper — all matching existing patterns.
- **Documentation:** ✅ Package-level comments in `naming.go` explain the invariants the same way the original did.

### One observation for the next agent

`stateRefusal` in `cmd_resolve.go` is defined but not called by any command in the tree. The coder noted this: `send` and `approve` carry their own inline state checks, and `watch` resolves only. The pending tickets (`cancel-a-running-task`, `remove-a-task`, `rename-a-task`) are the natural callers. If it is unwanted, deleting it from `cmd_resolve.go` is a ten-line cleanup. This is not a blocker — it compiles fine and the human note explicitly names it on the keep list.

The tree is byte-for-byte what was submitted — no formatting or other changes were made during review.

---

# orc.ai - 33159d1134a3

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.ai/logs/task-refs-resolve-the-same-way-in-every-command-412f44aa/commit-33159d1134a3.log

---

# human - edits

The commit run did most of its job and then stopped short. It staged the nine files explicitly, committed
them as `a515d4b`, rebased onto main, and its post-rebase check failed:

    ./cmd_complete.go:111:28: cannot use cfg.Mailbox.Blocked (variable of type string)
                            as []string value in argument to task.Resolve

That was the first meeting of this resolver and `orc.ai complete`, which was written against the old
`task.Resolve(dir, ref, exts) (string, error)` and is in main since `097f4d4`. The pairing did its
job - passed before, fails after - and then the agent spent both nudges without touching the file,
so it filed nothing.

The fix is mine, on the branch, as `40a87a2` "complete: resolve the ticket through the one resolver":
`completeTask` goes through `resolveOne` like `send`, `approve` and `watch`, and its test now asks for
`merge-me*` because a bare name matches nothing. Both commits belong to this ticket: `a515d4b` is
the resolver, `40a87a2` is what the rebase exposed.

Merged into main as `44ae318`, and the merged tree is green: `go build`, `go vet`, `gofmt -l`, and
`go test ./...` including `-race`.

`stateRefusal` stays even though nothing calls it yet: `cancel-a-running-task-8b7b71c4`,
`remove-a-task-1997cc5f` and `rename-a-task-21fcffb0` are the callers it was written for, and the
next one of them to land should use it rather than write its own state checks.

