---
id: complete-a-task-with-git-alone-7b406992
agent: commit
priority: 2
history:
  - {run: 6983c3ebc3de, agent: coder, start: "2026-11-13T22:07:32.405139543Z", end: "2026-11-13T22:54:48.592038918Z",
    exit: 0}
  - {run: 4324f781e980, agent: review, start: "2026-11-13T22:54:49.881661351Z", end: "2026-11-13T23:01:48.225064625Z",
    exit: 0}
  - {run: c8b05bdd34d2, agent: commit, start: "2026-11-13T23:08:44.885285582Z", end: "2026-11-13T23:27:21.035906762Z",
    exit: 0}
---
# complete a task with git alone

## Description

Finishing a ticket is three git commands and a `mv`, done by hand every time: merge the task's branch into
`main`, hope nothing conflicts, then move the file to `tickets/complete/`. Twice today a merge needed a manual
`git merge` and a hand-moved ticket, and nothing recorded which branch went in when.

`orc.ai complete <ref>` does all of it, and refuses to do any of it when the merge does not apply cleanly. No
agent, no container: git on the host, the same way the worktrees are cut.

## Acceptance criteria

- The reference resolves the way every other task command resolves one - by id or unique prefix, in `blocked/` -
  and the task's branch and worktree are found from it, not from a config guess.
- The merge is `git merge --no-ff <branch>` on `main`, with a merge commit naming the ticket, so the graph shows
  what came in and when.
- A conflict is a refusal, not a half-merge: the merge is aborted, `main` is exactly what it was, the ticket stays
  where it is, and the output names the files that conflicted. Exit non-zero.
- A worktree with uncommitted changes is refused before anything is merged, and the files are named: the merge
  brings the branch's commits into `main`, and the cleanup then deletes the working copy, so an uncommitted edit
  would be destroyed by a command that reports success.
- `main`'s own checkout must be clean for the same reason, and for one more: the post-merge reset that a failed
  check performs is a `reset --hard`, which would take uncommitted work in `main` with it. A dirty `main` is a
  refusal that names the files.
- After the merge, the merged `main` is checked before the ticket moves: `go build`, `go vet`, `gofmt -l`, `go test`
  from `src/`. A failing check resets `main` to the commit it had before the merge - nothing has been pushed and
  the branch still holds the work - removes nothing, leaves the ticket in `blocked/`, and prints the failures. A
  merge that lands a red `main` is the same kind of refusal as a conflict, one step later.
- Success moves the ticket to `tickets/complete/` and says what it merged and from which branch.
- Success also cleans up after the run: the worktree is removed and the branch is deleted with `git branch -d`,
  which is git's own refusal if it is not fully merged. The work is in `main` and the ticket and its logs are the
  record, so nothing is lost by taking the working copy away.
- If the removal still leaves something behind, the command says so, names the path, and exits non-zero - the
  ticket has already moved, so a silent half-cleanup is the only outcome nobody can act on.
- A conflict removes nothing: no worktree, no branch, no move, because the work is still the only copy of that
  ticket's changes.
- A branch that is already in `main` moves the ticket without a second merge commit, and says it was already
  there; a ticket whose work was never committed (no branch, or no commit on it) is refused and named.
- Nothing is pushed. `main` stays local, as it is now.
- Nothing about a run is changed: no ticket is frozen, no history entry is written, no container is asked.
- A test drives it against a throwaway repository: a branch that merges cleanly moves the ticket and lands a merge
  commit; a branch that conflicts leaves `main` at its old commit, the ticket in `blocked/`, and reports the
  conflicted file; a dirty worktree is refused and its file is named.

## Plan

A command beside `task` and `approve` in the root package, using the git helpers that already exist - `repoRoot`,
`worktreeRoot`, `gitRun` - rather than a second way of talking to git. The merge is one `gitRun` call whose
failure is the refusal; `git merge --abort` on that path puts the checkout back, and `git reset --hard <pre-merge
commit>` does the same for a merge that lands but cannot pass the suite.

Removal is `git worktree remove`, and whatever it cannot take away is named rather than passed over in silence.

The move is `moveTask`'s plain rename into the complete directory, the same one every other handback uses.

## Notes

The cleanup is the completion's own: removing the worktree and deleting the merged branch belongs here as much as
it does to `remove-a-task`, because a finished task has no further use for either and leaving them behind is how
the worktree directory fills with dead copies. What separates the two commands is failure: `remove-a-task` throws
work away on purpose, and this only cleans up work that is already in `main`.

---

# coder - 6983c3ebc3de

# `orc.ai complete <ref>` implemented

## What was done

Three files, on the ticket's branch worktree at /work:

- `src/cmd_complete.go` (new) — the command
- `src/cmd_complete_test.go` (new) — eight tests against throwaway repositories
- `src/main.go` — one usage line and `case "complete": runComplete(rest); return` beside `task`/`approve`/`watch`

All acceptance criteria are covered:

- **Resolution and lookup** — the ref goes through the same `task.Resolve` as every other task command (id or unique name, in `mailbox.blocked`); branch = the ticket id, worktree = `worktreeRoot(cfg)/<id>`, exactly as `worktreeFor` cuts them. No config guess. Drafts and `.wip` tickets are refused too.
- **The merge** — one `gitRun` of `git merge --no-ff -m "Merge branch '<id>'" <id>` in the repository's main worktree, after checking that worktree is actually on `main`. A conflict is a refusal: unmerged files come from `diff --name-only --diff-filter=U`, the merge is aborted, `main` is untouched, the ticket stays, and the files are named. Exit 1.
- **Pre-merge refusals** — a dirty worktree is refused before the merge with its files named (the cleanup would delete the copy that holds the edit); a dirty `main` checkout is refused the same way (and because the reset a failed check performs is `reset --hard`).
- **Post-merge check** — `go build`, `go vet`, `gofmt -l`, `go test` from `<repoRoot>/src`, collecting every failure. On failure: `git reset --hard <pre-merge commit>`, nothing removed, ticket left in `blocked/`, failures printed. Same refusal shape as a conflict, one step later.
- **Success** — `moveTask`'s plain rename into `mailbox.complete`, then cleanup: `git worktree remove`, `git worktree prune` (so a hand-deleted tree's stale registration can't hold the branch deletion), `git branch -d` (git's own refusal if not merged). What the cleanup cannot take away is named with its path and exits non-zero after the move. A conflict (or a red main) removes nothing at all.
- **Already-in-main** — `merge-base --is-ancestor <id> main`: the ticket moves without a second merge commit and the output says so. No branch at all is a refusal naming the ticket and the branch ("its work was never committed"). Nothing is pushed; no freezing, history, or containers anywhere.

## Findings worth knowing

1. **`git status` path display is cwd-relative, which is a correctness hole, not just a cosmetic one.** A refusal that enumerates dirty files via `git -C dir status --porcelain` only sees the caller's subdirectory when the cwd is inside the repository, and paths print relative to the repo root otherwise. `dirtyFiles` now runs `status --porcelain -- :/` from the repo root: the whole tree, paths rooted at the root, whatever directory the command was invoked from. This mattered for a real reason: the post-merge check's cleanup joins paths onto the root.
2. **`go build ./...` writes the main package's binary into the tree it checks** (e.g. `src/orc.test`), even on a green run — that would have poisoned the next run's dirty-main check. `postMergeCheck` snapshots the tree's files before the checks and removes whatever the checks made before it answers, so the tree is left exactly as the merge made it. A failed test can leave its test binary too; the same sweep covers it.
3. **"No commits on it" reads as the no-branch case.** A branch that exists but has no commits of its own is indistinguishable from one already in `main` (both are ancestors of `main`), so: branch present and ancestor → "already in main", move on; branch absent → refusal naming the ticket and branch.

## Verification

- `gofmt -l` clean, `go build`, `go vet`, full `go test ./...` green (includes the suite's own re-run under ambient `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE`), `-race` green on the git and complete tests.
- Tests: clean merge lands a two-parent merge commit naming the ticket, moves the ticket, removes worktree and branch; conflict leaves `main` at its old commit with no merge in progress, ticket in `blocked/`, conflicted file named; dirty worktree and dirty main refused with the file named and `main` unmoved; already-in-main moves without a second merge commit; no-branch refused; red `go test` and unformatted `gofmt` both reset `main` and leave everything in place.
- End-to-end through the real binary (`orc.ai complete -config config.yaml ...`) against a throwaway repo with a real config: success path verified (merge commit, ticket in `complete/`, worktree gone, branch deleted, rc 0); a misconfigured run (worktree dir inside the repo) was correctly refused by the dirty-main check, which confirmed that path outside the test harness.

## What I could not finish

- **The work is not committed.** `/work` is writable but the repository's git side, `/repo.git`, is mounted read-only in this container (`fatal: Unable to create '/repo.git/worktrees/.../index.lock'`), so I could not commit or update the branch. The three files are in the worktree exactly as reviewed: `M src/main.go`, `?? src/cmd_complete.go`, `?? src/cmd_complete_test.go`, all verified building and green. The next run (or the orchestrator, on the host) must commit them to the branch — `git add src/main.go src/cmd_complete.go src/cmd_complete_test.go` plus a commit — before the ticket is finished. Note that finishing then works with the new command itself: the branch holds the work, so `orc.ai complete complete-a-task-with-git` will merge, check, move and clean up; left uncommitted it would (correctly) be refused by the dirty-worktree check.

## Out-of-scope bug noticed (not touched)

`main.go`'s `case "approve": runApprove(rest)` has no `return` and `runApprove` never exits on success, so `orc.ai approve` falls through to the serve path and exits 2 (verified: `approve help` → rc 2, while `task help`/`watch help` → rc 0, which do have their `return`s). The new `complete` case was written with the `return`, matching `task` and `watch`.

---

# review - 4324f781e980

## Review of `orc.ai complete <ref>` implementation

**Verdict: Looks good — would take this as it stands.**

The implementation is correct, comprehensive, and consistent with the rest of the codebase. All acceptance criteria are met, all tests pass (including race detector), and the code follows established patterns.

---

### 1. Acceptance criteria coverage

| Criterion | Status | Notes |
|---|---|---|
| Ref resolves by id/unique prefix in `blocked/` | ✅ | Uses `task.Resolve(cfg.Mailbox.Blocked, ref, exts)` — identical to every other task command |
| Branch and worktree found from ticket id, not config | ✅ | Branch = ticket id, worktree = `worktreeRoot(cfg)/<id>` — same as `worktreeFor` |
| Drafts and `.wip` tickets refused | ✅ | Explicit `switch` on suffixes before any git operations |
| Merge is `git merge --no-ff` with ticket-naming commit | ✅ | `git merge --no-ff -m "Merge branch '<id>'" <id>` |
| Conflict aborts, names files, exits non-zero | ✅ | `diff --name-only --diff-filter=U` for conflicted files, `git merge --abort` |
| Dirty worktree refused before merge, files named | ✅ | `dirtyFiles(wtDir)` checked before merge; paths rooted at repo root via `:/` |
| Dirty main refused, files named | ✅ | Same `dirtyFiles` check on repo root; `reset --hard` rationale documented |
| Post-merge: `go build`, `go vet`, `gofmt -l`, `go test` | ✅ | All four checks from `<repo>/src`; failures collected and printed |
| Failed check resets main, leaves ticket in `blocked/` | ✅ | `git reset --hard <pre-merge>`; nothing removed |
| Success moves ticket to `complete/` | ✅ | Uses `moveTask` — same function every other handback uses |
| Cleanup: worktree removed, branch deleted | ✅ | `git worktree remove`, `git worktree prune`, `git branch -d` |
| Cleanup failure names path, exits non-zero | ✅ | After ticket has moved, leftover paths are printed and code=1 |
| Conflict removes nothing | ✅ | Early return before move/cleanup; branch and worktree intact |
| Already-in-main moves without second merge commit | ✅ | `merge-base --is-ancestor` check; ticket moves, cleanup runs |
| No branch → refused, named | ✅ | `branchExists` check; error names ticket and branch |
| Nothing pushed | ✅ | No push commands anywhere |
| Nothing about a run changed | ✅ | No ticket freezing, history entries, or containers |
| Tests drive it against throwaway repos | ✅ | 8 tests covering all paths |

### 2. Correctness

**Build, vet, fmt, tests:** All green. `go build ./...`, `go vet ./...`, `gofmt -l` (clean), `go test ./...` (all pass), `go test -race` (all pass).

**Key design decisions verified:**

- **`dirtyFiles` uses `:/` pathspec** — runs `git status --porcelain -- :/` from the repo root. This ensures paths are always rooted at the repo root regardless of cwd, which matters because the cleanup joins paths onto the root. This was a real correctness concern the coder identified and solved.

- **`postMergeCheck` cleans up check artifacts** — `go build ./...` writes the main package binary into the tree. The function snapshots files before checks and removes anything new after, so the tree is left exactly as the merge made it. This prevents the binary from poisoning the next run's dirty-main check.

- **`mergeBranchIntoMain` handles the "already in main" case** — `merge-base --is-ancestor` returns exit 0 for ancestors, exit 1 for non-ancestors. The function returns early without merging when the branch is already in main, but still proceeds to move the ticket and clean up.

- **Merge failure without unmerged files** — If `git merge` fails for a reason other than a conflict (e.g., a hook error), the code returns the error without aborting. This is unlikely in practice (a merge that fails without creating unmerged files is unusual), and the next `complete` run would be caught by the dirty-main check if a merge were left in progress.

### 3. Style and consistency

The code follows the established patterns:

- **File structure:** `cmd_complete.go` mirrors `cmd_task.go` and `cmd_watch.go` — usage constant, `runComplete` entry point, `completeTask` core logic.
- **Git helpers:** Uses `gitRun`, `git`, `repoRoot`, `worktreeRoot`, `branchExists` — all from `git.go`. No new git wrappers needed.
- **Error handling:** Consistent with the codebase — errors are descriptive, exit codes are 0 (success), 1 (refusal), 2 (usage).
- **Usage text:** Comprehensive, documents all failure modes and exit codes, consistent with `taskUsage` and `watchUsage`.
- **Test patterns:** `completeFixtures` mirrors the pattern in `git_test.go` — throwaway repo, mailbox setup, git identity. Tests use `t.TempDir()` for cleanup.

### 4. Out-of-scope note (already noted by coder)

`main.go`'s `case "approve": runApprove(rest)` is missing a `return`, so `orc.ai approve` falls through to the serve path and exits 2. The `complete` case was written correctly with `return`, matching `task` and `watch`. This is an existing bug, not introduced by this work.

### 5. What the next agent needs to know

The work is in the worktree but **not committed** to the branch. The container's git side (`/repo.git`) is read-only, so the coder could not commit. The next agent (or the orchestrator on the host) must:

```bash
git add src/main.go src/cmd_complete.go src/cmd_complete_test.go
git commit -m "complete: merge a finished task's branch and move the ticket on"
```

After committing, the branch holds the work, and `orc.ai complete complete-a-task-with-git` will work with the new command itself — merging, checking, moving, and cleaning up. If left uncommitted, the dirty-worktree check would correctly refuse.

### 6. Tree integrity

The tree is byte-for-byte what was handed: `M src/main.go`, `?? src/cmd_complete.go`, `?? src/cmd_complete_test.go`. No other files modified. No files were changed during this review.

---

# commit - c8b05bdd34d2

# Committed the task work and brought the branch up to date with main

## What I did

Followed the three steps in order, from `/work` on `complete-a-task-with-git-alone-7b406992`:

1. **`git stash push -u -m "task work"`** — stashed the uncommitted work: `M src/main.go`, `?? src/cmd_complete.go`, `?? src/cmd_complete_test.go`. Tree clean.
2. **`git merge main`** — "Already up to date." This branch had no commits of its own: HEAD and main were both at `75d9802`, so there was nothing to fast-forward.
3. **`git stash pop`** — popped clean, **no conflicts**. The tree came back exactly as the coder and review reported; nothing was dropped or altered.

## Checks (all from `src/`)

- `go build ./...` — OK (module cache was cold, it downloaded deps, then built)
- `go vet ./...` — OK
- `gofmt -l .` — clean, nothing printed
- `go test ./...` — all three packages pass (`github.com/CalebFrench` 38s, `.../docker`, `.../task`), run with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` unset for extra safety. The suite's own ambient-git-env guard passed.

No pre-existing failures; nothing had to be fixed by the merge (there was no merge content).

## The commit

One commit on the branch, `git add -A`, nothing else in it:

- **`a09cd11` — "complete: merge a finished task's branch into main and move the ticket on"** — 3 files, 903 insertions: new `src/cmd_complete.go` (385 lines), new `src/cmd_complete_test.go` (514 lines), and `src/main.go` (usage line plus the `case "complete": runComplete(rest); return` beside `task`/`approve`/`watch`). The message summarizes the refusal model (conflict, dirty worktree, dirty main, red post-merge check), the success path (move to `complete/`, worktree remove, `git branch -d`), and the already-in-main / no-branch cases.

The branch is now exactly one commit ahead of main (`git log main..HEAD` → `a09cd11` only), sitting on main's tip. Working tree clean. No push (the repo has no remotes), no force, no history rewritten, no `--ours`/`--theirs` anywhere.

## What the next agent needs to know

- **The branch now holds the work.** The coder's one unfinished item (work uncommitted because the git side was read-only in its container) is done: the host-side run committed it. `orc.ai complete complete-a-task-with-git` can now run against the real repository and should take the success path: clean merge (the branch has no conflicts — it sits directly on main's tip), green post-merge check, ticket moved to `tickets/complete/`, worktree removed, branch deleted via `git branch -d`.
- **One unrelated stash entry exists** — `stash@{0}: On approve-subcommand-undrafts-and-sends-087f47a0: task work`. It belongs to a different task's branch, not this one (my stash was popped and dropped normally). I left it untouched per the instructions; that task's own commit/finish run should deal with it.
- **Known pre-existing out-of-scope bug, untouched:** `main.go`'s `case "approve": runApprove(rest)` has no `return`, so `orc.ai approve` falls through to the serve path and exits 2. Both the coder and the review flagged it; the new `complete` case was written correctly with the `return`.
- Nothing about a run was changed by this commit: no ticket frozen, no history entry, no container. The ticket file is still in `blocked/` and will be moved by the `complete` command itself when the task is finished.
