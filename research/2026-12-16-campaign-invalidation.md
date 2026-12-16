# Can the next wave still use the winner?

December 16, 2026 · Evidence for [“When the evidence changes”](../methods/competitive-implementation.md#when-the-evidence-changes).

**Our synthesis.** Recheck the candidate and the plans it inspired separately. Even a corrected ranking can leave a planner about to dispatch twice as many agents.

## What TempoLang withdrew

https://github.com/tempoxyz/tempolang/tree/2bf936ba925554f72f92a017c396aa3cfaeee8b7

**Reported decisions.** TempoLang's storage merge check caught an incorrect state root. When a leaf written twice in one block changed again 256 blocks later, its eight-bit tag matched and a long-lived worker could skip the update. The November 29 notice withdrew results from binaries before `1812e072`, including verified ones. From November 30, verification required Rust tempo to replay every finalized block. The old full validator shared execution code and gas tables with the producer (`docs/BUGS.md:344`, `docs/REAL_STATE.md:9–15`, `docs/EXEC_ENGINE.md:21–32`).

**What guided the next assignment?** The swarm's architecture lane (ARCH) withdrew ADMIT's baseline of 81,291 transactions/s despite six successful imports across both arms. It retained stage costs for planning and gave ROOTS priority to remeasure the work the faulty binary could skip. The board says the verifier lacked the faulty engine. The run audit says it was linked but likely disabled. The logs were gone (`docs/EXEC_ENGINE.md:3–9,39–46,142–146`, `docs/REAL_STATE.md:2001–2028`).

**Reuse the edit.** SHARD's change to move admission into a separate process (`4619a824`) had one unverified run around 105,700 transactions/s before the fix. SCHED profiled it on the repaired base `386fc444`. Three runs checked by TempoLang's validator had a median of 110,064. A separate Rust-checked series on that combination gave 116,265, 112,148 and 112,147. We recomputed **112,148** as the median for one validator's 60-second cold TIP-20 transfer workload. All three ran out of memory in the warm phase. The Rust cross-check omitted the exact revision that made the change the default (`29a20b37`). See `docs/EXEC_ENGINE.md:41–46`, `docs/REAL_STATE.md:1789–1814` and `docs/VERIFICATION.md:16–22,99–118`.

**Recheck the original workload.** All four validators agreed, yet Rust rejected all six networked public-mix phases. A newer contract exposed a gas error. On one box with that contract, replay failed at block 72 before repair and passed all 319 blocks afterward. The network rates still describe the faulty build (`docs/VERIFICATION.md:151–190`).

**Rescore or rerun?** Saved samples let TempoLang clear three disk3 runs when its memory rule began allowing file cache to fill the cap. Elsewhere all twelve chains passed Rust replay, but missing samples left a 10% warm throughput gain unscored. Rescoring memory also preserves clock failures (`docs/REAL_STATE.md:11,813–834,914–936`, `scripts/engine/xe_box.sh:153–190,742–753`).

**Narrow the withdrawal.** The team traced an apparent 8% regression to polling inside the timer. Under one harness the two node revisions differed by 0.04% (three runs per arm). The team retained comparisons made within one harness (`docs/EXEC_ENGINE.md:73,119–121`).

## When rescoring cannot answer the question

In the yoars study, 32 of 36 runs earned credit for agreement on a field that only one module named. Requiring two naming modules erased all 32 successes. Rescoring could not make the storage field cross an interface. The team withdrew its interpretation and forced six fields across boundaries in a new task. Of seven apparent successes in 24 runs, four had one author. The study found no significant effect of shared versus separate repositories in that comparison.

https://arxiv.org/html/2611.00689v1 (§§6.3.3–4 and 6.6)

## What Nanoevolve carries forward

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

### Before borrowing TempoLang's target

**Configuration.** TempoLang's `xe-1m` manifest at `2bf936ba` specifies an initial wave of three writers, a range of two to six, two models and a rewrite strategy. Without an optimizer switch, a gain of at least 1% can double the next wave and a gain below 0.25% can halve it. **A switch holds the current size here.** The manifest omits `restart_on_switch`, which defaults to false in Nanoevolve at `008d6df3`. The reset mentioned in [the original recipe](2026-12-14-git-history.md#the-workers-assignment) requires opting in.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/swarm.rs#L34-L49

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/swarm.rs#L132-L179

**Evidence of use.** [Two commit messages](2026-12-14-git-history.md#how-much-of-this-actually-ran) describe interleaved quick trials. The public records leave open which agents ran, which audits finished and what a search selected.

**What the code permits.** Native `run` prepares the baseline and launches no mutations with `max_programs = 0`. External `wave` prepares plans for a caller. Rotation checks its 60-evaluation budget between waves. The [frozen validator and input fingerprints](2026-12-14-git-history.md#how-they-keep-the-work-comparable) protect parts of the comparison. Measurements sharing a run directory serialize. A failing evaluator can exit zero, so its JSON verdict matters.

Preparation scores five scenarios and ordinary evaluation three. Confirmation uses ordinary evaluation. The extra holdout parameters are visible and ignore the engine's salt. These are risks inferred from the code. We found no false win attributable to them.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L14-L100

### Which decisions can survive a corrected score?

**Code trace.** `refresh-harness` replaces the evaluator directory and warns about old scores. The base stays pinned. With existing programs, `baseline` skips preparation. `reeval` scores a recorded commit as a candidate and reapplies any saved review. In TempoLang's separate offline `xe-1m` target the frozen checker and input fingerprints live outside that directory. Refresh alone cannot replace them (`src/main.rs:87–115`, `src/config.rs:372–392`, `src/engine.rs:387–448`, TempoLang `evolve/xe-1m/evaluate.sh:9–14,34–64`).

**Prediction for the next assignment.** Extend the [five-scenario example](2026-12-14-git-history.md#three-details-a-reproduction-must-handle). The baseline scores 100 on each shared scenario and 50 on two extras. Its geometric mean is 75.79. Suppose the first optimizer returns three eligible attempts, the best scoring 90 on the three shared scenarios. Correct the baseline to 100 in the program records before planning again.

- The ranking now puts the baseline first. The optimizer's `start_best` and the wave's `best_before` still hold the original score. The apparent **18.76% gain** would keep the optimizer and grow the wave from three writers to six.
- With both starting scores corrected to 100, the wave lost 10%. The planner would switch optimizers and hold at three. Check both the parent and the number of assignments before dispatch.

See TempoLang `evolve/xe-1m/nanoevolve.json:63–103` and Nanoevolve `src/engine.rs:617–673`, `src/rotation.rs:263–345`, `src/swarm.rs:36–49,132–191`.

**Promotion during shutdown.** A native integrity failure stops launches. As jobs finish, a new leader other than the baseline can still trigger `on_best`. The tampering test uses one worker. In the MEV example a simulator can watch the directory where that hook publishes. A malformed replacement can leave the prior version loaded (`src/run.rs:99–105,145–204`, `tests/e2e.rs:153–165`, `examples/mev/target/nanoevolve.json:107–118`, `examples/mev/target/promote.sh:1–11`, `examples/mev/sim/src/follow.rs:135–142`, `examples/mev/sim/src/strategy.rs:112–145`).

**Descendants and prompts.** Eligibility checks each candidate's own result and audit. Disqualifying a parent leaves children eligible if they pass. External plans retain parents, inspirations, opponents and prompts. The analyst rereads old lessons. Even writers who skip attempt history can see those lessons and recent human feedback (`src/db.rs:150–153,225–236`, `src/engine.rs:93–135,567–604,920–946`).

### Which judgments can influence a preference ranking?

Nanoevolve implements Bradley–Terry ranking with model judgments and human answers. It prioritizes close or disputed pairs for surveys. The caller must obtain the answers. With zero human labels, the default prior gives the model judge positive weight. “Both bad” and a tie enter separately but both contribute 0.5 to the pairwise fit. Ordinary numerical confirmation is skipped. Code and fixtures establish the mechanism. They leave the benefit for shipped products open.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L330-L418

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L37-L50

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L742-L884

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L201-L209

**Pairwise decisions.** In a fixture, program 2 faces 1 and the baseline. Preference `reeval` would refuse 0 as baseline and 1 as an opponent. A label or pending survey about 2 would block replacing its own comparisons too. Refit computes the judge's weight before restricting the fit to eligible programs. A stale label can change how much other verdicts count (`src/engine.rs:414–448`, `src/prefs.rs:268–315,394–418,945–963`).

**Late reply prediction.** Suppose the only survey on 2 expires before anyone answers and there are no human labels. It moves to `done`, outside the reevaluation check. If 2 now produces different answers under the same ID, a late reply to the old survey can still affect the rating for that ID. Test that such a reply stays out of the new ranking and prompts (`src/prefs.rs:856–919`).

We inspected pinned sources and recalculated published figures. We found no session logs showing whether TempoLang recalled running assignments. We ran no upstream code.
