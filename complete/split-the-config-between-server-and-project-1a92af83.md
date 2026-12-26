---
id: split-the-config-between-server-and-project-1a92af83
agent: commit
priority: 3
history:
  - {run: 4fd9e6e283cb, agent: coder, start: "2026-12-19T02:44:07.90425772Z", end: "2026-12-19T03:31:00.101396894Z",
    exit: 0}
  - {run: 70ddf539dab9, agent: review, start: "2026-12-19T03:31:01.604526479Z", end: "2026-12-19T03:49:41.50831152Z",
    exit: 0}
  - {run: 2ff93c7e80f2, agent: commit, start: "2026-12-19T03:58:50.280868026Z", end: "2026-12-19T04:09:12.662697248Z",
    exit: 0}
---
# split the config between server and project

## Description

Everything a server reads today is one project's: `./config.yaml` over the machine's layer, and the
process that reads it believes it is the machine. Once one server watches several projects (later
tickets), a setting has to belong to one level or the other, because a process can only have one port, one
cap on how many containers are up, and one poll cadence, while a work directory, a mailbox and an agent's
prompt are per tree.

This ticket names the two levels and makes the loader enforce them. It changes no behaviour for today's
single-project server except the refusals.

## Acceptance criteria

- **Server-level settings** are the ones a process can only have one of: `server.port`, `server.projects`,
  `agent.max`, `agent.showEvents` and `mailbox.poll`.
- **Project-level settings** are everything about a tree, a mailbox or an agent: `docker.workDir`,
  `docker.agentDir`, `docker.mounts`, `docker.image`, `docker.modelBaseURL`, `agent.logDir`,
  `agent.maxHops`, `agent.decision`, `agents.<name>` and the three mailbox directories.
- A setting that exists at both levels is **the project's override**: the machine's value is the default
  every project inherits, and a project that names it uses its own for the runs it owns.
- A **server-level setting in a project's config is refused**, naming the setting and why: the port, the
  cap and the poll cadence are the process's, and a second opinion would be obeyed by nobody or by
  everybody. `agent.max` in particular cannot be per project, since the count it holds to is one number of
  containers on the machine.
- `mailbox.poll` becomes server-level with that rule, which changes one thing for an existing project
  config: a project that sets it is refused.
- The refusal happens where the layers are merged, so it names the file the setting came from as well as
  the setting, and a reload reports it the way it reports any other refusal: the live config keeps serving.
- Tests: each server-level setting is refused in a project file, one case each, naming the setting and the
  file; a project-level setting in the machine's file is a default a project can override, and one in a
  project file wins for that project; a project that sets nothing inherits every default; and
  `mailbox.poll` in a project file is refused while in the machine's file it is read.
- `server.projects` exists as a field of the machine's config, an empty list by default, and is
  classified as the server's like the other four. Nothing reads it yet: the command that writes it and the
  server that watches it are later tickets, and this one only makes it a legal key rather than an unknown
  one.

## Plan

The classification is a list of setting paths in one place - a function that says, for a dotted path,
whether it is the server's or a project's - and the merge loop asks it for every key a layer sets. That
keeps the answer in one table instead of scattered through `validate`, and gives the refusal its wording.

## Notes

**What this ticket may assume and what it must not build.** It assumes today's single-project `serve`,
which keeps working unchanged. It must not build the command that writes `server.projects`, the CLI that
selects a project, or a server watching more than one - those are the four tickets that depend on this one,
and building any of them here is how they stop being independently reviewable.

Out of scope: where the project list lives, how a command selects a project, and serving more than one.
Those are the four tickets this depends on or that depend on it, and this one stands alone: with it, two
processes can already be given a shared machine config that is honest about what is shared.

Related: `agent.max`'s comment says a project may raise it deliberately and that `0` means no cap for that
project. Both go with the move - it is the server's number now - and the comment is updated rather than
left describing behaviour that no longer exists.

---

# coder - 4fd9e6e283cb

## The split

`src/config.go` now answers, in one place, which level owns a setting:

- `configLevel` (`projectLevel`, `serverLevel`) and `settingLevel(path)`, where paths are spelled the way `configDiff` spells them (`agent.decision.model`, `agents.coder.max`).
- `serverSettings` is the whole of the server's side, each entry carrying the reason it is the process's rather than the tree's: `server.port`, `server.projects`, `agent.max`, `agent.showEvents`, `mailbox.poll`. Everything the config can set that is not in that map is a project's, so a name the file invents - and an agent's own `agents.<name>.max` - can never be mistaken for one of them.
- `configLayer` (`machineLayer`, `projectLayer`) says which file a layer writes at, and `loadConfig` passes one to each of its two layers.

## The refusal, where the layers merge

`decodeConfig` takes the layer's `configLayer`. After a layer decodes - so every key in it is already known to be one the config has - a project's layer is asked which level each key it wrote is, and is refused for naming one of the server's. The check is there rather than in `validate` because only the layer knows the file it came from, which is the thing a refusal has to name; the machine's layer is not checked, since it holds the server's settings and the defaults for every project's.

One refusal lists every offending setting, each with its reason:

```
config: ./config.yaml is a project's config, so it cannot set mailbox.poll, because a process
scans on one cadence, and it cannot scan two; server.port, because a process binds one port,
and every container it starts is told that one; the machine's config is where that belongs
```

`settingPathsIn`/`collectSettingPaths` walk the layer's YAML and name what it wrote: a mapping's own path is not a setting (`agent:` with `max:` under it sets `agent.max` and nothing beside it), a list or a nameless map is reported as the setting (`docker.mounts`), an alias is the node it points at, and a `<<` merge sets the merged node's keys at the path it sits at, so a setting pulled in that way is one the file set too. An empty or comment-only file sets nothing.

A reload needs no new code: `configHolder.reload` already answers a load failure with 400, the reason in the body and in the log, and publishes nothing, so a refusal leaves the live config serving. That is now tested rather than assumed.

## server.projects

`Server.Projects []string`, `yaml:"projects"`, empty by default, classified as the server's - and read by nothing. Nothing in the package references it but its own definition and the tests; the key is legal in a machine file and refused in a project file.

## Tests

New, in `src/config_levels_test.go`:

- `TestServerSettingsAreRefusedInAProjectConfig` - one case each for the five, each asserting the setting, the file (`./config.yaml`), that it says whose config it is, and where the setting belongs instead.
- `TestServerSettingsAreReadFromTheMachinesFile` - the same five read from the machine's file, including `mailbox.poll: 3s`.
- `TestServerProjectsIsAnEmptyListUntilTheMachineWritesOne` - empty by default, read when written, not refused as unknown.
- `TestSettingLevelOfClassifiesEachSetting` - the table: the five as the server's, and the project's side including `docker.*`, `git.worktreeDir`, `agent.logDir`/`maxHops`/`decision`/`decision.model`/`showThinking`, `agents.coder.*`, `agents.coder.max` (a project's number under the machine's cap), `mailbox.blocked/active/complete/taskExt`, and `agents.max`/`agents.poll.model` as an agent's, not the settings they spell.
- `TestProjectThatNamesNothingInheritsEveryMachineDefault` - a machine file naming one value at every project level, a project directory with no file at all, every value inherited.
- `TestProjectSettingInAProjectFileWinsForThatProject` - a project overriding four settings, the machine's values standing for everything it left alone (including the untouched fields of the `agent.decision` block it reached into), and the neighbouring project directory, which says nothing, still on the machine's.
- `TestSettingPathsInNamesEverySettingALayerWrites` - the walker, over a document with an alias and a merge key.

`src/reload_test.go`: `TestReloadRefusesAProjectFileThatSetsAServerSetting` - the project file gains `mailbox.poll`, reload answers 400 naming `mailbox.poll`, the file and that it is a project's config, the line lands in the log, and the live config is the same object, still on the poll it started on.

Existing tests that put a server setting in a project file were moved, not deleted:

- `TestProjectMayRaiseLimits` - a project may still raise its own `agents.planner.max`; `agent.max` now reaches the project as the machine's number, and the test says so.
- `TestTheDefaultMachineCapDoesNotSerialiseTheMachine` - `agent.max: 0` written by the machine layer.
- The reload fixture writes two files: the machine's holds `server.port` and `mailbox.poll` (`machineConfigYaml`), the project's holds the rest. `f.port` and `f.poll` still drive both, so a test moving the port moves it through the machine's file and `TestReloadRefusesWhatARunningServerCannotMove` still gets its 409 restart refusal for `server.port`.
- `newUsageMailbox` in `main_usage_test.go` names its free port in the machine's config; the project file it writes is a project's own.
- `/work/config.yaml` no longer sets `server.port`; its comment now says which five are the machine's and that naming one here is refused.

## Commands

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test ./...` all pass (200s), twice, with `-race` over the config and reload tests as well. Also checked by hand with a built binary: the repo's own `config.yaml` loads (`orc.ai status`); a project file with `mailbox.poll` alone, and then with all five, is refused as above; a machine file with all five plus project defaults over a project file overriding some of them loads.

## Consequences worth knowing

- **`mailbox.poll` moved level**: a project file that sets it is refused, and the machine file is where it is read from now. That is the ticket's intent, but it is the change a working install will feel first.
- A file's level is decided by which file it is, so `-config ~/.config/orc.ai/config.yaml` - naming the machine's own file as the project's - is now refused when that file sets a server setting. One file is either the machine's or a project's. There is no special case for it; the message names the setting and where it belongs.
- A change to `server.projects` in the machine file is reported by a reload as a changed key and does nothing else. It is deliberately not in `restartOnlySettings`, since nothing reads it yet.
- In `harness_test.go`, `emptyMachine` is the docker daemon's capacity stub, not a config layer. `reloadFixturePollFor` still calls it, now with a comment saying so, because the two "machines" read alike and one of them is a skipped tick and an unclaimed ticket if dropped.

Left for the later tickets, as instructed: the command that writes `server.projects`, starting the server on the command line and choosing a project, a server watching more than one project, and the help text - `--help-config` and the `--help-settings` table are untouched and say nothing about the levels.

The tree is left uncommitted: modified `src/config.go`, `src/config_test.go`, `src/main_usage_test.go`, `src/reload_test.go`, `config.yaml`; new `src/config_levels_test.go`.

---

# review - 70ddf539dab9

## Verdict

**I would take this as it stands.** Every acceptance criterion is met, the build and the whole suite pass twice (plain and `-race`), and the scope is exactly the ticket. What I found is five nits, none of which is a reason to send it back; the two worth acting on are a test that would let the one-table design rot silently, and a doc comment that overstates what the YAML walker covers.

The tree at `/work` is read-only and I wrote nothing to it: `git status` still shows the same five modified files plus untracked `src/config_levels_test.go`, and `git diff HEAD | sha256sum` is `f7c392ebb54d36f56435c49fe930d84b464a6fe41a14fc603d775c383bf2ddec`. Everything I ran I ran in a copy at `/tmp/review`, and I deleted the probe files I added there before the final `-race` run.

## What I ran (in the copy, from `src/`)

| command | result |
| --- | --- |
| `go build ./...` | clean |
| `go vet ./...` | clean |
| `gofmt -l .` | silent |
| `go test ./...` | `ok github.com/CalebFrench 202.339s`, `docker` and `task` ok |
| `go test -race -timeout 20m ./...` | `ok ... 225.405s`, all three packages ok |
| `go test -race -run 'TestConfig\|TestReload\|TestServer\|TestSetting\|TestProject\|TestSIGHUP\|TestOnlyLoopback...' .` | ok, 8.9s |

The coder's numbers reproduce, including the 200s figure. There are no project linters beyond vet and gofmt (`devenv.nix` installs only git and go; no staticcheck/golangci-lint here).

## Acceptance criteria, one at a time

- **Server-level are `server.port`, `server.projects`, `agent.max`, `agent.showEvents`, `mailbox.poll`** — met. `serverSettings` (config.go:702) holds exactly those five and nothing else, and `settingLevel` (config.go:714) is the single answer.
- **Project-level is everything about a tree, mailbox or agent** — met by complement, which is the right shape: an unknown name and an agent's own `agents.<name>.max` cannot be mistaken for one of the five. `TestSettingLevelOfClassifiesEachSetting` covers the ticket's whole list, including `docker.*`, `git.worktreeDir`, `agent.decision.model`, `agents.coder.max`, and the adversarial `agents.max` / `agents.poll.model`.
- **A setting at both levels is the project's override** — met, and tested in both directions: `TestProjectThatNamesNothingInheritsEveryMachineDefault` (machine file naming one value at every project level, project with no file at all) and `TestProjectSettingInAProjectFileWinsForThatProject`, which also checks the machine's values stand beside the override — including the untouched half of the `agent.decision` block the project reached into — and that a neighbouring project directory is unaffected.
- **Server-level in a project file refused, naming setting and why** — met. `refuseServerSettingsIn` (config.go:1101) lists every offending setting with its reason, the file, and where it belongs. Verified by hand: `server: {port: 1}` (flow style), a quoted `"server"` key, and a merge key all get refused, and a file setting both `server.port` and `server.projects` names both in one message.
- **`mailbox.poll` server-level; a project that sets it is refused** — met, refused in the project file, read at `3s` from the machine's file, and the repo's own `config.yaml` no longer sets it.
- **Refusal where the layers merge, names the file, reload reports it like any other refusal** — met. It is in `decodeConfig` after the decode, which is where the file name is still in hand; `loadConfig` passes `machineLayer`/`projectLayer` per layer. `TestReloadRefusesAProjectFileThatSetsAServerSetting` pins 400, `does not load`, the setting, the file, `project's config`, the log line, and pointer identity of the live config plus its unchanged poll.
- **`server.projects` a field, empty by default, classified as the server's, read by nothing** — met. `grep` finds `Server.Projects` referenced only in its own definition and in `config_levels_test.go`. I confirmed the stated consequence rather than trusting it: adding `projects: [/srv/a]` to the machine file reloads as `Changed:[server.projects]`, no error, not a 409, and nothing else consumes it.

## Things I probed that turned out fine (so the next agent does not re-litigate them)

- **The walker and the merge tags coexist.** The level check re-parses the layer as a `yaml.Node`, and `MountList`'s custom `!reset`/`!override` tags are a documented feature of project files, so this was the one place a regression could have been nasty. `mounts: !reset []`, `!override` with entries, an agent's tagged list, a bare `!reset`, duplicate mapping keys, an unknown anchor and a tab-indent all behave: valid documents load, and every malformed one is reported by the main decode, which runs first. The double parse is the right call, not sloppiness — `Node.Decode` has no `KnownFields(true)`, so a single-parse design would have to reinvent the unknown-key refusal.
- **The fixture's port crossing into the child process.** `newUsageMailbox` now puts the port in the machine's file, so the usage tests' child binary has to see `XDG_CONFIG_HOME`. `main_usage_test.go:230` builds the child env with `append(os.Environ(), ...)`, and `t.Setenv` in `writeGlobal` is in `os.Environ()`, so parent and child agree. It works, and it is the only way it could work under the new rule.
- `mailbox.poll:` written with a null value is refused (the file named it); `server:` with nothing under it is not, which is right. A second YAML document (`---`) is still silently ignored — pre-existing, since `decodeConfig` decodes once; the walker matches the decoder rather than diverging from it.

## Findings, in the order someone should fix them

1. **No test catches a new config field going unclassified.** `TestSettingLevelOfClassifiesEachSetting` is a hand-written table, so the day a ticket adds `server.dockerHost` or `mailbox.concurrency`, nothing fails: complement means it is quietly a project's setting, which is exactly the mistake this ticket exists to prevent. Right looks like a second test over the same table built from the struct — walk `OrcAiConfig` with the reflection the reload already has (`configFieldName`, `diffValue` in reload.go:374/432) to enumerate every yaml leaf, and assert each one is either in `serverSettings` or in an explicit project-side list, so adding a field fails until it is classified. This is the one I would actually add; the design's whole safety rests on one table and nothing at present checks the table is complete.
2. **`settingPathsIn`'s doc overstates the merge handling** (config.go:1132: "A merge key is followed to the node it merges, so a setting pulled in with `<<` is one the file set too"). It is followed when the merge value is one alias, not when it is a sequence of them: `collectSettingPaths` (config.go:1165) recurses into `value` for `key.Tag == "!!merge"`, and a `SequenceNode` there is reported as the bare path. `server:\n  <<: [*x]` walks to `server`, not `server.port`. I checked whether this is a live hole and it is not: any node holding `port`, `poll`, `showEvents` or `projects` is only legal at its own block, which the walker sees directly, so the five cannot be smuggled in — the one reachable spelling, `agent: {<<: [*c]}` with `c` an agent map holding `max`, loads past the level check and then dies on `agents.coder.provider must be set`, i.e. a wrong error message on a bizarre file. Either recurse into each element of a sequence merge (three lines: if `value.Kind == yaml.SequenceNode`, loop `value.Content` and recurse) or narrow the sentence to the alias form. `TestSettingPathsInNamesEverySettingALayerWrites` covers only the single-alias form either way, so whichever is chosen, the sequence form should appear in that document.
3. **The per-setting reason is untested.** The criterion says the refusal names the setting *and why*; `config_levels_test.go:49` asserts the setting, the file, `project's config` and `the machine's config is where that belongs`, but never the `because …` clause, so all five reasons could collapse to one string and the suite would stay green. Adding `tc.why` to that table (or at least asserting `", because "`) is a two-line change.
4. **The reload test changes more than it says it changes** (reload_test.go:605): `f.writeRaw(t, "mailbox:\n  poll: 10ms\n")` replaces the project file, dropping `docker.workDir`, the three mailbox directories and the agents block along the way. The assertions still hold because the level check runs before both validation and the structural check, but the test then depends on that ordering for no reason. Writing `f.configYaml(agentsBlock(...)) + "  poll: 10ms\n"` makes `mailbox.poll` the only difference between the file and the live config, which is what the prose says the person edited.
5. **`OrcAiConfig`'s header still claims three kinds** (config.go:736: "Every setting in it is one of three kinds"), which this change makes incomplete: `AgentSettings` and the `Mailbox` block now span both levels — `agent.max`/`showEvents` the process's beside `agent.logDir`/`maxHops`/`decision` the tree's, `mailbox.poll` beside the three directories — and a reader of those two blocks gets no warning that the block itself is split. The field comments are right and the `loadConfig` doc says it; the type header, the one place the codebase claims to be exhaustive about classification, is the gap. Same reason the `agent.max` reason string ("counted across every project", config.go:705) reads oddly today, where one server serves one project and capacity.go counts across servers — "across every server" is what is true now and what the surrounding comment already says.

## Scope

Nothing outside the ticket. Five modified files plus one new one, and each is load-bearing: `src/config.go` (the levels, `Server.Projects`, the refusal); `config.yaml` (a project file that set the now-server-level port); the three test files (fixtures that put a server setting in a project file had to move layer). No command, no CLI, no multi-project serving, and `server.projects` is read by nothing — the four dependent tickets stay independent. Existing tests were moved rather than deleted: `TestProjectMayRaiseLimits` keeps its point about `agents.planner.max` and now says the machine's cap is the number the project runs on, `TestTheDefaultMachineCapDoesNotSerialiseTheMachine` writes `agent.max: 0` through the machine layer, and the reload fixture's `f.port`/`f.poll` still drive the 409 path (`TestReloadRefusesWhatARunningServerCannotMove` gets its `server.port` refusal, `TestOnlyLoopbackMayReload` still moves the port to avoid one).

## Style

It reads like this package. `configLevel`/`configLayer` follow the small-enum-with-`String` shape of `room` and `MergeKind`; the reasons live in a map keyed by path with the reason as value, exactly like `restartOnly` in reload.go:160; the error carries the `config: ` prefix the other refusals use; the tests are named as sentences with the reasoning in the comment above them, and the helper `machineYamlHoldingEveryProjectSetting` is the same kind of fixture the file already has. The disclosure in the submission was accurate on every point I could check — including the awkward one, that `-config ~/.config/orc.ai/config.yaml` now names the machine's file as a project's and is refused if it sets a server setting. That follows from the ticket's model (a file's level is which file it is) and is worth knowing, but it is not a special case to add here.

One thing for whoever commits: the tree is left uncommitted and `src/config_levels_test.go` is untracked, so it needs an explicit `git add`.

---

# commit - 2ff93c7e80f2

## Done — committed and rebased onto main, checks pass on both sides

The branch now carries one commit, `Split the config between the server's settings and a project's`, sitting directly on main's tip. No conflicts, no dropped content, nothing left in progress.

### What was staged

`git status --porcelain` showed exactly the six files the coder and the reviewer both described, and nothing else — no build output, no scratch, no editor leftovers:

| staged | |
| --- | --- |
| `config.yaml` | M — no longer sets `server.port`; comment names the machine's five |
| `src/config.go` | M — the levels, `Server.Projects`, the refusal, the YAML walker |
| `src/config_test.go` | M |
| `src/main_usage_test.go` | M |
| `src/reload_test.go` | M |
| `src/config_levels_test.go` | **A** — was untracked, so it needed an explicit `git add`, as the review warned |

All six are this task's work, so all six went into one commit: `6aa406c` after the rebase (`be67d3a` before it). The message is in the repo's house style — summary, why, a per-file table, and a closing paragraph on the consequences (`mailbox.poll` moving level, `server.projects` read by nothing, `-config` naming the machine's file now being refused, and the four dependent tickets left alone).

### Checks, before and after

Run from `src/`, the four the project's `AGENTS.md` names. Go 1.26.10 in the container, `GOCACHE=/tmp/.cache/go-build`, module cache populated by the first build (it downloaded, since `go.sum` already covered everything — nothing was resolved mid-run beyond that).

| command | on the commit, before rebase | on the rebased tree |
| --- | --- | --- |
| `go build ./...` | clean | clean |
| `go vet ./...` | clean | clean |
| `gofmt -l .` | silent | silent |
| `go test ./...` | `ok github.com/CalebFrench 212.788s`, `docker` 0.005s, `task` 0.013s | `ok github.com/CalebFrench 212.430s`, `docker` (cached), `task` 0.013s |

**Passed before, passed after.** The coder's ~200s figure reproduces. I did not re-run `-race`; the review already ran the whole suite under `-race` on this same content and it was clean, and the rebase changed no patch (below).

### The rebase

`git rebase main` replayed the one commit and reported `Successfully rebased` with no conflict. main had moved by two commits since the branch's base (`a2d4261` merge + `67cc4d4`, "Let a run say its work is unfinished…"), touching 13 files. The only overlap with this task's files was `src/reload_test.go`, and main's edit there is a one-line change at ~788 (`mcpSession` → `mcpSubmit`) while this task's edits are the fixture and the new test around 594–640 — different hunks, so the two merged without a decision to make.

Confirmed both sides survived, rather than trusting the clean exit:

- `src/reload_test.go:847` has main's `mcpSubmit(t, …, true)` call;
- `src/config_levels_test.go` and `TestReloadRefusesAProjectFileThatSetsAServerSetting` are present;
- `git range-diff ea5e3f7..be67d3a a2d4261..6aa406c` prints `1:  be67d3a = 1:  6aa406c` — the patch is byte-identical across the rebase, so nothing was silently altered on the way over.

### Where I ended

```
6aa406c Split the config between the server's settings and a project's
a2d4261 Merge branch 'let-a-run-say-its-work-is-unfinished-51a87177'
67cc4d4 Let a run say its work is unfinished in the call that hands it back
```

`git merge-base --is-ancestor main HEAD` succeeds, `git rev-list --count main..HEAD` is `1`, and `HEAD^` == `main` == `a2d4261` — main did not move while I worked, so no second rebase was needed. Working tree is clean. No push, no force, no history rewritten that predates this run.

One note for anyone inspecting the git dir: `/repo.git/worktrees/…/AUTO_MERGE` is left behind by git's ort strategy. It is not an in-progress marker — there is no `rebase-merge`, no `rebase-apply`, no `MERGE_HEAD`, and `git status` reports a clean tree, not a rebase — so nothing is parked mid-operation. I left it as git wrote it.

### Not acted on, deliberately

The review's five findings are nits against the content, not the branch state, and this run commits and rebases only, so I changed nothing beyond staging and the message. They stand for whoever picks them up, in the reviewer's order: no test catches a new `OrcAiConfig` field going unclassified (the table-completeness test the design's safety rests on); `settingPathsIn`'s doc overstates `<<` handling for a *sequence* merge (`server:\n  <<: [*x]` walks to `server`, not `server.port`) — recurse or narrow the sentence; the `because …` reason clause is unasserted in `config_levels_test.go:49`; `reload_test.go:605`'s `writeRaw` drops more of the project file than the prose implies; and `OrcAiConfig`'s header still says "three kinds" where `agent` and `mailbox` now span both levels, with the `agent.max` reason string saying "across every project" where "across every server" is what is true today.
