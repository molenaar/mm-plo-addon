# mm-plo-addon

A [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) addon, built with [BMad Builder](https://bmad-builder-docs.bmad-method.org/), that adds tracker-first parallel sprint orchestration to a BMad project.

**What it gives you:** `mm-plo-orchestrator` runs the v7 ticket board in rounds. Each round it builds every ready story in parallel, each in its own Claude Code worktree, merges the branches to `main`, reviews them, and reports to Sofia, who marks the stories. It repeats until nothing is ready.

**Why use it:** once Sofia has readied tickets, this turns execution from "wait for story 1 to finish before starting story 2" into several stories building at once, with the ticket tree as the only state.

## What’s inside

- `skills/mm-plo-orchestrator/` — the rounds loop (see [docs/build-integration.md](docs/build-integration.md))
- `.claude-plugin/marketplace.json` — standalone distribution manifest at repo root

## Stories run in parallel

Each round starts with `tickets.py next`. Every `ready_to_start` story, meaning every story whose prerequisites are done or in review, gets its own worktree (`isolation: "worktree"`) and its own subagent running `bmad-build-auto` on that ticket. Dependencies live in the tickets (`after`), not in a separate map. A story that depends on another starts in a later round, once Sofia has marked its prerequisite.

Each round then:

1. merges the built branches to `main` one at a time, running each story's test after its merge and stopping on a conflict;
2. reviews each merged story from the parent session, with one inspection-only subagent per story, and checks every finding before counting it;
3. reports to Sofia, who marks the stories, and starts the next round.

When nothing is ready it lists the blocked and in-progress tickets instead of just stopping. Every halt appears in the round report.

## Tutorial

New to this addon? [docs/tutorial.md](docs/tutorial.md) walks through installing it and running a full round.

## Suggested setup: two terminals

**Terminal 1 — the orchestrator**

```
/mm-plo-orchestrator --headless
```

Each round ends with a closure line, `ROUND {N} | done | in-progress | review | retros: n/a | churn`, so you can follow progress. `churn: detected` or `churn: rate-limit` means action is needed sooner. Reports are written under `_bmad-output/orchestration`.

**Terminal 2 — Sofia, on demand**

```
/bmad-agent-po
```

Keep Sofia live: the orchestrator finds her with `ListAgents` and sends each round's outcome with `SendMessage`, and she marks the stories. With no live PO session it writes the outcome to `po-report-N.md` in the round folder, and keeps going unless something needs a mark (a halt, a patch, or a ticket that does not read `built`). Other personas can run the same way, on demand.

## Install

```bash
npx skills add molenaar/mm-plo-addon --skill mm-plo-orchestrator
bmad setup mplo
```

Requires BMAD 7.1.0 or later and the Claude Code setting `worktree.baseRef: "head"`, so workers branch from your local `HEAD`. See `skills/mm-plo-orchestrator/help/help.md` for the full prerequisites.

## Update

Run the same `npx skills add` command again, then `bmad setup mplo`.

## Development

This section is only relevant if you are modifying or building this addon itself — not for regular use. The addon is built and validated using [BMad Builder](https://github.com/bmad-code-org/bmad-builder), which provides the build toolchain for this repo. To keep both BMad Builder and the addon's own skills in sync inside this repo:

```bash
npx bmad-method install --custom-source https://github.com/bmad-code-org/bmad-builder,https://github.com/molenaar/mm-plo-addon --tools claude-code --yes --action update
```

The difference from the Update command above is the additional `https://github.com/bmad-code-org/bmad-builder` source — that pulls in the builder tools needed to work on the addon. You do not need this when using the addon in a project.

## License

MIT
