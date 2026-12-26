# orc.ai mailbox

The ticket queue of [orc.ai](https://github.com/CalebFrench/orc.ai) — the ticket runner itself,
worked on by its own pipeline.

    blocked/    drafts and parked work — what a person wrote, and what a judge left for a person
    active/     claimed by an agent and running
    complete/   finished, with the review and commit notes appended

A ticket is one file, and its lifecycle is one file moving between three directories. The
`.<run-id>.wip` and `.frozen` suffixes are orc.ai's own state markers.

Nothing runs here. orc.ai watches these directories and runs the agents; this repository exists so
the record — every verdict, every refusal, every judge decision — outlives the machine it was
written on.

Migrated from `orc.ai/tickets` on 2026-12-26. That directory was never tracked by git, so this
starts as a snapshot rather than a carried history.
