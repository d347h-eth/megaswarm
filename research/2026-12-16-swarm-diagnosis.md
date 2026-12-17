# Where did progress stop in a running swarm?

December 16, 2026 · Evidence for [when to intervene](../operation.md#when-to-intervene) and [collecting results](../operation.md#assignments-and-handoffs).

**Our synthesis.** Pick one decision the swarm is waiting to make. Trace a required contribution from assignment to execution, return, independent check and acceptance on the combined revision. Compare it with one that got through. Find the first difference before adding workers. When possible, change one constraint and check whether the blocked contribution now reaches the decision owner.

We inspected published data, source and fixtures. We ran no upstream workloads. The interventions below are our proposals unless attributed.

## Is the lead actually checking the work?

**Our recount of Lyu, Yin and Zhang.** In 12 Multi-Extended runs on ProgramBench we counted 562 messages returned to the lead following product edits by a child or its descendants. Interim messages count too. The authors’ detector identifies a lead check against the reference program within ten minutes after 546 returns (97%) and within ten minutes before 507 (90%). **502 returns had checks on both sides.** The authors report routine checks every one to five minutes.

We also counted checks up to the earliest of the next lead dispatch, a lead edit touching a file outside the returned set and a two-hour cap. Only 138 returns (25%) had a check by then. Dispatch includes sending a message. One run, `delta`, supplied 425 returns. Of the other 137 returns, 135 had a check within ten minutes after, 121 before and 27 by the alternate cutoff. Windows can overlap. Neither timing rule identifies the revision checked or establishes that the lead acted on the message.

https://arxiv.org/html/2611.33893v1#A5.T17

https://huggingface.co/datasets/cogito233/subagent-study-data/tree/ec9bc182dbd5b2b6e0974082a76b33934dd1756d

In `tier2-derived-trajectories.tar.zst`, under `trajectories_derived/out/acceptance_1001/`, take `acceptance.json` and filter each run's `handbacks` to `kind == "code"`. Count nonempty `main_w10`, `main_pre10`, their intersection and `main_next`. See `tier1-reproduce.tar.zst`, `figures/scripts/traj/pb/acceptance_1001/acceptance.py:38–40,111–167,185–241`. Final messages alone use a different population.

**Before adding reviewers**, pick one returned change. Match its revision to a check whose input distinguishes the old behavior. If completed changes await that check, move capacity from writing to verification. If reviews already finish but miss the interaction, change the check. Count how many handoffs pass on the combined revision and still pass after the next integration.

## Did the worker finish without reaching the lead?

**Centaur's Codex bridge.** The test fixture includes seven notifications. Two announce completion, one for a child and one for an earlier parent turn. Another reports a different child's error. For the active pair `thread-1` and `turn-1` all seven fail the scope match. The test injects this sequence repeatedly around two queued turns. It requires two parent completions and two forwarded spawn notices. The spawn notices name the first child. They leave the other child's fate unresolved for a reader of the parent view. Look up each expected child by ID.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/harness-server/tests/fixtures/codex/child_notifications.jsonl#L1-L7

Under `crates/harness-server/` see `src/codex.rs:787–801,862–876,1217–1235` and `tests/app_server_stdio.rs:3558–3645`. Separately, Centaur's `ctx.run_agents` waits for the last result and returns the batch in input order. One silent batch can have several finished reviews. Match the batch request and reviewer index to the individual execution before [reissuing any work](../operation.md#claims-interruptions-and-recovery).

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-workflows/src/lib.rs#L3510-L3625

## What is delaying the next launch?

**Nanoevolve source prediction.** The native runner holds a slot through evaluation and any requested review. Both writer and evaluator durations on the completion line exclude the review. If candidate reports are late, compare reviewer start and verdict times before adding writers.

A different delay can follow review. Suppose candidate A takes the lead and its `on_best` command for promoting a new winner runs for a minute. Ten seconds in, B finishes and successfully writes `program.json`. The collector has freed A's slot but waits for the command before it can refill the slot or receive B. For the next 50 seconds B can have a finished record on disk and no row in `programs.jsonl`. Check both records and the active command. If promotion is blocking collection, shorten that step and verify that reviewed candidates reach selection sooner under the same checks.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L47-L180

See `src/engine.rs:323–351,794–811,999–1021`, `src/db.rs:213–218`, `src/config.rs:342–344` and `examples/mev/target/nanoevolve.json:103–118`. We found no measured instance of that delay.

**Could two slots count as one idea?** In the one-slot audit fixture a scripted agent increments 1 to 2. Its reviewer rejects the change. The second attempt repeats it and stops at duplicate detection. Give the same fixture two slots. We predict both can start from 1, produce identical Git trees and pass duplicate detection if both inspect the recorded trees before either result is appended. Compare trees, parents and workloads across concurrent attempts before funding more of the same. Preserve deliberate replications separately.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L290-L331

See `tests/e2e.rs:26–46,58–89,169–179`, `src/config.rs:244`, `src/engine.rs:171–207`, `src/worktree.rs:86–129` and [what the next worker inherits](2026-12-15-inherited-knowledge.md#does-a-reviewers-reason-survive).

## Is the observer falling behind?

**Nanocode's local Cloudflare experiment.** On a saved 10,000-child snapshot with about 5,000 children resuming, the team reports 5,478 ms to the first page, 5,507 ms for one unpaged request and 551,574 ms for 100 pages. The full scan took about 100 times as long as the unpaged request. We lack the original per-page traces and timings on a deployed swarm.

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/DECISIONS.md#L767

**Our prediction.** The poller fetches pages sequentially, then checks success before elapsed time. Suppose a child on page one finishes just after that page returns and all others finish before being listed. At the reported scan duration, an illustrative 240-second polling limit could expire with every child done and one recorded as unfinished. Conversely a complete listing could pass after the limit. Match the child's own completion time to its observation window. Compare full collection time with identical expected IDs before changing worker deadlines. Keep the final check of every required child.

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/scripts/hillclimb.mjs#L250-L271

See also lines 17–24, 309–315 and 332–334 at this pin. The [recovery study](2026-12-16-swarm-qualification.md#which-workers-finished) covers actual missing calls.

## Are the writers converging or undoing work?

**Cursor reports** planners reversing each other's edits. The team separately allowed focused changes that temporarily broke dependents. Locate the disputed decision. If owners alternate between incompatible assumptions, [give one planner the ruling](../operation.md#planners-reverse-one-another-or-the-lead-falls-behind). If they agree, check whether consumers converge on the new behavior across integrations. Several coordination mechanisms changed together in Cursor's experiment.

https://cursor.com/blog/agent-swarm-model-economics (Contention between planners and Ossification)

**AsynCodeBench.** Among 190 model–task outcomes with a manager allowed bounded repairs, 14.2% passed at least 80% of test points while satisfying none of the declared dependencies. That also happened in 10.0% of solo outcomes. The mismatch alone cannot identify a coordination failure. Producer and consumer checks help locate the gap. Only the integrated check determines whether the dependency holds. Time to first success uses logical checkpoints and can miss later regressions.

https://arxiv.org/html/2609.32662v1#A5.T6 (also §§3.2–3.4 and Appendix B)

**Our check.** Compare the last accepted build, the first passing handoff and the current build on the same case. If both owners' isolated checks pass but the pair fails, assign one investigator the interaction. If the pair keeps passing while unrelated work remains, leave its owners free to move on.

## What actually timed out?

**December 17 follow-up.** We counted 1,043 `review.json` and 19 `exclusion.json` files at `d7e7b399` in Li et al.'s trajectory release. Across the review files, 650 have nonempty `retained_patterns`, with 804 entries, matching the paper's Table 4. Of those 650, `outcome_relation` is `both_pass` in 161 and `parallel_only_pass` in 15. An annotated coordination problem can cost time without preventing the evaluated result.

https://arxiv.org/html/2610.10263v1 (§§3, 6)

**Three contrasting records.** In each of these NL2Repo cases the parallel run's `parallel/cell.json` lines 9–37 show a timeout and completed evaluation. We followed the cited events in `parallel_evidence`. The consequences are the annotators' interpretations. We did not rerun the jobs.

- **Result available.** On `docopt-ng` the parent issued a blocking wait, received a timeout and waited on the same task again (parent log lines 263–265). The evaluated solution passed. Recover the artifact and check which required reviews are still missing before restarting.
- **Result unused.** On `unidecode` two verifier results identified the same defect (journal lines 11 and 23). The review records no resolution of that finding before closure. The solution failed. Ask who accepted or rejected the finding and why. Its presence alone cannot explain the final failure.
- **Check superseded.** On `pylama` the parent edited code after the recorded test result. The trace ends with cancellation (main log lines 145, 225–230). The solution failed. Ask for verification of the actual final revision before attributing the failure to the edit.

https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/docopt-ng/claude/review.json#L1047-L1095

https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/unidecode/claude/review.json#L1134-L1174

https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/nl2repo/pylama/kimi/review.json#L814-L850
