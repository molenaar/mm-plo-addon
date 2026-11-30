# Findings for the BMAD team

PLO runs several `bmad-build-auto` workers at the same time, each in its own
git worktree. The BMAD docs describe one worker at a time in one working tree,
so this is use outside what BMAD documents. This page lists what we saw, so the
BMAD team can decide what, if anything, to do with it.

## Test setup

- BMAD 7.0.0 to 7.1.0, Claude Code, workers on Haiku.
- Small fixture projects with 3 or 4 stories each, 12 stories in total.
- Worktrees made by the Claude Code harness (`isolation: "worktree"`) in the
  last test, and by hand (`git worktree add`) in the earlier one.

The sample is small and the workers ran on a small model. Read these as
observations, not as confirmed defects.

## What we saw

| # | Observation | How often | What PLO does about it |
|---|---|---|---|
| 1 | A worker in a worktree writes into the main checkout. It seems to take the main checkout as its project root. It also happened with the plain prompt `ticket 3`, so a path in the prompt is not the only cause. | 2 of 8 builds (harness worktrees, BMAD 7.1.0); 2 of 4 (hand-made worktrees, earlier test) | Detects it before the merge. Removes exact copies, halts the story otherwise. |
| 2 | The plan file is not written beside the ticket, but in the initiative folder or `_bmad-output/`. | About 3 of 12 stories | Moves the plan beside its ticket inside the worktree. |
| 3 | After a successful build the plan status reads `done` or `draft`, not `built`. | A few stories | Reports the story for a manual mark. |
| 4 | The worker commits again after its first reply (a review patch). | Once | Merges only after the harness reports the worker finished. |
| 5 | When the worker's project root is the main checkout (see 1), its ticket update can be blocked, so a merged story still reads unbuilt. | With 1 | None yet. Sofia or the user marks the story. |

## What the docs do not cover

The [Autonomous Loop Contract](https://docs.bmad-method.org/reference/autonomous-loop-contract/)
says an external orchestrator picks the tickets. It does not say whether
several workers may run at the same time, or how a worker in a git worktree
finds its project root. Its commit-range rule reads as written for one ticket
after another.

## What would help an orchestrator like PLO

1. A documented rule for the project root when `bmad-build-auto` runs inside a
   git worktree.
2. A plan file that is always beside its ticket, with status `built` or
   `blocked` when the run ends.
3. One line in the contract on whether parallel workers are supported.
