---
id: keep-the-project-list-in-the-server-config-09364895
agent: commit
priority: 3
depends-on:
  - split-the-config-between-server-and-project-1a92af83
decisions: 1
history:
  - {run: 700ee4e66cb2, agent: coder, start: "2026-12-19T04:12:51.103162101Z", end: "2026-12-19T05:17:29.797325592Z",
    exit: 0}
  - {run: 8f1f3cf1f4a0, agent: review, start: "2026-12-19T05:17:31.151310218Z", end: "2026-12-19T05:31:31.416305119Z",
    exit: 0}
  - {run: 4279ce87ed37, agent: coder, start: "2026-12-19T05:31:35.113256082Z", end: "2026-12-19T06:14:02.665194575Z",
    exit: 0}
  - {run: 535c51b633e9, agent: review, start: "2026-12-19T06:14:04.183907144Z", end: "2026-12-19T06:45:06.865095522Z",
    exit: 0}
  - {run: 224503894eae, agent: commit, start: "2026-12-19T06:45:26.63812717Z", end: "2026-12-19T06:55:16.052191761Z",
    exit: 0}
---
# keep the project list in the server config

## Description

A server that watches several projects needs to be told which ones, and that list is a server-level
setting like the port and the cap. It lives in the machine's config as `server.projects`, and three
`project` subcommands edit it. Nothing serves the list yet - this ticket is the list and the commands, so
that the ticket which serves them has something to read.

## Acceptance criteria

- `server.projects` is a list of absolute paths in `~/.config/orc.ai/config.yaml` (`$XDG_CONFIG_HOME`
  honoured). No list means an empty one, and the server says at startup that it is watching nothing.
- `orc.ai project add <path>` resolves the path to absolute, refuses one that is not a directory or that
  is already listed, creates the three mailbox directories if they are not there - the ones the project's
  own config names, or `./tickets/{blocked,active,complete}` when it names none - appends the path and
  prints it with what it created.
- `orc.ai project remove <path>` refuses a path that is not listed, drops it, and prints the one it
  dropped. **It touches nothing else**: the mailbox, its tickets, its worktrees, its branches and its logs
  stay exactly as they are. A path that is no longer watched is not a path that is being deleted.
- `orc.ai project list` prints one path per line, in the order the list holds them.
- `add` and `remove` refuse a path that resolves through `filepath.EvalSymlinks` to one already listed: two
  spellings of one directory would be watched twice, which is two worktree roots over one repository.
- The rewrite happens at the `yaml.Node` level, so the file keeps every other setting, every comment and
  its key order. A hand-written config is a thing somebody wrote; the command changes one key of it.
- Tests: `add` writes the path and creates the three directories, and is idempotent about ones that
  already exist; `add` refuses a missing directory, a non-directory and a duplicate; `remove` drops the
  path and leaves a populated mailbox on disk untouched; a symlink to an already-listed project is refused;
  the file's unrelated keys, comments and order survive an add; and `list` prints what the file holds.

## Plan

One small package: read the list out of the machine's config, append or drop one entry at the `yaml.Node`
level, write it back atomically (temp file plus rename, the way the ticket files are written). `add`
reads the project's config - through the loader from the previous ticket - only to find its mailbox
directories, and creates them.

## Notes

**What this ticket may assume and what it must not build.** It assumes the previous ticket made
`server.projects` a legal server-level key, so this one adds no config field and edits no loader. It must
not build project selection on the command line, `status -all`, or a server that watches the list: those
are the tickets after it.

The list is a setting rather than a file of its own so that there is one place that describes the server:
what it is (`server.port`, `agent.max`) and what it watches (`server.projects`), which is also what a
person copies when they set up a second machine.

Out of scope: watching the list (the next tickets), and validating a project beyond "it is a directory and
not already listed" - a project whose config is broken is a project the server marks invalid, not one the
command refuses to add.

---

# coder - 700ee4e66cb2

## What was built

The server-level project list, kept in the machine's config at `server.projects`, plus the three commands that edit it and a startup line that says what a server watches.

| File | What it is |
| --- | --- |
| `src/project.go` (new, 640 lines) | The list itself: read `server.projects` out of the machine's config as a `yaml.Node` document, rewrite that one key and publish the file, resolve a project's three mailbox directories, and the `addProject` / `removeProject` / `watchWord` the commands call. |
| `src/cmd_project.go` (new, 206 lines) | The `project` subcommand: `add`, `remove`, `list`, `help`, their usage text and exit codes. |
| `src/cmd_project_test.go` (new, 919 lines) | The tests: 20 test functions, 10 of them table cases. |
| `src/main.go` | `case "project": return runProject(rest)` in the dispatch, three lines in the top-level usage plus a pointer to `orc.ai project help`, and the startup `log.Printf("Watching %s", watchWord(cfg))` in `serve`. |
| `src/config.go`, `src/config_levels_test.go` | Comment-only: the paragraph on `Projects` and on `TestServerProjectsIsAnEmptyListUntilTheMachineWritesOne` said "nothing reads it yet", which this change makes untrue. No loader or config field was added or edited. |

## Behaviour

`orc.ai project add <path>` — makes the path absolute and cleaned, refuses it if it is not there or not a directory, refuses it if the list already holds it (under that spelling or another), assembles the new list, makes the project's missing mailbox directories, and writes the file last:

```
orc.ai project add: watching /tmp/e2e/proj-one
orc.ai project add: created /tmp/e2e/proj-one/tickets/blocked
orc.ai project add: created /tmp/e2e/proj-one/tickets/active
orc.ai project add: created /tmp/e2e/proj-one/tickets/complete
```

An add over a project whose mailbox is already there says `created nothing: its three mailbox directories were already there` rather than printing nothing.

`orc.ai project remove <path>` — drops the one entry, prints it, and opens nothing else:

```
orc.ai project remove: no longer watching /tmp/e2e/proj-one
orc.ai project remove: nothing else was touched: its mailbox, tickets, worktrees, branches and logs are where they were
```

Because the config is the only file it touches, a project whose directory has already been moved away can still be taken off the list.

`orc.ai project list` — one path per line in the file's own order and nothing else, so it reads in a shell loop; a machine that lists none answers `no projects are listed: orc.ai project add <path> watches one`. Exit codes: `0` did it, `1` refused (with the reason and the file named on stderr), `2` usage.

Startup, in `serve`:

```
Watching nothing: server.projects is empty, so this server watches no project. orc.ai project add <path> lists one
Watching 1 project: /tmp/e2e/proj two
```

## Decisions worth a reviewer's eye

- **The rewrite is node-level, and only one key moves.** The file is decoded to a `yaml.Node` document; `server.projects` is replaced in place, `projects:` and the `server:` block are appended at the end of the key order only when the file has none. Settings, comments (block, inline and foot) and key order survive. Two things give way, both documented in the usage text: blank lines between blocks, which a node does not hold, and a comment hanging off the entries of the list being replaced, which described entries that are no longer there. The comment *above* `projects:` is the key's and stays - verified against the parser, not assumed.
- **A file this command cannot read is not written.** A config that does not parse, a document that is not a mapping, a `server:` or `projects:` that is not a block/list, an aliased `projects:`, and a file holding two documents (the rewrite publishes one, so the other would go quietly) are refused, file left byte-identical. A comment-only file is kept by prefixing the original text, since the parser names no nodes in it.
- **Two spellings, one project.** `add` and `remove` compare paths by what they resolve to through symlinks (`filepath.EvalSymlinks`, falling back to the cleaned absolute path for a directory that is gone), so a symlink to a listed project is refused and the directory behind a listed symlink is refused. Two entries would be watched twice, which is two worktree roots cut over one repository.
- **The mailbox directories come from the project's own config.** `projectMailboxDirs` chdirs into the project so the loader resolves its relative paths against that tree rather than wherever the command was run from, reads it through `loadConfig` so the project's file wins over the machine's defaults, and restores the working directory after. A project whose config will not load is listed anyway with the default `./tickets/{blocked,active,complete}` and one line on stderr saying why - a broken config is the server's to report, not this command's to refuse.
- **Order of writes.** The in-memory list is assembled before anything is written, so a shape refusal does not leave a mailbox behind for a project that was never listed; the mailbox is made before the file that lists the project; the file is published with a temp file plus rename in its own directory, keeping the mode of the file it replaces.

## Tests

Each test points `$XDG_CONFIG_HOME` at a directory of its own, so the machine being edited is the test's and not the one the tests run on.

| Required case | Test |
| --- | --- |
| `add` writes the path and creates the three directories | `TestProjectAddListsThePathAndMakesTheThreeMailboxDirectories` (+ appends the second project in order), `TestProjectAddListsAnAbsolutePathHoweverThePathWasTyped` |
| `add` is idempotent about directories that already exist | `TestProjectAddMakesTheMailboxDirectoriesTheProjectNames` (one of three present, with a ticket in it, untouched), `TestProjectAddCreatesNothingWhereTheMailboxAlreadyIs` (whole project snapshotted before and after; the command says `created nothing`) |
| `add` refuses missing directory, non-directory, duplicate | `TestProjectAddRefusesWhatItCannotWatch` |
| `add` refuses a symlink to an already-listed project | `TestProjectAddRefusesAnotherSpellingOfAListedProject` - both directions: listed directory vs. symlink, and listed symlink vs. directory |
| `remove` drops the path and leaves a populated mailbox untouched | `TestProjectRemoveDropsThePathAndLeavesAPopulatedProjectAlone` - tickets in all three directories, a worktree, a log and a `.git`, compared before and after by a snapshot of every path, its type, its mode and a digest of its contents. Also `TestProjectRemoveFindsAListedProjectThroughItsSymlink`, `TestProjectRemoveRefusesAPathThatIsNotListed` |
| unrelated keys, comments and order survive an add | `TestProjectAddKeepsEveryOtherSettingCommentAndOrder` (hand-written config; every comment line re-found, the `port` and `coder-model` inline comments byte-for-byte, root key order, and `loadConfig` reading the same values back plus the new path), `TestProjectAddAddsTheServerBlockWhereTheFileHasNone`, `TestProjectAddKeepsTheCommentsOfAFileThatSetsNothing` |
| `list` prints what the file holds | `TestProjectListPrintsWhatTheFileHolds` (order it was added in, and the empty list said in one line), `TestProjectListPrintsAHandwrittenListAsItStands` |
| startup says it watches nothing when the list is empty | `TestTheServerSaysWhichProjectsItWatches` (the `watchWord` `serve` prints, for empty, one and two) |

Beyond the required list: `TestProjectAddRefusesAConfigItCannotRead` and `TestProjectAddRefusesAConfigShapeItCannotEdit` (7 cases: document is a list, `server:` scalar or list, `projects:` scalar / mapping / anchor reference, two documents - each asserts the file is byte-identical afterwards and no mailbox was made), `TestProjectAddFillsAProjectsKeyThatHoldsNothing`, `TestProjectAddRewritesWhatWasWrittenOnOneLine` (flow-style `server: {port: 8765}` and `projects: [a, b]` become block style with their settings and entries kept), `TestProjectAddListsAProjectWhoseConfigWillNotLoad`, and `TestProjectCommandsExitCodes` which drives all three verbs through the real dispatch.

Two of them were checked by mutation, so they are load-bearing and not decoration: disabling the symlink resolution in `projectIdentity` fails the two symlink tests; disabling the `MkdirAll` in `ensureProjectMailbox` fails ten.

## Verification, run from `src/`

- `go build ./...` - clean
- `go vet ./...` - clean
- `gofmt -l .` - prints nothing
- `go test ./...` - `ok github.com/CalebFrench 215s`, `ok .../docker`, `ok .../task`
- `go test -race ./...` - all three packages ok (run after the last code change)
- Manual end-to-end with a built binary against a scratch `$XDG_CONFIG_HOME`: `list` on a machine with none, two `add`s (one with a space in the path), a symlink refusal, a missing-path refusal, `list`, the config file by eye, `remove`, and the mailbox still on disk afterwards; plus `serve` to see the `Watching nothing:` and `Watching 1 project:` lines. Nothing was written under `/work` except the source files, and `/work` is left uncommitted: `M src/config.go`, `M src/config_levels_test.go`, `M src/main.go`, `?? src/cmd_project.go`, `?? src/cmd_project_test.go`, `?? src/project.go`.

## Out of scope, and left so

Nothing polls the list, nothing serves it, there is no project selection on the command line and no `status -all`; the startup line is a statement of what the process would watch, not a watcher. The three commands take no flags - the machine's config is found by `$XDG_CONFIG_HOME`, not by a `-config` pointing elsewhere - and no loader or config field for `server.projects` was added or changed; the previous ticket's field is read as it stands.

One known cost, said plainly rather than hidden: a node-level rewrite does not preserve blank lines between blocks of the config (settings, comments and key order are all preserved). `orc.ai project help` says so. Making it keep them would mean editing the file as text, which the ticket rules out.

---

# review - 8f1f3cf1f4a0

## Verdict

**Not quite as it stands.** One thing is in the way: `project add` destroys a machine config that is a symlink — it renames its temp file over the link, so the link becomes a regular file and the real file the user manages keeps the old content forever after. Everything else is small. The feature itself is complete and correct against every acceptance criterion, and the build, vet, gofmt and the whole suite pass.

Fix in this order: (1) the symlinked-config write, (2) `-h` printing the usage twice and its borrowed comment saying the opposite, (3) the two undisclosed text losses in the "keeps everything" promise, (4) the read path that mutates the tree, (5) the overstated mutation-testing claim, (6) the nits.

## What I ran

From `src/`, against `/work` (read-only mount, confirmed by a failed `touch .wtest`):

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — prints nothing
- `go test ./...` — `ok github.com/CalebFrench 215.7s`, `ok .../docker`, `ok .../task`
- `go test -race -run 'TestProject|TestTheServer' ./` — ok (in a scratch copy)
- Behaviour probes in a scratch copy `/tmp/probe` (22 probe cases), plus two mutations of `project.go` there to test the submission's mutation claims.

Nothing was written to `/work`; `git status --porcelain` at the end is byte-identical to the start (`M src/config.go`, `M src/config_levels_test.go`, `M src/main.go`, `?? src/cmd_project.go`, `?? src/cmd_project_test.go`, `?? src/project.go`), and no stray files appeared.

## Acceptance criteria, one at a time

| Criterion | Verdict | Evidence |
| --- | --- | --- |
| `server.projects` is a list of absolute paths in `$XDG_CONFIG_HOME`/`~/.config/orc.ai/config.yaml`; no list means empty; startup says it watches nothing | Met | `openMachineConfig` uses the loader's own `globalConfigPath()`; `log.Printf("Watching %s", watchWord(cfg))` in `serve` (main.go:212). Probed: absent file, empty file, comment-only file and bare `projects:` all list nothing |
| `add` resolves to absolute, refuses non-directory and duplicate, creates the three mailbox dirs the project's config names or `./tickets/{blocked,active,complete}`, appends, prints path + what it made | Met | `addProject`; `projectMailboxDirs` chdirs into the project so relative mailbox paths resolve there. Probed: `p/sub/..` is cleaned; an absolute `mailbox.blocked` elsewhere is honoured; cwd is restored after the chdir |
| `remove` refuses an unlisted path, drops it, prints it, touches nothing else | Met | `removeProject` opens only the config. `TestProjectRemoveDropsThePathAndLeavesAPopulatedProjectAlone` snapshots every path/mode/content-digest before and after — a genuinely strong test. Probed: removing a project whose directory is gone works |
| `list` prints one path per line in the file's order | Met | `TestProjectListPrintsWhatTheFileHolds`, `TestProjectListPrintsAHandwrittenListAsItStands`. See nit on the empty-list line |
| `add` and `remove` refuse a path resolving through `EvalSymlinks` to one already listed | Met, sensibly read | Literal reading contradicts criterion 3 for `remove`, so the code compares *identity* in both: `add` refuses a second spelling, `remove` finds the entry through any spelling. Probed both directions and with a symlinked *parent* directory (`alias/proj` refused against a listed `boxes/proj`) |
| Node-level rewrite keeps every other setting, every comment and key order | Met with three losses, two undisclosed | Verified against real files. Disclosed: blank lines between blocks; a comment hanging off the replaced list. **Undisclosed: a `---` document-start line is dropped, and a symlinked config file is replaced by a regular file** (finding 1 and 3) |
| The seven required test cases | All present | Mapped in `src/cmd_project_test.go`; 21 test functions |

Scope was respected: `config.go` and `config_levels_test.go` changes are comment-only (no field, no loader edit), `main.go` is the dispatch + usage + the one startup line that criterion 1 asks for. Nothing watches the list, no `-all`, no command-line project selection. No files outside those five were touched, and no `git`-dependent test was added.

## Findings

### 1. A machine config that is a symlink is destroyed by `add` (real defect)

`src/project.go:341` `writeFileAtomically` → `os.Rename(name, path)`. `path` comes from `globalConfigPath()` unresolved. Rename replaces the *symlink itself*, not its target.

Measured: with `~/.config/orc.ai/config.yaml -> /somewhere/real-config.yaml`, after `add` the link is a regular file (`Lstat` says not a symlink) holding the new list, and `real-config.yaml` still holds the old content. Every later `add` edits the new regular file, so edits the user makes in their dotfiles repo are silently ignored, and `orc.ai project list` disagrees with the file they have open. Symlinked XDG config is a normal dotfiles arrangement, and criterion 6 is precisely "the command changes one key of a file somebody wrote".

Right shape: when the path exists, resolve it (`filepath.EvalSymlinks`, or walk the last component with `os.Readlink`) and use the resolved path as the rename target and for the temp file's directory, so the link survives and keeps pointing at the updated file. Alternatively refuse with a message that names the link, but resolving is kinder. Also worth a test, since there is none.

### 2. `-h` prints the whole usage twice, and quotes a comment that says not to

`src/cmd_project.go:101-107` (and 141, 168):

```go
if err := fs.Parse(args); err != nil {
    if errors.Is(err, flag.ErrHelp) {
        fmt.Print(projectUsage)
        return 0
    }
    return 2
}
```

`fs.Usage` already prints `projectUsage` to stderr, so the flag package has said it before this prints it again to stdout. Measured for all three verbs: exit 0, 2521 bytes on stdout **and** the identical 2521 bytes on stderr.

The repo's only other `ContinueOnError` flag set, `runApprove` in `cmd_task.go:355-368`, does the opposite and its comment states the rule verbatim: "The flag package has already said which flag it refused and printed the usage by the time it returns, so nothing here prints it again — and `-h` is a request for that usage, answered, which is success." The new `projectFlagSet` comment copies the first two clauses of that comment ("ContinueOnError, not ExitOnError: the exit belongs to main, and a flag set that exits takes the test process with it.") while the code beneath it does the thing the comment rules out.

Right shape: `return 0` without printing on `ErrHelp` (matching `runApprove`), or keep the stdout print and point `fs.Usage` at stdout so it happens once. Either way the comment must match. Related: the same eight-line parse block is copied into all three verbs — one helper that parses and returns `(path string, code int)` removes the duplication and the chance for the three to drift.

### 3. Two more losses in the "keeps everything" promise, neither disclosed

- A config beginning with an explicit `---` loses that line. `yamlDocuments`/`yaml.Node` encoding does not re-emit a single document's start marker. Probed: `---\nserver:\n  port: 1\n` comes back without the `---`. A two-document file is refused for exactly this kind of reason ("a file being quietly shortened is not something a command that came for one key gets to do"), so the same care applies here. Fix: re-emit `---\n` when the original text starts with one, or refuse it the way two documents are refused, or at minimum list it in `projectUsage` next to the blank-line note.
- A comment written *indented under* the projects list dies: `    # keep an eye on this one` after the entries is gone. The help says "a comment hanging off the projects list itself, which described the entries being replaced", which is close enough to cover it, but the more common shape to lose is a note the writer hung under the list rather than on an entry. Worth widening the wording.

Confirmed preserved, so the promise is otherwise solid: block comments, inline `port: 9100 # …` comments byte-for-byte, the comment above an existing `projects:` key, a column-0 comment after the list belonging to the next key, anchors elsewhere in the file (`&names` untouched), key order including `server:` appended at the end only when the file has none, and the file's own permission bits (a 0600 file stays 0600).

### 4. A read mutates the tree it read

`projectsNode(false)` → `serverNode(false)`. That non-create path still rewrites nodes: a null `server:` is replaced with an empty mapping, and a flow mapping gets `Style = 0`. `machineConfig.projects()` is documented as a read ("Without create it answers nil for a file that names no list") and is what `listedProjects()` uses.

Measured: opening a config that holds `server:` with nothing under it, calling `projects()` and encoding gives `server: {}` instead of `server:`. Harmless today because no read path calls `save()`, but the next ticket reads this same list and the next thing it does may well be write, and then a read has changed the document. Fix: make the `create=false` path return the node without touching it (no `*value = …`, no `Style = 0`), or rename/document it as "prepare for edit". Note `documentRoot`'s alias branch is the mirror-image problem — it accepts an aliased document root after checking it resolves to a mapping, then `root()` hands back the alias node itself; unreachable today (an alias document needs a second document, which is refused), but inconsistent with refusing `projects: *paths` for exactly that reason.

### 5. The submission's mutation claim is overstated

The submission says "disabling the `MkdirAll` in `ensureProjectMailbox` fails ten." Measured in a scratch copy: **three** tests fail when the `MkdirAll` call is neutralised (`TestProjectAddListsThePathAndMakesTheThreeMailboxDirectories`, `TestProjectAddMakesTheMailboxDirectoriesTheProjectNames`, `TestProjectAddListsAProjectWhoseConfigWillNotLoad`), **four** if the `Created` bookkeeping goes with it (plus `TestProjectCommandsExitCodes`). Four is the ceiling — nothing outside `addProject` reaches that function. The symlink half of the claim is accurate: disabling `EvalSymlinks` in `projectIdentity` fails exactly the two named tests. Also minor: the submission names `TestProjectAddRefusesAConfigItCannotRead` where the function is `TestProjectAddRefusesAMachineConfigItCannotRead`, and says 20 test functions where there are 21.

Not a code defect, but the next agent should not trust the number or repeat it.

### 6. Coverage gaps worth filling while the file is open

- No test that a comment above an **existing** `projects:` key survives, which is the one the file's own header comment claims was "verified against the parser, not assumed". It is true (probed) — it is just only verified by a probe, not by the suite.
- No test for the `-h` path or for `add` with zero/two arguments and `list` with an argument (all return 2 today; only the no-args-to-`project` and unknown-verb 2s are tested).
- No test that the published file keeps the mode of the file it replaced, and none that a failed write leaves no `.config.yaml.tmp-*` behind (both behave correctly — probed — and both are cheap to pin).
- No test for the symlinked-config case, because finding 1 was not considered.

### 7. Nits, in rough order of value

- **A refusal mid-mailbox leaves half a mailbox.** Probed: with `./tickets/complete` occupied by a regular file, `add` refuses and correctly does not list the project, but `tickets/blocked` and `tickets/active` were created. The "a shape refusal does not leave a mailbox behind" claim holds for config shapes only. Consider checking all three targets before making any.
- **A failed write names the temp file, not the config.** `add` into a read-only directory reports `open /…/orc.ai/.config.yaml.tmp-2694315510: permission denied` — a name that no longer exists, and not "the file" the usage text promises to name. Wrap the `save()` error with `m.path`.
- **Duplicate `server:` keys.** `openMachineConfig` accepts a file with two top-level `server:` blocks, edits the first, and reports success; `loadConfig` refuses the result ("mapping key "server" already defined"). The input was already unloadable, so this is not new damage, but the command could notice the duplicate it is editing around.
- **`remove` with two hand-written spellings of one project drops only one** (the filter compares the matched entry's string). Unreachable through the commands; worth a comment if not a fix.
- **`list`'s empty-list line contradicts its own comment.** "one path per line … so the output is something a shell can read a line at a time" is followed, for an empty list, by `no projects are listed: orc.ai project add <path> watches one` on **stdout** — `for p in $(orc.ai project list)` iterates over seven words that are not paths. Printing it and exiting 0 matches `status`'s empty-mailbox convention, so the behaviour is defensible; the comment's claim is not. Consider stderr, or drop that justification sentence.
- **`mappingGet` / `mappingAdd` are very generic names for package-level functions in `package main`**; `yamlMappingGet`/`yamlMappingAdd` says what they belong to and leaves room. `task/task.go` already does node-level YAML work, so the idiom is native to the repo — only the naming is at risk.
- **`project.go` has no `project_test.go`.** The repo pairs `config.go`/`config_test.go`, `mailbox.go`/`mailbox_test.go`, `cmd_x.go`/`cmd_x_test.go`; here 641 lines of library logic are tested only from `cmd_project_test.go`. Splitting the file-level tests out would follow the house pattern.
- **`watchWord` returns a clause, not a word.** Small naming mismatch with what `serve` prints.
- The atomic temp-plus-rewrite write is *better* than what the repo does elsewhere (`mailbox.go:914`, `mcpconfig.go:66`, `modelsconfig.go:151` are plain `os.WriteFile`), so the comment "the way a ticket file is published" points at a convention that production code does not actually follow — only `rewriteTask` in `mailbox_test.go:555` does. Fine behaviour, inaccurate reference.
- `projectMailboxDirs`' chdir is the only production `os.Chdir` in the module and its restore is `_ = os.Chdir(wd)`. It is the pragmatic way to make the loader resolve relative mailbox paths against the project, and it works (probed), but it is process-global state inside a helper and a new pattern here — worth a note for whoever wires the watcher next, since that code will need the same "resolve against the project, not the caller" rule, including for a machine-level `mailbox.*` default.

---

# coder - 4279ce87ed37

## What is here

The project list lives in the machine's config (`$XDG_CONFIG_HOME/orc.ai/config.yaml`, or `~/.config/orc.ai/config.yaml`) at `server.projects`, edited by `orc.ai project add|remove|list`. Tree left uncommitted.

| file | state | what it holds |
|---|---|---|
| `src/project.go` | new, 765 lines | the list: open, read, rewrite one key of the yaml tree, mailbox, `watchedProjects` for the startup line |
| `src/cmd_project.go` | new, 222 lines | the three verbs, their shared argument parsing, the usage |
| `src/project_test.go` | new, 1335 lines | 32 tests on the list and the file |
| `src/cmd_project_test.go` | new, 320 lines | 6 tests on dispatch, exit codes, output |
| `src/util.go` | modified | `writeFileAtomically` moved here from `project.go`: it belongs to no domain, and `project.go` is project code |
| `src/main.go` | modified | the `project` dispatch, three usage lines, and `log.Printf("Watching %s", watchedProjects(cfg))` in `serve` |
| `src/config.go`, `src/config_levels_test.go` | modified | comments only: the field that used to say "nothing reads it yet" now names the commands that do |

`go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` (213s) and `go test -race ./...` (231s) all pass from `src/`.

## What the review asked for, and where each one stands

Each of these was reproduced against the old code first, then fixed, then pinned with a test.

1. **A symlinked config was destroyed.** The publish renames a temp file onto the target, and a rename replaces the *name* it is given, so a `config.yaml` that was a link into a dotfiles repository became a plain file and the repository's copy went stale forever with `list` disagreeing with the file the person edits. `machineConfig` now holds `path` (the name a refusal quotes) and `target` (the `EvalSymlinks` result it writes), and keeps `path` as target when the name resolves to nothing, so a link pointing nowhere is replaced by the real file. `TestProjectAddWritesThroughASymlinkedMachineConfig`, `TestProjectAddReplacesAMachineConfigLinkThatPointsNowhere`.
2. **`-h` printed the usage twice**, once on stderr from the flag package and once on stdout from the verb. `parseProjectArgs` answers `(nil, 0, false)` on `flag.ErrHelp` and prints nothing itself. `TestProjectHelpFlagIsTheUsageOnce` asserts stdout is empty *and* that stderr holds exactly one `Usage:`.
3. **The opening document marker was lost**: a file starting with the three-dash line came back without it. `openMachineConfig` records `docStart` and `encode` puts the line back. `TestProjectAddKeepsTheOpeningDocumentMarker`, `TestProjectAddKeepsAFileThatOpensWithAMarkerAndHoldsOnlyComments` (the marker with only comments under it, which is a file to write into rather than one to refuse).
4. **Reading mutated the tree.** `serverNode`/`projectsNode` take a `create` flag: a read returns "no list" for a `server:` holding nothing instead of reshaping it to `server: {}`, and leaves a flow-style `server: {port: 8765}` in flow style. `TestProjectReadingTheListLeavesTheDocumentAsTheFileHadIt` reads five shapes and encodes each, wanting the original bytes back. Note for anyone who touches this later: **`encode()` itself mutates the tree** - after an encode the empty scalar's tag is no longer `!!null`, so a second read of the same tree refuses it. That is invisible in production, where encode happens once immediately before the write, but a test that encodes before reading gets a false refusal. That ordering cost me a confused hour.
5. **Duplicate `server:` / `projects:` keys were accepted by the command and refused by the loader afterwards.** Both are now refused on the read path and the write path, with the count and the file named, because printing or editing the first of two claims one of them was the setting. `list` refuses the file too rather than printing half of it.
6. **A refused add could leave half a mailbox.** All three targets are now checked - and every ancestor of them, including links pointing at nothing - before any directory is made. `TestProjectAddRefusesAMailboxPathThatIsInTheDocument`, both for one of the three being a plain file and for `tickets` itself being one.
7. **Naming and duplication.** `mappingGet`/`mappingAdd` became `yamlMappingLookup`/`yamlMappingAdd`; `watchWord` became `watchedProjects`; the three verbs share `parseProjectArgs`, which owns the flag set, the count check, the blank path and the `-h` answer.
8. **Wording of the losses** is now honest in the usage text and in `project.go`'s header: everything survives except the blank lines between blocks and a comment hanging off the replaced projects list (on its entries or indented under them).

## Verification beyond the suite

A hand-run binary confirmed, in one transcript: the symlinked config staying a link with the real file gaining the entry and keeping its `0600`; the `---` line surviving; `add ./proj-two/` from another directory landing as a clean absolute path; a link to a listed project refused with the spelling the file holds; `list` printing bare paths in file order and one non-path line for an empty machine; a refused add leaving `proj-half` with only its own pre-existing file and no `blocked`/`active`; `remove` over a project with a task in it leaving a byte-identical tree; and exit codes 0/1/2 for add, twice, remove-gone, list-extra, bad-verb, bad-flag, no-path, `-h`. The startup line was checked both ways: `Watching 3 projects: ...` and `Watching nothing: server.projects is empty, so this server watches no project. orc.ai project add <path> lists one`.

Nine mutations, each restored and the tree diffed back afterwards, were all caught by the tests written for them: writing the link's name instead of its target (two variants), dropping the marker, making mailbox directories without checking the three first, ignoring a `server` written twice, ignoring a `projects` written twice, publishing the temp file's `0644` instead of the file's own bits, taking extra arguments, and answering `-h` with exit 2.

One correction to a number from an earlier report on this ticket: disabling the `MkdirAll` in `ensureProjectMailbox` fails **three** tests (`TestProjectAddListsThePathAndMakesTheThreeMailboxDirectories`, `TestProjectAddMakesTheMailboxDirectoriesTheProjectNames`, `TestProjectAddListsAProjectWhoseConfigWillNotLoad`), not ten. Measured just now, mutant restored after.

## Limits, said out loud

- A comment written *under* the `projects:` entries does not survive their being rewritten, and neither do blank lines between blocks. Pinned as a known limit by `TestProjectAddLosesOnlyTheCommentHangingOffTheProjectsList`, which also checks that nothing else in the same file goes with it.
- `add` makes the mailbox before the config write, so a write that fails on permissions or a full disk leaves three empty directories under a project that is not listed. Nothing reads an unlisted project and the next add claims none of it, so this is the cheaper order; the reason is in the comment at the call.
- The publish here is atomic with mode preservation while `mcpconfig.go` and `modelsconfig.go` still write plainly. Kept deliberately - this file is read whole by a server that starts at a moment of its own, and a truncate-then-fail takes the old contents with it - and the reasoning is in the helper's doc comment. Worth a second opinion if atomic writes are wanted in those two as well, which is a different ticket.
- `projectMailboxDirs` still chdirs into the project while its config is read, and puts it back before returning. The rule the watcher implementer inherits is spelled out on that function: a project's paths, including a mailbox default the machine's file names, resolve against *that* project, so reading several projects in one process means resolving per project rather than chdiring between them.

## For the next ticket

Nothing here watches the list: no polling, no server endpoint, no project selection on a command line, no `-all`, and no new loader field. `project.go`'s header says so at the top so it does not read as an omission. `listedProjects()` is the read to build on, and `TestTheServerSaysWhichProjectsItWatches` is the only place the loader's list is asserted.

---

# review - 535c51b633e9

# Review: keep the project list in the server config (second coder run)

**Verdict: good enough to hand to the commit agent.** All seven acceptance criteria are met, the four gate commands pass, and the end-to-end behaviour is what the ticket asked for. Nothing I found is a wrong outcome; everything I found is either a test that does not test what its name promises, a wording problem, or one trap that will bite whoever writes the next ticket. I would take the work as it stands and put the items in *Worth a follow-up commit* into that next change.

I did not implement anything and I did not touch the ticket. `/work` is read-only and I confirmed at the end that the tree is byte-for-byte what I was handed (file hashes and `git status` both identical). Every command ran in a copy at `/tmp/review/work`; probe tests and mutation builds lived only there.

## Checks I ran

Run from `src/` in the copy:

- `go build ./...` pass
- `go vet ./...` and `go vet -all ./...` pass, no output
- `gofmt -l .` silent
- `go test ./...` pass (`github.com/CalebFrench` 210.5s, `docker` 0.005s, `task` 0.011s)
- `go test -race -count=2 -run 'TestProject|TestTheServer' ./` pass - so the `os.Chdir` in `projectMailboxDirs` does not leak between repeated runs, and nothing in the new code races
- built the binary and drove it for real: `project list` with no config, `add` absolute, `add ./two` relative from inside the parent, `list`, `add` of a symlink whose target is listed (exit 1, names the listed spelling), `remove`, `remove` of something not listed (exit 1), `project help` (exit 0), `project add -h` (exit 0, 2744 bytes on stderr, nothing on stdout), and `serve` both with one project listed and with the list empty. The startup line reads `Watching 1 project: /tmp/probe-proj/two` and `Watching nothing: server.projects is empty, so this server watches no project. orc.ai project add <path> lists one`.

No staticcheck, golangci-lint, gofumpt or revive is installed in this container, so `vet` and `gofmt` are the whole of the static checking available here.

## The acceptance criteria, one by one

1. **`orc.ai project add <path>`, `remove <path>`, `list`; `serve` says at startup.** Met. The dispatch is in `main.go` beside `approve`, each verb is a function returning an exit code, and the startup line is a real `s.log.Printf` in `serve`. `orc.ai help` and the root usage list all three.
2. **`add` resolves, makes the three mailbox directories, appends, prints what it made.** Met. Made one at a time, prints `created <dir>` per directory, prints `created nothing: its three mailbox directories were already there` on a second add, and makes nothing where the mailbox already exists.
3. **`remove` drops the path and touches nothing else.** Met. `TestProjectRemoveDropsThePathAndLeavesAPopulatedProjectAlone` snapshots the whole project tree before and after and compares; a populated project (tickets in all three buckets, worktrees, logs) comes out identical bar the one line.
4. **`list` prints one absolute path per line, in file order.** Met, including a hand-written list with a relative entry and a trailing slash printed as it stands. An empty list prints one sentence to stderr and exits 0, which is disclosed and matches how the rest of the CLI says "nothing here".
5. **Refuse a path that resolves through `EvalSymlinks` to one already listed.** Met for both directions. `add` of a symlink to a listed project refuses naming the listed spelling; `add` of the canonical path when a symlink is listed also refuses.
6. **Node-level rewrite keeps every other setting, comment, key order, an opening `---`, and a symlinked config.** Met, and this is where the work went. A config naming `mailbox.blocked` and `docker.image` keeps both, keeps its three comments, keeps key order, gains only the one key; the `server:` block is added at the end of a file that has none; `server:` present with no `projects` gains the key; a flow file is rewritten into a block list; a symlinked config stays a symlink and its target is what is written; the file's own permission bits are preserved.
7. **Tests for the seven cases.** All seven are there. Plus the ones the last review asked for and this run added: symlinked config, `server:` written twice, `projects:` written twice, `-h`, add with zero and two arguments, `list` with an argument, permission bits, comment above an existing `projects:` key, reads that leave the document untouched.

Also worth naming as judgement calls that I agree with, both disclosed: `remove` *finds* a listed project reached through a symlink rather than refusing it (refusing would contradict criterion 3), and `-h` exits 0 with the usage printed once on stderr, the way `runApprove` does.

## Do the tests carry their weight

I re-ran the submission's mutation claims with my own mutants. All nine hold:

| mutation | killed by |
| --- | --- |
| publish the temp over the link's own name | `TestProjectAddWritesThroughASymlinkedMachineConfig` |
| resolve the target only at open | same test |
| drop the `---` re-prefix | `TestProjectAddKeepsTheOpeningDocumentMarker` |
| skip the mailbox precheck | `TestProjectAddRefusesAMailboxPathThatIsInTheDocument/one_of_the_three_is_a_plain_file` |
| ignore a duplicated `server:` | `TestProjectAddRefusesAFileThatWritesOneKeyTwice/two_server_blocks` |
| ignore a duplicated `projects:` | same test, other subtest |
| publish 0644 instead of the file's bits | the permission-bit and symlink tests |
| let extra arguments through | `TestProjectArgumentCountsAreUsageErrors` |
| `-h` returning 2 | `TestProjectHelpFlagIsTheUsageOnce` |

The corrected claim reproduces exactly: removing `MkdirAll` while keeping `Created` fails three tests, not one.

Four mutants survived. None changes a user-visible outcome, which is why they are follow-ups rather than blockers, but each is a place where a test says more than it checks. Details in the next section: the dangling-link branch, the temp-file cleanup, the per-entry check in `projects()`, and the not-a-directory refusal in `add`.

**One report number is wrong, again.** The submission says "the suite is 146 tests; the project work is 36 of them (26 in `project_test.go`, 10 in `cmd_project_test.go`)". The root package runs 620 tests including subtests, 687 across all three packages, and the project work is 39 top-level test functions - 32 in `project_test.go`, 7 in `cmd_project_test.go` - 62 including subtests. Harmless to the code, but the commit message and any later reviewer rely on these numbers, so it should be quoted right.

## Worth a follow-up commit

1. **`machineConfig` is single-use, and only the coder's notes say so** (`project.go:431`, consequences at `project.go:341` and `project.go:246`). `encode()` marshals `&m.doc` and the v4 encoder rewrites tags in the tree it is given: a `server:` that parsed as `!!null` comes back with an empty tag, and `serverNode` reads an untagged scalar as a value, so a *second* read off a config that was already saved fails with `server.projects is not a block of settings - the server block is one value, not a block of key: value settings`. The current code never does that - `setProjects` always re-reads from disk - so it is latent. It matters because `project.go:227` tells the next ticket to read the list "from a place that also writes it", and that is exactly the shape that trips it. Right shape: have `encode()` marshal a copy of the document, or treat a scalar with an empty `Value` as absent whether or not the tag survived, and put one line on `encode()` either way saying it reshapes the tree.

2. **`add` on a plain file is refused by luck, not by the check** (`project.go:494`, test at `project_test.go:247`). Replace `case !info.IsDir():` with `case false:` and the whole suite still passes. The test asserts `strings.Contains(err, "not a directory")`, and with the guard gone the refusal comes from a raw `stat .../not-a-directory/tickets/blocked: not a directory` three layers later, which contains the same three words. Right shape: assert the message names the project path or the sentence the guard writes, so the guard is the thing being tested.

3. **`leaves nothing loose` never makes a temp file to leave** (`util.go:42`, tests at `project_test.go:1053` and `:1096`). Delete `defer os.Remove(name)` and nothing fails, because both failure tests break before `CreateTemp` succeeds - one makes the config directory unsearchable, the other puts the config under a plain file, so `MkdirAll` fails. The cleanup is only reachable when the write got as far as the temp and the publish failed. Right shape: build a `machineConfig` by hand the way `TestProjectSaveNamesTheConfigItCouldNotWrite` already does, point it at a `config.yaml` that is an existing non-empty directory inside a writable `orc.ai`, so `CreateTemp` succeeds and `os.Rename` fails, then assert no `.config.yaml.tmp-` name survives.

4. **The dangling-link branch is half a branch, and untested** (`project.go:733-738`). If the leaf itself is a dangling link - `tickets/blocked -> nowhere` - the message is exactly as written: `... is a link to nowhere`. If the dangling link is a *directory* level (`tickets -> nowhere`), `Stat` on the leaf says "not there", the walk decides the path is usable and returns, and the refusal comes later from `MkdirAll` as `mkdir <project>/tickets: file exists`, which is a poor message for a link. Both still refuse and create nothing, so this is wording. Delete the branch entirely and the suite still passes. Right shape: one test with a dangling `tickets/blocked` asserting the sentence, and either check each ancestor with `Lstat` too or drop the promise that anything above is examined for this case.

5. **`projects()` refuses a list entry that is not a path, and nothing exercises it** (`project.go:252`). Removing the check changes nothing in the suite. It matters for `list` on a hand-written config: `- {a: 1}` and `- ~` are the realistic shapes. Right shape: two more cases in `TestProjectListPrintsAHandwrittenListAsItStands`.

6. **The "keeps everything" sentence still has losses it does not name** (`cmd_project.go:49-52`, `project.go:16-21`, `opensWithDocumentMarker` at `project.go:158`). I confirmed three that are not in the disclosure:
   - a file that opens with a comment and then `---` keeps the comment and loses the marker; only a file whose very first line is `---` keeps it
   - a trailing `...` document-end marker is dropped
   - a path longer than about eighty columns containing spaces is emitted folded over two lines: `- /tmp/.../\n      has spaces`, which round-trips correctly but breaks the one-path-per-line look of the file
   
   Each is the same class the run fixed for the simple `---` case, so either finish it - skip leading comments when looking for the marker, and carry a trailing `...` - or widen the sentence. Worth noting in fairness: the blank-line and comment-hanging-off-the-list losses are disclosed and tested for, and I checked a long path *without* spaces emits on one line, which is the normal case.

7. **A comment that overstates** (`project.go:357-360`): "A block written on one line, `server: {port: 8765}`, would take the list onto that line with it; the flow style goes". True when the root is a block. When the root itself is flow, the file stays flow and gets longer: `{server: {port: 8765, projects: [/x]}}`. Nothing breaks - it reloads - but the comment does not describe that file.

8. **`add` blames the project for a machine-level config error** (`cmd_project.go:158`). `projectMailboxDirs` loads both layers, so if the *machine's* config is the unloadable one, add prints `orc.ai project add: <project path>: <machine config error>: using the default mailbox directories` - naming the project as the thing at fault - and makes `./tickets/*` where the project's own config named something else. Corner of a corner, both files already broken, but a sentence separating the two layers would read better.

## Style

This reads like the rest of the module, and in several places it reads better than parts of it. `runProject` returning an exit code follows `runApprove`; the usage string is a package-level const with the same shape as `approveUsage`; `projectFlagSet` documents why it does not offer `-config` and why `flag.ExitOnError` is right there; `listProjectsTo(w, errW io.Writer)` matches `cmd_status.go` and `cmd_task.go` passing writers rather than touching the streams, while the verbs themselves write to `os.Stdout`, which is what the existing `runCommand` capture is built for. `runProject` answering `project -h` with `unknown command` and exit 2 looks inconsistent until you read `runTask`, which does exactly the same; it matches. The error sentences are all lowercase, name the subject, and say what to do instead - `orc.ai project add <path> watches one` - which is the house voice. The `filepath.WalkDir` snapshot helper repeats one in `cmd_watch_test.go:653` and says so at `project_test.go:809` rather than quietly duplicating it. The rename-based publish is the mailbox's own move-a-task convention (`mailbox.go:991`, `:1023`), and the comment now points at that rather than at a general claim about the repo, which was the complaint last time.

The `os.Chdir` in production code (`project.go:672`) remains the only one in the module. It is documented, the deferred restore is placed after the chdir so a failed chdir cannot move the process, the error restoring is discarded with the reason stated, and it is load-bearing - disabling it fails eight tests. Fine.

Nits, none of which I would hold the change for: `documentContent` (`project.go:187`) and `(*machineConfig).documentMap` (`project.go:220`) are the same four lines twice, and the method could call the function; `held` (`project.go:385`) is an odd name for a count of duplicate keys; `watchedProjects` (`project.go:756`) is still a clause rather than a sentence, which its comment now owns up to.

## Scope

Nothing the ticket did not ask for. `main.go` gained the dispatch, three usage lines and the startup line, which criterion 1 requires. `util.go` gained `writeFileAtomically`, which is part of this change and is a fair home given that file's header. The `config.go` and `config_levels_test.go` edits are comment corrections to sentences this change made untrue. No drive-by reformatting, no new dependency, nothing in `docker/` or `task/`.

---

# commit - 224503894eae

## Done: one commit, on top of main's tip, checks green both sides of the rebase

The branch already sat on main's tip, so the rebase had nothing to move. The work is committed and the tree is clean.

### What was in the tree

`git status --porcelain` showed exactly the eight files this task touched, and nothing else — no build output, no scratch file, no editor leftovers (`git status --porcelain --ignored` was the same eight, so nothing was hiding under an ignore rule either):

```
 M src/config.go
 M src/config_levels_test.go
 M src/main.go
 M src/util.go
?? src/cmd_project.go
?? src/cmd_project_test.go
?? src/project.go
?? src/project_test.go
```

All eight staged and committed in one commit; nothing was left out and nothing unrelated was pulled in.

### The commit

`1ca3556` — *"Keep the projects a server watches in its own config, and add the commands that edit the list"*. Body describes the node-level rewrite, the symlink-safe publish, the mailbox-directory pre-check, and a per-file walkthrough in the repo's house style.

```
 src/cmd_project.go        |  222 ++++++++
 src/cmd_project_test.go   |  320 +++++++++++
 src/config.go             |    7 +-
 src/config_levels_test.go |    6 +-
 src/main.go               |   15 +-
 src/project.go            |  765 ++++++++++++++++++++++++++
 src/project_test.go       | 1335 +++++++++++++++++++++++++++++++++++++++++++++
 src/util.go               |   51 +-
 8 files changed, 2713 insertions(+), 8 deletions(-)
```

### Checks, before and after

Run from `src/`, the four the project's `AGENTS.md` names.

| check | commit as it stood (before rebase) | rebased tree (after) |
| --- | --- | --- |
| `go build ./...` | clean | clean |
| `go vet ./...` | clean | clean |
| `gofmt -l .` | prints nothing | prints nothing |
| `go test ./...` | ok `github.com/CalebFrench` 214.262s, ok `docker` 0.004s, ok `task` 0.009s | ok 211.808s / 0.006s / 0.014s (`-count=1`, a fresh run, not a cache hit) |

**Passed before, passed after.** Nothing to diagnose.

### The rebase

`git rebase main` answered `Current branch keep-the-project-list-in-the-server-config-09364895 is up to date.` — `d0e7735` (main's tip) was already the commit's parent, so there was no commit to replay and **no conflicts, in either direction**. Because the commit hash is identical before and after (`1ca3556…`), the "after" run is a check of the same bytes; I forced it with `-count=1` anyway so the after column is an independent execution rather than a cached verdict. `git test ./...` with the cache on did report all three packages `(cached)`, which is itself the proof that the test inputs did not change across the rebase.

main did not move while I worked: `main` is still `d0e7735e0643b721fed9c16fdbbedd757192e146` at the end as at the start.

### Where it ended

```
1ca3556 Keep the projects a server watches in its own config, and add the commands that edit the list
d0e7735 Merge branch 'split-the-config-between-server-and-project-1a92af83'
6aa406c Split the config between the server and a project's   (main)
```

`git merge-base --is-ancestor main HEAD` succeeds, `git rev-list --count main..HEAD` is `1`, `git status --porcelain` is empty. No rebase in progress, nothing pushed, no history rewritten, no `--ours`/`--theirs` used.

### For the next agent

- **The second review's "worth a follow-up commit" list is still open, untouched.** None of its seven items were addressed here — my remit was commit and rebase only, and none of them is a wrong outcome or a gate failure. In short, still standing: `machineConfig` being single-use because `encode()` reshapes the tree it marshals (latent, bites whoever reads-and-writes the list next); the `!info.IsDir()` guard in `add` not actually pinned by its test; `leaves nothing loose` never exercised because both failure tests break before `CreateTemp`; the dangling-link ancestor branch half-a-branch and untested; the non-path list-entry refusal in `projects()` unexercised; three more undisclosed text losses (`---` after a leading comment, a trailing `...`, a long path with spaces folding over two lines); one comment that overstates flow-style handling; and `add` blaming the project for an unloadable *machine* config. If the ticket that serves the list touches `project.go`, items 1 and 5 are the two to fix on the way through.
- **`listedProjects()` in `src/project.go` is the read to build the watcher on**, and `TestTheServerSaysWhichProjectsItWatches` is the only place the loader's list is asserted. `project.go`'s header says at the top that nothing polls or serves the list yet, so it does not read as an omission.
- **One trap in that area, restated because it is easy to walk into:** `encode()` marshals `&m.doc` and the yaml v4 encoder rewrites tags in the tree it is handed, so a *second* read of a `machineConfig` that was already saved can refuse its own `server:` block. Current code always re-reads from disk, so it is invisible today. A test that encodes before reading gets a false refusal.
- **Counts, for the record** (earlier reports on this ticket got a number wrong twice): the commit adds **39 top-level test functions** — 32 in `project_test.go`, 7 in `cmd_project_test.go`. The root package holds 375 top-level test functions in total.
- The suite passes without ambient git variables, per `AGENTS.md`; nothing in this change added a git-dependent test, and no `os.Environ()`-based helper appeared.
