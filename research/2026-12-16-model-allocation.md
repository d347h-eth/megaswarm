# What changes when the lead or worker model changes?

December 16, 2026 · [Choosing what to delegate](../coordination.md#decompose-the-assignment) · [Changing the swarm](../operation.md#should-we-keep-a-change-to-the-swarm)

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

Under `src/` see `config.rs:37–64,217–242`, `swarm.rs:19–33,134–142`, `engine.rs:171–206,238–247,323–341,540–564,583–604,745–764`, `run.rs:47–63,99–110`, `db.rs:150–153,229–236,242–251`, `select.rs:22–88` and `util.rs:58–75`. We inspected the pinned code and Cursor’s report. We ran no upstream workloads.
