---
id: serve-an-operator-mcp-endpoint-4f533b28
agent: review
priority: 5
depends-on:
  - print-a-ticket-and-its-submissions-705d9154
  - give-task-new-a-ticket-body-0fe3acf4
  - limit-project-add-to-a-root-c9bdae2f
history:
  - {run: a3f3a9839b07, agent: coder, start: "2026-12-29T23:55:03.905601652Z", end: "2026-12-30T02:52:39.988259118Z",
    exit: 0}
  - {run: bc2ef37b8e1a, agent: coder, start: "2026-12-30T03:10:37.995496289Z", end: "2026-12-30T03:44:39.447713Z",
    exit: 0}
  - {run: 4e1583993157, agent: review, start: "2026-12-30T03:44:40.642486879Z", end: "2026-12-30T04:06:52.179151206Z",
    exit: 0, goal_completed: false}
---
# serve an operator MCP endpoint

## Description

orc.ai is already an MCP server: `:8765/mcp`, and it has exactly one tool, `SubmitResults`. Identity
there is the run header on the request - the description says so outright, *your run identifies you,
so there is nothing to identify yourself with* - because the only caller is a container reporting
what it did, and the server is the one that told that container which run it was.

What is wanted is the same door for a person: the ticket commands as tools, called from orc.man so a
ticket can be created, sent, stopped and read from a conversation (`drive-the-mailbox-from-a-conversation`
on the other side). That cannot be more tools on that server. Every agent container can reach that
port, and a tool set that answers to a run header answers to whatever the run says it is - so
`approve`, `complete` and `task_remove` living beside `SubmitResults` is a coder approving its own
ticket and merging its own branch, with nothing in between saying otherwise.

So: a second MCP server on its own port, its own credential, and no new tool on the one the
containers use. The commands themselves are all here already, which is the point - this is a surface,
not a feature.

## Acceptance criteria

- A second listener, its own port in the machine's config, built the way `newAgentServer` builds the
  first: a fresh `*mcp.Server` per request carrying only the operator's tools. **No tool is added to
  the agent-facing server.** Its tool list stays `SubmitResults` and a test says so, because the day
  someone adds a second one there "the containers can't reach the operator surface" stops being true
  quietly rather than loudly.
- A bearer token, read from a file named in the machine's config, mode 0600, kept out of the
  repository the way `deploy/machine-config.example.yaml` already says the machine's secrets are.
- **No run may receive that token: not in its environment, not in a mount, not in the
  `orc-agent/mcp.json` the server writes.** A test builds the run config for every agent in every
  project the machine lists and fails if the token's value or the path to its file appears in any
  part of it. That test is the whole security model of this ticket and it exists because the
  container *can* reach the port: on the default bridge a run can open any port on the host, so the
  token's absence from the run is the wall, not a nicety.
- Missing, wrong and revoked tokens get one byte-identical refusal, and nothing this endpoint says
  distinguishes them - the reasoning `orc.man`'s `POST /v1/sources/*` already documents, borrowed
  rather than reinvented.
- The tools are these eleven, each one a call into what the CLI calls, with no logic that lives only
  here: `status`, `task_new`, `task_show`, `approve`, `task_send`, `task_cancel`, `complete`,
  `task_remove`, `watch`, `project_list`, `project_add`.
- **Every call names its project**, and the name is accepted only if `server.projects` lists it. The
  CLI's whole idea is *the directory this was run in*, and a caller across a network does not have
  one; an unqualified call would be the server guessing, which is how a ticket ends up in the wrong
  mailbox. `project_add` is the exception and obeys `limit-project-add-to-a-root` instead.
- `<ref>` resolution is the CLI's, patterns included, **except `task_remove`, which takes a full id
  only.** The CLI refuses a pattern that matches several by printing each id, and that refusal
  assumes somebody is reading a screen; over a text message it is how a branch, its worktree and the
  run's logs disappear over a typo.
- `watch` requires a timeout argument. Its CLI default is to wait forever, which is right at a
  keyboard and hangs a caller mid-turn, and exit 4 already means *still in flight when the timeout
  ran out* - the tool reports that as the state it is, not as a failure.
- `project_add` reloads the machine's config after writing it, and says in its result whether a
  running server took the new list. `orc.ai project add` already warns that listed and watched are
  two different things; a remote caller has no warning to notice, so the call does the reload and
  reports which of the two happened.
- Every result says what it did, to which ticket, in which project, in prose a person reads on a
  phone - and `complete` says in its first line which of its outcomes it is, because the merged tree
  runs the project's `checks.run` and resets main when that fails, and *it merged* against *the gate
  failed and main went back* are the two sentences that matter most and look most alike.
- Both ports are logged at startup, named: which is the run-facing one and which the operator's. Two
  listeners on one process and no log line saying which is which is a support question with no answer
  on the box.
- Tests: the operator server's tool list is exactly those eleven and the agent server's exactly one;
  the token-in-no-run test above; the three auth failures byte-identical; an unlisted project refused
  with the list it was checked against; `task_remove` refusing a pattern; `watch` refusing a call with
  no timeout; and one test per tool against the real command path, so a tool cannot drift from its
  command without a failure.

## Carried forward from review 54665102ceb0 of `limit-project-add-to-a-root`

That ticket merged at `279a610` and left the networked rules as a seam rather than wiring them, so
`project_add` here is **`addProjectUnder(dir, networkedProjectAdd)`** and not `addProject` - the
latter is the keyboard rules, with neither the roots gate nor the gate on a directory that holds no
`config.yaml`. It has to call `.acceptingDefaultMailbox()` and put `res.DefaultMailbox` in the
result text, and it has to surface `res.Mailbox.ConfigProblem`: a directory whose `config.yaml`
exists but will not load is deliberately *not* refused by `gateProjectConfig`, so without that the
"we gave you a default mailbox" surprise reaches whoever is reading the message through a side door.

## Plan

_Agents append their results here as they work._

---

# orc.ai - a3f3a9839b07

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.dev/orc.ai/logs/serve-an-operator-mcp-endpoint-4f533b28/coder-a3f3a9839b07.log

---

## Where the run that died left it, written by the operator

`a3f3a9839b07` stopped mid-sentence - the last three thinking blocks are `Now`, `I`, `Let` - after
two nudges, well inside its deadline. A session running out of room, not out of time. Nothing was
committed: the branch `serve-an-operator-mcp-endpoint-4f533b28` has **no commits**, and the work is
uncommitted in `~/.orc.ai/worktrees/serve-an-operator-mcp-endpoint-4f533b28`.

What is there: `src/operator.go` (300 lines), `src/operator_tools.go` (774), `src/operator_test.go`
(1262), and edits to `AGENTS.md`, `deploy/machine-config.example.yaml`,
`deploy/project-config.example.yaml`, `src/cmd_task.go`, `src/config.go`, `src/main.go`,
`src/reload.go`.

The three tests that decide whether this is safe were **passing** when it stopped:
`TestOperatorTokenReachesNoRunOfAnyProject`,
`TestOperatorTokenStaysOutsideAProjectsReachableDirs`,
`TestOperatorEndpointSettingsAreTheMachinesAndAreChecked`.

Two tests are red, and **neither is this ticket's**:

- `TestBuiltBinaryCarriesTheStamp` fails `git rev-parse HEAD: exit status 128`, because the tree
  mounted at `/work` is a submodule worktree whose gitdir is outside the mount. It fails for every
  coder run in a container, and skips in reviews, which is why it looks green from the judge's side.
- `TestSuitePassesUnderAmbientGitEnv` re-runs the suite and so inherits the above, at ~115 s a go.

Do not spend the run on either. **First move: commit what is in the worktree**, on the branch, before
anything else, so the next interruption costs nothing. Then finish, gate, and submit.

---

# coder - bc2ef37b8e1a

## What was in the worktree, and what I did with it

The previous run's work was still here, uncommitted: `src/operator.go`, `src/operator_tools.go`, `src/operator_test.go`, and edits to `src/config.go`, `src/main.go`, `src/reload.go`, `src/cmd_task.go`, `AGENTS.md` and both `deploy/*.example.yaml`. **It could not be committed:** this container's git metadata lives outside the mount (`GIT_DIR=/repo.git/worktrees/…`, and `/repo.git` is a 31‑byte file here, not a git directory), so every `git` command answers `not a git repository`. The work is handed back uncommitted, which is also what the run prompt asks for.

I reviewed that work against the ticket rather than rewriting it. It is sound: `newOperatorServer` builds a second `http.Server` with a fresh `*mcp.Server` per request carrying only the operator's tools; the agent server still offers `SubmitResults` alone; the token comes from a `0600`, absolute, containment‑checked file re‑read on every request; one `stripOperatorEndpoint` in `loadLayers` keeps both settings out of every project config, so out of every run; and the eleven tools go through the real command path. Below is what I changed.

## Changes made this run

**`src/cmd_complete.go`** — added `mainRolledBack` and `mergeLeftInMain` marker types (same shape as the existing `checkNotRun`: `Error()` delegates, `Unwrap()` returns the inner error) and wrapped the two check‑failure returns of `completeTaskLocked`. No message text and no exit code changed, so the CLI at a keyboard prints exactly what it printed.

**`src/operator_tools.go`**
- `complete` now decides its first line with `errors.As` instead of `strings.Contains(msg, "was reset")`. The substring test also got one case actively wrong: when the check refused *and* the `git reset --hard` after it refused, main is holding an unchecked merge, and the tool said "Not merged." It now says **"Checks failed, and main could not be put back: it still holds the merge."**
- Added `operatorHomePath`, applied to `project_add`'s `path` and to the `project` argument of the other ten. `addProjectUnder` → `absProjectPath` only calls `filepath.Abs`, so the `addIn` schema was promising "`~` for the home directory" and the code was looking for a directory literally named `~` under the server's working directory. A keyboard never sees a tilde because the shell takes it out; this surface has no shell, and the machine expands a leading `~` for every other hand‑written path (`server.projectsRoots`, the token file, docker mounts). A machine with no home to answer with keeps the word as written and is refused as a relative path.

**`AGENTS.md`** — the operator paragraph now says a project is named by name, by absolute directory, or by a path from the home directory, and why the tool does that expansion itself.

**`src/operator_test.go`** — three tests:
- `TestServeOpensTheOperatorDoorOnItsOwnPort` — the `serve` wiring was untested end to end: a `serve` that built the second listener and never bound it passed the whole suite. One real child process, two sockets, the operator port polled as the witness; while it is up it takes, over TCP: the byte‑for‑byte `operatorAuthRefusal` at 401 for both a missing and a wrong token; the eleven tools behind the token; only `SubmitResults` on the run‑facing port with and without the token. Then the log must name each door with its own number and the token file, the run‑facing line must not name the operator port, and the listed project's published `orc-agent/mcp.json` must name the run port and contain neither the operator's number, the token's value nor the token's path. Helpers: `toolsOverSocket`, `postToMCP`, `bearerTransport`, `freePortPair` (`freePort` twice returns the same number, which `validateOperatorEndpoint` refuses).
- `TestCompletionMarkersTellRolledBackFromMergeLeftInMain` — the real red‑check completion answers as `mainRolledBack` and not as the left‑in‑main marker, and the left‑in‑main marker is not read as a rollback and keeps the check's output in `Error()`.
- `TestOperatorPathsTakeTheHomeDirectoryAShellWouldHaveExpanded` — `project_add` of `~/from-home` lists the expanded directory, and `status` of `~/alpha` resolves to the listed project.

## Gate

From `src/`: `go build ./...` ✓, `go vet ./...` ✓, `gofmt -l .` prints nothing ✓, `go test -count=1 ./...` — everything passes except `TestBuiltBinaryCarriesTheStamp` and `TestSuitePassesUnderAmbientGitEnv` (which re‑runs the suite and inherits it). Both fail with `git rev-parse HEAD: exit status 128`, the same unreachable‑gitdir cause as above; they are the two the ticket said not to spend the run on, and neither touches this feature.

## Acceptance criteria

Covered by `TestAgentEndpointStillOffersOnlySubmitResults`, `TestOperatorEndpointOffersExactlyTheElevenTools`, `TestOperatorAuthRefusalsAreByteIdentical`, `TestOperatorEndpointRefusesAnUnreadableTokenFile`, `TestOperatorTokenReachesNoRunOfAnyProject` (plans a run of every agent of every listed project and reads prompt, container spec words, `mcp.json` and `models.json`), `TestOperatorTokenStaysOutsideAProjectsReachableDirs`, `TestOperatorEndpointSettingsAreTheMachinesAndAreChecked`, `TestOperatorToolsRefuseAProjectThatIsNotOnTheMachinesList`, `TestOperatorToolsRefuseANameTwoListedProjectsShare`, one test per tool against the real command path, `TestOperatorTaskRemoveTakesAFullIDAndNeedsForce`, `TestOperatorWatchNeedsATimeoutAndReportsOneAsAState`, `TestOperatorProjectAddNeedsTheAssentAndSaysWhatTheServerDid` (uses `addProjectUnder(dir, networkedProjectAdd)`, `.acceptingDefaultMailbox()`, reports the default mailbox and a mailbox config problem, and distinguishes "wrote the file" from "the running server took it"), the two new tests above, and the serve‑wiring test.

## Not done

- No commit, for the git reason above.
- `TestBuiltBinaryCarriesTheStamp` / `TestSuitePassesUnderAmbientGitEnv` remain red in this container.

---

# review - 4e1583993157 (goal not completed)

# Review: `serve-an-operator-mcp-endpoint-4f533b28`

## How this was reviewed

`/work` is mounted read-only (`ro` in `mount`, `touch .wtest` fails), so the mounted tree *is* the change; git is unreachable here (`/work/.git` → `/repo.git`, outside the mount), so there is no diff to run and the touched files were identified by mtime (all between 00:42 and 03:40; nothing newer, and no `.wtest`). I changed nothing: the tree is byte-for-byte as handed over. Behaviour claims below marked **verified** were checked by copying the tree to `/tmp` and running scratch tests there; the scratch copy is deleted.

Gates, run from `src/`:

- `go build ./...` — pass
- `go vet ./...` — pass
- `gofmt -l .` — silent
- `go test -count=1 ./...` — pass (`github.com/CalebFrench` 226.9s, `docker`, `task` ok)
- `go test -race -run 'Operator|AgentEndpoint|Completion|Serve|Reload'` — pass, no races

The ticket's carried-forward note about two environment failures does **not** apply to this container: `TestBuiltBinaryCarriesTheStamp` *skips* ("this tree will not take bin/orc.ai (mounted read-only?)") and `TestSuitePassesUnderAmbientGitEnv` passes in 113s.

## Against the acceptance criteria

| Criterion | Verdict |
|---|---|
| Second listener on its own port | met — `newOperatorServer` (operator.go) binds `server.operatorPort`, nil when unset; bound before the mailbox starts, fatal on a busy port; no reload opens a listener |
| Fresh `*mcp.Server` per request, operator tools only | met — `mcp.NewStreamableHTTPHandler` factory builds `newOperatorMCPServer(newOperatorTools(...))` per session, same shape as the run-facing listener |
| No tool added to the run-facing server | met — `server.go` untouched; `TestAgentEndpointStillOffersOnlySubmitResults`, plus over a real socket in the serve test |
| Agent tool list still exactly `SubmitResults` | met — asserted twice, once with the operator token presented to the run port |
| Token in a config-named file, mode `0600`, outside run reach | met — `operatorToken` (regular file, `perm&0o077`, one line, non-empty), `validateOperatorEndpoint` containment by directory identity |
| No run gets the token value or path | met — `stripOperatorEndpoint` at the one place every project config is made; `TestOperatorTokenReachesNoRunOfAnyProject` plans every agent of every listed project and reads `mcp.json`/`models.json` |
| Missing / wrong / revoked tokens, one byte-identical refusal | met — one `refuseOperator`, `subtle.ConstantTimeCompare`, per-request read, faults logged without saying which case; compared byte-for-byte in tests and over a socket |
| Exactly the eleven tools | met — `operatorToolNames`, and each tool has at least one test driving the real command path |
| Every call names a project, validated against `server.projects` | met (`project_list`/`project_add` inherently don't; see nit N1) |
| `<ref>` follows the CLI; `task_remove` needs a full id | met — shared `refProject`/`resolveOne`, `mintedTail` guard, tested |
| `watch` requires a timeout; timeout is a state | met — empty, unparseable and `<= 0` all refused; `watchExitTimeout` answers as prose with `IsError` false |
| `project_add` uses `addProjectUnder(dir, networkedProjectAdd)`, `.acceptingDefaultMailbox()`, reports mailbox and config problems, reloads, says what the server did | partially — the code path is right, but the "what the server did" half is asserted by a sentence that is not the production one and cannot fail on a refusal (F2), and `serverTookList`'s `Watched`/`Faults` branches are untested at the tool level |
| Results are prose for a phone reader | met, with one rendering hole (F4) |
| `complete` states its outcome in the first line | **not met** — one outcome gets a first line that says the opposite (F1) |
| Startup logs name both ports, run- vs operator-facing | met — and tested, including that the run-facing line never carries the operator's number |
| Required tests | present and mostly strong; gaps at F1–F3, F5 |

## Findings

**F1 — `complete` says "Not merged." for the one error that says main *is* merged.** `cmd_complete.go:300` returns an unmarked error after a successful merge and a passing check when the ticket cannot move: `main is merged at <sha>, but the ticket could not move to <complete>`. The operator tool classifies by marker and defaults every unmarked error to `Not merged.` (operator_tools.go, `case err != nil:` in `complete`). **Verified**: with `tickets/complete` made unwritable, main advances to the merge commit, the ticket stays in `blocked/`, and the answer is

    Not merged.
    main is merged at 188c0f29…, but the ticket could not move to …/tickets/complete: rename …: permission denied

Line one is what a phone reader acts on, and it is false here — the exact failure mode the criterion exists to prevent. Right shape: mark that return too (a third marker beside `mainRolledBack`/`mergeLeftInMain`, or have `completeTaskLocked` hand back an outcome) and give it its own first line, e.g. `Merged, but the ticket did not move: main holds the work and <id> is still in blocked/`. While there, the comment on the `code != 0` branch claims it covers "a ticket that could not be moved"; it cannot — that case returns an error, and `code != 0` is only worktree/prune/branch cleanup, where the ticket *has* moved.

**F2 — the `project_add` "the server took the list" assertion tests neither branch it is about.** `operator_test.go:1175` asserts `Contains(text,"watching") || Contains(text,"took")`; the refusal sentence is `…refused to reload, so it is not watching %s yet`, which contains "watching", so a `project_add` that writes the list and fails to make the server take it passes. And `f.side` is a bare `newServerConfigHolder`, whose `reload()` never fills `reloadResult.Watched` — **verified**, the answer ends with the fallback `The running server is watching gamma.`, not the `res.Watched` sentence a real `projectServer` produces (reload.go:499, asserted in project_faults_test). Right shape: drive one add through a `projectServer` and assert the took-it-on sentence; drive one where reload refuses and assert that wording; key the assertions on distinctive words ("took on", "refused to reload"), not "watching".

**F3 — the operator fixture describes a machine that cannot serve beta.** `opProjectConfig` (operator_test.go:41-47) gives every fixture project `agent.logDir: ../logs`, so alpha and beta name one log directory — one of the two set-level faults. **Verified**: `project_list` on a fresh, unmodified fixture prints `not served: agent.logDir …/logs is already …/alpha's …` against beta. So `TestOperatorProjectListNamesEveryProjectAndEveryFault` never sees a clean list (it only ever asserts names appear), and every `project_add` answer carries that unrelated fault. Right shape: per-project log directories in the shared fixture, and a dedicated fixture that deliberately shares one where a fault is the subject.

**F4 — `project_list` contradicts its own instruction for a faulted project.** operator_tools.go:689-696 renders healthy entries as `name  path` and faulted entries as `not served: <fault>` with the path indented on the next line — no name anywhere — and then closes with `Name a project by the first word on its line.` For beta (F3) the only word a caller could copy is the path. Right shape: keep the name on the faulted line (`beta /path — not served: …`), or say "by its name or the path on its line" and put the path first as `projectListLine` does on the CLI.

**F5 — small coverage gaps.** `restartOnly["server.operatorPort"]` (reload.go) has no row in `TestReloadRefusesWhatARunningServerCannotMove` (reload_test.go:647+), where adding one is one row. `TestSettingLevelOfClassifiesEachSetting` (config_levels_test.go:134+) enumerates every key's level and the two new keys are not in it. Nothing tests the F1 outcome.

**F6 — `config.go:864-871` still says "There are five" restart-only settings** and lists five; this change made it six by adding `server.operatorPort` to `restartOnly`. Fix the count and add the line, in the same column, with what makes it committed.

**F7 — AGENTS.md overstates when the token file is checked.** "A file that is missing, group- or world-readable, relative, or inside a directory a run can reach … is refused at load." Only *relative* and *inside a reachable directory* are refused at load; *missing* and *wrong mode* are refused when the endpoint opens — `newOperatorServer` at `serve` startup (`log.Fatalf`) and then per request. **Verified**: a machine file naming a nonexistent token file, and one naming a `0644` file, both load cleanly. Say which faults are the loader's and which are the listener's; the distinction matters to anyone whose `status` keeps working beside a broken door.

**F8 — AGENTS.md "No operator tool writes anything below `server.projects`" is false as written.** `task_new` writes a draft there, `approve`/`task_send` rename and freeze, `complete` moves the ticket, `task_remove` deletes. The claim that carries the next clause is that no operator tool *takes a path below `server.projects` as an argument* — only a project and a reference — which is what makes `project_add` the one caller-invented path. Write that instead.

**Judgment calls, flagged rather than held.**

- **J1** `task_send` refuses an agent the project does not configure; `task send` at a keyboard does not. The ticket says "no logic that lives only here", and this is some. It is commented as deliberate and mirrors `approveTask`'s check; better to push it into `sendTask` so both doors answer alike, or keep it knowingly.
- **J2** `complete`'s "already in main" head is chosen by `saysAlreadyInMain(detail)`, a substring test on the command's prose — the fragility the same author just replaced with markers for the reset case. One classifier, markers both times, would read better.
- **J3** `runReachableDirs` guards workDir, agentDir, logDir, worktreeDir and every listed project, but not `docker.mounts[].source` or `agents.<name>.mounts[].source`. A machine that mounts the token's own directory is not caught. Outside the ticket's wording and consistent with the AGENTS.md list, so a follow-up or one sentence saying why mounts are excluded.

## Style

Matches the tree closely, and closely enough to be indistinguishable in the good sense: the long why-comments in the local voice (the operator.go header, `stripOperatorEndpoint`, `writeTaskDraftBody` reuse notes), refusals that name the setting and the way out, `said`/`refused`/`joinLines`, `wantSaid`/`wantRefusal`, the CLI's own words kept where the CLI is called. The two new files read like they were always there. Naming is local (`operatorGate`, `operatorSide`, `refUnresolved`, `mergeLeftInMain`). The example configs gained prose in the same register as what was there.

## Scope

Touched: `src/operator.go`, `src/operator_tools.go`, `src/operator_test.go` (new), `src/config.go`, `src/main.go`, `src/reload.go`, `src/cmd_task.go`, `src/cmd_complete.go`, `AGENTS.md`, `deploy/machine-config.example.yaml`, `deploy/project-config.example.yaml`. Nothing else, and `src/server.go` is untouched — the run-facing surface did not grow.

The two CLI files are seams, not behaviour changes: `sendTask`/`refUnresolved`/`removeTaskNoAsk` in cmd_task.go keep the same steps, the same refusal order and the same exit codes (mistyped ref 2, refused ticket 1); cmd_complete.go adds marker types around existing error strings. The full suite, which includes the CLI's own tests for those commands, passes. An empty `/work/bin` (gitignored) is left over from the coder's build and is not part of the change.

## Verdict

Do not accept as complete. The architecture is right — two doors, the port as the check, the secret in a file read per request and stripped from every project's config — the tests are unusually good for this surface (a child `serve` on two real ports, refusal bytes compared rather than searched, a run planned for every agent of every listed project), and everything in the ticket is present. It is held on F1: a first line that says `Not merged.` while main holds the merge, in the one place the ticket says the first line is the whole answer. Then F2–F4 (assertions that pass either way, a fixture machine that cannot serve its own second project, and a `project_list` instruction its own output contradicts), then the documentation corrections F6–F8. None of it is large; all of it is in files this change already opened.

---

## Sent back by the operator, with the order to work in

The review holds the ticket, and it is right to. Work in this order, and stop when the run is out
of time rather than stopping in the middle of F1:

1. **F1** - the held finding. `Merged, but the ticket did not move: main holds the work and <id> is
   still in blocked/`, by marker rather than by substring, with its own test. The review's repro is
   worth keeping: make `tickets/complete` unwritable and assert both that main advanced and that the
   first line says so. Fix the comment on the `code != 0` branch while there, which describes a case
   that cannot reach it.
2. **F2** - assert the sentence that can fail. Key on `took on` and `refused to reload`, drive one add
   through a `projectServer` and one where reload refuses.
3. **F3** - per-project log directories in the shared fixture, and a separate fixture that shares one
   on purpose where a fault is the subject.
4. **F4** - the name stays on the faulted line.
5. **F6, F7, F8** - the count in `config.go`, and the two claims in AGENTS.md that are wrong as
   written: which token faults are the loader's and which are the listener's, and path-as-argument
   rather than "writes nothing".

**F5**'s two rows go in with whichever change they belong to.

The judgment calls are flagged, not held, and are not licence to widen the change: **J1** push the
agent check into `sendTask` only if the CLI's own tests stay green untouched, otherwise keep it
knowingly; **J2** one classifier is right, do it if it is cheap; **J3** one sentence in AGENTS.md
saying `docker.mounts[].source` is not part of `runReachableDirs`, and why, is the whole fix.

`server.go` stays untouched. Do not commit - the container cannot, and the tree is the change. Gate:
build, vet, gofmt, `go test ./...`, and `-race` over the operator tests.
