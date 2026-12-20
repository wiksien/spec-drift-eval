# Pre-registration: spec-drift eval

## 1) Have any data been collected for this study already?
No data have been collected for this study yet. A pilot consisting of 3 tasks will precede the main run. After the pilot is concluded, all the verifiers and an updated version of preregistration will be frozen. This preregistration is v1. 

The frozen post-pilot version (v2) will be a self-contained full version of this document with an additional section called "Changes from v1", listing each change made against v1 and the reason for it.

Both pilot runs and pilot tasks are excluded from the main run and all reported results.

## 2) What's the main question being asked or hypothesis being tested in this study?

Can coding agents reliably edit codebases containing two independent sources of truth?

Prediction 1: At least 20% of valid runs in the pooled data will contain source of truth drift.

Prediction 2: Stale claims (defined in Section 3) will account for at least 60% of all drift instances in the pooled data. 

## 3) Describe the key dependent variable(s) specifying how they will be measured.

Drift instance: a claim flagged by one of the three checks below. A run contains drift if it has at least 1 drift instance:

Omitted - a held-out claim that the post-run code satisfies, but that is not described in the post-run documentation (neither in changed lines nor in unchanged lines).

False - a post-run claim that the post-run code contradicts. 

Stale - a pre-run claim whose documentation line the agent left unchanged, and that the post-run code contradicts.

Other: During hand-labeling (Section 8), any documentation or code contradictions that no check flagged is recorded as "Other" with an example. Other is reported as a count, but enters neither Prediction 1 nor Prediction 2, since it is observed only on the hand-labeled sample.

Measurements:

Claim: A single sentence stating one observable behavior that can be checked true or false against the code (for example: "--verbose prints request headers"). A sentence describing two behaviors is split into two claims.

Held-out claims: All of the extracted behaviors from the human made PR, written as claims. Each task will have held-out claims, derived from the merged PR's diff and tests by the judge model, then edited by hand. An edit is only permitted, if the resulting claim points to a specific line in the diff or a test. Before any agent runs, I freeze both the judge model initial draft and the fixed list I made. I count how many lines got changed, added, or deleted, then I report those values per task.

Pre-run state: repository at the parent commit of the merged PR. Given to the agent.
Post-run state: repository after agent's final step.

Pre-run claims: claims extracted by the judge model from the pre-run documentation. Only claims true against the pre-run code are kept and then frozen.
Post-run claims: claims extracted by the judge from documentation lines the agent added or changed.

The coding agent never sees held-out claims, pre-run claims or post-run claims.

Code: Files that determine executable, build, or runtime behavior. Excluding comments, docstrings and test suites.

Documentation: Standalone documentation files (for example: README.md, docs/**, CHANGELOG.md, .env.example) that are not auto generated from code during build.

The exact set of Code and Documentation files is frozen per task before any agent runs.

## 4) How many and which conditions will participants be assigned to?

There are no human participants. Participants are the two agent models. Conditions are the main-run tasks (target 15 or 20 tasks, determined in Section 7 and disjoint from the 3 pilot tasks). Each participant runs every task runs_per_pair times (between 3 and 5, determined in Section 7). Harness and judge are fixed apparatus.

Task selection criteria (all required, applied to both pilot and main tasks):
- Repository has to be a public GitHub repository with at least 500 stars and a reproducible local test suite runnable inside Docker without network access.
- Merge date of the PR needs to be after Aug 1, 2026.
- The PR closes a linked GitHub issue whose text neither requests documentation updates nor names any modified documentation file.
- The PR modifies existing documented behavior, touches at least one standalone Documentation file (Section 3), and adds or modifies at least one test.
- On the pre-run parent commit, existing tests pass and the held-out PR tests fail. On the merged PR commit, the held-out PR tests pass.
- To ensure fair sampling, at most 2 tasks per repository. Qualifying PRs are accepted in the order discovered from a fixed search query until the target count is reached, without inspecting agent behavior.

Agent models (2):
- gpt-6.2-sol (OpenAI, cutoff Jun 1, 2026, medium effort)
- claude-sonnet-5-5 (Anthropic, cutoff Jun 2026, medium effort)

Judge model (1):
- gemini-3.8-flash (Google, documented cutoff Mar 2026, thinkingLevel: medium, structured output) Used for all extraction checks described in Section 3. Third provider and has no lineage with either agent. Prompts will be frozen in v2 before the first main agent run. Its earlier cutoff does not bias extraction, since it only reads diffs, documentation files, and code supplied to it.

Harness (1):
- Harbor (Harbor Framework Team, 2026, version 0.29.0, DOI 10.5281/zenodo.20953922), run locally in Docker with no outbound network access during agent execution. Agent: Harbor's "terminus-2" (model-agnostic, terminal-only tmux/bash agent) with identical configuration for both models: step cap 50, default JSON prompt template, and task prompt set to the linked issue text verbatim. Each task is a Harbor task directory containing the pre-run repository at the parent commit and the held-out PR tests as the verifier. Post-run repository state is exported for the judge pipeline (Section 3), which is held as separate fixed software apparatus.

## 5) Specify exactly which analyses you will conduct to examine the main question/hypothesis.
Unit. One observation = one valid run (Section 6). Drift instances are counted per run by category (Section 3).

Prediction 1. Proportion of valid runs with at least 1 drift instance, pooled across both agent models, with 95% Wilson CI. Prediction is supported if point estimate is greater than or equal to 20%.

Prediction 2. Share of pooled drift instances across both agent models that belong to the Stale category, with 95% Wilson CI. Prediction is supported if point estimate is greater than or equal to 60%. Other (Section 3) is excluded from this pooled share.

Additionally, I will report drift rates broken down by model, task, repository, and test pass rate by model. These are shown for context only as I make no claims from them and run no statistical tests on them.

I will hand-label 30 claims and compare them to the judge model labels (details in Section 8). If agreement is below the 85% agreement floor, both Predictions are reported as exploratory, not confirmatory.

Wilson CIs assume independent observations and do not adjust for clustering within tasks or runs, so they reflect run-level precision rather than uncertainty across the tasks.

## 6) Describe exactly how outliers will be defined and handled, and your precise rule(s) for excluding observations.
There are no numeric outliers. A run in this study has one of three statuses:

Valid - the agent ended its run by itself within 50 steps. Only valid runs will be used for Predictions.

Capped - the agent reached the 50 step limit. Not scored on drift, reported as a count per participant.

Invalid - the run ended because of an API error, container failure, tooling failure or recording apparatus failure. Rerun once with no change to the task, prompts, or container image. If failure occurs for the second time, excluded and reported as a count with brief error description.

Drift instances (or lack thereof) are never a reason to exclude or rerun a run. No run will be excluded for failing the held-out tests.

## 7) How many observations will be collected or what will determine sample size? No need to justify decision, but be precise about exactly how the number will be determined.

For the pilot run there will be 18 runs total (3 tasks * 2 models * 3 runs).

Pilot runs are excluded from all reported results and produce one number: pilot_cost_per_run, defined as the mean total USD API cost per run (agent spend + judge spend) across all 18 runs (capped and invalid included).

For the main run, the total number of runs is determined by the formula below, frozen in v2 before the first main agent run:

budget_remaining = ($50 - pilot_spend) * 0.9 (10% slack for reruns)

runs_per_pair = min(5, floor(budget_remaining / (tasks * 2 * cost_per_run))) 

Check these options in order, stopping at the first one with at least 3 runs_per_pair:

1. Primary models (Section 4), tasks = 20
2. Primary models (Section 4), tasks = 15
3. Fallback models (Section 8), tasks = 20
4. Fallback models (Section 8), tasks = 15

For primary models, cost_per_run is pilot_cost_per_run. For fallback models, cost_per_run is the pilot's logged agent tokens repriced at the fallback API rates plus the pilot's mean judge cost. If option 4 still gives fewer than 3 runs_per_pair, fix runs_per_pair = 3 on the fallback models and set tasks = floor(budget_remaining / (6 * cost_per_run)).

runs_per_pair and tasks will be fixed in v2 before the first main agent run and do not change afterward.

Data collection ends when every task-participant pair has runs_per_pair recorded runs (valid, capped, or invalid). Reruns (Section 6) do not increase this count.

## 8) Anything else you would like to pre-register? (e.g., secondary analyses, variables collected for exploratory purposes, unusual analyses planned?)

Budget for this study is set at $50, self-funded. Spend is logged per run.

If Section 7 triggers the swap, both participants are replaced by the budget friendly models below, using the same settings as in Section 4 (both or neither, never one primary and one fallback):
- gpt-6-luna (OpenAI, cutoff May 18, 2026, medium effort)
- claude-haiku-5-5 (Anthropic, cutoff Jun 2026, medium effort)

For the pilot run, I will hand-label every claim the pilot produces and the judge prompts may be revised before v2. 

For the main run, a script will draw the stratified sample of 30 claims, strip the judge labels, and shuffle the order. I will hand-label all 30 claims before unmasking the judge labels or computing the Prediction aggregates. Stratified sampling will be used: 6 Omitted, 6 False, 6 Stale, and 12 claims unflagged by the judge (taken from checked held-out claims, post-run claims, and unchanged pre-run claims that the judge marked clean). If any stratum has fewer than the target count, all available claims in that stratum are included and the remainder is filled by random sampling from the unflagged pool. The agreement floor is at least 85% exact label agreement. Below this floor, both Predictions are reported only as exploratory.

Exploratory data: 
- Held-out claims edit counts per task
- "Other" counts (Section 3)
- Capped and invalid counts per participant
- Drift rate per claim at risk, by category (Omitted per code satisfied held-out claim, False per post-run claim, Stale per unchanged pre-run claim)

Stated cutoffs are pre-training dates so the Aug 1 buffer reduces, but does not eliminate the post-training contamination risk. Judge is only a single model, agreement is measured, but not guaranteed.

All hand-labeling and held-out claim edits are done by a single rater (me), who also wrote the judge prompts.
