---
id: task-ids-that-are-not-branch-or-path-safe-50cca69f
agent: commit
priority: 3
history:
  - {run: d9a248151c09, agent: coder, start: "2026-11-15T19:19:20.530483762Z", end: "2026-11-15T19:58:12.321223364Z",
    exit: 0}
  - {run: 2b5bad6e5b11, agent: review, start: "2026-11-15T19:58:13.633196144Z", end: "2026-11-15T22:30:45.959790962Z",
    exit: 143, cancelled: true}
  - {run: f5bd34211428, agent: review, start: "2026-11-15T22:31:23.901501297Z", end: "2026-11-16T02:31:24.281101275Z",
    exit: 143, timeout: 4h0m0s}
  - {run: 67e600392034, agent: review, start: "2026-11-16T05:13:10.839175617Z", end: "2026-11-16T05:37:29.700712956Z",
    exit: 0}
  - {run: 1061381a22bb, agent: coder, start: "2026-11-16T05:38:00.545098473Z", end: "2026-11-16T05:56:03.126484257Z",
    exit: 143, cancelled: true}
  - {run: 978216b78e6d, agent: coder, start: "2026-11-16T21:47:34.129885956Z", end: "2026-11-16T22:25:37.077673484Z",
    exit: 0}
  - {run: b52c790fa84d, agent: review, start: "2026-11-16T22:35:54.884560832Z", end: "2026-11-16T23:08:05.055027645Z",
    exit: 0}
  - {run: 5b96acb18dc8, agent: coder, start: "2026-11-17T03:15:42.087156435Z", end: "2026-11-17T03:47:39.661865356Z",
    exit: 143, cancelled: true}
  - {run: a0be06e3bb88, agent: coder, start: "2026-11-17T03:49:12.340462239Z", end: "2026-11-17T04:33:02.2445298Z",
    exit: 0}
  - {run: 0e8db1235f4e, agent: review, start: "2026-11-17T04:34:39.389744971Z", end: "2026-11-17T04:52:40.672229379Z",
    exit: 0}
  - {run: b7e81be933f5, agent: commit, start: "2026-11-17T04:53:24.21914916Z", end: "2026-11-17T05:04:19.392797656Z",
    exit: 0}
---
# task ids that are not branch or path safe

## Description

`task.Slug` refuses a name outside `[a-zA-Z0-9_-]`, so `task new` cannot mint an id that is unsafe as
a path or as a branch. That is the front door. The back door is a file that arrives in `active/`
without going through `task new` - copied in, written by hand, dropped by another program - and the
mailbox claims whatever matches `mailbox.taskExt`.

Such an id is used as a path and as a branch without being checked. `worktreeFor` joins it into
`<git.worktreeDir>` and passes it to `git worktree add -b <id>`; `runLogPath` joins it into the log
directory. A file named `...md` has the stem `..`, so `filepath.Join(cfg.Git.WorktreeDir, "..")` is
the parent of the worktrees root - `/home/cfrench/src` on this machine - and `worktreeFor` returns it
without asking git anything, because its `isDir` check comes first and that directory exists. The
run then mounts it at `/work`. `..md` gives the worktrees root itself. `foo:bar` and `a..b` are not
valid ref names, so they die inside git with a message nobody will connect to a task name.

The resolver does not cover this. `task.Resolve` guards the reference a person types - a full id or a
pattern with `*` - while claiming a file goes through `IsTask` and `Stem`, which turn `...md` into
`..` without asking anything.

## Acceptance criteria

- An id that is not a single safe path component, or not a valid branch name, stops the run before
  any directory is joined, and before `worktreeFor`'s `isDir` early return - that return is what
  makes `..` succeed silently.
- The rule is: one path component, not `.` and not `..`, and a name `git check-ref-format --branch`
  accepts. `git check-ref-format` is the authority for the second half rather than a copy of its
  rules in Go.
- The ticket goes back to `blocked/` on the existing failure path, and the entry a person reads names
  the id and says why - `.. is not a branch or a path component`, not a generic "stopped without
  submitting". A refusal nobody can act on is the failure this ticket is about.
- No directory is created and no branch is attempted for a refused id.
- `runLogPath` cannot be talked into writing outside `agent.logDir` by the id.
- An id that resolves but cannot be a branch - a hand-dropped `one agent's run-9d970c36.md`, whose
  space no ref name allows - is refused for a run. It still resolves as a task, because reading a
  ticket by its full id and running one are different acts. Do not loosen the check to keep such a
  task running, and do not teach the resolver to hide it.
- A table test covers `..`, `.`, `a:b`, `a..b`, a name with a space, a name with an apostrophe, a
  leading dash, the `.wip` and `.frozen` forms of the all-dot id (`...md.wip`, `...md.frozen`), and a
  plain id that must still work.
- Nothing else changes for a valid id: the same worktree, the same branch, the same log path.

## Plan

One function beside `worktreeFor` that takes the id and returns it or an error, called before the
`Join` in `worktreeFor` and again in `runLogPath`. `runAgent` already turns such an error into the
handback, so the failure path is unchanged and only the check is new.

Only the task id is guarded. The agent name in `runLogPath` comes from `config.yaml`, which is the
operator's own file, and the run id is validated already (`task.ValidRunID`); those are not inputs a
stranger gets to choose.

## Notes

It bites only when a file is dropped into the mailbox by hand and names an agent that runs - but the
cost is a few lines, and the failure without them is a mount of a directory nobody chose.

It applies to every run, not only writable ones: every agent gets the task's worktree, so a bad id
reaches `worktreeFor` before git is asked anything. That is why the guard sits on the path all runs
take.

---

# coder - d9a248151c09

# Task ids that are not branch- or path-safe

Refused before any join, before `worktreeFor`'s `isDir`, in both places the id becomes a path. Tree left uncommitted (`git status`: 5 modified files, HEAD still `a0c671d`).

## What changed

**`src/git.go`**
- `safeTaskID(id) (string, error)` — **git.go:77**. The guard. Returns the id unchanged when it can be both one directory name and a branch, and otherwise an error naming the id and the reason.
- `branchNameOK(name) error` — **git.go:117**. Asks git, with the spelling of `check-ref-format` that needs no repository.
- `firstLine` — **git.go:136**. Passes on git's `fatal:` line rather than the option list that follows a usage error.
- `worktreeFor` — **git.go:171**: `safeTaskID` is the first statement, ahead of `worktreeRoot`, of `filepath.Join(root, id)`, and of the `isDir(dir)` early return. Doc comment now lists the id check among "everything that can fail fails before a worktree is made", and says why it is first: an unchecked id is not a place to look for a tree, and `isDir` would answer for it.

**`src/agent.go`**
- `runLogPath` — **agent.go:431**: `safeTaskID(id)` before the `filepath.Join(dir, id, …)`. Order kept: unset `agent.logDir` still answers `("", nil)` first, and a bad run id still gives its own error, so both existing behaviours are untouched.

**Tests** — `src/git_test.go`, `src/cmd_task_test.go`, `src/agent_test.go` (below).

## The rule, as implemented

1. **One path component**: not empty, not `.`, not `..`, and `filepath.Base(id) == id` (so `a/b`, `./a`, `a/` all fail — `Base` returns something shorter than went in).
2. **Not `-…`, not `HEAD`** — the two names the branch rule refuses and the spelling in `branchNameOK` cannot see (see the judgement call below).
3. **`git check-ref-format refs/heads/<id>` exits 0** — git's verdict, not a translation of it.

What a person reads, verbatim:

| id | message |
|---|---|
| `..` | `.. is not a branch or a path component: it is not one directory name` |
| `.` | `. is not a branch or a path component: it is not one directory name` |
| `a:b` | `a:b is not a branch or a path component: git check-ref-format does not accept it as refs/heads/a:b` |
| `a..b` | `a..b is not a branch or a path component: git check-ref-format does not accept it as refs/heads/a..b` |
| `one agent's run-9d970c36` | `one agent's run-9d970c36 is not a branch or a path component: git check-ref-format does not accept it as refs/heads/one agent's run-9d970c36` |
| `-leading-dash` | `-leading-dash is not a branch or a path component: git would read a name beginning with a dash as an option` |
| `...md.wip` / `...md.frozen` | same phrase, `…does not accept it as refs/heads/...md.wip` |
| `HEAD` | `HEAD is not a branch or a path component: git will not name a branch HEAD` |
| `a/b` | `a/b is not a branch or a path component: it is not one directory name` |
| `` (empty) | ` is not a branch or a path component: it is not one directory name` |
| `fix-thing-1a4b3c4d`, `don't-1a2b3c4d` | accepted, returned as they stand |

## Judgement calls

**The one place I did not do literally what the ticket says.** The ticket names `git check-ref-format --branch`. That spelling cannot answer outside a repository: it resolves branch shorthands (`@{1}`, `@{upstream}`), and with nothing to resolve against it dies with `fatal: not a git repository: (null)`, exit 128 — measured here on git 2.54.2, including from inside this worktree. Guarding with it would refuse **every** id, the good ones included, wherever the watcher happens to stand: `runLogPath` is called from `orc.ai watch`, and existing tests such as `TestRunLogPath` call it from a plain temp directory that is no one's repository. So `branchNameOK` asks `git check-ref-format refs/heads/<name>`, which is what `--branch` turns an ordinary (slash-free) name into before checking it, and which works with or without a repository.

That substitution is only honest if the verdict is the same, so I checked it rather than assumed it: a temporary test compared `safeTaskID` against `git -C <repo> check-ref-format --branch` over 44 names (`HEAD`, `head`, `@`, `@{1}`, `-x`, `--x`, `-`, `x.lock`, `ref@{20200101}`, tabs, newlines, `café-1a2b3c4d`, `a\b`, `*?[^`, `don't`, `a"b`, `a$b`, and the table's entries) and found **no disagreement**. The scratch file was deleted; the two rules in `safeTaskID` that make it true are:

- **leading dash**: prefixed with `refs/heads/` there is no argv problem, so git says yes — but the run hands the id to git's own command line (`git worktree add -b <id>`), where it would be read as an option. Refused here because the *use* is what fails, not because I restated git's syntax.
- **`HEAD`**: `refs/heads/HEAD` is a legal ref name; `--branch` refuses it and `git branch HEAD` refuses it. Without this rule the run would die inside git with words about HEAD and nothing about the task — the failure the ticket is about.

**Ids with a slash** are refused by the path half even though `--branch` accepts `feature/x`: the rule is one path component *and* a branch name, and a component is the binding one for `<worktreeRoot>/<id>`.

**Empty id** is refused as "not one directory name". `task.Resolve` can never hand one out (no file is named `.md` with a non-empty stem), but `safeTaskID` is not only reached through the resolver, and an empty name is not one directory either.

**The agent name is not guarded.** It comes from the operator's own `config.yaml`, not from a dropped file, and refusing a name with a separator there would stop every run of that agent with a message about task ids. The run id keeps `task.ValidRunID`, which is already `^[0-9a-f]{12}$`. This is said in `runLogPath`'s comment so the next reader does not take the silence for an oversight.

**The resolver is untouched**, and the run path uses `task.Stem(path)` — the file's name — so a hand-written front-matter `id:` is not a second door here. `runAgent` refuses, and the existing path in `agent.go:691` moves the ticket to `blocked/`; I changed nothing about that handback.

**`watch`** now prints `log not recorded (.. is not a branch or a path component: …)` for such an id instead of a path above the log directory. That is intended; existing watch tests are unaffected.

## Tests added

- `notABranchOrPath` (**git_test.go:238**) — the table the ticket asks for: `..`, `.`, `a:b`, `a..b`, `one agent's run-9d970c36`, `-leading-dash`, `...md.wip`, `...md.frozen`, `HEAD`, `a/b`, empty, each with why. The table's own comment records the one thing that is *not* refused: a bare apostrophe is legal in a branch name, so the ticket's `one agent's run-9d970c36.md` fails on its space and `don't-1a2b3c4d` runs.
- `TestSafeTaskID` (**:252**) — every table id refused, empty string returned beside the error, message contains `<id> is not a branch or a path component` **and** something after it (a bare phrase with no reason fails), and `fix-thing-1a4b3c4d`, `a_b-C7`, `don't-1a2b3c4d` come back unchanged.
- `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` (**:295**) — the mount of a directory nobody chose, stopped. The worktrees root is placed under a parent that holds a file of value; for every table id `worktreeFor` must error, return no path, never return that parent; afterwards the root was not created, the parent's `ReadDir` is identical, and the repository has only `main` and only its own worktree registered.
- `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged` (**:354**) — same tree path, branch actually created, README from the repository's tree, and the same log path as before the guard.
- `TestResolveStillReadsATaskThatNoRunCanTake` (**:395**) — the hand-dropped `one agent's run-9d970c36.md` still resolves through `task.Resolve`, while `safeTaskID` refuses it: resolves and runs are different questions, and the guard is on one of them.
- `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` (**cmd_task_test.go:157**) — every table id refused by `runLogPath` with no path returned and nothing created outside `agent.logDir`; a valid id gets the path it always had; `agent.logDir` unset still means no file and no error even for `..`.
- `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` (**agent_test.go:197**) — the whole failure, end to end: `...md` written into a real active mailbox over a real repository, `runAgent` run, and then the log says `.. is not a branch or a path component`, the ticket is in `blocked/` with its bytes, it is gone from `active/`, the worktrees root does not exist, neither it nor the log directory's parent changed, and the repository still has one branch.
- `TestFirstLineKeepsGitSFirstLine` — covers the branch of `branchNameOK` that reports git's own words when git fails for a reason other than an invalid ref.
- Helpers: `dirNames`, `branchList` (drops git's `*`/`+` markers), `worktreeRegistrations`.

**The tests bite.** With the `safeTaskID` call deleted from `worktreeFor`: `worktreeFor("..") = "<tmp>/002", nil` — the parent handed back as `/work`, the bug exactly as the ticket describes — and the `runAgent` test fails because the ticket never reaches `blocked/`. With the call deleted from `runLogPath`: `runLogPath` with `..` returns `<logDir>/../coder-<run>.log`, and with `a/b` returns a path two components deep, all reported. Both calls restored and re-verified.

## Gate, from `src/`

```
go build ./...   OK
go vet ./...     OK
gofmt -l .       (nothing)
go test ./...    ok github.com/CalebFrench           70.9s
                 ok github.com/CalebFrench/docker
                 ok github.com/CalebFrench/task
go test -race ./...  ok (all three)
```

No `go.mod`/`go.sum` change, no new dependency (`os/exec` was already imported in `git.go`).

## Not done, worth a ticket each

- **`orc.ai complete`** builds the worktree path from a blocked ticket's id with no guard (`cmd_complete.go:198`, `wtDir` under `worktreeRoot`). A hand-dropped `...md` in `blocked/` would point its dirty-check and `git worktree remove` at the parent of the worktrees root. One call to `safeTaskID` closes it; the ticket's scope was the run path, so I left it.
- **`task.Slug`** accepts a leading dash (`-foo` passes its `[a-zA-Z0-9_-]` test), so `task new -name=-foo` mints an id that a run now refuses. The refusal message says exactly what is wrong; tightening `Slug` to refuse it at mint time is the cleaner end, but that changes the front door the ticket calls adequate.
- **A file name containing a newline** (legal on Unix) breaks the log line, because `runAgent` writes `log.Printf("agent[%s]: %v", id, err)` with the raw id. My message keeps the id verbatim too. The fix belongs at that log line, not in the refusal; quoting the id there would be the one-place fix.
- The `...md.wip` / `...md.frozen` ids are refused as asked, and it is worth recording that the resolver cannot actually produce them: `task.StripState` removes one known suffix, so `...md.wip` stems to `...md`, which is then refused in turn. `..md.wip` (one dot) stems to `..` and is the reachable form.

---

# orc.ai (cancel) - 2b5bad6e5b11

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: review
Run: 2b5bad6e5b11
Log: /home/cfrench/src/orc.ai/logs/task-ids-that-are-not-branch-or-path-safe-50cca69f/review-2b5bad6e5b11.log

---

# orc.ai (timeout) - f5bd34211428

Timed out after 4h0m0s, the deadline agents.review.timeout gives this agent's runs. The container was stopped with SIGTERM and, still running, killed 10s later, so the exit code the history records is the kill's rather than an answer.

Agent: review
Run: f5bd34211428
Log: /home/cfrench/src/orc.ai/logs/task-ids-that-are-not-branch-or-path-safe-50cca69f/review-f5bd34211428.log

---

# review - 67e600392034

## Verdict

**Take it, with one correction demanded before it merges:** the guard is right, in the right place, and the tests genuinely bite — but `branchNameOK`'s doc comment (src/git.go:103-116) states a reason that is false and disprovable in one command, and that false reason is the only justification for the two hand-written rules in `safeTaskID` (src/git.go:86-93) which the ticket explicitly forbade ("`git check-ref-format` is the authority for the second half rather than a copy of its rules in Go"). Behaviour is correct either way, so this is a comment-and-structure fix, not a functional one. Also: follow-up claim #1 in the coder's notes (`orc.ai complete` is unguarded) is **wrong**, and should not become a ticket.

The two earlier review runs on this task were cancelled and timed out and delivered nothing, so this is the first review of the diff.

## What I ran (tree left as handed)

`/work` is a read-only mount, so no formatter or mutation could land here. From `src/`: `go build ./...` OK, `go vet ./...` OK, `gofmt -l .` silent, `go test ./...` ok (70.8s, 79.7s under `-race`; all three packages). That is the whole gate AGENTS.md lists; there is no CI config, Makefile or golangci config in the repo.

Mutation work was done on a copy at `/tmp/bite/src`, never in `/work`. Final `/work` state: `git diff | sha256sum` = `fadb9453282711e0ac86d2d3e91455dbd58f5603e46007c76b21bf4e91a16783`, `git status` still the same five modified files, no untracked files, `src/go.mod`/`src/go.sum` untouched.

## 1. Acceptance criteria, one at a time

| criterion | result |
| --- | --- |
| Refused before any `Join` and before `worktreeFor`'s `isDir` early return | **Pass.** `safeTaskID` is the first statement of `worktreeFor` (git.go:171), ahead of `worktreeRoot`, the `filepath.Join` (git.go:180) and the `isDir` (git.go:181). Mutation-proved, see below. |
| Rule is one path component, not `.`/`..`, plus a name `git check-ref-format --branch` accepts, with git as authority | **Pass on behaviour, fail on the letter.** The accepted set is exactly "one path component ∧ `--branch` accepts" — I measured agreement on 57 names. But the command called is `git check-ref-format refs/heads/<id>`, and two names (`-…`, `HEAD`) are refused by Go rules written into git.go:86-93 precisely because that spelling cannot see them. That is a copy of git's rules in Go, which the criterion ruled out. See finding A. |
| Ticket back to `blocked/` on the existing failure path, with an entry naming id and reason | **Pass, with one overstatement.** `runAgent` fails in `workSourceFor` (agent.go:63-70), logs `agent[<id>]: <err>`, and `moveTask`s to blocked. End-to-end covered by `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` (agent_test.go:197). Caveat: the reason exists only in the watcher's log — the pre-run failure path does not `appendResults` the way the timeout/cancel/no-submit paths do (agent.go:297-327), so a person reading the ticket in `blocked/` sees no annotation. That is pre-existing behaviour shared with `TestRunAgentSendsAnUntreeableTaskBack`, so it is consistent, but the coder's phrase "what they read beside the ticket" (git.go:69) overstates it. |
| No directory created, no branch attempted for a refused id | **Pass.** `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` (git_test.go:306) asserts the worktrees root is absent, the parent's `ReadDir` is byte-identical, `git branch --list` is still only `main`, and `git worktree list` still registers only the main checkout. |
| `runLogPath` cannot write outside `agent.logDir` | **Pass.** Guard at agent.go:431 before the `Join`; `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` (cmd_task_test.go:157) covers all eleven table ids and asserts nothing was created. |
| A resolving-but-unrunnable id is refused for a run yet still resolves | **Pass.** `TestResolveStillReadsATaskThatNoRunCanTake` (git_test.go:406) asserts both halves on `one agent's run-9d970c36`. Resolver untouched; `runAgent` takes the id from `task.Stem(taskPath)` (agent.go:60), so a front-matter `id:` is not a second door. |
| Table covers `..`, `.`, `a:b`, `a..b`, a space, an apostrophe, a leading dash, `...md.wip`, `...md.frozen`, and a plain id that still works | **Pass.** All present (git_test.go:238-250), plus `HEAD`, `a/b` and empty. The apostrophe is covered as a refusal inside `one agent's run-9d970c36` (which fails on its space) and as the accepted `don't-1a2b3c4d` — the table comment records why, and git agrees. |
| Nothing else changes for a valid id | **Pass.** `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged` (git_test.go:365): same path, branch really created, README from the tree, same log path. Unset `agent.logDir` still answers `("", nil)` first, and a bad run id still gives its own error. |

Diff scope: `src/git.go`, `src/agent.go`, three test files. Nothing unrelated touched.

## 2. Does it actually bite — mutation results (on the /tmp copy)

- Guard deleted from `worktreeFor` only: `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` fails with `worktreeFor("..") = "<tmp>/002", nil` — the parent of the worktrees root handed back as `/work`, exactly the bug the ticket describes — and `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` fails because the ticket never reaches `blocked/`.
- Guard deleted from `runLogPath` only: eleven failures, including `runLogPath("..") = "<logDir>/../coder-<run>.log"` (outside the log directory) and `a/b` two components deep.

Both claims in the coder's submission reproduce.

Also verified independently: `git worktree add <dir> -b -foo-1a2b3c4d` fails with `error: unknown switch \`o'` followed by a `git branch` usage dump, and `-b HEAD` fails with `fatal: 'HEAD' is not a valid branch name`. So a dash- or HEAD-named id really would die inside git with words connecting to nothing — the failure the ticket is about. Refusing them is right; only the *necessity* of doing it in Go is in question.

## 3. What is wrong, in the order to fix it

**A. src/git.go:103-116, and secondarily git.go:86-93 — the justification for not using `--branch` is false.**

The comment says `--branch <name>` "expands branch shorthands (`@{1}`, `@{upstream}`), which only a repository can do, and outside one it dies saying `not a git repository` - so guarding with it would refuse every id, the good ones included, wherever the watcher happens to stand." I could not reproduce any part of that on the container's git (`git version 2.54.0`, Alpine apk per Dockerfile; the submission says 2.54.2, which is not what runs the tests here). `git check-ref-format --branch foo` exits **0** and prints `foo` from:

- a temp directory with `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE` unset (the shape of `TestRunLogPath`, and of `orc.ai watch` on the host);
- this container with its ambient `GIT_DIR=/repo.git/worktrees/…`;
- `GIT_DIR=` (empty) and `GIT_DIR=/nonexistent`.

Shorthand names are the only ones `--branch` needs a repository for, and it refuses them by name in every case I could build (`fatal: '@{1}' is not a valid branch name`, `fatal: '@{upstream}' is not a valid branch name`), and it refuses `-x`, `--x`, `-`, `--` and `HEAD` itself. Stronger: I applied the ticket's spelling to the scratch copy — `git check-ref-format --branch <name>` with the dash and `HEAD` rules deleted — and **the entire suite passed** (78.6s). So the substitution is not needed to keep anything green here.

Behaviour is nonetheless equivalent: a 57-name sweep comparing `safeTaskID` against `git -C <repo> check-ref-format --branch` (in a repository, clean env) found agreement on every name — `..`, `.`, `a:b`, `a..b`, the apostrophe-and-space id, the dash names, `...md.wip`, `...md.frozen`, `HEAD`, empty, `x.lock`, `@`, `@{1}`, `@{-1}`, `@{upstream}`, `.hidden`, `.git`, `a\nb`, tab, backslash, `café-1a2b3c4d`, `don't`, `a"b`, `a$b`, `+x`, `%x`, `#`, `a{`, `x@y`, `1a4b3c4d` and friends — the single difference being `a/b`, which the ticket's own "one path component" rule requires refusing. So nothing is broken; what is wrong is a comment that will send the next reader chasing a repository dependency that does not exist, plus two Go rules that exist only to patch the chosen spelling.

Two acceptable resolutions — pick one, do not leave the comment as is:

1. Use `git check-ref-format --branch <id>` after the path-component check, delete the dash and `HEAD` rules, and let git's own `fatal: '<id>' is not a valid branch name` line be the reason. Matches the ticket's letter and deletes Go rules. Cost: refusal and fatal share exit 128, so "git said no" versus "git could not run" has to be read off git's wording rather than the code.
2. Keep `refs/heads/<id>` — its exit 1 is a clean, silence-shaped "no" that is easy to tell from a real failure, which is a genuinely good reason — but rewrite the comment to say *that*, drop the false repository claim, and say plainly that the dash and `HEAD` rules restate what `--branch` reports and why they are kept anyway (`git worktree add -b <id>` breaks on a leading dash before reaching the ref rules, and on `HEAD` dies with words about HEAD and nothing about the task).

**B. The coder's first "not done, worth a ticket each" item is wrong; do not ticket it.** `orc.ai complete` is not reachable with a hostile id: `completeTaskLocked` refuses at `branchExists` (cmd_complete.go:165-175) before `wtDir` is built (cmd_complete.go:198-202), and `git show-ref --verify --quiet refs/heads/<id>` exits 1 — so `branchExists` answers "no branch" — for `..`, `.`, `a b`, `-x`, `a:b`, `HEAD` and `x.lock` (all measured). A hand-dropped `blocked/...md` gets "ticket .. has no work to merge" and never reaches the dirty check or `git worktree remove`. And anything that *does* exist as a branch is a legal ref name, hence a legal single path component. The only note worth keeping is that `complete`'s safety rests on that branch check.

**C. src/git_test.go:330 and :340 — a dead assertion and a test that stops at the first bad id.** `if got == above` can never fire: the preceding `err == nil` check `t.Fatalf`s, and the `got != ""` check already fails any non-empty return. It reads as the test's headline claim ("the parent was not handed back") while being unreachable — the claim is actually carried by the `err == nil` check. Fold it into that first message or drop it. Related: `t.Fatalf` inside the table loop means a regression reports one id where every other test in this change reports the whole table with `Errorf`+`continue`.

**D. Minor, style/prose, src/git.go:46-76 and 103-116.** The 31-line doc block is within house norms (agent.go has 41, mailbox.go 74), but paragraph one has two `since` clauses in one sentence and a hard wrap that strands `..` at end of line ("an id like .." / "succeed in silence"), which reads as an ellipsis. Paragraph two asserts "git is the authority for the second half rather than a copy of its rules here" four lines above the copy in git.go:86-93; fix together with A. `branchNameOK` bypasses the repo's own `git`/`gitRun` helpers, which is right (`gitRun` prefixes `-C`), but the comment justifies the wrong thing — the deviation that needs a sentence is `gitRun`'s `-C`, not the repository.

**E. Minor, worth a note not a change: `runLogPath` now spawns a git process per call** (agent.go:431). `cmd_watch.go:404` and `:434` call it per history entry as the stream prints, so watching a task with a long history forks git per entry, and a function documented as answering "without touching the filesystem" now depends on git being on PATH. Nothing fails — the watcher needs git anyway and the watch tests are green — but a one-line comment, or checking `w.id` once per watch rather than per entry, would keep the function honest about its cost.

**F. Minor, keep as follow-up.** `%s` on the id means the empty id emits a message starting with a space, and an id containing a newline splits the `log.Printf("agent[%s]: %v", …)` line. `%q` is ruled out by the required phrasing, so the fix belongs at the log site in `runAgent`, as the coder says. The remaining follow-up item — `task.Slug` still accepts a leading dash, so `task new -name=-foo` mints an id a run now refuses — is real and not a regression: such a task never ran before either (git rejects `-b -foo…`), so the guard strictly improves the message.

## 4. Is it written like this codebase

Yes, on the whole. `runAgent`-level test mirrors `TestRunAgentSendsAnUntreeableTaskBack` (same `t.Setenv` HOME/XDG, `t.Chdir`, `loadConfig("")`, `validateAgents`, byte-for-byte ticket check); `safeBuffer` for log capture is the existing convention (cmd_complete_test.go:606, cmd_watch_test.go:26); the `exec.LookPath("git")` skip matches git_test.go's other tests; error text uses `%v` for a non-inspected wrapped error, which the repo does alongside `%w` (15 vs 28 occurrences in non-test files); 127-char error lines are unremarkable here (cmd_complete.go:233 is 174). The three new helpers (`dirNames`, `branchList`, `worktreeRegistrations`) don't duplicate anything existing. Everything the submission cites by line number is at that line number. The suite stays independent of ambient git variables (TestMain's unset at config_test.go:31-33 plus `TestSuitePassesUnderAmbientGitEnv`, both green).

---

# orc.ai (cancel) - 1061381a22bb

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 1061381a22bb
Log: /home/cfrench/src/orc.ai/logs/task-ids-that-are-not-branch-or-path-safe-50cca69f/coder-1061381a22bb.log

---

# coder - 978216b78e6d

## What the change is

A task id is now checked before it is used as a directory name or a branch name, in
both places that use it that way. Five files changed, tree left uncommitted at
`a0c671d`, branch `task-ids-that-are-not-branch-or-path-safe-50cca69f`.

**`src/git.go`**

- `safeTaskID(id) (string, error)` — the guard. Refuses unless the id is one path
  component (`""`, `.`, `..` and anything `filepath.Base` shortens) and is a name git
  will accept as a branch. Two kinds of name are refused in Go before git is asked: a
  leading dash (`git worktree add -b -x` is an option error before git looks at the
  name) and `HEAD` (legal as `refs/heads/HEAD`, and no branch git will name). Every
  refusal is `<id> is not a branch or a path component: <reason>`.
- `branchNameOK(name)` — asks git with `git check-ref-format refs/heads/<name>`, so
  git's rules are not translated into Go. An invalid ref exits 1 in silence, so the
  reason is ours and names the command to read the rule; any other exit is git failing
  to answer and is reported as that, with `firstLine` keeping the fatal and dropping
  the usage list.
- `worktreeFor` — `safeTaskID` is the first statement, ahead of `worktreeRoot`, the
  `filepath.Join`, and the `isDir` early return. That order is the whole point:
  `Join(root, "..")` names the parent of the worktrees root, that directory exists,
  and the early return handed it back as the run's tree to mount at `/work`.

**`src/agent.go`** — `runLogPath` calls `safeTaskID` before its `Join`, so the id a
stranger chose from a mailbox filename cannot walk a log path out of `agent.logDir`.
Docs say what that costs (a git process per call, once per watch look) and why the
other two path parts are not guarded here.

Handback is the existing path: the guard returns an error out of `workSourceFor`, so
`runAgent` fails before a container starts, the ticket goes back to `blocked/`
byte-identical, and the watcher logs the id and the reason. Nothing is created and no
branch is attempted for a refused id.

## Why `refs/heads/<name>` rather than the ticket's `--branch <name>`

Measured on this container's git 2.54.0, both against `--branch`:

| where the process stands | `check-ref-format refs/heads/x` | `check-ref-format --branch x` |
| --- | --- | --- |
| plain temp directory | exit 0 | exit 0 |
| repository, upstream set or not | exit 0 | exit 0 |
| bogus `GIT_DIR` | exit 0 | exit 0 |
| directory whose `.git` pointer does not resolve (what `/work` is inside an agent container), `GIT_DIR` unset | exit 0 | **dies: `fatal: not a git repository: (null)`, exit 128** |
| name `@{-1}`, in a repository whose reflog names a previous branch | exit 1 (refused) | **exit 0, prints `side`** |
| name `@{-1}`, plain directory | exit 1 | exit 1 |

So `--branch` answers about the name *and its surroundings*: a good id is refused
outright where git cannot resolve a repository (every run stops, with a message about
git), and a shorthand is accepted where a reflog happens to resolve it. A refusal has
to mean one thing wherever the watcher stands, since `worktreeFor` runs wherever the
shell was and `runLogPath` wherever the watch loop is.

The accepted shorthand is not a usable answer either. `git worktree add -b @{-1}`
never leaves a branch called `@{-1}`: with the branch it resolved to still present the
add fails saying so, and with that branch deleted the add succeeds and puts the tree
on it — the run commits to a branch no ticket is named for and `complete` later says
the ticket's branch does not exist. Both states are measured in
`TestBranchShorthandIsNeverABranchNamedForTheTask`; branches after both: `main side`,
no `refs/heads/@{-1}`.

**On the earlier review finding that the "not a git repository" claim was
unreproducible.** It is reproducible; the two measurements differed by
`GIT_DIR`. From `/work` with the container's ambient vars removed, `--branch
fix-thing-1a4b3c4d` exits 128 saying `not a git repository: (null)`; with the ambient
`GIT_DIR=/repo.git/worktrees/…` left in place it prints the name and exits 0. The
test builds the state directly (a `.git` file pointing at a nonexistent path) rather
than relying on either environment, and asserts only the property that matters — an
ordinary id is still accepted where git cannot resolve its repository. What `--branch`
does there is logged, so the claim stays visible if a later git changes it.

## Tests (`src/git_test.go`, `src/agent_test.go`, `src/cmd_task_test.go`)

Table `notABranchOrPath`: `..`, `.`, `a:b`, `a..b`, `one agent's run-9d970c36` (space
and apostrophe), `-leading-dash`, `...md.wip`, `...md.frozen`, `HEAD`, `@{-1}`,
`@{upstream}`, `a/b`, `""`, each with the reason. Valid ids (`fix-thing-1a4b3c4d`,
`a_b-C7`, `don't-1a2b3c4d`) come back unchanged — git accepts an apostrophe and exec
passes it without a shell, so refusing it would be wrong; the apostrophe id in the
table is refused for its space.

- `TestSafeTaskID` — every table id refused, empty value beside the error, message
  contains `<id> is not a branch or a path component` plus a reason; valid ids round-trip.
- `TestFirstLineKeepsGitSFirstLine` — the fatal, never the option list.
- `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` — real repository, worktrees
  root under a directory holding a decoy file: error and empty path for every id, the
  root never created, the parent's entries unchanged, no worktree registered.
- `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged` — same tree, branch and log
  path as before the guard.
- `TestResolveStillReadsATaskThatNoRunCanTake` — reading a ticket and running it stay
  different acts; the resolver is not loosened.
- `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands` — same verdict for every id
  in a plain directory, in a repository with a reflog, and under a `GIT_DIR` pointing
  at nothing, with pins so it cannot pass by answering everything the same way.
- `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository` — a good id is accepted,
  `..` still refused, where git cannot resolve its own `.git` pointer.
- `TestSafeTaskIDSaysWhatTheBranchFlagSays` — over ~30 one-component names,
  `safeTaskID` refuses exactly when `git check-ref-format --branch` refuses, asked
  outside any repository (the test checks the directory holds no repository first).
  This is what keeps the dash and `HEAD` rules from drifting into a copy of git's rules.
- `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` — every table id refused
  before the `Join`, log directory not created, its parent's entries unchanged, valid
  id's path unchanged, unset `logDir` still "" with no error.
- `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` — end to end: a hand-dropped
  `...md` in the active mailbox resolves, and the run stops on the id. Ticket back in
  `blocked/` with its bytes, log line names the id and reason, worktrees root absent,
  decoy directory unchanged, log tree untouched, repository still holds only `main`.

## Verification that the tests bite (mutation, in a scratch copy)

- Guard removed from `worktreeFor`: `worktreeFor("..")` returns the parent of the
  worktrees root; the end-to-end test fails.
- Guard removed from `runLogPath`: `..` yields a log path above `agent.logDir`.
- Only the spelling switched to `--branch` (dash/`HEAD` rules left in):
  `TestSafeTaskID`, `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands`,
  `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository` and
  `TestSafeTaskIDSaysWhatTheBranchFlagSays` all fail — valid ids refused with
  "not a git repository", and `@{-1}` accepted inside a repository.

## Gates, run from `/work/src`

`go build ./...` ok, `go vet ./...` ok, `gofmt -l .` silent, `go test -count=1 ./...`
ok (71s), `go test -race ./...` ok. Nothing untracked; no commits made.

## Not done, and worth a look later

- `task.Slug` still accepts a leading dash, so `orc.ai task new -name=-foo` can mint
  an id that a run now refuses at the guard. The fix belongs in `Slug` (or in the
  run of that command), not in loosening the guard; left alone as outside this ticket.
- An id containing a newline would break the formatting of the very log line meant to
  report the refusal. git refuses such a name, so it is refused — only the message
  wraps. Reporting could quote the id.
- `runLogPath` now forks git once per watch look (~1/s while watching). The comment
  says so; hoisting the check to once per watched task is a change to `watch`, not to
  the rule, and was left out.
- `orc.ai complete` was checked rather than changed: `completeTaskLocked` refuses
  earlier via `branchExists`, so a hand-dropped hostile `blocked/` id never reaches
  `wtDir`, the dirty checks or `git worktree remove`.

---

# review - b52c790fa84d

## Verdict

**Take it as it stands.** The guard is right, it sits where the ticket said it had to sit, and the tests bite — I reproduced the bug by deleting each of the two calls and watched the tests report it. Six findings remain and none of them is functional: three sentences of documentation that say more than the measurements support, one duplicated test helper, one test-premise asymmetry, and a documented cost. Fix the sentences (A and B below) before the next person reads them as licence to change the rule; none of them blocks the merge.

This is also the first review of this diff to deliver: the two earlier review runs were cancelled and timed out. The previous reviewer's finding A ("the reason for not using `--branch` is false") is now resolved — see the verification below — and their finding B (that `orc.ai complete` needed a follow-up ticket) was withdrawn by the coder and is wrong, which I confirm independently.

## What I ran

`/work` is a read-only mount (`mount`: `/dev/mapper/... on /work type ext4 (ro,relatime)`; `touch .wtest` → `Read-only file system`), so no formatter or mutation could land here. From `src/`: `go build ./...` OK, `go vet ./...` OK, `gofmt -l .` silent, `go test -count=1 ./...` ok (71.5s, all three packages), `go test -race -count=1 ./...` ok (72.9s). That is the whole gate AGENTS.md lists — there is no CI config, Makefile, golangci config, and no staticcheck/golangci-lint/gofumpt in the image. Note `go test` ran with the container's ambient `GIT_DIR=/repo.git/worktrees/...` and `GIT_WORK_TREE=/work` in place, so the suite passed under ambient git variables, as AGENTS.md requires (`TestSuitePassesUnderAmbientGitEnv`, git_test.go:826, is in that run).

All mutation and git-experiment work was done on a copy at `/tmp/mut` (and scratch dirs), never in `/work`. One `edit` call carrying `/work/src/git.go` reported success and did write nothing: the diff hash is unchanged and the dash rule is still at git.go:102. Final `/work`: `git diff | sha256sum` = `fab2196f2b69bf3e3b9973164f444b0e8bf13713e04d8a8809dc0990b263536b`, `git status --porcelain` the same five modified files, nothing untracked, `src/go.mod`/`go.sum` untouched. Container git is 2.54.0, go 1.26.10.

## 1. Acceptance criteria, one at a time

| criterion | result |
| --- | --- |
| Refused before any directory is joined and before `worktreeFor`'s `isDir` early return | **Pass.** `safeTaskID` is the first statement of `worktreeFor` (git.go:215), ahead of `worktreeRoot` (:220), `filepath.Join` (:224) and `isDir` (:225). Mutation-proved: with that call deleted, `worktreeFor("..")` returns `"<tmp>/002"` — the parent of the worktrees root — with `nil` error, the ticket's bug verbatim. |
| Rule is one path component, not `.`/`..`, plus a name `git check-ref-format --branch` accepts, git as authority not a Go copy | **Pass.** The accepted set is exactly "one component ∧ `--branch` accepts": my own sweep and the added `TestSafeTaskIDSaysWhatTheBranchFlagSays` both agree on every one-component name tested. The two Go rules (`-…`, `HEAD`) are the only hand-written part, they match `--branch`'s verdict, and deleting them makes that drift test fail on `-x`, `--x`, `-`, `--`, `HEAD`, `-leading-dash` — so they cannot silently grow. git is still the authority for the general case; the comment's phrasing of this is finding B. |
| Ticket back to `blocked/` on the existing failure path; the entry a person reads names the id and the reason | **Pass.** `workSourceFor` fails → `log.Printf("agent[%s]: %v", id, err)` → `moveTask` to blocked (agent.go:63-70, the path the ticket names as existing). End-to-end: `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` asserts the log line `.. is not a branch or a path component`, the ticket in `blocked/...md` byte-identical, gone from `active/`. Actual messages I read out of a sweep: `.. is not a branch or a path component: it is not one directory name`, `a:b …: git check-ref-format does not accept it as refs/heads/a:b`, `-x …: git would read a name beginning with a dash as an option`, `HEAD …: git will not name a branch HEAD`. Caveat, pre-existing and shared with `TestRunAgentSendsAnUntreeableTaskBack`: a pre-container failure annotates nothing on the ticket and writes no history entry — the reason lives in the `serve` process log only. The ticket said "the existing failure path", so this is in spec; git.go:82-83 ("the ticket itself is moved unchanged, as on every failure that happens before a container starts") states it correctly. |
| No directory created, no branch attempted for a refused id | **Pass.** `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` asserts the worktrees root absent, the parent's `ReadDir` identical, `branch --list` still only `main`, `worktree list` still only the main checkout. Under mutation these are exactly the assertions that fire (`…/002 changed: before [someone-elses-project.txt], after [someone-elses-project.txt wt]`, `branches = "a/b main"`). |
| `runLogPath` cannot be talked into writing outside `agent.logDir` | **Pass.** Guard at agent.go:440 before the `Join` at :443; `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` covers all thirteen table ids and asserts the log dir was not created and its parent unchanged. Mutation: with the call deleted, `runLogPath("..")` = `"<above-logdir>/coder-<run>.log"` and `a/b` two components deep, eleven failures reported at once. Order preserved: unset `agent.logDir` still answers `("", nil)` first, a bad run id still gives its own error. |
| A resolving-but-unrunnable id is refused for a run and still resolves | **Pass.** `TestResolveStillReadsATaskThatNoRunCanTake` asserts both halves on `one agent's run-9d970c36`. The resolver is untouched (not in the diff), and `runAgent` takes the id from `task.Stem(taskPath)` (agent.go:59), so a hand-written front-matter `id:` is not a second door. |
| Table covers `..`, `.`, `a:b`, `a..b`, a space, an apostrophe, a leading dash, `...md.wip`, `...md.frozen`, and a plain id that works | **Pass.** `notABranchOrPath` (git_test.go:242-256) has all of them plus `HEAD`, `@{-1}`, `@{upstream}`, `a/b`, empty, each with a `why` that is checked. The apostrophe is covered twice over — refused inside the space-and-apostrophe id, and accepted as `don't-1a2b3c4d` — with the reason recorded in the table comment; git agrees (my sweep: `don't-1a2b3c4d` accepted, `worktree add -b` succeeds). |
| Nothing else changes for a valid id | **Pass.** `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged`: same tree path, branch actually created, README from the repository's tree, same log path. My sweep confirms the accepted set still works against real git: `fix-thing-1a4b3c4d`, `a_b-C7`, `don't-1a2b3c4d`, `café-1a2b3c4d`, `a_b`, `+x`, `%x`, `#`, `a{`, `x@y`, `@`, `head`, `refs`, `0`, a 200-char name — all `worktree add -b` OK. |

Diff scope is exactly `src/git.go`, `src/agent.go` + three test files. Nothing unrelated touched; `os/exec`, `errors`, `fmt` were already imported in git.go; tests add `slices`, `log`, `os/exec`, `task`.

## 2. Does it bite — my own mutations, on the copy

- Guard deleted from `worktreeFor`: `worktreeFor("..")` = the parent, `nil`; `a/b` and `""` also return paths; a worktrees root gets created; a branch `a/b` gets made; the end-to-end test fails because the ticket never reaches `blocked/`.
- Guard deleted from `runLogPath`: eleven refusals turn into eleven paths, including one above the log directory.
- Only the spelling switched to `--branch`, dash/HEAD rules kept: `TestSafeTaskID`, `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands` (`@{-1}` accepted inside a repository with a reflog), `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository` (good id refused with `fatal: not a git repository: (null)`), and `TestSafeTaskIDSaysWhatTheBranchFlagSays` all fail. Which of those four fail depends on whether the suite's cwd resolves as a git pointer — from `/work/src` all four do, from a copy without the `.git` pointer two do. The coder's claim of four is right for where they ran it.
- Dash and `HEAD` rules deleted, spelling kept: `TestSafeTaskIDSaysWhatTheBranchFlagSays` fails on exactly the six dash/HEAD names, plus `TestSafeTaskID`, `TestRunLogPathRefuses…` and `TestWorktreeForRefuses…`.

Independent measurements backing the design choice, all reproduced (git 2.54.0, clean env):

- `check-ref-format refs/heads/x` exits 0 in a plain directory, in a repository, under a `GIT_DIR` pointing at nothing, and in a directory whose `.git` pointer does not resolve; an invalid name is exit 1 in silence. So the exit-1-vs-else logic in `branchNameOK` is sound, and the guard never needs a repository.
- `check-ref-format --branch x` exits 0 in a plain directory, **128 `not a git repository: (null)`** in a directory whose `.git` pointer does not resolve, and **0 printing `side`** for `@{-1}` in a repository whose reflog names a previous branch, where `refs/heads/@{-1}` exits 1.
- `git worktree add <dir> -b '@{-1}'` in that repository: fails `a branch named 'side' already exists` while `side` exists, and **succeeds and puts the worktree on `side`** once `side` is deleted, with no `refs/heads/@{-1}` in either state. That is the "commits to a branch no ticket is named for" hazard, real and reproducible, and it is why `--branch` is the wrong command here. `TestBranchShorthandIsNeverABranchNamedForTheTask` exercises both states (I read its log lines: both branches reached, invariant held).

## 3. What is wrong, in the order to fix it

**A. src/git.go:128-137 — `branchNameOK`'s reason two overstates, and contradicts the coder's own measurement table.** "Two: `--branch` needs a repository to answer about an ordinary name at all" is false: in a plain directory with no repository anywhere above it, `--branch fix-thing-1a4b3c4d` exits 0 and prints the name (measured here; the coder's own table in this submission says "plain temp directory … exit 0" for `--branch`). What is true, and is in the next sentence, is that it dies with exit 128 `not a git repository: (null)` where the process stands in a directory whose own `.git` pointer does not resolve — the `/work`-inside-a-container shape. Rewrite that one sentence to name the actual state rather than "at all", and leave the rest: reason one (`@{-1}` resolves to a branch nobody named) is the load-bearing reason and it is accurate, as is the closing paragraph about why a reader who tries `--branch` in a shell gets a plain answer.

**B. src/git.go:68-71 — the paragraph justifying the two Go rules contradicts itself, and the wrong half is the claim to keep.** "kept because it copies no verdict of git's" is refuted four words later by "both are names `git check-ref-format --branch` refuses": git's refname rules forbid a leading `-` and `--branch` refuses `HEAD`, so these two rules restate git's verdict deliberately. What actually keeps them out of the "copy of its rules in Go" the ticket ruled out is narrower and worth saying: they are the only two names where the spelling used here and the ticket's spelling disagree; the dash is about argv, not ref syntax (`git worktree add -b -x` is an option error before git looks at the name — I measured `unknown switch` and a usage dump for `-leading-dash`); and the drift test pins the agreement name by name so they cannot grow. Say that instead. Same paragraph, second problem: line 68 ends with the orphan "That is a" and the wrap is uneven — rewrap the paragraph (house wrap in this file is ~78-88; the current max comment width, 91, is unchanged from before this diff and matches agent.go/config.go, so only this one break is off).

**C. src/git_test.go:713-727 — `worktreeRegistrations` is a third copy of a block that already exists twice in the same file.** git_test.go:131-137 and :151-157 do the identical `git worktree list` + `strings.Fields(line)[0]` parse inline. Adding the helper is right; folding those two sites onto it is two lines each, same file, no behaviour change. Left alone, the file now has three ways to ask one question and the helper will look like the odd one out.

**D. src/git_test.go:553-582 — the comparison in `TestSafeTaskIDSaysWhatTheBranchFlagSays` is not symmetric in the way its doc claims.** `branchFlagSays` runs with `cmd.Dir` = a temp directory (checked for holding no repository), while `safeTaskID` is asked from the test process's cwd, which is the package directory — a real worktree on the host, and a directory whose git pointer does not resolve inside an agent container. Harmless precisely because `refs/heads/<name>` is cwd-independent (that is `branchNameOK`'s claim), but the doc's "asked outside a repository" describes one side only, and the asymmetry is what makes this test's mutation behaviour cwd-dependent (finding 2 above: four failures from `/work/src`, two from a copy without `.git`). One sentence — "the flag asked outside any repository, the guard as the run asks it" — removes the confusion for whoever next breaks it. (`branchFlagSays` inheriting the process env rather than using `gitEnv()` is fine: TestMain has already dropped the three, and production `branchNameOK` inherits too, so the test measures what the run does.)

**E. Cost, documented but with one premise that does not hold for `watch`.** `runLogPath` now forks git per call. Verified accurate as described: `cmd_watch.go:255` ticks at 1s, every look ends in `w.heartbeat(path)` (:354), heartbeat asks for the log path at :434 before the beat gate at :448, and `finish` asks again per history entry at :404 — so one git process per second per watched run. Two notes the comment does not carry: `cmd_watch.go` calls no git anywhere today, so this is the first git dependency in that command's path, and the doc's "a host that needs git anyway" is a statement about the host, not about `watch`; and when git is missing or fails to answer, `runLogPath` now returns an error where it returned a path, so `watch` prints `log not recorded (…)` for a perfectly good task and heartbeat goes silent. Both are acceptable, and the fix is where the comment says it is (`watch` checking `w.id` once and passing the answer down), so this is a note, not a change request.

**F. Follow-ups the coder lists — I checked each, and agree with all of them.**
- `task.Slug` still accepts a leading dash (`Slug("-foo")` returns `-foo`; only all-`-`/`_` names are refused by the `strings.Trim(name,"-_") == ""` test at task/naming.go:157), so `task new -name=-foo` mints `-foo-<hex>` that a run now refuses at the guard. **Not a regression**: mutation D shows the old failure for such a name — `git worktree add … -b -leading-dash` dying in git's option parser. Tightening `Slug` is the clean end and is a separate ticket.
- An id containing a newline is refused (git refuses it) but the message spans lines and breaks the single `log.Printf("agent[%s]: %v", id, err)` at agent.go:65 — my sweep's line for `"a\nb"` reads `guard REFUSED (a`. The fix is at that log site, as the coder says; `%q` there would collide with the required verbatim phrasing.
- `orc.ai complete` correctly **not** ticketed, and the previous reviewer was right against the first submission: `completeTaskLocked` refuses at `branchExists` (cmd_complete.go:165-175) before `wtDir` is built (:198-202), and `show-ref --verify --quiet refs/heads/<id>` exits 1 for the hostile ids, so a hand-dropped `blocked/...md` gets "ticket .. has no work to merge". One sentence recording that `complete`'s safety rests on that ordering is worth having, nothing more.
- Not worth a ticket, worth knowing: an id that names an existing branch — a hand-dropped `main.md` — passes `safeTaskID` and dies inside `git worktree add dir main` ("already checked out"). Pre-existing, unchanged by this diff, and git's message does name the id.

## 4. Written the way this code is written

Yes. `runAgent`-level test mirrors `TestRunAgentSendsAnUntreeableTaskBack` (`t.Setenv` HOME/XDG, `t.Chdir`, `loadConfig("")`, `validateAgents`, byte-for-byte ticket check), `safeBuffer` is the existing log-capture convention, the `exec.LookPath("git")` skip matches the rest of git_test.go, `%v` for a non-inspected wrapped error is used alongside `%w` elsewhere here, and the new error/comment line widths are within file norms (git.go comment max unchanged at 91; longest added non-test line 127, and agent.go already has 330). The doc-block lengths are house-typical. Every line number the coder cites is at that number, including "gitRun takes the repository it points `-C` at" (git.go:299-305), which is the right thing to justify when bypassing the helper. `moveTask` derives its destination name from the source file's own base (mailbox.go:799-815), so the handback for a `..` id cannot itself escape — the end-to-end test confirms it lands at `blocked/...md`. The one style blemish beyond A/B/C is the orphaned "That is a" wrap.

---

# orc.ai (cancel) - 5b96acb18dc8

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 5b96acb18dc8
Log: /home/cfrench/src/orc.ai/logs/task-ids-that-are-not-branch-or-path-safe-50cca69f/coder-5b96acb18dc8.log

---

# coder - a0be06e3bb88

## What the change is

A task id is used on the host as one directory name and one branch name. It is now checked for both, once, before it is joined into anything.

**`src/git.go`**
- `safeTaskID(id) (string, error)` (git.go:95) — the rule: one path component (`id == ""`, `"."`, `".."` or `filepath.Base(id) != id` refused), then a name git accepts as a branch. Every refusal reads `<id> is not a branch or a path component: <reason>`, and the id is never returned beside the error.
- `branchNameOK(name)` (git.go:168) — asks `git check-ref-format refs/heads/<name>` instead of re-implementing git's ref rules. Exit 0 is yes; exit 1 with no words is git's plain no; anything else is reported as git failing to answer, not as git refusing (`firstLine`, git.go:187, keeps git's `fatal:` and drops its usage list).
- `worktreeFor` (git.go:218) calls `safeTaskID` as its first statement — ahead of `worktreeRoot`, ahead of `filepath.Join(root, id)`, and ahead of the `isDir` early return that used to answer from the filesystem.

**`src/agent.go`**
- `runLogPath` (agent.go:434) calls `safeTaskID` before the `Join`, so the id cannot write a log outside `agent.logDir`. `workSourceFor` needs no separate check; it goes through `worktreeFor`.

**`src/cmd_complete.go`** — comment only, recording where `complete`'s protection comes from (the `branchExists` that runs before `wtDir` names the id under the worktrees root).

Refusal path is the existing one: `workSourceFor` error → `log.Printf("agent[%s]: %v", id, err)` → `moveTask(taskPath, cfg.Mailbox.Blocked, exts)` (agent.go:62-69). No new failure route, and the ticket's own bytes travel unchanged, as on every failure before a container starts.

Measured log lines (real, from `runAgent`):

```
agent[..]: .. is not a branch or a path component: it is not one directory name
agent[one agent's run-9d970c36]: one agent's run-9d970c36 is not a branch or a path component: git check-ref-format does not accept it as refs/heads/one agent's run-9d970c36
agent[-leading-dash]: -leading-dash is not a branch or a path component: git would read a name beginning with a dash as an option
```

## Against each acceptance criterion

| criterion | where |
| --- | --- |
| bad id stops before any directory is joined and before `worktreeFor`'s `isDir` | git.go:222; `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath` |
| one path component, not `.`/`..`, git-accepted branch name | `safeTaskID`; git half delegated to `check-ref-format` |
| ticket back to `blocked/`, entry names id and reason | existing path in `runAgent`; `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch` asserts the log line, the file in `blocked/` with its bytes, and its absence from `active/` |
| no directory made, no branch attempted | same test: the worktrees root is never created, its parent's entry list is unchanged (a "do not mount me" file sits there), `branches == main`, one worktree registration |
| `runLogPath` cannot escape `agent.logDir` | agent.go:442; `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` |
| resolves but cannot run (`one agent's run-9d970c36`) | `TestResolveStillReadsATaskThatNoRunCanTake`: `task.Resolve` still returns it, `safeTaskID` refuses it |
| the table | `notABranchOrPath` (git_test.go:226): `..`, `.`, `a:b`, `a..b`, `one agent's run-9d970c36` (space and apostrophe), `-leading-dash`, `...md.wip`, `...md.frozen`, `HEAD`, `@{-1}`, `@{upstream}`, `a/b`, `""` — run through `safeTaskID`, `worktreeFor` and `runLogPath`. A bare apostrophe is **accepted** (`don't-1a2b3c4d`): git allows it, and the table says so rather than pretending otherwise |
| nothing else changes for a valid id | `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged`: same tree path, branch created as before, tree content checked out, same log path |

New tests: `TestSafeTaskID`, `TestFirstLineKeepsGitSFirstLine`, `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath`, `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged`, `TestResolveStillReadsATaskThatNoRunCanTake`, `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands`, `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository`, `TestSafeTaskIDSaysWhatTheBranchFlagSays`, `TestBranchShorthandIsNeverABranchNamedForTheTask`, `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent`, `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch`.

## Why `refs/heads/<name>` and not the literal `--branch` (git 2.54.0, measured)

`--branch` moves with the directory it is asked in, so it cannot be the authority for a run:

| state | `--branch <name>` | `refs/heads/<name>` |
| --- | --- | --- |
| plain directory, `x` | 0 | 0 |
| repo whose reflog names `side`, `@{-1}` | **0, prints `side`** | 1 |
| plain directory, `@{-1}` | 128 refused | 1 |
| where the process's own `.git` pointer does not resolve (the shape of `/work` in an agent container), GIT_DIR unset, `fix-thing-1a4b3c4d` | **128 `fatal: not a git repository: (null)`** | 0 |
| bogus `GIT_DIR` exported | 0 | 0 |

A guard on `--branch` would refuse every id standing where the pointer does not resolve, and would let `@{-1}` through standing in a repository — and `git worktree add -b @{-1}` never leaves a branch called `@{-1}`: measured both states, with the resolved branch present the add fails saying it exists, with it deleted the add succeeds and puts the tree on `side`. Neither is a name a run can use, since `worktreeFor`, the next run and `complete` all key on the id.

Two names are therefore refused in Go before git is asked: a leading dash and `HEAD`, exactly the two on which `--branch` refuses and `refs/heads/<name>` accepts (measured: `refs/heads/-x`, `--x`, `-`, `--`, `HEAD` all exit 0). `TestSafeTaskIDSaysWhatTheBranchFlagSays` compares the guard against `--branch` name by name (35 names, outside any repository) so that pair cannot grow into a copy of git's rules.

## Gates and bite evidence

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (nothing), `go test -count=1 ./...` — all clean (`github.com/CalebFrench` 71.0s, `docker`, `task`). `go test -race` clean for all three packages. `TestSuitePassesUnderAmbientGitEnv` covers the ambient `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` rule and passes.

Mutations, run in a scratch copy of `src/` (nothing in `/work` was mutated):

- **guard removed from `worktreeFor`** → `worktreeFor("..") = <parent of the worktrees root>, <nil>` — the exact mount the ticket names — and the run really made `wt`, a branch `a/b` and a worktree registration; the end-to-end test then fails because the ticket never reaches `blocked/`.
- **guard removed from `runLogPath`** → `..` yields `<above the log directory>/coder-<run>.log`, and every table id is accepted.
- **dash and HEAD rules deleted** → `TestSafeTaskID` and `TestSafeTaskIDSaysWhatTheBranchFlagSays` fail on exactly `-x`, `--x`, `-`, `--`, `HEAD`, `-leading-dash`.
- **spelling switched to `--branch`** → `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository` fails (a good id refused, reason `git could not check it … not a git repository: (null)`) and `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands` fails on `@{-1>` being accepted inside a repository with a reflog and refused in a plain directory.

## What this run added

The tree already carried the implementation and tests; the previous run was cancelled before submitting. I verified the whole thing against git and the resolver and corrected two comments that claimed more than the measurements support:

- `src/git.go` said `-x, --x, - and --` "all die" as option errors. Measured `git worktree add -b`: `-x` → `unknown switch 'x'`, `--x` → `unknown option 'x'`, but `-` → `fatal: '-' is not a valid branch name` and `--` → `fatal: 'HEAD' is not a valid branch name`. The comment now says what each does.
- `src/cmd_complete.go` said a dropped `...md` "is stopped earlier still, by the resolver refusing `..`". Measured through `completeTask` with a real repository and mailbox: ref `..` is refused by the resolver (`no task matches ".."`), but the file's own name `...md` and the pattern `*` both resolve to id `..`, and it is the branch check that stops them (`ticket .. has no work to merge: branch .. does not exist; its work was never committed`). Also confirmed such a branch cannot exist at all: `git update-ref refs/heads/..` and `refs/heads/a:b` are refused with "refusing to update ref with bad name", so `branchExists` is a real guard rather than a lucky one.

## Not done, and follow-ups

- **`--branch` is not used literally**, as explained above; the deviation is measured, documented at `branchNameOK`, and pinned by three tests.
- **`runLogPath` now forks git per call.** `watch` looks at a task once a second and asks for the log path before its beat gate, so a watched run costs one git process per second for one verdict about the same id, plus one per history entry at finish. This is `runLogPath`'s first dependency on git, and a git that will not answer now reaches `watch` as an error where a path used to come back. Documented in agent.go; the cheap fix is for `watch` to check `w.id` once and pass the verdict down, which is a change to `watch`, not to the rule.
- **The ticket file itself gets no note**, as on every failure before a container starts; the reason lives in the serve/watch log line, which is the entry that names the id and the reason.
- **An id carrying a newline** could break the `agent[<id>]:` log prefix. The refusal stays (the path is still safe); quoting belongs at the log site.
- **`task.Slug` still accepts a leading dash**, so `task new` can mint `-x-1a2b3c4d`, which `safeTaskID` then refuses for a run. Such a ticket runs no more than it did before (the old code died inside `git worktree add` with `unknown switch`), but the front door should refuse it; out of scope for this ticket.
- **An id that names an existing branch** (a hand-dropped `main.md`) passes the rule and dies later inside `git worktree add` — no directory is made, and the ticket goes back to `blocked/`.
- The tree is left uncommitted, as instructed: six modified files, 868 insertions, 31 deletions, on `a0c671d`.

---

# review - 0e8db1235f4e

## Verdict

**Take it as it stands.** The guard does what the ticket asked, sits where the ticket said it had to sit, and the tests bite — I reproduced the ticket's bug twice by deleting each guard call in a copy and watched the suite report it. Five things remain, all of them sentences in comments rather than behaviour, and I would merge with the sentences fixed either before or immediately after. Every finding the previous review raised (A–F) is resolved in this revision, and I checked each resolution rather than trusting the submission.

`/work` is a read-only mount (`/dev/mapper/... on /work type ext4 (ro,relatime)`; `touch .wtest` → `Read-only file system`), so no formatter or mutation could land here. All mutation and scratch-test work was done on a copy at `/tmp/rev/src` and in throwaway repositories under `/tmp`. Final `/work`: `git diff | sha256sum` = `9ebbebe3a6444c317cc9d7ab3c853d0b647946e3917c3cf3abbf1a86e7e86e96`, `git status --porcelain` the same six modified files (`src/git.go`, `src/agent.go`, `src/cmd_complete.go`, `git_test.go`, `agent_test.go`, `cmd_task_test.go`), nothing untracked, no `.wtest`, `go.mod`/`go.sum` untouched.

## 1. What I ran

From `src/`, on the tree as handed: `go build ./...` OK, `go vet ./...` OK, `gofmt -l .` silent, `go test -count=1 ./...` ok (`github.com/CalebFrench` 71.6s, `docker`, `task`), `go test -race -count=1 ./...` ok (72.8s). That is the whole gate AGENTS.md lists; there is no CI config, Makefile, golangci config, and no staticcheck/gofumpt in the image. The suite ran with the container's ambient `GIT_DIR=/repo.git/worktrees/…` and `GIT_WORK_TREE=/work` in place, so it passes under ambient git variables as AGENTS.md requires. Container git is 2.54.0, go 1.26.10. I also ran the eleven new tests with `-v`: all run, none skips, and two of them log the measurements they exist to pin (see below).

## 2. Acceptance criteria, one at a time

| criterion | result |
| --- | --- |
| Refused before any directory is joined, and before `worktreeFor`'s `isDir` early return | **Pass.** `safeTaskID` is the first statement of `worktreeFor` (git.go:221), ahead of `worktreeRoot`, the `filepath.Join` (git.go:230) and `isDir` (git.go:231). Mutation-proved below. |
| Rule is one path component, not `.`/`..`, plus a name `git check-ref-format --branch` accepts, git as authority not a copy of its rules | **Pass.** I ran my own sweep of ~55 one-component names — including ones the added drift test does not list (`-f`, `-d`, `-a`, `--list`, `-f-1a2b3c4d`, `HEAD.lock`, `.git`, `...`, `~`, `^`, `@{0}`, `@{-2}`, `/`, `//`, `a/`, `./a`, tab, newline, 200-char) — comparing `safeTaskID` against `git check-ref-format --branch` asked outside a repository: **zero disagreements**. The accepted set is exactly that conjunction. The two Go rules (dash, `HEAD`) are the only hand-written part and are the only names where the two spellings disagree — measured here: `refs/heads/-x`, `refs/heads/--`, `refs/heads/-`, `refs/heads/HEAD` all exit 0 while `--branch` refuses all four. |
| Ticket back to `blocked/` on the existing failure path; the entry a person reads names the id and says why | **Pass.** `workSourceFor` error → `log.Printf("agent[%s]: %v", id, err)` → `moveTask` to blocked (agent.go:63-70, the path the ticket names). End-to-end test asserts the line `.. is not a branch or a path component`, the ticket in `blocked/…md` byte-identical, gone from `active/`. Real message shapes I read out of a sweep: `.. … : it is not one directory name`, `a:b … : git check-ref-format does not accept it as refs/heads/a:b`, `-leading-dash … : git would read a name beginning with a dash as an option`. Caveat, pre-existing and shared with `TestRunAgentSendsAnUntreeableTaskBack`: `appendResults` runs only on the timeout/cancel/no-submit paths (agent.go:305/316/323), so nothing is annotated on the ticket itself — the reason lives in the `serve` log line. That is what "the existing failure path" means, and git.go:82-83 states it correctly, so it is in spec; if a person wants the reason *in* the ticket that is a separate change to the handback. |
| No directory created, no branch attempted for a refused id | **Pass.** Root absent, parent's `ReadDir` identical, `branch --list` still only `main`, one worktree registration. Under mutation these are exactly the assertions that fire. |
| `runLogPath` cannot be talked into writing outside `agent.logDir` | **Pass.** Guard at agent.go:442 before the `Join` at :445; all thirteen table ids covered; unset `agent.logDir` still answers `("", nil)` first and a bad run id still gives its own error, so both existing behaviours are intact. |
| A resolving-but-unrunnable id is refused for a run yet still resolves; resolver not loosened | **Pass.** `TestResolveStillReadsATaskThatNoRunCanTake` (git_test.go:394) asserts both halves on `one agent's run-9d970c36`. The resolver is not in the diff, and `runAgent` takes the id from `task.Stem(taskPath)` (agent.go:59), so a hand-written front-matter `id:` is not a second door. |
| Table covers `..`, `.`, `a:b`, `a..b`, a space, an apostrophe, a leading dash, `...md.wip`, `...md.frozen`, and a plain id that works | **Pass.** `notABranchOrPath` (git_test.go:226) has all of them plus `HEAD`, `@{-1}`, `@{upstream}`, `a/b`, empty, each with a checked `why`. The apostrophe is covered twice: refused inside the space-and-apostrophe id, accepted as `don't-1a2b3c4d` — I confirmed git takes `refs/heads/don't-1a2b3c4d` and that a `worktree add -b` of it succeeds. |
| Nothing else changes for a valid id | **Pass.** `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged`: same tree path, branch really created, README from the repository's tree, same log path. Also checked against reality: the host's own branches (`main`, `remove-a-task-1997cc5f`, `status-shows-the-mailbox-at-a-glance-18281fba`) are all still accepted, so no existing ticket is newly refused. |

Scope: the only non-test, non-guard change is a seven-line comment in `cmd_complete.go` (behaviour untouched) and folding two pre-existing inline `git worktree list` parses onto the new helper in `git_test.go`. Both were asked for by the previous review.

## 3. Does it bite — my own mutations, on the copy

- **Guard deleted from `worktreeFor`:** `worktreeFor("..") = "<…>/002", <nil>` — the parent of the worktrees root handed back as `/work`, the ticket's bug verbatim; `a/b` and `""` also return paths; the run then really creates the `wt` root, a branch `a/b`, and a worktree registration (`/tmp/…/002/wt/a/b`), and the parent's entries go from `[someone-elses-project.txt]` to `[someone-elses-project.txt wt]`. The end-to-end `runAgent` test fails because the ticket never reaches `blocked/`.
- **Guard deleted from `runLogPath`:** thirteen refusals become thirteen paths, `..` giving `<parent of logs>/coder-<run>.log` — above the log directory — and `a/b` two components deep, all reported at once.

Both claims in the submission reproduce.

## 4. Independent checks of the design decision and of `complete`

- `git check-ref-format refs/heads/x` exits 0 with **no output** in a plain directory and in a directory whose `.git` pointer does not resolve; an invalid name is **exit 1 with no output** (measured for `..`, `a:b`, `a\tb`). So `branchNameOK`'s "the plain no is silent" logic is sound and the guard needs no repository.
- Reproduced reason two from where I stand: `/work` here is a container checkout whose `.git` names a host path, and `git check-ref-format --branch fix-thing-1a4b3c4d` **exits 128 `fatal: not a git repository: (null)`** with `GIT_DIR` unset, and exits 0 with the ambient `GIT_DIR` exported. The test `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository` logs exactly that, and `TestBranchShorthandIsNeverABranchNamedForTheTask` logs `--branch @{-1}`: yes(`side`) in a repository with a reflog, refused in a plain directory — i.e. the two premises the guard deviates on are visibly measured, not asserted.
- `complete` verified by running it in the copy against a hand-dropped `blocked/…md`: `resolveOne("..")` → refused by the resolver; `resolveOne("...md")` and `resolveOne("*")` → **id `..`**; `completeTaskLocked` with either → `ticket .. has no work to merge: branch .. does not exist`, worktrees root never created, branches still only `main`, ticket left in `blocked/`. `branchExists` answers false for `..`, `.`, `a b`, `-x`, `a:b`, `HEAD`, `x.lock`, `@{-1}`, `a/b`. So the new comment at cmd_complete.go:165-174 is accurate, and `complete` still needs no guard of its own.
- `cmd_watch.go` contains no other git call (only `github.com/…` import paths), so agent.go's "The watch asked nothing of git before this" is true.
- Nothing else joins an unvalidated id into a path: the only sites are agent.go:445 (guarded), git.go:230 (guarded), cmd_complete.go:208 (behind `branchExists`), cmd_task.go:411 (behind `task.Slug`, whose character class excludes dots so it cannot mint a leading-dot id — I checked; its only gap remains the leading dash).

## 5. What is wrong, in the order to fix it

**A. src/git.go:64-67 — the enumeration of what a leading dash does is wrong for the cases that are git's own options.** The sentence reads "`git worktree add -b -x` dies on an unknown switch before git looks at the name, which is the end of every `-<letter>` id, and only a bare - or -- gets git's own 'not a valid branch name'". Measured against real `git worktree add -b <name>`: `-x` → `error: unknown switch 'x'`; `--x` → `error: unknown option 'x'`; `-leading-dash` → `unknown switch 'e'`; `-f-1a2b3c4d` → `unknown option '1a2b3c4d'`; `-` → `fatal: '-' is not a valid branch name`; `--` → `fatal: 'HEAD' is not a valid branch name` — **but also** `-f` → `fatal: 'HEAD' is not a valid branch name`, `-d` → `error: branch 'HEAD' not found`, `-a` → `fatal: the -a, and -r, options to 'git branch' do not take a branch name`, `--list` → `fatal: invalid reference: --list`. So a dash id whose letters are `git branch` options is read as those options and dies about `HEAD`, exactly like `--`; "only a bare - or --" is false, and it is the one sentence in the paragraph that the previous run rewrote specifically to match measurements. Right shape: *every* dash id dies before the ref rules, but not always as an unknown switch — one that spells a `git branch` option is consumed as that option and dies saying `HEAD` (`-f`, `-d`, `--`), which is the same useless message about the wrong noun. The refusal itself is correct and I would not change it.

**B. src/git.go:83-84 — the paragraph names two commands that do not exist.** "Reading such a ticket stays possible - list shows it, `id` prints it, and a person can move it out of the way". There is no `orc.ai list` and no `orc.ai id`: the verbs are serve / task new / task send / task cancel / approve / complete / watch / help (main.go:21-29, cmd_task.go:93-103), and the `task` package exports `Resolve`/`Suggest`, not a lister. Right shape: *every command that names a task resolves a full id or a `*` pattern through `resolveOne`, so `complete`, `watch` and `task cancel` still reach such a ticket; only a run refuses it.* This paragraph is the one carrying the "resolves but cannot run" criterion, so it is the sentence a later reader will act on.

**C. src/agent.go:428 — the cost count is one call too high.** "…plus one per history entry when it finishes." `runLogPath` is called from `finish` (cmd_watch.go:404), and `finish` is called from exactly two places, both once per watch: cmd_watch.go:169 (a task already back in blocked when the watch starts) and cmd_watch.go:377 (the entry for the run being followed). It is one more call per watch, not per entry. The once-per-second figure is right — `eval` on a 1s ticker reaches `evalRunning`, whose last statement is `w.heartbeat(path)` (cmd_watch.go:354), and heartbeat asks for the path before its beat gate — so only the second half of the sentence needs changing. This number came from the previous review and was copied in; it is wrong there, not here.

**D. src/git.go:175-179 — `branchNameOK` can dress a git that never answered as a git that refused.** The branch is `words != "" && exit.ExitCode() != 1`: a git killed by a signal (or any non-1 exit with empty combined output) falls through to `git check-ref-format does not accept it as refs/heads/<id>`, attributing to git a verdict it never gave — a refusal nobody can act on, which is the failure class the ticket is about. Testing the code first fixes it: `exit.ExitCode() == 1` → the plain "does not accept"; anything else → "git could not check it", quoting git's first line when there is one. Rare in practice and it errs safe (it refuses rather than mounting), so it is a nit and not a blocker.

**E. src/git_test.go:548 — the group comment overstates its own list.** "Names git takes either way, so the comparison cannot pass by every name landing on the same answer" heads a group that contains `x.lock`, `.hidden`, `ref@{20200101}`, ``a\b``, `a\tb` — all five are refused by **both** spellings (measured). The anti-triviality point still holds, because the same group also has `head`, `@`, `+x`, `%x`, `#`, `a{`, `x@y`, `"a\"b"`, `a$b`, and the three valid ids, all accepted by both. Say "names where the two spellings agree, whichever way they come down" and the comment matches the table.

## 6. Notes for the next agent, not changes

- Scope: the ticket's "nothing else changes" is satisfied; the `cmd_complete.go` comment is outside the ticket's files but is documentation only, it was asked for, and I verified it is true. If a reviewer wants it trimmed to one sentence, that is taste.
- `runLogPath`'s error path at agent.go:215-219 logs and returns without `moveTask`. In theory a new git dependency there could strand a valid task in flight instead of handing it back; in practice `workSourceFor` has already shelled out to git successfully by that point, so it is unreachable. Worth knowing, not worth changing here.
- Follow-ups already recorded by the coder and unchanged by me: `task.Slug` still accepts a leading dash (`Slug("-foo")` → `-foo`), so `task new -name=-foo` mints an id the guard now refuses — not a regression, since such a name died inside `git worktree add` before; an id carrying a newline splits the single `log.Printf("agent[%s]: %v", …)` line (git refuses such names, so only the message wraps); and an id naming an existing branch (`main.md` dropped by hand) passes the shape rule and dies later in `git worktree add`, or, if that branch is not checked out anywhere, gets that branch's tree — the guard checks shape, not ownership.

---

# commit - b7e81be933f5

## Result

Committed the task's work and brought the branch onto main. **One commit, `a2c3970`, sitting on main's tip `d0d73ae`. Gate passed before the rebase and passed after it**, so the rebase changed nothing about the work. No rebase left in progress, tree clean.

## 1. What was staged

`git status --porcelain` showed six modified files and nothing untracked, ignored or stray:

```
src/agent.go  src/agent_test.go  src/cmd_complete.go
src/cmd_task_test.go  src/git.go  src/git_test.go
```

All six are this task's work (2 source, 1 comment-only, 3 test files; 867 insertions, 31 deletions). I checked `git status --porcelain --ignored` too — no build output, scratch file or editor leftover anywhere, so nothing was excluded and nothing extra was added. The tree matched the diff the last review approved, byte for byte (`git diff | sha256sum` = `9ebbebe3a6444c317cc9d7ab3c853d0b647946e3917c3cf3abbf1a86e7e86e96`), so this is the reviewed change going in, not a drifted one.

## 2. The commit

`Refuse a task id that cannot be a directory name or a branch name` — one commit on the branch (`acf5bf3` at the time). The message states the two doors (the unchecked `...md` → `..` stem that made `worktreeFor`'s `isDir` hand back the parent of the worktrees root as `/work`), the rule (`safeTaskID`: one path component plus a git-accepted branch name), why git rather than a Go translation and why `refs/heads/<name>` rather than `--branch`, the two names refused in Go ahead of git, both call sites, the comment-only `cmd_complete.go` note, the unchanged handback to `blocked/`, and the table.

## 3. Gate on the commit before anything moved

From `src/`, the four AGENTS.md lists:

| check | result |
| --- | --- |
| `go build ./...` | OK (rc 0) |
| `go vet ./...` | OK (rc 0) |
| `gofmt -l .` | silent |
| `go test -count=1 ./...` | ok — `github.com/CalebFrench` 71.8s, `docker` 0.002s, `task` 0.007s |

**Baseline: passed.** The build started with an empty module cache and downloaded dependencies; it wrote nothing to the tree — `git status` was clean immediately after, and `src/go.mod`/`src/go.sum` are still identical to main's. Nothing needed `go mod tidy` or `go get`, so no file-rewriting command was required.

## 4. The rebase

Main had moved while the branch sat uncommitted: it held 12 commits the branch lacked (`8679c37` … `d0d73ae`), so `HEAD` was not on main's tip.

`git rebase main` **applied the single commit cleanly — no conflicts.** The only file both sides touched is `src/cmd_task_test.go`, and they landed in different regions. Verified both sides survive rather than trusting the clean exit:

- mine: `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent` present at `src/cmd_task_test.go:157`;
- main's: `TestUndraftTask` present.

I also confirmed the replay carried the identical change. The overall patch hash differs (`9ebbebe…` before, `e5b2ed4…` after) purely because diff *context* changed where main edited the file; comparing added and removed lines with context stripped gives an exact match — `diff` reports every `+`/`-` line identical. Same six files, same 867/31.

No conflict had to be resolved, so nothing was dropped and `--ours`/`--theirs` were never needed.

## 5. Gate on the rebased tree — the diagnosis

| | before rebase (`acf5bf3` on `a0c671d`) | after rebase (`a2c3970` on `d0d73ae`) |
| --- | --- | --- |
| `go build ./...` | OK | OK |
| `go vet ./...` | OK | OK |
| `gofmt -l .` | silent | silent |
| `go test -count=1 ./...` | ok (71.8s) | ok (70.6s) |

**Passed before, passed after: done.** The rebase broke nothing, and nothing was already broken.

Beyond the required gate I also ran:

- `go test -race -count=1 ./...` — ok, all three packages (72.8s).
- The 11 new tests by name with `-v`: **all run, none skips** — `TestSafeTaskID`, `TestFirstLineKeepsGitSFirstLine`, `TestWorktreeForRefusesAnIDThatIsNotABranchOrAPath`, `TestWorktreeForAndRunLogPathForAValidIDAreUnchanged`, `TestResolveStillReadsATaskThatNoRunCanTake`, `TestSafeTaskIDAnswersTheSameWhereverTheWatcherStands`, `TestSafeTaskIDAnswersWhereGitCannotResolveItsRepository`, `TestSafeTaskIDSaysWhatTheBranchFlagSays`, `TestBranchShorthandIsNeverABranchNamedForTheTask`, `TestRunLogPathRefusesATaskIDThatIsNotAPathComponent`, `TestRunAgentRefusesAHandDroppedIDThatIsNoBranch`.
- `TestSuitePassesUnderAmbientGitEnv` in the same run (36s, PASS), which is AGENTS.md's rule that the suite not depend on the container's exported `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE`. It holds after the rebase.

## 6. Where it ended

```
a2c3970 Refuse a task id that cannot be a directory name or a branch name
d0d73ae Give the decision a ceiling, and refuse a budget over it
b3f0263 Send the stages under their own names again
```

`git merge-base --is-ancestor main HEAD` exits 0; `git rev-list --count main..HEAD` is **1**. Main was still `d0d73ae` when I re-checked at the end, so no second rebase was needed. Branch `task-ids-that-are-not-branch-or-path-safe-50cca69f`, `git status` clean, no `.orig`/`.rej`/`.BASE`/`.REMOTE` leftovers, no `.wtest`, `go.mod`/`go.sum` untouched. Nothing pushed, no history before this run rewritten.

## 7. For the next agent

- **Nothing was changed beyond the commit and the rebase.** My scope was that and nothing else, so I did not touch code, tests or comments — including the review findings below.
- The last review (`0e8db1235f4e`) said **take it as it stands** and listed five open items, all sentences rather than behaviour, none blocking. They are now in history at these lines and are a follow-up commit's business, not this one's:
  - **A** `src/git.go:66` — "only a bare - or -- gets git's own 'not a valid branch name'" is too narrow: an id whose letters spell a `git branch` option (`-f`, `-d`, `-a`, `--list`) is consumed as that option and dies saying `HEAD`. Refusal correct, sentence not.
  - **B** `src/git.go:83` — "list shows it, `id` prints it" names two verbs that do not exist; the true statement is that every command naming a task resolves through `resolveOne`, so `complete`, `watch` and `task cancel` still reach such a ticket and only a run refuses it. This is the paragraph carrying the "resolves but cannot run" criterion, so it is the one most worth correcting.
  - **C** `src/agent.go:428` — "one per history entry when it finishes" is one call too high; `finish` is reached once per watch, so it is one more call per watch, not per entry.
  - **D** `src/git.go:177` — `words != "" && exit.ExitCode() != 1` lets a git killed by a signal be reported as a git that refused. Rare, errs safe (refuses rather than mounts).
  - **E** `src/git_test.go:548` — the group comment overstates its own list; five names in it are refused by both spellings.
- Also unchanged, as recorded earlier: `task.Slug` still accepts a leading dash, an id carrying a newline can split the `log.Printf("agent[%s]: %v", …)` line, and an id naming an existing branch (`main.md` dropped by hand) passes the shape rule and dies later in `git worktree add`. None is a regression from this commit.
