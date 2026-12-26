---
id: worktree-per-task-636a0a3f
agent: review
priority: 5
history:
  - {run: 6b239916dea9, agent: coder, start: "2026-11-07T03:50:59.422476997Z", end: "2026-11-07T04:00:02.055755893Z",
    exit: 0}
  - {run: a919c7f27300, agent: review, start: "2026-11-07T04:29:55.932508462Z", end: "2026-11-07T04:53:26.862379479Z",
    exit: 0}
  - {run: 63950df289b4, agent: review, start: "2026-11-07T06:11:48.394154469Z", end: "2026-11-07T06:34:46.23276696Z",
    exit: 0}
---
# worktree per task

## Description

An agent that may write the project currently edits `docker.workDir` in place: the one
tree, shared with whoever is holding it. Give every writable run its own git worktree,
named after the task, and mount that at `/work` instead.

The worktree is what makes a run resumable and separable: the second run of a ticket
finds the directory and the branch it left behind, and a run that goes wrong has
changed a branch nobody is working on rather than the checkout a person is standing in.

## Acceptance criteria

- A `workMode: rw` run gets `/work` mounted at `<git.workDir>/<task id>`, on a branch
  named `<task id>`.
- Running the same ticket twice reuses that directory and its branch; the second run
  sees what the first one did, and no branch is created twice.
- A `workMode: ro` run still mounts `docker.workDir`, read-only, and creates nothing.
- With no repository at `docker.workDir`, the run does not start: the log says why, the
  ticket goes back to `blocked/`, and no half-made worktree is left behind.
- `git worktree list` on the host shows one entry per ticket that has ever run, at the
  configured location.

## Plan

Config, one new key, defaulted and made absolute in `resolvePaths` with the other
paths because Docker wants an absolute bind source:

```yaml
git:
  workDir: ../orc.ai-wt   # default: a sibling named <repo folder name>-wt
```

The repository is whatever `docker.workDir` sits in, found with
`git -C <docker.workDir> rev-parse --show-toplevel`: `-C` so the server never chdirs,
and `--show-toplevel` fails with a non-zero exit when there is no repository, which is
the same command doing the lookup and the check.

Then, per run, in a new `git.go`:

    git -C <repo> worktree add <git.workDir>/<task id> -b <task id>

three cases, in this order:

1. the directory is already there, use it, which covers the second run of a ticket;
2. the branch exists but the directory does not, `worktree add <path> <task id>` with
   no `-b`, so the branch is picked up where it was left;
3. neither, and `-b` creates it at `HEAD` of the main checkout at claim time.

`containerSpec` should stop reaching for `cfg.Docker.WorkDir` and take the source of
`/work` as an argument, so the mount decision is made once by the caller: worktree for
writable agents, configured directory for read-only ones. `runAgent` does the worktree
before rendering the prompt, since the prompt names `/work`.

Ownership comes with this, not after it: the container runs as the host's uid and gid,
so a file an agent creates belongs to whoever owns the repository rather than to root,
and git does not call the tree dubious on the way back. `docker.ContainerSpec` needs a
`User` field, set from `os.Getuid` and `os.Getgid`. The one thing it drags in is pi's
own state: as a non-root user it cannot write `/root/.pi/agent`, so the three files we
mount today go under a `PI_CODING_AGENT_DIR` in a directory it can write, and the
generated `mcp.json` and model catalog follow that path rather than the home directory.

## Out of scope, deliberately

**Git inside the container.** The worktree's `.git` file holds an absolute path to
`<repo>/.git/worktrees/<task id>`, which does not exist at that address inside a
container. So the agent gets files and no repository: `git status` in there is useless
until `.git` is mounted or the paths are made to line up. This ticket is only about
creating worktrees and mounting them.

**Relative paths.** `--relative-paths` and `worktree.useRelativePaths` exist from git
2.48 and would survive a tree being moved. Not used: plain absolute `gitdir:` links are
what every git has always written, and nothing here is portable across the host/container
boundary either way. Host git is 2.56.0, the container's is 2.54.0, so it stays
available later.

**Cleanup.** Nothing removes a worktree or a branch. A hand-deleted directory leaves a
registration behind until `git worktree prune`, which is also why case 1 above checks
the directory rather than asking git.

**Merging back.** Nobody merges the branch a run leaves, and nothing says who picks the
next agent. Both are routing, not worktrees.

**Writable worktrees in parallel.** Two writable runs of different tickets get two
worktrees and no coordination, which is what a worktree is for; two runs of the same
ticket is the case the `.wip` claim already prevents.

---

# coder - 6b239916dea9

## What was done

Every writable run now gets its own git worktree, mounted at /work, on a branch named after the task; read-only runs are unchanged. All changes are in src/, the Go module github.com/CalebFrench.

### Config (src/config.go)

New top-level key:

    git:
      workDir: ../orc.ai-wt   # default: sibling of docker.workDir named <repo folder name>-wt

- Defaults in resolvePaths, after the loop that absolutizes the other paths, so the default is computed from the absolute docker.workDir (computing it from the relative "." first produced "./.-wt" - caught by test) and is absolute already, as Docker requires of a bind source.
- An explicitly written value is resolved against the working directory like every other path.

### Worktrees (src/git.go, new)

- repoRoot(workDir): git -C <workDir> rev-parse --show-toplevel. -C so the server never chdirs; the non-zero exit when there is no repository is the check as well as the lookup, and the error comes back as "no git repository at <dir>: <git stderr>" so the log says why.
- worktreeFor(cfg, id) returns <git.workDir>/<task id>, in the ticket's three cases and order:
  1. directory exists -> use it (second run of a ticket; checks the directory, not git, because a hand-deleted directory leaves a registration behind);
  2. branch exists, directory does not -> git worktree add <path> <task id> (no -b), picking the branch up where it was left;
  3. neither -> git worktree add <path> -b <task id>, at HEAD of the main checkout at claim time.
- branchExists is git show-ref --verify --quiet refs/heads/<id>; exit 1 is "absent", anything else is a real error. The git helper returns a gitExit error carrying the exit code and stderr, because a wrapped error string cannot be told apart.
- Deviation from the plan, necessary: before either add, worktreeFor runs git -C <repo> worktree prune. Without it, case 2 cannot happen: git refuses worktree add at a path that is missing but still registered ("missing but already registered worktree; use 'add -f' to override, or 'prune' or 'remove' to clear"), which is exactly the hand-deleted-directory situation the ticket describes. Prune clears stale registrations only - it touches no directory that is there and no branch - so it is not the cleanup the ticket puts out of scope.
- Everything that can fail fails before a tree is made, so a run that does not start leaves no half-made worktree: the repository lookup, the branch check and the prune all exit without creating anything, and the <git.workDir> root is only MkdirAll'ed after the repository lookup succeeds.

### Container (src/agent.go, src/docker/docker.go)

- runAgent resolves the worktree before rendering the prompt, since the prompt names /work. workSource defaults to cfg.Docker.WorkDir; a writable agent replaces it with the worktree. On worktree failure the run does not start: the reason is logged as agent[<id>]: no git repository at ..., and the ticket goes back to the blocked directory via moveTask (same helper the mailbox uses when a task names no agent). No history entry is written, matching that convention for a run that never started.
- containerSpec now takes the source of /work as an argument instead of reaching for cfg.Docker.WorkDir; the mount decision is the caller's, and the mount is still the guard (ReadOnly: !agent.Writable()).
- ContainerSpec gains User, set to "uid:gid" from os.Getuid/os.Getgid and passed to container.Config.User, so files an agent creates belong to whoever owns the repository and git does not call the tree dubious ownership on the way back.
- pi's own state follows: the container env gains PI_CODING_AGENT_DIR=/pi. Verified against the pi docs (docs/configuration.md, docs/environment-variables.md): PI_CODING_AGENT_DIR names the agent directory (default ~/.pi/agent), so the three files pi reads sit directly in it - /pi/auth.json, /pi/models.json, /pi/mcp.json - all still read-only bind mounts of the host's ~/.pi/agent/auth.json, docker.modelsConfig and docker.mcpConfig.
- Second deviation, to make "a directory it can write" actually true: /pi is a writable bind mount of a host directory the server owns, ~/.orc.ai/pi (piStateDir, created in containerSpec with MkdirAll). If only the env var were set, the daemon would root-create the /pi mount target and the container's user would own nothing in it, so pi's sessions and state could not be written. The three read-only files land inside that mount.
- Comment updates: Docker.WorkDir, Docker.ModelsConfig, and the mcpconfig/modelsconfig doc comments no longer claim /root/.pi/agent targets.

### Tests

- src/git_test.go (new, skips when git is absent): the three worktreeFor cases against a throwaway repository, including that the second run sees the first run's committed file, that after a hand-deleted directory the branch is picked up without a second branch being made, and that git worktree list then holds the main checkout plus the one entry at the configured location; the no-repository case (error text, and neither the ticket directory nor the worktrees root left behind); case-1 reuse of an existing directory that never touches the repository; repoRoot from a nested directory and its no-repo error; the git.workDir default and override.
- src/agent_test.go: TestWorkModeMount now checks /work's source as well as its mode, passing the source the way runAgent does; new TestContainerSpecIdentityAndPiState checks User is the host's uid:gid, ORC_RUN and PI_CODING_AGENT_DIR in the env, the writable /pi mount, and the three read-only files at /pi/{auth,mcp,models}.json.
- go build, go vet, gofmt and go test -race -count=1 all pass (no docker daemon in this environment, so the opt-in DOCKER_TEST container tests are skipped, as before; the identity and pi-state behavior is asserted at the spec level, not against a daemon).

## What the next agent needs to know

- Inside the container, git is still useless on purpose: the worktree's .git file points at an absolute <repo>/.git/worktrees/<task id> that does not exist at that address in the container. Git work in the container (mounting .git, aligning paths, --relative-paths) and merging the branches back are both deliberately out of scope of this ticket.
- Nothing removes a worktree or branch, by design. A hand-deleted worktree directory is handled on the next run by the prune in worktreeFor; a hand-deleted branch makes the next run start fresh via the -b case.
- The branches the runs leave (one per task id, e.g. worktree-per-task-636a0a3f) are untracked work until someone decides on a merge policy; that is routing, not worktrees.
- The dev container runs as root over a tree owned by uid 1000, so I had to add git config --global --add safe.directory /work in the container's root home to run git and the test suite at all. In production the server runs as the repository owner, where this does not apply.
- The pi state directory is ~/.orc.ai/pi on the host; it is shared by every agent container and will accumulate pi sessions over time. If that growth matters, it is a candidate for the cleanup ticket that this one deliberately is not.

---

# review - a919c7f27300

**Not as it stands.** The worktree mechanism itself is right and I would take it; what is in the way is the pi-state directory the container change dragged in — `PI_CODING_AGENT_DIR` now points every agent at one persistent, shared, *writable* host directory (`~/.orc.ai/pi`), which is a code-execution surface the ticket never asked for, and the diff deletes the sentence that described the old guarantee against it. Fix that and the unset `HOME` next to it, plug the two test holes below, and this is mergeable.

Verified on a copy of the tree (read-only here, so everything ran in `/tmp`): `go build ./...`, `go vet ./...`, `gofmt -l` clean, `go test -count=1 -race ./...` passes, and the new git tests really do run rather than skip (git 2.54 present).

## 1. Does it do what the ticket asked

- **`workMode: rw` gets `/work` at `<git.workDir>/<task id>` on branch `<task id>`** — met. `runAgent` (src/agent.go:43-56) picks the source, `worktreeFor` (src/git.go:50) makes `<git.workDir>/<id>` with `worktree add ... -b <id>`, `containerSpec` mounts the argument it is handed. `id` is `task.Stem`, which strips the run id and the `.wip`, so it is the task id and not the file name — worth checking, because the whole feature rests on it.
- **Second run reuses directory and branch, nothing created twice** — met, and the best-tested part: case 1 returns the existing dir, and the test drives first run / commit / second run / hand-deleted directory, asserting one branch and the first run's file.
- **`ro` run still mounts `docker.workDir` read-only and creates nothing** — *met except the last clause.* An `ro` run now creates `~/.orc.ai/pi` on the host, on every run, from inside `containerSpec` (src/agent.go:207-215, called at :257). It is not a worktree or a branch, so the spirit holds, but the sentence is false as written, and that side effect is what the first finding is about.
- **No repository: run does not start, log says why, ticket goes back to `blocked/`, no half-made worktree** — met by code, half-met by tests. The message is `no git repository at <dir>: <git stderr>`; `moveTask` is the same helper the mailbox uses for a task naming no agent, and because nothing watches `blocked/` there is no re-claim loop (the mailbox comment says so explicitly); `git.workDir` is only `MkdirAll`'d after the repository lookup succeeds. I confirmed against real git that a failed `worktree add` leaves no directory behind. Nothing tests that the ticket lands in `blocked/`.
- **`git worktree list` shows one entry per ticket at the configured location** — met, asserted for one ticket (main checkout plus the one entry).

## 2. Is what it wrote correct — in the order someone should fix it

**a. The shared writable pi directory is a bigger change than the ticket made (src/agent.go:196-215, :261).** The ticket asked for the three files to sit "under a `PI_CODING_AGENT_DIR` in a directory it can write". The coder read that as "one persistent host directory per machine, mounted writable into every container", and the diff then removes the sentence saying pi's state "lives and dies inside the container". `<agent-dir>/extensions/*.{js,ts}` is an auto-discovered, auto-loaded location in pi (docs/extensions.md:131-133), and so are skills: a run that writes `/pi/extensions/x.js` plants code that runs in every later run of every agent on the machine, and every container can read every other task's sessions. The old shape made that impossible, and unlike a planted `.pi/extensions` inside a worktree, nothing ever diffs this one. It is also why `containerSpec` now creates a host directory — the only host path in this server that is not a config key resolved in `resolvePaths` and written at startup the way `docker.mcpConfig` and `docker.modelsConfig` are. Right looks like: keep the mount off entirely and point `PI_CODING_AGENT_DIR` at a directory that already exists and is writable inside the container's own layer, or give each run one under the convention the code already has for per-run host state — `<agent.logDir>/<task id>/<run>/pi` — which keeps sessions debuggable without making them shared or executable. The claim that the agent dir must be writable is correct (pi writes `<agent-dir>/tmp/extensions`, its debug log, its sessions); the claim that it therefore has to be one shared host directory is not.

**b. `HOME` is not set while the user now is (src/agent.go:301-304).** The image's `/etc/passwd` has no uid 1000 entry — I read it in the running image: root, the system accounts, guest 405, nobody — and `/` is 0755 root while `/root` is 0700 root, so whichever of the two dockerd gives a numeric user with no passwd entry, that user cannot write its `HOME`. pi itself mostly survives, because its writes are under `PI_CODING_AGENT_DIR`, but everything an agent shells out to does not: git cannot read or write `~/.gitconfig` (and cannot record `safe.directory`), npm has no cache, and pi resolves `~/.agents/skills` from `HOME`. One entry in the same `Env` slice: `"HOME=" + <the writable directory settled in a>`. This is the first thing to look at against a real daemon, because nothing here proves it either way — see the note at the end.

**c. `TestContainerSpecIdentityAndPiState` cannot fail for a missing mount (src/agent_test.go:135-150).** It walks `spec.Mounts` and checks each against a `want` map, so an absent mount is never noticed. I deleted the writable `/pi` mount and the `models.json` mount from a copy and the test still passed. Right looks like: mark each expectation as seen inside the loop and fail on the leftovers, so the test asserts the set rather than only its members.

**d. The decision the ticket is actually about is untested (src/agent_test.go:45-50).** `TestWorkModeMount` now recomputes `workSource` in the test with the same two lines `runAgent` uses, then asserts the mount came from it. That is tautological: it proves `containerSpec` passes its argument through, not that a writable agent gets the worktree and a read-only one gets `docker.workDir`. Same for the whole no-repository → blocked path in `runAgent`. Right looks like: lift those two lines into `workSourceFor(cfg, agent, id) (string, error)` and test it directly, and give the blocked handback a test next to the `moveTask` ones in mailbox_test.go.

**e. `git worktree prune` is repo-wide, on the person's checkout, on every first run (src/git.go:68).** The deviation is genuinely needed — I reproduced it: without pruning, `worktree add <path> <branch>` over a hand-deleted directory dies with `missing but already registered worktree`, so case 2 cannot happen at all. But prune sweeps *every* stale registration in the repository, including worktrees with nothing to do with this ticket: one a person `rm -rf`'d intending to restore, one on a volume that is momentarily unmounted. `git worktree add -f <path> <branch>` clears the one registration for that path and nothing else (also verified); its cost is that `-f` would additionally allow a second checkout of a branch legitimately checked out somewhere else, where the current code refuses and blocks the ticket. Either is defensible. What should not stand is the comment's "it clears stale registrations and nothing else" — true, but "stale" is repo-wide, and that deserves a line where the next person reads it.

**f. Two smaller edges, worth a sentence each, not a change.** An id is a filename slug, not a ref: `task.Slug` keeps `:` and `..`, both illegal in a branch name, so a ticket named that way fails at the run and lands in `blocked/` with a git message nobody will connect to the ticket name. And a writable run now gets a clean HEAD tree, so every ignored file of the main checkout is gone — in this repo that means no `.devenv` and no generated `orc.mcp.json`/`orc.models.json`, a silent change in what the first real `rw` run finds.

**Scope.** Nothing outside the ticket's remit is touched, and `docker.ContainerSpec.User` is as minimal as it could be. The `review:` agent block sitting in `config.yaml` in the same dirty tree is **not this run's work**: it was written at 04:27, twenty-seven minutes after the coder's run ended at 04:00, and it is the orchestrator's own routing config. Do not attribute it here. Also note the whole change is still uncommitted on `main` — there is no `worktree-per-task-636a0a3f` branch, so the branch this ticket is about does not exist yet.

## 3. Is it written the way this code is written

Largely yes, and unusually so. git.go reads like the rest of the package: comments say why rather than what, the three cases are written out in the doc comment in the order the code takes them, the typed `gitExit` follows the `errCrossDevice` precedent, `-C` everywhere honours the "the server never chdirs" rule, and the fail-before-creating ordering is deliberate and explained. Five things are off-key:

- config.go:31 still says `WorkMode` is "what this agent may do to docker.workDir at /work". `Docker.WorkDir`'s own comment was updated to say it is the read-only source; this one now names the wrong directory for every `rw` agent.
- agent.go:21 justifies the ordering with "because the prompt names `/work`". Nothing in the default template or the submit instructions names `/work`; only the ticket body does. The ordering is right, so fix the reason, not the code.
- `isDir` (git.go:99) is a verbatim copy of `isDir` in watcher/watcher.go:151. Harmless across packages, but a third copy belongs in `task`.
- git_test.go repeats the four `GIT_AUTHOR_*`/`GIT_COMMITTER_*` variables in both `gitRepo` and `commitIn`; one helper would say it once. `commitIn` also sits between two tests rather than with the file's other helpers — the only place in this package where a helper appears after its first caller.
- `TestWorktreeForCases` counts newlines in `git worktree list` to mean "main checkout plus one". Asserting on the lines that name the configured path would say what it means and survive a change in git's output.

And one consequence of (a) worth its own line because it is measurable: **the test suite writes to the developer's home directory.** `go test -run TestWorkModeMount .` alone created `/root/.orc.ai/pi` on this machine — I deleted it and reproduced it. The package's `TestMain` exists precisely to keep the machine out of the tests; `containerSpec` creating host state puts it back. Fixing (a) fixes this; if (a) is kept as it is, `TestWorkModeMount` needs `t.Setenv("HOME", t.TempDir())` the way `TestContainerSpecIdentityAndPiState` already has.

## What the next agent needs to know

- Nothing on the container side of this has ever run against a daemon. This review run was itself started by the pre-change server — it runs as root, has no `/pi`, and has no `PI_CODING_AGENT_DIR` — so findings (a) and (b) are reasoned from the image (`/etc/passwd`, `/` and `/root` permissions) and pi's docs, not observed. One `docker run` with the new binary settles both, and it also settles the only other thing I could not check: nested read-only bind targets created inside the writable `/pi` mount.
- The prune deviation is correct and necessary; I reproduced the failure it prevents and confirmed that prune-then-add picks the branch up with its commits and without a second branch.
- `git worktree add` leaves no directory behind when it fails: checked for branch-exists and branch-checked-out-elsewhere, and for a repository with no commits, where git infers `--orphan` and succeeds.
- Do not let the pi-state question be answered with "the ticket asked for it". It asked for a writable directory; it did not ask for a shared, persistent, executable one.

---

# human - edits

Applied by the human after that review, not by an agent.

Fixed:

- **HOME.** Docker's answer for a numeric user with no passwd entry is `HOME=/`, and `/.cache` is not writable, so `go build` died with "failed to initialize build cache at /.cache/go-build" before compiling anything — every agent that builds, not only the writable ones. The container gets `HOME=/tmp` now, asserted in the spec test. Checked both ways in a container as `1000:100`: fails without it, `go test ./...` passes with it.
- **The two test holes.** `workSourceFor(cfg, agent, id)` is a function `runAgent` calls, tested directly for read-only, writable and no-repository; `TestWorkModeMount` now claims only what it proves, which is what `containerSpec` does with the source it is handed. The mount test marks expectations seen and fails on leftovers, so an absent mount fails — checked by mutation, since a test that cannot fail is what was reported: `/pi` at the wrong target and a `/work` forced read-only both fail now.
- `git_test.go`: one `gitEnv()` for the four identity variables, `commitIn` back with the helpers, and the worktree-list assertion names git's own paths instead of counting newlines.
- Comments: `AgentSpec.WorkMode` no longer names `docker.workDir`; the `runAgent` ordering reason no longer claims the prompt names `/work`; the prune paragraph says what prune does rather than "and nothing else".
- `isDir` moved to a new `src/util.go`.
- `AGENTS.md` added: what a read-only tree does and does not cost a Go build, and that devenv is host-only, so run `go` directly and treat `devenv.nix` as a reference, not as a description of the container.

Deliberately not fixed:

- **The shared writable pi directory**, and `PI_CODING_AGENT_DIR` with it. That is `declarative-container-mounts-c5e0aa26`, which replaces `workMode` with declared mounts and is where `/pi`, `auth.json` and the build caches get decided. Nothing about pi's state changed in this pass, so the finding stands until that ticket lands.
- **`git worktree prune`**, unchanged and still repo-wide: worktrees being deleted and listed is not this ticket's subject, so only the comment changed.
- **The ignored-files note** is dropped as a non-problem. `.devenv` is host state, and `orc.mcp.json` and `orc.models.json` reach the container as mounts rather than from the tree.
- Three files in the tree were `root:root`, written by a root container before the `User:` change — `src/git.go`, `src/git_test.go`, `src/watcher/watcher_test.go` — and were chowned by hand.

Nothing is committed. The feature, these fixes and the prompt changes are one dirty tree on `main`, and there is still no branch named for this ticket.

---

# review - 63950df289b4

**Not as it stands.** One thing is in the way, and it is three lines to close: `worktreeFor` builds the source of `/work` straight out of the ticket's file name with no validation, so a task id that is a single `..` component returns *the parent of the worktrees root* with `err == nil` and `runAgent` mounts it **read-write**, having asked git nothing and created no branch. Everything else the ticket asked for is done, four of five criteria met cleanly and the fifth met but tested for one ticket only, and the pi-state directory that blocked this last time is now dispositioned into a ticket that actually exists, which I accept. Fix the id guard, cover the blocked handback with one test, and un-damage the `runAgent` doc paragraph, and I would take it.

## What I ran, and what that proved

`/work` is mounted `ro` here, so all mutation and git experimentation happened in a copy at `/tmp/rev` and in throwaway repos under `/tmp/g`.

- `go build ./...`, `go vet ./...`, `gofmt -l` (recursive, untracked files included), `git diff --check`: all clean.
- `go test -count=1 -race ./...` and `-count=2 ./...`: pass. The new git tests **execute** rather than skip (git 2.54.0 in this container; host is 2.56.0).
- A mutation suite against the copy, to check the claims rather than the intentions. Caught: dropping the `/pi` mount, retargeting it, making it read-only, mounting `auth.json` writable, forcing `/work` read-only, ignoring the `workSource` argument, dropping `User`, dropping `HOME=/tmp`, dropping the prune, always using `-b`, dropping the directory-first check, rewording the no-repository error. **Not caught: two things, both named below** — the `runAgent` wiring, and `branchExists`'s exit-code discrimination.
- This run's own container turned out to be live evidence, and it settles three things the last review could only reason to. `/proc/self/mountinfo`: `/work` is a **ro** bind of `/home/cfrench/src/orc.ai`; `/pi` is a **rw** bind of `/home/cfrench/.orc.ai/pi` with **three ro binds nested inside it** (`auth.json`, `mcp.json`, `models.json`). `id` is `1000:100`, `/tmp` is writable, my session file is `/pi/sessions/--work--/...jsonl`. So: the container side has now run against a daemon; nested read-only-inside-writable works; `HOME=/tmp` is correct and doing its job (the go build cache landed in `/tmp/.cache`).

## 1. The acceptance criteria, one at a time

- **`workMode: rw` gets `/work` at `<git.workDir>/<task id>` on branch `<task id>`** — met. `runAgent` (src/agent.go:44) asks `workSourceFor` (src/agent.go:196), which calls `worktreeFor` (src/git.go:51) doing `worktree add <path> -b <id>`, and `containerSpec` (src/agent.go:261) mounts the source it is handed. I checked that `id` is `task.Stem`, the task id rather than the file name, because the whole feature rests on it.
- **Second run reuses the directory and the branch, nothing created twice** — met, and the best-tested part of the change. Mutation confirms the coverage is real: deleting the directory-first check or the prune both fail `TestWorktreeForCases`.
- **`ro` still mounts `docker.workDir`, read-only, and creates nothing** — met for the mount, verified live in this container, and `TestWorkSourceFor` asserts a read-only run leaves no `<git.workDir>` behind. The "creates nothing" clause is still false, because `containerSpec` makes `~/.orc.ai/pi` on every run including this one. See finding 4.
- **No repository: run does not start, log says why, ticket to `blocked/`, no half-made worktree** — met in code, untested in the repo. The message carries git's own stderr; `<git.workDir>` is only `MkdirAll`'d after the lookup succeeds (src/git.go:57-63); a failed `worktree add` leaves no directory, which I confirmed against real git. I verified the handback by hand because the suite does not: from `active/fix-thing-1a4b3c4d.63950df289b4.md.wip` it publishes `blocked/fix-thing-1a4b3c4d.md` and removes the source.
- **`git worktree list` shows one entry per ticket** — met, asserted for one ticket. Two ids really do give main plus two entries; the suite only proves one.

## 2. Is it correct — in the order someone should fix it

**a. A task id that is a path component escapes `<git.workDir>`, and nothing checks it (src/git.go:52).** `id` comes from `task.Stem` (src/agent.go:38) and goes into `filepath.Join` unchecked. Verified against the submitted code: `task.Plain("...md", [".md"]) == true` with `Stem == ".."`, so the watcher will claim it, and `worktreeFor(cfg, "..")` returns `filepath.Dir(cfg.Git.WorkDir)` with `err == nil` — on this machine `/home/cfrench/src`, mounted at `/work` writable, no branch, git never consulted. The sibling case is `..md` → id `.` → `worktreeFor` hands back the worktrees root itself, as soon as it exists; before it exists you die inside git with `fatal: '.' is not a valid branch name`. Same root cause as the earlier review's `:`/`.. nit` (verified: `-b 'foo:bar'` and `-b 'a..b'` both die and leave no directory). Right looks like one guard at the top of `worktreeFor`, before the `Join`: `git check-ref-format refs/heads/<id>`, or the local version `id != filepath.Base(id) || id == "." || id == ".."`, with the log saying "task id %q is not usable as a branch name". That single guard closes the traversal, the `:` nit, and `runLogPath` (src/agent.go:189), which joins the same id into `logDir` and today would write a run log above the log directory. Likelihood is honestly low — a person has to name a ticket `...md` and it has to name a writable agent; an agent cannot create ticket files, since the mailbox is not mounted into the container. But the cost is three lines and the failure is a writable mount of a directory nobody chose.

**b. Nothing in the design commits to the branch, so every task branch will sit at HEAD forever.** A worktree's `.git` is `gitdir: <repo>/.git/worktrees/<id>`, absolute; with that address absent git says `fatal: not a git repository: (null)` and `status`, `add` and `commit` all die — I reproduced the container's situation by moving the repository out from under a worktree. The ticket declares in-container git out of scope, so no criterion fails. What is missing is the consequence, which is written nowhere in the tree: `git worktree list` will show one entry per ticket, each pointing at the *same* commit, and every run's work survives as uncommitted files on the host. And the test hides it — `commitIn` (src/git_test.go:75) commits from the test process, i.e. from the host side, which nothing in production does, so "the second run sees what the first one did" passes for a reason that does not exist in a real run (the file survives because the *directory* does). The sharp edge: a hand-deleted worktree destroys that uncommitted work permanently, and prune plus `add <branch>` then restores an empty branch. Right looks like: at minimum, say it in `git.go`'s doc comment and in `AGENTS.md`, which is silent about what `/work` even is for a writable run; properly, a host-side `add -A; commit -m "run <run>"` in `runAgent`'s post-run phase next to `recordHistory` (src/agent.go:114 onward), which is also the only thing that gives the deliberately-deferred "merging back" ticket anything to merge.

**c. The blocked handback is untested, and so is the fact that `runAgent` calls `workSourceFor` at all.** Deleting `moveTask(taskPath, cfg.Mailbox.Blocked, exts)` at src/agent.go:47-49 leaves the whole suite green; so does replacing src/agent.go:44 with `cfg.Docker.WorkDir`. `TestWorkSourceFor` (src/agent_test.go:78) tests the decision, which is real progress from last time, but no test covers the criterion. Right looks like a small seam — pass the container step in as a function, or extract `prepareRun(cfg, agent, run, taskPath) (docker.ContainerSpec, error)` that `runAgent` consumes — then one test with `cfg.Docker.WorkDir` pointed at a plain temp dir asserts no container, the file in `blocked/`, and the reason logged. src/mailbox.go:70-73 is the precedent for the handback, and nothing watches `blocked/`, so there is no re-claim loop.

**d. `~/.orc.ai/pi` is now a deployed fact, and there is a one-token mitigation neither this pass nor the follow-up ticket names.** I am not re-litigating the design: `tickets/blocked/declarative-container-mounts-c5e0aa26.md.draft` exists, is being edited by a person right now (its mtime moved under me at 06:30), and intends a writable `/pi`. What the situation is, now observed rather than reasoned: `/pi` is rw and shared by every container, all of which run as the same uid, and pi wrote `mcp-auth.json` and `models-store.json` into it during this run, so every run can read every other run's credential stores; and pi auto-discovers `<agent-dir>/extensions/*.{ts,js}` globally (docs/extensions.md:131-133), so one planted file runs in every later run of every agent on the machine. Two things close most of that without waiting for the mounts rewrite: (i) `Cmd` (src/agent.go:307) could carry `--no-extensions -e builtin:mcp` — docs/cli.md:196-198 says that disables discovered, configured *and* built-in extensions while keeping built-in MCP support, which is what carries `SubmitResults` — and `--no-skills` does the same for `<agent-dir>/skills`; verify against a daemon before landing, because if `SubmitResults` disappears the run is dead in the water. (ii) AC3's literal "creates nothing" is fixable inside this ticket by moving `piStateDir`'s `MkdirAll` (src/agent.go:221) to startup, where `writeMCPConfig` and `writeModelsConfig` already make their files (src/main.go:87,96) — which is also the option the follow-up draft itself lists, and it takes the last host-side side effect out of a function whose name says it only describes a container.

**e. The repo-wide `git worktree prune` — the deviation is right; the comment still under-reads its own scope.** I confirmed the deviation is necessary, and hit git's `missing but already registered worktree; use 'add -f' to override, or 'prune'` message organically while probing. I also confirmed the blast radius: prune removes the registration *and* the admin directory of any worktree whose directory is gone, including a person's own `rm -rf`'d worktree or one on a volume that is momentarily unmounted; the branch survives. src/git.go:41-45 says prune leaves "a tree that is present, and every branch" alone, which is true and is not the question. Say whose registrations go, or use `worktree add -f <path> <id>` for case 2, which git's own hint says clears that one path and nothing else — its cost is tolerating a double checkout of a branch that is legitimately checked out elsewhere, where today's code refuses and blocks the run (verified). Either is defensible; the unlabelled repo-wide sweep is not.

**f. Two criteria are implied rather than asserted.** AC5 is tested for one ticket; add a second id to `TestWorktreeForCases` and the "one entry per ticket that has ever run" claim is tested instead of inferred. And `branchExists`'s exit-code discrimination (src/git.go:86-95) is untested: drop the `&& exit.code == 1` and the suite stays green, so "not a repository" (128) is silently read as "no branch". One table case fixes it.

**g. `git.workDir`'s default tracks `docker.workDir`, not the repository (src/config.go:287).** When `docker.workDir` is a subdirectory of the repo, the default lands *inside* the repository and git does not hide it — verified `?? sub-wt/` in `git status`, nothing added to `.git/info/exclude`. Here `docker.workDir` is the repo root so the default is `/home/cfrench/src/orc.ai-wt`, exactly what the ticket asked for. The comment at src/config.go:83-85 says "a sibling of docker.workDir named `<repo folder name>-wt`", which only agrees with itself when those are the same directory; say which one it tracks. Deriving from the repo root that `repoRoot` already finds would cost a git call at config load, which may be the wrong trade — but pick one and say it.

**h. Two small things.** Nothing logs where `/work` came from: src/agent.go:100 names the run log's destination but not the mount source, which is the first thing anyone wants when a worktree is wrong. And a run that fails before starting writes no history entry while one that dies after the container starts does (src/agent.go:129-140), so the ticket file holds no trace of the attempt in the no-repository case; that matches the mailbox convention for a task naming no agent, so it is defensible, but it is a difference a person will notice.

## 3. Is it written the way this code is written

Mostly yes, and the parts nobody asked for are the ones that show it: `git.go` states its three cases in the doc comment in the order the code takes them, `-C` everywhere honours "the server never chdirs", `gitExit` follows the `errCrossDevice` precedent, the fail-before-creating order is both deliberate and explained, and src/config.go's default-after-the-loop argues its case the way the rest of that function does. Four things are off-key:

- **src/agent.go:18-30 is visibly damaged.** Line 20 ends `- and mounts it at /work;` and line 21 starts `The source of /work is settled...` — a sentence boundary turned into a semicolon with a capital behind it — and line 23 now wraps short mid-thought. The same fact is then restated at 28-30 and a third time inline at 41-43. This package's comments are composed prose wrapped near 80 columns; re-read the paragraph and say each thing once: first paragraph what a run is and what a writable one gets mounted, second that a run which cannot get its tree does not start and the ticket goes to `blocked/`. Delete 28-30 or 41-43.
- **`isDir` was relocated, not deduplicated.** src/util.go:9 is a second copy; watcher/watcher.go:153 is still there. watcher already imports `task`, so `task.IsDir` is the only home that would leave one function in the tree. src/util.go is also the only file in package main named for a category rather than a thing — and src/git.go:53 is its sole caller in main, so git.go would hold it honestly.
- src/git_test.go is now tidy in exactly the way was asked: one `gitEnv()` (line 13), all five helpers ahead of the tests (22-90), and the worktree-list assertion (167-177) names git's own paths instead of counting newlines.
- The seen-and-leftovers mount assertion (src/agent_test.go:205-223) works as claimed — I verified it by mutation, which is the only honest way to check a test that is meant to fail.

## Scope and attribution

The coder's work is src/git.go, src/git_test.go, src/util.go, the `/work` plus `User` plus pi-state parts of src/agent.go, the `Git` block and the moved-path comments in src/config.go, `User` in src/docker/docker.go, and the two doc-comment files mcpconfig.go and modelsconfig.go. `docker.ContainerSpec.User` is as minimal as it could be and goes straight to `container.Config.User`. Nothing in the tree wanders into the ticket's out-of-scope list: no cleanup, no merging, no in-container git.

**Not this run's work, and not to be credited or reverted here**: the `defaultPreamble` in src/prompt.go with its two tests, the `AgentSettings` comment, the `cfg.Agent.Preamble` default and config_test.go's assertion, AGENTS.md, and the `review:` block in config.yaml. Their mtimes are 05:00-05:58; the coder's run ended at 04:00. AGENTS.md is accurate — every claim in it matched the container I am in — but it belongs to a prompt ticket.

## What the next agent needs to know

1. **Nothing is committed and there is still no `worktree-per-task-636a0a3f` branch** (`git branch -a` shows main only, HEAD 7c81368). This is not cosmetic: if the next run of this ticket is a `rw` run under a binary built from this tree, `worktreeFor` cuts it at HEAD, and HEAD contains none of these files — the next coder would get a `/work` with no `git.go` in it and be asked to fix findings in files that are not there. Commit the work, or run the next attempt read-only.
2. `git status` inside an `rw` container will die with `fatal: not a git repository: (null)`. Agents will hit this and waste a turn. Out of scope for this ticket, not out of scope for AGENTS.md, which currently says nothing about what `/work` is for a writable run.
3. Two open questions in `declarative-container-mounts-c5e0aa26` are answered by this run's container and can be crossed off: nested read-only binds inside a writable `/pi` work, and `HOME` is settled by src/agent.go:318 — the draft's "nothing here decides HOME" paragraph is already stale.
4. The suite is clean under `-race` and `-count=2` and creates nothing outside a test's own temp dir; `TestWorkModeMount` and `TestContainerSpecIdentityAndPiState` both `t.Setenv("HOME", ...)`, which is what keeps `~/.orc.ai/pi` out of the developer's home. The structural fix for that still belongs to the next ticket, not here.
5. Do not expect a write here: `/work` is `ro`. `go build`, `go vet` and `go test` work fine (GOCACHE under `HOME=/tmp`); `gofmt -w`, `go mod tidy` and `go get` will fail, so say so rather than working around it.

## Tree integrity

I changed nothing and could not: `touch /work/.probe` fails with "Read-only file system". An md5 manifest of every file outside `.git`, `.devenv` and `logs` is byte-identical to the one taken on arrival, and `git status --porcelain` is unchanged. The only bytes that moved under me were `logs/worktree-per-task-636a0a3f/review-63950df289b4.log` — my own run's log, written by the server — and `tickets/blocked/declarative-container-mounts-c5e0aa26.md.draft`, edited on the host at 06:30 while I was reading it; my summary of that draft is from the snapshot I read a few minutes earlier.
