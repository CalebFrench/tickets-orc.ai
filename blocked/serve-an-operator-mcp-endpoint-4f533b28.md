---
id: serve-an-operator-mcp-endpoint-4f533b28
agent: coder
priority: 5
depends-on:
  - print-a-ticket-and-its-submissions-705d9154
  - give-task-new-a-ticket-body-0fe3acf4
  - limit-project-add-to-a-root-c9bdae2f
history:
  - {run: a3f3a9839b07, agent: coder, start: "2026-12-29T23:55:03.905601652Z", end: "2026-12-30T02:52:39.988259118Z",
    exit: 0}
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
