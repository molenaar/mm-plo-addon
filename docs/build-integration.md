# How mm-plo-orchestrator relates to bmad-build

BMad 6.11.0 changed the implementation phase significantly: `bmad-dev-story`,
`bmad-quick-dev`, and `bmad-create-story` are now deprecated shims, and the
canonical entry points are `bmad-build` (interactive) and `bmad-build-auto`
(unattended). Both now run an adversarial review — Blind Hunter, Edge Case
Hunter, Verification Gap Reviewer, plus a fourth lens — inline, as part of a
single invocation, where that used to require separate dev / QA / code-review
handoffs. This doc records what that changed for `mm-plo-orchestrator`, and
what didn't.

## Is the orchestrator still needed?

Yes. `bmad-build-auto` builds one ticket per invocation and has no concept of a
board, a round, parallel stories, or merging. `mm-plo-orchestrator` is the layer
above it: it reads `tickets.py next`, runs one `bmad-build-auto` per ready story
in its own git worktree, merges the branches, and reports to Sofia, who marks
the tickets. The orchestrator stays a thin wrapper: it reads what the upstream
skills already decide and never re-derives their verdicts.

## The flow

```mermaid
flowchart TD
    A["tickets.py next\nready_to_start stories"] --> B["One worktree + branch per story"]
    B --> C1["Haiku subagent: bmad-build-auto\n(ticket path only)"]
    B --> C2["Haiku subagent: bmad-build-auto"]
    C1 --> D["Merge to main, one at a time\nstory's test after each merge"]
    C2 --> D
    D --> E["Review from the parent session\none inspection-only subagent per story"]
    E --> F["Classify findings\npatch / defer / reject"]
    F --> G["Report to Sofia, who marks the stories"]
    G --> A
```

Halts from `bmad-build-auto` (including `INTENT_GAP`, which it cannot re-interview
a human for) come back in the build subagent's reply and are listed in the round
report; that story is not merged.

## Review, triage, and `bmad-code-review`

`bmad-build-auto`'s review step triages every finding into one of five
buckets — `intent_gap`, `bad_spec`, `patch`, `defer`, `reject` — and appends
counts for all five to the spec's `## Review Triage Log` on every pass.
Content survives differently per bucket: `defer` findings keep full text in
the spec's `deferred:` frontmatter list; `reject` findings are dropped after
being counted — by design, "noise." (The official diagram also shows a
`deferred_work.md` file; the installed `step-04-review.md` writes defers into
the spec's own frontmatter instead. Unreconciled — flagging rather than
guessing at which is current.)

`bmad-code-review` is a fourth, separate skill reusing the identical
review-layer engine, invocable standalone on any diff. It is **not** a step
inside `bmad-build`/`bmad-build-auto` — for a story that already went
through `bmad-build-auto`, the review already happened. `mm-plo-orchestrator`
does not call it: after the merge it runs its own inspection-only review per
story (no skills, no subagents) and checks each finding itself before counting it.
