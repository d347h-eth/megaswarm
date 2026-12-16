# When should a new swarm lead reopen a parked experiment?

December 16, 2026 · [Choose the next assignment](../operation.md#choose-the-next-assignment-from-measurements) · [What later agents should inherit](2026-12-15-inherited-knowledge.md)

**Our synthesis.** Ask which assumption made the last attempt lose. When another worker changes that condition, give one investigator the smallest comparison that could reverse the decision. Decide separately which implementation to maintain, which experiment to fund and which behavior to enable.

We traced TempoLang through `2bf936ba`. Paths start in `docs/` at that revision unless specified. We checked Git ancestry and the arithmetic behind the decision to stop. We ran no upstream code and had no private agent transcripts. **The project later withdrew results from builds before `1812e072`.** The early measurements below explain why the team changed course.

## What reached the next swarm?

**The disk2 lead's account.** The November 23–25 handoff distinguishes merged changes, work in progress, abandoned trials and ideas worth revisiting. It excludes development-machine runs from scoring and identifies one merged optimization that had yet to be connected. The version added on November 26 listed six builder threads and a pending decision on cloud spend. After `959a889f` the command and cost estimate remain but that decision is absent (`engine/handoff_disk2.md:1–22` at `9faf8d68` and the review pin). Have a replacement lead confirm which code runs and [who can authorize another trial](../operation.md#when-should-the-lead-interrupt-the-rider).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/handoff_disk2.md#L1-L22

**A documented transfer.** Three reports name separate agents working from `4f98d366`.

- The reference investigator corrected the brief. It distinguished Tempo's release number from the version of Reth that Tempo actually used (`engine/reth_pipeline.md:1–12`).
- A second agent compared storage designs and recommended keeping the disk2 layout on disk (`engine/store_structures.md:1–10,15–20,224–245`).
- The integration mapper reports spawning two helpers and spot-checking their findings. Its map explicitly cites the disk2 lead's handoff for a parked branch and the change needed to try again. It distinguishes reusable parts already on main from the parked process (`engine/integration_map.md:1–7,174,219`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/integration_map.md#L171-L175

The new engine design already proposes overlapping work on consecutive blocks in `d17ccacf`, the immediate parent of `9faf8d68`, which added the handoff and reports together. This establishes publication order and the mapper's use of the handoff. We cannot establish that the agents ran concurrently or that the map prompted the milestone decision.

https://github.com/tempoxyz/tempolang/blob/d17ccacfdef711ec2a91dff1484fcd8bebe6c8e7/docs/ENGINE.md#L80-L86

## Which condition would justify a new assignment?

**Why the lead parked it.** Two disk2 workstreams moved the computation of a block's state root into a separate process. The authors report that execution time excluding the root fell from 61 to 33 microseconds per transaction. In a short development run the node waited 99 milliseconds per block for the result, up from 32.

**Our check.** To beat the old wait, subtract 8–10 ms for restaging and about 9 for import from 32. That leaves roughly 13–15 ms for a root. The team estimates 12–15 ms. Even the original preparation and application steps together took 6.6 + 9.9 = 16.5 ms. This gave the lead a reason to question the wait itself. One cancellation variant went unmeasured. The proposed alternative was to execute the next block while computing the current root.

https://github.com/tempoxyz/tempolang/blob/c2abe93e6f0022abd32dc6bee521a06a586312e2/docs/REAL_STATE.md#L3709-L3773

**What changed.** Commits `e4bdaf91` and `8a7df644` added that overlap behind an option. The subsequent report attributes the pipeline to workstream W3. It records a builder gain but leaves the live feed untested (`REAL_STATE.md:4352–4369`). This is evidence of the same design idea. We could not establish code ancestry from the parked branches.

https://github.com/tempoxyz/tempolang/commit/8a7df64429314b4e6502fad59ce1a0f6b7c69625

**Who owns the next question?** On the successor disk3, workstream W5's profile assigns selection to W4 and finalization jointly to W3, W1 and W2. W5 advised against a proposed helper process for W3 while repeated decoding cost more. For a shared stage we would give one owner the first change and have a verifier remeasure the remaining opportunity for the others.

https://github.com/tempoxyz/tempolang/blob/93e0d984ec2b5cfba768d0f7877f49d187b4fe51/docs/engine/exec_iface.md#L75-L99

## Did the new conditions change the decision?

**Rerun the disqualifying workload.** The disk3 pipeline improved the builder benchmark but lost the first reported comparison under load. The team left the pipeline off and identified intake and block timing as prerequisites. The load report `e2562fa6` precedes both a change to admission (`5a44c733`) and a timing change (`db532afa`) on the first-parent path to the retested revision `3676ce55`. The team reports a tie at 50,000 transactions per second offered (three runs per arm) and a loss at 150,000 (two per arm, different generator settings). The admission and timing changes warranted another trial. The team kept the feature off.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L4352-L4424

**Check the tested binary.** A [shared error in root computation](2026-12-16-campaign-invalidation.md#what-tempolang-withdrew) triggered the withdrawal (`REAL_STATE.md:9–13`). The November 30 report `39d3cf1c` descends from the fix. We found no commit matching its recorded build `807f595c` in the review pin's ancestry. Its reported loss remains unverified. Require the artifact's revision before reusing a result.

**Choose what survives.** The report favors retaining the pipeline over a duplicate implementation because it runs on disk3 and has stronger checks. It also keeps the feature off by default. A lead can concentrate future work on one implementation without promoting it.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/disk3.md#L988-L1024

## What should the next lead authorize?

**A conditional retest.** On the xe engine, the TPC workstream shelved the overlap and proposed a test for processor contention. Move the competing processes away from the busy thread's core and shared cache in *both* arms. The team also identified a change to how blocks are committed that might benefit the incumbent even without overlap (`engine/xe_pipe_roots.md:1–9,20–36,148–158`). These are proposals. A second worker could test the transferable edit on the incumbent while the first prepares the placement comparison. [Serialize the runs](../coordination.md#when-the-evaluator-determines-the-split) if they would compete for the same cores.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/xe_pipe_roots.md#L148-L158

**Which strategies have actually run?** TempoLang's December 1 policy calls for [rotating optimizers](../methods/competitive-implementation.md#when-agents-should-build-on-each-other) after a plateau. It proposes keeping the best result and changing model, strategy or context within a bounded budget. The same note says all record-setting results so far came from targeted edits by each workstream's own agent on the default model. The board later records workstream SCHED stopping work on writes under that rule. We found no record of every optimizer being tried (`EXEC_ENGINE.md:120,142`). Before repeating or retiring a search, ask which alternatives actually ran against the same incumbent under unchanged acceptance rules.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L140-L142
