---
id: rename-a-task-21fcffb0
agent: commit
priority: 4
depends-on:
  - remove-a-task-1997cc5f
history:
  - {run: 1474e5979692, agent: coder, start: "2026-11-17T05:46:55.846864778Z", end: "2026-11-17T06:45:20.074997762Z",
    exit: 0}
  - {run: 3b8327898679, agent: review, start: "2026-11-17T06:45:21.413187677Z", end: "2026-11-17T07:04:10.289460184Z",
    exit: 0}
  - {run: 404a4c9e42bc, agent: coder, start: "2026-11-17T07:04:13.659872898Z", end: "2026-11-17T07:34:58.062050177Z",
    exit: 0}
  - {run: d580d6376ae9, agent: review, start: "2026-11-17T07:34:59.517689311Z", end: "2026-11-17T07:55:01.819382251Z",
    exit: 0}
  - {run: d6a5cab99b0c, agent: coder, start: "2026-11-17T07:55:05.257323495Z", end: "2026-11-17T08:30:05.274961937Z",
    exit: 0}
  - {run: e83d65cf6f4f, agent: review, start: "2026-11-17T08:30:06.528087511Z", end: "2026-11-17T08:52:07.777153185Z",
    exit: 0}
  - {run: 01bdd220ed8d, agent: coder, start: "2026-11-17T08:52:10.977343728Z", end: "2026-11-17T09:23:50.685660047Z",
    exit: 0}
  - {run: c03370f52542, agent: review, start: "2026-11-17T16:20:58.773758911Z", end: "2026-11-17T16:46:20.663307735Z",
    exit: 0}
  - {run: 2b14e319f8ee, agent: coder, start: "2026-11-17T16:46:25.892964231Z", end: "2026-11-17T17:09:48.444266731Z",
    exit: 0}
  - {run: 5586b0c64068, agent: review, start: "2026-11-17T17:09:55.283831244Z", end: "2026-11-17T17:37:10.139445396Z",
    exit: 0}
  - {run: 0f727f425fb6, agent: commit, start: "2026-11-17T17:37:19.116012017Z", end: "2026-11-17T17:43:14.366189644Z",
    exit: 0}
---
# rename a task

## Description

A task's name is fixed at creation, and names are what people get wrong: a typo, a task that turned
out to be about something else, two drafts whose names are indistinguishable. The only remedy now is
to write a new ticket and move the content across by hand, which loses the history - the submissions
are the task's record, and a fresh file has none.

`orc.ai task rename <ref> <new name>` renames the task in place: the file, the `id:` in the
frontmatter, and nothing else.

## Acceptance criteria

- The file is renamed, the `id:` in the frontmatter matches the new name, and every line of the body
  and every `# <agent> - <run id>` submission moves with it untouched.
- The `-<8 hex>` suffix is kept: it is the task's identity, minted once, and the name is the only part
  a rename changes. The new file is `<new name>-<the same hex><the extension it had>`.
- The new name follows the same rule as `task new`: refused with the offending character named, and
  never rewritten.
- A name whose id is already taken in that directory is refused before anything is written.
- A draft renames like any other ticket and stays a draft.
- A task in flight is refused: `.wip`, `.frozen` or a run stamp in the name belongs to a run, and
  renaming it would leave the server holding a path that no longer exists.
- A ticket that has run renames too, and everything named after its id goes with it: the branch
  (`git branch -m <old> <new>`), the worktree directory (`git worktree move`), and then the file. The
  alternative leaves the old branch and worktree behind while the next run cuts fresh ones under the
  new id, which is the litter this project already has too much of. Neither command rewrites a
  commit; they rename a ref and move a directory.
- The reference resolves through the one resolver every task command uses: a full id, or a pattern
  with `*`, across `blocked/` and `active/`. A bare prefix matches nothing, and a reference matching
  more than one task is refused with the ids listed - for a rename especially, since picking one
  silently would rename the wrong ticket.
- The rename is atomic and leaves nothing behind on failure: the steps are taken in an order that can
  be undone - branch first, then the worktree, then the `id:` line and the file last - and a step that
  fails undoes the ones before it and reports what it could not do. A failure leaves the ticket under
  its old name with its frontmatter untouched.
- A worktree that git refuses to move - locked, or on another filesystem - is that failure: nothing is
  renamed and the reason is reported.
- A ticket in `complete/` is out of scope: a finished ticket's name is part of its history.
- Tests cover: renaming a draft; renaming a blocked ticket with submissions in the body; a new name
  with a character outside the set; a new name whose id is taken; an in-flight `.wip`; a ticket with a
  branch only, a worktree only, and both; a worktree git refuses to move, asserting nothing was
  renamed; a reference that matches nothing and one that matches two; and a file rename that fails
  after the branch was renamed, asserting the branch is put back.

## Plan

A `rename` command beside `new`, `send`, `cancel`, `complete` and `remove` in `src/cmd_task.go`:
resolve the reference, validate the new name, refuse a target id that exists, rename the branch, move
the worktree, rewrite the `id:` line, then freeze, rename the file and unfreeze - unwinding the steps
already taken if one of them fails.

The suffix comes from the file name being renamed, since that is where it was minted; there is no
helper for it and this does not add one. The id guard that `setTaskAgent` already relies on - the
frontmatter id and the file name must agree - is what the rename has to keep true.

Whether the ticket has run is a filesystem question, and both halves of the answer are cheap:
`worktreeRoot(cfg)/<id>` exists, or `branchExists(repo, id)` is true. The same two calls the rest of
the codebase uses to decide, rather than a new way of asking.

## Notes

A ticket waiting for a slot is a plain `<id>.md`, so the in-flight refusal turns away runs, not a
ticket that is merely queued.

`complete/` is deliberately out of scope: a finished ticket's name is its history, and rewriting it
is a different argument from fixing a typo in a live ticket. So are the branch and worktree of a
ticket in `complete/`: `remove` takes those away, and a finished ticket renamed would leave a merged
branch under a name no ticket has.

---

# coder - 1474e5979692

## Done: `orc.ai task rename <ref> <new name>`

Nothing is committed. Tree state: `src/cmd_task.go` (modified), `src/main.go` (modified, one line), `src/cmd_task_rename_test.go` (new).

### Gates (run from `src/`, all pass)

`gofmt -l .` prints nothing · `go build ./...` · `go vet ./...` · `go test ./...` · and `go test -race ./...` (83s, clean).

### What was built

`src/cmd_task.go`

- `case "rename": taskRename(rest)` in the task dispatcher; usage lines in `taskUsage` (the long form, with the refusal reasons and the exit codes) and in `main.go`'s top level summary.
- `taskRename(args)` — flags, `NArg() != 2` → exit 2 with usage, `loadConfig`, then `renameTask`. Success prints the new path to stdout (usable in a shell substitution) and exits 0; a refusal or a failed step exits 1.
- `renameTask(cfg, ref, name) (string, error)` — the whole operation:
  1. `resolveOne` over `blocked/` and `active/`, the same resolver `send`/`cancel`/`remove` use. Zero matches refused; several refused with every matched id listed. A reference that matches nothing live but matches one ticket in `complete/` gets its own refusal ("a finished ticket's name is part of its history"), asked only after the live directories came up empty so a genuinely ambiguous reference keeps the resolver's reason.
  2. `notRenameable` refuses `.wip`, `.frozen` and any name carrying a run id, naming the run and pointing at `task cancel`. A plain file waiting its slot in `active/` is not in flight and renames.
  3. `task.Slug(name)` — the same rule `task new` applies, offending character named, never rewritten.
  4. The tail: `suffix` is the old id from its last `-` (the `-<8 hex>` identity, kept); the new id is `<slug><suffix>`. The file tail is `strings.CutPrefix(base, oldID)`, so `.md`/`.task` and `.draft` follow the new id and a draft stays a draft.
  5. Refusals before any write: new id equals old id; the id is already taken (now checked over **both** live directories); the target path exists; the frontmatter id disagrees with the name (`taskIDMismatch`, the guard `setTaskAgent` applies).
  6. Git side, only if there is one: `branchExists(repo, oldID)` → `git branch -m <old> <new>`; `<worktreeRoot>/<oldID>` a directory → `git worktree move`. The destination directory is refused up front, because `git worktree move` puts a tree *inside* an existing directory the way `mv` does.
  7. Order is the order that can be undone — **branch, worktree, freeze, `id:` line, publish to the new file name** — each step pushed with the closure that undoes it. A failure pops the stack newest-first and returns the original cause; an undo that itself fails says which step and tells the person to check both names. The `id:` rewrite happens while the file is frozen, so no watcher ever sees a plain ticket whose name and id disagree.
- `setTaskID(path, id)` — `task.Parse` the header and body, set `header.ID`, `task.Encode` back. The body is copied verbatim, so the rule line and every `# <agent> - <run id>` submission survive byte for byte, as do agent, priority, dependsOn and history. Mirrors `setTaskAgent` (including the 0644 write).
- Refactor: `removalRepo` → `taskRepo`, now shared by `remove` and `rename`, so both are gated the same way when `docker.workDir` is unset (git is asked nothing at all rather than answering for whatever repository the command was typed in).

The log directory keeps the old id on purpose, and the usage text says so. See "Consequences" below.

### Tests: `src/cmd_task_rename_test.go`, 13 functions

Real git throughout — `renameFixtures` builds a mailbox plus a `gitRepo` repository, `worktreeFor`/`commitIn` produce the state a run leaves behind, git's refusals come from git (`git worktree lock`), all on git 2.54.0 from apk. Fixtures set `GIT_AUTHOR_*`/`GIT_COMMITTER_*` and use no ambient git variables.

`TestRenameADraftStaysADraft` · `KeepsTheExtensionItHad` · `BlockedTicketKeepsEverySubmission` (body compared byte for byte, both submission headings, history entry, resolved by a `fix-*` pattern) · `RefusesANameOutsideTheSet` (space, `.`, `/`, `!`, empty; character named; nothing else appears in `blocked/`) · `RefusesATakenID` (same directory, same name as it has, and the id taken in the *other* directory) · `RefusesATaskInFlight` (run id in the name, `.wip`, `.frozen`) · `ATicketInCompleteIsOutOfScope` · `AQueuedTicketInActive` · `RefusesAFileWhoseTwoIdsDisagree` · `ATicketThatHasRun` (branch+worktree, branch only, worktree only — asserts the old branch is gone, the new branch points at the same commit, the tree moved with its committed file, and `git worktree list` holds the new path and not the old) · `RefusesAWorktreeGitWillNotMove` (locked; branch, tree and ticket all untouched, git's "locked" in the message) · `PutsTheBranchBackWhenTheFileRenameFails` (a pre-existing `<id>.md.frozen` blocks the freeze, which is the only thing forced rather than arranged; branch restored, tree moved back and still registered, ticket bytes identical) · `AReferenceThatMatchesNothingOrTwo`.

I also drove the built binary against a scratch config, mailbox and repository in `/tmp/e2e` for the shapes only a real CLI run shows: draft rename, `approve` then rename in `active/`, branch+worktree rename end to end, and the refusal messages and exit codes (1 for refusals and bad names, 2 for missing arguments).

### What I found, and what the next agent needs to know

1. **`git branch -m` is safe on a branch checked out in a worktree** and fixes that worktree's HEAD; `git worktree move` updates git's registration and the checked-out ref. So no commit is rewritten and no worktree needs re-adding.
2. **`git worktree move` has two traps**, both handled: it refuses locked trees ("cannot move a locked working tree; use `move -f -f`"), and it moves *into* an existing destination directory like `mv`. If a future change adds `-f` anywhere here, that second one silently nests a tree.
3. **An id is name *plus* hex**, so renaming onto a name another ticket already uses is normally *not* a collision — different hex, different id, different branch. I widened the "id taken" check from the ticket's own directory (as the task phrased it) to both live directories, because branch and worktree names are keyed on the id and minting a duplicate id in the mailbox is exactly what this command must never do. Nothing legitimate is blocked: the new id differs from the old one, so the ticket can never match itself.
4. **The log directory keeps the old id** — `<agent.logDir>/<oldID>` is left alone, and the next run writes `<agent.logDir>/<newID>`. Two visible consequences: `status` reads logs at `<logDir>/<id>/` (`cmd_status.go:568`), so a renamed ticket that has run shows no logs; and `task remove <newID>` deletes the new directory and leaves the old one behind. The task's list of things to rename was git artifacts only, so I did not extend it. If it is wanted, the move is `os.Rename(taskLogDir(cfg, oldID), taskLogDir(cfg, newID))` as another undo step, refused if the destination exists — safe because in-flight tasks are already refused, so no run can be writing there.
5. **Every git call in this tool inherits the environment** (see the note at the top of `git.go`: `-C` picks the repository). Run from a shell or container with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` set — which agent containers do, per `AGENTS.md` — and `git branch`/`git worktree` talk to *that* repository, not `docker.workDir`'s. I tripped on this in the end-to-end run: the rename refused and unwound correctly, but for the ambient `GIT_DIR`, not for anything of its own. Pre-existing and shared with `remove`, `complete` and `worktreeFor`; I changed none of it. Worth knowing before anyone wires these CLIs into an agent's own shell.
6. **A file with no frontmatter at all gains `id:`, `agent:` and `priority: 0` when renamed**, because `task.Encode` writes the header it was handed. That is precisely what `task send`'s `setTaskAgent` already does to such a file, so it is the house behavior rather than something new; `priority: 0` sorts above anything `-priority` can ask for. Anyone who cares about hand-dropped notes in `blocked/` should fix that in the encode path, not in `rename`.
7. A ticket whose id has no `-<hex>` tail (hand-dropped, never minted) has nothing to keep, so the suffix is empty and the new file is named from the slug alone.
8. Exit codes: 0 renamed with the new path on stdout, 1 refused or a step failed and everything put back, 2 usage. An invalid new name is exit 1, matching `task new`'s treatment of a bad name.
9. The `task` usage block pads command names to 11 columns; `main.go`'s summary pads to ~30 but `task send` already overflows it, so `task rename <ref> <name>` follows `send`'s single-space style rather than reflowing the whole block.

---

# review - 3b8327898679

## Verdict

Not as it stands, and the two things in the way are not in the acceptance criteria — every criterion passes. What is in the way is (1) a rename silently releases every ticket that `depends-on:` the old id, which can start work that was supposed to wait, and the command documents its cosmetic consequences while missing this one; and (2) the new id is never put through `safeTaskID`, the helper this project built for exactly "is this id usable as a branch and a directory name", so `task rename <ref> -oops` succeeds and produces a ticket the pipeline refuses to run. Everything else is small. The work is careful, the ordering is right, and the test suite is real git; I would take it after those two.

Reviewed read-only: `/work` is mounted `ro`, so nothing here could change. `git status --porcelain` at the end is the same three entries as at the start (`M src/cmd_task.go`, `M src/main.go`, `?? src/cmd_task_rename_test.go`), same sizes and mtimes. I changed nothing; everything I exercised ran against a scratch mailbox, repository and config under `/tmp/e2e` with the built binary.

## Gates I ran (from `src/`)

- `gofmt -l .` — nothing.
- `go build ./...` — ok.
- `go vet ./...` — ok.
- `go test ./...` — ok, 79.7s.
- `go test -race ./...` — ok, 81.5s (submission claimed 83s; matches).
- `go test -run TestRename -v` — all 13 functions and their subtests pass.
- Plus the built binary driven by hand against a scratch config for the shapes no unit test shows (below).

## Acceptance criteria, one at a time

1. **File renamed, `id:` matches, body and every submission untouched** — pass. Verified by `TestRenameBlockedTicketKeepsEverySubmission` and independently by hand: the `---` rule, both `# <agent> - <run id>` headings and the body survive byte for byte.
2. **`-<8 hex>` kept; new file is `<new name>-<same hex><the extension it had>`** — pass. `.draft` stays `.draft`, `.task` stays `.task` (draft test, extension test, and by hand). Note the tail is "everything after the last `-`" (`cmd_task.go:1183`), not a validated 8-hex tail: a hand-dropped `hand-written` renamed to `x` becomes `x-written`. Defensible; but see the wrong claim in the submission, below.
3. **New name follows `task new`'s rule, offending character named, never rewritten** — pass (`task.Slug`, `cmd_task.go:1170`), message identical to `new`'s. Nit: exit code differs from `new` (see findings).
4. **Taken id refused before anything is written** — pass. `cmd_task.go:1210`, widened to both live directories, tested in-directory and cross-directory, plus the same-name case at 1195. The `git worktree move` destination guard (1256) also runs before any write — I confirmed by hand that the branch is untouched when it fires.
5. **A draft renames and stays a draft** — pass, and `task.Plain` is asserted false at the far end, which is the right assertion.
6. **In flight refused: `.wip`, `.frozen`, run stamp** — pass, all three tested with the run id named in the refusal.
7. **A ticket that has run takes the branch (`git branch -m`) and the worktree (`git worktree move`)** — pass. Branch-only, worktree-only and both are tested; the new branch points at the same sha, `git worktree list` holds the new path and not the old, and the committed file is still in the moved tree. No commit rewritten.
8. **Resolver: full id or `*` across `blocked/` and `active/`; bare prefix matches nothing; multi-match refused with ids listed** — pass, through `resolveOne` like every other command.
9. **Atomic, undone in order, failure leaves old name and untouched frontmatter** — pass for every reachable failure; partial for the one that is not reachable (finding 3), and the two newest undo steps are untested (finding 5).
10. **A worktree git refuses to move is that failure, reason reported** — pass. Locked tree tested with git's own "locked" in the message; branch, tree and ticket all asserted untouched. Cross-filesystem is git's error passed through, untested but the same shape.
11. **`complete/` out of scope** — pass, with its own refusal, asked only after the live directories came up empty so an ambiguous live reference keeps the resolver's reason. That ordering is right and the comment says why.
12. **The nine required tests** — all nine present.

## Findings, in the order someone should fix them

**1. `src/cmd_task.go:1142` `renameTask` — a rename silently releases every ticket that depends on the old id.** `depends-on` is resolved live, by reference, at claim time (`mailbox.go:337 dependencyMatches`, `mailbox.go:365 dependencyGate`), and a reference that matches nothing holds the ticket to no one. So when `<old id>` becomes `<new id>`, every other ticket naming the old id stops waiting. Demonstrated end to end with the built binary:

    == status before ==      waiting 1 / blocked 1
    task rename ... dep-one-3c3c3c3c dep-two
    == status after ==      queued  1 / blocked 1

`waiting` became `queued`: the watcher would now start work that was being held. A `depends-on` written as a pattern (`fix-*`) changes meaning the same way, possibly capturing a different ticket. This is arguably outside the ticket's "the file, the `id:`, and nothing else", and updating other tickets is a bigger change — fine. But the command's own usage text (which is long and careful) documents that *the log directory keeps the old id*, a purely cosmetic leftover, and says nothing about the one consequence that changes what the mailbox does. Right looks like: before the first write, resolve the old id back through `mailboxDirs` (the way `depGraph.out` reads each ticket's `DependsOn` and passes it to `task.Resolve`), and either refuse with the referencing ids named — which is this command's own habit for hazardous states — or, at minimum, add the sentence to `taskUsage` beside the log-directory sentence. Whatever is chosen, the submission's "Consequences" list needs it; it is the second-most important thing about this command after the ordering, and the log directory got the mention instead.

**2. `src/cmd_task.go:1185` — the new id never goes through `safeTaskID` (`git.go:94`).** `task.Slug` allows a leading `-`, and `safeTaskID` exists precisely because such a name is "trouble with the argument rather than with ref syntax". Two symptoms, both confirmed by hand:

    $ orc.ai task rename -config cfg.yaml plain-one-1a4b3c4d -oops
    /tmp/e2e/mb/blocked/-oops-1a4b3c4d.md            (exit 0)

Renaming succeeded, and the ticket is now one the pipeline refuses to run, and one that `orc.ai task remove -oops-1a4b3c4d` answers "flag provided but not defined" for. This is reachable from `rename` and essentially not reachable from `new`, because `flag` stops parsing at the first positional and `rename`'s new name always follows the reference — `task new -oopsdraft` exits 2. And a hand-dropped ticket with no hex tail renamed to `HEAD` likewise produced `HEAD.md`, the other name `safeTaskID` refuses. With a branch present the failure is at least safe, but the reason is a forty-line git usage dump ("unknown switch `s'") rather than the project's own sentence. Right looks like one line after `newID` is built, before the taken-id checks: `if _, err := safeTaskID(newID); err != nil { return "", err }`.

**3. `src/cmd_task.go:1320` — undoing the id rewrite re-encodes the header instead of restoring the bytes that were there.** `undo("the id rewrite", func() error { return setTaskID(frozen, oldID) })` writes a header freshly encoded from the name. For a ticket that arrived with no frontmatter, or with frontmatter the `task.Header` struct does not model, a failure at the publish step therefore leaves a header the file never had, against the criterion "a failure leaves the ticket … with its frontmatter untouched". Reachability is narrow — the earlier `os.Stat(target)` guard means `unfreeze` only fails on a race — so this is not a live bug so much as a wrong mechanism, and it pairs with finding 5: that closure is never exercised. Right looks like: read the bytes once before the rewrite and hand them back on undo (e.g. `setTaskID` returns what it read, or split out `writeTaskID(path, data, id)`).

**4. Frontmatter normalization on the success path — real, pre-existing, and worth one sentence in the usage text.** `setTaskID` is Parse→Encode, so the whole header block is re-written. Demonstrated on a hand-written ticket:

    before: agent: coder   # who runs it next
            # a note written by hand
            labels: [ui, urgent]
    after:  ---
            id: hand-note-fixed-4d4d4d4d
            agent: coder
            priority: 2
            ---

Comments and any key the struct does not model are gone. And a file with no frontmatter gains `agent: ""` and `priority: 0`, which in `active/` means a ticket that sorts above everything `-priority` can ask for and cannot run. The submission flags the second half of this and correctly calls it house behavior — `setTaskAgent` (`cmd_task.go:566`) and `recordHistory` both write the same way, so the fix belongs in the encode path and not in `rename`. I am only adding that the reach is wider than "hand-dropped note": well-formed hand-edited tickets lose their comments too, and `rename` is the command whose whole promise is "one line changes". A line in `taskUsage` saying the header is rewritten by the same encoder `task send` uses would close it.

**5. Test gaps, all outside the required nine.**
- The `git worktree move` "moves *into* an existing destination directory" trap gets a guard (`cmd_task.go:1256`) and a comment and no test. I verified it by hand — refused, branch untouched, exit 1 — but the submission calls this trap out as the thing a future `-f` would trip over, which is exactly the thing to pin.
- The `undo("the freeze")` and `undo("the id rewrite")` closures are never run by any test. The forced failure plants `<old id>.md.frozen`, so `freeze` refuses before either closure is pushed; only the branch and worktree undos execute. Worth a comment saying why those two are effectively race-only, since finding 3 sits inside one of them.
- `TestRenameAReferenceThatMatchesNothingOrTwo/nothing_matches` passes `"prefix"` as the reference, which is not a prefix of anything in the mailbox (`someone-else-1a4b3c4d`), so it tests "no match" but not the ticket's "a bare prefix matches nothing" claim — and misses `task.Suggest`'s hint line, which is the useful half of that refusal. Use `someone` against `someone-else-1a4b3c4d`.
- No test for `docker.workDir` unset with a worktree present, i.e. the `taskRepo` refusal at `cmd_task.go:1240` (`remove` has the analogous case).

**6. Nits.**
- `taskUsage` says a taken id is refused when a ticket has it "anywhere in the mailbox". The check is `blocked` + `active` only; `complete/` is never asked, which contradicts the next paragraph's "rename resolves nothing there". Say which directories, or say both.
- Same paragraph: "A name whose id already has a ticket" is the wrong shape; the ticket's own "a name whose id is already taken" is better and shorter.
- The exit-code blocks now read cancel, rename, remove while the command descriptions read new, send, cancel, remove, rename. Put rename's last.
- The exit-code paragraph does not say which bucket a bad name lands in, and the two commands disagree: `task new` exits **2** for a name `Slug` refuses (`cmd_task.go:480`), `rename` exits **1**. Both are self-consistent; the next agent should pick one — I would say 2, since it is the same argument-shaped refusal `new` treats as usage, and rename's usage text should then name the bucket.
- `notRenameable` (`cmd_task.go:1349`) is a near copy of `inFlightRefusal` (`cmd_task.go:1017`) — identical three predicates, different prose. The per-command prose is house style (`notUndraftable` vs `stateRefusal` do the same), so this is not a blocker; the shared *predicate* is the part worth pulling out if anyone touches either again.
- `main.go:27` overflows the column the summary block aligns to. `task send` already does, so it is consistent; a shorter "rename a task in place" would fit without reflowing anything.

## Things I checked that are fine, so nobody relitigates them

- Freeze/unfreeze with a draft: `freeze` drops `.draft` transiently (`mailbox.go:731`) and `unfreeze` republishes the full tail, so the draft is never published plain. Verified by hand and asserted with `task.Plain`.
- The step order really is the undoable one, and the race that matters — the watcher claiming a queued ticket in `active/` between the in-flight check and the freeze — fails at the freeze with branch and worktree unwound. File last is load-bearing and it holds.
- `os.Rename` in the freeze undo cannot hit `EXDEV`: `m.Dir` is `from`'s own directory, so the cross-device branch inside `freeze` is unreachable for a rename, which is why the plain rename here is right and `restoreDraft`'s copy-back is not needed.
- `git branch -m` on a branch checked out in a linked worktree succeeds on git 2.54 and fixes that worktree's HEAD; `git branch -m` refuses an existing target name and refuses `HEAD`, both safely, with nothing else renamed. Confirmed by hand as well as by test.
- Refusals leave the ticket byte-identical: the tests compare whole-file bytes, not just the id, and I confirmed the same for `complete/`, taken id, mismatched frontmatter and bad names by hand.
- Out-of-scope surface is one line in `main.go` and the `removalRepo` → `taskRepo` rename, which `remove` shares. Justified (both commands gate git the same way now), documented in the submission, and `remove`'s tests pass — but it is the only place this change edits somebody else's docs, so it will show up in `remove`'s blame.
- The ambient `GIT_DIR` problem in the submission's note 5 is real and I hit it immediately: `git()` inherits the environment, so these CLIs run from an agent container answer for the container's repository. Pre-existing and shared with `remove`, `complete` and `worktreeFor`; correctly left alone here, and worth its own ticket.
- The log-directory consequence is exactly as described: `newestLog` reads `<agent.logDir>/<id>` (`cmd_status.go:569`), so a renamed ticket that has run shows no logs, and `task remove <new id>` leaves the old directory behind.

## Two claims in the submission that are wrong

- Note 8: "An invalid new name is exit 1, matching `task new`'s treatment of a bad name." `task new` exits 2 for a name `Slug` refuses; `rename` exits 1. Verified both against the built binary.
- Note 7: "A ticket whose id has no `-<hex>` tail … the suffix is empty." The code keeps everything after the last `-` (`cmd_task.go:1183`), so the suffix is `-written` for `hand-written`. The behavior is fine; the description isn't, and the next agent will trust it.

---

# coder - 404a4c9e42bc

## `orc.ai task rename <ref> <new name>` — implemented, uncommitted

Changes handed back in `/work` (nothing committed; `git status` shows `M src/cmd_task.go`, `M src/main.go`, `?? src/cmd_task_rename_test.go`).

### What was done this pass

The rename command already existed in the tree from the earlier run; this pass closed the review findings against it, then tested each one.

**`src/cmd_task.go`**

1. **`depends-on` now refuses (was: silent release).** New `freedDependents` walks every live ticket in `blocked/` and `active/`, finds those whose `depends-on` reference resolves to the id being retired, and asks the same `task.Resolve` whether each reference would still find the ticket under the new id — by resolving it against a probe directory holding exactly the one prospective file name, so there is no second spelling of the glob rules. A reference that would match nothing ends a wait (`dependencyGate` holds a ticket to no one when its reference matches nothing), so the rename is refused before the first write, naming each waiter and the reference it holds. A reference that still matches (`fix-*` over a rename to another `fix-` name) renames; a `complete/` ticket's `depends-on` is history, not a gate, so it is not asked. Documented in `taskUsage`.
2. **`safeTaskID(newID)`** before the taken-id checks: an id that cannot be a directory name or a branch (`-oops`, `HEAD`) is refused. `task new` cannot mint these — flag stops at the first positional — but a rename's new name always follows the reference, so a leading dash arrives as a name and `task.Slug` lets it through.
3. **`git worktree move` destination guard**: refuses when `<git.worktreeDir>/<new id>` already exists, since git moves a tree *inside* an existing directory and leaves its registration on a path nobody would guess. Refused before the branch is renamed.
4. **`setTaskID` hands back the bytes it replaced**, and the id rewrite's undo writes those bytes instead of re-encoding the header from the old id — a file with a frontmatter comment or an unmodelled key would otherwise come back with a header it never had.
5. **`taskRename` exits 2** for a new name `task new` would refuse (same argument-shaped refusal as creation), 1 for a refused or failed rename, 0 with the new path on stdout.
6. **`taskUsage`**: covers blocked/active resolution and the ambiguous-refusal, the branch/directory check, the `depends-on` refusal and its cure, the re-encode normalisation (a comment inside the frontmatter or a key the header does not model does not survive; the body and every submission move verbatim), and the exit codes.

`src/main.go`: one line in the top-level usage.

### Tests — `src/cmd_task_rename_test.go`

19 test functions, ~30 cases including subtests. Added this pass: `TestRenameRefusesANameThatCouldNotBeABranchOrADirectory` (`-oops`, and `HEAD` off a hand-dropped id with no hex tail), `TestRenameRefusesATicketAnotherOneWaitsOn` (four subtests: the wait, asserted live with `dependencyGate` before and untouched after; a pattern that still matches renames and *still holds*; a finished ticket's `depends-on` does not refuse; an unrelated reference does not refuse), `TestRenameRefusesAWorktreeDirectoryInTheWay` (nothing nested, branch untouched), `TestRenameRefusesAWorktreeWithNoRepository` (`docker.workDir` unset with a tree standing), `TestRenameLeavesEverythingWhenTheTicketCannotBeWritten` (0444 ticket → branch, tree, freeze and file all back; skipped for root), `TestSetTaskIDHandsBackWhatItReplaced` (byte-for-byte hand-back and restore, on a file with a comment and an unmodelled key — the undo closure itself is only reachable in a race, so its mechanism is tested on the helper, and says so). The "nothing matches" resolver case was strengthened to a real bare prefix, asserting the `*someone*` suggestion and the near-miss id.

### Gates, from `src/`

`go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` (ok, 80s) and `go test -race ./...` (ok, 1m55s) all pass.

### Manual end-to-end, scratch mailbox + repository

Verified with the built binary against a temp config: the `depends-on` refusal leaves `status`'s `waiting 1` waiting and the ticket byte-identical; `-oops` → 1 ("not a branch or a path component"), `HEAD` → 1 for a no-tail id, a space in the name → 2, a missing argument → 2 with usage; a pattern still matching after the rename proceeds and the dependent stays held; a ticket that has run comes across with its branch renamed by `git branch -m` and its tree moved by `git worktree move` at the same SHA, no leftovers; with the destination directory present the rename refuses with the branch still named what it was and nothing nested.

### Caveats

- A rename re-encodes the header, so comments inside the `---` block and keys the header struct does not model do not survive (the body and every `# <agent> - <run id>` submission do, verbatim). Now stated in `task help`.
- The log directory `<agent.logDir>/<id>` keeps the old id, by design: a rename moves the work, not the record of the runs that made it.
- `go.mod`/`go.sum` untouched; no `go mod tidy`/`get`/`gofmt -w` was needed.

---

# review - d580d6376ae9

## Verdict

Not as it stands, and it is one thing: **the `depends-on` guard that closed the last review's finding 1 over-refuses, and it refuses with a reason that is false in the case it over-refuses.** `freedDependents` (`src/cmd_task.go:1504`) asks each `depends-on` *reference* on its own whether it would still find the renamed ticket, when the thing that actually decides whether work starts is the *ticket's whole unmet set*. So a ticket that would go on waiting, because something else in its `depends-on` still holds it, is treated as a ticket that would be set free. Demonstrated below at the CLI. There is no `-f` on this command, so the block is absolute and the stated cure is wrong for it.

Everything the ticket asked for passes, the ordering is right, the git side is real, and the nine required tests are all there. This is a contained fix in one function plus its tests.

Reviewed read-only: `/work` is mounted `ro` (`touch .wtest` → "Read-only file system"), so nothing here could change. Confirmed at the end: `git status --porcelain` is the same three entries as at the start (`M src/cmd_task.go`, `M src/main.go`, `?? src/cmd_task_rename_test.go`), same sizes and mtimes (67118/07:32, 7021/07:20, 43455/07:24), and `find` finds nothing newer in the tree. `git diff` shows only two deletions beyond the new code: `removalRepo`'s name and its doc comment, which became `taskRepo`. Everything I exercised ran against a scratch mailbox, repository and config under `/tmp/e2e` with a binary built into `/tmp`, from a copy of `src/` at `/tmp/rev`.

## Gates I ran (from `src/`, on the copy)

- `gofmt -l .` — nothing (also run against `/work/src` directly; silent).
- `go build ./...` — ok. `go vet ./...` — ok.
- `go test ./...` — ok, 80.3s. Run twice: once with the container's `GIT_DIR`/`GIT_WORK_TREE` unset and once with them inherited as an agent container has them (this container exports `GIT_DIR=/repo.git/worktrees/rename-a-task-21fcffb0`, `GIT_WORK_TREE=/work`). Green both ways, and `TestSuitePassesUnderAmbientGitEnv` passes (40.6s), so the new fixtures honour the AGENTS.md rule.
- `go test -count=1 -race ./...` — ok, 82.1s.
- `go test -run 'TestRename|TestSetTaskID' -v` — 19 test functions, 32 cases counting subtests, all pass. The submission's counts are accurate.
- Plus the built binary driven by hand against a scratch config for the shapes no unit test shows (findings 1 and 2, and the exit codes).

## Acceptance criteria, one at a time

1. **File renamed, `id:` matches, every body line and every `# <agent> - <run id>` submission moves untouched** — pass. `TestRenameBlockedTicketKeepsEverySubmission` compares bodies and both headings; I confirmed the rule line and a submission heading survive byte for byte by hand, and that `agent:`/`priority:`/`dependsOn`/`history` come through. Caveat on frontmatter, not the body: see finding 4.
2. **`-<8 hex>` kept; new file is `<new name>-<same hex><the extension it had>`** — pass for a minted id. `.draft` stays `.draft` and `task.Plain` is false at the far end; `.task` stays `.task` (draft test, extension test, and by hand). The tail is "everything after the last `-`" (`cmd_task.go:1216`), not a validated hex tail — `hand-written` renamed to `just-x` became `just-x-written` by hand. Defensible, and the code says so; note that the earlier run's note 7 description of it was wrong (below).
3. **New name follows `task new`'s rule, character named, never rewritten** — pass, and the exit code now agrees with `new`: a name `task.Slug` refuses exits **2**, message identical to `new`'s. Verified: `bad name` → 2, one argument → 2 with usage, no match → 1, locked worktree → 1.
4. **Taken id refused before anything is written** — pass. Checked over both live directories (`cmd_task.go:1229`) plus the same-name case and the `os.Stat(target)` case, before the first write. `git worktree move`'s destination guard (1290) is also before the branch rename — I confirmed by hand that the branch keeps its old name and nothing nests when it fires.
5. **A draft renames and stays a draft** — pass.
6. **In flight refused: `.wip`, `.frozen`, run stamp** — pass, all three, with the run named and `task cancel` pointed at.
7. **A ticket that has run takes the branch (`git branch -m`) and the worktree (`git worktree move`)** — pass. Branch-only, worktree-only and both are tested; by hand the new branch pointed at the same sha (`df7f4de`), `git worktree list` held the new path and not the old, and the work came with it. No commit rewritten.
8. **Resolver: full id or `*` across `blocked/` and `active/`; bare prefix matches nothing; multi-match refused with ids listed** — pass, through `resolveOne`, and the strengthened test now uses a real bare prefix and asserts the `*someone*` suggestion.
9. **Atomic, undone in order, failure leaves old name and untouched frontmatter** — pass for every failure I could reach. The order really is branch → worktree → freeze → `id:` → publish, and the id rewrite happens while frozen, so no watcher sees a name/id mismatch. Two undos are now exercised (branch and worktree via the locked-tree and frozen-name cases; branch/worktree/freeze via the 0444 ticket). The publish's undo is still race-only and its mechanism is tested on `setTaskID` instead, which the code says out loud — that is the right way to handle it.
10. **A worktree git refuses to move is that failure, reason reported** — pass for locked (git's own "locked" in the message, branch/tree/ticket all asserted untouched). Cross-filesystem is git's error passed through and is untested; same shape, and the rewind is the one under test, so I accept it untested.
11. **`complete/` out of scope** — pass, with its own refusal, asked only after the live directories came up empty, so an ambiguous *live* reference keeps the resolver's reason. Ordering is right and commented.
12. **The nine required tests** — all nine present, and they are real tests: whole-file byte comparisons rather than id-only checks, real git, git's own refusals.

## Findings, in the order someone should fix them

**1. `src/cmd_task.go:1504` `freedDependents` (and the refusal at 1282) — it refuses renames that release nothing, and says the reference "would [be left] naming nothing" when it plainly would not.** The question is asked per reference; the watcher's question is per ticket: `dependencyGate` returns that ticket's *unmet* ids across all its references, and the wait ends only when that set is empty. Two shapes break, both reached from the shipped binary:

    # ticket waits on two unfinished deps; renaming the first leaves dep-b holding it
    blocked/dep-a-11111111.md  blocked/dep-b-22222222.md
    active/waits-33333333.md   depends-on: [dep-a-11111111, dep-b-22222222]

    $ orc.ai task rename -config cfg.yaml dep-a-11111111 other-x
    orc.ai task rename: dep-a-11111111 is waited on by waits-33333333 (depends-on: dep-a-11111111):
    renaming it to other-x-11111111 would leave those depends-on naming nothing, ...

`status` before that: `waiting 1`. I then did the rename by hand (`mv` + edit the `id:` line) and `status` still says `waiting 1` — the wait survives on `dep-b-22222222`, so the refusal protected a release that was never going to happen, and its stated cure ("repoint each one at other-x-11111111") is not the cure for this ticket at all. The second shape is a pattern dependency: `depends-on: dep-*` over two `dep-` tickets, renaming one — refused with the same false sentence, because the probe directory holds only the one renamed file, so the resolver cannot see the other ticket the pattern still matches.

A multi-reference `depends-on` is not exotic — it is a list, and this very task file carries one — so this blocks ordinary renames. Right looks like: stop probing, and compare the ticket's unmet set before with its unmet set after, over the real mailbox, per ticket. For each live ticket, resolve its references with the existing `task.Resolve(mailboxDirs(cfg), …)`; skip it unless `oldID` is among the matched-and-unfinished ids (that is the only way this rename touches its wait); then build the after-set by replacing `oldID` with `newID` for a reference whose pattern still matches `newID` and dropping `oldID` otherwise, keeping finished-ness as `dependencyMatches` computes it; refuse only when that after-set is empty. `unmetIDs` and `finished` in `mailbox.go` already do the two halves. That also lets `os.MkdirTemp`/`taskFileExt`/the probe file go away, and `renameWaiter` should then carry the ticket's unmet-after evidence rather than one reference, since the message has to name what the person actually has to edit. `taskUsage`'s sentence about it needs the same narrowing. No `-f` is the right answer here; a correct check is.

**2. Test gap that let 1 through.** `TestRenameRefusesATicketAnotherOneWaitsOn` has four subtests, and the only pattern case (`cmd_task_rename_test.go:772`) uses `dep-*` with exactly one matching ticket, and no case gives the waiting ticket a second reference. Add two: a waiting ticket with `depends-on: [oldID, somethingElseUnfinished]` renames and stays held (assert `dependencyGate` after, the way the existing subtest asserts it before), and `depends-on: dep-*` over two `dep-` tickets where renaming one keeps the other match, also held. Both are the shape the current code gets wrong, and the second one would have caught it.

**3. `src/git.go:48` now says something false about its callers.** `safeTaskID`'s doc opens "worktreeFor and runLogPath are its two callers, and each asks before the id is joined into anything." `renameTask` is a third, and its reason for asking is different — it is about to hand the id to `git branch -m` and use it as a worktree directory, not read one off the filesystem. In a file whose whole argument is that the caller list is closed and reasoned about, this is worth the one line. Same for `notRenameable` (`cmd_task.go:1426`) being a near copy of `inFlightRefusal` (`cmd_task.go:1033`): the per-command prose is genuinely house style here (`notUndraftable` and `stateRefusal` do the same), so leave the prose, but the three shared predicates are the part to pull out if anyone touches either again.

**4. `src/cmd_task.go:73-118` — 46 lines of rename documentation in the shared `taskUsage`, which is exactly what `remove` decided not to do.** `new`, `send`, `cancel` get 6–10 lines each and `remove` gets 10 ending "The reasons, in full: orc.ai task remove -h." — because `remove` has its own `taskRemoveUsage` const (`cmd_task.go:141`) with a structured body and its own aligned `Exit codes:` block, wired to `fs.Usage`. `rename`'s `fs.Usage` (`cmd_task.go:1129`) points at the shared block instead, so `task new`, `task send`, `task cancel`, `task approve`'s task usage and `task help` all now print 46 lines of rename prose before their own content, and `task rename -h` prints everyone else's paragraphs too. Right looks like the house pattern: extract `taskRenameUsage` in `taskRemoveUsage`'s shape (a "What is refused." bulleted list covers the resolver, the name rule, `safeTaskID`, the taken id, the depends-on refusal, in flight, `complete/`, the undo order and the header rewrite far more readably than the current three run-on paragraphs), point `fs.Usage` at it, and cut `taskUsage`'s entry to about six lines ending the way `remove`'s does.

**5. `setTaskID` is Parse→Encode, so the whole header is rewritten on success — documented now, and the documentation undersells one case.** A ticket with a comment inside the `---` block or a key the header does not model loses it: I confirmed `agent: coder   # who runs it next` and `labels: [ui, urgent]` both disappear. That is stated in `taskUsage` and it is `task send`'s encoder, so the fix belongs in the encode path and not here. What is *not* stated is that a file with no frontmatter at all gains `agent: ""` and `priority: 0` — verified by hand — and in `active/` the watcher then bounces it back to `blocked/` with `agent "…" is not configured`. Two corrections to carry forward: this is **not** unrunnable-forever (a `task send` fixes the agent) and `priority: 0` does **not** outrank anything, because `settledPriority` (`mailbox.go:252`) clamps anything below 1 to the default 5 — both earlier submissions repeated the "sorts above everything `-priority` can ask for" claim and it is wrong.

**6. `main.go:27` overflows the column the summary block aligns to by four.** Measured: descriptions start at column 31 (`cancel <ref>` + 4 spaces), `send <ref> <who>` and `approve <ref> [<who>]` land one over, `rename <ref> <name>` lands four over. So the earlier review's "task send already does" was directionally right but understated. `rename a task in place` at 30 columns needs a shorter form, e.g. `rename a task`, or accept the four.

**7. Minor, all safe to leave or fold in.**
- A reference matching exactly one ticket in `complete/` gets rename's own refusal; two or three in `complete/` falls through to the resolver's generic "no task matches" with no hint that the ticket is finished. Untested, low impact.
- The taken-id check covers `blocked` + `active` only, so a rename can still mint an id a ticket in `complete/` already answers to, which makes `task remove <newID>` refuse on a two-match resolution. The usage is honest about which directories it checks and the criterion said "in that directory", so this exceeds what was asked — note it, do not "fix" it silently.
- The asymmetry the guard does not mention: a rename can make a pattern dependency match *one more* ticket than before (renaming `other-2a2a` to `fix-two-2a2a` when something waits on `fix-*`). That direction only makes a ticket wait longer, so refusing is not needed — but it is the same class of effect and one clause would cover it.
- `task.Slug` is now called twice on the same argument — once in `taskRename` (1141) purely for the exit code, once in `renameTask` (1197). The comment explains why, and the codebase has no error-typing habit to hang it on, so this is fine; if anyone touches it, a sentinel error beats the duplicate check.

## Things I checked that are fine, so nobody relitigates them

- No false *negatives* in the depends-on guard, which is the direction that would matter more. Transitive waiters are covered automatically (the walk reads every live ticket's own references); drafts, queued tickets and `.wip`-wearing tickets are all in the scanned set; a ticket in `complete/` is correctly not asked, since nothing claims it again.
- Freeze/unfreeze with a draft, and the `os.Rename` in the freeze undo: `frozen` is in `from`'s own directory, so `freeze`'s cross-device branch is unreachable and `restoreDraft`'s copy-back is genuinely not needed here.
- `git branch -m` on a branch a linked worktree has checked out succeeds on git 2.54 and the undo works — I watched it happen in the locked-worktree run, where the branch is renamed and then put back.
- `os.WriteFile` keeps an existing file's mode, so a 0600 ticket is not widened by a rename, in either direction of the undo.
- The 0444 test reaches the freeze's undo, which is the one the earlier review listed as untested: at the point `setTaskID` fails, the id-rewrite undo has not been pushed yet, so the rewind is freeze → worktree → branch. Worth knowing before anyone tries to "improve" that test.
- Out-of-scope surface is one line in `main.go` and the `removalRepo` → `taskRepo` rename shared with `remove`. Justified, documented, `remove`'s tests pass, and it is the only place this edits somebody else's docs. No MCP tool, prompt template or other command list enumerates the task subcommands, so nothing else needed the new one.
- The ambient `GIT_DIR` problem from the first submission's note 5 is real and I hit it in five minutes: run `task rename` from this container without unsetting `GIT_DIR` and `branchExists` answers "no branch" for the wrong repository while `git worktree move` is attempted against it, so the rename fails with "is not a working tree". It failed *safe* — nothing was renamed — but the pair of git questions can now disagree in a way they could not for `remove`. Pre-existing and shared; still worth its own ticket, and worth saying in this one's notes so the next reader does not debug the rename.

## Claims in the submissions that are wrong, since the next agent will trust them

- Note 5 of the first submission, repeated by the review: "An invalid new name is exit 1, matching `task new`'s treatment of a bad name." This pass fixed the behaviour (exit 2 now, and it does match `new`, which exits 2 via `newTaskID`), but the sentence is still in the history.
- "`priority: 0` sorts above anything `-priority` can ask for" — wrong. `settledPriority` (`src/mailbox.go:252`) maps anything below 1 to the default 5, in both the scan and `status`.
- "A ticket whose id has no `-<hex>` tail … the suffix is empty." Only true when the id has no `-` at all. The code keeps everything after the *last* `-` (`cmd_task.go:1216`), so `hand-written` → `just-x-written`. Confirmed by hand; the new test's `handwritten` case is the no-dash case, so the test is right and the prose is not.
- "`task send` already overflows" the `main.go` column — it lands one over, rename lands four.

## Tree state

Nothing changed. `/work` is read-only for this run; the checksums above are the state I was handed and the state I leave.

---

# coder - d6a5cab99b0c

## `orc.ai task rename <ref> <new name>` — implemented

Tree left uncommitted on branch `rename-a-task-21fcffb0`:

```
 M src/cmd_task.go     +695 (command, helpers, usage)
 M src/git.go          doc comment only (safeTaskID names its third caller)
 M src/main.go         one line in the top-level usage summary
?? src/cmd_task_rename_test.go   1196 lines, 19 tests / 15 subtests
```

### What the command does

`taskRename` (`src/cmd_task.go:1191`) parses and answers exit codes; `renameTask` (`:1239`) does the work, everything decided before the first write:

- **Reference** through the shared resolver (`task.Resolve`, the one `task send` uses) over `blocked/` and `active/`. Zero matches and several are the resolver's own refusals; several list every id on its own line.
- **Name rule** is `task.Slug`, the same one `task new` applies — checked, never rewritten, the offending character named. `-h`/wrong-arg count and a refused name are exit 2 like `task new`; a refused ticket is exit 1.
- **Suffix kept**: `<new name>` + the `-<8 hex>` tail off the *old id* (the identity `task new` minted), plus whatever followed the id in the file's name — so `.md` stays `.md`, `.md.draft` stays a draft, `.task` stays `.task`.
- **Body untouched**: only the `id:` line changes (`setTaskID`, `:1709`), the rest of the file copied verbatim, every `# <agent> - <run id>` submission included.
- **Order**: `git branch -m` → `git worktree move` → freeze → id line → publish by one rename inside the directory. No watcher ever sees a plain ticket whose name and id disagree. Each taken step is kept as its own undo; a failure walks them back newest-first and names what it could not put back. A locked tree, a cross-device move and a destination directory already there all fail with git's reason and the branch put back.
- **Refused before any write**: `.wip`, `.frozen`, a run id in the name (naming the run and pointing at `orc.ai task cancel`); a ticket in `complete/`; a new id that could not be both a directory and a branch (leading dash, `HEAD` — via `safeTaskID`, which `task new` cannot reach but a rename can, since the new name always follows the reference); an id another live ticket already has, or any file standing at the target name; a ticket whose frontmatter id and file name disagree; a worktree directory already at `<git.worktreeDir>/<new id>`; and a ticket that is the whole of some other ticket's `depends-on` wait.
- **Logs keep the old id**: a rename moves the work, not the record of the runs that made it.

`depends-on` is asked **per ticket, not per reference** (`freedDependents` `:1590`, `dependenciesAfterRename` `:1671`): a live ticket currently held by the retired id is compared before and after against its *whole* unmet set, using the watcher's own helpers (`dependencyMatches`, `unmetIDs`, `finished`), and only an after-set that comes back empty refuses. So a second unfinished dependency, a pattern with another ticket behind it, or a reference that reaches the ticket under its new name all rename; only a wait that would truly end refuses, naming each waiter and the exact references to repoint. Other tickets' frontmatter is never edited — that is a different command. The "after" mailbox is a temp directory holding only the one file the rename would leave behind, so the resolver, not a second spelling of its rules, answers the question.

### This round's fixes

- **Over-refusal gone.** The guard above replaced the per-reference version. Verified the new tests actually bite: rebuilt the old rule in a scratch copy of the tree and `a second unfinished dependency does not refuse`, `a pattern with another ticket behind it does not refuse` and `a reference that first matches the new name does not refuse` all FAIL there and PASS here.
- **Usage moved** out of the shared `taskUsage` into a dedicated `taskRenameUsage` (`:158`), the shape `task remove` chose; `taskUsage` keeps a short entry and points at `orc.ai task rename -h`, which now prints the long form once (`fs.Usage = taskRenameUsage`).
- **`safeTaskID` doc** (`src/git.go:46`) now names `renameTask` as its third caller and says why the rename asks about a name it is minting rather than one it read.
- **`complete/` with several matches** no longer answers "no task matches" (untouched code path, folded in as agreed): one or many, the refusal names them and says rename does not touch a finished ticket's name. New subtest `two finished tickets name both`.
- **Top-level usage line** shortened to `rename a task`.

### Gates, from `src/`

`go build ./...` clean · `go vet ./...` clean · `gofmt -l .` silent · `go test ./...` ok (77s) · `go test -race ./...` ok (79s). Nothing needed `gofmt -w`, `go mod tidy` or `go get`; the tree took every write.

### Required tests, and where they are

| criterion | test |
|---|---|
| draft renamed, body byte-for-byte | `TestRenameADraftStaysADraft`, `TestRenameKeepsTheExtensionItHad` |
| blocked ticket with submissions | `TestRenameBlockedTicketKeepsEverySubmission` |
| invalid name | `TestRenameRefusesANameOutsideTheSet` (`fix_login`, `fix.login`, `fix/login`, `fix!`, empty) |
| taken id | `TestRenameRefusesATakenID` (other directory too), `TestRenameRefusesANameThatCouldNotBeABranchOrADirectory` |
| in flight | `TestRenameRefusesATaskInFlight` (run-stamped name, `.wip`, `.frozen`) |
| branch and/or worktree | `TestRenameATicketThatHasRun` (both, branch only, worktree only) |
| unmovable worktree | `TestRenameRefusesAWorktreeGitWillNotMove` (locked; branch back, ticket intact) |
| resolver zero and two | `TestRenameAReferenceThatMatchesNothingOrTwo` |
| failure restores the branch | `TestRenamePutsTheBranchBackWhenTheFileRenameFails`, `TestRenameLeavesEverythingWhenTheTicketCannotBeWritten` |
| other | `TestRenameAQueuedTicketInActive`, `TestRenameRefusesAFileWhoseTwoIdsDisagree`, `TestRenameRefusesATicketAnotherOneWaitsOn` (7 subtests), `TestRenameRefusesAWorktreeDirectoryInTheWay`, `TestRenameRefusesAWorktreeWithNoRepository`, `TestRenameATicketInCompleteIsOutOfScope` (2), `TestSetTaskIDHandsBackWhatItReplaced` |

Git is real in these tests — `gitRepo`, `worktreeFor`, `commitIn`, git's own refusals — and the environment is the suite's own (`gitEnv`, `TestMain` unsets the three), not the container's.

End-to-end with the built binary against a scratch mailbox and repo: two-dependency waiter keeps waiting after one rename and the rename lands; renaming the last one refuses naming the waiter and the reference; `dep-*` over two tickets renames and over one refuses; branch and worktree move together with git's registration following (`git worktree list`, `rev-parse --abbrev-ref HEAD` agree) while `agent.logDir/<old id>` stays put; locked tree refused with git's reason and nothing renamed; ambiguous `dup-*` lists both ids; `bad name` exits 2; two `shipped-*` tickets in `complete/` are both named in the refusal; `rename -h` prints its own usage once.

### Not finished, and why

- **The top-level usage column.** `  orc.ai task rename <ref> <name>` is 33 columns against the block's 30, so no description length aligns it — `task send` is already 1 over and `approve` 2. Shortening the description to `rename a task` is all that a rename-only change can do; reflowing the whole block touches eleven lines of other commands' text, which is out of scope.
- **Taken ids cover `blocked/` and `active/` only**, per the resolver scope. A rename can therefore mint an id a ticket in `complete/` already has. Documented as such in `taskRenameUsage` ("either live directory") rather than silently widened; `complete/` is this command's out-of-scope directory.
- **Log directory is not moved.** Deliberate and documented; the runs recorded there happened under the old name. Consequence: `status` shows no logs for a renamed ticket that ran.
- **Frontmatter is re-encoded by the same encoder `task send` uses**, so a comment inside the header or a key the header does not model does not survive; a file with no frontmatter gains the lines it was missing. The body never changes. Documented in `taskRenameUsage`.
- **Two undo closures are unreachable in a test**: the publish (`os.Rename` within one directory onto a name checked empty before the first write) and, behind it, the id-rewrite restore. The byte-for-byte restore it writes from is tested on the helper instead (`TestSetTaskIDHandsBackWhatItReplaced`), and both closures say so where they are.
- **A bare id whose only file is run-stamped** (`<id>.<run>.md.wip` in `active/`) resolves to nothing, so it is refused as "no task matches" rather than as in flight; naming the file in full gets the in-flight refusal with the run id. That is the shared resolver's rule, and renaming is refused either way.

---

# review - e83d65cf6f4f

# Review: `orc.ai task rename <ref> <new name>` (`rename-a-task-21fcffb0`)

**Verdict: take it.** Every acceptance criterion holds, the four gates are green, the scope is clean, and the style matches the house. One real finding in the `depends-on` guard's *allowed* direction (a rename can close a cycle, which the usage text says cannot happen) — worth a one-sentence doc fix plus either a cheap refusal or a subtest, not worth a block. Two things belong on their own tickets.

## What I ran

`/work` is mounted `ro`, so nothing there changed: `git status --porcelain` at the end is the same four entries it was at the start (`M src/cmd_task.go`, `M src/git.go`, `M src/main.go`, `?? src/cmd_task_rename_test.go`), and no scratch file was written anywhere under `/work`. Builds, tests and the manual runs were done on a copy at `/tmp/rev` with the binary at `/tmp/orcai`.

- `gofmt -l .` — silent
- `go build ./...` — ok
- `go vet ./...` — ok
- `go test -count=1 ./...` — ok (77s, all three packages), run with the container's ambient `GIT_DIR`/`GIT_WORK_TREE` still in the environment, as AGENTS.md wants
- `go test -count=1 -race ./...` — ok; `-race -run TestRename` re-run green at the end
- `go test -count=3 -run "TestRename|TestSetTaskID|TestTaskRename"` — ok, no flakes
- Manual end-to-end against the built binary: draft rename, blocked ticket with submissions, taken id, in-flight `.wip`, bad names, missing/extra args, unresolvable and ambiguous refs, tickets in `complete/` (one and several matches), branch+worktree over a real git repo, locked worktree, dependency scenarios, ambient-`GIT_DIR` run

Diff: +700/-14 across the three modified files (git.go is a doc-comment change on `safeTaskID` only; main.go is one usage line) plus 1196 new lines of tests, 19 test functions.

## Acceptance criteria, one by one

| Criterion | Verdict | How I checked |
|---|---|---|
| File renamed, `id:` matches the new name, body and every `# <agent> - <run id>` submission move untouched | pass | `TestRenameBlockedTicketKeepsEverySubmission`; my run on a ticket with two submissions — body byte-identical, `id:` rewritten. Note the *frontmatter* is re-encoded (see Note 3) |
| The `-<8 hex>` tail is kept | pass | Every run: `dep-one-11111111` → `other-x-11111111`. `TestRenameADraftStaysADraft`, `TestRenameKeepsTheExtensionItHad` |
| New name through the `task new` rule, the bad character named, never repaired | pass | `TestRenameRefusesANameOutsideTheSet` (space, `.`, `/`, `!`, empty). `orc.ai task rename -config cfg.yaml x 'fix login'` → exit 2, names the space; `renameTask` refuses the same name at exit 1 |
| A taken new id is refused before anything is written | pass | `TestRenameRefusesATakenID` proves it with the branch — the first write — untouched, in the same directory and one directory over. Code order confirms: `task.Resolve` + `os.Stat(target)` both precede the first `git branch -m` (cmd_task.go:1310-1330) |
| A `.draft` renames and stays a draft | pass | `TestRenameADraftStaysADraft`; my run kept `.md.draft` and stayed in `blocked/` |
| A task in flight is refused | pass | `TestRenameRefusesATaskInFlight` over `.wip`, `.frozen` and a run id in the name; refusal names the run and points at `task cancel` |
| A ticket that has run takes branch and worktree with it | pass | `TestRenameATicketThatHasRun` (both / branch only / worktree only) and my own `git worktree add` scenario: branch renamed, `git worktree list` shows the new path, file renamed |
| `<ref>` full id or `*` pattern across blocked and active; bare prefix matches nothing; multi-match refused with the ids listed | pass | `TestRenameAReferenceThatMatchesNothingOrTwo`; my runs printed both matched ids, one per line |
| Steps undoable, failure unwinds and says so: branch, worktree, `id:`, file last | pass | Order in code is branch → worktree → freeze → `setTaskID` → `unfreeze`, each pushed onto an undo stack (cmd_task.go:1400-1478). `TestRenamePutsTheBranchBackWhenTheFileRenameFails`, `TestRenameLeavesEverythingWhenTheTicketCannotBeWritten` (ran here, not skipped — this container is uid 1000) |
| A worktree git will not move is a failure, with git's reason | pass | `TestRenameRefusesAWorktreeGitWillNotMove`; my locked-worktree run reproduced it and left everything in place |
| `complete/` out of scope | pass | `TestRenameATicketInCompleteIsOutOfScope`; a `complete/`-only ref gets "…is in complete/: a finished ticket's name is part of its history…" rather than "no task matches" |
| Tests cover the nine listed cases | pass | All nine mapped above. Also covered beyond the list: name already in use by itself, `safeTaskID` names (`-x`, `HEAD`), worktree destination already standing, worktree with no repository, frontmatter/name id disagreement, queued ticket in `active/` |

## Findings

### 1. A rename can close a `depends-on` loop, and the usage says that cannot happen (minor, real)

`src/cmd_task.go:217-219`, in `taskRenameUsage`:

> The other direction is allowed: a rename can make a pattern pick up one more ticket than it matched before, which **only ever makes something wait longer**.

It can also make tickets unclaimable. `freedDependents` (cmd_task.go:1590) only asks tickets that are held by `oldID` today, and `dependenciesAfterRename` (cmd_task.go:1671) only compares each such ticket's unmet set. Nothing re-checks the *renamed* ticket's own references, or the graph as a whole, after the substitution.

Reproduced against the built binary and again through `renameTask` in a scratch copy:

- `xa-11111111` `depends-on: [p-*]` (matches nothing today)
- `za-22222222` `depends-on: [xa-11111111, other-3c3c3c3c]` (two unfinished deps, so the guard does not refuse)
- `orc.ai task rename za-22222222 p-zed` → **exit 0**

Afterwards `dependencyGate` errors for both tickets: `dependency cycle: xa-11111111 -> p-zed-22222222 -> xa-11111111`. mailbox.go:280-289 turns a gate error into "log and move back to blocked", so neither is ever claimable. `status` does not show an error — it shows both as `waiting`, on each other. The same rename with the pattern on the ticket's own frontmatter (`zz-1a1a1a1a` with `depends-on: [zx-*]`, renamed to `zx`) yields `waiting on zx-1a1a1a1a` — itself.

That last variant is a deliberate omission: the `freedDependents` doc (cmd_task.go:1585-1586) says "The ticket being renamed is not asked either, self-dependency included - the gate refuses that one on its own." So the code and the user-facing text disagree about what the allowed direction can do, and the two-ticket cycle is not mentioned anywhere.

Right looks like, in order of preference:
- fix the sentence at cmd_task.go:217-219 to say a rename can also close a `depends-on` loop, that the gate then refuses the tickets outright, and to re-check `status waiting` after any rename that lands a name inside a pattern someone references; and
- if a refusal is wanted, the cheap version is already half-built: the probe directory exists (cmd_task.go:1638-1648), so resolving the renamed ticket's own references against `{probe, blocked, active}` and refusing when the new id answers to one of them covers self-loops in a few lines; a full check is `dependencyLoop`'s walk over the same substituted mailbox;
- and a subtest either way — `TestRenameRefusesATicketAnotherOneWaitsOn` has seven subtests, none of which puts a pattern in play on the *renamed* ticket's own frontmatter.

Not a block: no acceptance criterion mentions `depends-on`, the guard is extra, nothing starts work that should wait, and the failure is loud in the watcher log rather than silent.

### 2. `git()` inherits the environment, so rename asks two git questions of two different repositories (pre-existing, own ticket)

`git()` in src/git.go sets `Cmd.Dir` via `-C` but never sets `Cmd.Env`. With `GIT_DIR=/tmp/other/.git GIT_WORK_TREE=/tmp/other` in the environment (the agent container exports these, and any `orc.ai` run from inside another repository's worktree hits it), `branchExists(repo, id)` asks the *configured* repo and answers "no branch", while `git worktree move` is answered by the *ambient* one:

```
orc.ai task rename: the worktree at /tmp/e2e/wt/ran-thrice-1a4b3c4d was not moved to
/tmp/e2e/wt/ran-fourth-1a4b3c4d: git worktree move …: fatal: '…' is not a working tree
```

Exit 1, ticket and branch untouched, worktree where it was — it fails safe, and the reason is git's own. Pre-existing and shared with `remove`, `complete` and `worktreeFor`; the suite cannot catch it because `TestMain` unsets the three variables for the whole binary, which AGENTS.md asks for. Rename is just the first task command where the `-C` answer and the ambient answer can disagree inside one operation. Right looks like scrubbing `Cmd.Env` in `git()` (clear `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`) in its own ticket. Worth one line under "Not finished", which this submission does not have.

### 3. Notes and nits, in the order I'd fix them

- **Orphaned logs have no owner.** `taskRenameUsage` says the log directory keeps the old id and `status` shows no logs. It does not say `task remove <new id>` will not take them either: removal resolves the new id, and "a log directory that was never made is not an error", so `<logDir>/<old id>` survives every later command. One clause in that paragraph ("and `remove` will not take them away either") closes it. The scope choice itself is right.
- **A rename ends a `task watch` on the old id.** The follow matches on the id it resolved at start (cmd_watch.go:281-306), so it prints "left the queue without starting a run" and exits 4. Harmless and arguably correct, but it is something a rename touches and the usage's inventory does not list it.
- **Claim order moves.** `setTaskID` rewrites the header, so the file's mtime becomes now, and the mailbox claims oldest-mtime-first inside a priority band (mailbox.go:228-238, and `byClaimOrder` for status). A rename therefore bumps a ticket to the back of its band. Shared with every header rewrite (`send`, `approve`), so no change asked for — but it is a real effect of a command whose whole promise is "nothing else changes".
- **Duplicated in-flight predicate.** `notRenameable` (cmd_task.go:1504) and `inFlightRefusal` (cmd_task.go:1097) open with the identical three-condition test (`.wip`, `.frozen`, run id in name) and then diverge into different prose. Two refusals with genuinely different reasons is right; if a third command wants one, pull the predicate into a `nameBelongsToARun(path, exts) bool` and leave the prose per command.
- **`taskRenameUsage` is 96 lines against `taskRemoveUsage`'s 59**, and the `depends-on` refusal runs about 200 words inside it. The long-form-per-command pattern is the house's, and the redundancy with `taskUsage` is that pattern too; the depends-on bullet could lose a third of its length without losing a reason.
- **The exit-2 path has no test.** `taskRename`'s early `task.Slug` (cmd_task.go:1204) is the only rename behaviour with no test behind it — the suite has no CLI exit-code harness outside `cmd_complete_test.go`, so this matches house practice; I confirmed exit 2 by hand.
- **main.go:27** puts its description three columns past the block's column because `<ref> <name>` is long. That is already how `task send` and `approve` read, so leave it.
- Comment widths (up to 84 in git.go against the file's own 85) and the local `waiting` struct inside `freedDependents` are both within house bounds (`mailbox.go:179`, `workflow.go:488` do the same).

## What was already picked up and is now right

The per-ticket unmet-set rule (instead of probing one reference at a time) is correct — I checked the scenarios that broke the old rule: two unfinished dependencies with one renamed now renames, a pattern with another live ticket behind it renames, a pattern that still covers the new name renames, a pattern whose only other match is in `complete/` refuses, a lone pattern match renamed out of the pattern refuses. `safeTaskID` on the new id, the dedicated `taskRenameUsage`, the exit-code ordering in `taskUsage`, and the "a bad name is exit 2" sentence all landed. `removalRepo` → `taskRepo` is the right generalisation and both callers were updated.

---

# coder - 01bdd220ed8d

# `orc.ai task rename <ref> <new name>`

Implementation plus tests, tree left uncommitted. This turn closed the one real hole the last
review found — a rename could close a `depends-on` loop — and brought the usage text in line
with what the code now refuses.

## What the command does

`renameTask(cfg, ref, name)` (`src/cmd_task.go`) resolves `<ref>` with the shared resolver
(`resolveOne`/`task.Resolve`) across `blocked/` and `active/`, keeps the `-<8 hex>` tail, and
publishes `<new name>-<same hex><same extension>`, `.draft` included, so a draft stays a
draft. The frontmatter `id:` is rewritten in place; the body and every
`# <agent> - <run id>` submission move byte-for-byte. A ticket that has run takes its branch
(`git branch -m`) and its worktree (`git worktree move`) with it; no commit is rewritten.
Steps run branch → worktree → freeze → id rewrite → publish, each pushed with its undo, so a
failed step puts back what came before and the ticket that remains is the ticket that
arrived. Exit codes: 0 (new path on stdout), 1 (refused, or a step failed and was unwound),
2 (usage, including a name `task new` would refuse).

## This turn: a rename that would close a depends-on loop

The guard that existed asked only whether a rename *ends* another ticket's wait. It did not
ask the other half of the same question: a reference is a pattern, so a new name can land
inside one held by a ticket the renamed ticket waits on, and the loop that closes there makes
every ticket in it unclaimable through `dependencyGate`, with nothing in either file saying
why.

- `src/mailbox.go` — `depGraph` gained an optional `match func(ref string) []task.Match` and
  a `resolve` method that `out` now goes through, and the cycle walk moved out of
  `dependencyLoop` into `(*depGraph).loopFrom`. The watcher leaves `match` nil and behaves as
  before; no caller re-spells what a reference matches.
- `src/cmd_task.go` — `renameClosesLoop` walks the graph the mailbox *would* hold, from the
  new id. A ticket with no `depends-on` has no edge leaving the new id, so that common case
  returns without touching the graph; a loop already in the graph returns nil, because a
  rename that closed nothing is not this rename to refuse. `afterRenameMatcher` builds the
  after-picture — the mailbox plus a probe directory holding the one file the rename would
  leave behind, with the retired id dropped and the probe's match mapped back to the real
  path so the graph reads the ticket's actual `depends-on`. `prospectiveFile` is that probe,
  now shared with `freedDependents`.
- `renameTask` refuses before the first write, spelling the loop with the gate's own
  `loopError`.

Checked the new tests bite: with `renameClosesLoop` stubbed to `return nil, nil` in a scratch
copy, both refusal subtests fail ("a rename that closed a depends-on loop went ahead").

## Usage text

`taskRenameUsage` claimed the allowed direction "only ever makes something wait longer",
which stopped being true the moment loop-closing was possible. It now carries a bullet for the
loop refusal plus the two directions that stay allowed; the taken-id bullet says which
directories it asks about and that a name held in `complete/` is not caught; and two
paragraphs state effects the code has always had — the log directory keeps the old id (so
`task remove` will not take it either), and a `task watch` follows the id it resolved at the
start, so a rename ends a watch on a queued ticket at exit 3 and leaves one that had seen a
run to its own `-timeout` (exit 4), while the rewrite resets the mtime and so moves a queued
ticket to the back of its priority band. The dependency bullets, the header-rewrite paragraph
and the `taskUsage` entry were trimmed (rename's entry is 9 lines against remove's 11).

## Tests

`src/cmd_task_rename_test.go`, 20 functions. Added
`TestRenameRefusesANameThatWouldCloseADependsOnLoop`:

- a name a dependency's own pattern reaches (two-ticket cycle) — refused, both tickets
  byte-identical, no branch minted, both gates exactly as claimable as before;
- a name its own pattern reaches — refused with the gate's own "depends on itself";
- a name that only adds a waiter — allowed, and the waiter's gate then names the new id;
- a loop that is already there — allowed, and what the rename does to it is what a rename
  does to any reference: the line naming the retired id names nothing afterwards.

The other 19 cover the acceptance list: draft stays a draft, extension kept, submissions
preserved, name outside the set, taken id in either live directory, in flight (`.wip`,
`.frozen`, run-stamped name), `complete/` out of scope, queued ticket in `active/`, the two
ids disagreeing, a ticket that has run (branch, worktree, commit untouched), git refusing to
move a locked tree, a worktree directory already in the way, no repository behind a worktree,
the id rewrite failing and the file rename failing (both unwind the branch), `setTaskID`
handing back what it replaced, and a reference matching nothing or matching two.

## Gates

From `src/`: `gofmt -l .` (empty), `go build ./...`, `go vet ./...`, `go test ./...` and
`go test -race ./...` — all pass. CLI smoke-checked in a scratch mailbox: `task new
fix-thing`, then `task rename -config config.yaml 'fix-thing-*' fixed-thing` prints the new
draft path and exits 0 with the hex tail kept, the `id:` rewritten and the body untouched; a
name containing a space exits 2. Scratch test files used for the reproduction were removed;
`git status` shows only `src/cmd_task.go`, `src/git.go`, `src/mailbox.go`, `src/main.go` and
the new `src/cmd_task_rename_test.go`.

## Left as it is, on purpose

- **No exit-code test for the bad-name path.** `run()` returns 0 for the whole `task` subtree
  and `taskRename` calls `os.Exit` itself, so the `runCommand` harness in `main_test.go`
  cannot reach it; giving the `task` subcommands return codes is a refactor outside this
  ticket. The same check is covered through `renameTask`, which refuses the name with the same
  message.
- The log directory keeps the old id — a rename moves the work, not the record — now
  documented rather than silently orphaned.
- The taken-id check covers `blocked/` and `active/` only; `complete/` is outside what a
  rename resolves. Documented.
- The frontmatter is re-encoded by the same encoder `task send` uses, so header comments and
  unmodelled keys do not survive; body and submissions do. Documented.
- `mailboxDirs` order means a duplicate id in two live directories still resolves
  first-wins, as it does everywhere else in the codebase.

---

# review - c03370f52542

## Verdict: request changes

The command does what the ticket asks and does it well - the ordering, the undo stack, the in-flight and dependency guards, and the tests are all of a standard the rest of this codebase sets. One real defect and three small ones, the first of which is a wrong name minted silently, so I would not merge before it is fixed.

* **Blocker:** the `-<8 hex>` tail is kept whenever the old id contains a hyphen, not only when it ends in a hex tail, so a hand-dropped `fix-login.md` renamed to `sign-in` becomes `sign-in-login.md` (`src/cmd_task.go:1304`).
* **Should fix:** the new usage text promises `task watch` exits 4 after a rename; it only does that when `-timeout` was given - the default waits forever.
* **Worth a line each:** the branch destination is the one of the three destinations not pre-checked; a `.draft` waiter refuses a rename on a message that says the watcher could start work, which a draft cannot do until approved.
* **Out of scope, with a repro:** run from a shell carrying `GIT_DIR`/`GIT_WORK_TREE` - the agent container's own environment - `branchExists` answers for the wrong repository and the rename silently skips the branch it says it moved. Pre-existing in shape, shared with `task remove`; it deserves its own ticket.

Everything below is what I ran and what it said. `/work` is mounted `ro` and is byte-for-byte as it arrived: `git status --porcelain` lists the same five paths as when I started, and the newest mtime in `src/` is 09:21, hours before this session.

## Gates

From `src/`, ambient `GIT_DIR`/`GIT_WORK_TREE` left in place the way the container sets them:

| command | result |
| --- | --- |
| `gofmt -l .` | silent |
| `go build ./...` | ok |
| `go vet ./...` | ok |
| `go test -count=1 ./...` | ok (root 73.3s, `docker`, `task`) |
| `go test -count=1 -race ./...` | ok (root 72.5s) |
| `go test -count=2 -run 'TestRename\|TestSetTaskID' .` | ok, no flakes; 20 test functions, 48 cases |

The suite passes under the ambient git variables, which is the `AGENTS.md` requirement, and `TestMain` in `config_test.go:24` is what makes that true.

The tests bite, which I checked rather than assumed: stubbing `renameClosesLoop` to return nothing fails both loop subtests, and stubbing `freedDependents` fails `a ticket waiting on the id`. Nothing else in the suite noticed either stub, so those guards are covered by exactly the tests that claim them.

I also built the binary and drove it against a scratch mailbox and repository in `/tmp` - a real git repo, real branches, real worktrees.

## Acceptance criteria, in order

1. **File renamed, `id:` rewritten, body and `# <agent> - <run id>` lines untouched.** Met. A ticket carrying a `# coder - 0123456789ab` submission came across with the body byte-identical and only the `id:` line changed. The one thing inside the file that does change besides the id is the header itself: it comes back through `task.Encode`, so a comment inside the frontmatter or a key the struct does not model is dropped. That is disclosed in `taskRenameUsage`, and `TestSetTaskIDHandsBackWhatItReplaced` writes a header with both and asserts the undo hands back the original bytes, which is the right place to hold that line.
1. **Tail kept, extension kept, draft stays draft.** Met for minted ids, **broken for tail-less ones** - finding 1. Verified by hand: `fix-thing-1577acca.md.draft` → `fixed-thing-1577acca.md.draft`, tail and `.draft` both intact, `.task` files keep their extension.
1. **New name checked by `task new`'s rule, offending character named, never rewritten.** Met, and better than the ticket asked: `renameTask` calls the same `task.Slug` that `newTaskID` uses (`cmd_task.go:1290`), and `Slug` is a validator, not a rewriter, so there is no path where the name is quietly fixed. `task rename x "fix thing"` names the space; `fix.login` names the dot. The two extra refusals - a leading `-` and `HEAD`, both of which `Slug` lets through and both of which mint a ticket the pipeline will not run - are checked, tested and documented.
1. **Taken id refused before any write.** Met. Asked against both live directories, so a draft cannot mint the id of queued work and then move that work's branch under it. Hand-checked both sides, plus the same-name case, which is refused as "already named". The gap - an id held only by a ticket in `complete/` - is disclosed in the usage text and is the right call given rename resolves nothing there.
1. **Drafts rename normally.** Met.
1. **In-flight refused: `.wip`, `.frozen`, run-stamped.** Met for all three shapes; the `.wip` refusal names the run and points at `task cancel`, and I confirmed a pattern reference reaches the same refusal rather than a "no match".
1. **A ticket that has run moves the branch and the worktree.** Met, git-verified by hand: `git worktree list` shows the new path and not the old, `git branch --list` shows the new branch and not the old, `rev-parse` returns the same SHA, and `HEAD` inside the moved tree reads the new branch. No commit rewritten. Branch-only and worktree-only shapes are both handled, and both are tested.
1. **Reference resolution through the shared resolver, across `blocked/` and `active/`.** Met - `resolveOne` and nothing else. Hand-checked: no match gives the directories looked at plus the `*ref*` near-miss; a bare prefix matches nothing; `dup-*` over two tickets lists both ids and renames neither.
1. **Atomic, undone newest-first, branch then worktree then id then file.** Met. The ordering is the one that can be unwound, and the file leaves circulation frozen and arrives by a rename inside one directory, so there is no moment where a watcher can see a ticket whose name and id disagree. Three separate failures drive the unwind, including the read-only ticket that exercises the freeze's undo.
1. **A worktree git refuses to move is a failure.** Met. Hand-checked with a locked tree: git's own words, the branch put back, the ticket byte-identical, `git worktree list` unchanged.
1. **`complete/` out of scope.** Met, and the refusal is better than "no task matches": it names the ticket and the directory, and it lists every id when a pattern reaches several finished ones.
1. **The tests the ticket asked for.** All present. Beyond the list, the ones I would have asked for myself are there: the second unfinished dependency that must *not* refuse, the pattern with a sibling behind it that must not refuse, the pattern that first matches the new name and so only lengthens a wait, and the finished ticket's `depends-on` that must not refuse. That is the per-ticket-unmet-set reasoning from the last round, held down in both directions.

The two guards added since the last review are sound and I exercised both end to end. A rename whose new name lands inside a pattern held by a ticket four hops down its own dependency chain is refused with the whole cycle named (`p-zed-... -> aa-... -> bb-... -> cc-... -> p-zed-...`), and the equivalent harmless rename goes through. The rename that would *break* an existing loop - which releases the other ticket - is caught by the wait guard rather than the loop one, which is the right guard for it. `mailbox.go`'s `depGraph` hook is behaviour-preserving for the watcher: with `match` nil the walk makes the identical `task.Resolve(mailboxDirs...)` call it made before. The probe file the two guards reason about lives in `os.MkdirTemp`, never in a mailbox directory, so no watcher can claim a hypothetical ticket, and it is removed by `defer`.

## Finding 1: the tail is kept whenever there is a hyphen, not only when it is a hex tail

`src/cmd_task.go:1304`

    suffix := ""
    if i := strings.LastIndex(oldID, "-"); i >= 0 {
        suffix = oldID[i:]
    }
    newID := checked + suffix

Whatever follows the last hyphen is treated as the minted identity, with nothing asking whether it is eight hex characters. For every id `task new` minted that is right. For a ticket dropped into the mailbox by hand - which this change itself treats as a case worth naming - it is not:

    $ printf '---\nid: fix-login\n...' > blocked/fix-login.md
    $ orc.ai task rename fix-login sign-in
    /tmp/e2e/mb/blocked/sign-in-login.md

The person asked for `sign-in` and got the second word of the old name glued to the front of it. The `id:` line is rewritten to match, so the ticket stays self-consistent and claimable - nothing is lost - but the name is one nobody asked for and one nothing else in the mailbox would have produced. `old-12345` → `brand-new-12345` is the same code path and reads as accident rather than intent.

It contradicts both the usage text this change wrote (`cmd_task.go:172`: "The new file is `<new name>-<the same hex><the extension it had>`", and the same sentence in the shared `taskUsage` at :75) and the intent stated in the new test file at the `handwritten` case, which says a ticket with nothing to keep is renamed from the slug alone. That test picks a tail-less id with no hyphen at all, which is the only shape where the two agree, so it does not catch this.

Two lines and a case fix it: keep the field only when it is `-[0-9a-f]{8}`, otherwise mint from `checked` alone, and add the hyphenated tail-less ticket to the refusal-and-mint tests.

## Finding 2: `watch` exit 4 needs a `-timeout`

`src/cmd_task.go:246`

> a watch that had already seen a run waits out its own `-timeout` instead, exit 4

`cmd_watch.go:261` gates that exit on `w.timeout > 0`, and the flag's own help text at `:90` is "give up after this long (0 waits forever)". So the sentence is true only when `-timeout` was passed; the default watch after a rename sits there until something else ends it. Worth getting right in the paragraph whose whole job is telling a person what a rename does to the things outside the file: "waits out its own `-timeout`, exit 4, or waits forever when it was given none".

## Finding 3: the branch destination is the only destination not asked about first

The ticket destination is pre-checked twice (`:1345`, resolver plus stat), and the worktree destination once (`:1421`, because `git worktree move` walks inside a directory that exists). The branch destination is not: a `<newID>` branch left over from anything - including a rename that failed after its first step - is discovered by `git branch -m` at step one.

That is safe: the refusal is git's own reason plus "nothing else was renamed", and I confirmed by hand against a leftover branch that the ticket keeps its name and bytes. It is only an asymmetry in a command whose stated discipline is that every refusal comes before the first write, and a `rev-parse --verify refs/heads/<newID>` alongside the other two would keep git's failure out of the path entirely.

## Finding 4: a draft's wait, and the sentence that refuses it

`src/cmd_task.go:1375`

A `.draft` whose only unmet dependency is the id being retired refuses the rename. I think that is the right call - the wait becomes real the moment the ticket is approved, and this command cannot repoint it - but the message says "the watcher could start work meant to wait", and a draft cannot be claimed until somebody approves it. The advice in the same sentence is still exactly right. Soften the clause, or note in the message that the waiter is a draft.

## Out of scope, but you should know: `GIT_DIR` in the environment

`git.go:10` says these commands run on the host against the main checkout, and `-C` is how they aim. `-C` is not enough on its own: an inherited `GIT_DIR` wins over it. Repro, from a shell carrying `GIT_DIR`/`GIT_WORK_TREE` pointed at an unrelated repository - which is exactly what an agent container exports:

    $ orc.ai task rename dep-one-11111111 dep-three   # ticket has a branch, no worktree
    /tmp/e2e/mb/blocked/dep-three-11111111.md         # exit 0
    $ git -C repo branch --list                        # clean env
      dep-one-11111111                                 # still named for the retired id

`branchExists` (`:1408`) answered for the other repository, so the branch step was skipped without a word, while the ticket moved. Where a worktree *is* present the command fails at the move and unwinds, so the silent case is the branch-only one. `task remove` has the identical shape at `:1000`, and `worktreeFor` before it, so this is not something this change introduced. What this change adds is that its usage text now promises the branch moves, and remove at least says out loud when a branch survives. I would not hold the ticket for it. I would open one: pin the child in `gitRun` (`GIT_DIR=` and `GIT_WORK_TREE=` in `cmd.Env`) so every git question means the `-C` one, and cover the three callers in one test.

## Style

It reads like the file it is in. The refusals are one-sentence explanations with the cure named, which is how `carryOut` and `stateRefusal` talk; the undo stack is a `[]renameUndo` of closures with a `rewind` that says which step could not be undone rather than pretending otherwise; `taskRenameUsage` follows `task remove`'s precedent of a dedicated help entry with the shared `taskUsage` pointing at it; `notRenameable` repeats `inFlightRefusal`'s three predicates instead of bending remove's helper into serving two commands, which is the trade the last round agreed to; the local `waiting` struct in `freedDependents` is the house's way of carrying a pair. The `git.go` doc comment now names `renameTask` as the third caller of `safeTaskID` and says why the question points the other way there, which is the kind of edit that keeps that file readable in a year.

---

# coder - 2b14e319f8ee

# `orc.ai task rename <ref> <new name>` — the last review's findings, closed

Tree left uncommitted on `rename-a-task-21fcffb0`:

    M src/cmd_task.go        (+ the four fixes and their usage text; one new import, "regexp")
    M src/git.go             (doc comment only, unchanged this pass)
    M src/mailbox.go         (depGraph hook, unchanged this pass)
    M src/main.go            (one usage line, unchanged this pass)
    ?? src/cmd_task_rename_test.go   22 test functions

Nothing outside those five paths. `.wtest` was made to check the mount and removed; the
scratch mailbox, repository and binary were all under `/tmp`.

## What this pass changed

All four findings from the last review, in the order that review gave them.

**1. The blocker: only a minted tail is kept.** `src/cmd_task.go:1336` was
"everything after the last hyphen", so a hand-dropped `fix-login.md` renamed to `sign-in`
became `sign-in-login.md`. It is now

    newID := checked + mintedTail.FindString(oldID)

with `mintedTail` (`cmd_task.go:1266`) the regexp `-[0-9a-f]{8}$` — the four random bytes
in hex that `newTaskID` mints, anchored at the end of the old id, `FindString` returning
empty when there is no such tail. The extension and `.draft` still follow the id, so a
draft stays a draft either way. The var's doc says why the match is anchored rather than
taken from the last dash, and records the one case the two readings cannot be told apart:
a hand-written id that happens to end in eight lowercase hex characters is read as minted
and keeps its tail, because dropping a real identity is the worse of the two errors.
Uppercase is *not* a minted tail (`task new` uses `hex.EncodeToString`), so
`shipped-DEADBEEF` → `delivered`; that is pinned in a test so nobody reads it back as an
accident.

**2. The `task watch` sentence.** `taskRenameUsage` (`cmd_task.go:258-261`) now says a
watch that had seen a run "waits out its own `-timeout` and then exits 4, or waits forever
when it was given none, since that is what `-timeout 0` means". Checked against
`cmd_watch.go:261-264` (the timeout branch is gated on `w.timeout > 0`) and the exit-code
const block at `cmd_watch.go:30-37`; the flag default is 0 and its own help says "0 waits
forever". The exit-3 half of the sentence was already right.

**3. The branch destination is pre-checked.** `cmd_task.go:1450-1466`, next to the two git
questions the rename already asks: when there *is* a branch to move,
`branchExists(repo, newID)` is asked before the first write and a taken name is refused
with this command's own sentence instead of git's arriving mid-operation. Deliberate
asymmetry, commented and tested: with no branch to move nothing is renamed onto that name,
so a branch somebody else owns does not stop the file — and `worktreeFor` already handles a
ticket whose branch exists by checking it out, so the rename is not leaving a ticket that
cannot run. The comment on the branch step itself was rewritten; it used to claim the
taken-name case "costs nothing at that point", which is true of the damage and was never
true of the message.

**4. A draft waiter says so.** `renameWaiter` gained `draft`, set from the waiter's path in
`freedDependents`, and each waiter is now listed as `wait-two-22222222 (draft, depends-on:
dep-one-11111111)`. The clause that was false for a draft — "so the watcher could start
work meant to wait" — is now "so a ticket in active/ becomes claimable on the spot, and a
draft as soon as somebody approves it". Whether the guard refuses is unchanged: a draft
whose only unmet dependency is the retired id still refuses, which the last review agreed
is right (the wait becomes real at the approve and this command cannot repoint it).

**Usage text.** `taskRenameUsage` gained the tail-less paragraph and the branch bullet;
the `taskUsage` summary entry gained one clause about the tail-less id so the short form
does not contradict the long one.

## Tests

`src/cmd_task_rename_test.go`, 22 functions. New:

- `TestRenameKeepsOnlyTheTailTaskNewMinted` — six cases: minted tail kept; hand-dropped
  hyphen dropped (`fix-login` → `sign-in.md`); hand-dropped number dropped
  (`old-12345` → `brand-new.md`); no hyphen at all; a tail `task new` could not mint
  (`shipped-DEADBEEF`) dropped; a hand-dropped draft drops its name and keeps `.draft`.
  Each asserts the returned path, the frontmatter id, the old name gone, and
  `task.Plain` on the far end.
- `TestRenameRefusesABranchInTheWay` — two subtests. *The refusal*: a ticket with branch
  and worktree, a foreign branch sitting on the new id; asserts the error is this
  command's own ("nowhere to be renamed") and **not** git's (no `git branch` in it), the
  ticket byte-identical, the old branch still there on its original commit, the foreign
  branch unmoved, the worktree where it was, and `git worktree list` holding no path named
  for the new id. *The asymmetry*: with no branch of its own the same name in the
  repository does not refuse, the file renames, and the foreign branch is untouched.
- New subtest `a draft that waits on the id is named as a draft` inside
  `TestRenameRefusesATicketAnotherOneWaitsOn` — the wait asserted live with
  `dependencyGate` before the attempt and the draft asserted byte-identical and still a
  draft after; the error must name the waiter, the waited-on id, `draft`, and `depends-on`,
  and must **not** contain "the watcher could start".

I checked the three new behaviours bite, in scratch copies of `src/` with each fix reverted
in turn:

| reverted | result |
| --- | --- |
| `newID := checked + mintedTail.FindString(oldID)` → last-hyphen rule | 4 of the 6 tail subtests FAIL (`sign-in-login.md`, `brand-new-12345.md`, `delivered-DEADBEEF.md`, `sign-in-login.md.draft`); nothing else in the suite noticed |
| `if taken {` → `if false && taken {` | `the branch has somewhere else to go` FAILS, with git's `fatal: a branch named 'clash-two-1a4b3c4d' already exists` arriving where the pre-check belongs |
| the draft state and the softened clause | the draft subtest FAILS twice over: no "draft" in the message, and "the watcher could start" present |

## Gates, from `src/`

`gofmt -l .` silent · `go build ./...` · `go vet ./...` · `go test -count=1 ./...` ok
(root 74s, `docker`, `task`) · `go test -count=1 -race ./...` ok (root 76s) ·
`go test -count=3 -run 'TestRename|TestSetTaskID'` ok, no flakes. Run with the container's
ambient `GIT_DIR`/`GIT_WORK_TREE` left in place, as `AGENTS.md` asks. No `gofmt -w`,
`go mod tidy` or `go get`; `go.mod`/`go.sum` untouched.

## End to end with the built binary (scratch config, mailbox, repo, git 2.54)

Run with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` unset — see the note below.

- `fix-login.md` → `sign-in.md`, `id: sign-in`, exit 0. This is finding 1 fixed in the
  binary, not only in the test.
- `task new fix-backup` → `fix-backup-622fe749.md.draft`, renamed to
  `fix-spool-622fe749.md.draft`: tail and `.draft` intact, `id:` rewritten.
- A ticket with a branch and a worktree: `ran-once-1a4b3c4d` → `ran-twice-1a4b3c4d`,
  `git branch --list` shows only the new name, `git worktree list` shows
  `/tmp/e2e/wt/ran-twice-1a4b3c4d [ran-twice-1a4b3c4d]`, same sha, no leftovers.
- `ran-three-1a4b3c4d` already held by a branch: exit 1, "a branch named
  ran-three-1a4b3c4d already exists in /tmp/e2e/repo, so ran-twice-1a4b3c4d's branch has
  nowhere to be renamed to — delete the branch, or pick a name git has not already got";
  both branches unchanged, ticket file unchanged, worktree unmoved.
- A `.draft` whose only dependency is `dep-one-11111111`: exit 1, naming
  `wait-two-22222222 (draft, depends-on: dep-one-11111111)`; `status` reads `draft 1 /
  blocked 1` before and the same after.
- `task rename -h` prints rename's own long form; `bad name` exits 2 naming the space; a
  missing argument exits 2 with that usage.

## What the next agent needs to know

1. **The tail rule is "eight lowercase hex after the last dash", and that is a judgement
   call, made deliberately.** It is what `task new` mints; it keeps every real identity and
   stops inventing names. The two consequences are both in tests and both in the doc
   comments, so do not "tidy" one without the other: a hand-written `-deadbeef` is kept, a
   hand-written `-DEADBEEF` is dropped.
2. **The branch pre-check fires only when there is a branch to move.** A ticket with no
   branch renaming onto a name a branch holds is allowed and pinned as allowed
   (`with no branch of its own it does not refuse`). If someone widens it later, the reason
   it is not needed today is that `worktreeFor` checks out a branch that already exists
   rather than failing.
3. **`GIT_DIR` in the environment is still the real open problem, and it is not this
   ticket's.** Seen again this pass: the container exports `GIT_DIR=/repo.git/worktrees/`
   plus `rename-a-task-21fcffb0` and `GIT_WORK_TREE=/work`, and `git()` sets `Cmd.Dir` via
   `-C` but never `Cmd.Env`, so an inherited `GIT_DIR` wins and these git questions can be
   answered by a repository other than `cfg.Docker.WorkDir`. This pass added a third
   question to that set (`branchExists(repo, newID)`), aimed the same way the existing two
   are, so it is no worse than what it joins. Fix in `gitRun` by clearing `GIT_DIR`,
   `GIT_WORK_TREE` and `GIT_INDEX_FILE` in `Cmd.Env`, on its own ticket, covering `remove`,
   `complete` and `worktreeFor` in the same test. Any e2e driving of these CLIs must unset
   the three or it is testing the container's repository — which is what my runs did.
4. **Exit-code coverage for the bad-name path is still absent**, by the same reason as last
   pass: `run()` returns 0 for the whole `task` subtree and `taskRename` calls `os.Exit`
   itself, so the `runCommand` harness cannot reach it. Verified by hand (exit 2, twice —
   bad name and missing argument). Giving the task subcommands return codes is a refactor
   outside this ticket.
5. Unchanged and still deliberate: the log directory keeps the old id (and `task remove`
   will not take it either); the taken-id check covers `blocked/` and `active/` only, so an
   id held only by a ticket in `complete/` is not caught; the header is re-encoded by the
   same encoder `task send` uses, so a frontmatter comment or an unmodelled key does not
   survive while the body and every `# <agent> - <run id>` submission does. All four are
   stated in `taskRenameUsage`.
6. Two undo closures remain unreachable by test — the publish and, behind it, the id
   restore — because the publish is a rename within one directory onto a name checked empty
   before the first write. The byte-for-byte restore is tested on `setTaskID` instead, and
   both closures say so where they sit.

---

# review - 5586b0c64068

## Verdict

Taken as it stands. Every acceptance criterion in the ticket is met, the four gates pass, and the four findings from the last round are fixed and I confirmed each of them myself against a real git repository rather than only in the suite. Nothing I found is in the way of merging. What is left is one documented gap I would like turned into its own ticket, a couple of small robustness and style nits, and one stale claim in the task history that the next agent should not believe.

## What I ran, and where

`/work` is mounted read-only (`mount` says `ro`, and `touch /work/.wtest` fails), so I copied `src` to `/tmp/rev/src` and worked there. Nothing under `/work` was touched: `git status --porcelain` at the end is the same five entries it was at the start (`M src/cmd_task.go`, `M src/git.go`, `M src/mailbox.go`, `M src/main.go`, `?? src/cmd_task_rename_test.go`), no other path in the tree has an mtime from this session, and no formatter, autofixer or dependency command was run anywhere.

Gates, from `/tmp/rev/src`:

| gate | result |
| --- | --- |
| `gofmt -l .` | prints nothing |
| `go build ./...` | pass |
| `go vet ./...` | pass |
| `go test -count=1 ./...` | ok, root 74.9s, `docker` and `task` ok |
| `go test -count=1 -race ./...` | ok, root 76.6s |

The rename suite on its own: 22 test functions, 59 cases including subtests, 0 failures, 0 skips. The `0444` test is not skipped here (uid 1000), so the failure-after-the-freeze unwind really ran.

I also drove the built binary against a scratch config, a scratch mailbox and a real git repository with a real worktree, because the criteria are mostly about things a test fixture can describe wrongly. Eighteen scenarios: hand-dropped `fix-login` → `sign-in.md`; `ran-once-1a4b3c4d` → `ran-twice-1a4b3c4d`; `shipped-DEADBEEF` → `delivered`; a ticket with a branch and a worktree, both moved (`git worktree list` follows, branch shows checked-out); a branch standing at the destination, refused with the command's own sentence and the ticket byte-identical afterwards; a ticket with no branch renaming onto a name a branch holds, allowed, that branch's SHA unmoved; a draft waiter refused and named as a draft; a bad name exiting 2 naming the character; a missing argument exiting 2 with the usage; a bare id and the full `.wip` name both refused as in flight with the run id; a ticket with no `id:` line renamed and filled in; a ticket whose frontmatter id disagrees refused with `send`'s words and its bytes untouched; a ticket with no frontmatter at all gaining exactly `id`, `agent: ""` and `priority: 0` with its body intact; a self-rename refused ("is already named self-one"); and the two limitations below, confirmed rather than taken on faith.

## The criteria

**Resolver.** `renameTask` opens with `resolveOne([]string{blocked, active})`, the same call `complete`, `approve` and `cancel` make, so a ref means one thing. Nothing matches a bare prefix, a pattern matching two is refused listing both ids, and a live miss followed by a hit in `complete/` says so instead of pretending the ticket does not exist. Met.

**The tail.** `mintedTail = regexp.MustCompile("-[0-9a-f]{8}$")`, applied to the old id. This is the fix the last round asked for and it behaves: the hand-dropped half of a hyphenated name stays part of the name, a minted tail travels, and an uppercase eight is not minted so it is dropped. The rule and its one ambiguity are both stated in the usage rather than left to be discovered. Met.

**Extension, and a draft stays a draft.** The tail of the file name after the id is carried across verbatim, so `.md`, `.task` and `.md.draft` all keep what they were. Met, and pinned by two tests.

**Only the id line.** I checked the two files where this matters most: a blocked ticket carrying a `# coder - 0123456789ab` submission came out with the submission and every body line byte-for-byte, and only `id:` moved. A file with no frontmatter gains exactly what `taskUsage` says it gains. Met.

**Bad name, and an id that cannot be a branch or a directory.** `task.Slug` runs in the wrapper before anything else, so `fix login` exits 2 with `' '` named, matching how `task new` answers the same mistake; `safeTaskID` then refuses a leading dash, `HEAD`, a separator and the two dot names before the first write. I could not exercise the `os.Exit(2)` path from Go and neither can the suite: no test in this package calls any `task*` wrapper, because they exit rather than return, and `approve` is the only command whose code is tested precisely because it returns a code instead. That is a package-wide shape, not something this change should fix on its own, and the refusal itself is tested one level down at `renameTask`. Met.

**The refusals.** Taken id in either live directory, a target file of any kind standing there, in flight by `.wip`, `.frozen` or a run stamp, a ticket in `complete/`, a frontmatter id that disagrees with the name, a worktree directory in the way, a branch at the destination, a rename that would end somebody's whole wait, and a rename that would close a loop: all before the first write, all named. I confirmed a good half of them from the command line. Met.

**Branch and worktree.** `git branch -m` then `git worktree move`, only when they exist, and I watched both happen in a real repository with a commit in the tree. Met.

**Nothing left behind on failure.** Everything is computed first; the writes run branch, worktree, freeze, id line, publish, each pushed onto an undo stack unwound newest first. The forced failures in the suite are the real ones (a locked worktree from git, a frozen name already in the directory, a ticket its owner cannot write to), and the last of them is the one that drives the freeze's undo. Met.

**Tests cover what the ticket listed.** All nine, and more: the pre-state is asserted before each refusal (`dependencyGate` really holds the waiter, the loop really exists), the refused ticket is compared byte for byte, and each test checks that no phantom artifact appeared under the new name at git's end as well as the mailbox's.

## Two guards I went at hard, and found sound

The loop guard rests on a claim in its doc comment: a loop that was not there before must run through the new id. It holds. The new id is not taken, so no reference resolved to it before, so every gained edge points at it, so any new cycle contains it, so a walk from it finds one. The short-circuit for a ticket with no `depends-on` is safe for the same reason: a cycle through the new id needs an edge leaving it. The carve-out I expected to be the hole, a loop already in the graph, turns out only to fire when the walk from the *old* id already found a loop, which means the ticket being renamed was itself already unclaimable, so no ticket goes from claimable to unclaimable by being let through. I checked that reasoning against `dependencyGate`'s own behavior and against the subtest that pins it.

The release guard judges each waiter on its whole unmet set rather than one frontmatter line, which is what the criterion needs, and it answers "would this reference still find the ticket?" by putting the question to the resolver against a probe directory holding the one file the rename would leave. That is the right instinct: it does not re-spell what a pattern matches. The `depGraph.match` hook in `mailbox.go` is the smallest change that makes the existing walk ask about a mailbox that does not exist yet, and I checked the rewrite of `out` against the `dependencyMatches` iteration it replaced: both take every matched id regardless of the finished flag, so the watcher's graph is unchanged, and `dependencyMatches` is still what `status`, the gate and this guard all use.

The asymmetry in the branch check, destination asked about only when the ticket has a branch to move, is deliberate, tested on both sides, and I reproduced both. The accepted side leaves a ticket that will be cut on the existing branch at its next run, which is what `worktreeFor` already does for any ticket whose branch exists (git.go:251). I agree with the choice; I would only note that the usage text says the branch case is about "a ticket that has run", and the case that gets through is a ticket that ran and lost its worktree, which is rarer than the sentence implies.

## Worth doing later, none of it blocking this merge

1. **The log directory.** Verified, not inferred: after a rename the runs still live under `agent.logDir/<old id>`, and `task remove <new id>` does not take it either, so the litter survives the whole life of the ticket. The usage says all of this plainly, including "Clearing it is a hand job", which is the honest thing to do, but it is a real hole and it wants its own ticket: the branch and the tree move, and a directory of logs keyed by the same id is the one artifact left out.
2. **A name a finished ticket holds is not caught.** Also verified, also documented. The consequence is small but not zero: after such a rename two tickets answer to one id, and rename's own kind refusal for finished work ("so many are each in complete/") then has a second ticket of the same name to explain. One more `task.Resolve` against `complete/` beside the other two would close it if someone wants it closed.
3. **The header is re-encoded.** Confirmed: a `# comment` inside the frontmatter and a key the struct does not model (`my-own-key: keep me`) do not survive. This is the shared `task.Encode` that `send` and `approve` use, it is stated in the usage, and the undo does the right thing precisely because of it, writing the original bytes back rather than a re-encoded header. Worth knowing that rename is the command most likely to be pointed at a hand-written file, which is where a person's own keys are.
4. **git inherits the environment.** `gitRun` passes the environment through, so an ambient `GIT_DIR` or `GIT_WORK_TREE` redirects every question git is asked. I demonstrated a concrete consequence: with `GIT_DIR` pointed at an unrelated repository, rename answered that the configured repo had no branch for a ticket that does have one, renamed the ticket, and left the branch behind named for an id no ticket wears, with no refusal. Pre-existing and shared: `remove`, `complete` and `worktreeFor` all call `branchExists` the same way, so the fix belongs in `gitRun` for all of them in a ticket of its own, and folding it into this one would have been scope creep.
5. **`rewind` gives up at the first undo that fails.** The four steps are independent of each other (a git ref, a git move, a rename back, a write of saved bytes), so a failure in one does not make the others unsafe, and continuing with the rest while joining the messages would put back more of the ticket than the current early return does. Small, and only reachable when an undo itself fails.
6. **The fixtures duplicate `remove`'s.** `renameFixtures` and `ranTheWork` are near-copies of `removeFixtures` and `runRanTheWork`, about thirty lines, differing in whether a ticket is pre-written and whether a log directory is made. The project has already decided where a shared fixture belongs (commit d93cd23, "Consolidate the test fixtures into src/harness_test.go"), so lifting both, with the `writeTask` left to the caller, follows house practice. Everything else in the new file reuses the harness properly, including `assertStillThere` from remove's file.
7. **Comment width.** Four new comment lines in `cmd_task.go` are 87 and 88 columns where that file's own maximum is 86, and one new line in `mailbox.go` is 87. Three or four characters, and the only place in the diff where the prose shape drifts.
8. **A doubled tail.** `task rename x-1a2b3c4d x-1a2b3c4d` succeeds and produces `x-1a2b3c4d-1a2b3c4d.md`, because the guard is the correct general one, `newID == oldID`, and does not fire. It follows the documented rule and a second rename undoes it, so it is not wrong, but someone who types the whole current id instead of the name part expects "already named that" and gets a third name. A word in the usage or a refusal when the new name already ends in the tail would settle it.

## One claim in the history to disregard

The run at `d6a5cab99b0c` records that a bare id whose only file is run-stamped resolves to nothing and so is refused as "no task matches" rather than as in flight. It is not, and it was not: I ran exactly that, a plain id against `stamped-1a4b3c4d.0123456789ab.md.wip`, and got the in-flight refusal naming the run, because the resolver's `Stem` strips the run id and the `.wip`. The code and `TestRenameRefusesATaskInFlight` are right; only the note is wrong. Nothing currently in the tree repeats it.

## Style

Consistent with the rest of the codebase, and in the places where it deviates it deviates toward `remove`, which is the closest neighbour and did it first: the long usage constant with what-is-refused bullets, exit codes, and flags; `log.Fatal` for a config load failure, which is what five of the six other task wrappers do; the refusal sentences long and specific and the comment prose arguing why each check sits where it sits rather than what it does; the short one-line entry in `taskUsage` and in `main.go`'s summary, with the detail kept out of `task help` (60 lines) and `task rename -h` printing 117. `git.go` is documentation only, verified by filtering the diff for non-comment lines and getting nothing back: `renameTask` is named as the third caller of `safeTaskID` and the reason rename asks before it mints anything is explained. Scope is exactly the four modified files plus the new test file, nothing else in the tree moved, and I found no other surface that lists task subcommands and needed the new one added.

---

# commit - 0f727f425fb6

## Committed and on top of main: one commit, `804c9ec`

The work was uncommitted on `rename-a-task-21fcffb0` and the branch sat exactly on main's tip. It is now one commit on that tip, gates green on both sides of the rebase, tree clean, no rebase in progress.

### 1. What was staged

`git status --porcelain` at the start listed five paths and nothing else — no build output, no scratch, no editor leftovers:

```
 M src/cmd_task.go
 M src/git.go
 M src/mailbox.go
 M src/main.go
?? src/cmd_task_rename_test.go
```

All five are this task's work, and I checked that before staging rather than trusting the list: `main.go` is one line in the top-level usage summary, `git.go` is the `safeTaskID` doc comment naming its third caller, `mailbox.go` is the `depGraph` match hook plus the `dependencyLoop` → `loopFrom` extraction, `cmd_task.go` is the command and its helpers (its only deletions are `removalRepo`'s name and doc comment, which became `taskRepo`), and the test file is new. Staged by name, not with `git add -A`.

### 2. The commit

`804c9ec Add orc.ai task rename, which renames a task in place` — one commit, in the house's long form (what the command is, then a bullet per decision with its reasoning, then the `mailbox.go`/`taskRepo`/usage extractions, then the test count), the shape `Add orc.ai task remove` uses.

### 3. Gates on the commit as it stands, before anything moved

Run from `src/`, as `AGENTS.md` describes them, with the container's ambient `GIT_DIR`/`GIT_WORK_TREE` left in place (go1.26.10, git 2.54.0):

| gate | before the rebase | after the rebase |
| --- | --- | --- |
| `gofmt -l .` | prints nothing | prints nothing |
| `go build ./...` | ok | ok |
| `go vet ./...` | ok | ok |
| `go test -count=1 ./...` | ok — root 74.8s, `docker` 0.003s, `task` 0.009s | ok — root 74.8s, `docker` 0.003s, `task` 0.004s |

**Passed before, passed after.** Nothing to distinguish, nothing to fix.

`go build` printed a list of `go: downloading …` lines on the first run: the module cache in this container was cold, and `go.mod`/`go.sum` already covered every import, so nothing was resolved in a way that changed the tree. Both `go.mod` and `go.sum` are untouched, and no `gofmt -w`, `go mod tidy` or `go get` was run.

### 4. The rebase

`git rebase main` answered **"Current branch rename-a-task-21fcffb0 is up to date."** main had not moved: `main` was `9b8b7dc` before the rebase, is `9b8b7dc` after, and is HEAD's own parent. So there was nothing to replay onto anything, no conflict appeared, and the commit kept its sha — which is the strongest form of "the rebase broke nothing": the tree the second gate run measured is byte-for-byte the tree the first one measured, not merely a rebased lookalike.

The post-rebase gate run is therefore a confirmation rather than a diagnosis. I ran the four anyway rather than reasoning that it must pass.

### 5. Where I ended

```
$ git log --oneline -3
804c9ec Add orc.ai task rename, which renames a task in place
9b8b7dc Merge branch 'remove-a-task-1997cc5f'
21cc09e Add orc.ai task remove, which takes a task and its artifacts away

$ git merge-base --is-ancestor main HEAD   → main IS an ancestor of HEAD
$ git rev-list --count main..HEAD          → 1
$ git rev-parse main HEAD~1                → 9b8b7dc, 9b8b7dc   (same commit)
$ git status --porcelain                   → empty
```

One commit on top of main's tip, nothing else in between, working tree clean, no `.git/rebase-merge` or `.git/rebase-apply`, no `.orig`/`.rej`/`.bak` anywhere. `git diff --stat main..HEAD` is the five paths and nothing else: 2554 insertions, 67 deletions, of which 1563 lines are the new test file. Nothing was pushed, nothing was forced, no history that predates this run was rewritten.

### 6. What the next agent needs to know

The commit is the whole feature the five coder rounds and five review rounds converged on; the last review took it with no blocking findings. Two things are worth carrying forward, both outside this ticket and both recorded in its history rather than introduced by the commit:

- **`git()` inherits the environment, so its `-C` can be overruled.** `gitRun` never sets `Cmd.Env`, so an inherited `GIT_DIR`/`GIT_WORK_TREE` — which an agent container exports — answers git's questions from a different repository than `docker.workDir`. Rename is where it shows first because it asks three questions (`branchExists` twice, `worktree move` once) inside one operation and they can disagree; `remove`, `complete` and `worktreeFor` have the same shape. The suite cannot catch it, since `TestMain` unsets the three for the whole binary the way `AGENTS.md` requires. Agreed fix is clearing the three in `gitRun`, on its own ticket, covering all four callers in one test. Anything that drives these CLIs by hand must unset the three or it is testing the container's repository.
- **`<agent.logDir>/<old id>` is left behind by a rename, on purpose and now documented.** `status` shows no logs for a renamed ticket that ran, and `task remove <new id>` will not take the old directory either, so the litter outlives the ticket. Deliberate scope, stated in `taskRenameUsage`; it wants its own ticket if anyone wants it moved.

Also deliberately unchanged, each stated in `taskRenameUsage` so nobody reads it as an accident: the taken-id check covers `blocked/` and `active/` only, so a rename can mint an id a ticket in `complete/` already holds; the header is re-encoded by the same encoder `task send` uses, so a frontmatter comment or an unmodelled key does not survive while the body and every `# <agent> - <run id>` submission moves verbatim; and the bad-name exit-2 path has no test, because `taskRename` calls `os.Exit` and the `runCommand` harness cannot reach it — a package-wide shape, verified by hand, tested one level down at `renameTask`. Two undo closures (the publish and, behind it, the id restore) stay unreachable by test for the same reason the review accepted, and the byte-for-byte restore they depend on is tested on `setTaskID` instead.
