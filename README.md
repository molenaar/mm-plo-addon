# mm-plo-addon

A [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) v7 addon with one skill, `mm-plo-orchestrator` (PLO). It builds every ready story at the same time instead of one after another.

This addon is a bridge. It is meant to be used until BMAD offers parallel builds itself. When that happens, use BMAD's own and retire this addon.

It is already thinner than the v6 version: BMAD v7 took over the ticket board, the build and the review, so the skill is now about 40% of its 1.5.0 size. PLO only keeps what BMAD does not do yet.

## What BMAD does, and what PLO adds

BMAD builds one ticket per run with `bmad-build-auto`. To work through a list, BMAD's Amelia runs the ready stories one at a time, in order. PLO takes the same seat and runs them side by side, each in its own Claude Code worktree, then merges them to `main` one at a time. The worker is the same in both.

**Parallel only where it is possible: a story that depends on another (`after` in its ticket) waits for a later round, so dependent stories are still built in order.**

```mermaid
flowchart LR
    S["Sofia:<br/>stories ready"] --> AM["BMAD default: Amelia<br/>one story at a time"]
    S --> PL["PLO<br/>all ready stories per round"]
    AM --> W["bmad-build-auto<br/>one worker"]
    PL --> P["bmad-build-auto<br/>one worker per story,<br/>each in its own worktree"]
    P --> M["PLO: check, merge,<br/>test, review"]
    W --> D["You check,<br/>Sofia marks done"]
    M --> D
```

| Job | BMAD v7 | PLO |
|---|---|---|
| Build one ticket | `bmad-build-auto` | Uses it as it is |
| Pick the next tickets | Amelia, in order | All ready tickets per round |
| Run several at once | Not described in the docs | One worktree per story |
| Merge and re-test | Not needed with one working tree | One merge at a time, test after each |
| Mark a story done | You, through Sofia | You, through Sofia |

The full comparison and the round in detail: [docs/build-integration.md](docs/build-integration.md).

## Install

```bash
npx skills add molenaar/mm-plo-addon --skill mm-plo-orchestrator
bmad setup mplo
```

To update, run the same two commands again.

You need:

- BMAD 7.1.0 or later.
- The Claude Code setting `worktree.baseRef: "head"`, so workers branch from your local `HEAD`.
- The ticket tree and the skills tracked in the repo, or listed in a `.worktreeinclude` file.

Details: [help.md](skills/mm-plo-orchestrator/help/help.md).

## Use

Open two terminals.

| Terminal | Command | What it does |
|---|---|---|
| 1 | `/mm-plo-orchestrator --headless` | Runs the rounds until nothing is ready |
| 2 | `/bmad-agent-po` | Sofia marks the stories and readies the next ones |

Each round PLO:

1. reads the ready stories from `tickets.py next`;
2. starts one `bmad-build-auto` worker per story, each in its own worktree;
3. waits for the workers, checks their work, and merges to `main` one story at a time, running the story's test after each merge;
4. reviews each merged story;
5. reports to Sofia, or to `po-report-N.md` when she is not running.

Reports are written under `_bmad-output/orchestration`. PLO never marks a story done.

A first run, step by step: [docs/tutorial.md](docs/tutorial.md).

## Known issues and notes for the BMAD team

- Known issues of 2.0.0: [release notes](https://github.com/molenaar/mm-plo-addon/releases/tag/v2.0.0).
- What we saw in `bmad-build-auto` while running it in parallel worktrees: [docs/upstream-findings.md](docs/upstream-findings.md).

## Development

Only relevant if you modify this addon. It is authored and checked with the BMAD v7 Toolsmith (`bmad-toolsmith`, from `bmad-code-org/BMAD-METHOD/skills/toolsmith`). Run its `validate_manifests.py` and `scan_paths.py` checks, and `_bmad/scripts/stamp_release.py --check`, before a release.

## License

MIT
