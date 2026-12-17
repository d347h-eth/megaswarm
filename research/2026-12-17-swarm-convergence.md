# What does a search controller stop establish?

December 17, 2026 · Evidence for [funding another wave](../methods/competitive-implementation.md#is-another-wave-justified) and [intervening when candidates plateau](../operation.md#competing-candidates-plateau).

**Our synthesis.** Check whether the work still matters and whether the controller counted distinct, eligible comparisons. Report the remaining question separately from the stop reason.

We inspected project records, source and Git history. We ran no upstream workloads. The scheduling examples are predictions from code.

## Which assignment has run out of value?

**A local job can finish while the campaign stays open.** [TempoLang's architecture group](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L75-L88) collected independent review findings and asked each owner to verify or dispute them. The board credits the admission group with eliminating repeated work during finalization and records the consensus group's alternative as dropped.

The [underlying comparison](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1661-L1691) reports zero refills in all three changed runs. Median finalization cost fell from 1.004 to 0.841 microseconds per transaction, yet median throughput went from 136,737 to 136,276 transactions per second. The board says verified. All six chains passed the project’s own validator. Only one had Rust replay. The report describes a change rebased as [`271e0fac`](https://github.com/tempoxyz/tempolang/commit/271e0fac94c3419bab5d6ca282e5dcd1cf733011). Before commissioning further variants, have an independent reader check how much of the original delay remains and what still limits the combined result.

## Which attempts did the controller count?

**Source predictions.** We traced [Nanoevolve's external planner](https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L674) with [TempoLang's settings](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json#L63-L103). The [native runner](2026-12-16-campaign-invalidation.md#before-borrowing-tempolangs-target) would start no writers. These are synthetic inputs to the scheduling arithmetic. We found no record of these runs.

Assume a fresh search with baseline 100. Request `wave` and record every plan's result once in ID order before requesting the next wave. Between waves, rotation checks for a plateau or at least 12 records in the optimizer's turn. Here a plateau requires an eligible score in the last wave and less than 1% improvement over the best at the start of that turn.

- **Nine eligible ties.** Each wave of three ties the baseline. Rotation switches after each of the first two waves and holds the size at three. All three optimizers are then marked stuck.
- **No edited candidates.** Each submission with no editable change creates a failed record. The first wave of three shrinks to two. The first optimizer uses 13 records before switching. The next two use 12 each. The same stop follows 37 attempts without evaluating a candidate.
- **One new record per wave.** Suppose one eligible candidate beats the current best by 2% each wave and the others lose. The first turn uses 3 + 6 + 6 attempts, the second 6 + 6. Past wins favor returning to the first optimizer for 6 + 6, then the second for 6. The [rotation counter](https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L348) uses the optimizer name and a lower ID bound for each turn, with no upper bound. It counts later attempts again under earlier turns. At 45 unique attempts the sum is 27 + 18 + 12 + 6 = 63. The 60-evaluation limit stops the next dispatch before the third optimizer gets a turn.

At the Nanoevolve pin see `src/main.rs:124–136`, `src/engine.rs:387–409,540–552,677–692,721–787`, `src/db.rs:17–23,70–73,150–153`, `src/swarm.rs:36–49,110–115,124–190` and `src/rotation.rs:241–262`. Honor the stop in every case. Reconcile distinct attempts, eligible comparisons, strategy coverage and spend before deciding whether to seek a new budget.
