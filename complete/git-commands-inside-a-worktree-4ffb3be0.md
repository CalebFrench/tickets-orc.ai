---
id: git-commands-inside-a-worktree-4ffb3be0
agent: coder
priority: 5
history:
  - {run: fc203848f792, agent: coder, start: "2026-11-07T07:56:27.976193744Z", end: "2026-11-07T08:01:38.490618643Z",
    exit: 0}
---
# git commands inside a worktree

## Description

A writable run gets a worktree at `/work`, and git does not work in it. The worktree's `.git`
is a file holding `gitdir: <repo>/.git/worktrees/<task id>`, an absolute path on the host that
does not exist in the container, so every command answers `fatal: not a git repository:
(null)` - `status`, `diff`, `add`, `commit`, all of it. An agent cannot ask what it changed or
stage part of it; it is working in a tree git does not recognise.

Two halves fix it, and it needs both: mount the repository's git directory, and tell git where
it is rather than leaving the worktree's pointer to do it.

## Acceptance criteria

- Every run gets `<repo>/.git` at `/repo.git` and the two variables. With no config the mount is
  read-only, so `git status`, `git log` and `git diff` answer in `/work` while writes are
  refused.
- `agents.<name>.gitDir: true` makes that one agent's mount read-write, and only that one: write
  access to the repository's git directory is not a decision the others inherit.
- Inside a run with the flag, `git status`, `git diff`, `git add` and `git commit` all work at
  `/work`, with no `fatal: not a git repository`.
- The branch, the index and the refs are the worktree's own: a change made in one task's
  container is not a change in another task's worktree.
- Commit identity comes from `git.authorName` and `git.authorEmail` when set, exported as the
  four `GIT_AUTHOR_*` and `GIT_COMMITTER_*` variables, because `HOME=/tmp` has no `.gitconfig`.
  With neither set, git is left to its own devices.
- Nothing in the server's own git does: the host still runs `worktree add` and friends with
  `-C`, and the container's git is the container's business.

## Plan

`runAgent` already knows the task id and asks `workSourceFor` for the tree; this needs the
repository as well, so the answer becomes the repository root and the worktree path rather than
a bare path, and `containerSpec` takes both.

Environment, alongside `HOME` and `ORC_RUN`, on every run:

```
GIT_WORK_TREE=/work
GIT_DIR=/repo.git/worktrees/<task id>     a run with a worktree
GIT_DIR=/repo.git                         a run without one
```

Mount, alongside `/work`, on every run - the supervisor's, like `/work`, so no repository path
is written down twice and the mount cannot exist without the matching environment:

```
<repo>/.git -> /repo.git        read-only, or read-write with gitDir: true
```

`GIT_DIR` pointing at the worktree's own metadata is what makes the branch and the index the
worktree's instead of the main checkout's; `GIT_WORK_TREE` is what makes the paths in `git
status` the ones the agent sees. Neither works without the mount.

Read-write is what a commit needs rather than a preference: the index and the branch live under
`.git/worktrees/<task id>`. The same mount carries `hooks/`, which git runs on the host, and the
metadata of every other worktree, so a writable agent gets the repository's git directory in
full and not only its own corner of it.

Config, in the `git:` block:

```yaml
git:
  authorName: orc.ai agent
  authorEmail: agent@localhost
```

Both optional. A `~/.gitconfig` mount says the same thing more tidily once declarative mounts
land; this is the way that works now.

Nothing here guards against `docker.workDir` not being the repository. Along with pi being in
the image, git being in the image and Docker being on the host, the app assumes the work
directory is a git repository root - `repoRoot` already refuses a run when it is not - which is
what makes `GIT_WORK_TREE=/work` and `<repo>/.git` the right pair. There is no third case.

---

# coder - fc203848f792

## What was done

The two halves are in, per the plan: the repository's git directory is mounted into every run, and git is told where it is instead of being left to the worktree's pointer.

### Mount and environment (src/agent.go)

- Every run mounts <repo>/.git at /repo.git (new const containerRepoGit), read-only by default. The mount is built in containerSpec alongside /work, from the repository path the caller already answered, so the repository path is written down once and the mount cannot exist without the matching environment.
- Every run gets GIT_WORK_TREE=/work and GIT_DIR alongside HOME and ORC_RUN. GIT_DIR is /repo.git/worktrees/<task id> when the agent is writable (a run with a worktree, so the branch, index and refs are the worktree's own) and /repo.git otherwise.
- gitDir: true on an agent makes that agent's /repo.git mount read-write and only that agent's; the decision is per-agent and not inherited. The mount carries hooks/ and every other worktree's metadata, which is what a read-write agent gets in full.
- git.authorName and git.authorEmail (new keys in the git: config block, both optional) are exported on every run as the four GIT_AUTHOR_* and GIT_COMMITTER_* variables. With neither set, no variables are exported and git is left to its own devices (which for a commit is git's own refusal to find an identity).

### Plumbing

- workSourceFor now answers (repo, workSource, err): the repository root plus the worktree path or the configured directory. It resolves the repository for read-only runs too, because every run needs the git directory to mount; a workDir with no repository fails the run for every agent now, with git's own "no git repository" answer, and the ticket still goes back to the blocked directory as before.
- containerSpec takes both repo and workSource. runAgent passes them through.
- The host's git is untouched: worktreeRoot, repoRoot, worktreeFor, branchExists still run on the host with -C. Only the stale comments claiming the container "gets files, not a repository" were corrected (src/git.go, src/config.go, src/agent.go).

### Config (src/config.go)

- AgentSpec.GitDir (yaml: gitDir, bool, default false).
- OrcAiConfig.Git.AuthorName / AuthorEmail (yaml: authorName / authorEmail).
- The comment claiming a committing mode "is not implemented" was rewritten: the git directory is now mounted on every run, and gitDir is the decision that makes one agent's copy read-write.

### Tests

Updated for the new signatures: TestWorkModeMount, TestWorkSourceFor (now also asserts the repository answer and the no-repository refusal for read-only agents), TestContainerSpecIdentityAndPiState (asserts the /repo.git mount, GIT_WORK_TREE and GIT_DIR).

New:
- TestContainerSpecGitDir: the mount is read-only by default, read-write when gitDir is set, on the agent that sets it only.
- TestContainerSpecGitEnv: GIT_WORK_TREE=/work always; GIT_DIR at the worktree's own metadata for a writable agent, at /repo.git for a read-only one; the four identity variables when the config sets them and none when it does not.
- TestGitEnvWorksInAWorktree: the functional proof. It builds a real repository and two worktrees, takes the environment containerSpec answers, maps the container's paths onto the host (/work to the worktree's path, /repo.git to the repository's git directory), excludes the machine's own git settings, and runs git: status, diff --cached, add and commit all answer with no not-a-repository; the commit's author and committer are the configured identity; the commit lands on refs/heads/<task id>; main did not move; and the second worktree's tree, index and branch are all untouched by the first one's commit.
- TestGitAuthorAndAgentGitDir: the new keys parse, and gitDir is not inherited by agents that do not set it.

go build, go vet, gofmt and go test -race are all clean across the module.

## What the next agent needs to know

- /work/config.yaml was deliberately not changed: git.authorName, git.authorEmail and gitDir are optional. If the project wants in-container commits, the coder agent there (workMode: rw) needs gitDir: true, and the git: block needs authorName and authorEmail or commits will fail on identity. That is a decision for whoever owns the project config, since it names who commits appear to be.
- The acceptance criteria were verified insofar as a container without Docker access can verify them: the functional test reproduces the container's exact condition (HOME=/tmp, no .gitconfig, the two variables pointing at mounted-path equivalents) on the host. The Docker mount flag itself (read-only vs read-write) is asserted in the spec, not exercised against a live daemon.
- Behavior change worth knowing: a run whose docker.workDir is not inside a git repository now does not start for read-only agents either, not only writable ones. That follows from "every run gets the mount and the two variables" and from the plan's "there is no third case" - the app assumes the work directory is the repository root - but it is new for read-only runs.
- Nothing was committed: the tree this run works in is a git worktree whose .git points at a host path that is not in the container, so git does not work here either - the very state this change fixes for agent runs. The changes are the files on disk: src/agent.go, src/config.go, src/git.go, src/agent_test.go, src/config_test.go.
