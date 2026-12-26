---
id: drive-pi-over-rpc-so-a-dead-turn-can-be-resumed-dc3fc5e4
agent: commit
priority: 5
history:
  - {run: 34826442ce7d, agent: coder, start: "2026-11-08T03:46:30.446998486Z", end: "2026-11-08T04:30:36.723261818Z",
    exit: 0}
  - {run: ea5747c4ddd9, agent: coder, start: "2026-11-08T05:57:16.215691332Z", end: "2026-11-08T06:18:43.389402457Z",
    exit: 0}
  - {run: 8c29a9f6bbf5, agent: review, start: "2026-11-08T06:42:48.692121655Z", end: "2026-11-08T06:47:58.881623859Z",
    exit: 0}
  - {run: 5cdc56cf0524, agent: commit, start: "2026-11-08T07:08:31.423255658Z", end: "2026-11-08T07:09:47.258978569Z",
    exit: 0}
---
# run pi in rpc mode

## Description

A run is `pi --mode json -p <prompt>`: pi reads the prompt from stdin, prints a JSON event stream, and exits. One
prompt, one process, no way to talk to it again.

This ticket is only that transport swapped for `pi --mode rpc`, where pi is a long-lived subprocess driven over
JSONL - commands in on stdin, session events out on stdout. Nothing else changes: one prompt is sent, events are
read and rendered as they are today, and the run ends when the process ends.

The point is to have a supervisor that is already a client, so that talking to a run later is a matter of sending
another command rather than replacing the transport a second time.

No nudging, no resuming, no cancelling, no stall detection, and nothing that reacts to what the events say.

## Acceptance criteria

- The container runs `pi --mode rpc` rather than `--mode json -p`, with the same provider, model, `--no-session`,
  `--approve`, working directory, mounts, labels and environment it has today.
- The supervisor writes exactly one `prompt` command, framed as one JSON object terminated by LF and carrying an
  `id`, and reads stdout as JSONL: records split on LF only, never on Unicode line separators, with stdout drained
  continuously so pi's writes cannot block.
- The run log holds what it holds today - the same rendered events - so `render.go`, the log file and anything
  reading it do not change shape. If rpc's records differ from `--mode json`'s, the translation happens in one
  place and says so.
- A run ends when the process exits, exactly as now: that exit code is what the history records, the ticket goes
  back to `blocked/`, and the slot is released. No command other than the first `prompt` is ever sent.
- `SubmitResults` works unchanged: it is an MCP call from inside the container, not part of the transport.
- A prompt the protocol refuses is a failed run, not a silent success: the response is logged, and the failure is
  visible in the run log.
- A test drives a fake pi - a script speaking JSONL - through one normal run: it asserts a single `prompt` command
  was written with the expected shape, that records were parsed and rendered, and that the exit code reached the
  history.

## Plan

`runAgent` builds the spec and hands it to `docker.RunContainer` with the prompt on stdin; the transport change is
there. Stdin becomes the JSONL command stream, stdout is parsed as records rather than as the current event
stream, and `render.go` gets any translation at the point where it already turns events into text.

Writing the command is one line of JSON. The reading is where the care goes - backpressure, LF-only framing, and a
partial line held until its terminator arrives.

`--no-session` stays. A session that lives nowhere is fine here; resuming across a process death is the follow-up's
problem, not this one's.

## Notes

Deliberately narrow. The value is not in what this runs - it is that the supervisor stops being a one-shot caller.
Everything the follow-up wants needs a process that is still there to send to, and this is what makes that
possible.

Out of scope, and all of it in `supervise-the-turn-not-the-process`: sending a second message, resuming a dead
turn, detecting a stall, cancelling through the protocol, ending a run on `SubmitResults` rather than on process
exit, and treating exit-without-submission as a failure.

---

# human - edits

Run `34826442ce7d` ended the way several did tonight: exit 0, no submission, 490 KB of log and about forty minutes
of work. The work is on disk in this task's worktree and is worth continuing rather than repeating:

- `src/agent.go` changed, and it carries the rpc mode argument
- `src/docker/docker.go` changed
- `src/pievents.go` and `src/render.go` changed, 196 insertions between them, so the event records are being
  parsed and rendered for rpc rather than `--mode json`
- `src/agent_rpc_test.go` is new and untracked

The log shows it was doing the right thing before it stopped - driving `pi --mode rpc` by hand through a FIFO,
writing a `prompt` record, and waiting for `agent_settled` - so what is missing is the finish, not the design.

Pick the tree up as it is, make it build and pass, and submit. If something in it is wrong, say so in the results
and change it; do not start again from `main`.

---

# coder - ea5747c4ddd9

Picked up the tree from run 34826442ce7d exactly as the notes described (modified agent.go, docker/docker.go, pievents.go, render.go; new untracked agent_rpc_test.go; 196 insertions across the four). Verdict: the work was complete and correct. Nothing needed to be changed. I made zero edits; the run's missing piece was the finish, and the finish is: build, vet, and full suite all pass, and the transport was verified end to end against the real pi.

What I checked

- Build and suite: go build ./..., go vet ./..., go test ./... and go test -race ./... pass, repeatedly (10+ full-suite runs, several with -count=5). Every run inherited the ambient GIT_DIR/GIT_WORK_TREE that this container carries, so the suite was exercised under exactly the conditions AGENTS.md warns about; TestSuitePassesUnderAmbientGitEnv passes inside that.
- The two new tests pass: TestRunAgentDrivesPiOverRPC (one prompt command, expected shape, single LF-terminated line - a second command would land on a second line and fail the read - records parsed and rendered into the run log, exit code in history, ticket back in blocked, .wip gone) and TestRunAgentLogsAResjectedPrompt (refusal on the supervisor's stderr and in the run log, run still ends on process exit with history written).
- Protocol against pi's own docs (docs/rpc.md, rpc-commands.md, json.md of the installed pi): the prompt command {"id":...,"type":"prompt","message":...} + LF, the response record (id/command/success/error, data.disposition), the event names (agent_start, message_end, agent_end, agent_settled, tool_execution_end), LF-only framing ("split records only on LF... do not use a generic line reader that treats U+2028/U+2029 as boundaries"), continuous draining ("a client that stops reading can stall the process"), and "close the child's stdin to request an orderly shutdown" all match the implementation. The parser splits byte-wise on 0x0A via bufio.ReadBytes, which is exactly the LF-only rule; a partial line is held until its terminator or EOF.
- Live smoke test against the real pi in this container (llama.cpp model, same flags the spec builds): wrote one prompt command to a real pi --mode rpc --no-session --approve, drained stdout continuously, and saw the full lifecycle - response success/disposition started, agent_start, message_start/end (system, user echo, assistant), message_update, turn_start/end, agent_end, agent_settled - then closed stdin on agent_settled and pi exited 0 within ~20 ms. The user-prompt message_end is correctly ignored (non-assistant role), and the unhandled record types (message_update, turn_*, message_start) parse to nothing, so the run log keeps exactly the shape it had under --mode json.
- Acceptance criteria, one by one: same provider/model/--no-session/--approve/WorkDir/mounts/labels/env with --mode rpc and no -p (the Dockerfile's ENTRYPOINT is pi, so the Cmd is pi's argv); exactly one command sent (writeStdin copies spec.Stdin and nothing else); run ends on process exit, exit code to history, ticket to blocked, slot released via the unchanged defer; SubmitResults untouched; refusal visible; the fake-pi test covers the criterion.

Design review notes (all fine, listed so the follow-up has them)

- The renderer is the single place that knows where the stream is: it closes the stdin channel on Settled and on PromptRejected, and a deferred close covers the stream dying without either. In the docker path that half-close is the same CloseWrite the old one-shot path used, just deferred until the run is over; nil StdinClosed keeps the old close-when-written behavior.
- If pi ever answered a prompt with disposition "handled" (only extension commands or input handlers do that; a plain prompt in a fresh process is "started", or refused with success:false, which is handled), no agent_settled would come and the run would wait on process exit. Not reachable with a plain task prompt and no extensions, but the follow-up (supervise-the-turn-not-the-process) should know the lifecycle is "end on process exit" with stdin-close on settled as the orderly path.
- agent_settled's aborted field is parsed away deliberately ("nothing that reacts to what the events say").
- A non-prompt failing response (e.g. a parse response) would be logged as a prompt refusal; unreachable, since the only command ever sent is one well-formed prompt command.
- docker.go's deferred closer goroutine can close the attach connection concurrently with the client's own close on the way out; it is best-effort by construction, and there is no daemon in the agent container, so that path is only as tested as the old identical CloseWrite was.

What I found that is not part of this ticket: a pre-existing rare flake

- Once, under -race, TestDifferentAgentsRunSideBySide failed with git fatal: could not open '.git/worktrees/<id>/gitdir' for writing: No such file or directory. The mechanism is a race in worktreeFor (git.go, unchanged by this diff): when the mailbox starts two runs concurrently against one repository, run B's git worktree prune can execute inside run A's git worktree add window (registration directory created, gitdir file not yet written) and delete A's in-flight registration.
- I could not reproduce it on a clean baseline copy (the four modified files reverted, the new test removed): 0 failures in 30 group runs on baseline versus 1 in ~50 on the modified tree - not attributable to this diff; it lives in code the diff never touches.
- In production the failure mode is visible and self-healing: the run fails before it starts, git's reason goes to the log, the ticket goes back to blocked, and a retry succeeds because the branch already exists (worktree add without -b).
- Suggested fix for whoever owns it: a process-wide mutex around the branchExists-prune-add sequence in worktreeFor. I did not apply it: the ticket is deliberately narrow, the flake predates it, and changing production git code on a one-in-fifty observation is not a call to make inside this ticket.

State on disk and what the next run needs

- /work holds the four modified files plus untracked src/agent_rpc_test.go, building and passing; I committed nothing - this container's /repo.git is read-only, so the diff sits in the worktree exactly as the previous run left it, ready for the orchestrator to commit.
- The follow-up can build directly on this: the supervisor is now an rpc client of a long-lived pi; the run's one command is sent; stdin is held open until agent_settled (or a refusal) and the run still ends when the process exits. Sending a second command is a matter of writing another framed record to the still-open stdin stream - the transport change this ticket was about has already happened.

---

# review - 8c29a9f6bbf5

Transcribed by hand from `logs/drive-pi-over-rpc-so-a-dead-turn-can-be-resumed-dc3fc5e4/review-8c29a9f6bbf5.log`:
the review was written in full and never submitted, so this is its text, with the one line of three dashes it
contained removed so it cannot be read as a submission separator.

Looks good. The work is complete and correct. All acceptance criteria are met, the code builds, all tests pass
(including `-race` and `-count=3`), and the code follows the project's style.

## Acceptance criteria, one by one

1. **Container runs `pi --mode rpc`** - `Cmd` is `["--provider", agent.Provider, "--model", agent.Model, "--mode", "rpc", "--no-session", "--approve"]`. No `-p` flag. Same provider, model, `--no-session`, `--approve`, `WorkDir`, mounts, labels, and environment. ✅

2. **Exactly one `prompt` command, LF-framed, stdout drained continuously** - `promptCommand` produces `{"id":...,"type":"prompt","message":...}\n`. The parser uses `bufio.ReadBytes('\n')` which splits on byte `0x0A` only (LF), never on Unicode line/paragraph separators. Stdout is drained continuously by the render goroutine. ✅

3. **Run log holds the same shape** - `pievents.go` is the single translation point: `agent_settled` → `Settled{}`, `response` → `PromptRejected{}` (on failure) or `nil` (on success). The comment explicitly says "nothing downstream of this file knows rpc exists." `render.go` handles the two new event types and nothing else changes. ✅

4. **Run ends on process exit** - `defer submissions.release(run)` releases the slot. Exit code goes to history. Ticket moves to `blocked/`. Only one command is ever sent (`writeStdin` copies `spec.Stdin` once and returns). ✅

5. **`SubmitResults` unchanged** - no modifications to it. ✅

6. **Prompt refusal visible** - `PromptRejected` is logged to both `os.Stderr` and the run log file. The run still ends on process exit with history written. ✅

7. **Test drives a fake pi** - `TestRunAgentDrivesPiOverRPC` asserts: single `prompt` command with expected shape (one JSON object, LF-terminated, correct `id`/`type`/`message`), records parsed and rendered into the run log, exit code in history, ticket back in `blocked/`, `.wip` gone. `TestRunAgentLogsAResjectedPrompt` covers the refusal path. ✅

## Correctness

- `go build ./...` - passes
- `go vet ./...` - passes
- `go test ./...` - passes (3 consecutive runs, no failures)
- `go test -race ./...` - passes
- LF-only framing via `bufio.ReadBytes('\n')` - correct per the protocol spec
- `sync.Once` on `closeNow` - correct, prevents double-close
- Goroutine in `writeStdin` waits on either `closed` or `done` - correct; `defer close(stdinDone)` in `RunContainer` ensures the goroutine exits when the container is gone
- `defer closeNow()` in the render goroutine - correct safety net for stream ending without `agent_settled`
- `fakePi` test helper correctly mirrors the container transport: copies stdin, waits on `spec.StdinClosed`, then closes and waits

## Code style

- Comments are detailed and explanatory, matching the existing style throughout the codebase
- `runContainer` variable is a sensible test hook (dependency injection for the container runner)
- `pievents.go` correctly positions itself as the single translation point
- Test file follows the same patterns as existing tests (fixture, script, assertions)
- `PromptRejected.String()` handles the empty-error case gracefully

## No issues found

The work is complete and correct as-is. The pre-existing rare flake in `TestDifferentAgentsRunSideBySide` (git worktree race, noted by the previous reviewer) is unrelated to this diff and was correctly left unaddressed.

---

# commit - 5cdc56cf0524

Committed the rpc-transport work and brought the branch up to date with main. Nothing else was changed.

## What was done, in order

1. Stash: git stash push -u -m "task work" — captured the four modified files (src/agent.go, src/docker/docker.go, src/pievents.go, src/render.go) and the untracked src/agent_rpc_test.go.
2. Merge: git merge main was a clean fast-forward (d69f9b4 to 8251ccb); the branch had no commits of its own. Main's two commits touched only config.yaml (new) and src/prompt.go — files this task does not touch — so there was no overlap at all.
3. Stash pop: applied with zero conflicts; nothing dropped, nothing resolved.

## Checks (run from src/, after the merge, on the working tree that became the commit)

- go build ./... — passes (first run downloaded modules; go.mod/go.sum already covered everything)
- go vet ./... — passes
- gofmt -l . — empty, no files to reformat
- go test ./... — all packages pass (main 12.4s, docker, task)

The merge broke nothing, so there was nothing to fix.

## Commit

One commit on the branch, f8e1ec4, "Drive pi over rpc so a dead turn can be resumed later": the five files above, 499 insertions, 36 deletions. The message describes the transport change and notes the branch was fast-forwarded onto main first and the pop was clean. The working tree is now clean and the branch is main plus this one commit. No push, no force, no history rewrite.

Two environment notes for the next run:

- The container has no git identity configured; I committed with the same author/committer name and email every prior commit in this repository uses, set via GIT_* environment variables for that one commit, so no config files were written.
- The pre-existing rare flake in TestDifferentAgentsRunSideBySide (worktree-prune race in git.go, roughly one in fifty under -race, noted by the previous coder and confirmed unrelated to this diff) was left alone as agreed; it did not fire in this run's suite.

The follow-up ticket (supervise-the-turn-not-the-process) can build directly on this: the supervisor is an rpc client of a long-lived pi, the one prompt command is sent, stdin stays open until agent_settled or a refusal, and the run still ends on process exit. Writing a second framed JSONL record to the still-open stdin stream is all the transport now requires.
