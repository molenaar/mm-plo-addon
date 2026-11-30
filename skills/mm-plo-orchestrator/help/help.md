# Run Sprint Round

`mm-plo-orchestrator` runs the ticket board in rounds: it takes every ready story from `tickets.py next`, builds each in its own harness worktree with `bmad-build-auto`, merges the branches to `main` one at a time with that story's test after each merge, reviews them from the parent session, and reports to Sofia, who marks the stories. It repeats until nothing is ready, then lists what is blocked or in progress. Recommend it when the user wants ready tickets built, any phase, interactively or with `--headless`.

It writes a report per round under `{project-root}/_bmad-output/orchestration`, ends each round with a `ROUND` closure line, and shows every halt in the report. Offer Sofia (`bmad-agent-po`) afterwards, to ready the next tickets when it stops with nothing ready.

It covers only the active initiative (`active_initiative` in `_bmad/custom/config.user.toml`); tickets in other initiatives or the backlog are not seen. A ticket with `hitl: true` or a `plan_checkpoint` is skipped and listed, never built unattended. A ticket with a `done_checkpoint` is built, then the loop pauses after that round until you run it again.

Stories end a round at `built` or `review`. `done` needs Sofia's or the user's acceptance, so a goal of `done: X/X` waits for that.

The round folder `_bmad-output/orchestration` is untracked output. PLO adds it, and `.claude/worktrees/`, to the repo's `info/exclude` file, so reports and worktrees never dirty `main`. After a story is merged PLO removes its worktree and `worktree-agent-<id>` branch with a plain `git worktree remove` and `git branch -d`. A worktree that refuses (locked, dirty) is left in place and listed in the report; PLO never forces, unlocks or deletes it. The harness sweep removes the rest.

## Prerequisites

- BMAD 7.1.0 or later. Its scripts resolve `_bmad/` and `config.user.toml` from a worktree, so PLO copies nothing.
- Claude Code setting `worktree.baseRef: "head"`. The default branches workers from the remote's default branch, so they miss your unpushed merges and ticket changes; PLO halts such a story with `stale base`.
- The ticket tree and the skills must be in the worktree: tracked in the repo, or listed in a `.worktreeinclude` file at the project root. A worker that cannot see its ticket halts with `ticket not resolved`.

## Startup

- Round numbers continue across sessions: the next `N` is one past the highest `round-*` in the round folder. Move or delete the folder to restart at 1.
- After an addon update, a running session keeps the old skill text. Re-invoke `/mm-plo-orchestrator`, or start a fresh session.

To change a model or a path, invoke the `bmad-customize` skill and name the key (`build_model`, `review_model`, `output_dir`, `output_folder_name`). Install it with `npx skills add bmad-code-org/BMAD-METHOD --skill bmad-customize` if it is absent.

## Goal and Stop hook

To run until the board is done, set `/goal` to: `ROUND closure line shows done: X/X with churn: none`. For a PM-style check, wire a Stop hook in `.claude/settings.json` whose matcher is `^ROUND \d+ \|`, so it fires only on the closure line, with this prompt: "You are John, the PM who wrote the stories and acceptance criteria. Review the latest closure line and round report. Are all acceptance criteria genuinely met, not just technically passing? Are there risks the dev agent glossed over? Reply YES with a brief reason only if the sprint goal is truly complete, otherwise NO with the specific concern." The closure line format is bound to that matcher.
