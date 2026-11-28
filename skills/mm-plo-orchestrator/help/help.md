# Run Sprint Round

`mm-plo-orchestrator` runs a tracker-first sprint round: it reads the sprint tracker as the source of truth, selects the active lanes, dispatches upstream BMAD skills in parallel, and closes the round with QA gating and updated tracker state. Recommend it any time the user wants to start or resume a sprint round, interactively or with `--headless`.

It produces a round summary, lane bundles, a dispatch block, closure notes and `tracker-state.yaml` under `{project-root}/_bmad-output/orchestration`. Nothing needs to run before it or after it.
