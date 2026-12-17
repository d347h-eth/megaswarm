# Which role needs a different model?

December 16, 2026 · [Choosing what to delegate](../coordination.md#decompose-the-assignment) · [Changing the swarm](../operation.md#should-we-keep-a-change-to-the-swarm)

**Our synthesis.** Price a worker together with the lead's checking and repair. Before changing models, find one missed decision the next agent can settle. For a cheap probe, ask for the input, observed result and a command the lead can rerun without repeating the search.

## Who should get the next attempt?

These are our proposed interventions. The [December 17 follow-up](#what-should-the-replacement-inherit) distinguishes scheduled handoffs from observed failures. We have no general evidence for a failure count at which a stronger worker should take over.

- **Missing evidence.** Retain a worker that can fill a specific gap in its evidence. If every worker lacks the same tool, reference or ruling, assign that prerequisite once.
- **A repeatable miss.** Give an independent verifier the smallest failing case, expected behavior and a neighboring case that must still work. If the worker keeps missing a clear obligation under a trusted check, try another model on that same case and starting revision. Record any extra hints. If the replacement saw the failure, credit the handoff. To compare models, give both workers the same hints.
- **A shared failure.** When the parts pass separately, give one owner the [first failing interaction](../methods/parallel-implementation.md#when-the-base-moves). Retain affordable probes that produce independent observations. Stop expanding the team if the lead has to rediscover each result.

**What supports the split?** In Samway et al.'s fixed-size asynchronous ProgramBench experiment, a GPT-5.6 Sol lead worked with 2–16 Luna workers at medium effort. Workers received only their assignment. From two to sixteen workers under planning guidance, their reference runs grew from 15 to 109. With implementation guidance, workers' share of source edits grew from 54% to 85%, yet the lead still ran the reference only five to six times after the last report. From four to sixteen implementers the reward change was −1.5 points (paired 95% interval −3.4 to +0.4). Figure 8 specifies a single run for fixed teams. The authors inferred activity from shell commands. The result gives no general worker limit.

**Where could the decision reverse?** On 16 Commit0-Lite libraries with stubs and tests, implementation guidance led the single-stage choices in eight of ten settings. The study did not isolate a worker-model change there. Check whether work arrives with independently testable boundaries before generalizing.

https://arxiv.org/html/2610.17471v1 (§§3, 6–7, appendices C.1, C.8, C.13)

## Does the cheaper team beat doing it solo?

**Our recount of Lyu, Yin and Zhang's earlier NL2Repo runs.** Compare GPT-5.6 Sol alone (`S0`), with Luna as the default worker (`D20L`) and with Sol workers (`N20S`). These are setup labels. The protocol specifies `xhigh` for the run, while the analysis script identifies this older `N20S` as low-effort children. The paper's later comparison uses `xhigh` Sol and medium Luna children. We cannot verify each served setting or isolate model from effort.

On all **26 tasks** the Luna setup cost less on average than the Sol team and more than solo. Against solo it scored higher on ten tasks, tied on five and lower on eleven. Mean full-run inference cost and adjusted score were $4.99 and 64.76% with Luna workers, $8.15 and 67.64% with Sol workers, $2.96 and 66.01% solo. These are estimates at unequal spend.

**Where could switching save money?** At the last checkpoint, Luna teams spent less on children than Sol teams on every task. Luna teams spent more on the lead on 16 tasks. Children accounted for just 3.4% of summed Luna-team spend at these checkpoints ($13.32 of $387.56). Check how much lead work disappears if a worker changes. The archive cannot tell us why the lead spent more on any given task.

**Check the judge before escalating.** On `sqlparse`, each run had 461 tests. Across three runs per setup, original results favored Luna workers (883 passes, Sol workers 737, solo 631). After the study's file-isolated adjustments, the order reversed (883, 956, 1,000). This was the only team ranking reversal between unadjusted and adjusted replay counts on common denominators. Comparing the original reward field with adjusted scores adds `jsonlines` and `justext`. The authors report swapped denominators there. The `jsonlines` Sol team's second original reward equals 26/61, while both replay counts give 26/27.

**How much code did the lead revisit?** In the released `sqlparse` R2 examples, the Luna setup logged nine spawns and workers patched 22 Python files. After the last recorded child turn ended, the lead patched 13 of those files. In the separate Sol setup, 15 spawns and 20 worker-touched files yielded 13 touched again. These counts identify where to inspect for integration costs. They cannot distinguish planned assembly from rework. Before escalating the writers, ask which of these edits repaired a worker's local miss, which reconciled two valid parts and which reflected a new requirement. Only the first category directly challenges the assigned worker's result.

**Reproduction.** Paths are relative to the top directory of each archive. In `tier1-reproduce.tar.zst` use `figures/artifacts/traj/out/nl2repo-replay-curves-v1.json`. Exclude `math-verify` and `pdfplumber-stable` (first Sol team runs excluded for HTTP 503) and `ipytest` (missing second Sol team run). Average R1–R3 within task and setup, then compare tasks. The replicate numbers do not identify matched trials. Across 234 records use the last `points` entry for `usd_children`, `usd_main` and `score_lo` (equals `score_hi`), `off_lo/n_tests` for unadjusted replay, `cost_total.usd` for full spend and `official_reward` for original ranking. Including all 29 tasks using available runs after the two exclusions preserves both full-run cost orderings and all three reversals.

For file counts, use `tier2-derived-trajectories.tar.zst`, under `trajectories_derived/out/`, `sqlparse-R2-{D20L,N20S}/events_full.jsonl`. Count `spawn` events. Intersect distinct child `writes` under `sqlparse/` ending in `.py` with those by `main` after the last child `thread_end`. Require `patch_ok=true` for both. This misses edits made by other means.

https://huggingface.co/datasets/cogito233/subagent-study-data/tree/ec9bc182dbd5b2b6e0974082a76b33934dd1756d

https://github.com/cogito233/subagent-study/blob/a4c223c166c1afe19d7b24af7e56f8fec088fd7d/analysis/rq1_parallelism/analyze_nl2repo30.py#L5-L40

Under `tooling/harbor_lane/protocols/` in tier 1 see `native-primary-three-replicate-v0.1.md:19–32` and `native-primary-sol-sol-amendment-v0.2.md:33–39`. The scorer prices each thread using its first available model and falls back to Sol for missing prices (`scorer/replay_curves/replay_curves.py:1089–1136,1266–1281`).

https://arxiv.org/html/2611.33893v1 (appendices A.1–2, B table 8)

## Can changing the planner change the worker bill?

Cursor reports a SQLite reconstruction with Opus 4.8 planning and Composer 2.5 implementing. Workers cost $411 of $1,339 total. Holding everything else fixed, halving worker cost would save only 15.3% overall. A Fable 5 planner cost less but its Composer workers used several times as many tokens and the whole run cost more. Check delegated scope and downstream calls before replacing a planner. Strategies varied, the model matrix was incomplete and the hidden suite tested a subset of behavior.

https://cursor.com/blog/agent-swarm-model-economics (SQLite experiment, Model economics)

## Did the model selector change the model?

**Source prediction.** Nanoevolve's `fib` example gives Sonnet 5.5 at medium effort twice the weight of Haiku 5.5 at high effort. In native `run` a weighted draw picks a writer. A new best triggers a Sonnet audit at high effort. Without rotation, external `wave` chooses the model by slot and passes only that choice to the selector. It saves the planned label when ingesting results. A caller still has to launch and verify the actual worker.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/fib/target/nanoevolve.json#L10-L33

**Hold the history fixed.** With default seed 1 and fresh state, the first external wave plans Sonnet, Haiku, Sonnet against the baseline. Suppose IDs 1 and 3 clear review and beat it, 1 is best and 2 fails. Compare slot zero of the next wave, ID 4. Switch only `model_selection` from `weights` to `thompson`. Both policies plan Sonnet on island 1, which has no eligible children.

- Weighted selection consumes one random draw. The next draw, 0.882953, exceeds the empty island's 0.5 cutoff, selecting the baseline as parent.
- Thompson sampling credits Sonnet with two successes. Sampling Beta(3,1) for the sole eligible model consumes four draws. The next draw, 0.066521, selects the global best, ID 1.

**Our decision.** This change can alter the starting tree and prompt without replacing the writer. Check the requested model and effort against the session that actually returned the patch. Compare on matched parents if testing the model. If testing the whole policy, retain the differing assignments and charge the [full review and analyst cost](2026-12-16-swarm-economics.md#when-can-a-wave-exceed-the-limit).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L645

Under `src/` see `config.rs:37–64,217–242`, `swarm.rs:19–33,134–142`, `engine.rs:171–206,238–247,323–341,540–564,583–604,745–764`, `run.rs:47–63,99–110`, `db.rs:150–153,229–236,242–251`, `select.rs:22–88` and `util.rs:58–75`. We inspected sources and released records. We ran no upstream workloads.

## What should the replacement inherit?

**December 17 follow-up.** Decide separately whether to keep the working tree, share the previous worker's reasoning and change models. The studies below changed different parts of the handoff.

**Interrupting unfinished work.** KC and Budathoki took 181 checkpoints from 75 SWE-bench Verified tasks with the same predecessor model. Three successor models resumed from each checkpoint. Compared with a task description and files alone, providing the prior event trace reduced median event counts by 57–59% and improved resolution by 6.1–14.9 percentage points across successors. Of the checkpoints, 61 already contained a solution. Preserving solved work and rescuing a failure are different jobs.

https://arxiv.org/html/2606.02875v2 (§§3–5, Tables 1–2)

**Switching at a scheduled point.** Ganz et al. kept edits fixed at handoff and varied the history supplied. Across seven switch points on SWE-bench Verified, omitting the trace instead of passing it in full raised the pass rate by 3.1 points for Haiku to Opus and 12.2 for Luna to Sol. In the reverse directions omitting it lost 4.7 and 5.6 points. They compared tasks reaching the switch under all four history treatments at each point. Timing was set in advance. The experiment does not tell a lead when a struggling worker has exhausted its options.

https://arxiv.org/html/2608.24358v1 (§§3–4, Appendix A.3 Table 8)

**After an actual failure.** In [Di Yang's exploratory pilot](https://ioet-y.github.io/blog/failure-complementarity/), both recovery attempts used fresh sessions. Devstral Small 2 and GLM-4.7-Flash were selected for similar performance. Each failed workspace went to the same model again and to the other model, with three repeats of each condition. Most initial runs submitted an answer. This is weak evidence for handling live stalls.

**Our recount.** In `results/data/branches.csv`, take the 60 tasks of `pilot_v2`. Group the 87 failed initial workspaces by task and initial model. Match `recovery_A_to_B` outcomes across that experiment and `pilot_v2_r2` and `pilot_v2_r3`, without the optional note. Switching resolved 35 of 261 attempts versus 31 for same-model retries. Across the three repeats, switching won on 12 workspaces, lost on 14 and tied on 61. Resampling the 50 distinct tasks with failures together with all their comparisons reproduces the reported 95% interval of −4.2 to +7.1 percentage points around the pooled difference of +1.5. Neither worker continued the original session. This leaves the benefit of a capability upgrade open.

https://github.com/IoET-y/failure-complementarity/blob/10658ed24aa667b13e6566c934a6a1e87ba81f6f/results/data/branches.csv

https://github.com/IoET-y/failure-complementarity/blob/10658ed24aa667b13e6566c934a6a1e87ba81f6f/scripts/analyze_from_csv.py#L99-L175 (also lines 20 and 39–54)

## When did read-only delegation lower total cost?

Saad, Rahman and Sharma let the lead keep write access and optionally delegate bounded read-only tasks. On 100 paired SWE-Bench Pro issues with a Haiku 4.5 lead, median API cost fell from $1.53 to $1.32. Both setups solved 23 issues, delegation alone solved eight and solo alone seven. There was one run per condition per issue. Similar totals hid different misses. The study establishes neither equivalent quality nor lower latency. Unlike the [repository-building comparison](#does-the-cheaper-team-beat-doing-it-solo), this tests whether a lead can offload investigation while retaining implementation.

https://arxiv.org/html/2612.02273v1 (§§II–IV, Tables III–VI and §VII)
