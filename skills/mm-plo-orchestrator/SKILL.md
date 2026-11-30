---
name: mm-plo-orchestrator
description: Runs rounds of ready tickets in parallel worktrees until nothing is ready. Use when user says "orchestrate a sprint round", "run the ready tickets", or "run the board".
---

# mm-plo-orchestrator

Run the ticket board in rounds. Each round builds every ready story in its own harness worktree, merges the branches to `main`, reviews them from this session, reports to Sofia (`bmad-agent-po`), and repeats until nothing is ready. The ticket tree is the only state: no tracker file, no lane map. `--headless` returns JSON instead of prose.

## On activation

1. Run `uv run {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --project-root {project-root} --key workflow`. If it fails, stop and offer the `bmad` skill's setup or repair.
2. Treat `{workflow.persistent_facts}` as context (`file:` entries are paths or globs).
3. `{project_name}` is the folder name of `{project-root}`. `{round_folder}` = `{workflow.output_dir}/{workflow.output_folder_name}`, created if missing. Round `N` starts at 1, or after the highest `round-*` there. If `git check-ignore -q` says `{round_folder}` or `.claude/worktrees/` is not ignored, append it to the file that `git rev-parse --git-path info/exclude` prints (never type the path) and say so, so reports and worktrees never dirty `main`.

## A round

### 1. Next

Require a clean `main`: on branch `main` with `git status --porcelain --untracked-files=no` empty. Otherwise stop and report what is dirty, without building anything. Then record `R0` (`git rev-parse HEAD`) and `baseline` (`git status --porcelain`).

`uv run {project-root}/_bmad/method/scripts/tickets.py --project-root {project-root} next`. Take every `ready_to_start` row. For each, `tickets.py find <ref>` gives `story_file`, `plan`, `verify`, `hitl`; keep them as the story's record.

A ticket with `hitl: true` or a `plan_checkpoint` on its row is not built unattended: skip it, and list it in the report and JSON as `skipped-hitl` or `skipped-plan-checkpoint` with its ref and title, for a human to take. A row with `done_checkpoint` is built, and pauses the loop in step 5. If no buildable row is left, go to **When nothing is ready**.

### 2. Build

Start one subagent per story with `isolation: "worktree"` and `model: {workflow.build_model}`, all in one message; the harness runs them asynchronously and sends a notice per worker. The harness creates each worktree under `.claude/worktrees/` on branch `worktree-agent-<id>`, from the local `HEAD` when Claude Code's `worktree.baseRef` is `head` (required, see `help/help.md`). Its whole prompt is `Stay in your worktree; never write to the main checkout. Run bmad-build-auto on ticket <ref>.` plus the reply format below. `<ref>` is the row's `ref` verbatim (for example `1`), never a file path: a path into the main checkout pulls the run into it. Keep the word `ticket`: a bare ref is read as a loose description, and its plan never reaches the tree. It replies with exactly:

```
status: <built|blocked|halt>
halt_reason: <blocking condition, or none>
worktree: <your worktree path>
branch: <your branch>
commit: <branch tip when you finish>
plan: <path of the plan file>
test: <command that proves this story, or none>
```

Take `<worktree>` and `<branch>` from the reply, confirmed in `git worktree list`; a mismatch is a halt. At the completion notice the branch tip is final, so use it; if it differs from the reported `commit`, record `late-commit: <commit>..<tip>` and go on. If `R0` is not an ancestor of `<branch>` (`git merge-base --is-ancestor R0 <branch>`), halt `stale base`: `worktree.baseRef` is not `head`.

After each finished run, a follow-up's included, and before any check of `main`, let `<plan>` be `find`'s `plan` path relative to `{project-root}` (beside the ticket) and `<src>` the reported `plan`. If `<src>` is not `<worktree>/<plan>`, whether outside the worktree or elsewhere in it: when `<plan>` is tracked on `main` (`git cat-file -e HEAD:<plan>`) or exists in the worktree with different content, halt `plan conflict: <plan>` and touch nothing; otherwise move `<src>` to `<worktree>/<plan>` (`git mv` when tracked) and record `plan_moved: yes` (otherwise `no`).

A reply is not the end of the worker: record its agent id at launch and treat the story as finished only on the harness's completion notice (`<task-notification>` with that id, status `completed`). A failed or killed notice is a halt.

A reply that is missing, malformed, or says `blocked` or `halt` is a **halt**: do not merge that story. A story whose build never started is a halt too. For every halt, run `tickets.py --project-root <worktree> find <ref>` and take `blocked_reason` from its plan, with the plan's `## Auto Run Result`, else the reply's `halt_reason`. When the ticket has no plan because the run did not resolve it, read the newest `bmad-build-auto-result-*.md` in the worktree's initiative folder (`{output_folder}/{active_initiative}`) instead. Keep these texts verbatim for the report, and leave the story for Sofia to mark `blocked` so the next round does not start it again.

**Check the worktree** of each built story with `git status --porcelain`. Nothing: continue. Only the story's own plan file (`find`'s `plan`): `git add -- <plan>` and commit it on the story branch. Anything else: halt `dirty worktree: <file names>`, do not merge, and leave the worktree in place.

**Follow-up.** Read `followup_review_recommended` from the plan's frontmatter. When it is `true`, start one more worker with the same prompt in the same worktree, once per story per round, then check the worktree again. Record `followups: n`; a second `true` goes into the report as a residual risk.

### 3. Merge

Before each merge, check `main`. `git status --porcelain`, ignoring `.claude/worktrees/`, must equal `baseline`, else record `worktree escape: <files>`. `git log --first-parent --no-merges R0..HEAD` must be empty, else record `built-on-main: <sha> <subject>`: that story is not merged, merging stops, and `main` is never rewritten. The plan, wherever it was written, has been moved above and is never an escape. An escaped file whose content is identical to any file on a story's branch, at whatever path (`git hash-object` against `git ls-tree -r <branch>`), is removed from `main` (`rm`, or `git restore --staged --worktree -- <file>` when tracked); any other escaped file stays, is named in the report, and its story is not merged.

Merge each finished, built branch to `main` one at a time, in ticket order, recording `main`'s commit first: `git merge --no-ff --no-commit <branch>`. Never `git reset --hard`.

- **Conflict:** `git merge --abort`, stop merging, and report the story and files. Leave every remaining worktree and branch in place.
- **Test:** on the merged tree, before anything is committed, run that story's `verify` (or the build's `test` when `verify` is empty). On a pass, `git commit -m "Merge story <ref> <title> (<branch>)"`. On a fail, `git merge --abort`, record the story as a halt with the output, and carry on with the next branch. No command at all is recorded as `no test`, never as a pass, and the merge is committed with that flagged in the report.
- **Plan:** `plan_landed: yes` only when `git cat-file -e HEAD:<plan>` succeeds after the story's merge commit; an untracked file, a plan not at `<plan>`, or a story not merged, is `no`.
- **Branch moved:** after the commit, `git rev-list main..<branch>` must still be empty. If not, the branch moved during the merge: record `late-commit: <sha>` and halt that story.

Once a story is merged (`git rev-list main..<branch>` empty), remove its worktree and branch: `git worktree remove <path>`, then `git branch -d <branch>`, never `--force`. A worktree that refuses (locked, dirty) stays; list each remaining `<path> <branch>` with the reason in the report, and never unlock or delete it.

### 4. Review

From this session, one subagent per merged story, `model: {workflow.review_model}`, all in one message; wait for each reviewer's completion notice. Use `{skill-root}/references/reviewer-prompt.md` as its prompt, with the story's `story_file` and the diff `git diff <recorded commit> HEAD` taken right after that story's commit. The reviewer inspects only: no skills, no subagents, no edits.

A finding counts only after you have checked it yourself against the code on `main`. Classify each checked finding: `patch` (a real defect to fix), `defer` (real, out of scope), `reject` (wrong or noise; counted, then dropped). Report each `patch` under its story as a follow-up for Sofia; do not fix it here.

### 5. Report

Write `{round_folder}/round-{N}.md` with, per story: outcome, any halt with its `blocked_reason`, `branch`, `plan_landed`, `plan_moved`, any `late-commit`, `followups`, test result, the plan's `deferred` list, and the classified findings.

Then tell Sofia, as in **Cross-Session**, what needs a mark: a halt (`blocked`, with its reason) and a patch (a new ticket). A merged story already reads `built` from its plan; `done` is for Sofia or the user to accept. If no PO session is live, `po-report-{N}.md` is the hand-off: say so, and stop after the closure line only when something needs a mark (a halt, a patch, or a story whose ticket does not read `built`); otherwise go on.

Emit the closure line from the `counts` of `tickets.py status` only, never from `next` (its `in_progress` group also lists built stories): `done` = `counts.done`, `in-progress` = `counts.in-progress`, `review` = `counts.review`, total = `counts.total`, an absent key being 0. Its format is bound to the Stop-hook matcher in `help/help.md`, so keep it exact:

```
ROUND {N} | done: {X}/{total} | in-progress: {A} | review: {B} | retros: n/a | churn: none|detected|rate-limit
```

`churn: detected` when the round advanced no story, or when the next `tickets.py next` returns the same buildable stories still `ready_to_start` (not counting skipped ones), meaning nothing moved their tickets: stop and say so. `churn: rate-limit` when an API rate limit interrupted the round. When a merged story's row had `done_checkpoint`, stop instead, with outcome `paused-done-checkpoint` for that ref; re-running the skill continues. Otherwise start round `N+1` at step 1.

## Cross-Session

Find the live PO session with `ListAgents` and send the outcome with `SendMessage`. This reaches live Claude Code sessions only. Before sending, say in the conversation what you are about to send and why. If no PO session is live, write the outcome to `{round_folder}/po-report-{N}.md`, the one hand-off file, for Sofia to read later.

## When nothing is ready

Do not just stop. Run `tickets.py next` once more and report its `in_progress` and `blocked` rows, each with `waiting_on` or `blocked_reason`, and any `ready_to_refine` rows. This is the cue for the user to decide with Sofia what to ready next.

## Headless

With `--headless`, return one JSON object per run: `status`, `round`, `stories` (each `{ref, outcome, halt_reason, blocked_reason, branch, plan_landed, plan_moved, late_commit, followups}`, outcome `skipped-hitl`, `skipped-plan-checkpoint` or `paused-done-checkpoint` where those apply), `halts`, `stories_done`, `stories_total`, `retros_done` and `retros_total` (null), `churn`, `workspace`, `outputs`, and `blocked_reason` when stopped.

## Constraints

- Tickets are the source of truth. Never write a tracker file or mark a ticket yourself: Sofia marks.
- Every halt appears in the round report and the headless JSON. A halt is never folded into a count.
- One merge at a time, nothing after a conflict, and `main` is never reset: a failed merge is aborted before it is committed.
- A `hitl` or `plan_checkpoint` ticket is never built unattended.
- Upstream skills stay authoritative; this skill orchestrates and does not copy their logic.
