---
id: share-slots-across-projects-080df90a
agent: commit
priority: 4
depends-on:
  - serve-every-project-from-one-server-b75123ed
decisions: 5
history:
  - {run: 2045deefd350, agent: coder, start: "2026-12-19T19:11:24.758268083Z", end: "2026-12-19T21:45:57.272805977Z",
    exit: 0}
  - {run: 0a6c79210b7c, agent: review, start: "2026-12-19T21:45:58.682381879Z", end: "2026-12-19T22:07:06.150655754Z",
    exit: 0}
  - {run: 2c0dee48c407, agent: coder, start: "2026-12-19T22:07:09.638700234Z", end: "2026-12-19T22:56:21.291709808Z",
    exit: 0}
  - {run: b62c68ffb4f2, agent: review, start: "2026-12-19T22:56:22.467701492Z", end: "2026-12-19T23:15:08.74185855Z",
    exit: 0}
  - {run: 5f42f10f47ce, agent: coder, start: "2026-12-19T23:15:12.236542014Z", end: "2026-12-20T00:19:33.990897377Z",
    exit: 0}
  - {run: 4b241e635699, agent: review, start: "2026-12-20T00:19:35.095100246Z", end: "2026-12-20T00:42:17.976119753Z",
    exit: 0}
  - {run: b5ff67235bb5, agent: coder, start: "2026-12-20T00:42:21.144435343Z", end: "2026-12-20T01:30:16.993938284Z",
    exit: 0}
  - {run: 1f8c6c0830ba, agent: review, start: "2026-12-20T01:30:18.43283948Z", end: "2026-12-20T01:59:35.740736668Z",
    exit: 0}
  - {run: 682bf6d6a825, agent: coder, start: "2026-12-20T01:59:38.915796061Z", end: "2026-12-20T02:16:18.734783285Z",
    exit: 0}
  - {run: f6ac7c1acee2, agent: review, start: "2026-12-20T02:16:20.081592759Z", end: "2026-12-20T03:01:05.749881405Z",
    exit: 0}
  - {run: bca2b275b26e, agent: coder, start: "2026-12-20T03:01:09.13886296Z", end: "2026-12-20T03:01:26.913625934Z",
    exit: 143, cancelled: true}
  - {run: 43a503c10908, agent: commit, start: "2026-12-20T03:01:36.163538077Z", end: "2026-12-20T03:38:49.736242973Z",
    exit: 0}
---
# share slots across projects

## Description

One server with several projects has to decide which project gets the next free slot, and today the answer
would be "whichever the scan happens to reach first": a project with twenty waiting tickets would fill
every slot it can while another project's single ticket waits behind them. Two things fix that, and they
are the same mechanism seen from two sides - a rotation for the ordinary case, and a solo mode for the
case where a person wants one project finished before anything else.

## Acceptance criteria

- **Rotation.** When a slot frees, the next claim is looked for in the project after the one that supplied
  the last claim, and so on round. A project with nothing to claim is passed over in that pass; the cursor
  is the server's, not a project's, and a claim from a project that turns out to fail does not advance it.
- Two projects with work both get served at a steady rate regardless of how much work either has: with one
  free slot the claims alternate, and a project whose backlog is empty costs the rotation one directory
  listing.
- **Solo.** `orc.ai project solo <name>` makes one named project the only one scanned, skipping the others
  until it has nothing left to claim; then solo ends by itself and the log says so. `orc.ai project solo
  off` ends it sooner. `project list` and `status` show whether it is on and which project it names.
- Solo does not stop a run already started in another project, and does not wait for the soloed project's
  own runs to end: it is about which mailbox is read next, not about what is running.
- Solo is in memory, not on disk: it is a thing a person turns on to get something finished, and a
  restarted server is an ordinary server again. Turning it on or off is logged.
- Tests: with two projects and one slot, claims alternate; a project with an empty mailbox does not consume
  a turn; a project that fails to claim leaves the cursor where it was; solo drains one project while the
  other's tickets stay bare; solo ends by itself when the named project is empty and logs it; `solo off`
  ends it sooner; and solo naming a project that is not in the list is refused.

## Plan

The rotation is a position in the project list on the server, advanced by the project that supplied a
claim and read at the start of each scan. Solo is a field beside it - empty, or a project - consulted
before the rotation, with the "nothing claimable" check that ends it.

Both live in the same small type so the scan has one question to ask: which project may I look at now,
starting from where. That keeps the two from disagreeing about who goes next.

## Notes

**What this ticket may assume and what it must not build.** It assumes a server serving several projects
and a project that cannot be claimed from (an empty mailbox, a run at its limit, or a project the previous
ticket marked invalid) is simply asked and answers no. It must not build the invalid state itself, or
anything on the command line beyond `project solo`.

Out of scope: what happens to a project that is invalid or removed - the ticket before this one, which may
be done before or after; the rotation only ever asks a project whether it has a candidate.

Alternative considered for fairness: a queue per project and a round of the queues. It comes to the same
thing with more state, and the cursor is easier to explain in a log line than a queue is.

---

# coder - 2045deefd350

## What this adds

A server that watches several projects now decides **whose turn it is to claim**, instead of leaving it to which mailbox loop happened to be awake, and it can be told to work one project through on its own.

**The rotation** (server-owned, in memory only). One cursor over the queues the server watches points at the project that gets first pick. A project that claims a ticket moves the cursor to the one behind it, so the pick walks around the list and no queue with something in it is reached twice before the others are reached once.

- A queue with nothing claimable in it is not in the running at all: asking an empty queue whether it is empty spends nothing, and the project behind it is asked instead.
- An attempt that claimed nothing moves the cursor nowhere.
- What a *look* then costs is split in two, because the two answers pull against each other. A poll that scanned its own tickets and nothing started - agents full, dependency unfinished, plan will not build, queue ran out - is set aside for the rest of the round, so one project's trouble cannot hold up the machine. A poll the **machine itself** refused - at `agent.max`, containers it could not count, a create turned down for want of a slot - spends nothing and re-arms the round: that answer is the same for every queue, and a queue that lost its place to it would leave the next free slot to whichever tick fell after the slot came free, which is the whole thing the cursor exists to stop. A round lies between two claims, not between two polls.

**Solo.** `orc.ai project solo <name>` puts one queue in front of the cursor: the other projects take no new claims while it runs. It ends **by itself**, with a line in the server's log, when the named project's queue holds nothing claimable; `orc.ai project solo off` ends it the moment you ask. It does not stop runs already going elsewhere (solo decides who claims next, not what is running) and it does not wait for the soloed project's own runs to finish - an empty queue is the condition, and a run in flight neither empties one nor fills one. A name nothing lists is refused, listing what is on the list; a project whose directory name two projects share is named by its path. Neither the cursor nor the solo is in any config file, and a restart forgets both - which is why `project list` and `status` ask the running server rather than read anything, and print exactly what they printed before when solo is off or nothing answers.

## Files

New:

- `src/rotation.go` - `claimTurn` (`watch`, `nextIs`, `spentPick`, `claimed`, `noRoom`, `soloOn`, `soloOff`, `soloState`, `endLocked`) and `projectTurn` (`isNext`, `spentPick`, `claimed`, `noRoom`), every method nil-safe so a poll with no server behind it is the absence of a rotation rather than a missing one.
- `src/cmd_solo.go` - `soloSwitch`, `soloTarget`, `soloHandler` (`POST /solo`), `soloStateHandler` (`GET /solo`), `soloQuery`/`soloTell`, `projectSoloCommand`, `soloReportLine`/`soloReportFor`.
- `src/rotation_test.go`, `src/cmd_solo_test.go`.

Changed:

- `src/mailbox.go` - `serveMailbox` takes the project's turn as an optional argument; the tick asks `turn.isNext()` first, then the machine's answers (`beginScan`, `machineFull` -> `noRoom`), then this project's gates (`anyFree` -> `spentPick`), then acts on what the walk returned: `claimStarted` -> `claimed`, `claimTickOver` -> `noRoom`, anything else -> `spentPick`. `nextTick` returns the `claimResult` it ended on rather than nothing. New `queueHasClaimable`, the rotation's probe.
- `src/serve_projects.go` - `projectServer.turns`, `servedProject.turn`, registered at `watchProject` (not at load: a queue in the rotation with no loop holds a first pick nobody is there to take); `projectDirs`, `soloOn`, `soloOff`, `soloState`; the poll seam carries the turn.
- `src/server.go` - `POST /solo` and `GET /solo` mounted only when the server side implements `soloSwitch`, so a one-config server has no such endpoint (404).
- `src/cmd_project.go` - the `solo` subcommand, its usage, and one solo line on `list` after the paths; `src/cmd_status.go` - one solo line above the blocks, per-project wording when the report stands in the soloed project or behind it; `src/main.go` and `AGENTS.md` - the same facts in the help and the project docs, including replacing "saying which project takes the next free slot is the ticket after this one".
- `src/serve_projects_test.go` - `stubMailboxLoop` documented as dropping the turn, plus `stubClaimLoop` for the tests that want it.

Two things a reviewer should look at, both chosen and commented:

- Asking the machine before the project's own gates costs one container count per project per poll even on ticks whose agents are all busy. That is the price of knowing *whose* "no" a refusal was, and the distinction is the whole of the fairness rule.
- `queueHasClaimable` is deliberately wider than the scan - a bare task name that stats is claimable-looking, no read, no parse, no mtime grace. A wasted look costs one pick in a round that ends at the next claim; the damaging direction was a queue pronounced empty while it held a ticket a moment from claimable, which under a solo ends the solo early over a project that still had work.

## Tests

`src/rotation_test.go` - the rotation itself, with each queue's "do you have anything claimable" held by the test (`TestAProjectThatClaimedIsBehindTheProjectsThatDidNot`, `TestAnEmptyQueueTakesNoTurn`, `TestAClaimThatClaimedNothingMovesTheCursorNowhere`, `TestALookTheMachineRefusedCostsNoTurn`, `TestAMachineThatFilledIsNotARoundThatHappened`, `TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry`, `TestSoloOffEndsTheSoloBeforeItsQueueIsDry`, `TestARotationOfOneIsTheQueueItHas`, `TestAQueueWithNoPlaceInLineIsNotLeftThere`), and three end to end with two real `serveMailbox` polls on one fake machine whose runs the test holds (`TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn`, `TestAnEmptyQueueHoldsUpNothing`, `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone`). The solo test uses a different agent per project so beta's refusal is caused by the solo and not by a shared cap; it asserts the other project's ticket stays bare while a slot sits free, that every claim after the solo is alpha's, that the solo ends on its own and logs `solo: over` exactly once, that beta's waiting ticket is claimed afterwards, and that beta's already-running container was never stopped.

`src/cmd_solo_test.go` - the wire: set and end (`off`, empty body), refusal of an unknown name and of two projects sharing one, loopback-only on both endpoints, the read half, routes mounted only on a server with a list, a real `projectServer` resolving names and paths (`TestTheServerSolosOneOfTheProjectsItWatches`), then the command end to end against a stub server bound to the config's port - tells the server, prints the answer and the line saying nothing was written, and leaves the machine's config byte for byte the same; refuses a name not on the list before it contacts anything; says `nothing answering on 127.0.0.1:<port>` when there is no server; `solo off` with nothing soloed ends 0; no name is a usage 2. `project list` prints the paths whatever the server says and adds the solo line only when solo is on; `status` prints it above the blocks, says "this project waits behind it" from the other project and not from the soloed one, once per `-all`, and prints nothing about solo when solo is off or no server answers.

## Verification

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test ./...` all pass - `ok github.com/CalebFrench 208.783s`, docker and task ok. The whole suite also passes under `-race` (`ok github.com/CalebFrench 229.503s`), and the rotation, solo and capacity tests were run repeatedly with `-count` and `-race` while they settled.

A hand run against a real `orc.ai serve` over two projects (no docker here, which turned out to be a useful accident): `project solo alpha` on an empty queue ended itself on the next tick with `solo: over: project ... has nothing left to claim`; with a ticket in alpha's queue the solo held while docker was unreachable - the machine-refused path neither spent the pick nor ended the solo - and `project list`, `status`, `status -C beta` and `status -all` printed the solo line in the three shapes described, with `solo off` logging `was ended by \`orc.ai project solo off\``. An unknown name was refused locally, before any request, and listed both projects.

## Not done

Nothing is committed, as asked; the tree holds the eight modified and four new files. Left deliberately: `solo` cannot survive a restart (it is the running server's memory by design, and a config entry would either lie to the next server or do nothing until one), the endpoints are absent on a server with no project list, and splitting `agents.<name>.max` per project is the ticket that was already after this one.

---

# review - 0a6c79210b7c

## Verdict

**I would take this as it stands.** Every acceptance criterion in the ticket is implemented and the four gates the project runs all pass, including under `-race`. Nothing I found is a blocker; there are four things the next agent should fix in the order below, none of which changes what the ticket asked for.

## What I ran (from `src/`, in a copy at `/tmp/review` — `/work` is mounted read-only)

| command | result |
| --- | --- |
| `go build ./...` | exit 0 |
| `go vet ./...` | exit 0 (this also type-checks the four new test files, so every helper they call exists) |
| `gofmt -l .` | silent |
| `go test ./... -count=1` | `ok github.com/CalebFrench 208.970s`, `ok .../docker`, `ok .../task` |
| `go test -race -count=2 -run 'Rotation\|Turn\|Solo\|Claim\|Queue\|Project\|Status\|Machine\|Empty\|Free' .` | `ok 119.934s` |
| `go test -race ./...` | `ok github.com/CalebFrench 227.168s`, both subpackages ok |

The reported `208.783s` / `229.503s` reproduce. `t.Parallel` appears nowhere in the suite, so the new port-binding tests do not race each other. **I changed nothing**: `diff -r /work /tmp/review` is empty and `git status` in `/work` still shows exactly the 8 modified and 4 untracked files the submission names.

## The acceptance criteria, one at a time

- **Rotation — next claim looked for in the project after the one that claimed.** Met. `claimTurn.claimed` (rotation.go:121) sets `cursor = (i+1) % n`; `nextIs` (rotation.go:161) walks the list from the cursor. Cursor lives on `projectServer.turns` (serve_projects.go:142), i.e. the server's, not a project's.
- **An empty project is passed over in that pass.** Met for the fairness rule (`readyLocked` skips it, rotation.go:142). The cost claim is overstated — see finding 3.
- **A claim that turns out to fail does not advance the cursor.** Met: only `claimed` moves the cursor; every other outcome is `spentPick`/`noRoom`.
- **With one free slot the claims alternate regardless of backlog size.** Met end to end, not just at the unit level: `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` runs two real `serveMailbox` loops against one fake machine with `agent.max: 1` and asserts claim 2 goes to the project that did not have claim 1 and claim 3 back to the first. I read the loop for the flake paths; the assertions are cursor-determined rather than race-determined, because a machine refusal never spends a pick.
- **Solo: `project solo <name>`, auto-ending with a log line, `solo off`, shown by `list` and `status`.** All four met, with the auto-end asserted as exactly one `solo: over` line and the endpoints mirrorring `POST /reload`'s loopback rule.
- **Solo stops nothing already running and waits for nothing already running.** Met, and asserted: `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` keeps beta's container up through the solo and ends the solo while alpha's own run is still going, on the queue being empty rather than the run finishing. It also uses a different agent per project so beta's refusal cannot be an agent cap — that is the right way to isolate the thing under test.
- **Solo in memory, on/off logged.** Implemented (`soloOn` logs `solo: on`, `endLocked` logs `solo: over`), and `TestProjectSoloTellsTheServerAndSaysNothingWasWritten` compares the machine's config byte for byte. See finding 5 for the one untested half.
- **The seven named tests.** All seven are present and each fails for the right reason if the corresponding rule is broken. Beyond the named list the author added the harder cases (`noRoom` semantics, a rotation of one, a queue with no place in line), which is the right instinct.

## What to fix, in order

**1. `mailbox.go:205-231` — the container count now runs on polls that could never use the answer, including every single-project poll.** To learn *whose* "no" a refusal was, `caps.beginScan`/`machineFull` were moved ahead of `gates.anyFree`. That is necessary where a rotation exists, but it is unconditional: `DefaultMailboxPoll` is 500 ms (config.go:1110), so a server watching one project — the case where `turn` is nil and `isNext()` returns true without asking anything — now does a `docker ps` every 500 ms on ticks whose own agents are all busy, where before it did none. Right looks like: when there is no turn to inform, keep the old order (`anyFree` first), so the extra count is paid only where the rotation can use it. This is a pure cost with nothing buying it back in that case.

**2. `rotation.go:161-221` — `nextIs` holds the rotation mutex across another project's filesystem walk, and can walk the same tree twice per call.** `readyLocked` calls the probe, which is `queueHasClaimable` (mailbox.go:362) — a `filepath.WalkDir` of another project's mailbox — and both the `!t.readyLocked(id)` check and the candidate loop probe, so the head-of-line project's tree is walked twice in one call. Consequence: a slow or large mailbox holds `claimTurn.mu` and blocks every other project's loop from asking its turn, and blocks `POST /solo` and `GET /solo`, which need the same mutex. Right looks like: gather the probe answers outside the lock (or once per tick), then decide under it. Not a correctness bug today; it is how one project's slow disk becomes everyone's stall.

**3. The comment at `mailbox.go:343-361` overstates the ticket's "one directory listing".** With N projects, an empty queue's tree is listed once by its own tick plus once per each other project's asking tick (the candidate walk reaches it), i.e. O(N) full listings per round, not one. Cheaper queues are only cheap because the walk stops at the first plain file, which an empty one never has. Either fix finding 2's double probe and correct the sentence, or say what it actually costs.

**4. A solo can only be ended by the soloed project's own tick, so a solo named for a queue nobody polls is permanent.** `main.go` mounts the listener at line 287 and starts loops at line 323, so there is a window where `POST /solo` can be set over a held-but-unwatched project; `nextIs` ends a solo only when `solo == id` and that project asks (rotation.go:176-181). Today it self-heals because `watch()` runs a few lines later, so this is not a live bug — it is the one way "it ends by itself" can stop being true, and it freezes new claims in every other project when it does. Right looks like: have `projectServer.soloOn` (serve_projects.go:514) refuse a name whose loop is not in the rotation, or end the solo in `nextIs` when the soloed id is not in `order` at all.

**5. The `solo: on` log line has no test**, although the ticket's criterion says "turning it on or off is logged". The auto-end line and the `solo off` line are both counted (`logLinesWith(logs, "solo: over", ...)`); nothing anywhere greps for `solo: on`. `TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry` already captures the log and calls `soloOn` — asserting one `solo: on` line naming the project there closes it.

## Two decisions the user should be told about, not asked to discover

- **"Nothing left to claim" is the probe's answer, not the scan's.** `queueHasClaimable` says yes to any plain task file, with no read and no parse. That is deliberate and argued at mailbox.go:343-361 (the damaging direction is ending a solo early over a queue that still had work), and it is fine for the rotation, where a wasted look costs one pick per round. Under solo it means a project whose tickets can never start — frontmatter that will not parse, a `depends-on` that never finishes, a plan that will not build — holds the whole machine in solo until someone types `solo off`. That is precisely "one project's trouble holds up the machine", which the rest of this design explicitly refuses. Worth confirming the user wants the wide reading before it ships.
- **A poll the machine refused re-arms the round for everybody** (`noRoom`, rotation.go:260). Documented at length and tested (`TestAMachineThatFilledIsNotARoundThatHappened`), and I agree with the reasoning, but note the invariant it costs: "every queue with something in it is reached once before any is reached twice" no longer holds while machine refusals keep landing, since a project that honestly spent its pick gets its slate wiped by another project's `docker` answer. The package doc at rotation.go:19-36 states the round rule flatly; a sentence there about what re-arms it would keep the next reader from reading the first rule as absolute.

## Scope

Touched only what the ticket implies: `rotation.go` and `cmd_solo.go` plus their tests are new; `mailbox.go`, `serve_projects.go`, `server.go`, `cmd_project.go`, `cmd_status.go`, `main.go` are the wiring the ticket's plan names; `AGENTS.md` had to change because it said "saying which project takes the next free slot is the ticket after this one"; `serve_projects_test.go`'s seam change is forced by the new parameter (`stubMailboxLoop` documented as dropping the turn, `stubClaimLoop` added for tests that want it). Nothing outside the ticket: no config.yaml, no templates, nothing in `task/` or `docker/`, and the invalid-project and per-project `agents.<name>.max` work the Notes put out of scope is not attempted.

## Written the way this code is written

Largely yes, and closely: `soloHandler`/`writeSoloJSON` follow `reloadHandler`/`writeReloadJSON` (reload.go:451+), the loopback rule is the existing `fromLoopback`, `soloTarget` reuses `projectName`/`projectIdentity` so `alpha` means the same thing here as in `alpha:ref`, and the prose is in the house register — reasons and consequences rather than narration. Deviations worth naming:

- `serveMailbox(..., turns ...*projectTurn)` (mailbox.go:131) uses a variadic for an optional parameter. Nothing else in this package does that (`git.go`, `reload.go` variadics are genuine lists); the pattern in this very signature is an explicit parameter documented "may be nil" (`runs may be nil`). It cost ~15 five-arg test call sites to do it properly, which is the unstated reason it wasn't. The cost of the shortcut is that a server loop wired without its turn is a silently unrotated queue rather than a compile error — the exact failure this ticket is about.
- `switch nextTick(...)` at mailbox.go:232 ends in `default: turn.spentPick()`. Name `claimLookOn` explicitly: an unnamed fifth `claimResult` would otherwise be read as "this project's own fault" and spend a pick. Relatedly, the first daemon create refusal in a walk returns `claimLookOn` (mailbox.go:874), which this switch books as the project's own "no" even though the comments at mailbox.go:205-221 say machine refusals never spend a pick. Either return a machine-level result there or say so in that comment.
- `cmd_status.go:5-6` still claims "the MCP server is never asked, so the answer is the same with the server down", and the new paragraph then asks that same listener a question on every report. The second paragraph is right; the first needs amending rather than contradicting.
- `soloTarget` is given the raw `cfg.Server.Projects` on the CLI side but `projectDirs()` (deduped by identity, from `listed()`) on the server side, so a hand-edited machine file listing `/srv/alpha` and a symlink to it is refused locally as "two projects named alpha" and accepted by the server. `project add` refuses duplicate identities, so the CLI-built file cannot contain it; low priority, but resolving against `listedProjects()` on both sides would keep the two answers identical.

---

# coder - 2c0dee48c407

## What is here

The rotation and solo are implemented, the review follow-ups are addressed, and the tree is left uncommitted.

**Files** (new: `src/rotation.go` 554, `src/rotation_test.go` 1024, `src/cmd_solo.go` 358, `src/cmd_solo_test.go` 738; modified: `AGENTS.md`, `src/mailbox.go`, `src/serve_projects.go`, `src/cmd_project.go`, `src/cmd_status.go`, `src/main.go`, `src/server.go`, and five test files for the `serveMailbox` signature). Total diff: 398 insertions, 64 deletions across 12 tracked files plus the four new ones.

## The review items, one by one

**1. Turn accounting (machine refusal vs. this project's own no).** Kept as reviewed, and hardened. `serveMailbox` books each of the three `claimResult` values explicitly: `claimStarted` → `turn.claimed()` (cursor moves, round re-armed), `claimTickOver` → `turn.noRoom()` (pick stays, round re-armed), `claimLookOn` → `turn.spentPick()` (this project's own no, set aside for the round). The machine's two refusals — a count that failed and `machineFull` — are `noRoom`. `claimLookOn` is deliberately the project's own answer, because the first refused container may be refused for that ticket's bind source. A stale copy of the rotation can no longer close a round it did not see: `claimTurn.round` moves on every new round and the closing step compares it (`nextIs` only bumps `passed`/`round` when `t.round == view.round`).

**2. Locking.** `nextIs` copies a `turnView` under the lock and walks every other project's mailbox with the lock given back, so one slow disk or enormous queue cannot stall another queue's turn or a `solo off`. Pinned by `TestAQueueIsAskedWhetherItHasWorkWithTheRotationGivenBack`, which asks the rotation two questions from *inside* a queue's answer (under a solo, where a held lock would also be an unendable solo) and fails on a 10s watchdog rather than hanging.

**3. Cost.** Three parts:
- `turnView.probes()` answers any one queue at most once per look, so the queue asking and the head of the line — the same directory more often than not — are not listed twice for one answer. `TestTheQueueThatAsksIsNotAskedTwiceForOneAnswer` counts the listings per queue and also asserts the queues behind the head are not reached at all.
- `claimTurn.rotates()` / `projectTurn.rotates()` let a tick decide what to count. With no other queue in the running (a `task` command's poll, a single-project server) the tick keeps the order it always had — gates first, and a tick whose own agents are full never visits the daemon. With a queue behind it, the machine is counted first so the refusal can be attributed. `TestAPollNothingIsRotatingAboutNeverAsksTheDaemon` and `TestAPollWithAQueueBehindItDoesAskTheDaemonFirst` pin both halves; I checked each fails under the opposite ordering (forcing `rotates := true` breaks the first, `rotates := false` breaks the second).
- The `queueHasClaimable` comment no longer claims "once per project per round" as a saved cost: it says the cost is counted per look — up to N listings in a round over N projects — and that what is actually kept down is the same listing twice for one question, and the whole question going unasked where there is nobody to be fair against.

**4. Solo safety.** A solo can only end when the named queue's own loop asks whether it has anything left, so `projectServer.soloOn` now refuses a project that is on the list but not being polled, saying why (`claimTurn.watched` is the question). For the case the command cannot see — the loop coming down after the solo was set — `nextIs` ends a solo whose project the rotation does not hold, with the reason in the log. `endSolo` checks the name it was set against, so a look off a stale view cannot end a solo set afterwards. Tests: `TestASoloIsRefusedOverAProjectTheServerHoldsButDoesNotPoll` (refused, then the same word taken once the loops are running) and `TestASoloOverAQueueNobodyPollsEndsRatherThanHoldingEverything`.

**5. The solo log line.** `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` now asserts the `solo: on` line once, naming the soloed project, beside the existing assertion that `solo: over … nothing left to claim` is said exactly once.

**One more inconsistency I fixed while in there.** The command read the name against the file's raw `server.projects` while the server resolves against its deduplicated list, so a machine listing one project twice (the path and a symlink to it) made the command refuse a bare name the server would have taken, and point at a path that would then work. `onceEach` is now shared by `projectServer.listed` and `projectSoloCommand`, covered by `TestProjectSoloReadsItsNameAgainstTheListTheServerWorks`. `AGENTS.md` says so, along with the refusal of an unpolled project.

## Verification, from `src/`

- `go build ./...` clean
- `go vet ./...` clean
- `gofmt -l .` prints nothing
- `go test -count=1 ./...` — ok (main package 211s, `docker`, `task` ok)
- `go test -race -count=1 ./...` — ok (main package 229s)

`git status` shows only the files above; nothing is committed.

## Notes

- `queueHasClaimable` stays deliberately broad (a name is claimable-looking without a parse). The direction that would do damage — a queue with work pronounced empty, so the walk passes it or a solo ends a second early — is what the breadth protects against, and it is said in the comment.
- Round-robin reads as the rule *between claims*: while the machine is refusing, a queue that honestly spent its pick can be eligible again before the round has gone round. Both `rotation.go` and `AGENTS.md` say that out loud rather than promising an invariant a machine that cannot be counted would break.
- The solo tests use the real fake machine and real loops, so the ordering assertions are timed windows, not sleeps guessed against a fixed tick count.

---

# review - b62c68ffb4f2

## Verdict

**Close, but I would not take it as it stands.** One thing is in the way: the solo's end condition is "the soloed queue holds a plain ticket file", not "the scan can start something", so an ordinary ticket — one waiting on an unmet `depends-on`, or one whose frontmatter will not parse — pins the solo on forever and keeps every *other* project on the machine from claiming, with the machine free. Everything else I found is small and in fix order below. Everything else about the change is good: the rotation is right, the gates pass, and the tests are real — I mutation-tested the central rules and each one is caught.

## What I ran

All from a scratch copy (`/tmp/review`, plus a second scratch tree for mutations). `/work` is mounted read-only, so nothing was written to it; `diff -r` against the copy taken on arrival is empty, and `git status --porcelain` still lists exactly the 16 paths the change describes. I ran no formatter, autofixer, `go mod tidy`/`go get`, and changed no dependency, lockfile or config.

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — silent
- `go test -count=1 ./...` — pass (root 210.7s, `docker` ok, `task` ok)
- `go test -race -count=1 ./...` — pass (root 231.7s) — I ran the full race suite, not only the subset reported
- `go test -race -count=3 -run 'Solo|Rotation|Turn|Queue|Claim|Daemon|FreeSlot|Poll|ProjectList|ProjectSolo|StatusSays|Status' .` — pass (131.3s)
- `go test -count=4 -run '<the five project-turn e2e tests>' .` — pass, so the alternation test is not flaky in the direction that matters
- **Six mutations**, each checked against the tests that are supposed to catch it:
  - rotation disabled (`nextIs` always true) → `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` fails **5/5** (`[alpha alpha]`), `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` fails, plus the three unit rules. The e2e tests genuinely distinguish a rotating server from a non-rotating one.
  - empty queues counted as first in line (drop `!ready(cand)`) → `TestAnEmptyQueueTakesNoTurn`, `TestAnEmptyQueueHoldsUpNothing` (20s timeout), `TestTheQueueThatAsksIsNotAskedTwiceForOneAnswer` all fail
  - `noRoom` no longer re-arms the round → `TestAMachineThatFilledIsNotARoundThatHappened` fails
  - solo never ends itself → `TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry` fails on all three of its claims
  - `onceEach` dropped from `projectSoloCommand` → `TestProjectSoloReadsItsNameAgainstTheListTheServerWorks` fails
  - the daemon-count order is pinned from both sides: forcing the count off fails `TestAPollNothingIsRotatingAboutNeverAsksTheDaemon`; forcing it on fails `TestAPollWithAQueueBehindItDoesAskTheDaemonFirst`
- Two throwaway probes (deleted after, not submitted): a solo over a dependency-waiting ticket (finding 1), and a counter on how often one `status` hits `/solo` (finding 2)

## Acceptance criteria, one at a time

1. **Server-owned rotation; next claim from the project behind the one that claimed; a claim that turns out to fail does not advance the cursor; cursor is the server's.** Met. `claimTurn` (`src/rotation.go`) is one mutex-guarded record per server; `claimed()` is the only thing that moves the cursor (`rotation.go:389-410`), and it runs only on a non-empty `claimResult` (`mailbox.go:286-291`). `spentPick`/`noRoom` never touch it. Per-project state could not produce this shape even by accident.
2. **A project with nothing to claim is passed over.** Met, and met strongly — `ready` consults the soloed project's real `nextTick` state, not a name-only guess, so a project whose only file is in the save grace or is already claimed does not become head of the line (`rotation.go:283-296`, `TestAnEmptyQueueTakesNoTurn`).
3. **"A project whose backlog is empty costs the rotation one directory listing."** Not met literally, and knowingly. `ready` short-circuits on `os.ReadDir`, but for a project that is *not* empty it continues into the full eligibility probe — one `ReadDir` + one `os.Stat` per candidate — and it does that once per *look* that reaches it, not once per round. With N non-empty queues that is up to N(N-1)/2 probes per round, plus a full probe of its own when its turn comes. The implementation says so plainly at `mailbox.go:200-211`, and the cost is bounded and trivial next to a container spawn. I record this as a criterion knowingly widened and documented rather than quietly ignored, and it does not change my verdict.
4. **Both projects served at a steady rate regardless of backlog; with one free slot the claims alternate.** Met. `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` holds a claim open so the queue under it is the one that wants, and it fails 5/5 when the rotation is removed.
5. **`project solo <name>` names one project the only one scanned; solo ends by itself when it has nothing left to claim; the log says so.** Implemented, but the end condition is where I stop accepting it — see finding 1.
6. **Solo shows up in `project list` and `status`.** Met. `soloReportLine` / `soloReportFor` (`cmd_solo.go:263-303`), printed above the blocks (`cmd_status.go:243-248`, `cmd_project.go:107-113`), one line, only when solo is on, and absent when nothing answers.
7. **Solo does not stop a run already started elsewhere, and does not wait for the soloed project's own runs.** Met and tested both ways: `TestTurnServerStartHoldsNoClaimOnAnyProject`, and the soloed queue's `ready` deliberately excludes its own gates (`TestSoloOnAndItsOwnAgentsFullStillSaysSo`; `TestSoloOverAPeersFullMachineEndsOnceItsOwnQueueIsDry` with `agent.max` 1 and a peer container up).
8. **Solo in memory, not on disk.** Met — state lives in `claimTurn`/`projectTurn` (`cmd_solo.go:26-46`), nothing serialized; `TestSoloStateIsNotInAnyConfigFileOnDisk` compares the config bytes across on/off.
9. **Turning solo on and off is logged.** Met — `solo: on: …` is now asserted directly (previously only `solo: over` was), both auto-end reasons asserted, `solo off` asserted. One gap: switching from one solo straight to another says no end line (finding 5).
10. **Tests for rotation, empty queues, failed claims, solo on/off/auto-end, unknown solo name refused.** All present and named: `TestAProjectThatClaimedIsBehindTheProjectsThatDidNot`, `TestAClaimThatClaimedNothingMovesTheCursorNowhere`, `TestAnEmptyQueueTakesNoTurn`, `TestASoloOnAnUnknowableQueueEndsRatherThanHoldingEverything`, `TestProjectSoloRefusesANameTheMachineDoesNotWorkOn`, plus nine more unit rules, four server-level refusals, six endpoint tests, three CLI wire tests, four list/status tests, two daemon-cost tests.

## Correctness

**1. The solo ends on the probe's answer, not the scan's — and a ticket that can never start therefore freezes the machine.** `queueHasClaimable` (`serve_projects.go:427-452`) answers "is there a plain `*.md` here"; it deliberately skips `depends-on`, the agent's cap, and the plan. Those are exactly the things that leave a ticket **bare in `active/` forever** — not just in corruption, but in ordinary use: a ticket waiting on a dependency parked in `blocked/` is the state `TestHandedOnTicketIsHeldByAnUnmetDependsOn` asserts, and `nextTick` never touches a file whose frontmatter will not parse, so it stays bare too. `nextIs`'s solo branch ends the solo only when `ready` is false (`rotation.go:306-316`), so a solo over such a queue never ends, and while it is on every other queue is refused.

I proved this rather than inferred it. A throwaway test (two queues on one `claimTurn`, `agent.max` 3, soloed project's entire queue = one ticket whose `depends-on` names a ticket sitting in `blocked/`): after 3 seconds — 300 ticks of the peer's loop, `mc.up()` well under the cap — the peer's ticket was still bare and the solo was still on. The machine's own log for that run contains `alpha-waiting.md waits on unmet depends-on: …`, i.e. the server knows the ticket will never start and keeps everyone else off anyway.

This is the case the rotation rules go out of their way to forbid — "a queue whose own tickets could not start is set aside for the rest of the round, because one project's trouble is no reason for another to wait" — and it is reachable with no corruption and no bad config. It is escapable (`solo off`, `status` prints the solo line), which is why this is one fixable finding rather than a rejected design; but as shipped, "solo ends by itself" is not true of a queue that cannot progress, and the help text ("until it has nothing left to claim") reads the other way.

What right looks like: the tick already knows more than the probe, so carry that knowledge instead of guessing. When the soloed project's own look ends with nothing eligible — `nextTick` returned nothing and every candidate was refused (unmet dep, unparseable, plan refused, already claimed) — call a `claimTurn.scanFoundNothing(dir)` that ends the solo with a line naming that reason. The save grace is the one thing that must *not* end it, so the condition has to be "nothing eligible *and* nothing inside the mtime grace", or held over two consecutive looks; the grace is short and the tick already distinguishes both. Keep the wide probe for *passing over* a queue in the ordinary rotation, where a wasted look costs one pick and nothing more — the asymmetry `serve_projects.go:408-426` argues for is a real argument about the rotation, and it simply does not apply to the solo, where the cost of a wrong "still busy" is every other project. If you and the user decide the current behaviour is wanted, then say so in `project solo --usage` and in `AGENTS.md` — both currently promise the solo ends when the queue "has nothing left to claim", which a reader will take to mean "when it can't start anything".

**2. `status` asks the server about solo twice and throws one answer away.** `cmd_status.go:243-246`: `line := soloReportLine(port)` runs unconditionally, then `if !all { line = soloReportFor(port, sel.dir) }` overwrites it. I counted it: one `status -C alpha` makes **two** `GET /solo` requests. The comment eight lines above says "it is asked once". Harmless in output (second wins) but it is a wasted round trip on the most-used read command, and the comment is false. Ask once:

```go
line := soloReportLine(sel.cfg.Server.Port)
if !all {
    line = soloReportFor(sel.cfg.Server.Port, sel.dir)
}
```
→ pick one branch instead of computing both.

Otherwise correctness is sound. The cursor is per-server and single; `serveMailbox`'s turn is immutable for the loop's life; `watch`/`unwatch` preserve cursor and solo across a reload (tested at the level they can be); the `soloJSON` round-trip makes "no solo" and "solo off" the same answer rather than inventing a distinction.

**Untouched surfaces:** none reached. The only signature changes are internal and all call sites are updated (`serveMailbox` lost its variadic tail rather than keeping it); `newProjectServer`, `newWatchedProject` and `runWatchedProject` have no callers outside `serve` and the tests. The wire only grows `GET/POST /solo`, mounted only when the server implements `soloSwitch`, so a `serveSingle` server 404s and every client treats that as "no solo". `mailbox.go`'s diff is 40 lines, all of them the turn.

**Scope:** no creep. 12 modified + 4 new files, exactly as described. `config.yaml` untouched. The only `AGENTS.md` edits are the three paragraphs about rotation, solo and the solo refusal.

## Style

Matches the codebase closely — comments carry the argument in the house voice, error strings are lowercase with no trailing punctuation, the nil-receiver guards fit `capacity.go`, the endpoint tests are written in the register of `cmd_cancel_test.go`, and turning `serveMailbox`'s variadic tail into a required parameter is the right call now that the server is the only place a turn is ever absent.

In fix order:

1. **`serve_projects.go:307-314` — a closure that no longer does anything, with a comment that is no longer true.** `runMailboxLoop` wraps `serveMailbox` and the paragraph says it is "a closure over serveMailbox rather than serveMailbox itself because the two signatures differ on purpose: serveMailbox takes the turn as an option". Since this change, `serveMailbox` takes `turn *projectTurn` as a required sixth parameter and the signatures are identical; `var runMailboxLoop mailboxLoopFunc = serveMailbox` compiles (I checked). Leftover from the variadic version. Make it the assignment and delete the paragraph.
2. **`serve_projects.go:419-425` — the probe's own defence overstates the safety net.** "the scan walks the mailbox for every ticket it holds and, when the walk itself fails, says what it is, so a mailbox nobody can read is not silently the same as one with nothing in it": `queueHasClaimable` returns a bare `bool` and never logs; `eligibleTasks` swallows the walk error and returns an empty list. The claim is true of the *scan's* bookkeeping elsewhere, not of the path that ends a solo — which is the path finding 1 is about. Reword it to say what happens today, or make it true by having the probe return the error.
3. **`rotation.go:319-340` vs `412-424` — two copies of the same five-line membership loop.** `turnView.holds` and `claimTurn.holdsLocked` are byte-identical in body; `orderHas(order []string, id string) bool` called from both removes one. `holdsLocked` could equally be `t.viewLocked().holds(id)`.
4. **`rotation.go:440-453` — replacing one solo with another is a path out of a solo that says nothing.** `soloOn` overwrites `t.solo` directly, so the previous project's solo ends with no `solo: over` line, which is precisely what `endLocked`'s comment claims cannot happen ("The line is said here rather than by the two callers so that … no path out of a solo can forget to say it"). Call `endLocked` first when a solo is already held, and assert the two lines in `TestSoloOnAnotherProjectIsRefusedByTheOneAlreadySolo`'s sibling.
5. **`serve_projects_test.go` — `stubClaimLoop` is dead.** Added in this change, referenced nowhere (`grep -rn stubClaimLoop src/` finds only the definition). Use it in the fake-seam test or drop it.
6. **`cmd_status.go:220-242` — the header now carries two paragraphs making the same point** about the solo line plus a "see below" pointer to the code that repeats it again. Two would be the most the file allows anywhere else.
7. **`cmd_solo.go:152` — `soloRoundTrip` uses `http.NewRequest` while the equivalent call in `workflow.go:108` uses `http.NewRequestWithContext`.** No test hangs on it; matching the neighbouring CLI helps keeps the timeout story uniform.

## What is still unfinished

- Finding 1 needs a decision before this is mergeable: either carry the tick's real "nothing eligible" to the solo's end condition (sketch above), or get the user to accept "a queue holding a ticket that can never start holds the whole machine", and put that in the help text and `AGENTS.md`. Either way it needs a test — none of the current 30-odd tests puts an un-startable-but-present ticket in the soloed queue, which is exactly why the tests pass today.
- Findings 2, 3, 4 and dead-helper 6 are one-line each and can go in the same pass; 7 and 8 are nits that can wait.
- Nothing else is outstanding: the ticket's own test list is complete, and I could not break the rotation, the empty-queue pass-over, the failed-claim rule, the no-turn-on-refusal rule, the auto-end, the duplicate-name refusal or the daemon-count ordering without a named test going red.
- I changed nothing in `/work`; the tree is byte-for-byte as I was handed it.

---

# coder - 5f42f10f47ce

## What this stage did

Finished the rotation/solo work from where the previous stage left it, and closed the review
blocker: a solo over a queue that holds a ticket which can never start no longer holds every other
project behind it forever, and a solo over a queue that merely has a ticket arriving does not end
early. The tree is left uncommitted.

## The solo's ending, which was the blocker

"Nothing left to claim" is now asked two ways, because the two questions have different owners.

**`src/rotation.go` - `claimTurn.nextIs`** keeps the cheap answer and only the cheap answer: if the
soloed queue's probe says not one bare task file, the solo ends there (`has nothing left to claim`)
and no walk is spent. For a queue that *does* hold names, `nextIs` returns true unconditionally -
the probe no longer ends a solo that has files in it.

**`src/mailbox.go`** - the walk reports what it walked into, beside the `claimResult` that says what
stopped it:

- `eligibleTasks` now returns `([]string, walked)`. `walked` (`mailbox.go:390`) splits what the scan
  passed over by what would put it right: `young` (bare files still inside the save grace - a ticket
  arriving) and `unreadable` (files whose contents could not be read or parsed - a ticket nobody can
  run until a person edits it). A file gone by the time it was to be read is in neither.
- `scanLook` (`mailbox.go:645`) carries that to the rotation: `waiting` (something here may start
  with nobody touching it) and `stuck` (one ticket named, with a reason no tick will fix).
  `scanLook.heldBy` records the first such ticket and skips one that has gone missing.
- `nextTick` returns `(claimResult, scanLook)` and fills it: young files and unreadable files from
  the walk itself, `waiting` for an agent with no room (gate, `caps.agentFull`, `claimAgentWaits`),
  `heldBy` for a run that was refused (`claimLookOn`).
- `serveMailbox` hands both halves to the turn on the one result that means the queue was walked to
  its end: `case claimLookOn: turn.spentPick(); turn.scanned(seen)`. A walk that stopped partway -
  `claimStarted`, or the machine's `claimTickOver` - says nothing about the queue.

**`claimTurn.scanned` (`src/rotation.go:407`)** is the second ending, and the only one for a
non-empty queue: not the soloed project's report, or one with `waiting` set, changes nothing;
otherwise the solo ends, saying `has nothing left its own scan could start and leaves <ticket>,
<reason>` rather than that the queue was empty, which is a thing the queue was not.

**`unmetHoldsTheQueue` (`src/mailbox.go:~772`)** is the distinction the blocker turns on, and it is
about where the dependency is rather than that it is unmet: a dependency that resolves to a file in
`active/` - bare behind its dependent, being frozen, or running right now (`task.Resolve` sees a
`.wip` name) - is this project doing work, so the queue is `waiting` and the solo holds. A dependency
that resolves only to `blocked/` is a ticket somebody parked, so the dependent is `stuck` and the
solo ends and names it. It costs a resolve per unmet id and is asked only on the report path.

Two `AGENTS.md`/usage consequences written up while they were fresh: the solo paragraph in
`AGENTS.md`, `src/serve_projects.go`'s header, the `project solo` verb text in `src/cmd_project.go`,
and the top-level text in `src/main.go` all now say what ends a solo instead of "until its queue is
empty".

## Smaller things from the review

- `src/cmd_status.go`: the solo question is asked once per report instead of twice - `all` and the
  one-project report are two questions and are now asked apart - and the file header no longer says
  the same thing about the exception in two paragraphs.
- `src/cmd_solo.go`: both directions build with `http.NewRequestWithContext`, and `soloRoundTrip`
  puts the bound on the request context (cancelled with the answer read), which is what actually
  governs the body read; `soloTimeout` is now named and shared by client and request.
- `src/serve_projects.go`: `runMailboxLoop` is `serveMailbox` itself rather than a no-op closure
  over it, now that the two signatures are the same; an added parameter on either side stops
  compiling.
- `src/serve_projects_test.go`: `stubClaimLoop` was dead (nothing drove the turn through the seam),
  so it is gone, and `stubMailboxLoop`'s comment says where rotation tests actually go.
- `src/rotation.go`: the membership checks that were written out three times go through `indexOf` /
  `inOrder`, and `soloOn` says when one solo gives its place to another, since the log is the only
  place either is written down.

## Tests

- `src/mailbox_test.go`: `TestEligibleTasksOrdersByPriorityThenArrival` now asserts what the walk
  passed over - the unparseable file named in `unreadable`, nothing `young` - and a new subtest,
  "a save still landing is counted as arriving", says a file inside the save grace is `young` and not
  `unreadable`.
- `src/rotation_test.go`: `TestAScanThatStartedNothingEndsTheSoloByNamingWhatItFound` drives the
  three reports at the rotation - `waiting` holds the solo, another project's scan is ignored,
  `stuck` ends it and the log names the ticket and the reason and never says "nothing left to claim",
  after which the queue that waited the solo out is claimed from again.
- `src/rotation_test.go`: `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` is the same
  ending with two real polls and real files: alpha holds one ticket whose `depends-on` names a
  ticket parked in `blocked/`, beta's ticket is written after the solo is on so any claim of it
  proves the solo ended. It asserts the solo ends by itself, the line names `alpha-waiting.md`, the
  line does not call the queue empty, the ticket is left exactly where it was, and beta is then
  claimed from with nobody asked.
- Existing solo tests (`TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry`,
  `TestSoloOffEndsTheSoloBeforeItsQueueIsDry`,
  `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone`,
  `TestASoloOverAQueueNobodyPollsEndsRatherThanHoldingEverything`) still pass unchanged, so the
  empty-queue ending, `solo off`, the drain-and-resume path and the unwatched-queue guard are all
  still the behaviour they were.

## Gates

From `src/`: `go build ./...`, `go vet ./...`, `gofmt -l .` (silent) and `go test -count=1 ./...`
pass - `ok github.com/CalebFrench 211.9s`, `docker` and `task` ok. `go test -race -count=1 ./...`
also passes (`ok ... 230.3s`, exit 0, no `DATA RACE`); it was run against the tree as it stood before
the last round of comment- and usage-only edits, which changed no code.

## Judgement calls a reviewer may want to look at

- `claimLookOn` books the ticket as `stuck` ("which was refused a run") even when the reason was
  transient - a first create the daemon turned down, or a claim that found the file gone - because
  the walk cannot tell them apart at that point and a queue must not be declared drained either
  way. The line names what the scan saw at the moment it saw it.
- A ticket whose dependency is running therefore holds the solo open until that run ends, which is
  a deliberate exception to "a run in flight is not what the solo waits for": the run in question is
  the one that would free the bare ticket still in the soloed queue, so ending there would end in
  front of work the queue will do by itself.
- Nothing was committed, and nothing outside this ticket's scope was touched.

---

# review - 4b241e635699

# Review: share-slots-across-projects-080df90a

**Not acceptable as-is. One blocking issue: `waiting` outranks `stuck` in `claimTurn.scanned`, and `waiting` is decided by *where a dependency file sits* rather than by whether it can ever start — so a soloed queue holding a dependency chain whose root cannot start keeps the solo on forever and holds every other project on the machine behind it. This is the same failure the previous review blocked, reachable through one more link in the chain.** Everything else passes; the rest is close to committable.

---

## 1. Acceptance criteria, one at a time

| # | Criterion | Verdict | Evidence |
|---|---|---|---|
| 1 | Two projects, one slot: claims alternate | **met** | `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn`, `TestAProjectThatClaimedIsBehindTheProjectsThatDidNot` (unit); `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` shows the e2e hand-off. Cursor moves only on `claimStarted` (`mailbox.go:254` → `claimTurn.claimed`). |
| 2 | An empty mailbox does not consume a turn | **met** | `TestAnEmptyQueueTakesNoTurn`, `TestAnEmptyQueueHoldsUpNothing`. `nextIs` returns false on `!ready(id)` without touching `passed`; the probe is memoised per look (`turnView.probes`), so one queue is listed once per question. |
| 3 | A failed claim leaves the cursor where it was | **met** | `TestAClaimThatClaimedNothingMovesTheCursorNowhere`, `TestALookTheMachineRefusedCostsNoTurn`, `TestAMachineThatFilledIsNotARoundThatHappened`. `claimTickOver`/`beginScan` error/`machineFull` all route to `noRoom()`, which re-arms the round rather than spending the pick. |
| 4 | Solo drains one project while another's tickets stay bare | **met** | `TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry`, `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` (asserts `stillBare(beta, "beta-waiting")` across 300 ms of 10 ms polls, with a free machine slot, and that claims 3+ are all alpha). |
| 5 | Solo ends by itself when the named project has nothing left to claim, and logs it | **met for a single stuck ticket, not met in general** | `TestSoloDrains…` (`solo: over … nothing left to claim`, asserted exactly once), `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo`, `TestAScanThatStartedNothingEndsTheSoloByNamingWhatItFound`. See the blocking issue for the case it misses. |
| 6 | `solo off` ends it sooner | **met** | `TestSoloOffEndsTheSoloBeforeItsQueueIsDry`, `TestProjectSoloOffIsAnsweredEvenWithNothingSoloed`. |
| 7 | Solo naming a project not in the list is refused | **met** | `TestSoloEndpointRefusesANameTheListDoesNotHold`, `TestProjectSoloRefusesAProjectTheMachineDoesNotList`, `TestProjectSoloWantsAName`, and the extra-and-correct `TestASoloIsRefusedOverAProjectTheServerHoldsButDoesNotPoll` (held-but-unpolled can never report itself drained). `TestProjectSoloReadsItsNameAgainstTheListTheServerWorks` covers name-vs-directory and the dedup-both-ends rule. |
| – | Solo is memory only, not written to config | **met** | `TestProjectSoloTellsTheServerAndSaysNothingWasWritten`; `claimTurn` holds it, nothing in `config.go`/`saveProjectList` touches it. |
| – | `project list` and `status` show the solo | **met** | `TestSoloStateEndpointIsWhatTheReportsAsk`, `TestProjectListAddsTheSoloLineOnlyWhenSoloIsOn`, `TestSoloRoutesAreMountedOnlyOnAServerWithAListOfProjects`. One HTTP request per report (the previous stage's finding 2 is fixed: `statusOne` branches between `soloReportFor` and `soloReportLine`). |
| – | Solo does not stop runs already going | **met** | `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` asserts beta's container still up at the end, and the solo ending while alpha's own run is still up ("it ends now rather than when the run of it does"). |

Interpretation worth a sentence of agreement, not a fault: when the soloed queue still holds a bare ticket and only that project's own agent gate is full, the solo holds (`seen.waiting`). The ticket's "don't wait for the soloed project's runs" is about *stopping* and about the ending condition; the code waits for the queue to be worked through, which needs those runs to end. That is the reading `AGENTS.md` now states, and it is the safe direction.

## 2. Correctness

```
go build ./...      clean
go vet ./...        clean
gofmt -l .          silent
go test -count=1 ./...        ok  212.88s
go test -race -count=1 ./...  ok  230.18s
go test -count=3 -race -run 'Turn|Solo|Rotation|Drain|Scan'   28 tests, all pass, 3x
```

Scope is clean: 12 modified + 4 new files, exactly the ones named, plus AGENTS.md. Nothing else in the tree moved; `/work` was left byte-for-byte unchanged (verified by `diff -r` against a scratch copy after the run).

The rotation itself is sound. I looked hardest for the unfairness and deadlock shapes and did not find one: the view is copied and the lock given back before any probe walks a directory, so no queue's disk becomes the machine's stall; `endSolo` re-checks the name so a stale look cannot end a solo set after the copy; `nextIs`'s round-close checks `t.round == view.round` rather than clearing whatever is held; an unwatched queue is let through and says so once instead of being refused forever; every `claimTurn` method is nil-guarded so `serveSingle` and every non-serve test keep the old always-next answer. Removing the blocked/ branch of `unmetHoldsTheQueue` makes `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` fail (20.4 s timeout), so that test is load-bearing — the one case the last review blocked on is genuinely fixed and genuinely covered.

### Blocking: `waiting` is decided by location, and it beats `stuck`

`mailbox.go:556` — *"Whether this is a wait that ends by itself is a question about where the dependency is"* — and `unmetHoldsTheQueue` (`mailbox.go:731`) answers it as `inQueue`/`not inQueue`. `rotation.go:437` then returns on `l.waiting` before it ever looks at `l.stuck`. So one un-startable file *in `active/`* reclassifies every ticket behind it as "will start by itself", and the `stuck` report the same walk produced for that very file is discarded.

The doc's own warrant — "the walk reporting the dependent has the dependency either in its sights or in its machine" — is the hole: being in the walk's sights is exactly when the walk may report it un-startable. Two throwaway tests (written in a scratch copy, deleted after; `/work` untouched):

- **chain with a parked root.** `alpha-waiting` → `alpha-mid` (bare, `active/`) → `alpha-dep` (`blocked/`). Solo over alpha. Log: `alpha-mid.md is waiting on alpha-dep`, `alpha-waiting.md is waiting on alpha-mid`. `soloState()` still on after 4 s; beta never claimed from; zero claims. The queue can never start anything.
- **unparseable root.** `alpha-waiting` → `dep-bad.md`, bare in `active/`, frontmatter opened and never closed. Same outcome, and it is the same walk that filed `dep-bad.md` under `frontmatter nothing can read`.

Both are one link deeper than the covered case, and both are ordinary in this workflow: refused tickets land in `blocked/` (self-dep, cycle, unknown agent), and handed-on tickets depend on each other. The consequence is precisely what the rotation refuses everywhere else — `nextIs` answers `false` for every other queue on every tick, indefinitely, with nothing on the machine able to claim, and `solo off` the only way out. AGENTS.md promises "what ends a solo is a ticket waiting on a person, never one waiting on the machine"; here a ticket waiting on a person does not end it.

Direction for the fix: make the classification transitive inside one walk. Collect the ids the walk cannot start — the `passed.unreadable` stems, the ids it refused, the ids whose own unmet deps hold — *before* the ready loop decides dependents, then treat a ticket whose unmet ids are all in that set as stuck too, iterated to a fixed point (the eligible order is priority/mtime, not dependency order, so one pass is not enough). Only a dependency that is running, or that this walk could itself start, should set `waiting`. `scanLook.waiting`'s own doc already says the right thing — "a ticket whose dependency is **itself eligible**" — the code just doesn't check eligible.

Then extend the test rather than adding a fourth one: `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` with the `blocked/` dep one link deeper, plus the unparseable-dependency-with-a-dependent variant. Both should end the solo and name the *root*, not the dependent.

### Second-order, worth a decision while you are in there

`claimLookOn` books every refusal as `heldBy(path, "which was refused a run")`, and `roomLookOn` (`capacity.go:255`) is that first-refusal-of-a-reason path whose own comment hedges — "the reason **may well be** this ticket's own". When it is not — a daemon hiccup on the first create of a walk — a solo ends on the tick it was turned on, naming a perfectly healthy ticket, with the line "has nothing left its own scan could start". The direction is the safe one (the machine frees rather than freezes) and AGENTS.md does list "a run that was refused" as an ending reason, so this is a call rather than a bug — but it is the one path where a solo can end without anyone meaning it, and it is the reason I would take the previous stage's suggestion of requiring the drained answer twice before believing it.

## 3. Previous stage's findings

Fixed: status asks the solo once; `var runMailboxLoop mailboxLoopFunc = serveMailbox` instead of the per-project closure; `http.NewRequestWithContext`; the dead `stubClaimLoop`; `soloOn` over an existing solo now logs `solo: over: … gave its place to …`; the `cmd_status.go` header is one paragraph plus the one exception. Not fixed: the `queueHasClaimable` doc's last paragraph still claims "a queue that cannot be listed at all … the scan that would have met that fault says what it is", but both walks discard the `WalkDir` error (`mailbox.go:317`, `mailbox.go:439`, `_ =`) so nothing says. The behaviour is safe — an unreadable queue reads as empty, which ends a solo rather than freezing the machine — but the comment points at a safety net that is not there. Either log it or stop promising it.

## 4. Style

Consistent with the surrounding code and clearly written by someone reading it: nil-receiver guards on every `claimTurn` method, `projectIdentity` as the id everywhere, lock-out-for-probes as a stated rule with the reason attached, `solo:`/`mailbox:`/`capacity:` log prefixes, tests named as sentences whose doc comments argue rather than describe. `scanned`'s doc is the best thing in the diff apart from the tests. Nits, none blocking:

- **The user-facing sentence still promises the removed behaviour.** `soloOnMessage` (`cmd_solo.go:222`) — "is claimed from alone **until its queue is empty**" — and the CLI note at `cmd_solo.go:334` — "or when that project's queue is empty". That string is printed by `project solo`, `project list` and `status`; it is the exact promise this stage exists to stop making, and AGENTS.md, `cmd_project.go:25/63` and `main.go` all now say "nothing left to start from". Tests only match `solo is on`, so nothing catches it.
- `AGENTS.md:69` wraps short — "claims next and nothing else, so" at 32 columns inside an otherwise ~100-column paragraph.
- `rotation.go:419` has the same ragged break in a doc comment ("one of / them holds").
- `rotation_test.go:919` says "A quarter of a second is thirty of its ticks" over `time.Sleep(300 * time.Millisecond)`.
- `parseProjectArgs` is shared with the path verbs, so `project solo` with no argument says "needs one path" for what is a name; the usage line right below says `<name>`.
- The `gave its place to` line (`rotation.go:520`) has no test asserting it.

## 5. Bottom line

The rotation half is done and should be taken. The solo half is narrowed from "any un-startable file freezes the machine" to "any un-startable file *with something depending on it* freezes the machine" — a real improvement, and the single-ticket cases the last review named are fixed and covered, but it is the same class of bug and it still needs a person to notice. Fix the transitive classification, fix the two sentences in `soloOnMessage`, and this is ready.

---

# coder - b5ff67235bb5

## What the ticket asked, and what the tree now does

One server watching several projects now decides **which project gets the next free claim slot**,
and it can be told to work one project through on its own.

- **Rotation** (`src/rotation.go`): one cursor over the queues the server polls, held by the
  server, moved to the project behind by a project that *claims*. A queue with nothing claimable
  in it is not in the running at all (a cheap name-listing answers that, per project per tick, and
  the queue asking is never asked twice for one answer). A claim that claimed nothing moves the
  cursor nowhere. A queue whose own tickets could not start is set aside for the rest of the round;
  a poll the *machine* refused is not, because that answer is the same for every queue.
- **Solo** (`src/cmd_solo.go` + `claimTurn`): `orc.ai project solo <name>` puts one queue in front
  of the cursor; the others take no new claims. It ends by itself, with a line in the log, when
  that project's own scan finds nothing left to start from; `solo off` ends it sooner. It is memory
  only - no config file - and `project list` and `status` ask the running server over loopback and
  print one extra line only when it is on. Runs already going elsewhere go on going, and a run in
  flight neither empties a queue nor fills one.

## The fault this stage fixed: a solo held open by a dependency chain

The rotation half was in the tree and correct. The solo's ending was not.

`nextTick` classified a ticket held by an unmet dependency as *stuck* or *waiting* by asking **where
the dependency's file sits** - in the queue, or parked in `blocked/`. A chain breaks that reading:
a bare ticket in the queue whose own frontmatter will not parse, or whose own dependency is parked,
is **in the queue and never starts**, so every ticket behind it is the same wait wearing a longer
chain. `waiting` outranks `stuck` in `claimTurn.scanned`, so `alpha-waiting → alpha-mid (bare) →
alpha-dep (blocked)` kept the solo on forever, with every other project on the machine behind a
chain that comes to nothing.

The fix (`src/mailbox.go`) makes the classification transitive within one scan:

- `heldWalk` records what the walk saw - the ids it read, the ids it **finished with** (unreadable
  frontmatter, an agent the config does not have, a dependency loop, a run that was refused), and
  the tickets it left waiting - and decides once, at the end of a walk that started nothing.
- `heldWalk.settle` is a fixed point, not a pass: the walk's order is priority then mtime then
  name, which is nobody's dependency order, so a dependent is met before its dependency as often as
  not. A ticket waiting on a dead end is one itself.
- Only a dependency that can actually still start - a ticket this walk read and did not finish
  with, or one whose files are in the queue - keeps the queue `waiting`. `dependencyParked` is the
  per-id half of the old whole-list question, memoised one resolve per id per walk (a chain of
  three asks three questions, not nine).
- The line that ends the solo names the **front of the chain**, not a ticket three links up it: the
  report emits tickets blocked on something out of the queue before tickets blocked on another
  queued ticket, and unreadable files are named before the walk even runs.

Same class, now handled in the same tick rather than never: a dependency the walk itself moved to
`blocked/` (agent not in the config, cycle), and a ticket waiting behind one.

## Tests

- `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` (rotation_test.go) extended to the
  two-link chain, with the *dependent* at the higher priority so the walk meets it first: the solo
  ends, beta is claimed from, the line names `alpha-mid.md` and the parked `alpha-dep`, names no
  `alpha-waiting.md`, and says "nothing left to claim" not once; both tickets are still bare.
- **New** `TestAWalkNamesTheEndOfAChainAndNotWhatHangsOffIt` (mailbox_test.go) drives `nextTick`
  straight, four shapes: chain ending in `blocked/`, chain ending in unreadable frontmatter, chain
  ending in a ticket the walk refused to `blocked/`, and the control - a chain whose end only waits
  on a slot, which is `waiting` with `stuck` empty.
- **New** `TestSoloReplacedByNameSaysWhichGaveWay` (rotation_test.go): the third way a solo ends,
  which had no test. A solo set over a solo ends the first, says which gave way once, does not say
  every project is claimed from again (one project is not), names the same project twice writes
  nothing, and the queue that gave way stays behind the solo.
- `TestProjectSoloWantsAName` now pins that `project solo` with no argument asks for "one project
  name or path", not "one path".
- Helpers: `queuedTaskDepsPrio` (a dependency list *and* the priority the walk orders by), and
  `walkLook` (one walk, gate held open or not).

**Mutation check**: with `settle` disabled, the new walk subtest fails on `waiting` and the e2e
test times out with the solo never ending - the reported fault, reproduced.

## Smaller items

- `soloOnMessage`, the `project solo` note and the `project` help block no longer promise the queue
  will be "empty"; they say the solo ends when its own scan finds nothing left to start from, and
  the help explains chains and replacement.
- `AGENTS.md`: the solo paragraph says the same, plus chains read to their end and a solo replaced
  by another; the ragged wrap in that paragraph is fixed. `rotation.go`'s header and
  `claimTurn.scanned` gained the chain rule and lost their ragged lines.
- `projectPathWording` → `projectArgWording`, verb-aware, because solo takes a name and only takes
  a path as the spelling that separates two projects of one directory name.

## Checks (from `src/`)

`go build ./...`, `go vet ./...`, `gofmt -l .` (nothing) and `go test ./...` all pass; also
`go test -race -count=2` over the solo/rotation/queue/reload/project subset. The tree is left
uncommitted: modified `AGENTS.md`, `src/{capacity_test,cmd_project,cmd_status,mailbox,mailbox_test,main,reload_test,serve_projects,serve_projects_test,server,workflow_test}.go`;
new `src/rotation.go`, `src/rotation_test.go`, `src/cmd_solo.go`, `src/cmd_solo_test.go`.

## Scope kept out

`agents.<name>.max` split per project, taking a project away from a running server while its
container is up, and persisting solo anywhere - all still the next tickets.

---

# review - 1f8c6c0830ba

# Review: share-slots-across-projects-080df90a

## Verdict

**I would take this as it stands.** Nothing blocks it. There is one sentence of documentation on new code that promises something the code does not do, which I would like fixed before it is merged forward, and four smaller things worth a line each in a comment or a message. None of them is a fault in behaviour I could produce.

`/work` is read-only, so every command below ran in `/tmp/review/src`, a copy made with `cp -r` and confirmed identical to `/work` by `diff -r` at the start and again at the end. `/work` was never written to — `git status` there still shows exactly the twelve modified files and four new ones, and no `.wtest`.

## 1. Checks

From `src/` in the copy:

| command | result |
| --- | --- |
| `go build ./...` | clean |
| `go vet ./...` | clean |
| `gofmt -l .` | prints nothing |
| `go test -count=1 ./...` | `ok github.com/CalebFrench 212.3s`, `ok .../docker`, `ok .../task` |
| `go test -race -count=1 ./...` | `ok github.com/CalebFrench 230.4s`, both subpackages ok |
| `go test -race -count=3 -run 'Turn or Solo or Rotation or Drain or Scan or Queue or Claim or Poll or Walk or ProjectList or ProjectSolo or StatusSays or Empty or FreeSlot' .` | `ok` — three rounds, no flakes |

CLI smoke run of the built binary with an empty `$HOME` (nothing listed, nothing listening):

- `project` prints the usage, naming `solo` and `solo off`.
- `project list` → `no projects are listed: orc.ai project add <path> watches one`.
- `project solo alpha` → exit 1, `alpha is no project on this machine's list`.
- `project solo off` → exit 1, `nothing answering on 127.0.0.1:8765: solo is a running server's memory, so start it (orc.ai serve) and ask again`.

One added comment line runs to 103 columns; the baseline already has six comment lines over 100 and one at 111, so that is in house range. No TODO, `nolint`, debug print or stray `panic` in the new or changed non-test code.

## 2. Acceptance criteria, one at a time

**1. With two projects and one free slot, the claims alternate.** **Met.** `claimTurn` holds one cursor (`src/rotation.go`); `claimed` moves it to the queue behind, `spentPick` does the same for a look that ran and wanted nothing, and a round ends at the cursor wrapping. `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` is the real thing: two queues, `agent.max` 1, one fake machine, both loops polling every 10 ms, three claims asserted as one project, then the other, then the first again — not in the order the goroutines happened to wake. `TestAProjectThatClaimedIsBehindTheProjectsThatDidNot` covers the cursor over a three-queue fixture, and `TestTheQueueThatAsksIsNotAskedTwiceForOneAnswer` that one look costs each queue one listing rather than two.

**2. An empty mailbox costs the rotation one directory listing, not a walk of a second mailbox.** **Met, with the cost stated honestly.** `queueHasClaimable` (`src/mailbox.go:432`) walks names only — no read, no parse, `fs.SkipAll` on the first plain file — and `claimTurn.nextIs` refuses a queue that fails it before it counts a single container. The comment is straight about the widening: the queue that asks is listed once for its own question and a queue down the line is listed once per look that reaches it, up to N listings per round, and a wasted look costs no slot since a round ends at the next claim anywhere. I read that as the ticket's "one directory listing" kept, and the trade written down where a reader would wonder.

**3. A claim attempt that fails does not move the cursor.** **Met.** `noRoom` is the machine's answer — `agent.max` reached, containers uncountable, the machine-wide lock held, or `claimTickOver` back from the walk — and it neither moves the cursor nor sets the queue aside, because that answer is the same for every queue. `TestAClaimThatClaimedNothingMovesTheCursorNowhere`, `TestALookTheMachineRefusedCostsNoTurn` and `TestAMachineThatFilledIsNotARoundThatHappened` pin it, and `serveMailbox` keeps the machine's two answers ahead of this project's own gates so a refusal can be booked to the right owner. The deliberate other half — an agent gate with no slot is *this* project's answer and does spend the pick — is what AGENTS.md now says in prose, and `TestAPollWithAQueueBehindItDoesAskTheDaemonFirst` covers the cost that buys.

**4. Solo drains one project while the others' tickets stay untouched.** **Met.** `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` is end to end over a real two-project rotation: solo goes on alpha, beta's running container is asserted still up, beta's *new* ticket is asserted `stillBare` in `active/` and absent from `blocked/` after thirty of beta's own ticks while the machine demonstrably had a free slot, every claim after that is alpha's, and when alpha runs out beta's waited-out ticket is claimed again. `TestSoloLeavesEveryOtherQueueAloneUntilItsOwnIsDry` covers the cursor at the unit level.

**5. The solo ends by itself, with a log line, when that project's own scan finds nothing it can start.** **Met — this is the part of the ticket that was actually hard, and it is answered in three pieces.**

- A queue with no bare task file is answered by the listing, no walk spent (`queueHasClaimable` → `ready` false → `endSolo`, "has nothing left to claim").
- A queue whose files a scan read and started nothing from reports a drained look and ends with the same words (`TestAScanThatStartedNothingEndsTheSoloByNamingWhatItFound`, control subtest).
- A queue held by tickets nothing will start ends naming one, and `heldWalk` is what decides it: unreadable frontmatter, a dependency parked in `blocked/`, and a ticket the walk refused (`claimLookOn`) are all dead ends, and `settle` runs the dead ends to a fixed point so a ticket waiting on a queued ticket that is itself stuck is stuck the same way.

`TestAWalkNamesTheEndOfAChainAndNotWhatHangsOffIt` pins the chain rule from all four shapes (end parked in `blocked/`, end with unreadable frontmatter, end the walk itself refused, and the control whose end only waits on a slot), and `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` runs the parked case end to end, asserts both tickets are left exactly where they were, and asserts the solo is over afterwards — which is what a person notices.

**6. `solo off` ends it sooner.** **Met.** `TestSoloOffEndsTheSoloBeforeItsQueueIsDry` (rotation), `TestSoloEndpointSetsOneProjectAndEndsIt` (HTTP), `TestProjectSoloOffIsAnsweredEvenWithNothingSoloed` (exit 0 and "solo was off; nothing to end" for the idempotent case, so a script does not stop on the second one).

**7. Setting a solo over a solo ends the first, saying which gave way.** **Met**, including both halves from the earlier round: `TestSoloReplacedByNameSaysWhichGaveWay` asserts the "gave its place to" line exactly once, that the queue that gave way is *not* back in the running, and that naming the same project twice is one solo that writes nothing.

**8. `project list` and `status` report it.** **Met.** Both ask the running server over loopback (`GET /solo`, a 2 s client, `fromLoopback` on the handler) and fall back to the report they gave before, line for line, when nothing answers — `TestStatusSaysWhichProjectIsClaimedFromAlone`, `TestStatusSaysNothingWhenNoServerAnswers`, `TestProjectListAddsTheSoloLineOnlyWhenSoloIsOn`, `TestProjectListPrintsThePathsWhenNothingAnswers`. `status -all` prints the one line once, before the per-project blocks.

**9. Solo is in memory; nothing is written to a config file.** **Met.** The state is two fields on `projectTurn`, and the rotation itself is one `claimTurn` built in `newProjectServer` (`src/serve_projects.go:182`) that a reload never replaces. `TestProjectSoloTellsTheServerAndSaysNothingWasWritten` compares the machine's `config.yaml` byte for byte before and after an accepted solo, which is the promise stated as a test. No test drives a reload with a solo on; I do not think that is a hole worth a test of its own, since the state has nowhere to leak to and the reload-adjacent risk that would actually bite is covered from the other side (below).

**10. A name not on the list is refused.** **Met**, on both ends: the CLI checks the name against the machine's own list before it opens a socket (`TestProjectSoloRefusesAProjectTheMachineDoesNotList`), and the server refuses it again (`TestSoloEndpointRefusesANameTheListDoesNotHold`; `TestProjectSoloReadsItsNameAgainstTheListTheServerWorks` covers one directory listed twice and the absolute-path spelling). `TestASoloIsRefusedOverAProjectTheServerHoldsButDoesNotPoll` is the right extra refusal — a project on the list whose loop is not running answers 400 with "not being polled", the solo stays off, and the same word is taken once the loops are going — because a queue with no loop never says it is empty, so a solo there could not end. `TestSoloEndpointsAnswerOnlyTheLoopback` and `TestSoloRoutesAreMountedOnlyOnAServerWithAListOfProjects` keep the endpoint to this server's loopback.

The ticket's finer promises are met too. A queue waiting on an agent's slot, or on a save still landing, is a queue still working and the solo waits on it: at the walk, in the subtest "a chain whose end only waits on a slot"; at the rotation, where `scanned` with a waiting look is asserted not to end a solo; at the listing, where `passed.young` counts a file inside the save grace as arriving (`TestEligibleTasksOrdersByPriorityThenArrival`); and end to end, where the solo is asserted still on with alpha's second ticket bare and waiting for a slot. A run already going in another project is neither stopped nor waited for — the big e2e checks beta's container is still up at the end of it. And the empty-queue probe is deliberately wide in the direction that matters: a queue pronounced empty while it holds a ticket a moment from claimable would end a solo a second early.

## 3. Is what was written correct?

Yes, and the tests are load-bearing rather than decorative. I checked that in a second scratch copy (`/tmp/mut`), reverting each mutant afterwards; that tree is now byte-identical with the review copy again.

| mutation | caught by |
| --- | --- |
| `heldWalk.settle`'s fixed-point loop removed (one pass only) | `TestAWalkNamesTheEndOfAChainAndNotWhatHangsOffIt` fails **and** `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` times out |
| the order of naming queued vs. out-of-queue stuck dependencies swapped | the chain test fails, and the end-to-end solo names the dependent ticket instead of the end of the chain |
| `turn.scanned(seen)` removed from `serveMailbox` | `TestSoloOverAQueueNothingCanBeStartedFromEndsAndSaysSo` times out |
| `scanned`'s `if l.waiting { return }` removed | `TestAScanThatStartedNothingEndsTheSoloByNamingWhatItFound` fails **and** the big solo e2e fails, with beta's ticket claimed while alpha was soloed |

All four change a real assertion, and the last two are exactly the ticket's own promise.

Other things I checked for a hole and did not find one:

- `held.read` and `held.deadEnds` are keyed by `task.Stem`, and `unmetIDs` carries ids `task.Resolve` derived the same way, so a dependency links to what the walk knows about it. No stem-versus-frontmatter-id mismatch.
- A ticket the walk *moves* to `blocked/` (no agent, dependency refused) and a ticket it *refuses* (`claimLookOn`) are both marked `finishedWith`, so they are dead ends and are not themselves reported once their files are gone. The subtest where the walk reaches the chain from the un-startable end is the proof.
- A walk that stops partway — at a claim, or at the machine — never calls `held.report`, so no verdict is written about a queue that was not read to the end, and `claimTickOver` neither spends a pick nor ends a solo.
- A solo whose queue will never ask the question that ends it — an entry in the rotation that no loop polls — is ended by the next look from any queue, with a log line of its own (`TestASoloOverAQueueNobodyPollsEndsRatherThanHoldingEverything`). That is the guard on the one solo that could otherwise last for ever, and the server closes most of that door earlier by refusing such a name outright.
- `serveMailbox` takes its turn *before* it counts anything, so a solo that has run out ends on a tick whether or not this project's agents are busy; and a server watching one project keeps the order of questions it always had and still never reaches the daemon when its own gates are full (`TestAPollNothingIsRotatingAboutNeverAsksTheDaemon`).

Two more, both checked: `claimStarted` comes back from `nextTick` only from a real claim in `claimAndStart`, so a tick books a turn only when it won one; and `eligibleTasks` discarding its `WalkDir` error is pre-existing (`src/mailbox.go:317`, `_ =`, unchanged from `HEAD`), which is the whole of finding 1 below.

## 4. Anything outside the ticket?

Nothing. Twelve files modified, four added, all in scope: `rotation.go`/`rotation_test.go` and `cmd_solo.go`/`cmd_solo_test.go` are new; `mailbox.go` carries the scan's three-way report; `serve_projects.go` owns the cursor and the loopback endpoints; `server.go` mounts them; `cmd_project.go` and `cmd_status.go` are the two reports; `main.go` is the command table. The four touching-a-signature test edits (`capacity_test.go`, `reload_test.go`, `workflow_test.go`, `serve_projects_test.go`) are the `serveMailbox`/`runMailboxLoop` parameters, and `stubMailboxLoop` keeps its old shape behind a wrapper with a comment saying why the stub does not need a turn. Existing assertions were strengthened, not loosened: `TestEligibleTasksOrdersByPriorityThenArrival` gained `passed.unreadable` and `passed.young` checks and dropped none.

AGENTS.md is updated in the right place: the "the ticket after this one" sentence now names only the per-project split of `agents.<name>.max`, and three paragraphs describe the rotation, the solo and its three endings, including that `serve` and `project add|remove|list|solo` are machine commands. There is no other command documentation in the repository to keep in step, and nothing outside these files asserts the usage text.

## 5. Style

It reads like the surrounding code, which is the test that matters here: prose comments that argue *why* and name the failure each branch exists to avoid, reasons given in the refusal text rather than a code, and log lines in the register the rest of the server uses (`solo: on over %s, claimed from again`, `solo: over %s: it has nothing left to claim`, the stuck line naming the ticket and its reason). `scanLook`, `walked`, `heldWalk`, `claimResult` and `room` are the same kind of small exhaustive enum with a `String` and a paragraph each. The one place I would push back on the writing is finding 1, and it is a sentence rather than a shape.

## 6. Worth changing, none of it blocking

1. **`queueHasClaimable`'s last sentence promises a report that does not happen** (`src/mailbox.go:430`): "A queue that cannot be listed at all is not a queue with work in it, *and the scan that would have met that fault says what it is*." It does not. `eligibleTasks` discards its `WalkDir` error (`src/mailbox.go:317`, `_ =`), `queueHasClaimable` discards its own, and nothing in `serveMailbox` or `serve_projects.go` logs a queue it could not read. So a project whose `active/` is unreadable, or briefly not there, is silently inert — and under a solo it is also the ending that fires, "has nothing left to claim", about a queue nobody could read. The behaviour is pre-existing and I am not asking for it to change; the sentence is new, and should either be dropped to what is true ("…and nothing says so: the queue reads as empty") or made true by logging the walk error once per queue in the scan. Same class as the two doc findings from the earlier rounds, so worth fixing before the next person trusts it.
2. **A daemon hiccup ends a solo, and now it ends a chain with it.** `claimLookOn` includes "a create the daemon turned down for the first time in this walk" (`roomLookOn`), which is booked as `heldBy(path, "which was refused a run")` plus `finishedWith(path)` — so a transient refusal at the head of a chain ends the solo and reports everything behind it as not startable. The ticket lists "a run that was refused" among the endings and the line names the ticket, so this is the chosen trade and I would not re-open it; a clause in the `claimLookOn` comment saying that a first-refusal-in-a-scan can be the daemon having a bad second, and that a solo therefore ends on it, would save the next reader the chase.
3. **A solo over a queue whose every ticket is stuck waits for the machine, not for a person,** for as long as the machine's answer lasts: `agent.max`, an uncountable docker, or the machine-wide lock held by another server all return before any walk, so no verdict is reached and the solo holds. That follows AGENTS.md ("what ends a solo is a ticket waiting on a person, never one waiting on the machine") and is bounded by whatever is holding the lock, so it is a note and not a defect.
4. **`project solo`'s no-server message also prints when something *is* answering** but answers 404 or non-JSON — a server binary from before this ticket on that port. The parenthetical carries the truth (`the answer from 127.0.0.1:8765 is not the JSON …`), so a person is not misled far. Only worth touching if that message ever gets a test of its own.
5. Tiny: the `switch result` in `serveMailbox` has no case for `claimAgentWaits`, because `nextTick` absorbs that answer into its own `noRoom`/`waiting` bookkeeping and never returns it. The comment above the switch is accurate — it says every answer *the walk can end on* is named — but half a line naming `claimAgentWaits` as the one `claimResult` a walk cannot end on would stop the next reader hunting for a missing case.

---

# coder - 682bf6d6a825

## What this stage was

The rotation and the solo were already in the tree and correct — the last review took them and listed five things
worth changing, of which three were actionable and all three were documentation on new code: a sentence promising a
log line that is never written, a missing clause about a transient daemon refusal ending a solo, and a `switch`
comment that left a reader hunting for a missing case. This stage closed those three, changed no behaviour, and left
the tree uncommitted.

## Files changed by this stage

One file: `src/mailbox.go`. Four comment blocks, no code.

**1. `queueHasClaimable`'s last paragraph — the false promise, replaced with the truth.** It read "A queue that
cannot be listed at all is not a queue with work in it, and the scan that would have met that fault says what it
is." It does not: `eligibleTasks` discards its `WalkDir` error (`_ =`), `queueHasClaimable` discards its own, and
`grep -rn log.Printf src/serve_projects.go` plus the poll path in `mailbox.go` turned up no line anywhere naming a
mailbox that could not be read. The paragraph now says what happens instead — an unreadable `active/` reads as an
empty one, quietly; the project is never claimed from; and under a solo that is also the ending that fires, `"has
nothing left to claim"`, said of a queue nobody could read — and keeps the argument for why that direction is the
chosen one (a machine freed rather than every other project held off by the same fault turned outward; a directory
replaced mid-walk is gone by the next tick) while saying plainly that when the fault is real the answer is not a
diagnosis. Third review round on a form of this same sentence, so it is now written to be true rather than
reassuring.

**2. `eligibleTasks` — one comment at the dropped fault**, naming both walks and pointing at the end of
`queueHasClaimable` for why nothing says which case it met. The `_ = filepath.WalkDir` line predates this ticket;
the reference does not, and a reader who follows the new sentence should land on the place the fault disappears.

**3. `claimLookOn`'s const doc — the transient-refusal consequence, written down.** Two new paragraphs: the create
the daemon turned down is the one of that answer's three reasons that may not be the ticket's own (`roomLookOn`
hedges the same way: "the reason may well be this ticket's own"), it is booked as the ticket's anyway because the
answers that really are the machine's have their own paths — `roomAgentFull`, `roomMachineFull` — and a walk that
treated a create refusal as one of them would stop at a hiccup with every ticket behind it unread; and what that
costs, on the record — a walk ending that way reports the ticket as one its scan could not start, so a solo over
that queue ends on that tick and names a ticket that would have run a second later, unless something else in the
same walk is waiting. Ending is stated as the chosen direction, with the reason.

**4. The `switch result` comment in `serveMailbox` now names `claimAgentWaits`.** It said "every answer the walk can
end on is named", and a reader counting four `claimResult` values and three cases went looking for a missing one.
Verified before writing it: `claimAgentWaits` is returned only from `claimAndStart` (`mailbox.go:1199`, `1239`),
never from `nextTick`, which absorbs it — agent has no room, queue marked waiting, next ticket asked — so by the
time a walk returns anything it is one of the three named cases.

## Left alone, on purpose

The review's items 3 and 4 were notes about chosen behaviour, not faults, and I changed neither.

- A solo over a queue whose every ticket is stuck holds while the machine itself refuses (`agent.max`, an
  uncountable docker, another server on the agents lock), because no walk runs so no verdict is reached. That is
  what `AGENTS.md` says ("what ends a solo is a ticket waiting on a person, never one waiting on the machine") and
  it is bounded by whatever holds the machine; re-wording that sentence to cover the delay would make it worse.
- `soloNoServer`'s message also prints when something answers 404 or answers non-JSON (an older server on that
  port). The parenthetical carries the truth, and the review asked for it to be touched only alongside a test of
  its own, which this stage did not add.

Nothing else moved: no code, no config, no templates, no `task/` or `docker/`, no AGENTS.md edit (its solo
paragraph already describes the three endings correctly), and none of the out-of-scope work — per-project
`agents.<name>.max`, taking a project away from a running server, persisting solo.

## Verification, from `src/`

- `go build ./...` clean, `go vet ./...` clean, `gofmt -l .` prints nothing.
- `go test -count=1 ./...` — `ok github.com/CalebFrench 211.918s`, `ok .../docker`, `ok .../task`.
- `go test -race -count=2 -run 'Solo|Rotation|Turn|Queue|Claim|Poll|Walk|Drain|Scan|Project|Status' .` — ok, 99.9s.
- Built binary against an empty `$HOME`: `project solo alpha` → exit 1, `alpha is no project on this machine's
  list: nothing is listed: orc.ai project add <path> watches one`; `project solo off` → exit 1 with the
  `nothing answering on 127.0.0.1:8765` sentence; `project list` → the empty-list line, exit 0. Matches the
  previous review's smoke run.
- Every factual claim I wrote was checked against the code first, not against the earlier reviews: no log line
  names an unreadable mailbox; `roomLookOn`'s own hedge is the wording quoted; `claimAgentWaits` has no path out of
  `nextTick`.

## For the next agent

`git status` is exactly twelve modified files and four new ones (`src/rotation.go`, `src/rotation_test.go`,
`src/cmd_solo.go`, `src/cmd_solo_test.go`), nothing committed, no `.wtest` in the tree. The rotation half and the
solo half are both reviewed and accepted; the only thing a reviewer should re-check here is that the four new
comment paragraphs are true, since they are the whole of the change.

Two known-open things that are tickets, not defects in this one: a mailbox that cannot be listed is inert in
silence — the behaviour predates this work, and it is now documented at both walks rather than logged; logging it
once per project (the way `claimTurn.warnUnwatched` logs once per queue) is the fix, and it wants a fault-injection
hook, since `chmod` is no obstacle to a root container. And the ticket that was always after this one: splitting
`agents.<name>.max` per project.

---

# review - f6ac7c1acee2

## Verdict

**Take it.** The rotation and the solo do what the ticket asks, they pass every check the repository runs, and they are written in the house style. I have one small test addition I would ask for before merge (a three-link dependency chain, finding **A** below) and four wording nits (**B**–**E**) that do not block. Nothing I found is a behavioural defect.

Reviewed as a review: no file in `/work` was touched. `/work` is read-only (`touch /work/.wtest` → `Read-only file system`, and no `.wtest` exists), so every command ran in a scratch copy — `/tmp/review/work` (verified `diff -r` identical to `/work/src`) and `/tmp/mut` for the destructive mutation probes.

## 1. Does it do what the ticket asks

| Criterion | Where | Verdict |
|---|---|---|
| One cursor, moved to the project behind the one that claimed | `claimTurn.claimed` (`rotation.go:158`), `nextIs` walk from `view.cursor` | met; cursor moves only on a claim |
| A queue with nothing claimable is not in the running, and costs only a listing | `nextIs`'s `!ready(id)` early return; `queueHasClaimable` is `filepath.WalkDir` over names only, `fs.SkipAll` at the first plain file; `turnView.probes()` memoises one probe per queue per look | met |
| Nothing claimable means the *active* queue, not the project tree | `servedProject.root = cfg.Mailbox.Active` (`serve_projects.go:419`), so `blocked/` and `complete/` cannot make an empty queue look busy | met |
| With one free slot and two busy projects, claims alternate | `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` (e2e, one machine slot, real `queueHasClaimable` probes) | met |
| A claim that fails does not advance the cursor | `spentPick` sets `passed[id]` and leaves `cursor`; `nextIs` closes a spent round via `t.round == view.round` and only then | met, and the round/cursor split is the right shape |
| A queue whose own tickets cannot start is set aside for the round; a poll the *machine* refused is not | `spentPick` vs `noRoom` (clears `passed`, bumps `round`, leaves cursor) | met |
| `project solo <name>`: only that project is scanned | `nextIs`: `if solo != id { return false }` before any listing or container count | met |
| Solo ends by itself when nothing is left to start from | two endings: the cheap one (`!ready(id)` → `endSolo(id, "has nothing left to claim")`) and the walk's (`claimTurn.scanned`, `drained`) | met |
| Solo does not wait on the soloed project's own runs, and stops nothing already running | `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` asserts beta's run stays up, alpha's solo ends while alpha's run is still in flight, and beta is claimed from again unasked | met |
| `solo off` ends it sooner | `soloHandler` → `sw.soloOff()`; `TestSoloOffEndsTheSoloBeforeItsQueueIsDry` | met |
| A solo over a solo names which gave way | `endSolo` message; `TestProjectSoloOffIsAnsweredEvenWithNothingSoloed` | met |
| One line in `project list` and `status`, only when solo is on | `statusOne` (`soloReportFor` for one project, `soloReportLine` once for `-all`), `listProjectsTo` | met, one request per report, not two |
| Memory only; a restart forgets it; a server that is not running cannot be told | `cmd_solo.go` writes nothing; `TestProjectSoloTellsTheServerAndSaysNothingWasWritten` | met |
| On/off logged once | `solo: on: …` / `solo: over: …`, both asserted "said once" | met |
| Unknown name refused; a project held but not polled refused | `soloTarget` against `onceEach(...)` on both ends; `projectServer.soloOn` → `claimTurn.watched`; `TestSoloEndpointRefusesANameTheListDoesNotHold`, `TestProjectSoloRefusesAProjectTheMachineDoesNotList` | met |
| A chain is read to its end | `heldWalk` + `settle` (fixed point) + `report`'s queued-last ordering | met in the code; see **A** for the test |

There is no stuck-solo hole: the soloed queue is asked every tick whatever its names say, an empty directory ends it cheaply, and a solo naming a queue that left the rotation is ended inside `nextIs` ("is not being watched by this server, so nothing is asked whether it has anything left to claim").

## 2. Is it correct

Run from `src/` in the scratch copy, identical to `/work`:

- `go build ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — prints nothing
- `go test ./...` — `ok github.com/CalebFrench 211.969s`, `ok …/docker`, `ok …/task`, exit 0
- `go test -race ./...` — `ok github.com/CalebFrench 230.261s`, exit 0
- Timing stability: `-count=3` over the e2e rotation/solo tests (`TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn`, `TestAnEmptyQueueHoldsUpNothing`, the two drain tests, the two daemon-count tests) — `ok`, no flakes.

**`TestSuitePassesUnderAmbientGitEnv` — classified, not a defect.** It failed once in an earlier mutated scratch copy. On the submitted tree it passes: `--- PASS: TestSuitePassesUnderAmbientGitEnv (106.23s)`. The earlier failure was that test doing its job — the nested `go test ./...` in the mutated copy included my own deliberately-failing probe file.

**Mutation testing** (all in `/tmp/mut`, restored afterwards; `/tmp/mut` now compares identical to `/work`):

| Mutation | Caught? |
|---|---|
| rotation/solo disabled (`if t.solo == "" && len(t.order) < 2` → `if true`) | yes |
| cursor stays on the claimer (`t.cursor = i % len(t.order)`) | yes — 6 tests, incl. `the second claim came from "beta", want "alpha"` |
| the walk's look never reported to the turn (`turn.scanned(seen)` dropped) | yes |
| the cheap `ready` probe never ends a solo | yes |
| `heldBy` reporting order reversed (queued-first) | yes |
| **`heldWalk.settle` reduced to a single pass** | **no** — see **A** |

Scope: the changed set is exactly `AGENTS.md`, `src/mailbox.go`, `src/rotation.go`, `src/rotation_test.go`, `src/cmd_solo.go`, `src/cmd_solo_test.go`, `src/serve_projects.go`, `src/serve_projects_test.go`, `src/server.go`, `src/main.go`, `src/cmd_project.go`, `src/cmd_status.go`, plus three call-site updates for the new `serveMailbox(..., turn *projectTurn)` parameter (`capacity_test.go`, `reload_test.go`, `workflow_test.go`). Nothing unrelated was tidied, renamed or reformatted. The last stage's claim holds: the four comment blocks it describes (`queueHasClaimable`'s unreadable-queue paragraph, `eligibleTasks`' pointer to it, `claimLookOn`'s daemon-refusal paragraph, `serveMailbox`'s result-switch note) are all present and all accurate to the code beside them.

## 3. Style

Consistent with the surrounding code: prose comments that argue *why* and name the wrong reading they prevent, behaviour-named tests (`TestALookTheMachineRefusedCostsNoTurn`), fixtures with helpers that say what a step means (`wants`, `looked`, `refusedByTheMachine`), and failure messages that print the state promised from. Long lines in the new files are `log.Printf` string literals, which is what the existing long lines in `mailbox.go` and `serve_projects_test.go` are too. `soloHandler`/`soloStateHandler` follow `reloadHandler`'s loopback rule, and `newMCPServer` mounting them only for a `soloSwitch` side (404 otherwise) matches how the reload route is treated.

## 4. What I would like changed

**A. Pin the fixed point with a three-held-link chain (the one I'd ask for).** `heldWalk.settle`'s outer loop is load-bearing — "the decision is a fixed point rather than a pass" — but nothing in the suite reaches a depth where a pass differs from a fixed point. Replacing the loop with one pass keeps the whole suite green: `TestAWalkNamesTheEndOfAChainAndNotWhatHangsOffIt` passes because its chain is two held links, and `report` re-asks `deadEnd` *after* `settle`, which papers over one propagation step. At three held links the difference is the criterion: with one pass, `alpha-waiting → alpha-mid → alpha-low → alpha-dep(parked)` answers `seen.waiting = true` and names only `alpha-low`, i.e. a solo over that queue never ends and every other project on the machine waits behind it.

Verified both ways with a scratch-only test: passes on the submitted tree, fails with the loop removed. Add this subtest to `TestAWalkNamesTheEndOfAChainAndNotWhatHangsOffIt` in `src/mailbox_test.go`:

```go
	// Three links of a chain in the queue, met from the wrong end. Two links pass with a single
	// pass over the held set, because report re-asks deadEnd once settle is done; it is the third
	// link that needs the fixed point, and it is the one that decides whether a solo ends.
	t.Run("three links of a chain that ends in blocked", func(t *testing.T) {
		cfg, active, blocked := queuedCfg(t, coder)
		depTicket(t, blocked, "alpha-dep")
		queuedTaskDepsPrio(t, active, "alpha-low", "coder", 3, []string{"alpha-dep"}, old)
		queuedTaskDepsPrio(t, active, "alpha-mid", "coder", 2, []string{"alpha-low"}, old)
		queuedTaskDepsPrio(t, active, "alpha-waiting", "coder", 1, []string{"alpha-mid"}, old)

		got, seen := walkLook(t, cfg, true)
		if got != claimLookOn {
			t.Errorf("the walk = %v, want a look that reached the end of the queue", got)
		}
		if seen.waiting {
			t.Errorf("every held ticket here waits on a dead end, so nothing here will yet start: %q", seen.stuck)
		}
		if !strings.Contains(seen.stuck, "alpha-low.md") {
			t.Errorf("the walk named %q, want the end of the three-link chain", seen.stuck)
		}
		for _, up := range []string{"alpha-mid", "alpha-waiting"} {
			if strings.Contains(seen.stuck, up) {
				t.Errorf("the walk named %s, a ticket up the chain: %q", up, seen.stuck)
			}
		}
	})
```

**B. `scanLook.stuck`'s field doc contradicts the code it documents.** `mailbox.go` says "Where a chain of tickets is stuck this is the front of it", while `heldWalk.report`, `AGENTS.md` and `project help` all say the line names the *end* of the chain — and `report` deliberately reports the `queued == false` blockers first to get the end. Reword the field to "the end of it" (or "the deepest held ticket, the one a person can move") and drop the now-redundant "because the end of a chain is what a person has to go and move".

**C. `AGENTS.md` overstates the machine's side.** "what ends a solo is a ticket waiting on a person, never one waiting on the machine" is stronger than `claimLookOn`, whose own comment says the first create refusal "is the daemon having a bad second as easily as it is the bind source that exists only for this ticket" and records the cost: "a solo over that queue ends on that tick and names a ticket that would have run a second later". `claimTickOver` — `agent.max`, an ungiven lock, uncountable containers, no mintable run id — genuinely never ends a solo. Suggest narrowing the sentence to that, e.g. "what ends a solo is a ticket no tick here will start, never the machine having no room for one".

**D. `project help`'s list of ending causes is short one.** It names "a dependency parked in blocked/ or frontmatter nothing can read"; the code's third cause, `heldBy(path, "which was refused a run")` (plan will not build, create turned down, claim lost), is what `AGENTS.md` lists and what the ending line will print. Add it, or the reader who sees `solo: over: … alpha-x.md, which was refused a run` has a word the help never gave them.

**E. `statusOne`'s comment says one thing twice.** The paragraph beginning "A -all does not say whose project the report is standing in" and the one beginning "The two spellings of the question are asked apart because they are two questions" are the same sentence twice, with no blank comment line between them (so godoc reads them as one paragraph). Keep the second, which adds "asking both and keeping one would be two requests to the same port". Also `*this*` is the only markdown emphasis I could find in a non-test comment in the package; drop the stars.

**F. Optional.** `TestOneFreeSlotBetweenTwoProjectsGoesToThemInTurn` uses two tickets per project. The criterion says "regardless of backlog size"; the mechanism makes that structural and `TestSoloDrainsOneProjectAndLeavesTheOthersTicketsAlone` has an asymmetric backlog, so this is only about the words in the criterion. Splitting a backlog 5/1 on one side would say it directly.

## 5. Tree state

`/work` is byte-for-byte as handed. `HEAD` is `b71ad14 Merge branch 'serve-every-project-from-one-server-b75123ed'`; `git status --porcelain` lists exactly the twelve modified and four untracked files above and nothing else; no `.wtest` and no other stray file. The digest of the change set (`git diff` plus the sha256 of the four new files) is `5ea08e160b275d68c64a75b3f5e297b0170fa15af564d7e35de4b1b3770cabe8`, identical before and after this review's commands, all of which ran in `/tmp/review/work` and `/tmp/mut`.

---

# orc.ai (cancel) - bca2b275b26e

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: bca2b275b26e
Log: /home/cfrench/src/orc.ai/logs/share-slots-across-projects-080df90a/coder-bca2b275b26e.log

---

# commit - 43a503c10908

# Committed and rebased onto `main`

## Final state

```
db9d82d Share claim slots across projects: a rotation, and a solo mode
7a220cb Merge branch 'a-project-that-is-not-fully-watched-4e842e53'   <- main
5410ffd Make an unservable project a marked, non-fatal state, and end a removed project with its last run
```

`git rev-list --count main..HEAD` is `1`, `git merge-base --is-ancestor main HEAD` is true, the
branch is `share-slots-across-projects-080df90a`, `git status --porcelain` is empty, and no rebase
is in progress. Nothing was pushed and no pre-existing history was rewritten.

## The commit

One commit, `db9d82d` ("Share claim slots across projects: a rotation, and a solo mode"), 17 files,
+4091/-90: `AGENTS.md`, the four new files (`src/rotation.go`, `src/rotation_test.go`,
`src/cmd_solo.go`, `src/cmd_solo_test.go`) and the twelve modified ones (`cmd_project.go`,
`cmd_status.go`, `main.go`, `mailbox.go`, `serve_projects.go`, `server.go` and the test files). Only
this task's work is in it - the worktree held nothing else, build output included.

All Go commands were run from `src/` with `GOCACHE=/tmp/.cache/go-build`.

## Checks before the rebase (baseline, on the un-rebased commit `30da8e7`)

* `go build ./...` clean, `go vet ./...` clean, `gofmt -l .` printed nothing.
* `go test -count=1 ./...` passed: `ok github.com/CalebFrench 212.092s`, `ok .../docker`,
  `ok .../task`.

## The rebase onto `7a220cb`

Two files conflicted; both were resolved by hand, keeping each side.

* `src/cmd_project.go` - `main`'s newer header and `listProjectsTo` comment (project configs are read
  to mark unservable projects with `!`) and this task's (solo is asked of the running server rather
  than written to a config, and adds one line to the report) are now both in the file, and both
  behaviours are in the code: `project list` prints main's fault marks and this task's solo line.
* `src/mailbox.go` - this task changed `nextTick` to return a `scanLook` beside the `claimResult` and
  restructured the tick around the held walk; `main` added the mid-walk `rec.claimsStopped()` check
  that leaves even the tickets a walk would have moved. The check now sits inside the new loop and
  returns the new second value (`return claimTickOver, seen`), with a comment on why a walk stopped by
  a removal is `claimTickOver` and not a held look.
* Knock-on from the merge: main's `src/project_faults_test.go` called `serveMailbox` with the old
  argument list, which no longer compiles against this task's `turn *projectTurn` parameter. Two call
  sites gained the `nil` the other test files already pass.

## Checks after the rebase

`go build`, `go vet` and `gofmt -l .` were clean; `go test -count=1 ./...` failed three tests. The
baseline passed, so all three were the rebase's and all three are fixed inside this commit.

* `TestProjectListAddsTheSoloLineOnlyWhenSoloIsOn` and
  `TestProjectListPrintsThePathsWhenNothingAnswers` - the fixture `namedProject` made directories with
  no `config.yaml`, which was a listed project before `main` and is a *set aside* project after it,
  printed as `! <dir> no config.yaml ...`. Fixed in the fixture rather than in the expectations:
  `namedProject` now writes the empty config through main's own `writeProjectConfigFile`, so a solo
  test reads a solo report and main's fault marking is untouched (its own list tests still pass).
* `TestSuitePassesUnderAmbientGitEnv` was downstream of those two, not a third fault; it passes with
  them.

Final run on the tree as committed: `go build ./...` clean, `go vet ./...` clean, `gofmt -l .` empty,
`go test -count=1 ./...` all `ok` (`github.com/CalebFrench 214.836s`).

## One interaction no test covered, also fixed here

The merge produced a state neither branch had on its own. `main`'s removal leaves a project off the
list *with the server going on*: its claims stop, its mailbox is left exactly as it stands, and its
loop ends with its last run. This task's rotation had one way in - `watch`, at the loop starting - and
no way out, because no loop used to end while a server served. So the removed queue stayed in `order`
and kept answering "do you have anything claimable" yes, to nobody: the candidate walk gives first
pick to the first ready queue that has not had its look, and a queue that is never asked neither
spends its pick nor claims, so the round never closes.

That was confirmed before fixing it, with a throwaway probe in a scratch copy (`/tmp/mut`, not the
tree): with two watched queues, once the never-polled one held the pick, `nextIs` refused the other
every single time.

The fix is this task's own, and it restores the invariant `claimTurn.order` already documented:

* `claimTurn.unwatch(dir)` (`src/rotation.go`) takes a queue out, clears its probe, its set-aside
  mark and its warning note, fixes the cursor over the list that moved under it, and ends a solo that
  named it - with the reason in the log, since what ends a solo is that queue's own scan and a queue
  with no loop runs none.
* `projectServer.pendingRemoval` (`src/serve_projects.go`) calls it under `ps.mu`, next to the watch
  that refuses to restart a project whose claims stopped, so no re-watch can straddle it.
* Two tests: `TestAQueueThatStoppedBeingPolledHoldsNothing` (rotation level, three queues, three
  ticks) and `TestARemovedProjectLeavesTheRotationAndTheSoloThatNamedIt` (`project_faults_test.go`, a
  real two-project server, a solo on the project being taken off, then `reload`). The second is
  load-bearing: deleting the `unwatch` call in a scratch copy makes it fail.
* `AGENTS.md` says both, in the rotation paragraph and the solo paragraph.

## Not done

Not pushed, no force, no `--ours`/`--theirs`, no pre-existing commit touched, no unrelated file in the
commit. One leftover: the worktree's gitdir still holds a `REBASE_HEAD` ref from the rebase - git
reports no rebase in progress and the next rebase replaces it, and clearing a ref in `/repo.git` looked
like a worse idea than leaving it.
