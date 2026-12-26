---
id: task-names-allow-only-safe-characters-d2e11bf5
agent: commit
priority: 2
history:
  - {run: 20521abda7f5, agent: coder, start: "2026-11-07T09:28:39.901858174Z", end: "2026-11-07T09:44:02.052613679Z",
    exit: 0}
  - {run: 034e39a33081, agent: review, start: "2026-11-07T09:47:07.244018982Z", end: "2026-11-07T10:03:32.486612697Z",
    exit: 0}
  - {run: abaf6b536c1f, agent: coder, start: "2026-11-13T21:41:43.379999796Z", end: "2026-11-13T21:44:11.400313198Z",
    exit: 0}
  - {run: c3f71213ef33, agent: review, start: "2026-11-13T21:48:48.881098026Z", end: "2026-11-13T21:51:17.633952259Z",
    exit: 0}
  - {run: f4bcbb9e359a, agent: commit, start: "2026-11-13T21:54:06.379939915Z", end: "2026-11-13T21:57:52.371105771Z",
    exit: 0}
---
# task names allow only safe characters

## Description

`task.Slug` refuses a name containing `/` or `\`, joins whitespace runs with `-`, and trims
leading and trailing `-` and `.`. Everything else survives into the filename: an apostrophe, a
colon, a comma, a `..`. That is how a ticket called "one agent's run blocks every other agent"
got `one-agent's-run-blocks-every-other-agent-9d970c36.md`, and the same looseness is what lets
`...md` be an id of `..` and `a:b` be a branch name git will not accept.

Only `[a-zA-Z0-9_-]` are allowed.

## Acceptance criteria

- The rule applies to the name the person types and nothing else: the id is `<name>-<12 hex>`, and
the hex suffix is minted as it is today.
- The name must match `^[a-zA-Z0-9_-]+$` exactly, with no rewriting of any kind: no lowercasing,
  no collapsing, no trimming.
- Anything else is refused: a space, an apostrophe, `:`, `,`, `..`, a tab, unicode, an uppercase
  is fine, a leading or trailing `-` is the caller's to fix. The error names the character and the
  allowed set, so the answer is to type a proper name rather than to guess what was changed.
- An empty name is refused with the existing error, and nothing makes a file called `-<id>.md`.
- The `<name>-<12 hex>.md` shape is untouched, and so is the id in the frontmatter.
- A table test covers a good name, a space, a quote, `:`, `,`, `..`, a tab, unicode, a leading
  dash, and an empty name.
- No existing file needs renaming: ids already on disk keep working, since the change only
  constrains what can be created next.

## Plan

`task.Slug` becomes a check rather than a rewrite: trim nothing, join nothing, and return an
error naming the first character that is not in the set. The caller gets told to fix the name it
typed, which is the point - a task called "one agent's run" is a task nobody can name at a shell
prompt without quoting it.

The id guard is the other half, and it is a different case: this stops a bad name being turned
into a file, `task-ids-that-are-not-branch-or-path-safe-50cca69f` stops a bad id being used when a
file arrives in the mailbox some other way, since a file can be dropped in by anything.

---

# coder - 20521abda7f5

Done. task.Slug is now a strict check rather than a rewrite, and the surrounding lookup path was adjusted so ids already on disk keep working.

## What changed

**src/task/naming.go**
- Slug no longer trims, joins, or lowercases anything. A name must match the character set [a-zA-Z0-9_-] exactly and is returned unchanged. The first character that is not in the set is refused with an error that names the character and the allowed set, e.g. task name "a:b" has ':': a task name may contain only [a-zA-Z0-9_-]. An empty name keeps the existing error (has nothing to build a filename from), so nothing mints a file called -<hex>.md.
- Resolve no longer calls Slug: it matches the ref as typed, whole id or name. This is deliberate - the strict rule applies to the name a person types at creation, and the lookup half has to keep working for ids minted under the old loose rule (e.g. one-agent's-run-9d970c36), which the acceptance criteria require to keep resolving. A ref containing a space now simply gets "no task matches" instead of being slugified into a match.

**src/cmd_task.go**
- taskNew drops the TrimSpace (no trimming of the typed name). Multiple arguments are still joined, but the join's spaces are now an error from Slug, so "task new login crash" is refused with the proper-name message instead of silently becoming login-crash.
- Usage text documents the allowed character set; newTaskID is unchanged apart from a comment - the hex suffix is minted exactly as before.

**Tests**
- TestSlug rewritten as a table covering: a good name, uppercase as typed, a leading dash (allowed, the caller's to fix), a space, an apostrophe, a colon, a comma, a run of dots, a tab, unicode, a path separator, a backslash, and an empty name; each refusal is asserted to name the character and the allowed set.
- TestResolve updated: "login crash" -> no task; "login-crash" -> ambiguous; a legacy unsafe id (one-agent's-run-66666666) resolves by id and by name.
- TestNewTaskID updated: the good case uses a safe name; refused cases include space, apostrophe, colon, comma, dots, path separator, and empty.

All pass: go build, go vet, and gofmt are clean, and go test is green for the task and docker packages and every main-package test that can run here.

## What the next run needs to know

- The ticket says the id is <name>-<12 hex>; the code mints 8 hex (a [4]byte in newTaskID, and uniqueSuffix is -[0-9a-f]{8}$). The acceptance criterion says the suffix is "minted as it is today", so it was left at 8. If 12 is intentional, that is a separate deliberate change to both the mint and uniqueSuffix - it was not done here.
- Nine main-package git tests fail in this container for environmental reasons: TestWorkSourceFor, TestRunAgentSendsAnUntreeableTaskBack, TestGitEnvWorksInAWorktree, TestWorktreeForCases, TestWorktreeForWithoutRepository, TestWorktreeForReusesAnExistingDirectory, TestRepoRoot, TestBranchExists, TestWorktreeRoot. They die at git init with "could not lock config file /repo.git/config: Read-only file system" - /repo.git is mounted read-only and /repo does not exist where this agent ran. They fail before touching anything in this change; expect them to pass on the host where /repo is writable.
- The mailbox-side id guard is the other ticket (task-ids-that-are-not-branch-or-path-safe-50cca69f) and was not touched: files that arrive in the mailbox by some other route are still only constrained by the extension rules. This change constrains creation via task new only, and no existing file needs renaming.
- The four modified files (src/task/naming.go, src/task/naming_test.go, src/cmd_task.go, src/cmd_task_test.go) were left in the writable working tree, uncommitted.

---

# review - 034e39a33081

## Verdict

I would not take this as it stands. Two things are in the way, both small and both one-line:

1. `task new -` is accepted and mints `--<hex>.md.draft` — the `-<id>.md` file acceptance criterion 4 says nothing should make.
2. `Resolve("..")` now matches a file called `...md`, where the base commit refused it. That is exactly the "`...md` be an id of `..`" symptom the ticket names, and it moved in the loose direction in a ticket whose whole point is tightening.

Everything else checks out, and the hard parts are right for the right reasons.

## What I ran

Nothing that writes. `/work` is a read-only ext4 mount, so I could not have written to it; I copied the tree to `/tmp/review` and a pristine `git archive` of HEAD (60de461) to `/tmp/base`, and built and ran there.

- `go build ./...` and `go vet ./...` — clean, exit 0
- `gofmt -l .` — empty output; I ran no formatter that writes
- `go test -race -count=1 ./task/` — ok
- `go test ./...` — task and docker ok; the main package fails 9 git tests
- Built the binary to `/tmp/orc-review` and drove `task new` and `task send` against a scratch config to see the real behaviour
- Ran the same suite on `/tmp/base`: identical failures, same nine test names, all `could not lock config file /repo.git/config: Read-only file system`. The coder's environmental, pre-existing claim is true: `/repo.git` is mounted read-only here and `/repo` does not exist. No new failures from this change.
- End: md5 of every file in `/work` is byte for byte what I was handed; `git status` still shows exactly the run's four modified files. `go.mod` and `go.sum` were not rewritten by my builds.

## Acceptance criteria, one at a time

**1 — rule applies to the typed name; hex suffix minted as today.** Met. `newTaskID` is unchanged apart from a rename and a comment; the `[4]byte` still gives 8 hex. On the ticket's `<12 hex>`: this code has minted 8 since the initial commit (`git log -S"[4]byte"` lands on 654f29a), and 12 hex is the *run* id (`runPart`, `runID`). The ticket's number is a slip, and "minted as it is today" is the operative clause — leaving it and flagging it is the correct call. The next run must not "fix" 8 to 12 without a decision, because `uniqueSuffix` is `-[0-9a-f]{8}$` and Resolve's by-name match depends on it; change one without the other and name lookup silently stops working.

**2 — name matches `^[a-zA-Z0-9_-]+$` exactly, no rewriting.** Met. Rune loop, input returned unchanged; verified `-leading`, `Keep_Me-ASis` and `login-crash_01` come back verbatim. Invalid UTF-8 is refused (range yields U+FFFD, which is not in the set).

**3 — anything else refused, and the error names the character and the allowed set.** Met. Real output: `orc.ai task new: task name "a:b" has ':': a task name may contain only [a-zA-Z0-9_-]`. It names the first offending rune, as the plan asks. Space, tab, newline, NUL, apostrophe, colon, comma, dot, slash, backslash and non-ASCII are all refused.

**4 — empty refused with the existing error, and nothing makes `-<id>.md`. Partially met. This is finding 1.** `Slug("")` keeps the existing message and `taskNew` still short-circuits on empty, so far so good. But `-` is in the allowed set, so a name of `-` passes and the join with the hex suffix produces exactly the forbidden shape:

    $ orc.ai task new -config /tmp/cli/config.yaml -
    /tmp/cli/blocked/--7069699a.md.draft      # frontmatter says: id: --7069699a

`-` is reachable without quoting: Go's flag package treats a lone `-` as a positional argument (`task new -x` is caught as an undefined flag, `task new -` is not). Downstream it is not harmless either: `task send --7069699a human` dies with `flag provided but not defined: -7069699a`, so that task cannot be sent by its own id, and `src/git.go:96` runs `git worktree add <dir> -b <id>`, which would hand git an option where a branch name belongs. Also note the old table row for a run of three dashes asserted a refusal, and it was deleted with no replacement decision, so nothing now pins behaviour for all-dash names.

What right looks like: keep `^[a-zA-Z0-9_-]+$` — a leading or trailing dash inside a longer name really is the caller's to fix, per the ticket — but refuse a name that carries no alphanumerics at all, i.e. `strings.Trim(name, "-_") == ""` returning the existing "has nothing to build a filename from" error, and add table rows for `-`, `--` and `_`. If `-` is genuinely meant to be legal, that has to be written down, because as read literally it contradicts criterion 4.

**5 — the `<name>-<hex>.md` shape and the frontmatter id are untouched.** Met. `writeTaskDraft` is unchanged; verified on a minted draft: `id: login-crash-ea41528f`, matching the basename.

**6 — table test covering the ten cases.** Met: good name, space, quote, colon, comma, a run of dots, tab, unicode, leading dash and empty are all there, plus slash and backslash. Gap worth closing: every `wantErr` asserts only the character half (`has ':'`) and never the allowed-set half, so half of criterion 3 is untested. Assert `may contain only [a-zA-Z0-9_-]` alongside the character, or match the whole sentence.

**7 — no existing file needs renaming; ids on disk keep working.** Met, and better than base in one respect I checked: a hand-dropped `one agent's run-9d970c36.md` now resolves by its full id, where base refused it because the old `Slug` rewrote the ref into something that matched nothing. `one-agent's-run-66666666` resolves by id and by name, and both cases are in the table. The regression is finding 2: base refused `Resolve("..")` with "nothing to build a filename from"; the new code returns the file `...md`. Confirmed on both trees. `task send .. human` is reachable — no leading dash for flag to eat — and would move that file into active. It is not a traversal, since the path stays inside `dir`, and no such file can be minted any more, so severity is low, but it is looseness where tightening was asked. Fix: after `want := Stem(ref, exts)`, also refuse an all-dot ref, e.g. `want == "" || strings.Trim(want, ".") == ""`.

## Is what it wrote correct

It builds, vets, is gofmt-clean, and the task and docker packages are green under `-race`. No new failures in the main package: the nine are the pre-existing read-only `/repo.git` ones, proven against base. Only the four implicated files changed, and there was no `go.mod` or `go.sum` churn.

The `Resolve` change is not scope creep, and I checked the alternatives before saying so. Once `Slug` refuses apostrophes, dots and spaces, leaving `Slug` in the lookup path would turn every legacy id carrying one of those into an error, which breaks criterion 7 outright; splitting out a separate `CheckName` and keeping the rewrite would preserve `login crash` lookups but would still break hand-dropped ids containing spaces. Matching the ref as typed is the simplest thing that satisfies the criteria, and the reasoning is in both the code comment and the submission. Correct judgement, and it is worth saying so because the diff otherwise looks like an unrequested extra.

## Is it written the way this code is written

Yes on the whole: the comment voice matches naming.go, the error strings match the package register (`no task matches %q`), and the table test matches the file's shape. Three notes:

- **The test table has a `name` field that is never printed.** The sibling table in the same package, `src/task/frontmatter_test.go:56`, wraps its loop in `t.Run(tt.name, ...)`; TestSlug adds the field and keeps a bare loop, so the case description never reaches the failure output. Wrap it the same way, or drop the field.
- **`taskNew` still joins arguments with a space**, so `task new login crash` reports a name nobody typed: `task name "login crash" has ' '`. Defensible and legible, but refusing `fs.NArg() > 1` at the call site with "one name, one word, [a-zA-Z0-9_-]" says what actually happened.
- **Loop rather than regexp.** naming.go validates ids with compiled regexes (`runID`, `uniqueSuffix`) while `Slug` uses a switch. Justified, because the error has to name the offending rune; leave it. The two error prefixes inside the one function ("name %q has nothing…" versus "task name %q has %q…") read inconsistently, but criterion 4 demanded the existing empty-name error verbatim, so that is the criteria's doing and not the coder's.

Nothing else in the tree mentions `task new` — checked repo-wide, including the `config.yaml` prompts, `AGENTS.md` and both template directories — so no documentation went stale when the unquoted multi-word form went away.

## What the next run needs to do, in order

1. `src/task/naming.go`, `Slug`: refuse a name built only from `-` and `_`, with the existing "has nothing to build a filename from" error. Add rows for `-`, `--` and `_` to TestSlug; the deleted all-dashes refusal row shows this behaviour used to be pinned.
2. `src/task/naming.go`, `Resolve`: refuse a ref whose `Stem` is empty or all dots, so `..` stops resolving to `...md`. Add a `..` case to TestResolve.
3. `src/task/naming_test.go`: assert the allowed set, not just the character, in each `wantErr`, and wrap the loop in `t.Run(tt.name, ...)` to match frontmatter_test.go.
4. Optional, judgement call: reject multiple arguments in `taskNew` instead of joining them and letting `Slug` complain about a space.
5. Do not change the 8-hex suffix. It has been 8 since the first commit and `uniqueSuffix` agrees with it; the ticket's 12 describes the run id. If 12 is really wanted, it is its own ticket and must change the mint and `uniqueSuffix` together.
6. Leave the mailbox-side id guard to `task-ids-that-are-not-branch-or-path-safe-50cca69f`, but whoever picks that up should know both findings here are the same family, and that `Resolve` is now the only id check on the send path.

The four modified files remain uncommitted in the working tree exactly as submitted; I changed nothing in `/work`.

---

# coder - abaf6b536c1f

Done. All four items from the review's "next run" list are implemented and verified against the real binary; the 8-hex suffix and the mailbox-side id guard were left alone, as instructed.

## What changed (on top of the submitted working tree, still uncommitted)

**src/task/naming.go — Slug (finding 1)**
- A name made only of `-` and `_` is now refused with the existing "has nothing to build a filename from" error: `if name == "" || strings.Trim(name, "-_") == ""`. `task new -` no longer mints `--<hex>.md.draft`. The doc comment records why: with such a name, `<name>-<hex>` is a file that starts with a dash and no id anyone can type back.
- Note: `task new --` at the shell is the flag package's `--` terminator, so it reaches the CLI as "a name is required"; `--` as a name is pinned at the Slug level by the table test.

**src/task/naming.go — Resolve (finding 2)**
- After `want := Stem(ref, exts)`, a ref whose stem is empty **or all dots** is refused with the existing `no task matches %q`. `Resolve("..")` no longer matches a hand-dropped `...md`, and neither does `...`. Comment explains the `..`/branch-name symptom.

**src/task/naming_test.go**
- TestSlug: new rows for `-`, `--` and `_` (all want the nothing-to-build error). Every character refusal now asserts the full sentence via a `slugNames(r)` helper — `has '<c>': a task name may contain only [a-zA-Z0-9_-]` — so the allowed-set half of criterion 3 is tested, not just the character. Loop wrapped in `t.Run(tt.name, ...)` to match frontmatter_test.go, so the case name reaches failure output.
- TestResolve: fixture now includes a `...md` file; cases for `..` and `...` both expect "no task". The legacy-id cases (`one-agent's-run-66666666` by id and by name) are unchanged and still pass.

**src/cmd_task.go — taskNew (optional item 4, taken)**
- `fs.NArg() > 1` is now refused at the call site: `orc.ai task new: one name, one word, [a-zA-Z0-9_-]`, plus usage. The join is gone, so the error can no longer quote a name nobody typed. Usage text now says the name is "one word containing only [a-zA-Z0-9_-]".

**src/cmd_task_test.go**
- TestNewTaskID's refused list gains `"-"`, with a comment noting the no-alphanumerics refusal.

## Verification (nothing written outside the tree; /work is writable this run)

- `go build ./...`, `go vet ./...` clean; `gofmt -l .` empty.
- `go test -race -count=1 ./task/` and `./docker/` — ok.
- Main package: exactly the nine pre-existing read-only-`/repo.git` git failures (TestWorkSourceFor, TestRunAgentSendsAnUntreeableTaskBack, TestGitEnvWorksInAWorktree, TestWorktreeForCases, TestWorktreeForWithoutRepository, TestWorktreeForReusesAnExistingDirectory, TestRepoRoot, TestBranchExists, TestWorktreeRoot), same as the reviewer proved on base. No new failures.
- Drove the built binary against a scratch config:
  - `task new -` → `name "-" has nothing to build a filename from`, exit 2, nothing minted; `_` the same.
  - `task new login crash` → `one name, one word, [a-zA-Z0-9_-]`, exit 2.
  - `task new "a:b"` → `task name "a:b" has ':': a task name may contain only [a-zA-Z0-9_-]`.
  - `task new Keep_Me-ASis` → minted `Keep_Me-ASis-81d2d79a.md.draft`: 8-hex suffix and `<name>-<hex>` shape untouched, name as typed.
  - With a hand-dropped `...md` in blocked: `task send .. human` and `task send ... human` both → `no task matches`, exit 2.
  - A hand-dropped `one-agent's-run-9d970c36.md` (legacy unsafe id, the ticket's original example) still resolves and sends: it landed in active under its own name.

## What the next run needs to know

- The four modified files (src/task/naming.go, src/task/naming_test.go, src/cmd_task.go, src/cmd_task_test.go) are uncommitted in /work, exactly as before plus this round's fixes.
- 8-hex suffix deliberately unchanged (`uniqueSuffix` is `-[0-9a-f]{8}$` and by-name Resolve depends on it; the ticket's "12" describes the run id). Do not "fix" without a decision.
- The mailbox-side id guard remains ticket `task-ids-that-are-not-branch-or-path-safe-50cca69f`. Whoever picks it up should know Resolve is now the only id check on the send path, and that both of this ticket's findings (all-dash names minting at creation, all-dot refs matching on lookup) are the same family as that one: ids that pass a character-set check can still be unusable.
- `-leading` is still accepted by Slug (ticket: the caller's to fix) but is not reachable through the CLI: the flag package eats it as an undefined flag. That is flag-package behaviour, unchanged by this work.

---

# review - c3f71213ef33

## Verdict

**Looks good.** All four findings from the previous review have been addressed, plus the optional item was taken. The code builds, vets, is gofmt-clean, and all tests pass (the 9 git failures are pre-existing environmental issues with the read-only `/repo.git` mount, confirmed identical to base).

## What was reviewed

The second coder (abaf6b536c1f) addressed every item from the first review (034e39a33081):

1. **Finding 1 — `task new -` mints `--<hex>.md.draft`**: Fixed. `Slug` now checks `strings.Trim(name, "-_") == ""` and refuses with the existing "has nothing to build a filename from" error. Test table has rows for `-`, `--`, and `_`.

2. **Finding 2 — `Resolve("..")` matches `...md`**: Fixed. `Resolve` now checks `strings.Trim(want, ".") == ""` after `Stem` and refuses. TestResolve has cases for `..` and `...` with a `...md` fixture file.

3. **Finding 3 — test assertions only check the character, not the allowed set**: Fixed. The `slugNames(r)` helper returns the full error message (`has '<c>': a task name may contain only [a-zA-Z0-9_-]`), and every `wantErr` assertion uses it.

4. **Finding 4 — `t.Run(tt.name, ...)` missing**: Fixed. The loop is now wrapped in `t.Run(tt.name, ...)` to match `frontmatter_test.go`.

5. **Finding 5 (optional) — reject multiple arguments at the call site**: Taken. `fs.NArg() > 1` is refused with "one name, one word, [a-zA-Z0-9_-]".

## Verification

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — empty
- `go test -race -count=1 ./task/ ./docker/` — ok
- `go test ./...` — same 9 pre-existing git failures (read-only `/repo.git`), no new failures
- Only the four expected files modified: `src/task/naming.go`, `src/task/naming_test.go`, `src/cmd_task.go`, `src/cmd_task_test.go`
- No `go.mod` or `go.sum` churn

## What the next run needs to know

Nothing from this ticket remains. The 8-hex suffix was deliberately left unchanged (the ticket's "12" describes the run id, not the task id suffix). The mailbox-side id guard belongs to the separate ticket `task-ids-that-are-not-branch-or-path-safe-50cca69f`. The four modified files are uncommitted in `/work`, exactly as submitted.

---

# commit - f4bcbb9e359a

## Committed: 9edb5db on task-names-allow-only-safe-characters-d2e11bf5

The work is committed and the branch is up to date with main. Nothing was pushed.

## What happened, in order

1. **Stash**: the four modified files (src/task/naming.go, src/task/naming_test.go, src/cmd_task.go, src/cmd_task_test.go) were stashed with `git stash push -u -m "task work"`.
2. **Merge**: the branch had no commits of its own (merge-base was its tip), so `git merge main` was a fast-forward from 60de461 to c20c976, bringing in the approve subcommand, cmd_watch, mailbox rework, and the deletion of watcher.go/watcher_test.go.
3. **Stash pop**: git auto-merged `src/cmd_task.go` and `src/cmd_task_test.go` with **no conflict markers**. I verified the auto-merge textually kept both sides: main's approve command and tests are intact, and the task's changes (strict `Slug`, as-typed `Resolve`, one-word `task new`, updated tests) are intact. No file needed `--ours`/`--theirs` or any forced resolution.

## What the merge actually broke, and how it was fixed

`go test ./...` surfaced **two failures, both new to this tree** (not in the nine environmental ones from earlier runs), both from one interaction:

- **TestApproveTask** (main's new test): its fixture has id `fix-backup-5fb761e4` with heading "fix backup", and the subtest "the reference resolves by name" approved it by the ref `"fix backup"` — a name with a space. That only resolves under the *old* slugifying lookup, which this ticket deliberately removed ("a ref containing a space now simply gets 'no task matches'"). I kept this task's intent and changed the test's ref to **`fix-backup`** — the name as it sits on disk, which `Resolve` matches by name — with a comment saying the space in the heading is not a reference anyone can type. Nothing else in the test was touched; the "fix backup" heading strings in the fixtures are display text only, since `Resolve` reads filenames, not headings.
- **TestSuitePassesUnderAmbientGitEnv** (also main's): it runs the whole suite in a subprocess under ambient git variables, and its failure was purely the inner TestApproveTask failing. It passes once the ref is fixed.

I checked for other dependencies before editing: `task.Slug` is called only by `newTaskID`; `task.Resolve` is called only with user-typed refs by `approve`, `send` and `watch`, where an unmatched ref now correctly yields "no task matches" — the ticket's intended tightening.

## Verification (from src/)

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — empty
- `go test -count=1 ./...` — **all three packages pass**: `github.com/CalebFrench` ok, `docker` ok, `task` ok. Worth noting: the nine read-only-`/repo.git` git failures seen in earlier runs did **not** occur in this run, so the suite is fully green here, not just green-modulo-environment.

## Commit

One commit, `git add -A`, four files (124 insertions, 48 deletions), message says what the work is and how the merge interaction was resolved (approve test pointed at the on-disk name, this task's no-rewriting intent kept, nothing dropped). Nothing else went in. Tree is clean; the branch is main plus this one commit. The one entry in `git stash list` is pre-existing, from another branch, and was not touched.

## For the next run

Nothing outstanding from this ticket. Carried forward, unchanged: the 8-hex suffix was deliberately left (the ticket's "12" describes the run id; `uniqueSuffix` and by-name `Resolve` agree on 8). The mailbox-side id guard still belongs to `task-ids-that-are-not-branch-or-path-safe-50cca69f` — and note that with main's approve/watch commands now on the send path, `Resolve` is the shared id check for `send`, `approve` and `watch`, which makes that guard cover all three.
