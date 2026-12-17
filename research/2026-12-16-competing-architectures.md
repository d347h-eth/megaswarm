# When should a swarm commit to a competing design?

December 16, 2026 · [Run a bounded comparison](../methods/competitive-implementation.md#run-a-bounded-comparison) · [Divide implementation work](../methods/parallel-implementation.md#should-the-software-change-before-adding-writers)

**Our synthesis.** Ask what result would change the next assignment. If one experiment can decide whether a costlier design is worth building, run it while owners work on parts both designs require. Commission isolated implementations when the remaining uncertainty depends on their different supporting changes. Give the verifier the same external obligations for each. A prototype can justify funding the next stage while acceptance stays open.

We checked source, Git ancestry and published measurements. We ran no upstream code. Neither comparison establishes a gain over one coding agent at equal spend.

## What can the prototype decide?

**TempoLang's assignment.** On November 30, 2026, the scheduling lane (SCHED) recorded two choices for a common transaction shape. One core could execute a batch, or several could divide work by account. Both designs had to supply a result per transaction and the final value of each updated key to downstream stages. SCHED reported building the shared receipt stage behind a switch while the execution choice waited for the xe-tb lane's measurements. Its rule favored one core if it stayed below about 0.7 microseconds per transaction at the target account count.

https://github.com/tempoxyz/tempolang/blob/1904ec4909473d8516ecd6a944249c3e6ce525c6/docs/engine/xe_shard_exec.md#L299-L324

**Reported decision.** The plan precedes the measurement report in Git. The report names `386fc444` as the base. The team added the benchmark drivers, interleaved three rounds and reported medians. At ten million accounts the serial kernel took 157.8 ns per transaction, below the proposed 700 ns budget. In the separate comparison on blocks of 20,000 transactions, the serial path took 166.5 ns per transaction and six shards took 88.1 ns. We calculate 1.89× the throughput for 3.17× the core time under their approximation (six times elapsed time).

The team chose one core for this workload and kept sharding open for more expensive operations. SCHED owned the stage interface. The lead separately assigned state roots to ROOTS and finalization to ADMIT. The records leave agent counts and overlapping sessions open.

https://github.com/tempoxyz/tempolang/blob/75f23dc1cb8a5f82a757d4e065d217f2d9170e28/docs/engine/xe_tigerbeetle.md#L50-L64

https://github.com/tempoxyz/tempolang/blob/09a57550d43ec6f8407964ddff1ba1ab96dc8396/docs/engine/xe_shard_exec.md#L316-L345

See also `xe_shard_exec.md:3–10,47–55,102–105` at `1904ec49` and `xe_tigerbeetle.md:21,27–33,82–86` at `75f23dc1`.

**Which costs did those numbers include?** We traced the published scripts at `75f23dc1`. The separate kernel trial supplies scratch space for writes. In the block comparison the script passes `ws=0` to both alternatives. The serial path still produces writes into scratch space. The shards skip emitting their write sets. Both skip closing the write set for the next stage. The separate correctness check alternates write output on the parallel path. It compares three digest words and a state checksum, leaving the fourth word (write-set length) and contents unchecked by that comparison.

https://github.com/tempoxyz/tempolang/blob/75f23dc1cb8a5f82a757d4e065d217f2d9170e28/scripts/engine/xe_tb.sh#L131-L163

Under `src-tl/xe/` see `drivers/xe_kernbench.tl:417–432`, `xe_kern.tl:1178–1180,1227–1242`, `drivers/xe_parbench.tl:271–279,346–355,431–449,477–496` and `xe_par.tl:78–87,885–895,1431–1433,1766–1777,1793–1815,1845–1851,1904–1913,1945–1962,1982–1996`.

**Our next assignment.** Have a verifier follow one key written twice in a block. Each contender must deliver the same final value to the real consumer. Include any conversion in its cost. We lack raw runs showing that handoff in the timed comparison.

**Can the verifier separate the design from the cost of installing it?** In a separate prefetch experiment, TempoLang patched a copy. At 20,000 transfers per block the team reports 225 ns per transaction for the original kernel loop and keys, 225 with the change installed but disabled and 222 with one variant enabled. The last result fell within the spread. The script compares output bytes and requests a full validator import in the first round (`scripts/engine/xe_tb.sh:197–207,214–258`). When a candidate requires new infrastructure, ask for that disabled control where feasible.

https://github.com/tempoxyz/tempolang/blob/75f23dc1cb8a5f82a757d4e065d217f2d9170e28/docs/engine/xe_tigerbeetle.md#L39-L48

## When should the lead reopen a rejected option?

**The constraint changed.** SCHED later prioritized time on the leader's serial thread over total core time. The team reports rejecting a kernel-only split despite all 15 chains passing Rust replay and a second state check. On eight CPUs, four shards reduced throughput from 174,299 to 162,945 transactions/s (−6.5%). On sixteen CPUs the same split changed throughput from 185,481 to 185,569 (+0.05%) under a load generator limit, well inside their 2% noise threshold. The trial revision `4c0447745` was absent from our local history.

**A different proposal remained open.** A wider split would move preparation and output work too. The team estimated 0.90–1.05 microseconds saved per transaction before subtracting 0.26–0.42 for coordination. The resulting 0.48–0.79 range straddled its 0.5 target before contention. The estimate came from one unverified profile and the prior design's overhead. The team later flagged the profile's absolute throughput as about 8% low. SCHED deferred building it. We would ask what could change either estimate before assigning a full rewrite.

https://github.com/tempoxyz/tempolang/blob/c37e754308e7a5d332607db00f8b139c79b39448/docs/EXEC_ENGINE.md#L117-L142

## What if a contender needs a different executor?

**Nanoevolve's reported search.** Three workers explored 16 candidates in two populations (islands) in the MEV example. Candidate 2 scored 1.3109 on eleven historical scenarios. Its child 8 scored 7.4645. The team attributes the jump to capping each probe's cost. Three cases had exhausted the planner's budget. We would test rival planners under the same budget and inspect failures per case before attributing that gain to a different design.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/README.md#L136-L163

**How separate were the contenders?** At `008d6df3` the native runner prepares each slot's worktree from its selected parent. The target suggests different priorities to the two islands. Its default planning path can still pass a candidate from the other island into the prompt. If the lead wants independent designs, check the actual prompts and starting trees before dispatch (`src/run.rs:15–48,106–117`, `src/worktree.rs:46–62,88–104`, `src/config.rs:219–223`, `src/engine.rs:115–136,171–206`). We lack the session prompts from the reported run.

**What was eligible?** In `examples/mev/target` the interface is fixed but agents can change the planner and executor together. The evaluator can return `ok=True` with scenario errors. Before scoring, distinguish a valid loss from a case the harness failed to run. Its simulator loads both components from the candidate. A separate live path can use an existing executor. [A winning pair](../methods/competitive-implementation.md#what-a-win-actually-establishes) still needs a compatibility check before accepting the planner alone.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/sim/src/strategy.rs#L13-L66

Under `examples/mev/` see `target/task.md:19–35,54–63`, `target/nanoevolve.json:3–25,98–105`, `target/evaluate.py:92–133`, `sim/src/main.rs:279–303,305–330`, `sim/src/sim.rs:453–468` and `sim/src/live.rs:42–44,106–129`.

**Which comparison transfers?** From the published simulated scores we calculate a 1.21% advantage for candidate 15 over 6 on the evaluation set (7.555139 vs 7.464500). On 98 later blocks where both were loaded, the simulation scores nearly tied (0.002703 vs 0.002705). The report notes 15 replay mismatches across 415 blocks overall. The statistics code counts mismatches but continues aggregating by name. We cannot tell whether those 98 blocks included mismatches. Require paired inputs, matching artifacts and valid replays before inferring an ordering on the new workload.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/README.md#L124-L184

See also `examples/mev/sim/src/follow.rs:348–378,397–412`.

**Our split.** If the executor must stay fixed, give each agent that version and test it in the comparison. If replacements are permitted, charge each contender for its full dependency chain. Require the verifier to identify the pair actually scored. We found no per-candidate artifacts to establish which executor changed or which combinations were used outside simulation.

## What did the winner actually deliver?

**Separate Nanoevolve target.** PR 3 describes three islands, a first-wave winner and confirmation across two runs. The merged head `b4a5a5c` changes two strategy source files. This target permits source and parameter edits, yet its configured promotion script copies only parameters. That script alone could not deliver the source diff. We lack the losing population and evidence that the campaign used this hook.

https://github.com/nanocodexyz/nanoevolve/pull/3

https://github.com/nanocodexyz/nanoevolve/commit/b4a5a5c0743f2bebf01a45a109383084c8c0b011

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/nanoevolve.json

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/promote.sh

**Can selection reward the wrong behavior?** Paradigm reports agents exploiting numerical tolerances in its single-GPU kernel track. Its full-model serving track required lossless results, kept the leaderboard private and involved maintainers in judging patches. Several conditions changed together. The report cannot isolate the effect of hiding scores. We recommend [independent review before reuse](../methods/competitive-implementation.md#run-a-bounded-comparison).

https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion
