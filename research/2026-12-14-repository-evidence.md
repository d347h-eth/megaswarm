# How a swarm chooses the next task and decides when to stop

December 14, 2026

Goempo's progress log and Nanocode's task runner answer two different questions. A reference result tells the developer what to investigate next. A task claim tells workers who is investigating it. A third decision belongs to the evaluator, which determines whether a result qualifies.

This follow-up uses public source files, commit diffs, pull requests and recorded measurements. The repository histories were sampled through GitHub pages. The measurements below are recalculations from published data. No client was rebuilt or benchmarked in this review.

## Goempo turned a disagreement into a handoff

The first useful measurement was the length of the chain prefix that the new client could reproduce exactly. At `033b5e0` the reported prefix ended at 3,662. The next transaction failed during fee handling. The progress note in the subsequent diff records a handoff to the precompile worker.

The change at `2529d0d` added fee-token and payer checks before fee collection. Those reads affected gas accounting. The updated progress note records agreement through 3,857 and identifies token creation at 3,858 as the next obstacle.

https://github.com/gakonst/goempo/commit/2529d0d

At `6ebe692`, the executor change distinguished a newly authorized key from a different key already in use. The measurement advanced through 3,864. At 3,865 gas agreed, but a log and a state change were missing. The separate measurement log credits a worker with token creation. Attributing the entire gain to the executor diff would therefore be misleading.

https://github.com/gakonst/goempo/commit/6ebe692

https://raw.githubusercontent.com/gakonst/goempo/main/FRONTIER.jsonl

The next published entry, `752eb25`, reports agreement through 836,358. That is a recorded result. The two earlier diffs are directly visible. This review did not recover the entire intervening commit graph.

A later change at `1d59deb` is a useful example of preserving the discovery. It includes replay fixtures for two historical transactions and strengthens gas checks in the test driver. The check permits specific handler deltas. Anyone relying on it should understand the exceptions before claiming exact gas equality across all cases.

https://github.com/gakonst/goempo/commit/1d59deb

The local verification script checks formatting, runs Go vet, forces fresh Go test execution and invokes the Tiger checker. The engineering instructions separately describe where verification fixtures come from.

https://raw.githubusercontent.com/gakonst/goempo/main/scripts/verify.sh

https://raw.githubusercontent.com/gakonst/goempo/main/AGENTS.md

### Applying the handoff to ArtGod

For a disputed price, report the first external event, the last correct observation, the first incorrect one, the expected value and the responsible boundary. A worker investigating intake can then hand off a specific accepted observation to the settlement owner. A separate worker can check the HTTP response against the expected price. Preserve the original execution even if a diagnostic reconstruction is needed to reach a later boundary.

## Nanocode has a task runner

The November 22 commit listing records the development of `nc-board`. The entries cover task plans, waiting for ready work, access grants, a shared PostgreSQL option, retry handling and shared-checkout guidance. Useful history anchors include `526e2897`, `d489c209`, `a31a8986` and `78dc87c2`. The entry titles establish the development sequence. The behavior below comes from the Rust source.

https://github.com/nanocodexyz/nanocode/commits

The command implementation supports either a directory or PostgreSQL. A plan can express dependencies, labels and failure policy. The runner assigns a time-limited claim, passes its identity to the child process and periodically renews it. It stops the child if renewal fails. On exit, it checks which claim the board holds before recording a result. The caller can also release work without completing it.

The important distinction appears in the `running` function. In its normal completion mode, a process that exits successfully can mark the task done. If the child was only a coding agent, that exit status says nothing about whether the proposed change passed an independent evaluation.

https://raw.githubusercontent.com/nanocodexyz/nanocode/master/bin/nc-board/src/cli.rs

### A minimal operating pattern

1. One owner freezes the workload and writes the acceptance conditions.
2. Each worker claims a separate question and returns a candidate or a reproducible finding. Give each writer an isolated checkout when authorized.
3. A verifier checks the candidate revision against the frozen workload, including the mandatory observations and all failed attempts.
4. The lead accepts, rejects or requests more evidence. Only accepted results change the baseline.

Try this division of responsibilities manually before adopting a board. The source demonstrates a mechanism available in Nanocode. Whether Goempo or TempoLang used that particular mechanism remains open.

## Why an apparent 8.83% improvement lost

Goempo published five paired wall-clock measurements for each of four trials on its Busy block replay. I recalculated each percentage from the unrounded `raw_seconds` values, pairing measurements by array position. For each pair I subtracted candidate seconds from baseline seconds and divided the difference by baseline seconds. The reported percentage is the mean of those five percentages.

For the uncertainty interval, take the mean of the five differences in seconds and add and subtract 2.776445 times their sample standard deviation divided by the square root of five. This reproduces the two-sided 95% paired Student interval with four degrees of freedom.

**Parallel hashing passed.** The measured candidate `a3bb5b80` saved 5.97% on average. Every pair improved. The interval for seconds saved was 1.34 to 3.44. It cleared the experiment's 5% threshold and positive lower bound. The log distinguishes the timed build from the landing revision `e1540477`.

**Two allocation experiments were rejected.** Dense state-slot metadata at `6dcab2ea` saved 0.68% on average, with an interval of −1.10 to 1.55 seconds. The branch-reference arena at `f1409f10` took 6.69% longer on average, with a savings interval of −5.78 to 1.35 seconds.

**Fused state access was rejected.** Candidate `3bdb470d` appeared to save 8.83%. The fourth pair alone saved 22.18 seconds, more than the sum of the five savings. The interval was −8.07 to 16.76 seconds. The trial cleared its 2% point threshold but failed the uncertainty requirement. Keeping every sample mattered.

The four recalculations agree with the published decisions. They check the arithmetic and decision rule. They do not establish the correctness of the underlying instrumentation or a speedup against another client.

https://raw.githubusercontent.com/gakonst/goempo/main/FRONTIER.jsonl

https://github.com/gakonst/goempo/blob/main/FRONTIER.md

For ArtGod, keep the input manifest, both revisions, the order of execution, unrounded observations, failure classifications and the rule chosen before measuring. Keep the measurement revision distinct from the landing revision. The threshold should reflect the workload and the benefit to the user.

## Two ways a comparison can drift

**Tempo changed the workload.** Commit `b96e975` introduced a mixed transaction preset and disclosed that an earlier benchmark included settlement while the revised preset only opened the payment flow. The earlier run could establish that the earlier workflow executed. It could not qualify the changed mix.

https://github.com/tempoxyz/tempo/commit/b96e975c868061f5ffdf5cbd6ad37386596897c8

**Centaur changed the agent selection policy.** Merged pull request 1437 moved the rollout decision into one client. It describes deterministic assignment and recording the choice in metadata. When comparing agent workflows, retain the harness and model actually selected for each run alongside the requested settings.

https://github.com/paradigmxyz/centaur/pull/1437

Both examples apply to ArtGod's 18 named scenarios. A stable scenario name can conceal a changed evaluator. A stable task description can conceal a different agent configuration.

## Questions for a full Git history review

The subsequent SSH and GitHub API review in `research/2026-12-14-git-history.md` follows these leads. The earlier observations above reflect the first source sample.

- Which TempoLang changes introduced each historical bug, its protection and the test that reinstates it? Start with the missing-verdict case recorded as `056e1c9c`. Trace the runner and a failing case together.
- What exact task, allowed edits and independent verifier live in the TempoLang optimization target under `evolve/xe-1m`? Establish whether its history shows use of Nanoevolve.
- Which Tempoflare branches first exercised the complete host and production core together? Compare their test commands with the earlier toy-core checks.
- How did the Nanocode board instructions change as retry and checkout behavior evolved? Compare the introducing commits with current source before using any historical command.

Public Git history can help answer these questions. Commit authorship alone cannot establish how much implementation was produced by agents, and private orchestration or transcripts would require separate evidence.
