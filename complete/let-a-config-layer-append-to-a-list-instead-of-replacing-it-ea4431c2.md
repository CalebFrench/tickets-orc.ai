---
id: let-a-config-layer-append-to-a-list-instead-of-replacing-it-ea4431c2
agent: commit
priority: 4
decisions: 2
history:
  - {run: 37020b094b32, agent: coder, start: "2026-11-19T20:11:20.704697794Z", end: "2026-11-19T21:18:44.201981923Z",
    exit: 0}
  - {run: 982c72b44e74, agent: review, start: "2026-11-19T21:18:45.449098173Z", end: "2026-11-19T21:41:02.775613031Z",
    exit: 0}
  - {run: 3f3ec715e8ff, agent: coder, start: "2026-11-19T21:41:05.577080247Z", end: "2026-11-20T03:45:24.98419631Z",
    exit: 143, cancelled: true}
  - {run: cc0227b91410, agent: coder, start: "2026-11-20T03:45:37.654822202Z", end: "2026-11-20T04:02:40.728988759Z",
    exit: 0}
  - {run: 97c197f1fb4a, agent: review, start: "2026-11-20T04:02:41.871392094Z", end: "2026-11-20T04:25:41.68510917Z",
    exit: 0}
  - {run: bc7a7798f97a, agent: commit, start: "2026-11-20T04:26:07.224991842Z", end: "2026-11-20T04:51:00.736290903Z",
    exit: 0}
---
# let a config layer append to a list instead of replacing it

## Description

Layers merge per type, and lists are the odd one out: a scalar is overridden, a map is merged per key,
and a list is **replaced whole**. That is why `docker.mounts` has to be repeated in full in every
project's config even when the only thing that differs is the absolute path of two generated files -
the machine's defaults cannot be inherited and extended, only thrown away.

A layer should append by default, with two tags to say otherwise, which is the vocabulary Compose taught
people for exactly this problem.

## Acceptance criteria

- A layer that names a list without a tag **appends** to what the layers below accumulated. A duplicate
  `target` from the lower layer is replaced by the higher one, so a project can override one mount
  without repeating the rest.
- `!override` on the sequence replaces the accumulated list with exactly its entries.
- `!reset` on the sequence clears the accumulated list; the sequence must be empty, since "clear then
  add these" is what `!override` means, and accepting both would make the two tags the same tag.
- It applies to `docker.mounts` and `agents.<name>.mounts`, and to nothing else. `agents` itself stays a
  map merged per key, with an incomplete agent still refused
  (`TestIncompleteAgentOverrideIsRefused`): half an agent is worse than a whole one, and per-field
  merging is how you get half an agent.
- `validateMounts` is unchanged: it still refuses two mounts at the same target *within* one list. The
  cross-layer duplicate is resolved by the merge, before validation runs.
- The default flip is recorded where a reader can see it: the doc comment on `Mounts` says layers append,
  and the existing `TestMountListsReplaceWholeAcrossLayers` becomes the `!override` case rather than
  being deleted.
- Tests: no tag with global + project entries yields the union in layer order; a project entry at a
  target the global layer set wins and the global one is gone; `!override` discards the global list;
  `!reset` (empty) leaves none; `!reset` with entries is refused; the same four cases for an agent's own
  mounts; and a project naming mounts against a global that has none still reads as only the project's.

## Plan

The list field becomes a type that carries its intent beside its entries:

```go
type MountList struct {
        Merge   MergeKind  // MergeAppend (no tag), MergeOverride (!override), MergeReset (!reset)
        Entries []Mount
}

func (l *MountList) UnmarshalYAML(node *yaml.Node) error   // reads node.Tag, decodes the children
```

`loadConfig` decodes each layer into a fresh `OrcAiConfig` and merges it into the accumulated one:
scalars and maps assign as they do today, and mounts merge per the field's `Merge` kind, deduping by
target so the higher layer wins. Decoding each layer separately rather than into the live struct is what
makes the intent available at merge time, and it keeps the rule in one function instead of in yaml's
decoding order.

## Notes

Out of scope: the same treatment for `mailbox.taskExt`, which is a list and would benefit, and which
nobody has needed to layer yet.

Related, not required here: the two mounts that make this visible in the first place -
`mcp.json` and `models.json` - can be derived from `docker.agentDir`, which would leave a project's
config with no `mounts:` at all. That is a separate ticket; this one is about the merge rule.

---

# coder - 37020b094b32

## Mount lists now layer per entry

`docker.mounts` and `agents.<name>.mounts` append across config layers instead of replacing wholesale; every other list in the config is untouched.

### Production changes

**`src/config.go`**
- `MergeKind` — `MergeAppend` (no tag, the default), `MergeOverride` (`!override`), `MergeReset` (`!reset`), plus the two tag strings spelled as Compose spells them.
- `MountList{Merge, Entries}` is the new type of `OrcAiConfig.Docker.Mounts` and `AgentSpec.Mounts`. Its `UnmarshalYAML(*yaml.Node)` reads the sequence *and* the tag in front of it: a non-sequence value is refused, `!reset` with entries is refused ("clear it and take no entries of its own — `!override` is the one that replaces"), any other tag is refused so a misspelled `!override` cannot quietly become an append, and the entries are loaded with `yaml.WithKnownFields(true)` so a typo inside one entry is still refused. A plain `!!seq` reaches this too, so entry checking is identical tagged or not.
- `mergeMountLists(lower, layer)` is the whole rule: `!reset` → empty list carrying no tag; `!override` → exactly the layer's entries; untagged → the accumulated list with the layer's entries replacing at their target (entry whole, source and mode, not field by field) and new targets appended in layer order.
- `mountTargetKey` compares targets through `mountTarget()` where it applies, so `docs` and `/docs` are one mount before `resolvePaths` runs; a target that needs the run's tree is compared as written.
- `decodeConfig` snapshots the accumulated lists before a layer decodes (`accumulatedMounts`) and folds them back after (`applyMountLists`), which is where a layer's list meets the ones below — the decode leaves a list holding exactly what that layer wrote. Folding a list into itself changes nothing, so an agent the layer never named is safe.
- Duplicate targets: a cross-layer one is the merge's to resolve and is resolved before validation; a layer naming one target twice is kept as two entries so `validateMounts` still refuses it rather than the merge guessing.
- Doc comments updated: `Docker.Mounts`, `AgentSpec.Mounts`, the `decodeConfig` layering paragraph (it used to say lists replace wholesale), and `validateMounts`.

**`src/agent.go`** — `mountsFor` reads `.Entries` of both lists; the runtime merge is unchanged.

**`src/reload.go`** — a `MountList` is a struct that carries one setting, so `diffValue` compares it whole and a reload names `docker.mounts` / `agents.coder.mounts` rather than `…mounts.entries` and `…mounts.merge`.

**`config.yaml`** — the `docker.mounts` comment records the append default and the two tags.

### Tests

- `TestMountListsLayerAcrossLayers` — 2 places × 6 cases: no tag appends in layer order; an entry at a target the layer below set replaces it (and the machine's `rw` is gone with its entry, not left as a mode); `!override` discards the accumulated list; `!reset []` leaves none; a project naming mounts against a machine that named none; a layer that says nothing leaves the list alone.
- `TestMountListsOverrideReplacesWholeAcrossLayers` — the old `TestMountListsReplaceWholeAcrossLayers` converted to the `!override` case, not deleted; agents still merge per key and `TestIncompleteAgentOverrideIsRefused` still passes untouched.
- `TestMountListMergeTagsAreRefused` — `!reset` with entries, and a tag that is neither, in both places.
- `TestMergeMountListsOfAListIntoItself` — folding is idempotent and `!reset` is not carried into the accumulated list.
- `TestMountListDuplicateTargetInOneLayerIsStillRefused` — validation still bites after the merge.
- `TestTaskExtStillReplacesAcrossLayers` — nothing else in the config appends.
- `TestConfigDiffNamesAMountListAsOneSetting` (`reload_test.go`) — one path per list.
- Existing mount tests updated for the field type via a `mountListOf` helper; `TestReloadListsThePathsThatChanged` left as it was.

Checked non-vacuity: disabling the fold in `decodeConfig` fails five append/replace subtests; removing the reload leaf rule yields `…mounts.entries`. Also loaded the repo's own `config.yaml` through `loadConfig` in a throwaway test (deleted afterwards): the four docker mounts and their modes come out exactly as before.

### Judgement calls worth a look

1. A replacement keeps the slot the lower entry held; new targets are appended in layer order.
2. Because `agents` still merges per key, an agent named again *without* a `mounts` key now inherits what the layers below named for it — `!reset []` is how a project says none. Documented on `AgentSpec.Mounts` and pinned by a subtest.
3. `!reset` refuses entries rather than treating them as an override, and unknown tags are refused.
4. `MountList` being a struct touched `reload.diffValue`; without that a reload would name a new path per half of the list.

### Gates (from `src/`)

`go build ./...`, `go vet ./...`, `gofmt -l .` (silent), `go test ./...` — all pass (root package 212s); `-race` over the mount/config/reload tests passes. Nothing committed; modified: `config.yaml`, `src/config.go`, `src/config_test.go`, `src/agent.go`, `src/agent_test.go`, `src/reload.go`, `src/reload_test.go`.

---

# review - 982c72b44e74

## Verdict

**I would take this as it stands.** Every acceptance criterion is met and I verified each one by running things, not by reading the submission. What is left is four small follow-ups, none of which is a defect in behaviour: one piece of dead code with a comment that says the opposite of the truth, one load-bearing rule with no test behind it, one reload-report nit, and one silent meaning-change that is pinned only in half.

`/work` was read-only for the whole run, so nothing I did could touch the tree; I confirmed afterwards that it is byte for byte what I was handed (md5 manifest over all 76 files, clean; `git diff --stat` unchanged at 7 files, 601+/56−). All experiments ran in copies under `/tmp`.

## Gates, run from `src/`

| check | result |
| --- | --- |
| `go build ./...` | pass |
| `go vet ./...` | pass |
| `gofmt -l .` | silent |
| `go test ./...` | pass, root package 209.7s |
| `go test -race` over the mount/config/reload set | pass, 3.0s |

The project offers nothing else: no `golangci-lint`, `staticcheck` or `gofumpt` in the image (`/usr/local/bin` holds only `pi`), so the four from `AGENTS.md` are the lot. I ran no formatter, no `-w`, no `go mod tidy`. The module cache was empty at start, so `go build` downloaded into `GOMODCACHE=/tmp/go/pkg/mod`; `go.mod`/`go.sum` are unmodified.

## Acceptance criteria, one at a time

- **Untagged appends, duplicate `target` replaced by the higher layer** — met. `mergeMountLists` (`src/config.go:365`) replaces the entry whole at its target and appends new targets in layer order; `TestMountListsLayerAcrossLayers` runs the case for both places. Non-vacuity: stubbing `applyMountLists` to a no-op fails five subtests, and forcing always-append (no replace-at-target) fails four.
- **`!override` replaces with exactly its entries** — met, and mutating the override arm to return the lower entries fails both `!override` subtests plus the converted `TestMountListsOverrideReplacesWholeAcrossLayers`.
- **`!reset` clears and must be empty** — met. `!reset` with entries is refused in the hook, and a mutant that accepts them fails the refusal test in both places. A bare `!reset` with no sequence is refused too, which is right: the ticket says the tag sits on a sequence, and the error names the sequence it wants.
- **Applies to `docker.mounts` and `agents.<name>.mounts` and nothing else** — met. `MountList` appears as a field type in exactly those two places. `agents` is still a map merged per key: I confirmed in `go.yaml.in/yaml/v4`'s `Constructor.mapping` that a map merges per key while the value at a named key is replaced wholesale, which is what `TestIncompleteAgentOverrideIsRefused` (untouched) and the surviving-`reviewer` assertions rest on. `TestTaskExtStillReplacesAcrossLayers` pins that no other list appends.
- **`validateMounts` unchanged** — met. Body identical bar `.Entries`; a cross-layer duplicate never reaches it, and one layer naming a target twice still gets refused (tested, both places; also correct when the two spellings differ — `docs` and `/docs` in one layer are still refused after `resolvePaths` cleans them).
- **Default flip recorded; old test converted not deleted** — met. Doc comments on `Docker.Mounts`, `AgentSpec.Mounts`, `decodeConfig` and `validateMounts` all updated, plus the `config.yaml` comment; `TestMountListsReplaceWholeAcrossLayers` became `TestMountListsOverrideReplacesWholeAcrossLayers`.
- **The listed test cases** — all present, and the `mountListPlaces` table means each one runs for both places, which is better than the ticket asked for.
- **The plan's shape** — one deliberate deviation, checked and sound. The plan said "decode each layer into a fresh `OrcAiConfig`"; the code instead snapshots (`accumulatedMounts`) before the decode and folds (`applyMountLists`) after, on the live struct. Equivalent for both places: an absent key in the `docker` block leaves the field alone, and a re-named agent's value is replaced wholesale so its list arrives zeroed — both then fold correctly. Worth knowing before anyone "tidies" it: correctness rests on the hook assigning `*l` wholesale and on folding being idempotent, which `TestMergeMountListsOfAListIntoItself` pins.

## Things I checked beyond the criteria

- **The repo's own `config.yaml` reads identically before and after.** I loaded it through `loadConfig` in both the changed tree and a pristine `HEAD` tree: four `docker.mounts` (tmpfs `/tmp/.pi/agent`, `models.json`, `mcp.json`, `auth.json`) with the same sources, targets and modes, and no agent mounts. This is the regression that mattered, since the default flipped; the submission's claim holds.
- **Bad values are all refused with readable reasons**: scalar, mapping, int, `!!override` (double-bang falls to the unknown-tag arm), a quoted tag, `!override` with no sequence, and an alias to a scalar. Each error carries the file path and line.
- **No aliasing reaches the finished config**: both merge arms go through `cloneMounts`, so no two layers share a backing array. (The clone itself is untested — a mutant returning `entries` directly passes. Fine; it is cheap and correct-by-construction, not a gap worth a test.)
- Nothing else in the tree reads a `MountList` reflectively — `reload.go` is the only reflection over the config, and nothing marshals a config, so the exported `Merge`/`Entries` fields cannot leak into a written file today.

## What to fix, in order

1. **`src/config.go:311-320` — dead branch with a comment that misleads.** The `if node.Kind == yaml.AliasNode { ... }` block can never run. `Constructor.Construct` dispatches `AliasNode` to `c.alias`, which re-enters `Construct(n.Alias, out)`; `prepare` (where a custom unmarshaler is found) only ever sees the anchor's node. Instrumenting a probe type confirms it: a hook sees `kind=SequenceNode tag="!!seq"` for both `&x` and `*x`. Deleting the whole block — including the `node.Alias == nil` guard — leaves every test green, `TestMountListAliasIsFollowedToItsSequence` included. That test passes because of the library, while the comment claims "a type that carries a field of its own has to say so", which is backwards. Right shape: drop the block; if the alias test stays, reword it to say the decoder follows the alias before the hook runs, so an anchored list and a reference to it are read the same way.
2. **`mountTargetKey`'s normalization has no test** (`src/config.go:410`). Replace its body with `return target` and the whole suite passes — yet the rule is load-bearing: with that mutant, a global `target: docs` and a project `target: /docs` end as two entries and the load dies with `config: docker has two mounts at /docs`. It is exactly the "duplicate target from the lower layer is replaced" clause, applied to a target not yet cleaned, and it is the criterion with nothing behind it. Fix: one more case in `TestMountListsLayerAcrossLayers` — global entry at `docs`, project entry at `/docs`, want the project's entry alone. (I ran this against the tree as handed and it passes; it fails against the mutant.)
3. **`MountList.Merge` leaks into the accumulated config, and `configDiff` reports it.** When a lower layer wrote `!override` and nothing above it named the list, the finished config keeps `Merge: MergeOverride` (verified). `reload.go`'s new leaf rule compares the whole struct via `sameValue`, so deleting `!override` from a file while changing nothing else reports `docker.mounts` as changed when the entries are identical (verified: `diff tag-only=[docker.mounts]`). Only ever a false positive, never a miss, so it is noise rather than a bug. The smaller fix is to compare `Entries` rather than the whole `MountList` in that leaf rule; the alternative — normalising the kind at the end of a fold — works too but touches the merge rule that the idempotency test guards.
4. **A half-pinned meaning change.** On `HEAD`, both `mounts:` (null) and `mounts: []` cleared the accumulated list (verified: 0 entries for each). Now both leave the layers below alone (1 entry each). That follows from append-by-default and `!reset []` is the documented way to say none, so I am not asking for different behaviour — but only the null case has a subtest and an explanation in the hook's doc comment. Untagged `[]` is unpinned, is the spelling an existing project config is likelier to already contain, and is not mentioned in the submission. One case in `TestMountListsLayerAcrossLayers` and a clause in the `config.yaml` comment would close it.

## Style

Consistent with the surrounding code, which is the hardest thing to get right here and was got right. `type MergeKind int` with `iota` and per-constant doc comments matches `claimResult` (`mailbox.go:398`) and `room` (`capacity.go:277`); a `String()` method is not the house rule (`claimResult` has none; `room` has one because it is printed) though `MountList` values do surface as `Merge:1` in test output. Comments explain why rather than what, at the same length and register as their neighbours; the two new `fmt.Errorf` format strings run 120 and 136 columns where the file's previous longest is 117 — over, but not alone in the repo (150 such lines outside tests). Error wording reads like the existing config errors. Scope is clean: `agent.go` (two `.Entries` reads), `reload.go` and the test files are all forced by the field changing type, and the `reload.go` change in particular prevents a user-visible regression (`docker.mounts.entries` instead of `docker.mounts`), which the submission spotted on its own and tested. The only prose touched that the ticket did not name is the `decodeConfig` paragraph, and it was wrong before — "maps replace wholesale" now reads "maps replace per key", which is what the library actually does.

---

# orc.ai (cancel) - 3f3ec715e8ff

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 3f3ec715e8ff
Log: /home/cfrench/src/orc.ai/logs/let-a-config-layer-append-to-a-list-instead-of-replacing-it-ea4431c2/coder-3f3ec715e8ff.log

---

# coder - cc0227b91410

## The feature is in the tree and complete; this run verified it and changed nothing

`/work` was writable, and it already held the whole implementation when this run started — the work of the earlier coder run plus all four of the review's follow-ups, left uncommitted by the run that was SIGTERM'd mid-flight. I checked each acceptance criterion and each review item by running things rather than reading claims, and found nothing left to write. **I made no edits to `/work`**: it is still 7 modified files, 640 insertions / 56 deletions, nothing committed, no strays (`git status` shows exactly `config.yaml`, `src/agent.go`, `src/agent_test.go`, `src/config.go`, `src/config_test.go`, `src/reload.go`, `src/reload_test.go`). If the next agent expected new edits from this run, there are none; what is there passes the four gates.

### What the tree does

`docker.mounts` and `agents.<name>.mounts` are of type `MountList{Merge MergeKind; Entries []Mount}` (`src/config.go`), and nothing else in the config is. `UnmarshalYAML(*yaml.Node)` reads the tag in front of the sequence: untagged → `MergeAppend`, `!override` → `MergeOverride`, `!reset` (empty sequence only) → `MergeReset`, any other tag refused, a non-sequence refused, entries decoded with `yaml.WithKnownFields(true)`. `decodeConfig` snapshots the accumulated lists (`accumulatedMounts`) before a layer decodes and folds them back after (`applyMountLists`), and `mergeMountLists` is the whole rule: append replaces the entry whole at its target (compared through `mountTargetKey`, so `docs` and `/docs` are one mount) and appends new targets in layer order; `!override` takes exactly the layer's entries; `!reset` answers an empty list carrying no tag, which keeps folding a list into itself a no-op. `mountsFor` reads `.Entries`; `reload.go` treats a `MountList` as one leaf setting.

### The review's four items — all present, and I checked each bites

1. **Dead alias branch** (`config.go`) — gone; nothing in the tree mentions `AliasNode`, and both the hook's doc comment and `TestMountListAliasIsFollowedToItsSequence` now say the decoder follows the alias before the hook runs. That test passes for the library's reason, which is what it now claims.
2. **`mountTargetKey` normalization had no test** — there is a case in `TestMountListsLayerAcrossLayers` ("an entry at a target the layer below spelled otherwise replaces it": global `target: docs`, project `target: /docs`, want the project's entry alone) for both places. Non-vacuity confirmed by mutant: replacing the body with `return target` fails exactly those two subtests with `config: docker has two mounts at /docs` / `agents.planner has two mounts at /docs`, and nothing else.
3. **`Merge` leaking into the reload report** — `reload.go` now has `mountListChanged`, comparing `a.Entries` rather than the whole struct, with a comment saying the tag is not part of the answer. Mutant (compare the whole struct) fails the new assertion in `TestConfigDiffNamesAMountListAsOneSetting`: `changed = [docker.mounts], want nothing: the same entries under another tag are the same mounts`. The accumulated config still carries the last `!override` kind on its field; that is deliberate — it reaches no container, and the alternative (normalising it at the end of a fold) would touch the merge rule the idempotency test guards.
4. **Untagged `[]` was unpinned** — there is a case ("an untagged empty list leaves the list alone") in both places, a clause in the `config.yaml` comment ("A plain `[]` is not the way to say none: it says nothing, and the list below it stands"), and the `MountList` doc comment says the same. Mutant (an empty untagged list clears, as it did on HEAD) fails precisely the `[]` subtests.

Also re-ran a third mutant of my own — `applyMountLists` reduced to a no-op — which fails nine subtests across both places, so the fold is load-bearing and covered.

### Acceptance criteria

Each verified by running the tests, all green: untagged appends in layer order; a duplicate `target` from the higher layer replaces the lower entry whole (its `rw` goes with it, not left as a mode); `!override` discards the accumulated list; `!reset []` leaves none; `!reset` with entries is refused, in both places (`TestMountListMergeTagsAreRefused`), as is a tag that is neither and a bare tag with no sequence; the rule applies only to the two mount lists (`TestTaskExtStillReplacesAcrossLayers`); `agents` is still a map merged per key and `TestIncompleteAgentOverrideIsRefused` passes untouched (ran it alone: PASS); `validateMounts` is unchanged apart from `.Entries` and still refuses a layer naming one target twice (`TestMountListDuplicateTargetInOneLayerIsStillRefused`), with the cross-layer duplicate resolved by the merge first; the default flip is recorded on `Docker.Mounts`, `AgentSpec.Mounts`, `decodeConfig`, `validateMounts` and the `config.yaml` comment; `TestMountListsReplaceWholeAcrossLayers` became `TestMountListsOverrideReplacesWholeAcrossLayers` rather than being deleted. All eight layering cases run for both places — 16 subtests, all PASS.

### Regression that mattered, re-run here

The default flipped, so I loaded the repo's own `config.yaml` through `loadConfig` in both this tree and a pristine `git archive HEAD` tree, with throwaway tests (in `/tmp`, both deleted; nothing added to `/work`). Identical: the four docker mounts — tmpfs `/tmp/.pi/agent`, `models.json`, `mcp.json`, `auth.json` — same sources, targets and modes, no agent mounts, and `Merge` reads `MergeAppend` as expected.

### Gates, from `src/`

| check | result |
| --- | --- |
| `go build ./...` | pass |
| `go vet ./...` | pass |
| `gofmt -l .` | silent |
| `go test ./...` | pass, root package 203.1s |
| `go test -race -run 'Mount\|Config\|Reload\|TaskExt\|Agent' .` | pass, 32.1s |

The `AGENTS.md` four are the lot — no `golangci-lint`, `staticcheck` or `gofumpt` in the image. I ran no formatter with `-w`, no `go mod tidy` and no `go get`; `go.mod`/`go.sum` are unmodified (the module cache was empty, so `go build` downloaded into `GOMODCACHE`). All mutation work happened in copies under `/tmp`; `/work` only ever read from.

### For the commit agent

- Seven files, nothing staged, no untracked files. The message should carry the two meaning changes a reader could trip on, both deliberate and now pinned: an untagged `mounts:` (null) *or* `mounts: []` no longer clears the list the layers below named — `!reset []` is the way to say none; and an agent re-named by a higher layer without a `mounts` key now inherits the mounts its layers below named for it.
- `MountList.Merge` is exported and survives into the finished config (e.g. `MergeOverride` after a `!override` layer). Nothing marshals a config today, and the reload diff compares only `Entries`, so it is invisible to a container and to a person reloading; do not "tidy" it away without re-checking `TestMergeMountListsOfAListIntoItself` and the reload leaf rule.
- Out of scope per the ticket, still untouched: `mailbox.taskExt` remains a replace-wholesale list, and the `mcp.json`/`models.json` mounts are still written out rather than derived from `docker.agentDir`.

---

# review - 97c197f1fb4a

## Verdict

**I would take this as it stands.** Every acceptance criterion is met and I re-verified each one by running things against this tree, not by reading the submission. What I found is two error paths that this change introduced and that nothing tests — both behave correctly today, and both survive mutation, so a later edit could break them silently. Neither is a defect in behaviour and neither is worth blocking the merge over; both are one-line additions to tables that already exist.

`/work` was read-only for the whole run (`mount` shows `/dev/mapper/... on /work type ext4 (ro,...)`; `touch .wtest` fails). I ran no formatter, no `-w`, no `go mod tidy`, no `go get`. All mutation and probe work happened in copies under `/tmp` (`/tmp/mut`, `/tmp/mutB`, `/tmp/head`). At the end I re-took an md5 manifest of all 76 files and it is byte for byte what I was handed; `git status` still shows exactly the same 7 modified files and `git diff --stat` is still 640+/56−, nothing committed, no strays in `src/`.

## Gates, run from `src/`

| check | result |
| --- | --- |
| `go build ./...` | pass (13.8s; module cache was empty, so it downloaded into `GOMODCACHE=/tmp/go/pkg/mod`; `go.mod`/`go.sum` unmodified) |
| `go vet ./...` | pass |
| `gofmt -l .` | silent |
| `go test ./...` | pass — root package 224.5s, `docker` 0.006s, `task` 0.018s |
| `go test -race -run 'Mount\|Config\|Reload\|TaskExt\|Agent' .` | pass, 33.1s |

The `AGENTS.md` four are the whole toolkit: no `golangci-lint`, `staticcheck` or `gofumpt` in the image.

## Acceptance criteria, one at a time

- **Untagged appends; a duplicate `target` from the lower layer is replaced by the higher one** — met. `mergeMountLists` (`src/config.go:365`) replaces the entry whole at its target and appends new targets in layer order. Verified by running `TestMountListsLayerAcrossLayers` (16 subtests, both places, all PASS) and by mutation: forcing always-append kills 6 subtests across both places plus `TestMergeMountListsOfAListIntoItself`, and stubbing the fold (`applyMountLists` → no-op) kills 9.
- **`!override` replaces with exactly its entries** — met. Mutating that arm to return the lower entries kills both `!override` subtests and `TestMountListsOverrideReplacesWholeAcrossLayers`.
- **`!reset` clears, and the sequence must be empty** — met. Removing the `len(node.Content) > 0` check kills the two `!reset` with entries subtests. A bare `!reset` with no sequence is refused too, with a message that names the sequence it wants — right, since the ticket puts the tag on a sequence.
- **Applies to `docker.mounts` and `agents.<name>.mounts` and to nothing else** — met. `MountList` is a field type in exactly those two places (`config.go:115`, `config.go:787`); nothing else in the tree holds one outside `config.go`/`reload.go`. `TestTaskExtStillReplacesAcrossLayers` pins the nearest neighbour. `agents` is still a map merged per key and `TestIncompleteAgentOverrideIsRefused` passes untouched (ran it alone: PASS).
- **`validateMounts` unchanged** — met: the body differs from HEAD only by `.Entries`, in the two call sites and the loop ranges. Cross-layer duplicates never reach it; a single layer naming one target twice still gets refused (`TestMountListDuplicateTargetInOneLayerIsStillRefused`, both places), and I confirmed it also refuses the sneaky spelling — global `[{.../one}]`, project `[{source: /p1, target: docs}, {source: /p2, target: /docs}]` dies with `config: docker has two mounts at /docs`.
- **Default flip recorded; old test converted not deleted** — met: doc comments on `Docker.Mounts`, `AgentSpec.Mounts`, `decodeConfig` and `validateMounts`, plus the `config.yaml` comment. `TestMountListsReplaceWholeAcrossLayers` became `TestMountListsOverrideReplacesWholeAcrossLayers` with the same fixture and the tag added; no test was deleted.
- **The eight listed test cases** — all present, and `mountListPlaces` (`config_test.go:765`) runs each of them for both places, which is more than the ticket asked for.
- **The plan's shape** — one deviation, same as the last review found and still sound: rather than decoding each layer into a fresh `OrcAiConfig`, `decodeConfig` snapshots (`accumulatedMounts`) and folds (`applyMountLists`) over the live struct. I re-checked the two things that make it equivalent: an absent `mounts` key inside a present `docker:` block leaves the field alone, and an agent re-named by a layer has its whole `AgentSpec` replaced, so its list arrives zeroed and folds correctly. Both are pinned by subtests, and the fold is pinned by mutation (9 failures).

## Non-vacuity: twelve mutants, run in a copy

| mutant | outcome |
| --- | --- |
| `mountTargetKey` returns the target unnormalised | killed — the two "spelled otherwise" subtests, nothing else |
| `applyMountLists` → no-op | killed — 9 subtests |
| append arm never replaces at the target | killed — 6 subtests + idempotency test |
| `!override` arm returns the lower entries | killed — 3 |
| `!reset` accepts entries | killed — 2 |
| unknown tag falls through to append | killed — 2 |
| untagged `[]` clears (HEAD's meaning) | killed — 3 |
| reload compares the whole `MountList` | killed — `TestConfigDiffNamesAMountListAsOneSetting` |
| reload's `MountList` leaf rule removed | killed — same test |
| `cloneMounts` returns the layer's own slice | **survives** — unobservable, see below |
| non-sequence mount value returns nil instead of refusing | **survives** — gap 1 |
| `node.Load` without `yaml.WithKnownFields(true)` | **survives** — gap 2, and behaviour demonstrably degrades |

## Regression that mattered, re-run here

The default flipped, so I loaded the repo's own `config.yaml` through `loadConfig` in both this tree and a `git archive HEAD` tree of the same commit, with throwaway probe tests (in `/tmp`, both gone), same `HOME`, same cwd, global layer suppressed via an empty `XDG_CONFIG_HOME`. Output identical apart from the test-runtime line: four `docker.mounts` — tmpfs `/tmp/.pi/agent`, `models.json`, `mcp.json`, `auth.json` — same type, source, target and mode on each, three agents, no agent mounts.

## Behaviour beyond the criteria, probed on the tree as handed

All sensible, no defect found: a global `!override` followed by an untagged project layer appends to the override's result (the tag acts where it is written); `!reset []` then a project append yields the project's entries; `/docs/` and `/docs` are one target and merge; a project tmpfs replaces a machine bind at the same target whole; `agents.planner: {mounts: !reset []}` alone is refused for the missing provider rather than half-applied; two layers adding the *same new* target resolve to the higher one. Bad input is refused with file and line: scalar, mapping, string, `!!override`, a quoted tag, a non-mapping sequence entry, a nested sequence entry, a key typo next to `mounts`. Nothing in the tree marshals a config, and `reload.go` is the only reflection over it (grep: the only `reflect.` uses are in `reload.go`), so `Merge`/`Entries` cannot leak into a written file or a JSON answer.

## What to add, in order

1. **`src/config.go:324` — the non-sequence refusal is untested.** Replace that `return errors.New("a mount list is a sequence of entries, a source and a target each")` with `return nil` and `go test ./...` is green. This is the branch that stops `mounts: 42`, `mounts: nope` or a mapping from being swallowed: the hook assigns `*l` itself (`config.go:345`), so a hook that returns nil without assigning leaves whatever the layers below accumulated and says nothing happened. As handed, all three are refused — `./config.yaml: yaml: construct errors: line 2: a mount list is a sequence of entries, a source and a target each`. Right shape: one more case in `TestMountListTagWithoutItsSequenceIsRefused` (`config_test.go:941`), which is already the "the value is not what the key claims" test, writing `docker:\n  mounts: 42\n` and asserting the message.
2. **`src/config.go:342` — `yaml.WithKnownFields(true)` is load-bearing and untested.** Drop the option and the suite stays green, but behaviour gets worse in exactly the way the file's own `TestUnknownKeyIsRefused` exists to prevent elsewhere: `agents.planner.mounts: [{source: /a, target: /b, mdoe: rw}]` then loads clean, with the typo'd mode dropped, so the mount is read-only when the writer said rw; and `docker.mounts: [{source: /a, targe: /b}]` reports `config: docker.mounts[0]: target must be set` instead of naming `targe`. It matters more than a usual untested line because the outer `dec.KnownFields(true)` cannot reach inside a custom unmarshaler — this option is the *only* thing making entry keys strict, so nothing else would notice its removal. Right shape: one case asserting the error names the bad key (`field targe not found in type main.Mount`), for either place.

Both of these are the same class of omission and both belong in tables that already exist; neither changes production code.

## Things I checked that I would *not* have changed

- **`cloneMounts` returning the layer's slice survives mutation, and that is fine.** After the fold the accumulated `MountList` field is replaced wholesale, `resolvePaths` mutates only the finished list, and nothing else in the tree writes to mount entries (grep: `agent.go:652` and `agent.go:658` are the only non-config readers, both read `.Entries`). There is no reachable aliasing, so a test for the clone would be testing the helper rather than behaviour. Keep the clone as cheap insurance; do not call this a gap.
- **`MountList.Merge` staying on the finished config is invisible, confirmed three ways.** `configDiff` compares `Entries` only (`reload.go:372`), `configValueAt` — the one place a config value is printed for a person — is reached only from `structuralRefusal` for the five `restartOnly` paths, and `docker.mounts` is not among them, and no code marshals a config. So the leftover `MergeOverride` after an `!override` layer reaches neither a container, nor a reload report, nor a file. Leave it: normalising it at the end of a fold would disturb the idempotency rule `TestMergeMountListsOfAListIntoItself` guards.
- **The three earlier review items I could re-check are genuinely closed**, not argued away: `AliasNode` appears nowhere in the tree and the hook's comment and `TestMountListAliasIsFollowedToItsSequence` now both say the decoder follows the alias before the hook runs (and that test is non-vacuous — feed the hook an alias node and it refuses); `mountTargetKey`'s normalisation now has a case that dies under the exact mutant the last review named; untagged `[]` has cases in both places, a clause in the `config.yaml` comment and one in the `MountList` doc comment.

## Scope and style

Scope is what the ticket forced and nothing more: `config.go` (the rule), `agent.go` (two `.Entries` reads), `reload.go` (a struct that carries one setting would otherwise report `docker.mounts.entries` and `docker.mounts.merge`, which is a user-visible regression and is tested), the test files, and the `config.yaml` comment the criteria asked for. `go.mod`/`go.sum` untouched. The only prose the ticket did not name is the `decodeConfig` paragraph, and it was wrong before: "Maps and lists replace wholesale" is now "maps replace per key … a plain list replaces wholesale too", which is what the library does and what `TestIncompleteAgentOverrideIsRefused` rests on.

Style matches the house. `type MergeKind int` with `iota` and per-constant comments follows `claimResult` (`mailbox.go:398`), `room` (`capacity.go:277`) and `nudgeOutcome` (`agent.go:312`); no `String()` method, which is also the rule (only `room` has one, because it is printed). Package-level test tables have precedent in four other `_test.go` files. The two new `fmt.Errorf` format strings run 120 and 136 columns where the tree already has 283-column lines in `agent.go`, so they are unremarkable. Comments explain why at the length and register of their neighbours — the `mountsFor`/`reload.go`/`decodeConfig` notes read like they were there before. Two nits, take them or leave them: `TestMountListTagWithoutItsSequenceIsRefused` and `TestMountListMergeTagsAreRefused` are near-homonyms for different things, and the third subtest of the former, "no tag and no value is left alone", is about a null rather than about a tag without its sequence, so it sits slightly oddly under that name.

---

# commit - bc7a7798f97a

## Committed and rebased: one commit, `b55c4d8`, on main's tip

`/work` was writable. `git status --porcelain` showed exactly seven modified files and nothing untracked (the `--ignored` listing showed no strays either; the only other entry was the `.wtest` I made to test the mount, removed at once). All seven are this task's work, so all seven were staged — nothing was dropped and nothing extra added.

### The commit

`Let a config layer append to a mount list instead of replacing it`, one commit, message in the repo's style (the rule, then a per-file list, then the two meaning changes a reader could trip on: a null or plain `[]` no longer clears the list below it — `!reset []` is how you say none — and an agent re-named without a `mounts` key now inherits what the layers below named for it).

Files: `config.yaml`, `src/agent.go`, `src/agent_test.go`, `src/config.go`, `src/config_test.go`, `src/reload.go`, `src/reload_test.go` — 640+/56−. `go.mod`/`go.sum` untouched; no formatter with `-w`, no `go mod tidy`, no `go get`.

### Checks on the commit as it stood, before anything moved

Run from `src/`, the four `AGENTS.md` gates (no devenv here; run direct):

| check | result |
| --- | --- |
| `go build ./...` | pass (27.5s; module cache was empty so it downloaded into `GOMODCACHE`, `go.mod`/`go.sum` unchanged) |
| `go vet ./...` | pass |
| `gofmt -l .` | silent |
| `go test ./...` | pass — root package 215.9s, `docker` and `task` ok |

So: **this task's work was green on its own.** Whatever failed afterwards came in with main or from the join.

### The rebase

`git rebase main` applied the single commit with **no textual conflict**. Main had moved while the task ran — tip is `4b62a22`, the ticket-directory guard work, which changed `src/agent.go` (adds `ticketGuard`/`ticketGuards` and two `containerSpec` hunks, all below `toMounts`) and added `src/agent_ticketmount_test.go`. Our `agent.go` change is two `.Entries` reads inside `mountsFor`, above that region, so the three-way merge took both.

What the textual merge could not see was a **type conflict**, caught by `go vet` on the rebased tree:

```
./agent_ticketmount_test.go:93:17: cannot use in.own (variable of type []Mount) as MountList value in assignment
```

main's new test helper assigns both configured lists straight into the fields this task changed type:

```go
agent.Mounts = in.own                    // ticketRun.own is []Mount
cfg.Docker.Mounts = in.common(repo)      // common func(repo string) []Mount
```

That is the rebase breaking it, not the task and not main on its own: each side compiles, the join does not.

**Fix, kept in the commit being rebased** (`git add` + `git commit --amend`, the amended commit is the one this run created, so no pre-existing history was rewritten): `ticketMounts` now wraps both with `mountListOf`, the helper this task added in `config_test.go` for "a mount list written in Go rather than read from a config file", plus a three-line comment saying why. Both of main's `ticketRun` field types, all nine of its cases, every expectation in `assertMounts` and the guard itself are byte-for-byte main's; only the two assignment lines and the comment changed. Untagged is the right reading there: those tests ask what container a finished mount list gets, never what one layer does to the lists below it.

### Checks on the rebased tree, side by side

| check | before the rebase | after the rebase (with the fix) |
| --- | --- | --- |
| `go build ./...` | pass | pass |
| `go vet ./...` | pass | pass (failed before the fix, on main's test file only) |
| `gofmt -l .` | silent | silent |
| `go test ./...` | pass, root 215.9s | pass, root 217.4s, `docker`/`task` ok |

Also ran targeted, both to see the join hold: `go test -count=1 -run 'Ticket|Mount|Config|Reload|TaskExt|Agent' .` pass (38.7s), and `-run Ticket -v` shows `TestTicketDirectoriesGetReadOnlyMounts`, `TestTicketGuardsFollowTheWritableMount` and `TestTicketGuardIsLoggedOncePerMount` all PASS on top of our type change.

**Diagnosis: passed before, failed after — and the failure was the rebase's, not the task's.** A compile error in a file only main added, resolved above, and it now passes. Nothing was already broken.

### Where I ended

```
b55c4d8 Let a config layer append to a mount list instead of replacing it
4b62a22 Merge branch 'keep-the-ticket-directories-from-being-writable-d6c490ff'   <- main
d76826a Mount the ticket directories read-only over any writable mount
```

`git merge-base --is-ancestor main HEAD` succeeds, `git rev-list --count HEAD ^main` is `1`, main's tip was `4b62a22` at the start and at the end (it did not move), `git status` is clean, and no rebase is in progress (no `rebase-merge`/`rebase-apply` in the worktree's git dir). Not pushed, no force, no `--ours`/`--theirs`, nothing outside the join touched.

### For the next agent

- `mountListOf` (`src/config_test.go`) is now used from two test files: it is how a `MountList` gets written in Go without a tag, and the package needs one place to say that. Anything new that sets `Docker.Mounts` or `AgentSpec.Mounts` in Go wants it too.
- I ran the suite, not the mutation matrix the earlier reviews ran; the non-vacuity claims in this ticket's history were not re-checked here beyond the tests passing on both sides of the join.
- Still out of scope and still untouched, as the ticket says: `mailbox.taskExt` replaces wholesale, and the `mcp.json`/`models.json` mounts are still written out in `config.yaml` rather than derived from `docker.agentDir`.
