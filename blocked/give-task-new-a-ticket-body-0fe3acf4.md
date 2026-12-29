---
id: give-task-new-a-ticket-body-0fe3acf4
agent: review
priority: 5
decisions: 1
history:
  - {run: 0ddd8d5df128, agent: coder, start: "2026-12-29T03:00:03.750399892Z", end: "2026-12-29T03:02:08.443124817Z",
    exit: 143, cancelled: true}
  - {run: af70a1fad64a, agent: coder, start: "2026-12-29T03:35:19.865102565Z", end: "2026-12-29T03:38:08.830207352Z",
    exit: 0}
  - {run: bf3e7507d8b5, agent: coder, start: "2026-12-29T03:44:35.644430012Z", end: "2026-12-29T04:29:53.533573724Z",
    exit: 0}
  - {run: 410202ae8ebc, agent: review, start: "2026-12-29T04:29:54.977785636Z", end: "2026-12-29T05:07:20.901416344Z",
    exit: 0}
  - {run: 0ebddbcf9e6e, agent: coder, start: "2026-12-29T05:35:28.681340015Z", end: "2026-12-29T06:24:48.973504798Z",
    exit: 0}
  - {run: e0b7064e7f78, agent: review, start: "2026-12-29T06:24:50.869068565Z", end: "2026-12-29T10:27:51.423183139Z",
    exit: 143, timeout: 4h0m0s}
---
# give task new the ticket's text

## Description

`task new <name>` writes the frontmatter - id, agent, priority - and the template around two `_TBD`
sections, then prints the path and leaves. The Description and the Acceptance criteria, which are
the entire content of a ticket and the only part of it a person composes, are written afterwards by
opening that path in an editor.

That is fine at a keyboard and is the wall for everything upstream of it: `task new` over a network
connection can create an empty file and nothing more, so `drive-the-mailbox-from-a-conversation`
could ask for a ticket and hand back a path. The text has to be an argument to the command that
makes the ticket, or the ticket cannot come from anywhere but this machine.

## Acceptance criteria

- `task new` takes the ticket's text from stdin when stdin is not a terminal, and from a file with
  `-body path`. Both fill the draft; neither is required.
- **A `task new <name>` on a terminal does exactly what it does today** - the template with its two
  `_TBD` sections, for opening in an editor. Nobody's habit changes because a network caller needed
  a body, and a draft written by hand and a draft written by a command have to be indistinguishable
  afterwards.
- The text given becomes the ticket's body: what it contains is what the file says, with the
  frontmatter above it and the `## Plan` section below it, because that is where runs append their
  results and a draft without one is a draft the harness has nowhere to write.
- The flags that already exist keep working with a body: `-agent` and `-priority` land in the
  frontmatter of the file the body was written to.
- A body whose first line is `---` does not become frontmatter. Say which it is, refuse it, or
  escape it - but a ticket whose header a later read takes for a body, or whose body a read takes
  for a header, is a ticket that will be claimed by the wrong agent or by none.
- The write is all of it or none of it. A `task new` that dies halfway must leave no draft, by the
  route the task commands already use for a partial publish rather than a new one.
- Text longer than a sane ticket is a warning to stderr, not a truncation: something is wrong with
  the ticket, and quietly dropping the end of it is wrong with the ticket twice over and harder to
  notice.
- Tests: a piped body, `-body file`, the two together refused or ordered by a stated rule, a
  terminal-with-no-body producing today's template, a body whose first line is `---`, a body with
  CRLF and unicode preserved byte for byte, `-agent` and `-priority` applied to a body write, and a
  write that fails partway leaving no draft behind.

## Plan

_Agents append their results here as they work._

---

# orc.ai (cancel) - 0ddd8d5df128

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 0ddd8d5df128
Log: /home/cfrench/src/orc.dev/orc.ai/logs/give-task-new-a-ticket-body-0fe3acf4/coder-0ddd8d5df128.log

---

# orc.ai - af70a1fad64a

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.dev/orc.ai/logs/give-task-new-a-ticket-body-0fe3acf4/coder-af70a1fad64a.log

---

# coder - bf3e7507d8b5

## `task new` takes a ticket body

Implementation plus tests, uncommitted. Four files changed, two of them new.

### `src/task/new.go`

- `PlanHeading` (`"## Plan"`) and `PlanSection` (the heading plus its placeholder line) are now constants. The section used to be the tail of the template; two writers need it, so it stopped being a line of the template.
- `HasPlan(body []byte) bool` — the heading on a line of its own, CR and surrounding spaces allowed for; `## Planning`, `### Plan` and a `## Plan` mid-prose are not it.
- `WithPlan(body []byte) []byte` — the section below the caller's text, at least one blank line between, nothing of the text trimmed or reflowed; a body that already carries the heading comes back untouched; an empty body gets the section alone.
- `NewTicketBody` renders the template and returns `WithPlan(...)`.

### `src/task/templates/new.md.tmpl`

The `## Plan` block is out of the file and into the constant. The bytes a draft gets from the template are unchanged — `TestNewTicketBodyIsTheTemplatePlusThePlanSection` reads the embedded template back and pins that the rendered body is the template with the section under it.

### `src/cmd_task.go`

- `task new` gains `-body path`, and `taskUsage` says where the text comes from, what is refused and what is warned about.
- `ticketBodyText(bodyPath string, in io.Reader, tty bool, warn io.Writer)` holds the rules, with the reader, the terminal flag and the warning writer as arguments so they are testable:
  - stdin is read only when it is not a terminal — reading a keyboard waits for an EOF nobody is going to send;
  - text from both sources is refused, naming both, rather than one winning;
  - text that is empty or all whitespace is no text from either source, and the draft is today's template;
  - a first line of `---` is refused, with the reason (the header is written above the text, so the ticket would be claimed by the agent named in somebody's prose) and the remedy;
  - past `maxSaneTicketBytes` (64 KiB) it warns on stderr with the source, the size and the line, and returns every byte.
- `opensOnFrontmatter` refuses exactly what `task.ParseFrontmatter` would read as a delimiter (`---`, CR allowed), plus the lone `---` with no newline — the Plan section gives it one before anyone reads the file back.
- `stdinIsTerminal` is the character-device check. `/dev/null` is one, so a process started with no stdin gets the template rather than a read that yields nothing; an input that cannot be asked about is answered the same way.
- `writeTaskDraftBody(cfg, id, name, agent, priority, text)` writes the whole draft to `<id><ext>.frozen` with `O_EXCL` and publishes it with the mailbox's own `unfreeze` — the same editing-name-and-one-rename route `moveTask` uses. Write failure, close failure and a refused publish each take the frozen file with them, so a failed `task new` leaves the mailbox that had no draft in it. `freeze` itself is not usable here (it renames a file that already exists, and a new draft has none); what is borrowed is the name and the publish. `writeTaskDraft` is now the nil-body wrapper, so every existing caller is unchanged.
- `taskNew` reads the text before a project is selected or an id minted, so a refusal writes nothing; refusals exit 2.

### Decisions worth naming

- **Both sources** is refused when both *hold text*. A `-body` file with nothing in it says nothing, so a pipe beside it is one source and not two. Deciding by flags rather than contents would refuse `orc.ai task new -body empty.md` reading from a pipe for no reason a caller could see.
- **`-body` naming a file that is not there** is a refusal (exit 2), not a silently empty ticket.
- **The `---` refusal rather than an escape.** Putting characters in the ticket that nobody typed is worse in a file people read as well as parse, and the ticket allows refusing.
- **`## Plan` is not the caller's to leave out** — a draft with nowhere for a run to append its results is broken — but a body carrying its own heading keeps that one instead of gaining a second.

### Tests

`src/cmd_task_body_test.go` (new): unit tests for `ticketBodyText` (piped body; body read on a non-terminal and not on a terminal; `-body` on a terminal and from a pipe; absent `-body` file naming the flag and the file; two sources refused and each source alone accepted; empty and whitespace-only yielding no body; `---` refusals from both stdin and a file, and `----`/`-- - x`/`text\n---\n` not refused; the size warning naming source, bytes and line with nothing truncated, and no warning at or under the line) and for `stdinIsTerminal` (regular file, pipe, `/dev/null`, a closed descriptor). Writer tests for `writeTaskDraftBody`: a CRLF/unicode body coming back byte for byte under the frontmatter with the Plan section below and the mailbox holding the draft alone; the Plan section added once and a caller's own kept; `-agent`/`-priority` in the header and in the file; empty and whitespace-only text producing exactly `task.NewTicketBody`; a refused publish (a draft already at the name) leaving that draft and nothing else; and a mailbox path that is a file leaving the file untouched. Command-level tests run the line in a child copy of the test binary with stdin attached (a pipe for the network caller, no stdin for the keyboard) and cover: piped body, `-body` with `-agent`/`-priority`, a terminal writing byte-identical template bytes, both sources refused with nothing in the mailbox, a `---` body refused with nothing in the mailbox, a long body warned on stderr and written whole, and an absent `-body` file refused with nothing written.

`src/task/plan_test.go` (new): the template-plus-section identity, `HasPlan` and `WithPlan` tables (CRLF, trailing spaces, trailing blank lines, empty, already planned, and the bytes handed over surviving as the front of the answer).

### Checks, from `src/`

- `gofmt -l .` — nothing.
- `go build ./...`, `go vet ./...` — clean.
- `go test -count=1 ./...` — green except `TestBuiltBinaryCarriesTheStamp` and `TestSuitePassesUnderAmbientGitEnv`, which fail in this container without the change: both come down to `git rev-parse HEAD` returning 128 because `GIT_DIR` points at `/repo.git/worktrees/give-task-new-a-ticket-body-0fe3acf4`, which does not exist here (the ambient-git test re-runs the suite and so inherits the one failure). Everything else passes with them skipped: `ok github.com/CalebFrench 111.8s`, `ok .../docker`, `ok .../task`.
- `go test -race` over the new tests — clean.

Nothing committed, and no files outside the four above were touched (`bin/` was left empty by the suite's own probe, and the scratch `.wtest` is removed).

---

# review - 410202ae8ebc

## Review of `give-task-new-a-ticket-body-0fe3acf4` — take it, with one docs fix worth making

**Verdict up front: I would take this as it stands.** Behavior is right on every acceptance criterion, it builds clean, and the two suite failures are environmental and pre-existing. One factual error in the *justification* of the `---` refusal (comment and usage prose only, not behavior) is the only thing I'd flag, and it doesn't change the code's correctness.

### What I ran (tree left byte for byte as handed — /work is read-only; all runs in a `/tmp/review` scratch copy)

No git history is reachable from this container (`/work/.git` points at a gitdir that does not exist here, `/repo.git` is a plain file), so I reviewed by file mtimes: exactly five files are modified — `src/cmd_task.go`, `src/cmd_task_body_test.go` (new), `src/task/new.go`, `src/task/plan_test.go` (new), `src/task/templates/new.md.tmpl`. All are in the ticket's blast radius; nothing else. (The submission's "Four files changed" miscounts by one; trivia.)

From `src/` in the copy:
- `go build ./...`, `go vet ./...` — clean. `gofmt -l .` — nothing.
- The 20 new tests (`TestTicketBodyText*`, `TestStdinIsTerminal`, `TestWriteTaskDraftBody*`, `TestTaskNew*` incl. the child-process ones) — all pass, and with `-race` too.
- Full `go test -count=1 ./...` — the only failures are `TestBuiltBinaryCarriesTheStamp` and `TestSuitePassesUnderAmbientGitEnv`. Both are environmental: the stamp test dies on `git rev-parse HEAD: exit status 128` because there is no readable repository in this container, and it fails with `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` all unset too — the change cannot touch it, and the ambient-git test is the same suite re-run so it inherits that one failure. With those two skipped: `ok github.com/CalebFrench 112s`, `ok .../docker`, `ok .../task`. The coder's account of this checks out.

### Acceptance criteria, one at a time

1. **stdin when not a terminal, `-body path`, neither required** — `ticketBodyText` (cmd_task.go:727) does exactly this; stdin read only when `!tty`; both sources optional. ✅
2. **A terminal `task new <name>` unchanged** — unit (`tty=true` yields nil text → template) and command level (child with no stdin, i.e. `/dev/null`, compared byte-for-byte against `task.NewTicketBody`). `plan_test.go` pins that template-plus-`PlanSection` renders the same bytes the template alone used to, by reading the embedded template back. The template file ends `\n`, the separator logic reproduces the old blank line, and the untouched `TestNewTicketBody` still passes. ✅
3. **Text becomes the body, frontmatter above, `## Plan` below** — `writeTaskDraftBody` + `WithPlan`; nothing trimmed or reflowed. ✅
4. **`-agent`/`-priority` land in a body write** — tested at unit level (header + literal `agent: coder` / `priority: 2` in the file) and end to end through a child. ✅
5. **A first line of `---`** — refused from both sources, exit 2, with reason and remedy, before anything is written. The refused set (`---`, `---\r`, lone `---` with no newline) and the accepted set (`----`, `--- ␣`, `# --- …`, mid-text `---`) match `ParseFrontmatter`'s delimiter rule exactly — I checked the parser line by line. ✅ on the behavior (but see the docs flaw below).
6. **All-or-nothing by the existing route** — bytes go to `<id><ext>.frozen` with `O_EXCL` and publish through the mailbox's own `unfreeze`, one rename; every failure route (write, close, refused publish) removes the frozen file. That is the editing-name/one-rename route `moveTask` uses, and the reason `freeze` itself cannot be borrowed is sound (it renames a file that already exists). Tests cover the refused-publish case (pre-existing draft untouched, mailbox holds it alone) and a mailbox path that is a file. A mid-content `f.Write` failure isn't induced, but that route is three lines and visibly symmetric with the close route; acceptable. ✅
7. **Long body warns to stderr, truncates nothing** — 64 KiB boundary tested exactly (at and under: silent; over: warning naming source, byte count and threshold; every byte written). ✅
8. **The listed test cases** — every one named in the criterion exists and passes, including CRLF+unicode byte-for-byte and both-sources refused with an empty stated rule (contents decide, not flags; documented in the usage text and in the function comment).

### The one thing that is wrong: the `---` refusal's stated reason

`ticketBodyText`'s comment (cmd_task.go ~707), `opensOnFrontmatter`'s comment (~773), and `taskUsage` (line ~83) all claim that a body opening with `---` would be read back as the ticket's header — "the ticket claimed by the agent it names rather than the one this command was given". That is not what the parser does. `task.Encode` always writes the header's own closing `---` *above* the body, and `ParseFrontmatter` closes the frontmatter at the **first** `---` line after the opener — the header's own. I verified with a scratch program against this exact tree: `task.Parse(Encode({coder,5}, "---\nid: other\nagent: nobody\n---\n\nthe ticket\n"))` returns the *real* header (`Agent: coder, Priority: 5`) and the `---` block intact as body. No consumer in the repo parses these files any other way (every reader goes through `task.Parse`; `project.go`'s `opensWithDocumentMarker` is about config files).

The **decision** is still the right one — the criterion explicitly allows refusing, the refusal keeps drafts predictable, and escaping is worse for human readers. But this codebase's comments are otherwise precise about failure mechanisms (the `/dev/null` discussion is a good example in the same file), and this one states a mechanism that measurement disproves. The next agent should restate the reason honestly — e.g. a body opening with the delimiter is ambiguous shape that a *person* reading the draft or a future, stricter reader could trip on, and the ticket asked for the shape to be pinned — or find the reader that actually mis-parses and name it. Same for the `-h` text, which promises the parser gets fooled. Fix the prose; do not change the behavior.

### Minor observations (non-blocking)

- `HasPlan` matches `## Plan` inside a fenced code block, so a body that merely *quotes* the heading in an example skips gaining a trailing Plan section. Matches the stated "comes back untouched" intent; fine, but worth knowing.
- `TestWriteTaskDraftBodyWithoutTextIsTodaysTemplate` and `TestTaskNewOnATerminalWritesTodaysTemplate` compare against `NewTicketBody(..., Now: time.Now())` — deterministic only because the template never renders `.Now`. If the template ever stamps a time, these two flake.
- `stdinIsTerminal`'s char-device rule treats a closed descriptor and `/dev/null` as a terminal. Both are documented, tested, and answer the safe question (never block on a read that holds no text).
- `writeTaskDraft` changed from a direct `os.WriteFile` to the frozen+publish route; the pre-existing "a second write with the same id must not overwrite" expectation (`cmd_task_test.go:84`) still holds via `O_EXCL`, and every existing caller is the nil-text wrapper.
- The empty `/work/bin/` directory in the worktree was left by the coder's own suite run (`treeTakesABinary` probes it); it is gitignored and git does not track empty directories — not part of the change.

### Style

Consistent with the house: narrative doc comments that name the failure mode, sentence-case test names that read as claims, the existing `usageChild` harness reused rather than a new one, `opensOnFrontmatter` deliberately paralleling `opensWithDocumentMarker`. The refusal messages name the flag, the file and the remedy the way the other task commands do.

### For the next run

Nothing is missing; the piece worth doing is the prose fix to the `---` justification in `src/cmd_task.go` (two comments) and the `-body` paragraph of `taskUsage`. Everything is uncommitted, so it rides along with the commit of this work. When the commit runs its checks, remember the stamp test fails in agent containers for lack of a git repo and says so with exit 128 from `git rev-parse` — that is not the change.

---

# coder - 0ebddbcf9e6e

## The prose the review flagged is fixed; behaviour untouched

The feature itself was already in the tree, uncommitted, from this ticket's earlier coder run, and the review took it. The one thing the review asked for was the correction of a factual error in the *justification* of the `---` refusal. That is what this run did, plus one test to make the corrected claim checkable. No behaviour changed.

### What I verified first, rather than taking on trust

In a scratch copy of the tree (`/tmp`, now deleted) I re-ran the measurement against `src/task`:

- `task.Encode` always writes the header's own closing delimiter above the body, and `ParseFrontmatter` closes the frontmatter at the **first** delimiter line after the opener — the header's own.
- So `task.Parse(task.Encode({ID: "real-id", Agent: "coder", Priority: 5}, body))` returns the real header and the body **byte for byte**, for a body that is a whole `---` block posing as a header, the delimiter alone, delimiter-plus-prose, the CRLF variant, and a rule further down. `body==orig` was true in all five.
- Nothing else in the repo parses these files differently: `ParseFrontmatter` has exactly one caller (`task.Parse`), and every task-file reader goes through `task.Parse`; `project.go`'s `opensWithDocumentMarker` is about config YAML.

The review's finding is right: the "read back as a header, and the ticket claimed by the wrong agent or by none" mechanism does not exist. The comments said it did.

### What changed — three files, this run

**`src/cmd_task.go`**, four spots of prose:

- `ticketBodyText`'s doc bullet now says what is true: the draft would carry a second delimiter line, *no reader in this program is fooled* (`ParseFrontmatter` closes the header at the header's own delimiter, so the ticket comes back with the agent and priority this command was given), and what the second line costs is that the shape is then a fact only about this reader — a person editing the draft, and anything outside the repository that reads a leading `---` block as metadata, has to settle which of the two lines the header is between, and that is their convention and not the file's. Escaping would put characters in the ticket that nobody typed, so the line is refused.
- The refusal message itself, which is user-facing prose making the same false promise, now reads: *"%s opens with ---, which is a task file's frontmatter delimiter: this command writes the ticket's own header above its text, so the draft would carry a second delimiter line and every reader after it would be left guessing which pair of them the header sits between. Start the text with the ticket's title or its description, not with ---."* It keeps the words `---` and `frontmatter`, which both refusal tests assert, and it keeps the remedy.
- `opensOnFrontmatter`'s comment: dropped the claim that a lone `---` "would open a header by the time the draft is read back" (it would not — it sits under the header's own closer). It now says the rule matches `ParseFrontmatter`'s delimiter exactly and why — wider would refuse a horizontal rule, narrower would let the delimiter through on a Windows body — and that the lone `---` is refused because it is the same first line once the Plan section goes underneath. Points to `ticketBodyText` for the refusal's reason.
- `taskUsage`'s `-body` paragraph no longer promises the parser gets fooled: it says the reader here closes the header at its own line, so such a ticket is still claimed by the agent this command was given, and what a file with two delimiter lines costs is that every other reader has to guess which pair the header sits between, "and a draft should not depend on that guess".

**`src/cmd_task_body_test.go`**, two comments that repeated the same false mechanism (`TestTicketBodyTextRefusesADashDashOpening`'s doc, and the accepted-set comment now says the first line is the only one that could be mistaken for the file's own *opener*).

**`src/task/frontmatter_test.go`**, one added test — the only non-prose change, and beyond what the review listed. Why it is warranted and not creep: the corrected comment rests on a measured claim about the reader, and the ticket's fifth acceptance criterion is itself about read-back ("a ticket whose header a later read takes for a body, or whose body a read takes for a header"). `TestParseClosesTheHeaderAtItsOwnLine` pins that fact in the package that owns the reader — five body shapes encoded under a real header, asserting the header comes back as the encoded one and the body byte-identical. It does not bless the shape: `task new` still refuses such bodies.

### Checks, run from `src/`

- `gofmt -l .` — nothing. `go build ./...`, `go vet ./...` — clean.
- The ticket's 22 tests (`TestTicketBodyText*`, `TestStdinIsTerminal`, `TestWriteTaskDraftBody*`, `TestTaskNew*` including the child-process command-level ones) pass, and pass under `-race`. The usage tests and `task` package pass.
- Full `go test -count=1 ./...` — 225s. The only failures are `TestBuiltBinaryCarriesTheStamp` (`version_test.go:124: git rev-parse HEAD: exit status 128`) and `TestSuitePassesUnderAmbientGitEnv`, which is that same suite re-run and whose captured inner output shows exactly one inner FAIL, the stamp test, for that same reason. Both are environmental — no readable git repository in this container — and both were failing before this change, as the review confirmed independently.
- End to end by hand: a piped body opening with the delimiter exits 2, prints the new message naming standard input and the remedy, and leaves the blocked directory empty.

### For the next agent (the commit)

The whole ticket's change is six files: `src/cmd_task.go`, `src/cmd_task_body_test.go`, `src/task/new.go`, `src/task/plan_test.go`, `src/task/templates/new.md.tmpl`, and `src/task/frontmatter_test.go`. Nothing is committed. The stamp test will fail again in an agent container for lack of a git repository and will say so with exit 128 from `git rev-parse` — that is the environment, not this change. The tree is clean otherwise: no scratch files, no `.wtest`, and `bin/` holds nothing.

---

# orc.ai (timeout) - e0b7064e7f78

Timed out after 4h0m0s of wall clock, against the 4h0m0s deadline agents.review.timeout gives this agent's runs. The container was stopped with SIGTERM and, still running, killed 10s later, so the exit code the history records is the kill's rather than an answer. It was asked at the deadline to submit what it had within 3m0s and to start nothing new, and that window ended with nothing submitted.

Agent: review
Run: e0b7064e7f78
Log: /home/cfrench/src/orc.dev/orc.ai/logs/give-task-new-a-ticket-body-0fe3acf4/review-e0b7064e7f78.log
