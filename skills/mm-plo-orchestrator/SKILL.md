---
name: mm-plo-orchestrator
description: Runs rounds of ready tickets in parallel worktrees until nothing is ready. Use when user says "orchestrate a sprint round", "run the ready tickets", or "run the board".
---

# mm-plo-orchestrator

Run the ticket board in rounds. Each round builds every ready story in its own git worktree, merges the branches to `main`, reviews them from this session, reports to Sofia (`bmad-agent-po`), and repeats until nothing is ready. The ticket tree is the only state: no tracker file, no lane map. `--headless` returns JSON instead of prose.

## On activation

1. Run `uv run {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --project-root {project-root} --key workflow`. If it fails, stop and offer the `bmad` skill's setup or repair.
2. Treat `{workflow.persistent_facts}` as context (`file:` entries are paths or globs).
3. `{project_name}` is the folder name of `{project-root}`. `{round_folder}` = `{workflow.output_dir}/{workflow.output_folder_name}`, created if missing. Round `N` starts at 1, or after the highest `round-*` there.

## A round

### 1. Next

Require a clean `main`: on branch `main` with `git status --porcelain --untracked-files=no` empty. Otherwise stop and report what is dirty, without building anything.

`uv run {project-root}/_bmad/method/scripts/tickets.py --project-root {project-root} next`. Take every `ready_to_start` row. For each, `tickets.py find <ref>` gives `story_file`, `plan`, `verify`, `hitl`; keep them as the story's record.

A ticket with `hitl: true` or a `plan_checkpoint` on its row is not built unattended: skip it, and list it in the report and JSON as `skipped-hitl` or `skipped-plan-checkpoint` with its ref and title, for a human to take. A row with `done_checkpoint` is built, and pauses the loop in step 5. If no buildable row is left, go to **When nothing is ready**.

### 2. Build

For each story, from `{project-root}`: `git worktree add {workflow.worktree_dir}/<story-slug> -b story/<story-slug> main`. Copy `_bmad/custom/config.user.toml` into the worktree's `_bmad/custom/`, because it is untracked and holds `active_initiative`; this one file is only copied, never edited. If `story_file` is untracked and missing in the worktree, copy it in at the same relative path.

Start one subagent per story, `model: {workflow.build_model}`, all in one message and blocking. Its whole prompt is `Work in <worktree>. Run bmad-build-auto on ticket <ref>.` plus the reply format below. Keep the word `ticket`: a bare ref is read as a loose description, and its plan never reaches the tree. It replies with exactly:

```
status: <built|blocked|halt>
halt_reason: <blocking condition, or none>
plan: <path of the plan file>
test: <command that proves this story, or none>
```

After each reply, a follow-up's included, if its `plan` path is outside `<worktree>`, take it relative to `{project-root}` as `<rel>`. If `<rel>` is tracked on `main` (`git cat-file -e HEAD:<rel>`), or exists in the worktree with different content, halt `plan conflict: <rel>` and touch nothing. Otherwise move it to `<worktree>/<rel>` and record `plan_moved: yes` (otherwise `no`).

A reply that is missing, malformed, or says `blocked` or `halt` is a **halt**: do not merge that story. A story whose build never started is a halt too. For every halt, run `tickets.py --project-root <worktree> find <ref>` and take `blocked_reason` from its plan, with the plan's `## Auto Run Result`, else the reply's `halt_reason`. When the ticket has no plan because the run did not resolve it, read the newest `bmad-build-auto-result-*.md` in the worktree's initiative folder (`{output_folder}/{active_initiative}`) instead. Keep these texts verbatim for the report, and leave the story for Sofia to mark `blocked` so the next round does not start it again.

**Check the worktree** of each built story with `git status --porcelain`, ignoring your own copies (`config.user.toml`, a copied `story_file`). Nothing: continue. Only the story's own plan file (`find`'s `plan`): `git add -- <plan>` and commit it on the story branch. Anything else: halt `dirty worktree: <file names>`, do not merge, and leave the worktree in place.

**Follow-up.** Read `followup_review_recommended` from the plan's frontmatter. When it is `true`, start one more worker with the same prompt in the same worktree, once per story per round, then check the worktree again. Record `followups: n`; a second `true` goes into the report as a residual risk.

### 3. Merge

Merge each built branch to `main` one at a time, in ticket order, recording `main`'s commit first: `git merge --no-ff --no-commit story/<slug>`. Never `git reset --hard`.

- **Conflict:** `git merge --abort`, stop merging, and report the story and files. Leave every remaining worktree and branch in place.
- **Test:** on the merged tree, before anything is committed, run that story's `verify` (or the build's `test` when `verify` is empty). On a pass, `git commit --no-edit`. On a fail, `git merge --abort`, record the story as a halt with the output, and carry on with the next branch. No command at all is recorded as `no test`, never as a pass, and the merge is committed with that flagged in the report.
- **Plan:** `plan_landed: yes` only when `git cat-file -e HEAD:<rel>` succeeds after the story's merge commit, `<rel>` being the plan's path relative to `{project-root}`; an untracked file, or a story not merged, is `no`.

Remove the worktree and branch of each story merged cleanly: delete your own copies, then `git worktree remove <path>`, never `--force`, and `git branch -d story/<slug>`. If removal refuses, leave it and list it in the report.

### 4. Review

From this session, one subagent per merged story, `model: {workflow.review_model}`, all in one message and blocking. Use `{skill-root}/references/reviewer-prompt.md` as its prompt, with the story's `story_file` and the diff `git diff <recorded commit> HEAD` taken right after that story's commit. The reviewer inspects only: no skills, no subagents, no edits.

A finding counts only after you have checked it yourself against the code on `main`. Classify each checked finding: `patch` (a real defect to fix), `defer` (real, out of scope), `reject` (wrong or noise; counted, then dropped). Report each `patch` under its story as a follow-up for Sofia; do not fix it here.

### 5. Report

Write `{round_folder}/round-{N}.md` with, per story: outcome, any halt with its `blocked_reason`, `plan_landed`, `plan_moved`, `followups`, test result, the plan's `deferred` list, and the classified findings.

Then tell Sofia, who marks the stories (`built` for a merged story with a passing test, `blocked` with a reason for a halt, a new ticket for a patch), as in **Cross-Session**. If no PO session is live, `po-report-{N}.md` is the hand-off (see **Cross-Session**): say so, and stop after the closure line, since nothing can mark the board.

Emit the closure line, counts from `tickets.py status`. Its format is bound to the Stop-hook matcher in `help/help.md`, so keep it exact:

```
ROUND {N} | done: {X}/{total} | in-progress: {A} | review: {B} | retros: n/a | churn: none|detected|rate-limit
```

`churn: detected` when the round advanced no story, or when the next `tickets.py next` returns the same buildable stories still `ready_to_start` (not counting skipped ones), meaning Sofia has not marked them yet: stop and say so. `churn: rate-limit` when an API rate limit interrupted the round. When a merged story's row had `done_checkpoint`, stop instead, with outcome `paused-done-checkpoint` for that ref; re-running the skill continues. Otherwise start round `N+1` at step 1.

## Cross-Session

Find the live PO session with `ListAgents` and send the outcome with `SendMessage`. This reaches live Claude Code sessions only. Before sending, say in the conversation what you are about to send and why. If no PO session is live, write the outcome to `{round_folder}/po-report-{N}.md`, the one hand-off file, for Sofia to read later.

## When nothing is ready

Do not just stop. Run `tickets.py next` once more and report its `in_progress` and `blocked` rows, each with `waiting_on` or `blocked_reason`, and any `ready_to_refine` rows. This is the cue for the user to decide with Sofia what to ready next.

## Headless

With `--headless`, return one JSON object per run: `status`, `round`, `stories` (each `{ref, outcome, halt_reason, blocked_reason, plan_landed, plan_moved, followups}`, outcome `skipped-hitl`, `skipped-plan-checkpoint` or `paused-done-checkpoint` where those apply), `halts`, `stories_done`, `stories_total`, `retros_done` and `retros_total` (null), `churn`, `workspace`, `outputs`, and `blocked_reason` when stopped.

## Constraints

- Tickets are the source of truth. Never write a tracker file or mark a ticket yourself: Sofia marks.
- Every halt appears in the round report and the headless JSON. A halt is never folded into a count.
- One merge at a time, nothing after a conflict, and `main` is never reset: a failed merge is aborted before it is committed.
- A `hitl` or `plan_checkpoint` ticket is never built unattended.
- Upstream skills stay authoritative; this skill orchestrates and does not copy their logic.
