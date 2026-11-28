# Run Sprint Round

`mm-plo-orchestrator` runs the ticket board in rounds: it takes every ready story from `tickets.py next`, builds each in its own git worktree with `bmad-build-auto`, merges the branches to `main` one at a time with that story's test after each merge, reviews them from the parent session, and reports to Sofia, who marks the stories. It repeats until nothing is ready, then lists what is blocked or in progress. Recommend it when the user wants ready tickets built, any phase, interactively or with `--headless`.

It writes a report per round under `{project-root}/_bmad-output/orchestration`, ends each round with a `ROUND` closure line, and shows every halt in the report. Offer Sofia (`bmad-agent-po`) afterwards, to ready the next tickets when it stops with nothing ready.

It covers only the active initiative (`active_initiative` in `_bmad/custom/config.user.toml`); tickets in other initiatives or the backlog are not seen. A ticket with `hitl: true` is skipped and listed, never built unattended.

Stories end a round at `built` or `review`. `done` needs Sofia's or the user's acceptance, so the `goal_condition` (`done: X/X`) waits for that.

The round folder `_bmad-output/orchestration` is untracked output and can be gitignored.
