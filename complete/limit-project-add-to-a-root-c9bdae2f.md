---
id: limit-project-add-to-a-root-c9bdae2f
agent: review
priority: 5
decisions: 2
history:
  - {run: 4dd67a909abf, agent: coder, start: "2026-12-29T03:02:08.401920615Z", end: "2026-12-29T03:05:07.824723176Z",
    exit: 0}
  - {run: 1cb9cfe8cb2b, agent: coder, start: "2026-12-29T04:26:25.240576882Z", end: "2026-12-29T05:13:43.001051628Z",
    exit: 0}
  - {run: f0d988f60843, agent: review, start: "2026-12-29T05:13:44.636529931Z", end: "2026-12-29T05:31:57.40647248Z",
    exit: 0}
  - {run: a05d2e0e4b7f, agent: coder, start: "2026-12-29T06:24:49.371059167Z", end: "2026-12-29T06:50:17.93265095Z",
    exit: 0}
  - {run: 54665102ceb0, agent: review, start: "2026-12-29T06:50:19.212068409Z", end: "2026-12-29T06:59:09.987681674Z",
    exit: 0}
---
# limit project add to the directories projects live in

## Description

`project add <path>` refuses a path that does not exist. A path that *does* exist and is merely not
a project is added anyway: the config problem prints as a warning, the default mailbox directories
are used, `blocked/`, `active/` and `complete/` are created inside it, and the command exits 0. At a
keyboard that is generosity, and the person who typed it can see the warning and go look.

`serve-an-operator-mcp-endpoint` puts that command behind a network call made by a model reading a
text message, with no `project remove` on that surface to undo it. *Watch ~/src/orc.dev* sent to a
model that mis-types one letter creates three directories in whatever stale checkout happened to be
named, and the server starts polling it. There has to be an answer to "where may a project be
opened" that is not "anywhere the caller can name".

## Acceptance criteria

- A new machine-config setting, `server.projectsRoots`: the directories a project may be added from.
  Its values expand like `docker.mounts` sources and not like `git.worktreeDir`, whose own comment is
  the warning - *Absolute, because this setting is not expanded - a leading `~` arrives as a
  directory literally named `~`* - because a root is a thing a person writes by hand. Documented in
  `deploy/machine-config.example.yaml`.
- `project add` of a path outside every root is refused: the error names the path it was given, the
  roots it was checked against, and the setting that would allow it. Exit non-zero and **nothing
  created anywhere** - no mailbox directories, no list entry.
- The test is made on `filepath.Clean` of the absolute path with symlinks resolved over the part of
  it that exists. `~/src/orc.dev/../notes` is inside `~/src` to a string compare and outside it to
  the filesystem, and a ring that only a string agrees with is decoration.
- **Unset means the CLI behaves as it does today and the operator tool refuses**, naming
  `server.projectsRoots` in its error. A machine that has never heard of this setting must not be one
  where a phone can open a project in an arbitrary directory; the default that keeps the old
  behaviour is fine for a command a person runs and wrong for one that answers a message.
- A directory that is inside a root but has no `config.yaml` keeps today's warning on the CLI, and is
  refused by the operator tool unless the call says it means it - and when it does, the reply names
  the default mailbox it is about to create, because "it used the default mailbox directories" is the
  part nobody reads until it is too late.
- `project list` is unchanged, and so is `project remove`: both keep working with paths outside every
  root, since neither creates anything and refusing a *remove* would strand an entry nobody can take
  off the list without a config edit.
- Tests: a path inside a root added; outside every root refused with nothing created (prove the
  absence by asserting no directory exists after); `..` and a symlink both tried from inside a root;
  `~` expanded and a literal `~` directory not accepted as the home directory; roots unset behaving as
  today for the CLI and refusing for the tool; and a `project remove` of a path outside every root
  still working.

## Plan

_Agents append their results here as they work._

---

# orc.ai - 4dd67a909abf

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.dev/orc.ai/logs/limit-project-add-to-a-root-c9bdae2f/coder-4dd67a909abf.log

---

# coder - 1cb9cfe8cb2b

## `server.projectsRoots`: the ring around `project add`

### What was built

**New file `src/project_roots.go`** — the gate itself:
- `expandProjectsRoot` — expands a root the way a `docker.mounts` source is (`~` → home, absolute path cleaned); a relative or empty entry is refused, since the machine's file has no directory to measure it from.
- `projectsInsideRoots`/`pathWithinRoot` — containment decided on the filesystem: both the candidate and each root go through the existing `dirIdentity` (`EvalSymlinks` with fallback to the nearest existing ancestor), and the prefix compare has a path-separator boundary, so `/x/projects-app` is not under `/x/projects`, `..` cannot walk out, and a symlink wearing a root's clothing cannot smuggle a stale checkout in.
- `projectAddRules` with two values: `keyboardProjectAdd` (CLI: bound by roots when the machine names any, by nothing where it names none — today's behavior) and `networkedProjectAdd` (operator surface: unset roots are a refusal naming `server.projectsRoots`, and a directory with no `config.yaml` needs `acceptingDefaultMailbox()` before it may be opened).

**`src/config.go`** — `Server.ProjectsRoots []string` added to the machine's struct; `server.projectsRoots` added to `serverSettings` so a project's file naming it is refused; `resolvePathsIn` expands every entry at load (refusing relative/empty entries with the setting and index named).

**`src/project.go`** — `machineConfig.projectsRoots()` reads/validates the key off the machine document (shape refusals match `projects()`: scalar, duplicate key, alias/mapping entries, null entries). `addProject` is now `addProjectUnder(arg, keyboardProjectAdd)`; the gates run **before any write** — roots gate before the already-listed lookup, config gate after it — so a refusal creates no mailbox directories and no list entry. `addProjectResult` gained `NoProjectConfig bool` and `DefaultMailbox []string` (the three `tickets/{blocked,active,complete}` paths, populated whenever the directory held no config, so the operator reply can name them).

**`src/cmd_project.go`** — usage text documents the ring, the filesystem-not-string rule, the unset split, the no-config split, and that `remove`/`list` are not ringed.

**`deploy/machine-config.example.yaml`** — `server.projectsRoots` documented with an example (`~/src`, `/srv/orc.dev`) and the full semantics; the "settings here are the machine's" list updated to six. Verified the file still parses as YAML with `~/src` reading as a string, not null.

### Tests (`src/project_roots_test.go`, plus `config_levels_test.go` updated for the sixth setting)

- Inside a root is listed (including a second-listed root and the root itself as the project).
- Outside every root: refused naming the path, the roots and `server.projectsRoots`; exit 1 on stderr; prefix-trap sibling refused; **nothing created** (no `tickets/` tree, no list entry, machine file untouched).
- Filesystem not string: `..` walk cleaned out of the root is refused; symlink inside→outside refused; the ticket's `~/src/orc.dev/../notes` shape refused; a root written through a symlink resolves and admits its projects.
- `~` in roots expands (add under `$HOME/src` passes); a literal `~` directory is not home and the refusal prints expanded roots.
- Unset roots: CLI add exits 0 with the default mailbox made (today), `addProjectUnder(…, networkedProjectAdd)` refuses naming `server.projectsRoots` with nothing created.
- No `config.yaml`: CLI exit 0 with `created` lines naming all three defaults (today); networked refuses naming `config.yaml` and the three directories it would make, nothing created; after `acceptingDefaultMailbox()` the add goes through and `res.NoProjectConfig`/`res.DefaultMailbox` carry the three paths; a configured directory needs no assent.
- `project list` and `project remove` still work for an entry outside every root.
- Loader/shape: roots read expanded and cleaned; relative/empty entries refused by both the loader and the command's own reader (scalar/mapping shapes refused there too), each refusal creating nothing.

### Gate status (run from `src/`)

- `go build ./...` ✅ · `go vet ./...` ✅ · `gofmt -l .` prints nothing ✅
- `go test ./...`: everything passes except the two failures that were already failing on the untouched baseline and are environmental — `TestBuiltBinaryCarriesTheStamp` (`git rev-parse HEAD: exit status 128`; this container's `.git` gitfile points at `/repo.git/worktrees/…`, which does not exist here) and `TestSuitePassesUnderAmbientGitEnv`, which fails only because it re-runs the suite and that stamp test fails inside it. Neither touches the changed code paths; every project/add/config test passes in both plain and ambient-git runs.

Nothing was committed — the tree is left with the changes in place for the commit agent.

### Note on the operator surface

There is no networked `project add` endpoint in the tree yet (the only MCP tool is `SubmitResults`; the HTTP mux has only `/reload` and `/solo`). The networked half of the rules is therefore delivered as the entry point that surface will run under — `addProjectUnder(dir, networkedProjectAdd)` and `.acceptingDefaultMailbox()` — implemented, documented, and tested directly, so the ported endpoint inherits the refusals and the default-mailbox assent semantics without re-deciding them.

---

# review - f0d988f60843

# Review: `server.projectsRoots` (limit project add to a root)

**Verdict: I would take this as it stands.** Nothing functional is in the way; three cosmetic/doc nits are listed at the end, in fix-order, for whoever next touches these files. They do not justify withholding.

Note on method: this container's git metadata is broken (`.git` points at `/home/cfrench/...` which does not exist, and `GIT_DIR` points at a nonexistent `/repo.git/...`), so I could not produce a literal diff. I identified the change set by mtime — `src/project_roots.go` (new), `src/project_roots_test.go` (new), `src/project.go`, `src/config.go`, `src/cmd_project.go`, `src/config_levels_test.go`, `deploy/machine-config.example.yaml` — which matches exactly what the submission names, and reviewed those files whole plus every helper they lean on.

## 1. Does it do what the ticket asked, criterion by criterion

- **`server.projectsRoots` setting, expands like `docker.mounts`, documented in `deploy/machine-config.example.yaml`** — Yes. `expandProjectsRoot` (project_roots.go:107) mirrors `resolveMountSource` (config.go:1719) shape for shape: trim, `~`/`~/` → home via `os.UserHomeDir`, clean; it refuses relative entries instead of deferring them, which is *stricter* than a mount source and correctly justified (the machine's file has no base), matching `validateProjects` reasoning. Loader expansion at `resolvePathsIn` (config.go:1596-1607) with index-named refusals. The example YAML documents the setting with `~/src`/`/srv/orc.dev` and the full semantics, and the machine-only-settings count there was updated to six. It was also correctly added to `serverSettings` (config.go:788) so a project's file naming it is refused — appropriate for a machine-level ring.
- **Outside-every-root refusal names path, roots, and setting; non-zero exit; nothing created** — Yes. `gateWithinRoots` (project_roots.go:161) names the path, the joined expanded roots, `server.projectsRoots`, and the machine file. The gate runs in `addProjectUnder` (project.go:592) before both writes of the command — the roots check precedes `ensureProjectMailbox` and `machine.save`, and everything before it (`absProjectPath`, `Stat`, `openMachineConfig`) only reads. Test `TestProjectAddOutsideEveryRootIsRefusedWithNothingCreated` asserts exit 1, stderr naming, and `assertNothingCreated` (no `tickets/`, no subdirs, no list entry, machine file untouched).
- **Containment on `filepath.Clean` + symlinks resolved over the existing part** — Yes, and on *both* sides: candidate and each root go through the existing `dirIdentity` (project_faults.go:222 — `EvalSymlinks`, fallback nearest existing ancestor), with a separator-boundary prefix test in `pathWithinRoot`, so `/x/projects-app` is not under `/x/projects`. One nit within this criterion: the `orc.dev dotdot` subtest passes because the cleaned path doesn't exist (the `Stat` refuses, not the ring) — its message admits that. It is not a hole, because the `double dot` subtest (cleaned path *exists* outside the root, refused by the ring) and the `symlink out` subtest (target outside, refused by the ring) are the load-bearing filesystem-vs-string proofs and they are real.
- **Unset: CLI as today, operator tool refuses naming the setting** — Yes for the CLI (tested: exit 0, default mailbox made, list untouched by the refused networked add). The operator *endpoint* does not exist in this tree — the only MCP tool is `SubmitResults` and the mux has only `/reload` and `/sodo`-adjacent routes — so the ticket's "the operator tool refuses" is delivered as the tested seam `addProjectUnder(dir, networkedProjectAdd)` + `.acceptingDefaultMailbox()`. The coder flagged this honestly, and since `serve-an-operator-mcp-endpoint` is a separate ticket, providing the pre-decided, tested rules is the right scope. **Risk for the next agent:** the seam protects nothing until the endpoint author calls `addProjectUnder(…, networkedProjectAdd)` rather than `addProject`; that instruction belongs in the endpoint ticket.
- **Inside root, no `config.yaml`: CLI keeps today; tool refuses unless the call means it; accepted reply names the default mailbox** — Yes. CLI unchanged (exit 0, `created` lines name all three). Networked refusal names `config.yaml` and the three directories it would make; `acceptingDefaultMailbox()` lets it through and `res.NoProjectConfig`/`res.DefaultMailbox` carry the full three-path mailbox. Defensibly scoped: a directory holding a config that *fails to load* is not gated (result carries `Mailbox.ConfigProblem`), and the comment says so — but the ported endpoint must report `ConfigProblem`, or the same default-mailbox surprise reaches the message-reader through that side door.
- **`list` and `remove` unchanged, work outside every root** — Yes; neither reads roots anywhere, and `TestProjectRemoveAndListOfAPathOutsideEveryRootStillWork` covers an entry the ring no longer covers.
- **The enumerated test list** — All present and passing: inside-a-root (incl. second-listed root and root-as-itself); outside refused with nothing created (absence proven by directory asserts); `..` and symlink from inside a root; `~` expanded and a literal `~` directory not home (and the refusal prints *expanded* roots); unset CLI-vs-tool split; remove-outside-roots still works; plus loader/document shape refusals (scalar, mapping entry, relative, empty, duplicate key, null entries) at both readers.

## 2. Is it correct

Ran from `src/` on the read-only tree, no writes to it (verified afterwards: all file mtimes predate this session; `bin/` empty):

- `go build ./...` — pass
- `go vet ./...` — pass
- `gofmt -l .` — prints nothing
- `go test ./...` — **everything passes here** (`ok github.com/CalebFrench 221s`), including `TestSuitePassesUnderAmbientGitEnv`. The two failures the coder reported do not reproduce: `TestBuiltBinaryCarriesTheStamp` self-skips on this read-only tree, and with it skipping, the ambient-git re-run passes. The submission's claim that its changes touch neither is consistent with what I saw.

Design checks that hold up: gate-before-write ordering is real (nothing before it creates); roots gate runs even for already-listed paths, acknowledged in comment as intended (a miswritten ring must be told even about a listed path); `dirIdentity` on non-existent roots degrades to nearest-existing-ancestor, so a root not yet on disk simply admits nothing; the gate and the writes operate on the same cleaned `dir`, so ring and mailbox can't disagree about where the mailbox lands. Touched files are exactly the ones the ticket implies; no unrelated changes found.

## 3. Is it written like this codebase

Yes — the two new files carry the house's prose-forward "why here, in this order" headers, refusals speak in setting-and-file names, tests assert with quoted error fragments, and the rules struct's "no rule dropped by rebuilding the literal" reasoning matches how the neighbors justify their shapes. Nits, in fix order:

1. **config.go:822** — `settingLevel`'s comment says "The server's five are all exact leaves"; `serverSettings` now holds six. Should say six (or drop the count).
2. **config_levels_test.go:60** — "The same five, read from the machine's file" above `TestServerSettingsAreReadFromTheMachinesFile`, which now reads six (the file's own header at lines 11-27 was correctly updated to six; this one was missed).
3. **cmd_project.go usage, Exit codes block** — the exit-1 enumeration ("not a directory, already listed, not listed, …") never names the new outside-every-roots refusal; the add paragraph documents it, but a one-clause addition to the list would keep it honest. (config.go:858's "There are five" is the restart-settings list and is still correct — leave it.)
4. Design gray zone worth a deliberate call, not a defect: `projectsRoots: []` written explicitly means *no ring at all* for the keyboard CLI (`gateWithinRoots` treats empty as unset). Someone writing an empty list to forbid adds gets silence for the typed path; compare `mailbox.taskExt`, where an explicit empty list is refused as "never what anyone means". The ticket only specced "unset", so this is legal — but the next agent may want either to refuse the explicit-empty form or to say the equivalence in the example YAML.

## State handed on

Tree is byte-for-byte what I was handed (read-only mount; I ran only read/build/test commands). Changes are uncommitted, as the coder said — the commit agent picks up the seven files listed above. Everything gates green.

---

# coder - a05d2e0e4b7f

## `server.projectsRoots` — verified complete; applied the review's nits; gate green

This run inherited work that was already implemented (coder run 1cb9cfe8cb2b) and reviewed as "take as it stands" (review f0d988f60843). I did not reimplement; I verified the whole change against every acceptance criterion, re-ran the full gate, applied the three review nits (all of them statements *this very change* left stale), and removed a throwaway check I used to prove the example YAML parses.

### State of the implementation (unchanged, confirmed correct)
The feature lives in these files, all present and building:
- **`src/project_roots.go`** (new) — the gate. `expandProjectsRoot` expands a root the way `docker.mounts` sources do (`~`→home, absolute cleaned), refusing a relative/empty entry since the machine's file has no base. `projectsInsideRoots`/`pathWithinRoot` decide containment on the **filesystem**: candidate and each root go through the existing `dirIdentity` (`EvalSymlinks` with fallback to the nearest existing ancestor) with a path-separator boundary, so `..` cannot walk out, `/x/projects-app` is not under `/x/projects`, and a symlink cannot smuggle a stale checkout in. `projectAddRules` carries the unset split: `keyboardProjectAdd` (CLI unbound where the machine names no roots — today's behavior) vs `networkedProjectAdd` (roots required even when unset, and a config-less directory needs `.acceptingDefaultMailbox()`).
- **`src/config.go`** — `Server.ProjectsRoots []string` added; `server.projectsRoots` added to `serverSettings` (so a project's file naming it is refused); expanded at load in `resolvePathsIn` with index-named refusals.
- **`src/project.go`** — `machineConfig.projectsRoots()` reads the ring off the document (shape refusals match `projects()`); `addProject` = `addProjectUnder(arg, keyboardProjectAdd)`; the ring and config gates run **before any write**, so a refusal creates no mailbox dirs and no list entry. `addProjectResult` gained `NoProjectConfig`/`DefaultMailbox`.
- **`src/cmd_project.go`**, **`deploy/machine-config.example.yaml`** — usage + docs.
- **`src/project_roots_test.go`** (new) — inside-a-root added; outside-every-root refused naming path/roots/`server.projectsRoots`, exit 1, **nothing created**; `..` and symlink tried from inside a root; `~` expanded and a literal `~` dir not accepted as home; unset behaving as today on the CLI and refusing on the networked seam; `remove`/`list` still work outside every root; loader and command shape refusals. Every enumerated acceptance test is present and passing.

### What I changed this run (the review's three nits — all in-scope honesty for this change)
1. `config.go` `settingLevel` comment: "The server's **five** are all exact leaves" → "The server's **settings** are all exact leaves". `serverSettings` now holds six; I un-numbered it so the comment can't go stale again. (config.go's separate "There are five" in the OrcAiConfig block is the *restart*-settings list — port, worktree, three mailbox dirs — and is still correct; left untouched.)
2. `config_levels_test.go`: "The same **five**, read from the machine's file" → "**six**" (that test reads all six; the file's own header was already six).
3. `cmd_project.go` Exit-codes block: the exit-1 enumeration never named the new refusal, so I added "a path outside every `server.projectsRoots`" to the list. The `add` paragraph already documented it.

None of these change behavior; no test asserts on those strings (verified), and after them build/vet/gofmt/targeted tests are green.

### Gate status (run from `src/`)
- `gofmt -l .` — prints nothing ✅
- `go build ./...` — pass ✅
- `go vet ./...` — pass ✅
- `go test ./...` — the only two failures are **environmental and pre-existing**, unrelated to this change: `TestBuiltBinaryCarriesTheStamp` (fails at `version_test.go:124`, `git rev-parse HEAD: exit status 128`) and `TestSuitePassesUnderAmbientGitEnv` (re-runs the suite and trips on that same stamp test). Cause: this container's `.git` gitfile points at `/home/cfrench/src/orc.dev/.git/modules/orc.ai/worktrees/…` and `GIT_DIR` at `/repo.git/worktrees/…`, neither of which exists — every git subcommand here exits 128. The stamp test reads `git rev-parse HEAD`, nothing to do with projectsRoots.
- **`go test -skip 'TestSuitePassesUnderAmbientGitEnv|TestBuiltBinaryCarriesTheStamp' ./...` → exit 0.** With those two git-metadata tests skipped the whole suite is green (main, docker, task).

### Verification beyond the prior runs
- Proved `deploy/machine-config.example.yaml` still parses with the project's own `go.yaml.in/yaml/v4`: `server.projectsRoots` unmarshals to `["~/src","/srv/orc.dev"]` — `~/src` is a string, not a null — confirming the documented expansion. (Used a throwaway test, then removed it; no stray files left in the tree.)

### Deliberate non-change (flagged for the next agent)
The review's nit #4 (a design gray zone, not a defect): writing `projectsRoots: []` explicitly is treated as **empty == unset** — no ring for the keyboard CLI, refusal for the networked caller. I left this as-is: the ticket only specced "unset", and refusing an explicit empty list would be new behavior (scope creep) and arguably wrong (it would forbid all adds). The equivalence is already stated in `gateWithinRoots`'s comment. If a future ticket wants `[]` to mean "forbid adds" (cf. `mailbox.taskExt` refusing an explicit empty list), that belongs there, not here.

### Hand-on for the operator-endpoint ticket (`serve-an-operator-mcp-endpoint`)
There is **no networked `project add` endpoint in this tree** yet — the only MCP tool is `SubmitResults`, and the loopback mux serves only `/reload` and `/solo`. The networked half of the rules is therefore delivered as the tested seam:
- The endpoint **must** call `addProjectUnder(dir, networkedProjectAdd)` — **not** `addProject` (which is `keyboardProjectAdd` and has no roots-required / no-config rules).
- To accept a directory that holds no `config.yaml`, call `.acceptingDefaultMailbox()` and put `res.DefaultMailbox` (the three `tickets/{blocked,active,complete}` paths) in the reply.
- The endpoint must also surface `res.Mailbox.ConfigProblem`: a directory holding a config that *exists but will not load* is not gated by `gateProjectConfig` (that is a broken-file, not a no-yet-written-file), so reporting `ConfigProblem` is needed or the same "default mailbox surprise" reaches a message-reader through that side door.

Nothing was committed; the tree is left with the changes in place for the commit agent (same seven files the prior submission named, plus the three doc-comment fixes in `config.go`, `config_levels_test.go`, `cmd_project.go`).

---

# review - 54665102ceb0

# Review: `server.projectsRoots` (limit project add to a root) — third pass

**Verdict: I would take this as it stands.** All acceptance criteria are met, the full gate is green in this container, the review nits from run f0d988f60843 were applied correctly and nothing else moved. Two non-blocking notes and one hand-off warning are at the bottom.

Method note: this container's git metadata is broken (`.git` gitfile points at `/home/cfrench/...`, `GIT_DIR` at a nonexistent `/repo.git/...`), so no literal diff. I identified the change set by mtime — `src/project_roots.go`, `src/project_roots_test.go` (new), `src/project.go`, `src/config.go`, `src/cmd_project.go`, `src/config_levels_test.go`, `deploy/machine-config.example.yaml` — exactly what the submission names, and read those whole plus every helper they lean on (`dirIdentity`, `absProjectPath`, `resolveMountSource`, `serverNode`, `holdsNoProjectConfig`, the test helpers).

## 1. Does it do what the ticket asked, criterion by criterion

- **New setting `server.projectsRoots`, expands like `docker.mounts` and not like `git.worktreeDir`, documented in `deploy/machine-config.example.yaml`** — Yes. `expandProjectsRoot` (project_roots.go:108) mirrors `resolveMountSource` (config.go:1718) shape for shape — trim, `~`/`~/` → `os.UserHomeDir`, clean — and is deliberately *stricter*: a relative entry is refused rather than left for a run, with the machine-file-has-no-base justification stated inline. Field at config.go:982 with a full doc comment; expanded at load in `resolvePathsIn` (config.go:1596-1607) with index-named refusals; added to `serverSettings` (config.go:788) so a project's file naming it is refused; the example YAML documents it with `~/src` + `/srv/orc.dev` and the full semantics, and the machine-only-settings sentence there now correctly lists six.
- **Outside-every-root refusal names path, roots and setting; non-zero exit; nothing created** — Yes. `gateWithinRoots` (project_roots.go:158) names all three plus the machine file, and prints the roots *expanded*. The gate stands in `addProjectUnder` (project.go:592) above both writes of the command (`ensureProjectMailbox`, `machine.save`); everything before it reads only. `TestProjectAddOutsideEveryRootIsRefusedWithNothingCreated` asserts exit 1, stderr naming, the prefix-trap sibling (`/x/projects-app` vs `/x/projects`), and `assertNothingCreated` — no `tickets/` parent, no subdirs, no list entry, machine file byte-untouched.
- **Containment on `filepath.Clean` + symlinks resolved over the existing part** — Yes, on both sides: candidate and each root go through the existing `dirIdentity` (project_faults.go:222, `EvalSymlinks` with nearest-existing-ancestor fallback), prefix compare has a separator boundary. Real filesystem-vs-string proofs exist: `double dot` (cleaned path *exists* outside the root, refused by the ring, refusal names the cleaned path) and `symlink out` (link inside, target outside, refused). The ticket's own `orc.dev/../` shape is also tried; as the previous review noted, that subtest refuses at the `os.Stat` step rather than the ring (the cleaned path doesn't exist) — the test's own comment says so, and the two load-bearing subtests beside it are genuine. Acceptable.
- **Unset: CLI as today, operator tool refuses naming the setting** — CLI half: tested, exit 0, default mailbox made, list untouched by the refused networked add. Operator *endpoint*: does not exist in this tree (only MCP tool is `SubmitResults`; the mux serves `/reload` and `/solo`), so it is delivered as the tested seam `addProjectUnder(dir, networkedProjectAdd)`. The ticket itself attributes the endpoint to `serve-an-operator-mcp-endpoint`; delivering the pre-decided, tested rules here is the right scope, and both prior runs flagged the gap honestly.
- **Inside root, no `config.yaml`: CLI keeps today; tool refuses unless it means it; accepted reply names the default mailbox** — Yes. CLI: exit 0 with `created` lines naming all three dirs (tested on stdout). Networked: refused naming `config.yaml` and the three paths it would make, nothing created; `.acceptingDefaultMailbox()` passes and `res.NoProjectConfig`/`res.DefaultMailbox` carry the whole three-path mailbox; a configured directory needs no assent. A directory whose config *exists but will not load* is deliberately not gated (that is `Mailbox.ConfigProblem`'s to say) — defensible reading of the criterion, and see the hand-off warning below.
- **`list` and `remove` unchanged, work outside every root** — Yes. Grep confirms `projectsRoots` is read only on the add path; `TestProjectRemoveAndListOfAPathOutsideEveryRootStillWork` covers both verbs on an entry the ring no longer covers.
- **The enumerated test list** — all present and passing: inside a root (incl. second-listed root and root-as-itself); outside refused with absence proven by directory asserts; `..` and symlink from inside a root; `~` expanded and a literal `~` dir not home; unset split CLI-vs-tool; remove outside roots works; plus shape refusals (scalar, mapping entry, relative, empty) at both readers — the loader and the command's own document reader.

## 2. Is it correct

Ran from `src/` on the read-only tree, caches under `/tmp`, nothing written (verified afterwards: `find -newer` shows only the seven changed files, no new files, no build artifacts — `go build ./...` with multiple packages discards executables):

- `go build ./...` — pass
- `go vet ./...` — pass
- `gofmt -l .` — prints nothing
- `go test ./...` — **all green**: `ok github.com/CalebFrench 221.8s`, docker and task packages ok, including `TestSuitePassesUnderAmbientGitEnv`. The two environmental failures the coder reported (stamp test via broken git metadata) do not reproduce here — same as the previous review found.
- Targeted `go test -race` over the whole roots test set — ok.

The three nits from the prior review are applied and are exactly the three claimed: `settingLevel`'s comment is un-numbered ("The server's settings are all exact leaves"), `config_levels_test.go` says "The same six", and the exit-1 enumeration in `cmd_project.go` now names "a path outside every `server.projectsRoots`". No test asserts on those strings; the behavior is untouched. The "There are five" in the `OrcAiConfig` block was correctly left alone (restart-settings list).

Touched files are exactly what the ticket implies; `config_levels_test.go` is forced by adding a sixth entry to `serverSettings` (the table test iterates the map). Nothing unrelated changed.

## 3. Is it written like this codebase

Yes. The new files carry the house's why-here-in-this-order headers; refusals speak in setting-and-file names and send the reader to the file that would have allowed it (including the networked refusal's "or have a person type orc.ai project add <path>"); the rules-struct comment explains why assent comes through a method rather than a rebuildable literal; tests assert with quoted error fragments and the `assertNothingCreated` helper states the harm it proves. The example YAML's prose matches the register of its neighbors.

## Notes for whoever next touches these files (non-blocking)

1. **Hand-off warning, most important item:** the operator-endpoint ticket must wire `addProjectUnder(dir, networkedProjectAdd)` — not `addProject`, which is keyboard rules and has no roots-required or no-config gate — must call `.acceptingDefaultMailbox()` and print `res.DefaultMailbox`, and must surface `res.Mailbox.ConfigProblem`, since a directory holding a config that exists-but-won't-load is intentionally *not* gated by `gateProjectConfig` and the default-mailbox surprise reaches the message-reader through that side door otherwise. This is written in the coder's submission; it needs to travel into the `serve-an-operator-mcp-endpoint` ticket itself.
2. The literal-`~` half of the tilde test is slightly indirect: the candidate `<elsewhere>/~/proj` fails because it stands under no root, which proves root-side expansion (the refusal prints `$HOME/src`) rather than constructing a literal `~` directory at `$PWD` against a `~`-written root. `expandProjectsRoot`'s refuse-relative-after-expand plus the loader's relative-entry test cover the underlying behavior by construction, so this is a test-shape nuance, not a hole.
3. Gray zone already twice-noted and deliberately kept: `projectsRoots: []` written explicitly equals unset (no ring for the keyboard CLI), unlike `mailbox.taskExt` which refuses an explicit empty list. Stated in `gateWithinRoots`'s comment; the ticket only specced unset; fine to leave. Likewise the networked refusal of an already-listed path outside the ring says "outside every root" rather than "already listed" — ring-before-list is commented as intentional.

## State handed on

Tree is byte-for-byte what I was handed (read-only mount; I ran only build/vet/gofmt/test/-race, all artifacts to `/tmp`). Changes remain uncommitted — the seven files above for the commit agent. Everything gates green.
