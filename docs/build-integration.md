# How mm-plo-orchestrator relates to bmad-build

BMAD v7 builds through `bmad-build` (interactive) and `bmad-build-auto`
(unattended). Both plan, implement, review and commit one change in a single
invocation; see [Build a Change](https://docs.bmad-method.org/build/build-a-change/#run-bmad-build).
This doc shows where `mm-plo-orchestrator` sits on top of that, and what it adds.

## Is the orchestrator still needed?

Yes. `bmad-build-auto` builds one ticket per invocation and has no concept of a
board, a round, parallel stories, or merging. `mm-plo-orchestrator` is the layer
above it: it reads `tickets.py next`, runs one `bmad-build-auto` per ready story
in its own git worktree, merges the branches, and reports to Sofia, who marks
the tickets. The orchestrator stays a thin wrapper: it reads what the upstream
skills already decide and never re-derives their verdicts.

## BMAD default and what PLO adds

`bmad-build-auto` "never picks the next ticket"
([Autonomous Loop Contract](https://docs.bmad-method.org/reference/autonomous-loop-contract/)),
so something above it must. BMAD's own answer is Amelia, who launches "one
`bmad-build-auto` worker per story in order"
([Autonomous Development Loops](https://docs.bmad-method.org/build/autonomous-development-loops/)).
PLO takes the same seat and runs the ready stories side by side. The worker is
the same in both.

PLO is a bridge: it is meant to be used until BMAD offers parallel builds
itself.

Parallel only where it is possible: a story that depends on another (`after` in
its ticket) waits for a later round, so dependent stories are still built in
order.

```mermaid
flowchart TD
    S["Sofia: stories ready in the ticket tree"]
    S --> AM
    S --> PL
    subgraph BMAD["BMAD default"]
        AM["Amelia takes ready stories<br/>one at a time, in order"]
        AM --> W1["bmad-build-auto ticket 1"]
        W1 --> W2["bmad-build-auto ticket 2"]
        W2 --> AS["Amelia's summary"]
    end
    subgraph PLO["With PLO"]
        PL["PLO takes every ready story<br/>as one round<br/>(dependent stories wait)"]
        PL --> P1["bmad-build-auto ticket 1<br/>own worktree"]
        PL --> P2["bmad-build-auto ticket 2<br/>own worktree"]
        P1 --> M["Check, merge one at a time,<br/>test, review"]
        P2 --> M
        M --> PR["Round report"]
        PR -.->|"next round"| PL
    end
    AS --> D["You check the result,<br/>Sofia marks the stories done"]
    PR --> D
```

| Job | BMAD v7 | PLO |
|---|---|---|
| Build one ticket | `bmad-build-auto` | Uses it as it is |
| Pick the next tickets | Amelia, in order | All ready tickets per round |
| Run several at once | Not described in the docs | One worktree per story |
| Merge and re-test | Not needed with one working tree | One merge at a time, test after each |
| Catch a worker writing outside its worktree | Not needed with one working tree | Checked before every merge |
| Approval checkpoints | Amelia pauses for your go-ahead | Skips and lists those stories (not tested live) |
| Clear a blocked story and retry | Ask Amelia | Not yet: it stops and reports |
| Mark a story done | You, through Sofia | You, through Sofia |

## The PLO round in detail

```mermaid
flowchart TD
    A["tickets.py next<br/>ready stories"] --> B["One worker per story,<br/>each in its own Claude Code worktree"]
    B --> C1["Haiku subagent: bmad-build-auto<br/>prompt: ticket &lt;ref&gt;, never a path"]
    B --> C2["Haiku subagent: bmad-build-auto"]
    C1 --> N["Wait for each worker's completion notice"]
    C2 --> N
    N --> K["Pre-merge checks<br/>stale base, files written outside the worktree"]
    K --> D["Merge to main, one at a time<br/>story's test after each merge"]
    D --> E["Review from the parent session<br/>one inspection-only subagent per story"]
    E --> F["Classify findings<br/>patch / defer / reject"]
    F --> G["Report to Sofia, who marks the stories"]
    G --> A
```

Known issues of this flow are listed in the
[2.0.0 release notes](https://github.com/molenaar/mm-plo-addon/releases/tag/v2.0.0).

Halts from `bmad-build-auto` (including `INTENT_GAP`, which it cannot re-interview
a human for) come back in the build subagent's reply and are listed in the round
report; that story is not merged.

## Review

`bmad-build-auto` reviews its own diff before it commits. It sorts each finding
into `intent_gap`, `bad_plan`, `patch`, `defer` or `reject`, and logs the counts
in the plan's `## Review Triage Log`. Deferred findings are kept in the plan's
`deferred:` list.

PLO adds one review after the merge: an inspection-only subagent per story,
started from the parent session. PLO checks each finding itself before counting
it. It does not call `bmad-code-review`.

## Findings for the BMAD team

What we saw in `bmad-build-auto` while running it in parallel worktrees is in
[upstream-findings.md](upstream-findings.md).
