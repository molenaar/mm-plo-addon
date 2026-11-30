# Tutorial: Running Your First Sprint Round

This walks through installing `mm-plo-addon` and running a real sprint round end to end: PLO and the team's terminals, stories advancing in parallel, and the human decisions in between.

**Who this is for:** you already know BMad Method basics — John (`bmad-agent-pm`), Amelia (`bmad-agent-dev`), epics and stories. This tutorial covers specifically how the skill in this addon — `mm-plo-orchestrator` — fits into that picture.

## 1. Install

```bash
npx skills add molenaar/mm-plo-addon --skill mm-plo-orchestrator
bmad setup mplo
```

You need BMAD 7.1.0 or later and the Claude Code setting `worktree.baseRef: "head"`. The ticket tree and the skills must be tracked in the repo, or listed in a `.worktreeinclude` file.

## 2. Before your first round

This addon consumes what already exists:

1. **Architecture**, so the builds have something to build against.
2. **A ticket tree**: Sofia (`bmad-agent-po`) has sliced the initiative into epics and stories, with `after` set between them.
3. **Ready tickets**: the stories you want built are `ready-for-dev`. That is the whole scoping mechanism, and it is a ticket decision, not a flag you pass.

## 3. Open your terminals

| Terminal | Role | Command |
|---|---|---|
| Orchestrator | Runs the rounds | `/mm-plo-orchestrator --headless` |
| Sofia | PO: marks the stories after each round and readies the next ones | `/bmad-agent-po` |

Keep Sofia's session open. The orchestrator messages her with each round's outcome.

## 4. Kick off

```
/mm-plo-orchestrator --headless
```

(drop `--headless` for prose instead of JSON). Each round the orchestrator runs `tickets.py next`, builds every ready story in its own git worktree, merges the branches to `main` one at a time with each story's test after its merge, reviews them, and reports to Sofia. Then it starts the next round by itself.

## 5. Each round

Every round ends with one line:

```
ROUND {N} | done: {X}/{total} | in-progress: {A} | review: {B} | retros: n/a | churn: none|detected|rate-limit
```

`churn: detected` means the round advanced nothing, or Sofia has not marked the stories yet. `churn: rate-limit` means an API pause. The full detail, including every halt, is in `round-{N}.md` under `_bmad-output/orchestration`.

## 6. When it stops

When nothing is ready, it lists what is blocked or in progress and why. Ask Sofia what to ready next, then run `/mm-plo-orchestrator --headless` again. A merge conflict also stops it: resolve it in the worktree it names, then re-run.
