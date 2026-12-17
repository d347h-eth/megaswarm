# Where did progress stop in a running swarm?

December 16, 2026 · Evidence for [when to intervene](../operation.md#when-to-intervene) and [collecting results](../operation.md#assignments-and-handoffs).

**Our synthesis.** Pick one decision the swarm is waiting to make. Trace a required contribution from assignment to execution, return, independent check and acceptance on the combined revision. Compare it with one that got through. Find the first difference before adding workers. When possible, change one constraint and check whether the blocked contribution now reaches the decision owner.

We inspected engineering reports, source and fixtures. We ran no upstream workloads. The interventions below are our proposals unless attributed.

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

## Do both readings depend on the same check?

**December 17 follow-up.** In TempoLang a [decode change](https://github.com/tempoxyz/tempolang/commit/45b7866f9557d17a55ebdc439f60c95f0cc4f9fb) appeared to break three of nine comparisons. The [partial revert](https://github.com/tempoxyz/tempolang/commit/5a1664df50aa87e7457b0a62c4a98565979ab4b7) reports matching roots and a gas discrepancy. At that point a lead could ask an investigator to trace the two observations before ruling out the design.

The team [instrumented the builder](https://github.com/tempoxyz/tempolang/commit/59b27e36c200ab8c15b54a858e855b5e67fb8bd3) and reported agreement with Rust on all nine under either design. Both sides of the driver's comparison applied the same conversion twice and read stale values. The repair distinguishes the input types. A [regression test](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/hdr_inner_twice.rev#L1-L15) restores the duplicate conversion. See `src-tl/node/import.tl:533–540` and `src-tl/drivers/node_valrpc.tl:209–222,254–257`.

Even after that repair, the [isolated speed comparison](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/PERF.md#L406-L407) remained inconclusive. The [later source comment](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/node/propose.tl#L1070-L1075) still attributes the discrepancy to decoding. Give the next lead the corrected comparison and separate performance verdict. The history establishes a shared observation error. Assigning a separate challenger is our proposal.
