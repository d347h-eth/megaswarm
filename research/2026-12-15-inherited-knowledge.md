# Which findings belong in later prompts?

December 15, 2026 · SW-07 · Supports “What should the next round inherit?” in `coordination.md`.

**Our synthesis.** Share corrections that change how every attempt will be judged. Keep a failed approach available for comparison. Give a proposed explanation to workers testing the cause or repairing the failure.

## A correction even an independent worker needs

Nanoevolve reports that its first auction search rewarded very low bids because the simulator counted only visible competitors. The current simulator also models unseen competition. The target describes the revised scoring rule in its task, leaving each worker free to choose a strategy.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/README.md#L49-L59

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/sim/src/sim.rs#L145-L176

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/target/task.md#L42-L52

**Trace from source.** The manifest names the task file. On a fresh run the engine copies the target, reads the task and puts it first in both ordinary and independent prompts. This establishes where the correction would appear. We found no saved campaign prompt showing who first received it.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/target/nanoevolve.json#L1-L10

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/config.rs#L324-L332

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L74-L108

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L77-L100

## Does a reviewer's reason survive?

**Test fixture.** Nanoevolve's scripted reviewer disqualifies attempt 1 with the reason `toy`. The test expects attempt 2 to repeat the change from the baseline and be rejected as a duplicate. The scripted writer always increments a number, so this says nothing about how a model responds to criticism.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/tests/e2e.rs#L17-L45

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/tests/e2e.rs#L168-L179

**Reconstructing the second prompt.** For a failure, ordinary history takes the first nonempty feedback line. Attempt 2 would see the score and disqualification of attempt 1. The reviewer's reason appears further down and drops out. Change just the verdict to `suspect` and the entry shows the score and idea without a warning. Parent selection excludes the candidate in both cases. It checks the audit mark, while history checks only `eval.ok`.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L47-L70

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L278-L297

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L150-L153

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L225-L252

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L134-L156

**Hold the baseline fixed.** An ordinary writer sees up to 40 prior attempts ranked by score. A native independent seed omits that list. Both receive any saved lessons, even after an evaluator refresh.

The engine sends the analyst the top 80 programs by score, ranking the baseline alongside the attempts. It includes previous lessons and only the first nonempty feedback line for failures. It requests program IDs and saves lessons without verifying the citations. A separate test checks for a scripted lesson in prompt 4.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L171-L206

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L914-L977

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/main.rs#L104-L115

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/tests/e2e.rs#L231-L239

**Reported result.** Nanoevolve credits an analyst with finding a flaw in its circle packing check. The evaluator now rejects nonfinite radii. The authors report similar final scores with and without analyst lessons across two seeds and call the task saturated. They give no comparison against independent starts.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/README.md#L199-L204

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/bench/packing/evaluate.py#L24-L34

## When a rejected idea returned

Goempo recorded two rejections on the same replay workload. We recomputed mean percentage savings within pairs and 95% Student t intervals for seconds saved from five published pairs per trial.

- The arithmetic change alone saved 1.79% against `6fd335a`, below the 5% requirement. The interval was 0.45 to 0.75 seconds.
- The team reused it with a new recovery algorithm against `d4be1f2`. The mean saving of 2.80% cleared the new 2% threshold. The interval ran from −0.24 to 2.02 seconds. The team required a positive lower bound and moved on.

The second comparison cannot isolate the contribution of the original change. The record establishes reuse without showing how the next worker learned of the first trial.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L306-L325

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L411-L431

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L457-L460

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl#L40-L42

**A simpler record.** Nanocode instructs contributors to keep the rationale, commands and measurements in the commit message and requires someone else to recompute surprising wins. That gives a reviewer a place to look for committed work. The instructions alone establish neither coverage of discarded attempts nor delivery to later workers.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L31-L49

We inspected shallow snapshots and recalculated published measurements. We ran no upstream programs.
