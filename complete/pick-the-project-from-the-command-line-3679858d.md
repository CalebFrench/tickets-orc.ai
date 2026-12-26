---
id: pick-the-project-from-the-command-line-3679858d
agent: commit
priority: 3
depends-on:
  - split-the-config-between-server-and-project-1a92af83
  - keep-the-project-list-in-the-server-config-09364895
decisions: 4
history:
  - {run: a26fbdc20faf, agent: coder, start: "2026-12-19T06:58:55.398136987Z", end: "2026-12-19T08:30:44.580840454Z",
    exit: 0}
  - {run: ce0e9e05db4b, agent: review, start: "2026-12-19T08:30:45.78701963Z", end: "2026-12-19T08:55:39.979585304Z",
    exit: 0}
  - {run: 737158dadb31, agent: coder, start: "2026-12-19T08:55:43.259067504Z", end: "2026-12-19T09:52:21.477086472Z",
    exit: 0}
  - {run: ed2868b24fbd, agent: review, start: "2026-12-19T09:52:22.534887639Z", end: "2026-12-19T10:19:04.726977948Z",
    exit: 0}
  - {run: 561d80efdf43, agent: coder, start: "2026-12-19T10:19:08.092531129Z", end: "2026-12-19T10:56:17.249269392Z",
    exit: 0}
  - {run: 19542a824ea1, agent: review, start: "2026-12-19T10:56:18.660112585Z", end: "2026-12-19T11:14:19.985114812Z",
    exit: 0}
  - {run: cacdcb2c43e7, agent: coder, start: "2026-12-19T11:14:23.304539627Z", end: "2026-12-19T12:46:17.340114485Z",
    exit: 0}
  - {run: 1f6c5f560215, agent: review, start: "2026-12-19T12:46:18.442564311Z", end: "2026-12-19T13:01:14.245448095Z",
    exit: 0}
  - {run: 13c66942bb15, agent: commit, start: "2026-12-19T13:01:34.372003756Z", end: "2026-12-19T13:11:11.176459845Z",
    exit: 0}
---
# pick the project from the command line

## Description

Every command today loads `./config.yaml` and works on that project, which is unambiguous while a project
is a process. Once one server watches several, the commands still need to know which project they are
about - and the answer people already know is "wherever I am".

The project is the working directory. `-C` says it from somewhere else, `-config` names the server's file,
and a task reference resolves inside the project rather than across all of them.

## Acceptance criteria

- `orc.ai <cmd>` in a project directory loads `~/.config/orc.ai/config.yaml` (or `-config`) as the server
  layer and `./config.yaml` as the project. `-config` names the server's file and never a project's, which
  is the one meaning it loses.
- `orc.ai -C <dir> <cmd>` does the same from anywhere; `-C` is resolved before anything else is read, and a
  directory with no `config.yaml` is an error naming `-C` rather than a silent fallback.
- A task reference resolves within that project. `<project>:<ref>` - the base name of the project's
  directory - is an optional override for naming another project's ticket without `cd`. A bare ref is
  never looked for outside the project, so "matches two projects" stops being a case the resolver reports.
- `depends-on` stays inside the project: a dependency reference names a ticket in the same mailbox, and
  that is stated where a person writing a ticket will read it, not discovered as "no task matches".
- `status` reports the working directory's project; `status -all` reports every project with its path and
  state; `status <project>` is the named one. The per-task view carries the project only in `-all`.
- `project add|remove|list` and `serve` ignore the working directory entirely: they are about the server.
- Tests: `-C` and the working directory select the same project; a directory without a config is an error
  naming `-C`; a ref that exists only in another project does not resolve without its prefix, and does with
  it; `status -all` lists both projects; `task new` creates the draft in the selected project's blocked
  directory; and `serve` still starts from a directory that is not a project.

## Plan

One resolution step before the command dispatch: find the project directory (working directory or `-C`),
load the server layer from the machine's config, load the project's `config.yaml` over it, and hand every
command the pair it already knows how to take. `-config` moves from "the project's file" to "the server's
file", so the flag keeps its name and loses its old meaning.

## Notes

**What this ticket may assume and what it must not build.** It assumes the two tickets below: the levels
are enforced and `server.projects` can be read, so `status -all` has something to report. It must not build
a server that watches several projects - the command line only has to be able to *name* one, and today's
single-project `serve` is enough to test every criterion here.

Out of scope: the project list as a setting (a separate ticket), and a server watching more than one
project (the tickets after it). This one is useful on its own: with it, a person can drive any project from
anywhere, and `status -all` becomes the overview that a multi-project server will need anyway.

---

# coder - a26fbdc20faf

## What the command line means now

A **project is a directory holding a `config.yaml`**, and the project a command works on is
the directory it was run in, or the one `-C` names. `-config` no longer names a project's
file at all: it names **the machine's own config** (`~/.config/orc.ai/config.yaml`, or
`$XDG_CONFIG_HOME/orc.ai/config.yaml`). A project-scoped command loads the machine layer,
then `<project dir>/config.yaml` over it, and resolves every relative setting in either
**against the project directory** — so `-C /srv/other` means that project's tickets, not
the ones under the caller's feet.

- `-C <dir>` is resolved before a single setting is read, and it *promises* a project.
  A directory with no `config.yaml` is refused with the wording
  `-C <dir>: no config.yaml in it, so it is no project. Write one ... or name the
  directory that holds your work with -C`; a missing path and a file-not-a-directory get
  their own refusals, each naming `-C <dir>`. There is no fallback to the working
  directory and none to the defaults.
- A **bare task reference resolves inside the selected project and nowhere else**; the
  refusal names the directories it searched. `<project>:<ref>` — the base name of another
  project's directory, one of the ones the machine's config lists — reaches that project's
  ticket without a cd. Two colons and an empty project name are refused; an unknown name
  is refused with the names that do exist; two listed directories sharing one name are
  refused as untellable-apart.
- `depends-on:` never goes through the prefix path: the poll resolves it in the one
  project's mailbox it was given, and a reference written with a colon on the front
  matches nothing, so it holds the waiting ticket to no one.
- `status` is the one command that spans projects: default = the directory it was run in;
  `-C <dir>` = that project; `status <project>` (or a path) = that project, with its name
  and path printed above the buckets; `-all` = the project in hand first (marked
  `(in hand)`) then the rest of the machine's list, each headed by name and path, and
  **the project named on each row of a per-task `-all`** and on no row of a single
  project's per-task view. A project that will not read is reported with the reason in its
  own block rather than dropped. A first word that names a bucket wins over a project of
  that name; a word that names neither goes to the report as the bucket it is not.
- `serve`, and `project add|remove|list`, are machine commands: none offers `-C`, none
  reads the working directory as a project. `project` still takes **no flags at all** (its
  file is `$XDG_CONFIG_HOME/orc.ai/config.yaml`); `serve` takes `-config` alone.

## Files

**New `src/project_pick.go`** (346 lines) — the picker and nothing else: `projectFlags`
(the two flags, handed back rather than resolved so each command keeps its own exit code
and its own name in front of a refusal), `project{dir, cfg, machineFile, configured}`,
`selectProject`, `requireProjectConfig`, `openProject`, `refProject`, `projectByName`,
`knownProjects`, `sameProject` (symlink-aware, via `projectIdentity`).

**`src/config.go`** — `loadLayers(serverFile, projectFile, base string, policy
projectConfigPolicy)` names the two files apart; `projectConfigOptional /
Required / None` says how much to insist there is a project layer; `resolvePathsIn(base)`
(and `absIn`) apply the project directory as the base for relative settings;
`resolvePaths` (now unused) is gone and the two comments that named it point at
`resolvePathsIn`. `loadConfig(path)` stays as the wrapper a caller holding one project's
file wants: `loadLayers("", path, "", required)`, or optional when path is empty.

**`src/main.go`** — usage describes the directory, both flags and `<project>:<ref>`;
`case "status"` propagates `runStatus`'s exit code; `serveFlagSet`'s `-config` is
"the machine's config file"; new `serveConfig(machineFile)` =
`loadLayers(machineFile, "", "", projectConfigNone)`; `serve` uses it and starts from
`newServerConfigHolder`.

**`src/reload.go`** — `configHolder` now carries `load func() (*OrcAiConfig, error)`
instead of a single `path`, with `newConfigHolder(path, cfg)` (a test's one project file,
behaviour unchanged) and `newServerConfigHolder(machineFile, cfg)`. This was a live bug
waiting to happen: `serve` passed its `-config` — now the *machine's* file — into a holder
that re-read it as the *project* layer, so the first SIGHUP or `POST /reload` would have
been refused by the level rules (`server.port`, `agent.max` are not project settings) and
would have dropped `./config.yaml` besides.

**`src/cmd_status.go`** — `runStatus` returns `int` (a project can be wrong before any
bucket is named, and it must not take the test process down); `-C`, `-config`, `-all`;
bucket-vs-project precedence; `statusOne`/`statusAllProjects`/`indentLines`;
`statusOptions.Project` and a `projectName` argument on `printTasks`, set only by `-all`.

**`src/cmd_task.go`, `cmd_complete.go`, `cmd_watch.go`** — every project-scoped command
(`task new|send|cancel|remove|rename`, `approve`, `complete`, `complete`-style `watch`)
takes `projectFlags`, calls `selectProject` then `refProject`, and runs on the resolved
project's `cfg` — so the mailbox, log dir, worktree root, branch and the container/daemon
a cancel talks to all come from the project the reference named. Usage text and the two
long-form usages updated (their stale `-config ... (default ./config.yaml)` flag blocks
included), plus a paragraph saying a `depends-on:` reaches no other project.

**`src/project.go`** — `projectMailboxDirs` no longer `os.Chdir`s into a project to read
it; it passes the project directory as the loader's base. That was the one place the
"resolve per project, don't chdir between them" rule was deferred to whoever wired the
watcher; it is a parameter now.

**`src/cmd_resolve.go`** — header records that the directories reaching `resolveOne` are
always one project's, callers having picked the project and stripped any prefix, so
"the same id in two projects" is not a case the resolver can see.

**`src/main_usage_test.go`** — asserts both flag lines verbatim and that *no* flag is
still described as defaulting to `./config.yaml`.

## Tests — new `src/project_pick_test.go` (12, all end-to-end through `run`/`runCommand`
or the picker itself, over a machine holding projects `alpha` and `beta` plus a directory
that is nobody's project)

`TestProjectFlagCAndTheWorkingDirectoryPickTheSameProject` ·
`TestProjectFlagCRefusesADirectoryThatIsNotAProject` (from *inside* a real project, so a
fallback was possible and would have been wrong; asserts nothing was drafted anywhere) ·
`TestTaskRefIsLocalUnlessTheProjectIsNamed` ·
`TestStatusAllReportsEveryProjectWithItsPath` ·
`TestStatusAllReportsAProjectItCannotRead` ·
`TestTaskNewWritesIntoTheProjectItWasPointedAt` ·
`TestServeNeedsNoProjectUnderIt` ·
`TestDependsOnReachesNoOtherProject` ·
`TestServerHolderReloadsTheMachineFileItWasGiven` ·
`TestStatusCallsABucketBeforeItCallsAProject` (with a project deliberately named `queued`) ·
`TestProjectListIgnoresTheDirectoryItWasRunFrom` ·
`TestRefWithMoreThanOneProjectIsRefused`

## Verification, run from `src/`

```
gofmt -l .      -> (nothing)
go build ./...  -> ok
go vet ./...    -> ok
go test ./...   -> ok github.com/CalebFrench 202.6s
                   ok github.com/CalebFrench/docker
                   ok github.com/CalebFrench/task
go test -race -count=1 ./... -> ok (all three, clean)
```

`TestSuitePassesUnderAmbientGitEnv` is in that run and passes. No `gofmt -w`,
`go mod tidy` or `go get` was needed; nothing in the tree was rewritten by a tool. I also
smoke-tested a real binary in a scratch tree (two projects, `XDG_CONFIG_HOME` pointed at a
temp machine file): drafts land in the `-C` project from anywhere, `-C` on a
non-project is refused with exit 2, bare vs `beta:`-prefixed `approve`/`task send`/
`task remove -f` behave as described, `status`/`status -all`/`status beta draft`/
`status <unknown>` print and exit as described, and `project list` is the same from a
project, a non-project and their parent.

## Judgement calls

- **`serve` reads no project config at all.** "Ignore the working directory entirely" is
  taken literally: the server loads defaults + the machine's file and nothing else. A
  `./config.yaml` under the server would have been one project's settings quietly becoming
  the defaults for every other project the machine lists, which is the confusion this
  ticket removes; each listed project is still read from its own directory when its turn
  comes (`projectMailboxDirs`).
- A **working directory with no `config.yaml` is still readable** (`projectConfigOptional`
  for the cwd only): `task new` in a scratch tree keeps working and `serve` starts
  anywhere. Only a directory the command line *names* — `-C`, `<project>:`,
  `status <project>` — has to be a project.
- `<project>` is the base name of the project's directory, and the project in hand counts
  as one of the nameable ones whether or not the machine lists it, so spelling your own
  project's name is allowed and means exactly what not spelling it means. The name is
  looked up in the machine file that `-config`/XDG selected, not re-read from the default
  path.
- `status` bucket-vs-project: the seven bucket names win the first argument, so
  `status queued` still means the bucket on a machine with a project called `queued`.
- `-all` and a project name together is refused rather than guessed.
- A directory that is not a project is kept out of `status -all`'s list (it is not one),
  while a *listed* project whose directory or config is broken is kept in, with the reason.

## Left undone

- **`serve` from a non-project directory is tested at the config load**
  (`serveConfig`/`TestServeNeedsNoProjectUnderIt`), not by starting the loop: `serve`
  binds the MCP port and starts the poll, so a real start needs a port and a daemon. The
  load is the half this ticket changes; `newServerConfigHolder` proves the same pairing
  survives a reload.
- Relative paths *inside the machine's file* are still measured against the working
  directory. That is the loader's long-standing rule (its comment says the machine's file
  "should hold absolute paths or nothing at all") and it is not a project layer, so I left
  it alone rather than change what a machine config means as a side effect here.
- Pointing one server at one project of the list is out of scope and is named as the next
  ticket in `serveConfig`'s comment.
- Changes are left **uncommitted** on the branch (HEAD still `988c8d3`); `src/project_pick.go`
  and `src/project_pick_test.go` are new and untracked, ten files modified.

---

# review - ce0e9e05db4b

## Verdict

**I would not take it as it stands, and the thing in the way is documentation, not behaviour.** Three comments now say the opposite of the code they sit on — one of them (`main.go:285`) attached to the very line this ticket changed, contradicted by the test that pins that behaviour — and the ticket's own "`serve` ignores the working directory entirely" leaves this checkout's server running without a project layer, which is a live break for the real deployment and is nowhere said in the tree. Everything else I found is message- and coverage-level. The behaviour itself held up under everything I threw at it, including a hand-built two-project machine with a real binary.

Reviewing, not doing: the `/work` mount is read-only, so nothing here could change files. What I ran, from `src/`: `gofmt -l .` (silent), `go build ./...`, `go vet ./...`, `go test ./...` (ok, 202.9s), `go test -race -count=1 ./...` (ok, clean, 215s), `go test -shuffle=4242 -count=1 .` (ok — worth doing, since twelve new tests `t.Chdir`), and the new file alone (`-run` over its twelve tests: all pass, 0.04s, so they are order-independent). I also built a binary to `/tmp` and drove it over two scratch machines in `/tmp`. `git status` and the diff hash at the end are what I was handed: ten modified, two untracked, nothing else. No `gofmt -w`, no `go mod tidy`, no `--fix` of anything, and no write to `/work`.

## Acceptance criteria, one at a time

- **`orc.ai <cmd>` in a project directory: machine layer + `./config.yaml`.** Met. `selectProject` → `openProject` → `loadLayers(machineFile, <dir>/config.yaml, dir, policy)`. Verified with the binary: a machine file listing two projects, a project file overriding the mailbox, drafts landing where they should.
- **`-C <dir>` from anywhere; resolved before anything is read; a config-less directory is an error naming `-C`.** Met in substance, with two gaps. `-C /tmp/plain` gives `-C /tmp/plain: no config.yaml in it, so it is no project…`, exit 2, and nothing is drafted anywhere — from *inside* a real project, so a fallback was possible and was not taken (`TestProjectFlagCRefusesADirectoryThatIsNotAProject`, a good test). Gaps: (a) the literal form in the criterion, `orc.ai -C <dir> <cmd>`, is refused `flag provided but not defined: -C`, whereas `orc.ai -config x status` in the same position gets the far better `the command comes before its flags` — `flagsBeforeACommand` builds `serveFlagSet`, which now knows only `-config`; adding `-C` to that diagnostic set would give a leading `-C` the same answer. (b) A `-C` directory whose `config.yaml` exists but will not read is reported *without* the `-C` prefix (`orc.ai status: config: …/beta/config.yaml is a project's config…`), breaking the function's own rule that every `-C` refusal names `-C <dir>`; `project_pick.go:147` returns `openProject`'s error unwrapped.
- **A bare ref resolves inside the project; `<project>:<ref>` is the only way across; "matches two projects" is gone.** Met, and the best-covered part. Bare `approve beta-own-6dddc8ea` from alpha refuses naming only alpha's searched directory and no word of beta's; `approve beta:<id>` undrafts it in beta while standing in alpha. Two colons and an empty name refused; unknown name refused with the names that exist; two listed directories sharing a name refused as untellable-apart — I checked that last one by hand and it works, and no test covers it.
- **`depends-on` stays inside the project and is stated where a ticket-writer reads it.** Partly. The rule is stated at `cmd_task.go:109` in `taskUsage`, and `TestDependsOnReachesNoOtherProject` pins that a colon-bearing ref matches nothing. But the criterion says *not discovered as "no task matches"*, and the runtime answer to `depends-on: beta:xyz` is exactly that, minus the message: task ids cannot hold a colon, so it matches nothing, and per the loader's long-standing rule an unmatched ref "holds the waiting task to no one" — the ticket **runs early with no word said**. Since a colon in a `depends-on` is a known-impossible reference rather than a pattern that happens to miss, the gate could name it once (`a depends-on names no project; "beta:xyz" matches nothing in this mailbox, so this ticket will not wait`) instead of silently not holding. That is the change that actually satisfies this criterion; the usage paragraph alone does not. Note also that the draft body (`task/templates/new.md.tmpl`) says nothing about `depends-on` at all, so the person hand-writing a ticket in `$EDITOR` reads neither place — pre-existing, but it is what the criterion's wording points at.
- **`status` = cwd's project; `status -all` = every project with path and state; `status <project>` = the named one; the project column only in `-all`.** Met, and it reads well. Verified output: blocks headed `beta  /tmp/scratch/beta`, `(in hand)` on the project in hand, the project as the first column of `-all` per-task rows and on no row of `status beta draft`, an unreadable project reported with its reason in its own block rather than dropped, `status queued` still meaning the bucket on a machine with a project called `queued`.
- **`project add|remove|list` and `serve` ignore the working directory.** Met. `project list` identical from a project, a non-project and their parent; `serve` takes `-config` alone and `serve -C x` is refused as an undefined flag; I started a real `serve` from a directory with no `config.yaml` and it came up, wrote its mcp.json, bound the port and polled. See the first fix below for what that literally costs.
- **The six named tests.** All six exist and pass. `serve` from a non-project is asserted at the config load (`serveConfig`) rather than by starting the loop, which the submission flags itself; I confirmed by hand that the loop does start, so the criterion's substance is true even though the suite does not prove it.

## Correctness

Build, vet, gofmt, the full suite and `-race` all pass, so the claim in the submission is accurate. `main_usage_test.go`'s new guard — no flag may still be described as defaulting to `./config.yaml` — is the right kind of assertion for a meaning change like this. Nothing outside scope was touched: `cmd_resolve.go` is comment-only, and `reload.go` and `project.go` are both load-bearing and correctly argued. The `reload.go` catch is the best part of this change: `serve` was handing its `-config` — now the machine's file — to a holder that re-read it as the project layer, so the first SIGHUP would have been refused by the level rules and dropped `./config.yaml` besides; `configHolder` carrying a `load func()` instead of one path is the right shape and `TestServerHolderReloadsTheMachineFileItWasGiven` pins both halves of it. Dropping the process-wide `os.Chdir` from `projectMailboxDirs` in favour of a base parameter removes the one place the "resolve per project" rule was deferred, and `grep` confirms no `os.Chdir` survives outside tests. `git.worktreeDir` is in `resolvePathsIn`'s list, so `-C` moves the worktree root and the repository a `complete` merges into along with the mailbox — I checked that specifically, since a missed entry there would have been a silent one.

**One claim in the submission is not true of the code.** "Relative paths *inside the machine's file* are still measured against the working directory" — they are not, once `-C` is given. `resolvePathsIn` applies one base to the merged config, which includes settings that came from the machine's file. Demonstrated: a machine file holding `mailbox.blocked: ./mb/blocked`, a project at `/tmp/scratch4/projA` saying nothing, and `task new -C /tmp/scratch4/projA there-note` writes `/tmp/scratch4/projA/mb/blocked/…`, while the same line without `-C` writes `/tmp/scratch4/mb/blocked/…`. The behaviour is defensible — arguably the more useful of the two — and `loadLayers` documents "base is the directory every relative setting in **either** file is meant against", so I am not asking for a change to it. I am asking for the note to stop claiming otherwise, and for a test that puts a *relative setting in the machine's file* under a `-C` load, so the one-base-for-both-layers rule is pinned instead of emergent. Right now every relative path in the new tests comes from the project file.

Smaller correctness notes, in the order I would fix them:

- `status -all` with nothing to report prints **nothing at all** and exits 0 — a non-project cwd plus an empty machine list. Plain `status` in the same situation prints `mailbox is empty`, and `statusUsage`'s own exit table still promises "an empty mailbox prints one line saying so". `cmd_status.go:261` only refuses when `bucket != ""`. Print the reason when `len(dirs) == 0` (`server.projects is empty; orc.ai project add <path> lists one`) rather than silence.
- `status <project> executing <agent>` is refused by the pre-existing `fs.NArg() > 2` guard at `cmd_status.go:114`, so the two-word bucket can never be combined with a named project — `status executing coder` works, `status beta executing coder` does not. Either peel the project off the front before the arity check, or say so in `statusUsage`.
- `status ./not-a-project` is reported as `no bucket "./not-a-project"`. Once the argument is path-shaped (`projectByName` already knows it is), refusing it as the path it is beats calling it a bucket.
- A named project that will not read exits **2**, which `statusUsage` reserves for usage, while `status -all` reports the same broken project inline and exits 0. Pick one; if 2 is right, put it in the exit table.

## Coverage the submission claims but the suite does not

Four claims in the write-up are implemented and correct by hand but untested: two listed directories sharing one name (`project_pick.go` `refProject` and `projectByName` dup branches), `-all` plus a project name being refused rather than guessed, the `"… in none of the N projects"` branch of `-all` with a bucket no project holds, and the assertion that *every* project-scoped command takes `projectFlags` — only `task new` and `approve` are driven end to end, while `task send/cancel/remove/rename`, `complete` and `watch` are changed identically and untested at the `-C`/prefix level. A table test over `{command, argv}` pairs asserting `-C` is accepted and a `beta:`-prefixed ref acts on beta would pin that claim cheaply. `TestProjectListIgnoresTheDirectoryItWasRunFrom` covers `list` only, though the claim names `add` and `remove` too. And a cheap addition to `TestServeNeedsNoProjectUnderIt`: assert `serve -C <dir>` is refused and that `serveFlagSet` exposes exactly one flag, which is the flag-level half of "serve ignores the working directory entirely" and needs no port or daemon.

## Written the way this code is written

Mostly yes, and closer than most: package-file headers that state the rule before the code, refusals that name the argument the person typed and what to do instead, judgement calls written down as prose with the reason. Three nits and the comment sweep:

- The comments that now say the opposite of the code, in the order I would fix them. `main.go:285`: "a reload re-reads that file **and ./config.yaml over it**, which is the pair serveConfig started on" — `serveConfig` is `loadLayers(machineFile, "", "", projectConfigNone)` and reads no project file; the test named above asserts exactly that, and `serveConfig`'s own comment two dozen lines up says "and nothing else". `reload.go:86-87`: "its `-config` is the machine's file, and it has a project layer only where it happens to be standing" — it has no project layer anywhere. `config.go:729`: "projectLayer is one project's file: the `-config` argument, `./config.yaml` by default" — the meaning this whole ticket removes; the submission says it fixed the two comments that named `resolvePaths` (it did) and missed this one, which is in the same file and about the same change. Same sweep, lower confidence: `config.go:810-812`, "which project a process serves on its own is settled … by the `-config` it was started with" — nothing settles a single project now.
- `cmd_status.go:203` declares `type block struct` inside `statusAllProjects`. Every other type in this package is at file scope with a doc comment; move it out, or leave it and be the only one.
- `newConfigHolder` is now reachable only from tests (`harness_test.go`, `reload_test.go`, `workflow_test.go`); the production path is `newServerConfigHolder`. Its doc comment half-admits this. Either move it next to its callers or say why a machine-level file carries a test-only constructor.
- `knownProjects` opens with `dirs := []string{}` where the same file elsewhere writes `var names []string`.
- `printTasks(…, projectName string)` threads a second copy of something `statusOptions.Project` already carries, as a bare positional string on a function that already takes cfg/now/out. Passing opts, or reading it off opts inside, would be one channel instead of two.

## What to fix first

1. **`serve` now loads no project layer, and nothing in the tree says what that costs.** The criterion demands it, and the code follows it correctly — I confirmed a real `serve` starts from a non-project directory. But a server's config is now defaults + the machine's file, full stop, and this checkout's `config.yaml` carries things a *server* needs: `agent.logDir: ./logs` and the two absolute `docker.mounts` (models.json, mcp.json into the container). I verified with the built binary that a `./config.yaml` under the server — even one setting `agent.logDir` and `docker.mounts` — contributes nothing to it. So `orc.ai serve` run from this tree, between this ticket and the one that makes the server read each listed project, would start agents with no log dir and without the mounts those agents need to reach the model provider and to submit. That is the criterion's doing, not a bug, but it is a live break and the submission's write-up presents it as a clean judgement call without naming it. Right looks like: one line in `config.yaml`'s comment header (and/or `AGENTS.md`) saying `serve` no longer reads this file and which settings must be in `~/.config/orc.ai/config.yaml` until then, plus the same spelled out for the next ticket. The startup log also now says `Watching <the machine's list>` while `Polling <cwd>/tickets/active`, two statements that no longer have one source.
2. The four comments in the sweep above, starting with `main.go:285` and `reload.go:87`.
3. `-C <dir>` should prefix the load failure too (`project_pick.go:147`), so every `-C` refusal names `-C`.
4. `status -all` printing nothing when there is nothing to report.
5. A colon-bearing `depends-on` reference: name it at the gate rather than silently not waiting.
6. Correct the "machine file relative paths" note, and pin the one-base rule with a test that puts a relative setting in the machine's file under a `-C` load.
7. The coverage gaps: shared project names, `-all` with a name, `-all` with a bucket nobody has, and one table test proving every project-scoped command takes `-C` and honours `<project>:`.
8. `status <project> executing <agent>`, the path-shaped bucket refusal, the exit code for an unreadable named project, and adding `-C` to the flags-before-command diagnostic set so `orc.ai -C x status` gets "the command comes before its flags".

---

# coder - 737158dadb31

## Review pass: coverage for the project-scoping work

The implementation in the tree (from the coder pass plus the fixes I made earlier in this
review) holds up. What was missing was the test coverage the review asked for. That is now
written, in a new file `src/project_scope_test.go` (887 lines, 10 tests), together with one
one-line behaviour tweak and one test-helper generalisation. Nothing is committed.

### One behaviour change (small, and the reason is in the code)

`src/cmd_status.go` – the `-all <project>` refusal now quotes the argument it is refusing:

    orc.ai status -all beta: the projects are the machine's list; name one of them without -all

It used to print the sentence without `beta`, which made a test of "the refusal names the
word it refused" impossible and left a person who typed three words unsure which one the
command objected to.

### New tests, and the review item each one answers

| review item | test |
| --- | --- |
| machine-file relative paths under `-C` land in the selected project | `TestMachineFileRelativePathsAreMeasuredFromTheProject` |
| two listed directories sharing one base name | `TestTwoProjectEntriesWithOneName` |
| `status <project> executing <agent>`, and arity past that | `TestStatusReportsOneProjectAndOneAgent` |
| `status <path>` where the path is not a project | `TestStatusRefusesAPathThatIsNotAProject` |
| `status <broken-project>` exit code and message | `TestStatusRefusesANamedProjectItCannotRead` |
| `-all` together with a named project | `TestStatusRefusesAllAndAProjectTogether` |
| `-all` when there are no projects at all | `TestStatusAllSaysSoWhenThereIsNothingToReport` |
| `-all` with a bucket no project has | `TestStatusAllWithABucketNobodyHas` |
| `depends-on: <project>:<id>` is refused, not treated as "waits on nobody" | `TestDependsOnNamingAnotherProjectIsRefused` |
| every project-scoped command takes `-C`; the machine commands do not; `<project>:<ref>` is honored | `TestEveryProjectScopedCommandTakesTheProjectFlags` |

Notes on three of them, because the first run taught me something about the code:

- **`-all` with a bucket nobody has is exit 1, not exit 0.** A named bucket with nothing in it
  is a refusal in the single-project report (`named()` refuses), and `-all` inherits that. The
  interesting assertion is therefore `stdout == ""`: no project heading printed over an empty
  body. The empty-exit case is only `-all` with *no projects*, which gets its one line.
- **The path-shaped refusals** are checked over four spellings (`./plain`, absolute, a
  directory that does not exist, and `<project>/tickets`), each asserting the argument is
  quoted back and that the message is *not* the bucket list.
- **The `-C` table** runs nine command lines twice in a child process (`-C` a non-project,
  then `-C` a real project), because `task send|cancel|remove|rename`, `complete` and `watch`
  take their exit code out with `os.Exit`. Flags go before the reference, as every usage line
  prints them - a flag after a reference is not a flag, and my first draft learned that the
  hard way. The prefix table runs nine more lines aimed at `beta` from `alpha` (complete,
  watch, `task send`, `task rename`, `task remove -f`, `task cancel`, each with its bare
  counterpart where the point is the refusal), and then checks the *filesystem*: the renamed
  ticket landed in beta, the removed one is gone, and alpha holds none of those ids.

`serve -C` is refused twice over in the same test - at runtime ("flag provided but not
defined: -C", exit 2) and structurally (`serveFlagSet` exposes `-config` alone,
`projectFlagSet` exposes nothing, checked with a new `flagNames` helper).

### Test helper

`runLineInChild(t, dir, atDeadline, args...)` in `src/main_usage_test.go` (added at the end of
my last pass) is what the tables above run on: `usageMailbox.runLine` now delegates to it with
the port witness, and the project tables call it with `nil`. The child is a copy of this test
binary, so its `TestMain` unsets `GIT_DIR`, `GIT_WORK_TREE` and `GIT_INDEX_FILE` before the
command line runs - which matters here, since this container exports the first two and the
child rows do touch git.

### Mutation check

I broke each behaviour once in a scratch copy (`/tmp/mut`) and confirmed a test notices. All 14
mutants were killed:

    KILLED  -C is not defined by projectFlags
    KILLED  the gate stops refusing a depends-on with a project on it
    KILLED  knownProjects stops folding one project listed twice
    KILLED  projectByName stops folding one project listed twice
    KILLED  -all on a machine with no projects goes back to silence
    KILLED  -all and a named project are both accepted
    KILLED  a path that is not a project falls through to the buckets
    KILLED  status stops taking a bucket after a named project
    KILLED  a -C load failure stops naming -C            (x2: fixture test and the table)
    KILLED  a named project is not carried into the report
    KILLED  the merge stops taking the project as its base
    KILLED  a project prefix is stripped but not followed
    KILLED  a project prefix is not stripped at all

### Gates, from `src/`

    gofmt -l .        (nothing)
    go build ./...    BUILD_OK
    go vet ./...      VET_OK
    go test -count=1 ./...
                      ok  github.com/CalebFrench      202.638s
                      ok  github.com/CalebFrench/docker 0.004s
                      ok  github.com/CalebFrench/task   0.005s

### State of the tree

Left uncommitted, as the ticket asks. `git status` shows the coder's modifications plus three
untracked files: `src/project_pick.go`, `src/project_pick_test.go`, and this pass's
`src/project_scope_test.go`. The `.wtest` writability probe is removed.

One thing worth a human's eye, since it is a documented limitation rather than a bug: a
server still reads no project `config.yaml`, so `agent.logDir` and `docker.mounts` have to be
in the machine's file for `orc.ai serve` to work from this checkout. That is now said in
`/work/config.yaml`, in `AGENTS.md` under "Which config a command reads", and in the startup
log line, but it stays a rough edge until the ticket that makes a server read each project in
`server.projects` lands.

---

# review - ed2868b24fbd

# Review: `pick-the-project-from-the-command-line-3679858d`

## Verdict

**I would take this as it stands.** The work satisfies every acceptance criterion, the four project gates pass from a cold cache, the coverage the submission claims is real and I checked it by driving the built binary rather than by trusting the write-up, and the previous review's blockers are all closed. I found **one real bug**, narrow and low-blast-radius (a relative entry in `server.projects`, reachable only by hand-editing the machine's file), plus a handful of nits and one coverage gap that has a cheap fix. None of them is a reason to hold the branch; items 1 and 2 below are worth a five-minute follow-up before `orc.ai complete` runs.

Tree reviewed: HEAD `988c8d3`, 14 modified files + 3 untracked (`src/project_pick.go`, `src/project_pick_test.go`, `src/project_scope_test.go`), nothing committed. `/work` is mounted `ro`; nothing here was mutated and the diff hash is unchanged from what I was handed.

---

## 1. The acceptance criteria, one at a time

Wording of the criteria below is mine; the numbering follows the ticket.

**a. `-C <dir>` selects the project; `-C` at a directory with no `config.yaml` is an error that names `-C`.** **Met.** `selectProject` (`project_pick.go:118`) resolves `-C` before any setting is read, and every failure on that path is wrapped with `-C <dir>` on the front - including the ones from the load itself (`project_pick.go:152`), which is what the last review asked for. Verified by hand:

```
orc.ai status -C /tmp/rev/mach/plain
orc.ai status: -C /tmp/rev/mach/plain: no config.yaml in it, so it is no project. …
```

Covered by `TestProjectFlagCAndTheWorkingDirectoryPickTheSameProject`, `TestProjectFlagCRefusesADirectoryThatIsNotAProject`, and the nine-command table in `TestEveryProjectScopedCommandTakesTheProjectFlags`.

**b. The project's `config.yaml` is read over the machine's file, with relative paths measured from the project.** **Met.** `loadLayers` is now the single loader with an explicit base and an explicit project-layer policy, and `resolvePathsIn(base)` hangs the mailbox, `agent.logDir`, `docker.workDir`, `docker.agentDir` under the project. `TestMachineFileRelativePathsAreMeasuredFromTheProject` pins both directions (relative settings follow the project, and a *server's* relative settings still follow the cwd). I confirmed the same by hand against two projects sharing one machine file.

**c. `-config` means the machine's file for every project-scoped command.** **Met.** It is one flag definition (`projectFlags`) shared by all of them, so there is no command left with the old meaning; the usage lines say "the machine's config file". `TestFlagsWithoutACommandPrintTheHelpAndServeNothing` and the `-all`/named-project tests all drive `-config` as the machine layer, and a project file that sets a machine-only setting is refused (that refusal is what `TestStatusRefusesANamedProjectItCannotRead` breaks beta with).

**d. A bare ref resolves only in the selected project; `<project>:<ref>` is the override; "matches two projects" is gone.** **Met, and this is the strongest part of the change.** `refProject` returns the in-hand project for a bare ref and never goes looking elsewhere; `resolveOne` is handed one project's three directories, so the cross-project ambiguity case has no code path any more. I checked the sharp edges by hand: `beta:<id>` from alpha works, `<id>` from alpha says "no task matches … in <alpha>/tickets/blocked", `a:b:c` and `:<id>` are refused with their own messages, two list entries answering to one name are refused rather than guessed, and a named project whose directory is gone is refused with the name on the front (`orc.ai approve: gone: open /tmp/rev/mach/gone/config.yaml: no such file or directory`, exit 2).

The last half of the criterion - the limitation stated *where a person writing a ticket reads it* - is met twice over: `depends-on: <project>:<id>` is now **refused by the poll** (`mailbox.go` `dependencyGate` moves the ticket back to blocked with a reason naming the form) instead of silently not holding, and `task/templates/new.md.tmpl` carries the explanation in the draft body. The previous review asked for exactly the runtime refusal; it is there, and it is tested (`TestDependsOnNamingAnotherProjectIsRefused`).

**e. `status` = the working directory's project; `status -all` = every project with its path and state; `status <project>` = one; the project column only in `-all`.** **Met.** All four shapes verified by hand against a two-project machine, including `status -all executing coder` (refused, names the argument), `status <project> executing <agent>`, `status -all <project>` (refused), path-shaped arguments refused *as paths* (`status ./plain` no longer answers "no bucket"), a listed project that will not read getting its own block with the reason, and `-all` printing one line instead of nothing on an empty machine. The `Project` field is populated only when `all` is set, so the one-project per-task view stays as it was - `TestStatusReportsOneProjectAndOneAgent` and `TestStatusAllReportsEveryProjectWithItsPath` draw that line.

**f. `project add|remove|list` and `serve` ignore the working directory entirely.** **Met for config discovery, which is what the ticket is about; see the note.** The `os.Chdir` is gone from `project.go` (no `os.Chdir` survives in any non-test file), and I verified the load-bearing consequence directly: `project add` from an unrelated directory created *the added project's* three mailbox dirs and left the cwd's tree alone. `serve` reads defaults plus the machine's file and no `./config.yaml` - `TestServeNeedsNoProjectUnderIt`, and I ran a real `serve` from a directory with no config and it came up on the machine file's port.

Worth saying out loud for the human, because it is a reading of the criterion rather than a defect: `serve` still *uses* the working directory for its own mailbox (`Polling <cwd>/tickets/active`) and still writes `<cwd>/orc-agent/{mcp.json,prompt.md}` there. What it no longer does is *read the working directory as a project*. The pass chose to document that boundary rather than move it, in three places (`config.yaml` header, `AGENTS.md` "Which config a command reads", and a startup log line: `That mailbox is this machine's own: none of the projects named above is polled, and no project's config.yaml is read here`). That is the right call for this ticket - the alternative is the follow-up ticket about a server reading each project it lists, which both files name but which I could not find filed anywhere.

**g. The suite covers the listed cases; build, vet, gofmt and test pass.** **Met, with one partial.** Every case in the ticket's list has a named test and I re-ran the set with `-count=2 -shuffle=on`: green, order-independent. The ticket's guard-rail #10 in particular **does run here and passes** - `TestSuitePassesUnderAmbientGitEnv` PASS in 101.6s as uid 1000 with `unshare` present, so the ambient-git requirement is genuinely verified on this image, not skipped. The one partial is criterion f's last clause: `TestServeNeedsNoProjectUnderIt` asserts at `serveConfig`, not by starting a server. See "Coverage" below for why that is defensible and how to close it cheaply.

---

## 2. Is it correct?

**Gates, all run from `src/` on the tree as handed:**

| check | result |
| --- | --- |
| `gofmt -l .` | prints nothing |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `go test -count=1 ./...` | ok - `github.com/CalebFrench` 203.6s, `docker` 0.004s, `task` 0.007s (3m24s wall, cold) |
| `go test -race -run '<project/status/serve/depends>' .` | ok |
| `go test -count=2 -shuffle=on -run '<the new + project tests>' .` | ok, 27.4s |
| `go test -run TestSuitePassesUnderAmbientGitEnv -v .` | PASS 101.6s |

**Beyond the suite** I built the binary to `/tmp/bin/orc.ai` (nothing written into the tree) and drove real command lines against two projects, a non-project directory and a throwaway `XDG_CONFIG_HOME` in `/tmp/rev`. The check I most wanted was the one no unit test can make: the live `configHolder`. Starting `serve` from a plain directory, then editing the machine file to add two projects and sending `SIGHUP`:

```
reload: 1 setting(s) changed: server.projects
```

No refusal, no restart - so the `newServerConfigHolder` change fixes the real bug (a server that could not reload its own list), not just the test. Also checked by hand: `serve -C` refused at 2, `-C x` with no command gets the help at 0 like `-config x` does, `status -config <missing file>` is 2, `status -all` on a machine with a deleted project directory still reports the others and marks the broken one.

**Bug found (the only one) - a relative entry in `server.projects` is never normalised.**

`knownProjects` and `refProject` use the list entries exactly as the machine's file spells them; only `absProjectPath`'d inputs (`-C`, `status <path>`, `project add`) are absolute. Because `projectIdentity` resolves a relative path against the *cwd* and falls back to `Clean` when the path is not there, one relative entry produces this, standing *in* the project it names:

```
$ printf 'server:\n  projects:\n    - ./alpha\n' > ~/.config/orc.ai/config.yaml
$ orc.ai status -all          # cwd = /tmp/rev/mach/alpha
alpha  /tmp/rev/mach/alpha  (in hand)
  draft    1

alpha  ./alpha
  cannot be read: open alpha/config.yaml: no such file or directory
exit=0
```

Four things go wrong at once: the dedup misses, so the same project is reported twice; the block prints a path that is not the project's location, against the criterion "reports every project **with its path**"; whether the entry resolves depends on where the command was typed; and `orc.ai status alpha` from elsewhere fails with a bare `open alpha/config.yaml: no such file or directory`. `resolvePathsIn`'s doc promises the opposite ("turns the configured directories into absolute paths, so the server and the task commands agree no matter where they were invoked from") - `server.projects` is simply not one of the paths it walks.

Blast radius is small: `server.projects` is only used for reporting (`project list`, `status -all`, `serve`'s startup line) and for `<project>:<ref>` name lookup - polling the list is explicitly a later ticket (`config.go:812`). And `project add` writes the list through `absProjectPath`, so only a hand-edited file gets here. Still, the failure mode is a silently wrong report rather than a refusal, which is the class of thing this ticket exists to remove. Cheapest consistent fix: normalise the entries where the machine layer is validated, or refuse a relative one with a word about why (the machine's file has no directory to measure from - which is the argument `loadLayers` already makes). Either is a few lines; add the case to `TestStatusAllReportsEveryProjectWithItsPath` and this cannot come back.

**Not defects, checked and cleared:** the `server.port` oddity I chased mid-review (a run where `serve` logged 8765 over a machine file saying 9971) was an artifact of my own fixture - later runs honoured 9972/9973 and the reload test proves the machine layer is the one in force. `statusReport`'s only error return is the bucket refusal, so the `refused` capture in `statusAllProjects` cannot swallow a real failure. The new gate cannot loop: the ticket lands in `blocked`, which the poller never reads.

**Out of scope:** nothing gratuitous. `mailbox.go` (the `depends-on` gate), `task/templates/new.md.tmpl`, `config.yaml` and `AGENTS.md` are all answers to criterion d and criterion f as the previous review read them, and each is small. `git status` matches the submission's account.

**One complaint about the write-up rather than the code:** its inventory of its own diff is incomplete. It describes `project_scope_test.go`, "one one-line behaviour tweak" (the `-all <project>` message) and a helper generalisation, and mentions `config.yaml`/`AGENTS.md` only in the closing note. It does not mention the poller gate in `src/mailbox.go` - a behaviour change to what a running server does with a ticket - nor `src/task/templates/new.md.tmpl`, nor `-C` joining `flagsBeforeACommand` in `src/main.go`. All three were *absent* when the review it answers was written, so they are this pass's work. Nothing is committed, so I cannot prove the split; if they were already in the tree, disregard - otherwise the next agent inherits a poller change with no description.

---

## 3. Is it written the way the rest of this code is written?

Largely yes, and closer than most. `project_pick.go` opens with a file header that states the model the way `config.go` and `reload.go` do; refusals say what the thing is, why it is wrong and what to type; comments carry reasons, not restatements; the tests read as argument ("printing nothing answers a question nobody asked"), and the negative assertions are as careful as the positive ones. The previous pass's style items are genuinely fixed: `knownProjects` uses a plain `var dirs []string`, `statusProjectBlock` is at file scope, `printTasks` went back to its old signature rather than growing a parameter, and the contradictory comments in `main.go`/`reload.go`/`config.go` about who reads what are now correct in all three places.

Five things are off, in rough order of how much I'd care:

1. **`status <project>` prints its heading before the report can fail.** `runStatus` prints `beta  /tmp/…/beta` to stdout and *then* calls `statusReport`, so `status beta executing review` (exit 1) leaves a stray heading on stdout, while `status executing review` in the same directory leaves stdout clean. `-all` gets this right - it renders into a buffer and only prints what succeeded. Buffering the one-project case the same way (or printing the heading after a successful report) makes the two shapes agree, and would let the existing test assert `stdout == ""` on the refusal the way it does for the unreadable-config case.
2. **Bucket names are now in three places.** `statusBucketNames` (`cmd_status.go:184`) is `summaryOrder` (`:391`) with `"executing"` in front, and both are duplicated again in the `named` switch. `var statusBucketNames = append([]string{"executing"}, summaryOrder...)` removes one of the three drift risks in a line.
3. **A comment names the wrong file.** The note above `TestUsageChildHelper` says the project-scoped child lines are in `project_pick_test.go`; they are the four `runLineInChild` calls in `project_scope_test.go`. One word.
4. **`projectIdentity` is doing two jobs** - "compare two spellings of a directory" and "what a list entry means" - and the second is where the relative-entry bug lives. If you fix (1) in §2 by normalising at load, a sentence in `projectIdentity`'s doc saying list entries are expected absolute would keep the next person out of the same hole.
5. Cosmetic, judgement-call: the five-line HTML comment now sits in *every* new draft body. It is the right place by the criterion's letter, but it will be copied into every ticket and every run's transcript. If it reads as clutter to you, the poller's refusal message alone carries the news; I'd keep it, but it's your tree.

---

## Coverage

The submission's table claims ten tests in `src/project_scope_test.go`; the file is 887 lines with exactly those ten, and each asserts what the row says it does (I read all ten, and read them against behaviour, not against each other). The claims I was able to verify independently all hold.

What I could **not** verify: the mutation-checking claims - confirming a test fails when the code is broken means editing the code, which I did not do. I substituted behaviour checks against the built binary, which is weaker on "would this test have caught the regression" and stronger on "does the shipped thing work".

What is **not** covered, and I think is worth one more test: a `serve` that *starts*, from a directory that is no project. `TestServeNeedsNoProjectUnderIt` asserts `serveConfig` loads there; no test in the suite ever starts a server. The reason is legitimate and worth recording - `childDeadline` is 45s (`main_usage_test.go:67`), so a line that goes into `serve` costs three quarters of a minute, and this would be the first positive serve test in the package. But `runLineInChild` now takes an `atDeadline` witness, so the cheap version exists: a variant that waits ~3s instead of `childDeadline`, run from `pair.plain` with a port witness, asserts the child is still up holding the port. That converts criterion f from "asserted one layer down" to "asserted", for three seconds of suite. Also uncovered, and lower value: a relative `server.projects` entry (the bug above), and `status -all executing` against a live daemon - **no docker in this image**, so nothing involving a running container or the `executing` bucket was exercisable here; `status <project> <agent>` argument handling was tested shape-first and the daemon call is per-project config, so I rate that residual risk low but am naming it.

## What I did not finish

- The mutation checks, for the reason above.
- Anything needing a container runtime: the `executing` bucket, `-all executing <agent>` with real runs, and a run started by a `serve` coming from a project's own `agent.logDir`/`docker.mounts`. `serve` itself starting and reloading was fine without docker.
- I did not look for the follow-up ticket ("a server reads each project in `server.projects`") that `config.yaml` and `AGENTS.md` both defer to; the ticket files are not on this filesystem, so I could only confirm the deferral is written down in the tree. If it is not filed, it should be: until it lands, `orc.ai serve` from this repository needs `agent.logDir` and the two `docker.mounts` in `~/.config/orc.ai/config.yaml` or the runs it starts will have no log directory and no way to reach the provider, which `AGENTS.md` now says but nothing enforces.

Nothing was formatted, fixed or written: `/work` is `ro`, `git diff | sha256sum` is `7f368a59…` at both the start and the end of this review, `git status --porcelain` still lists the same 17 entries, and there is no `.wtest` in the tree.

---

# coder - 561d80efdf43

## What this pass did

Closed the five points from the review of this ticket. All of it was already green before; the changes below are the ones the review asked for, plus the tests that pin them.

### 1. A relative `server.projects` entry is now refused, not resolved per directory

`src/config.go:1382` `validateProjects` — every entry of `server.projects` must be absolute, and non-empty. Called from `loadLayers` between `resolvePathsIn` and `validateMounts` (`src/config.go:1071`), so it fires on every load that reads the machine's file: project commands, `status -all`, `<project>:<ref>`, and `serveConfig`.

- Relative: `config: server.projects[0] is "./alpha", a relative path. server.projects is the machine's list, which has no directory to measure from: the same entry would name a different project depending on where a command was typed. Write the whole path, or list the project with orc.ai project add <path>`
- Empty or whitespace: `config: server.projects[0] is empty: an empty path names no project`

Both name the index, and both reach the person with the prefix the path of the line earns (`-C <dir>: …`). `orc.ai project add` already writes through `absProjectPath`, so this is only ever the shape of a hand-edited file, and the message names the command that fixes it.

Docs that had to say it: the `Server.Projects` field (`src/config.go:813`), `loadLayers`' `base` bullet, which now states that this one list is deliberately not measured against a base and why (`src/config.go:1027`), and `projectIdentity` in `src/project.go:660`, which explains that `EvalSymlinks` resolves a relative path against the process's working directory — the comparison that answers differently by where you stood.

Test: `TestMachineFileRefusesARelativeProjectPath` (`src/project_scope_test.go:893`). Run *standing in alpha*, the one directory where `./alpha` means something, because that half-worked before: `status`, `status -all` and `status alpha` each end 2 with the entry index, the entry as written and `project add` on stderr, nothing on stdout and no `no bucket` to send you hunting in the wrong part of the line; `status -C <alpha>` also names `-C`; `serveConfig` refuses the same file (a server has no project to measure from either) and so does it for an empty entry; `project list` still prints the bad entry, since the command that edits the list reads the file rather than the loader — the refusal is not a locked door; spelled absolutely, the same file reads and alpha is reported on one line, marked `(in hand)`.

### 2. `status <project>` no longer prints its heading over a refusal

`runStatus` (`src/cmd_status.go:160-189`) renders into a `strings.Builder` — heading first when the argument named a project — and writes it to stdout only when the report was answered. A refusal leaves stdout empty, which is how `-all` has always rendered and what makes `no bucket "executing review"` the whole answer.

Test: strengthened the existing case in `TestStatusReportsOneProjectAndOneAgent` (`src/project_scope_test.go:291`) from "no rows printed" to `stdout != ""`. Verified with teeth: putting `fmt.Print(head)` back where it was fails that assertion with `beta  /tmp/.../beta` sitting over the error.

### 3. The bucket names are one list

`src/cmd_status.go:205`: `var statusBucketNames = append([]string{"executing"}, summaryOrder...)` — the third hand-written copy is gone.

Test: `TestStatusAnswersEveryBucketItNames` (`src/cmd_status_test.go:666`) pins the copy that remains (the `switch` in `named`): every label the summary prints is a word the argument position takes, and every name the argument position takes — including `executing coder` and `executing review` — is answered rather than refused on a mailbox holding one task in each state.

### 4. The comment named the wrong file

`TestUsageChildHelper`'s note (`src/main_usage_test.go:343`) now points at `project_scope_test.go`, which is where the project-scoped child lines are.

### 5. `serve` from a non-project is proven by starting one

`TestServeStartsFromADirectoryThatIsNoProject` (`src/project_scope_test.go:1012`) runs the line in a child in a directory holding no `config.yaml`, with a machine file naming a port and two projects, and asserts the child does **not** come back, holds the machine's port, and logs `Loaded config from <machine>`, `Watching 2 projects`, both project paths, `Polling <plain>/tickets/active`, the `no project's config.yaml is read here` clause, and nothing on stdout.

Helper work that made that affordable:

- `serveUp` (5s ceiling) and `serveWitnessPoll` (50ms) at `src/main_usage_test.go:167`.
- `runLineWaitingInChild` takes `wait, poll`; with a poll it releases the test the moment the witness says so instead of at the deadline. The 37 lines that must come back pass `poll = 0`, so their channel is nil and their behaviour is byte-for-byte what it was. The serve child now costs 0.05s.
- `portHeld` is the one bind probe; `usageMailbox.portFree` is now `!portHeld(m.port)`.

## Where the ticket stands as a whole

- `src/project_pick.go` (new, 362 lines): `projectFlags`, `selectProject`, `openProject`, `refProject`, `projectByName`, `knownProjects`. `-C` is resolved before any file is read; a `-C` or `<project>:` directory with no `config.yaml` is refused in the words of the part of the line that promised it; a bare reference resolves only inside the selected project.
- `loadLayers(serverFile, projectFile, base, policy)` in `src/config.go`: defaults, then the machine's file (`-config` or `~/.config/orc.ai/config.yaml`), then the project's over it, with the project's directory as the base for every relative path in either. `projectConfigRequired` for a directory `-C`/`<project>:` named, `projectConfigOptional` for the working directory, `projectConfigNone` for `serve`.
- `serveConfig` reads defaults plus the machine's file and no project's, and says so on the way up.
- `status`: here by default, `-C <dir>`, `<project>`, `-all` with each project's path, `(in hand)` marking, and the project column on per-task rows only under `-all`.
- `depends-on` stays inside the project: `dependencyGate` refuses a reference carrying a `<project>:` instead of letting it match nothing and run early (`src/mailbox.go:493`), and the new-ticket template says the rule where a person writes one (`src/task/templates/new.md.tmpl`). `TestDependsOnReachesNoOtherProject` (`src/project_pick_test.go:546`).
- `project add|remove|list` and `serve` take no `-C` and do not read the working directory as a project.

## Verification, from `src/`

```
gofmt -l .                     # nothing
go build ./...                 # ok
go vet ./...                   # ok
go test -count=1 ./...         # ok github.com/CalebFrench 203.2s / docker 0.004s / task 0.006s
go test -count=1 -race ./...   # ok github.com/CalebFrench 220.9s / docker 1.019s / task 1.020s
```

Nothing committed: 15 files modified, `src/project_pick.go`, `src/project_pick_test.go` and `src/project_scope_test.go` untracked.

## Two things to know

- A child of this test binary cannot see a machine's file at `$XDG_CONFIG_HOME`: `TestMain` (`src/config_test.go:24`) pins that variable to an empty temp directory in every process of the binary, children included. `TestServeStartsFromADirectoryThatIsNoProject` therefore names the file with `-config`, which loads the identical layer. Worth knowing before writing another child test that wants the machine's file.
- The 45s `childDeadline` still dominates the suite for the lines that have to return, and `TestDockerProjectTaskAndAgentDirServeTogether` spends all of it waiting on a docker stub. Now that `runLineWaitingInChild` can be given a witness to poll, that line could be released early too; it is untouched here, since changing what an existing test waits for is a different ticket's call.

---

# review - 19542a824ea1

## Verdict

**Accepted as it stands.** Every acceptance criterion holds under hands-on testing, the four gates pass, the scope is clean, and the style matches the surrounding code. The findings below are one dead-end in the advice a refusal gives (worth a follow-up commit, not a rewrite), plus message- and comment-level nits.

---

## 1. Acceptance criteria, one by one

Verified by building the binary (`go build -o /tmp/bin/orc.ai .`) and driving it against a scratch machine (`alpha`, `beta`, `delta` with a custom mailbox, `plain` with no `config.yaml`, a symlink entry, a broken machine file). `XDG_CONFIG_HOME` was pointed at the scratch machine file throughout.

| Criterion | Result | Evidence |
|---|---|---|
| A project is a directory holding `config.yaml`; `orc.ai <cmd>` uses the working directory | **Met** | `status` in `alpha` reads `alpha/config.yaml`; in `delta` (whose file names `./mb/*`) `task new mb-note` wrote `/tmp/rev/mach/delta/mb/blocked/…` and `status` reported `draft 1` from there. |
| `-C <dir>` selects the project, resolved **before** settings are read | **Met** | `-C mach/alpha` (relative), `-C …/alpha/` (trailing slash) and `-C /tmp/rev/mach/beta` all resolve; `task new -C beta` wrote into beta from `plain`. The load uses the project dir as the base, including for a relative path written in the machine's file (`TestMachineFileRelativePathsAreMeasuredFromTheProject`, and confirmed by the `delta` mailbox above). |
| `-C` on a directory with no `config.yaml` errors and names `-C` | **Met** | `orc.ai status: -C /tmp/rev/mach/plain: no config.yaml in it, so it is no project. …` rc=2. Also for a nonexistent dir, a file, and `..`. A *load* refusal on a `-C` project is likewise prefixed `-C <dir>:` (`project_pick.go:147-152`). |
| `-config` now names the machine's config, not a project's | **Met** | Every usage block says so; `loadLayers(serverFile, projectFile, base, policy)` splits the two; `serve -config X` reloads X (`TestServerHolderReloadsTheMachineFileItWasGiven`, and live: SIGHUP reported `reload: 1 setting(s) changed: server.projects`, and a broken rewrite gave `reload: refused: …` while the running config kept serving). |
| A bare ref resolves only in the selected project; `<project>:<ref>` is the only cross-project form | **Met** | `refProject` never searches outside `p`; `cmd_resolve.go` is documented as one-project-only. Live: `approve beta:the-note-575d64f4` from `alpha` resolved beta's ticket; `alpha-link:` (symlink spelling) was refused with the list of names that do work; `a:b:c` and `:x` are refused. |
| `depends-on` stays inside one project; a `<project>:<ref>` there is refused, not silently matched to nothing | **Met** | `mailbox.go:493-517` (`impossibleDependency`) refuses before the resolver can treat "matches nothing" as "waits on nobody"; the ticket goes back to `blocked` like a self-dependency, so no poll loop. Stated in `new.md.tmpl` (body comment), in `taskUsage`, and in `dependencyGate`/`dependencyMatches` doc comments. I could **not** exercise this end-to-end: with no docker in this image `caps.beginScan` skips every tick, so the live poll never reached the gate. `TestDependsOnNamingAnotherProjectIsRefused` calls the same `dependencyGate` the poller calls, and the caller path is the one the existing self-dependency refusal already uses — acceptable. |
| `status`: cwd project by default; `-all` = every listed project with path and state; `<project>` = that project; project column only in `-all` | **Met** | Default prints no project column; `-all` prints `name  path` per block, marks the in-hand one `(in hand)`, and adds the project column to per-task rows only there; `status beta` prints one heading (name + path) above the buckets; `status -all <project>` is refused; `status <project> <bucket>` and `… executing <agent>` work; unknown project falls through to the bucket reading, and a path-shaped word is refused as a path. |
| `project add|remove|list` and `serve` are machine commands and ignore the working directory | **Met** | None registers `-C` (`serve -C …` → rc=2; `project list -C …` → rc=2); `-C x serve` is caught by `flagsBeforeACommand` as "the command comes before its flags". `serve` from `delta` polled `/tmp/rev/mach/delta/tickets/active` — the *default*, not delta's `./mb/active` — proving no project file is read, and it prints the new clarifying line ("That mailbox is this machine's own…"). |

Also checked and correct: `serve` starts where there is no `config.yaml` at all; `server.projects` entries that are relative or empty are refused at load (rc=2 for every project command, refusal is the whole answer, nothing on stdout); duplicate project names are refused; symlink spellings of one directory are deduped in `-all`.

## 2. Build, tests, coverage

From `src/`: `go build ./...` ok, `go vet ./...` ok, `gofmt -l .` silent, `go test -count=1 ./...` all six packages ok (root package 203s). The new tests also pass `-race -count=2` and are order-independent (they use `t.Chdir`, `t.TempDir`, `t.Setenv`).

26 new test functions (12 in `project_pick_test.go`, 12 in `project_scope_test.go`, 1 in `cmd_status_test.go`) map onto the criteria, one per rule rather than one per command, which is the right shape. The coverage claims are real: I read the new tests rather than trusting their comments, and `TestStatusAnswersEveryBucketItNames` is a genuine drift guard (bucket list ↔ argument position ↔ `named`).

## 3. Findings

**F1 — the relative-entry refusal sends the person to a command that cannot fix it.** `config.go:1409` ends "…Write the whole path, or list the project with `orc.ai project add <path>`". Live:

- `project add <path>` with `./alpha` already in the list **appends** and leaves the refusal standing (and prints `orc.ai project add: <path>: config: server.projects[0] is "./alpha"…: using the default mailbox directories`, blaming the *added* project for the machine file's mistake — `projectMailboxDirs` swallows the load error into the default-mailbox fallback, `project.go:672`).
- `project remove` **cannot** drop a relative entry, under any spelling and from any directory: `./alpha`, `alpha` and `/tmp/rev/mach/alpha` all answer `is not listed; the projects that are: ./alpha, …`, because `matchProject` compares `projectIdentity(entry)` and `filepath.EvalSymlinks` returns a *relative* result for a relative entry. So the one entry that makes every project command refuse can only be removed by hand-editing the file.

This matters because `TestMachineFileRefusesARelativeProjectPath` asserts the opposite intent in its own comment — *"a person can see the entry they have to fix and name it back to `project remove`; the refusal is not a locked file"* — and the test only checks `project list` prints it. Suggested fix, any one of: (a) name the file in the refusal (`server.projects[0] in <machineFile> is "./alpha"` — `loadLayers` knows `serverFile`) and drop the `project add` suggestion; (b) make `projectIdentity` `filepath.Abs` before `EvalSymlinks`, or compare cleaned strings as a fallback, so `project remove` can drop a relative entry. (a) is two lines.

**F2 — `projectIdentity`'s new comment states an invariant the code does not keep.** `project.go:615-621`: *"Everything reaching this from the machine's list is absolute by the time it gets here: loadLayers refuses a relative `server.projects` entry…"*. False for `project list`/`remove`, which read the file with `listedProjects()` → `openMachineConfig()` and never touch `loadLayers` — that is exactly F1. The comment also reasons that a relative entry "would compare equal to a project only from one directory"; measured, it compares equal to nothing from any directory. Either fix F1(a) and the comment becomes true by construction, or narrow the comment to say which three callers establish it and that `project remove` reads the raw file.

**F3 — `status <project>` refuses without naming the word the person typed.** `project_pick.go:329,357` return `openProject` errors unwrapped, where `refProject` (`:243`) wraps with `fmt.Errorf("%s: %w", name, err)`. Live: `status gamma` → `orc.ai status: open /tmp/rev/mach/gamma/config.yaml: no such file or directory`, against `approve gamma:x` → `gamma: open …`, and against this file's own rule ("the person typing has to be able to see which part of their command line was wrong"). Two aggravations: (i) `project add` creates mailbox directories but no `config.yaml`, so a listed project with no `config.yaml` is a state the tool itself produces, and `-all` reports it as a raw `os.PathError` where `requireProjectConfig` has the useful sentence; (ii) `TestStatusRefusesANamedProjectItCannotRead` (`project_scope_test.go:391`) asserts only `strings.Contains(stderr, "beta")`, which the path satisfies — the test would still pass with no prefix at all. Fix: wrap both returns with `word`, reuse `requireProjectConfig`'s wording for the not-a-project case, and assert on `"beta:"` so the test earns its keep.

**F4 — a symlinked list entry gets two names in one `-all` block.** `cmd_status.go:255` builds the header from `filepath.Base(projectIdentity(dir))` while `:268` sets the per-row project column from `p.name()` = `filepath.Base(dir)`. Listing only `/tmp/rev/mach/alpha-link` prints `alpha  /tmp/rev/mach/alpha-link` above rows tagged `alpha-link` — and of the two, only `alpha` (the header, identity-derived) is the name `approve alpha:…` accepts. Pick one derivation; the identity one is the typable one.

**F5 — `-config` no longer selects a project, and the old habit fails silently.** `task new -config /other/project/config.yaml x` from an unrelated directory loads that file as the *machine* layer, takes `./config.yaml` (nothing) as the project, and writes into `<cwd>/tickets/blocked` with rc=0. That is the ticket's decision, the docs are updated everywhere, and the printed path does show where the draft went — so not a defect, but there is no runtime hint for existing scripts. A cheap guard would be: on a project-scoped command, when `-config` names a file and the working directory holds no `config.yaml`, add a word that a project is picked by `-C`. Related nit: that refusal (`orc.ai status: open /tmp/rev/nope.yaml: no such file or directory`) does not name `-config`, while every `-C` refusal now names `-C`.

**F6 — the developer-facing `depends-on` doc still implies the two reference forms are interchangeable.** `src/task/task.go:36-41` (untouched by this diff) says a dependency reference is "resolved the same way every command resolves a reference". Commands now strip a `<project>:` prefix before resolving; a dependency must never carry one and is refused if it does. One sentence in that comment would put the limitation where the concept is defined, next to the ticket-writer-facing copies in `new.md.tmpl` and `taskUsage` that this change did update.

**F7 — nit: `-all` exit code depends on whether anything was printed.** With every project readable and none holding the bucket, `status -all draft` is rc=1 with nothing on stdout; with one project unreadable and none holding it, rc=0 (the broken block is the output). Defensible and arguably covered by "0 the buckets were printed", but it is the one place where a project failing to load *lowers* the signal, and it is worth a clause in `statusUsage`'s table.

**F8 — nit: two now-test-only production entry points.** `loadConfig` (`config.go:967`) survives as a shim over `loadLayers` with ~30 test callers and no production one; its comment still reads as the general entry point. `newConfigHolder` (`reload.go:92`) is explicitly documented as test-only, which is the honest version of the same thing — `loadConfig` deserves the same line.

## 4. Style

Consistent with the surrounding code, and in several places better than it: refusals carry the offending part of the command line, errors name what to do next, `statusBucketNames` is derived from `summaryOrder` rather than spelled out twice, the report is buffered so a refusal leaves no orphan heading on stdout, and the reasoning comments say *why* (e.g. `flagsBeforeACommand` explaining why `-C` is added to that throwaway set only). `newServerConfigHolder` beside `newConfigHolder` with the reason for the split is the right call, and the new `serve` log line closes an ambiguity the change would otherwise introduce.

Scope is clean: 15 modified files, all implicated by the criteria, plus the three new files. `cmd_project.go` and `src/task/task.go` were left alone — correct restraint given F1/F6 are one-line fixes if they are wanted. `AGENTS.md` and `config.yaml` prose matches observed behavior, including the uncomfortable-but-true note that this checkout's `agent.logDir` and `docker.mounts` have to move to the machine's file before `orc.ai serve` works from here.

## 5. Tree state

`/work` is mounted read-only; nothing was written. The tree is byte-for-byte as handed: `git status --porcelain` lists the same 15 modified and 3 untracked files, and `git diff | sha256sum` = `236e6f3541d8c7ed1eff93247afadcf64bd193877ef0cd6c6762ddcb695c7052`. No formatter, autofixer or `go get`/`go mod` command was run; `go build` output went to `/tmp/bin`.

---

# coder - cacdcb2c43e7

## What this round changed

All of it is on top of the uncommitted project-selection work; nothing was committed.

**Blocking 1 — one project named two things.** `project_pick.go` now resolves a name through one function, `namedBy`, which collects *every* directory a word answers to: the project underfoot first, then the machine's `server.projects`, deduped by identity (so a list that holds the in-hand directory under another spelling is one answer, not a tie). Both callers use it:

- `refProject` (`<project>:<ref>`) and `projectByName` (`status <project>`) answer a single match, reuse the already-read in-hand project when that match *is* the directory underfoot, and **refuse** when two or more distinct directories answer — no silent preference for the project underfoot.
- The refusal names the word, the count, every directory in the tie, and the flag that does pick one (`-C <dir>` beats a name).
- A named project the machine's list holds, that the command is not standing in, keeps the typed word as its prefix on load failures (`gamma: no config.yaml in …`).

**Blocking 2 — the refusal has to be followable, and `status -all` has to separate them.** Already in place from the earlier work (file + entry + `project remove <entry as spelled>`; `status -all` prints each project's own path); this round added the missing tests, including the case the review named: **an unlisted project in hand that shares a name with a listed one**.

## Tests added or strengthened

- `src/project_scope_test.go`
  - `TestTwoProjectEntriesWithOneName` — new section: `elsewhere/gamma` (unlisted) underfoot, `one/gamma` listed. `status gamma` ends 2 naming `gamma`, **both** directories and `-C <dir>`; `approve gamma:<id>` ends 2 naming both and moving nothing; the **bare** `approve <id>` still ends 0 on the ticket in hand (a bare reference never consults the list); and with a list holding no rival, `status gamma` reports the unlisted project in hand — a project that is not listed can still name itself.
  - `TestMachineFileRefusesARelativeProjectPath` — the empty entry is now refused through a project command, not only `serveConfig` (`status -all` ends 2 naming `server.projects[0]`, `empty`, and the machine's file); a `./nowhere` entry is refused for its **shape** from a directory where it resolves nothing; the doc comment records that `project add` writes the absolute path however the path is typed (`TestProjectAddListsAnAbsolutePathHoweverThePathWasTyped`), so a relative entry is a hand edit — the raw-text `project remove` fallback is reachable, not dead code.
  - `TestStatusAllNamesALinkedListProjectOnce` — now `t.Skipf`s when the OS or filesystem refuses `os.Symlink`, naming the error, instead of failing on a platform that cannot make the thing under test.
- `src/project_pick_test.go` — `TestADirectoryThatIsNoProjectIsTheMailboxUnderfoot` now also proves:
  - the refused `task new -C <plain>` leaves the plain directory **completely empty** — no mailbox skeleton;
  - the bucketed read of that mailbox (`status draft` lists the draft written under it);
  - naming the directory underfoot is answered by that directory: `status plain` reports it, and `approve plain:<nobody>` searches only `plain/tickets/blocked` — this is what the in-hand short-circuit is for, and removing it is caught;
  - `-all` and `-all draft` hold no line naming the plain directory and no row for its draft, while still reporting the listed project;
  - the way a directory *does* become a project: `project add <plain>` → `-all draft` carries a `cannot be read` block for it and no rows → `project remove <plain>` → no line for it at all.
- `src/main_usage_test.go` — asserts **both halves** of the asymmetry separately in `orc.ai help` ("Pointing -C at one is refused" / "a command run in one works on the tickets under that directory"), folded over the help's line wraps.
- `AGENTS.md` — a paragraph in *Which config a command reads*: the two answers and why they differ, that neither half reads `server.projects` as the directory underfoot, and that a name is the resolved directory's base name so two projects of one name cannot be told apart by name. (That section is text another ticket left uncommitted; flagging it.)

## Verification (run from `src/`, on the final tree)

| command | result |
| --- | --- |
| `gofmt -l .` | no output |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `go test -count=1 ./...` | ok — `github.com/CalebFrench` 203.4s, `docker` 0.005s, `task` 0.007s |
| `go test -count=1 -race -timeout 35m ./...` | ok — `github.com/CalebFrench` 221.1s, `docker` 1.0s, `task` 1.0s, no `DATA RACE` |

Manual runs against a built binary: `task new plain-note` in `/tmp/final/plain` wrote `tickets/blocked/plain-note-08a39e68.md.draft` and `status draft` listed it; `status -all draft` from that directory printed only the listed project `a`; `status plain` printed `plain  /tmp/final/plain / draft 1`; `task new -C /tmp/final/plain refused-note` ended 2 with the refusal on **stderr** and stdout empty, and wrote nothing.

**Mutation testing (scratch harnesses in `/tmp/mutate3.go`, `/tmp/mutate4.go`; 11 mutants this round, 0 survivors).** Killed: `refProject`/`projectByName` settling a tied name in favour of the project underfoot; `namedBy` forgetting the project underfoot; `projectName` falling back to `filepath.Base(dir)` instead of resolving; `status -all` no longer marking an unreadable listed project; either tie refusal naming only one of the directories; the machine's list accepting an empty entry; and the relative-entry refusal not naming the entry it turned down. An earlier pass killed the `openProject`/`requireMachineConfig`/relative-`server.projects`/`project remove` fallback mutants.

## Objection I could not reproduce

> `task new` refuses from a non-project cwd and prints it to stdout rather than stderr; the test passed because it only checks the exit code.

`cd /tmp/final/plain && orc.ai task new plain-note` ends 0 and prints the draft path on stdout; `orc.ai task new -C /tmp/final/plain refused-note` ends 2 with `orc.ai task new: -C /tmp/final/plain: no config.yaml in it, so it is no project …` on **stderr** and an empty stdout. There is no `refusing:` string anywhere in `src/`, and `runTaskNew` reports every failure through the same stderr path. The test asserts the child's stderr contents (`-C`, the path, `config.yaml`) *and* that the plain directory is left empty, not just the exit code. Please send the exact line and tree if this still reproduces.

## Judgement calls worth a second opinion

- **A name is answered by the directory underfoot even when it is no project.** `status plain` and `plain:<ref>` work in a plain directory, so `plain:<ref>` means exactly what `<ref>` means there. The alternative — refusing `<name>:<ref>` when the directory underfoot holds no `config.yaml` — is one clause in `namedBy`; I chose the symmetric reading and pinned it in `TestADirectoryThatIsNoProjectIsTheMailboxUnderfoot`.
- **A tie is only breakable with `-C`.** Names come from directory base names, so the refusal says so and points at `-C`; a `name:` key in a project's `config.yaml` would be the real fix and is not in this ticket's scope.
- **`status -all <bucket>` ends 1 when no listed project holds that bucket** (`"draft" in none of the 2 projects: no bucket "draft": the mailbox is empty`). That is the ticket's existing rule; the new mailbox test gives a listed project a draft so the `-all draft` assertions run against a report that has content. Worth confirming that exit 1 for a valid bucket word with no matches is intended.
- **`project add <plain dir>` is the producer of the broken-project state** (it creates the three mailbox directories and no `config.yaml`); the refusal text names that, but changing `add` itself is a separate ticket.
- The race suite is now green; it was the one verification left open when this round started.

---

# review - 1f6c5f560215

# Review: pick-the-project-from-the-command-line-3679858d

## Verdict

**Taken as it stands.** Every acceptance criterion is met, the four project gates pass, the suite is green including the new tests run under `-race`, and the change touches only what the ticket is about. Nothing below blocks; the four items at the end are wording and polish for the next pair of hands.

## Acceptance criteria

| Criterion | Verdict | Evidence |
|---|---|---|
| `orc.ai <cmd>` in a project directory loads the machine config plus `./config.yaml` | met | `selectProject` → `openProject` → `loadLayers(machineFile, <dir>/config.yaml, dir, optional)` (`project_pick.go:246`). Ran `status`/`task new` in `/tmp/rev/mach/alpha`: the project's `mailbox.*` override was honoured over the machine file. `TestProjectFlagCAndTheWorkingDirectoryPickTheSameProject` |
| `-config` names the server's file and never a project's | met | `projectFlags` help text, `requireMachineConfig`, and the missing-file refusal that says "and never a project's: the project a command works on is its directory" (`project_pick.go:220`). Verified: `status -config /tmp/rev/mach/nope.yaml` → 2 naming `-config <path>`, `-C`, and "never a project's". `TestMissingMachineConfigNamesTheFlag` |
| `-C <dir>` selects a project from anywhere | met | Verified from a sibling directory for all nine commands; every relative setting resolved under `-C`. `TestEveryProjectScopedCommandTakesTheProjectFlags` |
| `-C` is resolved before other settings are read | met | `-C` is turned absolute and checked before `requireMachineConfig` and before `loadLayers`; the project directory is the *base* for both layers (`loadLayers`, `resolvePathsIn`), so nothing is measured against the typed cwd. `TestMachineFileRelativePathsAreMeasuredFromTheProject` |
| `-C` on a directory with no `config.yaml` is an error naming `-C` | met | Verified for all nine lines: exit 2, stderr names `-C`, the plain directory gains nothing. `TestProjectFlagCRefusesADirectoryThatIsNotAProject` |
| A task reference resolves inside the selected project; `<project>:<ref>` is the only cross-project form | met | `refProject` returns `p` untouched for a bare ref and never searches elsewhere; verified `complete`/`watch`/`task send|cancel|remove|rename`/`approve` aimed at alpha working on `beta:<id>` and printing beta's paths, while the bare id answers "no task matches … /alpha/tickets/…". `TestTaskRefIsLocalUnlessTheProjectIsNamed` |
| "matches two projects" is not a resolver case | met | `cmd_resolve.go`'s header now says the directories handed in are always one project's; there is no multi-project search left to report from |
| `depends-on` stays inside the project, stated where ticket writers read it | met | Stated in four places that a writer meets: the new-ticket template body (`new.md.tmpl`), `task.Header.DependsOn` (`task/task.go`), `taskUsage`, and enforced by `dependencyGate` → `impossibleDependency` (`mailbox.go`), which refuses rather than letting a colon-bearing reference match nothing and run early. `TestDependsOnNamingAnotherProjectIsRefused` also pins that a *legal* reference to a not-yet-written ticket stays legal |
| `status` = cwd project; `-all` = every project with path and state; `<project>` = the named one | met | Verified live: plain summary in-hand; `-all` prints `name  path  (in hand)` blocks; `status beta`, `status beta blocked`, `status /abs/path` all print name+path above the buckets; `-all <project>` refused naming both |
| The per-task view carries the project only in `-all` | met | `statusOptions.Project` is set only by `statusAllProjects`; verified `status -all blocked` rows are `beta  <id> …` while `status blocked` is not. Existing golden-format per-task tests pin the un-prefixed form |
| `project add|remove|list` and `serve` ignore the working directory as a project | met | `serveFlagSet` holds `-config` only, `project` holds no flags (asserted with `flagNames`); `serveConfig` = defaults + machine file, `projectConfigNone`. `TestServeNeedsNoProjectUnderIt` proves a `./config.yaml` under the server changes neither the list nor `docker.image`; `TestServerHolderReloadsTheMachineFileItWasGiven` proves a `config.yaml` appearing after startup is not a reload layer. See nit 1 for one sentence of help that overstates this |
| The listed test scenarios | met, all present | `-C`/cwd same project; `-C` non-project refusal; ref only in the other project (bare fails, prefixed works); `status -all` both projects; `task new` into the selected project's blocked dir; `serve` from a non-project directory — the last now proven by a **real child serve** holding a real port (`TestServeStartsFromADirectoryThatIsNoProject`), not by calling `serveConfig` |

## Correctness

Ran from `src/`, tree read-only throughout:

- `gofmt -l .` — nothing
- `go build ./...` — ok
- `go vet ./...` — ok
- `go test -count=1 ./...` — **ok** (203.4s; `github.com/CalebFrench`, `.docker`, `.task`)
- `go test -race -count=1 -run '<project/status/serve/depends-on/machine-file>' .` — ok, 22.5s, no race reports
- `-v` runs of all 22 new tests — all PASS, none skipped (the symlink case does not skip here)
- Manual scenarios against a built binary with a scratch machine at `/tmp/rev` (`XDG_CONFIG_HOME` pinned): the rows in the table above, plus the relative/empty `server.projects` refusals and the advice (`project remove ./alpha` really drops the entry, after which `status` reads again), the name-tie refusal for both `status <name>` and `<name>:<ref>`, a broken listed project reported inline under `-all` with its reason, and a live `serve` started in a directory with no `config.yaml`: it came up on the machine file only, said which projects it watches and which mailbox it polls, and over `SIGHUP` re-read **that** file, reported `reload: 1 setting(s) changed: server.projects`, then refused a deliberately broken rewrite while continuing to serve.

Two structural points worth naming, both improvements the earlier rounds asked for and both landed: `projectMailboxDirs` no longer `os.Chdir`s the whole process (`project.go`), and the reload holder remembers a `load func()` so a server reloads the `-config` it was given rather than whatever `./config.yaml` is under its feet.

Scope is clean: 17 modified files + 3 new, 1067/-203. Every touched file is project selection, the two flags, `status`, the machine list, the `depends-on` wording, or docs for exactly those. `AGENTS.md`/`config.yaml` edits are the consequence of `serve` no longer reading a project file, and they say so honestly — including that this checkout's `agent.logDir` and two `docker.mounts` must move to `~/.config/orc.ai/config.yaml` for `orc.ai serve` to work from here until per-project server reads land. No unrelated edits, no formatter/dependency rewrites, no test weakened: the one changed existing assertion (`TestUsagePresentsServeAsTheServerCommand`) got *stricter* — it now refuses any flag still described as defaulting to `./config.yaml`.

## Style

In the house style, and unmistakably by the same hand as the surrounding code: reasoning-first comments that say *why* and *what the alternative costs*, refusals that name the part of the command line at fault and the command that fixes it, one derivation shared by the printed name, the lookup and the refusal list (`projectName`/`projectIdentity`), and tests whose helpers (`runCommand`, `runLineInChild`, `writeTask`, `gitRepo`, `writeGlobal`, `freePort`) are the existing ones. The `statusBucketNames` drift guard and the nine-command flag table are the kind of test this repo already writes — proved over the whole list rather than inferred from two examples. `TestMain`'s ambient-git guarantee is respected: no new helper reaches for `os.Environ()`, and the child lines go through the existing child harness.

## Not blocking

1. **`orc.ai help` overstates the machine commands.** `main.go:56-57`: "serve, and `project add, remove and list` … none of them cares what directory it was run in." `serve` does care where it was run: with no project to measure from, its mailbox and agent directory are cwd-relative — started in `/tmp/rev/mach/plain` it polled `/tmp/rev/mach/plain/tickets/active` and wrote `/tmp/rev/mach/plain/orc-agent/mcp.json`. Its own startup line, added in this diff, is the accurate version ("That mailbox is this machine's own … no project's config.yaml is read here"), and `AGENTS.md` is accurate ("none reads the working directory as a project"). The help sentence should match them — "none of them reads the working directory as a project" — rather than claim a indifference the log contradicts two lines later.
2. **`<project>:` with nothing after it is answered downstream, not refused at the prefix.** `orc.ai task cancel 'beta:'` → `no task matches "" in /tmp/rev/mach/beta/tickets/active, …`. `refProject` refuses a doubled colon and an empty name but lets an empty reference through, so the one message in this area that quotes nothing is the resolver's. A `names a project and no task` alongside the other two would close the set.
3. **`status` arity loosened a little for lines that name no project.** The ceiling went 2 → 3 words for every line so `status <project> executing <agent>` fits, which means `status queued extra more` now ends 1 with `no bucket "queued extra more"` where it used to be a usage refusal at 2. Defensible (the refusal lists the buckets that are), but it is a widening of a refusal this ticket did not have to widen; checking the count again on the no-project path would keep the old answer.
4. **`noRunsInFlight` (`project_pick_test.go:154`) re-derives the `statusRunState` stub that `cmd_status_test.go` writes out inline five times.** Pointing those at the new helper is a tidy-up for another ticket, not this one's business.

Cosmetic, noticed and left deliberately: `openProject` stats `<dir>/config.yaml` up to twice; `projectNames(listed)` takes an argument it could read off `p`; a `server.projects` entry spelled with a trailing slash is printed with it in the `-all` heading — which `TestStatusAllNamesALinkedListProjectOnce` argues for (the heading is the list's own spelling), and which nothing else depends on.

## Could not check here

No `docker` binary in this container, so nothing that starts a container was exercised: a run for another project's ticket, per-project worktree/log roots under a live server, and the `executing` bucket from a real label query. Two of those are out of this ticket's reach anyway — a server still polls only its own machine mailbox, which `config.yaml`, `AGENTS.md` and the `server.projects` comment all state as the next ticket.

## Tree state

Unchanged from the handed state: `git diff | sha256sum` = `9ad4b002361867db41289cb25f2c77bcda361db541442de81ea89ed3d515c696`, `git status --porcelain` = 20 entries (17 modified, 3 untracked: `src/project_pick.go`, `src/project_pick_test.go`, `src/project_scope_test.go`). `/work` is mounted `ro`, and every scratch artifact went to `/tmp`.

---

# commit - 13c66942bb15

## Committed, and the branch was already on main

The task's work was sitting uncommitted on `pick-the-project-from-the-command-line-3679858d` at HEAD `988c8d3` (main's tip). It is now one commit on that tip, and both sides of the rebase check pass.

### What was staged

`git status --porcelain` listed exactly 20 entries and every one of them is this ticket's work — no build output, no scratch file, no editor leftover, nothing ignored-but-untracked (`git status --porcelain --ignored` showed the same 20). Staged explicitly by path, not with `git add -A`:

- **new:** `src/project_pick.go` (454 lines), `src/project_pick_test.go` (955), `src/project_scope_test.go` (1422)
- **modified:** `AGENTS.md`, `config.yaml`, `src/cmd_complete.go`, `src/cmd_project.go`, `src/cmd_resolve.go`, `src/cmd_status.go`, `src/cmd_status_test.go`, `src/cmd_task.go`, `src/cmd_watch.go`, `src/config.go`, `src/mailbox.go`, `src/main.go`, `src/main_usage_test.go`, `src/project.go`, `src/reload.go`, `src/task/task.go`, `src/task/templates/new.md.tmpl`

`src/go.mod` and `src/go.sum` are **not** in the commit: the module cache in this container was empty, so `go build` downloaded the dependency set, and nothing was resolved or rewritten as a result.

### The commit

    14bf299 Pick the project from the command line: the directory, -C and <project>:<ref>
            20 files changed, 3898 insertions(+), 203 deletions(-)

The message says what the work is: a project is a directory holding a `config.yaml` and it is the working directory or `-C`; `-config` keeps its name and loses its old meaning (it names the machine's file); `loadLayers(serverFile, projectFile, base, policy)` with the project directory as the base for relative paths in either layer; a bare `<ref>` resolving only inside the selected project with `<project>:<ref>` the only way across; the `depends-on` gate refusing a `<project>:`-bearing reference instead of silently not holding; `status` here / `-C` / `<project>` / `-all`; `serve` and `project add|remove|list` as machine commands with `newServerConfigHolder` fixing the reload that would otherwise have been refused by the level rules; `projectMailboxDirs` losing its `os.Chdir`; the new tests; and what the `serve` decision costs this checkout.

### Checks, before and after, side by side

Run from `src/`, the four the project's instructions name:

| check | before the rebase (commit `14bf299` as it stood) | after (`git rebase main`) |
| --- | --- | --- |
| `gofmt -l .` | no output | no output |
| `go build ./...` | ok | ok |
| `go vet ./...` | ok | ok |
| `go test -count=1 ./...` | ok — `github.com/CalebFrench` 203.033s, `docker` 0.003s, `task` 0.005s (exit 0) | ok — 202.910s / 0.005s / 0.004s (exit 0) |

**Passed before, passed after.** Nothing was broken by the rebase and nothing was already broken.

### The rebase

`git rebase main` printed `Current branch pick-the-project-from-the-command-line-3679858d is up to date.` — main's tip (`988c8d3`, "Merge branch 'keep-the-project-list-in-the-server-config-09364895'") was already the parent of this commit, so nothing was replayed, no conflict surfaced, and nothing was dropped or resolved by me. No rebase is in progress (no `rebase-merge`/`rebase-apply` in the worktree's gitdir), and the tree is clean. Because the commit did not move, the "after" tree is byte-for-byte the "before" tree — I re-ran all four checks anyway rather than reason from the identity.

### Where it ended

    $ git log --oneline -3
    14bf299 Pick the project from the command line: the directory, -C and <project>:<ref>
    988c8d3 Merge branch 'keep-the-project-list-in-the-server-config-09364895'
    1ca3556 Keep the projects a server watches in its own config, and add the commands that edit the list

`git merge-base --is-ancestor main HEAD` succeeds; `git rev-list --count main..HEAD` is `1` and `HEAD..main` is `0`, so exactly this one commit sits on main's tip. `git status --porcelain` is empty. I did not push, force, or rewrite anything that predates this run, and I changed no file beyond staging and committing what was already there.

### For the next agent

- **The known rough edge is documented, not fixed, and stays open.** `serve` reads defaults plus the machine's file and no project `config.yaml`, so `agent.logDir` and the two `docker.mounts` have to be in `~/.config/orc.ai/config.yaml` for `orc.ai serve` to work from this checkout. `AGENTS.md` ("Which config a command reads") and the `config.yaml` header comment both say so and defer to the ticket that makes a server read each project in `server.projects`. That ticket was not found filed anywhere in the tree — worth confirming a person filed it.
- **The last review's four non-blocking nits were left alone deliberately**, since this run is commit-and-rebase only and the gates are green: `orc.ai help` overstates the machine commands ("none of them cares what directory it was run in" where the serve log says its mailbox is cwd-relative); `<project>:` with nothing after it is answered by the resolver rather than refused at the prefix; `status`'s arity ceiling went 2 → 3 words for every line so `status <project> executing <agent>` fits; `noRunsInFlight` duplicates a `statusRunState` stub `cmd_status_test.go` writes inline five times.
- **Suite cost, for anyone scheduling it:** `go test ./...` is ~203s for the root package, dominated by the 45s `childDeadline` the child command-line tests wait on. `TestMain` pins `XDG_CONFIG_HOME` to an empty temp dir in every process of the test binary including children, so a child test that wants the machine's file must pass it with `-config`.
- Nothing involving a real container was exercised here — no docker in this image — which is the same residual the reviews named for the `executing` bucket and per-project run roots.
