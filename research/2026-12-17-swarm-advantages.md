# What did the extra worker change?

December 17, 2026 · Evidence for [comparing a swarm with one agent](../operation.md#is-the-swarm-helping).

**Our synthesis.** Before adding a worker, name either a decision its evidence could change or work it could finish while another owner advances. Follow its contribution into the submitted result. Test whether one agent with the same evidence could do as well. We inspected published records, including selected tool events, without rerunning workloads.

## Did a second agent change the answer?

**A disagreement visible before implementation.** In Li et al.'s [NL2Repo comparison](https://arxiv.org/html/2610.10263v1#S7) on `trimming`, the Codex lead dispatched upstream research. The lead then opened a reference implementation whose comment included a `#` in generated column names while the code omitted it. The lead included the character in both the implementation and its test.

A nested worker [ran an example](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/trimming/codex/parallel/agent/codex/sessions/2026/08/09/rollout-2026-08-09T00-15-11-019fe3df-a221-7410-9743-dc1cac6d9854.jsonl#L125-L128) in an upstream checkout. Its output contained `column 0`. A wait timed out. The [lead retrieved the completed answer](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/trimming/codex/parallel/agent/codex/sessions/2026/08/09/rollout-2026-08-09T00-14-50-019fe3df-4f11-7ef2-9630-2c5c00a34cf7.jsonl#L200-L217) by listing agents and changed both the implementation and test. See also lead lines 24, 47–49, 71, 129, 140 and 229.

The [serial run](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/trimming/codex/serial/cell/trajectory.jsonl#L15-L48) passed 15 local tests. Official evaluation gave it 8/10 against the team's 10/10. The team took 493 seconds against 353 and used 6.03 times as many recorded tokens. The handoff changed a decision. The totals leave open which tests the serial agent missed and whether one writer asked to execute the example could have matched the team.

For each NL2Repo pair in this study, read `parallel/cell.json` and `serial/cell.json` for `cell_seconds`, `usage.token_total` and `solution_passed`. We also checked [the evaluation summaries](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/tree/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/trimming/codex) at `cell/evaluation/summary.json:6–14` under each mode for trimming, justext, docopt-ng and tqdm.

**Could the task name guide staffing?** In Lyu, Yin and Zhang's separate release, all nine `trimming` final rewards equal 0.8 across solo and two team setups. In `tier1-reproduce.tar.zst` join `scores/cells_index.tsv` and `scores/snapshot_scores.tsv` on `cell_id` for `S0`, `D20L`, `N20S`, three repeats each, `harbor_final`. The setups and scoring records differ across studies. The shared task name alone cannot establish whether the advantage repeats or whether these agents tried the probe.

https://huggingface.co/datasets/cogito233/subagent-study-data/tree/ec9bc182dbd5b2b6e0974082a76b33934dd1756d

On hard ProgramBench tasks in the same study, asking the solo agent to probe the reference first recovered much of one model's gain and little on two later models. [Compare by model and spend](2026-12-16-swarm-economics.md#what-the-cost-comparisons-measure).

## Could the lead still use the return?

**Work ready to divide.** Li et al. describe eight workers contributing while the Kimi lead implemented the jusText algorithm. The [lead's log](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/justext/kimi/parallel/agent/kimi/sessions/wd_workspace_c52ddf65534b/session_a27f3451-c3e6-4b3d-a1f2-abbc3b854cb8/agents/main/wire.jsonl#L50-L90) narrows that account. The lead copied the existing package code before dispatch. Two workers overlapped on packaging and integration tests. The lead received the batch after 147 seconds, ran the tests, then changed core behavior and checked again. See lines 16–17, 33 and 98–122 and sibling logs `agent-0/wire.jsonl:11–34`, `agent-7/wire.jsonl:11–73`.

Both passed 61/61. The team took 468 seconds and 1.58 million recorded tokens against 734 seconds and 2.16 million for the serial run. The logs support splitting work around an available core. They cannot establish how much time the split saved.

**A finding without a decision.** The [Claude lead on IceCream](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/icecream/claude/parallel/agent/claude/.claude/projects/-workspace/5f56321b-d3b5-4563-ba24-b8e01cade46a.jsonl#L169-L170) launched a six-worker audit. A [worker saw an exception](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/icecream/claude/parallel/agent/claude/.claude/projects/-workspace/5f56321b-d3b5-4563-ba24-b8e01cade46a/subagents/workflows/wf_2eb3057a-d94/agent-ac9426e343fa0b196.jsonl#L39) on both the candidate and the reference. The lead requested the aggregate result 190 seconds later. The [workflow was killed](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/icecream/claude/parallel/agent/claude/.claude/projects/-workspace/5f56321b-d3b5-4563-ba24-b8e01cade46a/workflows/wf_2eb3057a-d94.json) 41 seconds after that request. The team scored 38/40 against 40/40 serially. See lead line 253 and both cell files. The trace leaves the cause of the misses open.

**Our intervention.** Ask for the failure and input early enough to confirm what the caller requires and allow a repair. Route the case directly to the responsible owner where permitted, as [Goempo did during replay](2026-12-16-agent-communication.md#when-can-a-worker-go-directly-to-a-peer). Repeat the full check on the integrated revision. Goempo's history supports the handoff without measuring an advantage over solo work.

## Which part of a rival design survived?

In the [Halite reconstruction](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/programbench/halitechallenge__halite.822cfb6/codex/advantage-review.json#L9-L50), the authors report that the Codex lead combined a worker's map behavior with its own protocol handling. The team passed 292/391. The serial build failed before the tests ran and scored zero. Both solutions failed. Before funding another full rewrite, ask which remaining failure requires an independent design. Have the integration owner [justify each path kept](../methods/parallel-implementation.md#did-two-writers-take-on-the-same-behavior) and check the combination as a new candidate.

## Which budget matters?

Cao et al. gave a team and a solo agent the same optimized inference engine to improve. The team spent $200 in about eight hours, the solo agent in twenty. At that spend, solo led on the development workload. The team led on both held-out workloads. Average speedups over the same starting engine were 1.047× solo and 1.056× with the team. At twenty hours the team led on all three, spending $509. For a different kernel on an MI350X at $300, the authors report 1.65× solo and 2.13× for the team. These single comparisons cannot isolate the effect of changing roles. Before authorizing more workers, specify which workloads must improve and whether spending faster to meet a deadline is acceptable.

https://arxiv.org/html/2610.36848v1 (Appendix D, Figure 8 and Table 4)

## Which comparisons count?

Li et al. compared three coding harnesses in concurrent and sequential modes on 354 tasks. We paired all 2,124 [released cells](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/tree/d7e7b399958616c8e8940505c0d09934c4b97cb7) by directory. Task IDs, agents and prompt hashes match within each pair. Each pair represents one run per mode. Recorded tokens include cached inputs where reported and cannot establish price.

https://arxiv.org/html/2610.10263v1 (§§3–4, 7 and 8.2)

**Enabling delegation.** We removed the 19 pairs with `exclusion.json` for invalid serial controls and set aside four more with incomplete evaluations (`evaluation_completed`). Of 1,039 pairs, 45 passed only with concurrency enabled and 99 only serially (`solution_passed`). Both passed in 365. Exclusive solves favor concurrency 21 to 13 for Codex and favor serial execution 54 to 12 for Claude and 32 to 12 for Kimi.

**Recorded use.** Filter the enabled side to `actual_parallel_used=true`. The 871 remaining pairs have 38 exclusive concurrent solves and 69 exclusive serial solves. Requiring `process_ok` on both sides would reverse the comparison to 18 and 16 while dropping 463 pairs. A [timeout can leave a passing artifact](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/repozero_py2js/idna-test1.py/kimi/serial/cell.json#L19-L37). These filters select on behavior during the run. They cannot isolate the effect of delegation.

**Selection.** We reproduced the exact set of 131 `advantage-review.json` paths by applying these tests in order to the 871 pairs.

1. Only the concurrent solution passes (38).
2. Higher concurrent `quality.rate` (51).
3. At equal rates, `cell_seconds` falls by at least 60 seconds and 20% (42). Where both rates are absent, require two passes for this time comparison.

Applying the same criteria in the other direction gives **369 serial candidates** (69, 83, 217). These lack equivalent advantage reviews. Of the time candidates, 28 concurrent and 146 serial had passing solutions in both modes.

**Sensitivity.** Requiring both `protocol_ok` flags and excluding unequal test totals or passes above total leaves 790 pairs and 118 versus 339 candidates. For example, the [tqdm summary](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/tqdm/codex/parallel/cell/evaluation/summary.json#L6-L14) gives 144 passes, five failures, 139 total and a passing verdict.

**Review.** The annotators excluded 39 as ordinary implementation variation, 14 for external failures, ten without realized benefit and six without realized concurrency. A [positive use flag](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/programbench/pier-cli__pier.5e1bde9/claude/parallel/cell.json#L2-L54) can coexist with zero subagents. On [docopt-ng](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/docopt-ng/claude/advantage-review.json#L27-L43) the team passed 614/614 while the serial workspace was [empty](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/docopt-ng/claude/serial/cell/status.json#L236-L242). Reviewers excluded the pair because they could not trace the result to the auditors' contributions.

The 62 retained cases cover complementary work (41), independent checks (11) and competing attempts (10), grouped by `advantage.proposed_dimension_zh`. These labels describe selected cases. They cannot predict win rates.

- Both modes failed in 36 pairs, including nine of ten with competing attempts.
- All 15 exclusive concurrent solves used more recorded tokens. Five had `process_ok=false` on the concurrent side, including three with `protocol_ok=false`.
- Both modes passed in eleven pairs. All eleven were faster with concurrency and labeled complementary work. Kimi accounted for nine pairs. Eight teams used fewer recorded tokens. One serial run timed out.

**How much does selection matter?** Take all 289 pairs among the 871 where both artifacts passed. The concurrent run took fewer `cell_seconds` in 66 pairs and also used fewer `usage.token_total` in 24 of those. The median of the concurrent to serial time ratios was 1.28, versus 0.64 for the eleven retained double passes. These are recorded run times, including timeouts. We cannot tell when each artifact first became acceptable. Track that event separately when deciding whether to keep a parallel workflow for speed.
