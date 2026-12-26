---
id: let-a-project-say-how-it-is-checked-b6aa28e0
agent: commit
priority: 3
decisions: 2
history:
  - {run: 916fab6ffbc8, agent: coder, start: "2026-12-21T00:30:55.435924732Z", end: "2026-12-21T03:52:54.806935149Z",
    exit: 143, cancelled: true}
  - {run: cea907b97deb, agent: coder, start: "2026-12-21T03:54:07.720327968Z", end: "2026-12-21T04:35:15.308224348Z",
    exit: 0}
  - {run: f68f7d82f83f, agent: review, start: "2026-12-21T04:35:16.907653255Z", end: "2026-12-21T04:52:06.575838442Z",
    exit: 0}
  - {run: 8d7825e32b51, agent: coder, start: "2026-12-21T04:52:10.540784683Z", end: "2026-12-22T02:17:28.234782498Z",
    exit: 0}
  - {run: 4cb5dd4618c4, agent: review, start: "2026-12-22T02:17:29.869473737Z", end: "2026-12-22T02:39:44.202020767Z",
    exit: 0}
  - {run: ace74b1f0cca, agent: commit, start: "2026-12-22T02:40:55.341673706Z", end: "2026-12-22T02:58:34.379334455Z",
    exit: 0}
---
# let a project say how it is checked

## Description

`orc.ai complete` merges a finished ticket's branch into `main` and then runs the checks a merged main has
to pass before the ticket may move. Those checks are Go commands, hardcoded:

```go
{"go", "build", "./..."}, {"go", "vet", "./..."}, {"go", "test", "./..."}, gofmt -l .
```

That is this project's build baked into the orchestrator. A Python, Rust or Node project gets one of two
wrong answers: a red main because `go` is not installed, or - worse - a green one because something called
`go` happened to exist. Everything else orc.ai knows about a project comes from the project's
`config.yaml`; this is the one place it pretends to know the language.

It also drags a host toolchain behind it: those commands run in the server process, so the machine needs
`go` and a C compiler for cgo, which is why a server started from a bare shell refuses every completion
with `exec: "go": executable file not found in $PATH` and then `cgo: C compiler "gcc" not found`.

## Acceptance criteria

- A project declares its own check as a project-level setting, beside `docker.workDir` and the mailbox:

  ```yaml
  checks:
    # how this project decides its tree is sound. Run after the merge, from the work
    # directory, as one shell script; the first non-zero exit fails the completion.
    run: |
      go build ./...
      go vet ./...
      test -z "$(gofmt -l .)"
      go test ./...
  ```

- The check runs **in a container from `docker.image`**, with the repository mounted read-only and its
  caches under `/tmp`, so the host needs no toolchain and nothing the check makes can land in the tree.
  `checks.image` may name another image; unset means the project's `docker.image`.
- **No default.** A project that declares no `checks.run` has `complete` refuse, naming the setting and the
  file it should be in: a merge nobody checked must not look like a merge that passed. An explicitly empty
  command is refused too, for the same reason - "no checks" is a decision a person writes down as one.
- Every failure is reported, not the first: the whole output of the script goes into the refusal, and main
  is reset to its pre-merge commit as it is today.
- The hardcoded list goes, and with it the two things that existed only to serve it: the `dirtyFiles`
  snapshot-and-delete that took back the files `go build` left in the tree, and the `gofmt -l` special case
  (its exit code is zero while naming files, which is why the project now writes `test -z "$(gofmt -l .)"`
  itself).
- The usage text and the docs stop promising that a completion builds and tests Go: they say the project's
  own check runs, and where it is declared.
- If the daemon or the image cannot be reached, `complete` refuses with that reason, before the merge: a
  completion that cannot run the check must not merge and then shrug.
- Tests: a project's script runs in the image with the repository read-only and its exit code decides the
  completion; a failing script resets main and names every line of its output; a project with no
  `checks.run` is refused before the merge, naming the setting; `checks.image` selects another image; and
  nothing in the repository is modified by a check that writes files, because it cannot write.

## Plan

Three pieces:

1. **The setting.** `checks: {run, image}` on the project config, validated at load the way `docker.mounts`
   is, classified as project-level by the split that already exists, and reloadable because a change
   reaches the next completion.
2. **Running it.** The completion gains one call that starts a container from the project's image, mounts
   the repository at the work directory read-only, sets `GOCACHE`/`TMPDIR` under `/tmp`, and runs
   `sh -e -c "$run"` there. `docker.ContainerSpec` needs an entrypoint override for it - the image's
   entrypoint is `pi`, so the check has to say what it runs rather than lean on `Cmd`.
3. **Deleting the old gate.** `postMergeCheck`'s command list, the `dirtyFiles` snapshot and the `after`-diff
   removal all go; what stays is "collect the failures, reset main, say what failed".

## Notes

Out of scope: what a project's check *should* be. The commit agent still reads the project's own
instructions for the checks it runs before and after its rebase, and this ticket does not change that -
it only makes the gate after the merge as project-agnostic as the agent in front of it.

Related, and the reason this is worth doing before the next deploy: today's server has to be started with
`go` on its PATH and `CGO_ENABLED=0` because there is no C compiler on this host, which is an accident of
where the toolchain happens to live rather than anything the project asked for. With this, a completion
needs Docker and the image, which it already needs for everything else.

---

# orc.ai (cancel) - 916fab6ffbc8

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 916fab6ffbc8
Log: /home/cfrench/src/orc.ai/logs/let-a-project-say-how-it-is-checked-b6aa28e0/coder-916fab6ffbc8.log

---

# human - edits

That run spent three hours reading and had written one file when it was stopped. Don't repeat it: read what
you need, then write.

- The shape is decided by the ticket above. `checks.run` and `checks.image` on the project config, the
  script run in a container from the image with the repository mounted read-only, and `postMergeCheck`'s
  hardcoded go commands gone. Don't redesign it.
- The files: `src/config.go` for the setting and its validation, `src/cmd_complete.go` for the gate, its
  two call sites and the usage text, `src/docker/docker.go` for the entrypoint field the spec needs,
  `src/cmd_complete_test.go` for the tests. Nothing else is in scope.
- The worktree already has the beginning of this: `src/config.go` grew by 39 lines in that run. Read the
  diff before writing, and keep what is right in it.
- Deleting `dirtyFiles`, the `gofmt -l` special case and the artifact removal is expected, not something to
  reason about at length. The read-only mount is why they go.
- No survey of the package, no re-reading whole files you just read. If something is unclear, ask it in one
  look rather than five.

---

# coder - cea907b97deb

## "let a project say how it is checked" — implemented, uncommitted

`go build ./...`, `go vet ./...`, `gofmt -l .` (prints nothing) and `go test ./...` all pass from `src/`; `go test -race -run 'TestComplete|TestChecks'` passes too. Tree left uncommitted, exactly four files modified: `src/config.go`, `src/cmd_complete.go`, `src/docker/docker.go`, `src/cmd_complete_test.go`.

### src/config.go
- `Checks struct { Run string `yaml:"run"`; Image string `yaml:"image"` }` beside `docker.workDir`, documented as the project's own gate: run as one `sh -e` script from the repository's root, in a container made from `checks.image` (or `docker.image`) with the repository read-only and caches under `/tmp`; first non-zero exit fails the completion and the whole output goes into the refusal.
- `validateChecks()` (called after `validateMounts`) refuses `checks.image` with no `checks.run` — half a setting. It deliberately does **not** refuse an unset `checks.run` at load: a directory can be watched, listed and `status`-ed before it has written its check, and only `complete` asks.
- `projectFile string` (unexported, like `loadedFrom`), set in `loadLayers` whether or not the file was read, resolved the way the load measures the project. It exists so a refusal can name the file to write the setting in.

### src/cmd_complete.go
- `postMergeCheck` is gone: no hardcoded `go build`/`go vet`/`go test`, no special `gofmt -l` case, no snapshot-and-delete of check artifacts.
- Pre-merge, after the dirty-tree refusals and before `rev-parse HEAD`: `resolveChecks(cfg)` then `check.reachable()`. A project with no `checks.run` (unset **or** whitespace-only, refused in the same words) is refused naming `checks.run` and its `config.yaml`; a daemon that will not answer, or has no image, is refused with the daemon's own reason. Nothing has been merged at either refusal.
- `projectCheck{script, image}` with `reachable()`, `containerSpec(repo)` and `run(repo)`: image `checks.image` else `docker.image`; `Entrypoint: [sh]`, `Cmd: [-e -c <script>]`; `WorkDir: /work`; repository bind-mounted read-only at `/work`; `HOME=/tmp`, `GOCACHE=/tmp/go-build`, `TMPDIR=/tmp`; `User` = host `uid:gid`; **no** `managed-by` labels, so a check container holds no agent slot. Its whole combined output is kept; non-zero exit is a refusal that resets `main` to the pre-merge commit as before.
- `docker.ImageReady(ctx, image)` (ping + inspect, pulls nothing) is the probe, behind a package var `imageReady` like every other daemon call. `checkProbeTimeout` = 10s bounds the probe only; the script itself runs as long as the project's script takes.
- `completeUsage` no longer promises Go checks: it names the project's own check, says where it is declared, that it runs after the merge in a container with the repository read-only at `/work` and caches under `/tmp`, and adds the two pre-merge refusals.

### src/docker/docker.go
- `ContainerSpec.Entrypoint []string`, passed into the container config. Needed because this image's entrypoint is pi, so `Cmd` alone would be an agent run rather than a check.

### src/cmd_complete_test.go — the five required cases
`goModuleIn` stays; the 13 `LookPath("go")` skips are gone (nothing in these tests runs `go` any more). The fixtures give the project `checks.run: exit 0`, `docker.image: orc-ai-test` and a `projectFile`, and stand in a daemon (`checkDaemon`, modelled on `fakeMachine`) for the two calls: the probe records the image and answers `probeErr`; the container runs the spec's own entrypoint/args **for real** with the host `sh`, in the directory the spec's mount names, with the spec's env — so exit codes and output are real, and the spec is recorded.

1. `TestCompleteRunsTheProjectsCheckOnTheMergedMain` — script passes only on the merged tree (`test -f feature.txt` + `test -f src/main.go`); asserts image, `WorkDir=/work`, mount source = repository, `ReadOnly`, `[sh] [-e -c <script>]`, caches under `/tmp`.
2. `TestCompleteResetsRedMain` — the project's script writes on stdout and stderr and exits 1; the refusal must carry every line (`--- FAIL: TestBad`, `intentionally red`, `FAIL`, `exit 1`); `main` back at the pre-merge commit, tree clean, branch/worktree/ticket untouched.
3. `TestCompleteRefusesAProjectWithNoChecks` — unset and whitespace-only `checks.run`: refusal names `checks.run` and the project file, `main` never moved, **zero** probes and zero containers asked for, ticket still in `blocked/`.
4. `TestCompleteChecksImageIsTheImageTheCheckRunsIn` — probe and container both name `python:3.13` and nothing else.
5. `TestCompleteCheckWritesNothingToTheTree` — the check tries to write `check-artifact.txt` into the tree and to use `GOCACHE`/`TMPDIR`; completion succeeds, `git status` clean, artifact absent, cache files real (and removed on cleanup).

Also: `TestCompleteRefusesWhenTheImageCannotBeReached` (probe fails → before merge, nothing landed), `TestCompleteResetsMainWhenTheCheckCannotRun` (daemon refuses the container after the merge → `main` reset, refusal says "could not run"), and `TestChecksIsTheProjectsOwnSetting` (the yaml: written → script+image; `image` alone → load refused; absent → loads, and `resolveChecks` refuses naming the file).

**Mutation-checked**, each mutation reverted: mount `ReadOnly: true`→`false` fails tests 1 and 5 (artifact really lands and the tree comes back dirty); dropping `Entrypoint` fails 1 and the ordinary merge test; ignoring `checks.image` fails 4; removing the pre-merge gate fails 3 and the unreachable-daemon test; neutering `validateChecks` fails the config test.

### Left for a human (outside the four files)
- **`/work/config.yaml` has no `checks:` block, so `orc.ai complete` on this checkout now refuses until it gets one** — that is the ticket's intended behaviour, and it is a one-block edit I did not make because the file is outside the scope I was given. This repository's module is in `src/`, so it needs:

  ```yaml
  checks:
    run: |
      cd src
      go build ./...
      go vet ./...
      test -z "$(gofmt -l .)"
      go test ./...
  ```
- `AGENTS.md` still says the four commands are run "and so does `orc.ai complete` after it merges"; that sentence is now stale (and the `checks` block above is the honest version of it).
- No test runs a real daemon — there is none in an agent container. Read-only is asserted from the spec plus an emulated write refusal; only a real bind mount can prove `EROFS`, so a daemon-having run is the place to confirm it. The check container also requires `sh` in the image, which is stated in the config docs and in the usage.

---

# review - f68f7d82f83f

## Verdict

**I would not take it as it stands, and the thing in the way is not the code.** The four Go files are right and I would take them as written. What is missing is that the repository which ships this still has not declared its own check: `/work/config.yaml` has no `checks:` block, so `orc.ai complete` — and `finishTicket` in `src/workflow.go:550`, which is the same call — now refuses **every** completion in this project, and `AGENTS.md:151-153` still tells agents that `orc.ai complete` runs the four Go commands. Acceptance criterion 6 names the docs, and criterion 1's yaml block is this project's to write. Both are one-edit fixes the run named and did not make.

Everything below was checked, not read: the tree is read-only for me, so I ran the four gate commands plus `-race`, and did the mutation checks in a scratch copy at `/tmp/scratch`. `/work` is byte for byte what I was handed — 4 modified files, nothing untracked, no stash.

## 1. Acceptance criteria, one at a time

| Criterion | Verdict | Where / what I checked |
|---|---|---|
| `checks: {run, image}` as a project-level setting beside `docker.workDir` | met | `src/config.go:900-930`. Project-level comes free from the denylist split — `serverSettings` (`config.go:702`) lists the five machine settings, `settingLevel` answers projectLevel for everything else, so `checks` needed no registration. Reload works because `configDiff` is reflection-driven (`reload.go:624`) and `restartOnly` does not name `checks`; `configFieldName` skips unexported fields, so the new `projectFile` cannot leak into a reload report. |
| Runs in a container from `docker.image`, repo read-only, caches under `/tmp`; `checks.image` may override | met | `cmd_complete.go:630-668`. Image `checks.image` else `docker.image`; `Entrypoint:[sh]` + `Cmd:[-e -c script]`; `WorkDir:/work`; repo bind-mounted `ReadOnly:true`; `HOME/GOCACHE/TMPDIR` under `/tmp`; `User` = host uid:gid. The entrypoint override is genuinely required — `Dockerfile:15` is `ENTRYPOINT [ "pi" ]`. No `managed-by` label is correct, not an oversight: `CountAgentContainers` filters `managed-by=orc-ai` (`docker/docker.go:303-306`), so a labelled check would eat an `agent.max` slot no gate reserved. |
| No default; unset refused naming the setting and the file; explicitly empty refused too | met | `resolveChecks` (`cmd_complete.go:601-616`), whitespace-only included, naming `checks.run` and `cfg.projectFile`. `projectFile` is set in `loadLayers` whether or not the file was read, measured with `absIn(base, …)` like every other path in that load. |
| Every failure reported; whole output in the refusal; main reset as today | met, with one nuance | `run()` keeps the combined output and reports `exit N`; the `reset --hard preMerge` path is untouched. Nuance: `sh -e` stops the script at its first failing command, so "every failure" is only as complete as the project's script makes it. That is what the ticket asked ("the first non-zero exit fails the completion") and the config doc says so, so I record it as faithful, not wrong. |
| Hardcoded list gone, with the `dirtyFiles` snapshot-and-delete and the `gofmt -l` special case | met | `postMergeCheck` deleted; `grep -rn postMergeCheck src/` is empty. `dirtyFiles` survives only for the two pre-merge dirty-tree refusals it always served — correct, that was never the snapshot. |
| Usage text and docs stop promising Go checks | **usage met, docs not** | `completeUsage` is rewritten properly (what runs, where declared, read-only at `/work`, caches under `/tmp`, both pre-merge refusals). `AGENTS.md:151-153` still reads "The commit agent runs the same four, and so does `orc.ai complete` after it merges" — now false, and it misleads exactly the agents the ticket says read it. AGENTS.md is the only `.md` in the repo. |
| Daemon or image unreachable → refuse before the merge, with that reason | met | `reachable()` before `rev-parse HEAD`; `docker.ImageReady` pings then `ImageInspect`s and pulls nothing (deliberate, and documented). `checkProbeTimeout` bounds the probe only. |
| The five named tests | met | All five present: `TestCompleteRunsTheProjectsCheckOnTheMergedMain`, `TestCompleteResetsRedMain`, `TestCompleteRefusesAProjectWithNoChecks`, `TestCompleteChecksImageIsTheImageTheCheckRunsIn`, `TestCompleteCheckWritesNothingToTheTree`; plus unreachable-image, container-refused-after-merge, and the config-file test. |

## 2. Is it correct

`go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test ./...` all pass from `src/` (211s), and `go test -race -run 'TestComplete|TestChecks'` passes. Nothing in the suite depends on a docker daemon; the 13 `LookPath("go")` skips are gone and 15 tests became 21.

**I re-ran the run's mutation claims rather than trusting them. All five hold** (scratch copy, each reverted):

| Mutation | Result |
|---|---|
| mount `ReadOnly: true` → `false` | fails test 1 *and* test 5 — the artifact really lands and `git status` comes back dirty |
| drop `Entrypoint: []string{"sh"}` | fails test 1 and every ordinary merge test |
| `resolveChecks` stops refusing an unset run | fails `TestCompleteRefusesAProjectWithNoChecks` and the config test |
| ignore `checks.image` | fails test 4 and the config test |
| neuter `validateChecks` | fails the image-without-run load refusal |

So the tests are sensitive to the properties they claim, not merely green.

Nothing outside the four files named by the ticket was touched.

**What I would change, in the order someone should fix it:**

1. **`/work/config.yaml` — add the `checks:` block (blocking).** Without it this project cannot complete a ticket, and the workflow piles them up in `blocked/`. The run's proposed block is right, and the `cd src` in it is load-bearing, not decoration: the check starts at the **repository root**, not at `docker.workDir`, so the ticket's own example block transcribed literally would fail here — I confirmed `go build ./...` at `/work` dies with `directory prefix . does not contain main module or its selected dependencies`. Say that out loud in the block's comment, because the next person will copy the ticket's example.
2. **`AGENTS.md:150-153` — replace the stale sentence (blocking, same criterion).** The `checks` block above is the honest version of "and so does `orc.ai complete` after it merges".
3. **No real-daemon proof of the two properties the design rests on.** Read-only is asserted from the spec plus an emulated refusal, and `Entrypoint` is asserted from the spec. The `docker` package already keeps its daemon-gated tests behind `DOCKER_TEST=1` (`src/docker/run_test.go:16`, `labels_test.go:21`), and an `Entrypoint` case belongs beside `TestRunContainerExtraHosts`: entrypoint overrides the image's `pi`, and a read-only bind refuses a write with `EROFS`. The run said this itself; it is the one gap that can only be closed by a run that has a daemon, so it should be recorded as a follow-up and not silently accepted.
4. **Wording of the unset refusal** (`cmd_complete.go:608`): "checks.run is set to nothing in %s" is also what a project that never set it reads. "not written in … (or written empty)" would tell the truth in both cases. The criterion (name the setting and the file) is met either way.
5. **Same tone, one step later**: when the daemon refuses the container after the merge, the top line is still "the merged main fails its checks" with "the project's check could not run: …" buried under it (`cmd_complete.go:281-283`). A person reads the first line and goes hunting for a red suite. Distinguish the two at the top level.
6. **`run()` passes `context.Background()`** (`cmd_complete.go:674`). A Ctrl-C during a long check kills the process before `RunContainer`'s deferred `ContainerRemove`, and because the container is deliberately unlabelled, neither `status` nor the stuck pass will find it. Bind the context to the command's signals, or note the orphan in the usage text.
7. **`docker: {image: ""}` written explicitly** leaves a blank image and the probe answers `the docker daemon has no image : …`. `docker.image` has a built-in default so this takes deliberate blanking, but a guard in `resolveChecks` naming both settings would read better than an empty `%s`.
8. **Test hygiene**: `TestCompleteCheckWritesNothingToTheTree` writes `/tmp/go-build` and `/tmp/orc-check-test-<pid>.txt` on the host — outside `t.TempDir()`, because the spec's cache paths are literal `/tmp` and only the file is cleaned up. Substitute a temp dir for the cache dir in that one test's write path.
9. **Two small duplications, neither blocking**: `checkWorkDir = "/work"` is a new named constant for a path `agent.go` still spells as a literal in three places (the automatic mount at 657, `GIT_WORK_TREE=/work` at 886, the log line at 394); and `GOCACHE=/tmp/go-build` is the last Go-ism left in the gate — `HOME=/tmp` already moves Go's cache out of the tree and `TMPDIR` covers everyone else. The ticket's plan asked for it by name, so keep it, but it is worth knowing it is the one non-language-neutral variable in that list.

## 3. Is it written the way the rest of this code is written

Yes, and closely. The comments argue *why* in the house's voice (the "one of two wrong answers" paragraph, the no-labels reasoning, the stand-in daemon's confession of what it cannot prove), the config fields carry the live/reload/restart vocabulary the `OrcAiConfig` doc demands, and the refusals name setting-plus-file the way `validateMounts` and `validateChecks` siblings do. `checkDaemon` is modelled on `fakeMachine` as the comment claims. The usage text is wrapped at 76-78 in step with the block around it.

One style deviation, cosmetic and the only thing I would ask for on style: **the new prose comments in `src/cmd_complete.go` wrap at about 88 columns where that file wrapped at about 76** — 4 comment lines over 79 before, 58 now. Re-wrap the new blocks (`projectCheck`'s header, `containerSpec`, the two in `completeTaskLocked`, and the file header at lines 4-6) to the file's own width. For calibration, `config.go` has always run to 92, so the repo is not uniform — this is about matching the file being edited, not a rule.

## What the next agent needs

The code is done and I would land it. Add the `checks` block to `/work/config.yaml` **with the `cd src`** and explain in its comment that the script starts at the repository root, fix `AGENTS.md:150-153`, and then this is complete. Items 3-9 above are judgement calls and nits, in that order, not gates. The work is still uncommitted in the worktree, which is the commit agent's errand, not a finding.

---

# coder - 8d7825e32b51

## What changed

Six files, uncommitted, as the ticket asked (`git status --porcelain` shows exactly these, no untracked strays):

**`src/config.go`** — new `Checks` block on `OrcAiConfig`: `checks.run` (the shell script the merged tree has to pass) and `checks.image` (the image to run it in). No default for either. `validateChecks` refuses `checks.image` with no `checks.run` at load; an *unset* `checks.run` is deliberately not a load error — it is refused by the one command that asks about it, so a directory without a check is still watchable and `status`-able. New unexported `projectFile` so a refusal can name the file to write the setting in.

**`src/docker/docker.go`** — `ContainerSpec.Entrypoint` (the project image's entrypoint is pi; `Cmd` alone would be arguments to pi rather than the check) and `ImageReady(ctx, image)`, a ping-plus-inspect probe that pulls nothing, returning the daemon's reason as an error.

**`src/cmd_complete.go`** — the gate is the project's script, not four Go commands:

- pre-merge: `resolveChecks` refuses unset/empty `checks.run`, naming the setting and the project's config file; `reachable()` refuses when no daemon answers or the image is not there.
- post-merge: `projectCheck.containerSpec` runs `sh -e -c <script>` with `WorkDir: /work`, the repository bind-mounted **read-only** at `/work`, `HOME`/`GOCACHE`/`TMPDIR` under `/tmp`, host uid/gid, and deliberately no managed-by labels (a check container is not a run and must not hold a gate slot).
- a red check resets `main` to its pre-merge commit, leaves the ticket in `blocked/`, and puts the *whole* script output in the refusal.
- new `checkNotRun` type distinguishes "the container never ran" from "the suite said no", so the first line of the refusal doesn't send a person hunting for a red suite that is not red; `completeUsage` says all of this instead of promising hardcoded Go checks.
- deleted: the hardcoded `go build`/`go vet`/`gofmt`/`go test` runner, `dirtyArtifactFiles`/`deleteArtifacts`, and the `gofmt -l` filename special case. (`dirtyFiles` stays — the dirty-main refusal still needs it.)
- rewrapped the changed comment paragraphs to the file's own width (HEAD max 83, now 83; the new prose had run to 87).

**`src/cmd_complete_test.go`** — coverage for the criteria: the project's script runs on the merged main and its output reaches the refusal; unset/empty/whitespace-only `checks.run` refused pre-merge naming the setting and file; unreachable daemon refused pre-merge; `checks.image` overrides `docker.image` and is refused alone at load; red check resets main; check-could-not-run resets main and says "never checked at all"; the check spec (entrypoint, `sh -e -c`, read-only mount, root workdir, caches under `/tmp`). `TestCompleteCheckWritesNothingToTheTree` now asserts the read-only mount plus the `/tmp` cache settings and keeps its scratch in `t.TempDir()`. Comments rewrapped to the file's own max (80).

**`config.yaml`** — this repository now declares its own check, so `complete` works on this project: `checks.image` unset (rides `docker.image`), and `run` = `cd src` → build → vet → the two-line gofmt pair → `go test ./...`, with the reasoning written above it (`cd src` is load-bearing because the script starts at the repository root; `gofmt -l .` exits 0 on its own, so a bare `gofmt -l .` under `sh -e` never fails the check; `-e` stops at the first failure, so a script wanting every failure has to collect them).

**`AGENTS.md`** — dropped the false claim that `orc.ai complete` runs "the same four" hardcoded commands; the paragraph now points at `checks.run` as the thing that defines the gate, and a new "What a completion checks" section states where the refusal happens, where the container runs, that the tree is read-only, and why there is no artifact snapshot any more.

## Verification

From `src/`, all four gates: `go build ./...` OK, `go vet ./...` OK, `gofmt -l .` silent, `go test -count=1 ./...` → `ok github.com/CalebFrench 211.381s`, `ok .../docker`, `ok .../task`. `go test -race -count=1 -run 'TestComplete|TestChecks' .` → ok.

End-to-end, since `complete` was never exercised against a real container:

- Extracted the `checks.run` script verbatim out of `config.yaml` and ran it exactly the way `projectCheck` does — `sh -e -c`, from the repository root, `HOME`/`GOCACHE`/`TMPDIR` under `/tmp`, against a `chmod a-w` copy of the tree: it passed end to end. That is the closest a container-less run gets to the real bind mount, and it settles the `cd src` question empirically rather than by argument (`go build ./...` at the repository root fails with "directory prefix . does not contain main module").
- Mutation-checked each new test against the behaviour it owns: read-only→writable fails `TestCompleteRunsTheProjectsCheckOnTheMergedMain` and `TestCompleteCheckWritesNothingToTheTree`; dropping the `checkNotRun` wrap fails `TestCompleteResetsMainWhenTheCheckCannotRun`; making the empty-image refusal unreachable fails `TestChecksIsTheProjectsOwnSetting`.
- Built the binary: `orc.ai complete help` prints the `checks.run` contract; `orc.ai status -C /work` loads the new config cleanly.

## Follow-ups, not fixed

Review nits 3–9 as listed, of which these are the ones worth a ticket rather than a shrug:

- **`checks.run: "true"` is the legal way to complete unmerged-by-choice.** Deliberate: a blank is a mistake, a written `true` is a decision. Worth a line in the docs if anyone trips on it.
- **The check container's context is `context.Background()`**, so Ctrl-C leaves it running to completion. Same shape as a run's container, but a check is seconds long and a person expects the interrupt to take it.
- **`GOCACHE=/tmp/go-build` is Go-specific** in what is otherwise a language-neutral spec. Harmless for non-Go projects, mildly misleading in the code.
- **Explicit `docker.image: ""` with no `checks.image`** reaches the probe with an empty name instead of the named refusal; an unreachable-daemon message answers it either way.
- **`completeUsage` no longer states the exit codes for the check specifically** — it still lists 0/1/2, which is unchanged; only the prose about what is checked moved.
- Nothing was committed, per instructions: the commit agent takes it from here.

---

# review - 4cb5dd4618c4

## Verdict

**I would take this as it stands.** Every acceptance criterion is met, all four gates pass, the tests are genuinely sensitive to the properties they claim (I re-ran the mutation checks myself, nine of them, and reported my own numbers below), and the two blocking items from the previous review — the `checks:` block in `config.yaml` and the stale sentence in `AGENTS.md` — are done, the `cd src` included and verified empirically rather than argued. Nothing I found is a gate. Three items are worth a ticket and are listed in fix order at the end.

The tree is byte for byte what I was handed: 6 modified files, `916 insertions(+), 147 deletions(-)`, no untracked strays, no stash. The mount was read-only for the whole run (`touch .wtest` fails), so every experiment was done in a scratch copy at `/tmp/scratch`, which I confirmed `diff -r`-identical to `/work/src` before and after mutating.

## 1. What I ran, not what I read

From `src/`:

| Command | Result |
|---|---|
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `gofmt -l .` | prints nothing |
| `go test -count=1 ./...` | `ok github.com/CalebFrench 209.870s`, `ok .../docker`, `ok .../task` |
| `go test -race -count=1 -run 'TestComplete\|TestChecks' .` | ok 2.757s |
| `go build -o /tmp/orcai . && orcai complete help` | prints the new `checks.run` contract |
| `orc.ai status -C /work` | loads the new `config.yaml` cleanly ("mailbox is empty") |

**The two things I checked end to end, because they are the ones the whole change rests on:**

- **This project's own gate actually works, as `projectCheck` runs it.** I extracted `checks.run` out of `config.yaml` *with the loader itself* (a scratch test calling `loadConfig("/work/config.yaml")` then `resolveChecks`), so what I ran was the parsed script and not a transcription, and ran it `env -i HOME=/tmp GOCACHE=/tmp/go-build TMPDIR=/tmp PATH=… sh -e -c` from a **read-only** `/work`. Exit 0, `go test ./...` ok in all three packages, cold cache, 3m47s. That settles the `cd src` question on a real kernel: `go build ./...` at the repository root dies with `pattern ./...: directory prefix . does not contain main module or its selected dependencies`, which is exactly the sentence the `config.yaml` comment quotes.
- **The gofmt pair is right and its comment is right.** With an unformatted file present the pair prints `not gofmt clean:` + the filename and exits 1; a bare `gofmt -l .` under `sh -e` prints the filename, reaches the end and exits 0. So the two-line shape in `config.yaml` is load-bearing and documented truthfully.

## 2. Acceptance criteria, one at a time

| Criterion | Verdict | Where, and how I checked it |
|---|---|---|
| `checks: {run, image}` as a project-level setting beside `docker.workDir` | **met** | `src/config.go:900-930` (anonymous nested struct, which is how `docker` is already written), `validateChecks` called after `validateMounts` (`config.go:1147`). Project-level comes free from the denylist: `serverSettings` (`config.go:702`) lists the five machine settings and `settingLevel` answers projectLevel for everything else. Reload works — `configDiff`/`diffValue` is reflection-driven (`reload.go:639`), `restartOnly` (`reload.go:369`) does not name `checks`, and `configFieldName` returns `false` on `field.PkgPath != ""` (`reload.go:721`), so the new unexported `projectFile` can neither leak into a reload report nor panic one. |
| Runs in a container from `docker.image`, repository read-only, caches under `/tmp`; `checks.image` may override | **met** | `cmd_complete.go:657-690`. `Entrypoint: [sh]` + `Cmd: [-e -c script]`, `WorkDir: /work`, repo bind `ReadOnly: true`, `HOME/GOCACHE/TMPDIR` under `/tmp`, `User` = host uid:gid. The override is genuinely required — `Dockerfile:15` is `ENTRYPOINT [ "pi" ]`. |
| No default; unset refused naming the setting and the file; explicitly empty refused too | **met** | `resolveChecks` (`cmd_complete.go:617-636`) trims, so unset, empty and whitespace-only are refused in the same words, naming `checks.run` and `cfg.projectFile`. `projectFile` is set in `loadLayers` whether or not the file was read, measured with `absIn(base, …)` like every other path in that load; a load with no project (`serve`) leaves it empty and the refusal falls back to the words "the project's config.yaml". Verified live: the scratch load printed `projectFile="/work/config.yaml"`. |
| Every failure reported; whole output in the refusal; main reset as today | **met** | `run()` keeps the combined output and reports `exit N`; the `reset --hard preMerge` path is untouched. Nuance, recorded as faithful and not wrong: `sh -e` stops at the first failing command, so "every failure" is only as complete as the project's script — which is what criterion 1 asks for, and both `AGENTS.md` and `config.yaml` now say it out loud, with the gofmt pair as the worked example. |
| Hardcoded list gone, with the `dirtyFiles` artifact snapshot and the `gofmt -l` special case | **met** | `grep -rn "postMergeCheck\|deleteArtifacts\|dirtyArtifact" src/` is empty; `os/exec` is gone from the imports. `dirtyFiles` survives only for the two pre-merge dirty-tree refusals and `cmd_task.go:1049` — correct, that was never the snapshot. Nothing else was orphaned by the deletion (`repoRoot` still has four non-test callers). |
| Usage text **and docs** stop promising Go checks | **met** | `completeUsage` rewritten (verified by running `complete help`), and `AGENTS.md` both fixed at 150-154 and given the new "What a completion checks" section. I grepped the whole repository for `go build / go vet / gofmt / go test` outside `config.yaml` and the deleted block: nothing anywhere else still promises a Go gate. |
| Daemon or image unreachable → refuse before the merge, with that reason | **met** | `resolveChecks` + `reachable()` sit after the dirty-tree refusals and before `rev-parse HEAD` (`cmd_complete.go:249-260`). `docker.ImageReady` pings then inspects and pulls nothing. Only call site for both: `finishTicket` (`workflow.go:552`) goes through `completeTask`, so the workflow gets the same refusals — I checked there is no second merge path. |
| The five named tests | **met** | All five present and, per the table below, sensitive. Plus unreachable-image, container-refused-after-merge, and `TestChecksIsTheProjectsOwnSetting` for the file's end of the setting. |

## 3. Correctness

The suite has no daemon dependency: 13 `LookPath("go")` skips are gone and nothing in these tests runs `go`, so they now run where a completion will. `checkDaemon` runs the spec's own entrypoint/args for real with the host shell in the directory the spec's mount names, so exit codes and output are real. It builds `cmd.Env` from `PATH` + `spec.Env` rather than `os.Environ()`, which is the git-env discipline `AGENTS.md` demands. No test in the package uses `t.Parallel()` (I counted: zero across the package), so swapping the `imageReady`/`runContainer` package vars is safe, and `fakeCheck`'s nested install/cleanup order restores correctly (LIFO back through the fixture's daemon to the real calls).

**I did not trust the run's mutation claims; I re-ran them in `/tmp/scratch`. Nine mutations, each reverted:**

| Mutation | Result |
|---|---|
| mount `ReadOnly: true` → `false` | fails `TestCompleteRunsTheProjectsCheckOnTheMergedMain` **and** `TestCompleteCheckWritesNothingToTheTree` |
| delete `Entrypoint: []string{"sh"}` | fails 10 tests — the stand-in refuses to run a spec naming no program |
| ignore `checks.image` (`image := ""`) | fails `TestCompleteChecksImageIsTheImageTheCheckRunsIn`, `TestChecksIsTheProjectsOwnSetting` |
| mount `Source: "/"` instead of the repo | fails `TestCompleteResetsRedMain`, `…RunsTheProjectsCheck…` |
| `WorkDir: ""` | fails `…RunsTheProjectsCheck…` |
| drop `TMPDIR` (and separately `GOCACHE`) | fails `…RunsTheProjectsCheck…` and `…WritesNothingToTheTree` |
| ignore the pre-merge probe (`_ = check.reachable()`) | fails `TestCompleteRefusesWhenTheImageCannotBeReached` |
| unwrap `checkNotRun` | fails `TestCompleteResetsMainWhenTheCheckCannotRun` (its first-line assertion) |
| `resolveChecks` stops refusing an unset run | fails `TestCompleteRefusesAProjectWithNoChecks`, `TestChecksIsTheProjectsOwnSetting` |
| neuter `validateChecks` | fails the image-without-run load refusal |
| skip `check.run` entirely | fails 4 tests |
| strip the script output from the refusal | fails `TestCompleteResetsRedMain` |

I checked each failure was a *test* failure and not a compile error — two of my first attempts were build failures and I redid them properly, so the table above is only genuine sensitivity. **One mutation passed clean, and that is finding 2 below.**

**Scope:** six files — the four the ticket named, plus `config.yaml` and `AGENTS.md`, which criteria 1 and 6 require and the previous review asked for. Nothing else.

## 4. Is it written the way the rest of this code is written

Yes, and the previous review's one style request was carried out as claimed. Measured per file (comment lines only, HEAD vs now): `cmd_complete.go` max 83 → 83 (2 lines over 80, was 1); `cmd_complete_test.go` 80 → 80; `docker/docker.go` 86 → 86; `config.go` 92 → 92 (density 303 → 321 lines over 80, i.e. the same as its own baseline); `config.yaml` max 98 → 98. So the new prose matches the file it is in, file by file, not one width imposed across the repo.

The voice is right too: refusals name setting-plus-file the way `validateMounts` does, the `Checks` fields carry the live/reload/restart vocabulary the `OrcAiConfig` doc demands, the no-labels reasoning and the stand-in daemon's confession of what it cannot prove are the house kind of comment, and `docker.ImageReady` returns the daemon's reason as an error in the same shape as the package's other entry points (`client.New(client.FromEnv)` per call).

## 5. What to change, in the order someone should fix it

1. **No daemon-gated test for `Entrypoint` — the one genuinely new mechanism.** `src/docker` keeps its daemon tests behind `DOCKER_TEST=1` (`run_test.go:16`, `labels_test.go:21`); neither `Entrypoint` nor `ImageReady` has a case there, and unlike the last follow-up list this one was not recorded, so it is currently nobody's. Add a `DOCKER_TEST=1` case beside `TestRunContainerStdin`: an image with its own entrypoint, run with `Entrypoint` overridden, asserting the override's program ran; and a `ReadOnly: true` bind, with the script's `echo > /work/probe` failing `EROFS`. Mitigation worth stating so the gap is sized honestly: `ReadOnly: true` on a bind is *already* production-proven here — it is how every non-writable agent gets `/work` (`agent.go:657`) — so only the entrypoint override is unproven, and I proved the rest at kernel level with the read-only-`/work` run above.
2. **The no-labels decision is a comment, not a test — and the harm is invisible.** Adding `Labels: map[string]string{docker.LabelManagedBy: docker.ManagedBy}` to `containerSpec` passes the whole suite (my M14). The comment is correct that `CountAgentContainers` filters `managed-by=orc-ai` (`docker/docker.go:303-306`), so a future edit that labels the check container makes every completion silently eat an `agent.max` slot no gate reserved, and the failure it produces is another project's container waiting on a check that ends in seconds. One line in `TestCompleteRunsTheProjectsCheckOnTheMergedMain` — `if len(spec.Labels) != 0 {…}`, with the reason — closes it.
3. **`run()` still passes `context.Background()` (`cmd_complete.go:703`), and the consequences are worse than "the interrupt does not take it".** (a) Ctrl-C during a check that now runs *minutes* kills the command before `RunContainer`'s deferred `ContainerRemove`, and because the container is deliberately unlabelled neither `status` nor the stuck pass can find it — an orphan only `docker ps` sees. (b) The reset only happens when `run()` returns, so an interrupted completion leaves `main` **merged and unchecked** with the ticket still in `blocked/` — the exact shape criterion 7 refuses elsewhere. Pre-existing in shape (`exec.Command` had the same hole) but the window went from seconds on a warm host cache to a measured 3m47s in a container. The house idiom already exists in three places — `signal.NotifyContext(ctx, os.Interrupt, SIGTERM)` at `cmd_task.go:884` (with the comment "Ctrl-C ends the command the way it ends the watch"), `cmd_watch.go:119`, `main.go:261`. The right shape is `completeTask(ctx, cfg, ref, out)` and `finishTicket` taking the workflow's ctx, `runComplete` building it with `NotifyContext`; then the interrupt cancels `RunContainer`, its deferred remove uses `context.WithoutCancel` so the container still gets taken back, and the failure arrives as `checkNotRun` — which now correctly resets main. That is the whole fix.
4. **Operational, and the first thing the next deploy will hit: every completion pays a cold cache.** `/tmp` dies with the container, so `GOCACHE` and the module cache under `HOME` start empty every time — measured 3m47s for this project from empty, and the module download means the check container needs network. `docker.mounts` deliberately do not reach the check container, so there is no way to give it a cache today. A cache volume (or `GOCACHE`/`GOMODCACHE` under a host directory mounted rw) is a separate ticket; until then say in the usage that a completion's check is a cold build.
5. **Nit: the unset-`checks.run` refusal is 445 characters on one line** (`cmd_complete.go:625`) where the file's longest line at HEAD was 175 and `config.go`'s is 365. It leads with the setting and the file, which is what criterion 3 needs, but the tail ("…and say what this project does to decide its tree is sound: running no checks is a decision a person writes down as one…") is the *config doc's* material duplicated into a terminal message. Keep setting, file, and "write `checks: {run: …}` there"; drop the rest.
6. **Nit: `checkWorkDir = "/work"` duplicates a path `agent.go` still spells as a literal** at 657 (the automatic mount), 886 (`GIT_WORK_TREE=/work`) and 923 (`WorkDir`). The constant's own doc claims it is "the same target an agent's tree is mounted at" — which is precisely the fact that can drift, since nothing makes the two agree. Either use the constant in `agent.go` or stop asserting the identity in the comment. (Related and accepted: `GOCACHE=/tmp/go-build` is the one non-language-neutral variable in that spec — `HOME=/tmp` already moves Go's cache out of the tree — but the ticket's plan asked for it by name, so keep it and know it is there.)
7. **Nit: neither the usage nor `AGENTS.md` ever says the word `sh`.** A project whose `checks.image` is a distroless base gets `the project's check could not run: … executable file not found`, which is a confusing answer to a question nobody was asked. `config.go`'s field doc does say `sh -e`; one word in the usage bullet is enough.
8. **Accepted-by-design note worth recording in `config.go`:** `checks.run` is read *before* the merge, so a branch that edits the gate is judged by the previous version of it. That follows from the ticket's "reloadable, reaches the next completion" and I am not asking for it changed — but it is the kind of thing a reader should be told in the field doc rather than discover.
9. **Unrelated observation, pre-existing, not this change:** the suite leaves empty `/tmp/orc-ai-no-config*` directories behind (`config_test.go:25`, `TestMain` — helper processes the lock tests kill never reach the `RemoveAll`). 232 of them after my runs. Not this ticket's; it will keep growing until someone handles it.

## 6. What the next agent needs

Land it. The code is right, the tests are load-bearing rather than decorative, and the project now declares its own check, so completions work on this checkout — I verified the whole gate green end to end against a read-only tree. Items 1-3 above are the three I would open tickets for; 4 is a deploy-time cost to warn about; 5-9 are judgement calls. The work is still uncommitted in the worktree, which is the commit agent's errand and not a finding.

---

# commit - ace74b1f0cca

## Committed and rebased. One commit on top of main, both gates green.

### What was in the worktree

`git status --porcelain` showed exactly six modified files and nothing else — no untracked strays, no build output, no stash:

```
 M AGENTS.md
 M config.yaml
 M src/cmd_complete.go
 M src/cmd_complete_test.go
 M src/config.go
 M src/docker/docker.go
```

All six are this ticket's work: the four files the ticket named, plus `config.yaml` (criterion 1 — this project must declare its own `checks.run` or every completion here refuses) and `AGENTS.md` (criterion 6 — the docs). Both were asked for by name in the two reviews. Nothing was left out of the commit and nothing outside them was touched.

### The commit

`a79fd02` — *Let a project say how its merged tree is checked* — 6 files, `916 insertions(+), 147 deletions(-)`, one commit on the branch.

### The two gate runs, side by side

The project's check is now `checks.run` in `config.yaml`, so I ran that — extracted verbatim out of the file with the same dedent the loader sees, then `env -i HOME=/tmp GOCACHE=… TMPDIR=/tmp sh -e -c '<script>'` from the repository root, which is exactly how `projectCheck.run` invokes it:

```
cd src
go build ./...
go vet ./...
unformatted=$(gofmt -l .)
test -z "$unformatted" || { printf 'not gofmt clean:\n%s\n' "$unformatted"; exit 1; }
go test ./...
```

| | result |
|---|---|
| **before the rebase**, on `a79fd02` as it stood | **pass** — build, vet, the gofmt pair silent, `ok github.com/CalebFrench 210.261s`, `ok …/docker 0.003s`, `ok …/task 0.007s`, no `FAIL` line |
| **after the rebase**, on the rebased tree | **pass** — `EXIT=0`, `ok github.com/CalebFrench 206.397s`, `ok …/docker`, `ok …/task`; I also forced real execution rather than cached results with `go test -count=1 ./...` on a fresh `GOCACHE`: `209.633s`, all three packages `ok` |

passed before, passed after: done.

The tree stayed clean after both runs — the check leaves nothing behind, which is the point of the change and is true even on this writable mount.

### The rebase

`git rebase main` answered `Current branch … is up to date.`: main had not moved, `fe8de0a` was already the parent of the commit, so there was nothing to replay and no conflict to resolve. I re-checked main at the end of the run and it is still `fe8de0a`, so no second rebase was needed. No rebase is in progress (`git -C "$(git rev-parse --git-dir)" status`: clean; no rebase/merge state in the git dir).

### Where it ended

```
a79fd02 Let a-project-say-how-it-is-checked-b6aa28e0   <- HEAD, the only commit main..HEAD
fe8de0a Merge branch 'share-slots-across-projects-080df90a'   <- main
```

`git merge-base --is-ancestor main HEAD` succeeds; one commit on main's tip; `git status` clean. Nothing pushed, nothing forced, no history from before this run rewritten.

### What the next agent needs to know

- **This checkout can now be completed.** `config.yaml` carries the `checks:` block (with the load-bearing `cd src`, since the script starts at the repository's root and not at `docker.workDir`), so `complete` and `finishTicket` will no longer refuse this project for want of a declared check.
- **The gate was run as its script on the host, not in a container.** There is no docker daemon in an agent container (`/var/run/docker.sock` absent, no `docker` cli), so two properties remain unproven at kernel level and were here as elsewhere: that the bind really refuses a write with `EROFS`, and that `Entrypoint` overrides the image's `pi`. Mitigation: `ReadOnly: true` on a bind is already how every non-writable agent gets `/work`, so only the entrypoint override is genuinely new. The reviewer's follow-up — a `DOCKER_TEST=1` case beside `TestRunContainerStdin` covering both — is still nobody's ticket.
- **A completion's check is a cold build.** My run downloaded the module graph before it compiled, which means the check container needs network and pays an empty cache every time (`docker.mounts` deliberately do not reach it). Reviewer item 4 — a cache volume, or a line in the usage saying so — is open.
- Also still open from the reviews, none of them gates: the no-labels-on-the-check-container decision is a comment and not an assertion, so labelling it later passes the suite while silently eating an `agent.max` slot; `projectCheck.run` passes `context.Background()`, so an interrupt mid-check leaves main merged-and-unchecked with an unlabelled orphan container; `/tmp/go-build` is the one non-language-neutral variable in an otherwise language-neutral spec.
