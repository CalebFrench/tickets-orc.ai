---
id: ""
agent: coder
priority: 0
history:
  - {run: e63f83251a84, agent: coder, start: "2026-11-07T02:00:10.314439483Z", end: "2026-11-07T02:10:12.471151725Z",
    exit: 0}
---
# watch task file extensions

## Description

Eligibility is decided by elimination: `watcher.eligible` rejects `.log`, `.draft`,
`.frozen` and `.wip` and accepts everything else. So `notes.txt`, `README`,
`.orc.lock` and anything another program drops in `active/` are treated as tasks with
no agent named, get claimed, and bounce to `blocked/` with a warning. Rename as a lock
only works if we only rename files that are ours.

Invert it: a task is a file whose name, once the state suffixes are removed, ends with
one of a configured list of extensions. Default `.md`.

## Acceptance criteria

- With defaults, `active/notes.txt` and `active/.orc.lock` are never claimed, never
  mentioned in the log, and stay exactly where they are.
- `active/deploy-1ae4cd69.md` still runs; `.md.draft`, `.md.wip`, `.md.frozen` and
  `.log` still do not.
- `mailbox.taskExt: [.md, .task]` makes `active/build-1ae4cd69.task` eligible.
- `orc.ai task send` finds a ticket by either extension, so the CLI and the watcher
  agree about what a task file is.
- An editor's own files stay out: `#deploy.md#` and `deploy.md.swp` are ignored, because
  after the state suffixes they do not end in an accepted extension.

## Plan

One rule, in the `task` package, used by both the watcher and the CLI. It needs the
extension list, so `watcher` should stop deciding on its own: `task.IsTask(name, exts)`
is the natural shape, with `watcher.Backlog` and `watcher.Watch` taking the list (or a
small `task.Naming` holding it) and filtering through it.

Config goes beside the other mailbox settings:

```yaml
mailbox:
  taskExt: [.md]
```

`resolvePaths` should fill the default when the list is absent, and refuse an
explicitly-empty one: a mailbox that accepts nothing is never what anyone means, and it
fails silently.

Two places hardcode `.md` today and both have to move to the list:

- `task.Stem` strips `MarkdownSuffix` by name after stripping the state suffixes.
- `task.Resolve` globs `*.md` inside `blocked/`.

The order of a name is `<task id>` + extension + optional `.<run id>` + optional state
suffix, so the test is: strip state suffixes, require the remainder to end with an
accepted extension. `deploy.a1b2c3d4e5f6.md.wip` qualifies; `deploy.md.swp` does not.

Tests worth having, in `watcher` and `task`: the four state suffixes, the two foreign
files above, a second extension taking effect, and `Resolve` finding both extensions.

This is a good ticket to run through a live agent: the change is small, and the test of
it is watching a real container claim the real file and submit results against it.

---

# coder - e63f83251a84

What I did:

Eligibility is now by extension, in the task package, and the watcher no longer
decides on its own.

- task package (src/task/naming.go):
  - task.Plain(name, exts) - the claim rule: the name ends in an accepted
    extension and in no state suffix. This is the only shape the watcher claims.
  - task.IsTask(name, exts) - the ownership rule: ends in an accepted extension
    once the state suffixes are removed. The CLI and Resolve filter through this,
    so a .md.draft in blocked is still a ticket while a .md.draft in active is
    never started.
  - task.ExtOf(path, exts) - which accepted extension a name carries, "" for a
    file the mailbox does not own. Matching is case-insensitive on both sides,
    and a name that is nothing but the extension is not a task.
  - task.Stem and task.RunFromName now take the extension list; the hardcoded
    .md strip is gone from both.
  - task.Resolve(dir, ref, exts) skips entries that fail IsTask, on top of the
    existing frozen exclusion.
- Watcher (src/watcher/watcher.go): Skip is gone. Options gains Ext []string,
  and Backlog and Watch filter through task.Plain. An empty list reports nothing,
  so the caller must hand over the configured one.
- Config (src/config.go): mailbox.taskExt []string. resolvePaths fills [.md] when
  the list is absent, refuses an explicitly empty one (an error naming
  mailbox.taskExt, so it fails loudly at load), and normalizes entries to a
  lowercase dotted form, so [md, .TASK] means [.md, .task].
- The pipeline keeps a file's own extension: freeze, plainName, moveTask and the
  claim rename in serveMailbox all carry the extension the file arrived with
  (build-1ae4cd69.task freezes and runs as .task, never re-labelled .md).
  taskForRun globs one pattern per extension, so a run in either shape is found.
- CLI (src/cmd_task.go): task send resolves through the same list, so the CLI and
  the watcher agree about what a task file is; writeTaskDraft writes its draft
  with the list's first extension.

What I found / design decisions worth knowing:

- The ticket's one rule (strip state suffixes, then require an accepted
  extension) is ownership, not claimability. The old watcher Skip also dropped
  state-suffixed files, and the acceptance criteria require .md.wip and friends to
  still not run, so I split it: Plain (claimable, used by the watcher) versus
  IsTask (ours, used by Resolve, Stem, ExtOf). One rule for "what is a task",
  one extra predicate for "may anything start".
- The run id sits between the task id and the extension
  (<task id>.<run id>.<ext>.wip), exactly as the ticket's example shows; I kept
  that order and only moved the extension into the list.
- A file whose extension the config no longer accepts falls back to .md in the
  claim and freeze renames (taskFileExt), rather than being stranded under a name
  nothing would ever match. Unreachable through the normal path, since the
  watcher filters on the same list first.

Tests:

- task: TestIsTask (the four state suffixes, notes.txt, .orc.lock, README,
  #deploy.md#, deploy.md.swp, a bare .md, case-insensitivity, a second
  extension), TestPlain, TestExtOf, Stem and RunFromName with .task, and
  Resolve finding tickets by either extension while ignoring foreign files and
  frozen ones.
- watcher: new watcher_test.go - Backlog reports only plain task files (state
  suffixes and both foreign files stay exactly where they are, subdirectories
  included), a second extension taking effect, a missing root, and a live Watch
  run that reports the .md file and never mentions the .txt or .swp that arrive
  around it.
- config: default [.md], normalization, and an explicitly empty list refused.
- mailbox: freeze/moveTask keep a .task extension through frozen, running and
  parked; taskForRun finds a run in the second extension.

All tests pass, including go vet and -race across repeated runs. I also ran the
built binary end to end: with taskExt [.md, .task] a .task ticket is found by
name and sent (kept as .task), foreign and editor files in both directories are
refused by task send, drafts still refuse with their plain name suggested, and
with the default config a .task ticket is invisible. Note: builds in this
environment need go build -buildvcs=false (no usable git repo), and my own
running ticket file is the live proof of the claim path: it sits in active/ as
watch-task-file-extensions-1ae4cd69.e63f83251a84.md.wip, which this build's
Plain/IsTask both treat as exactly one thing - ours, and not startable.

For the next agent:

- Every function that used to take no list now takes []string (task.Stem,
  task.Resolve, task.RunFromName, freeze, plainName, moveTask); there is no
  legacy spelling left to drift back to.
- The project config /work/config.yaml does not set taskExt, so it runs the
  default [.md]; add taskExt there (or in the machine layer) to accept more.
- If a live-claim test is wanted, the next server start picks this up: drop a
  <id>.task into active/ with taskExt [.md, .task] and watch it claim, and drop
  a .txt in the same moment and watch it stay put.
