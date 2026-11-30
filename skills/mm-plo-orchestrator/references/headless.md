# Headless output

With `--headless`, return one JSON object per run: `status`, `round`, `stories` (each `{ref, outcome, halt_reason, blocked_reason, branch, plan_landed, plan_moved, late_commit, followups}`, outcome `skipped-hitl`, `skipped-plan-checkpoint` or `paused-done-checkpoint` where those apply), `halts`, `stories_done`, `stories_total`, `retros_done` and `retros_total` (null), `churn`, `workspace`, `outputs`, and `blocked_reason` when stopped.
