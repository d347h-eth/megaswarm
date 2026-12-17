# When a measurement should create work

December 15, 2026 · SW-01 · Supports “Choose the next assignment from measurements” in `operation.md`.

**Should this measurement create an assignment?** Our synthesis depends on what the project requires. A reproducible violation of a required behavior warrants a repair. An unmet improvement target suggests an experiment. A change in a count with no preferred direction may warrant review alone. If the report contradicts the raw observation, resolve that disagreement before assigning writers.

**How many owners does a report justify?** One cause can move several scores and one score can hide several causes. Ask one investigator to separate the contributing cases. Split repairs only when each can proceed with its own evidence. Recheck the combined workload before spending the next round on the old ranking.

## What Uphill can propose

Uphill's instructions ask agents to report individual misses with reasons, check that deliberately worsening a metric lowers its score and track some counts for review without setting a target. For sizes and counts, the baseline records accepted values separately from targets. This lets a lead distinguish a regression from remaining room for improvement. Timings require a separate comparison.

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/SKILL.md#L18-L28

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/SKILL.md#L53-L64

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/docs/guides/baselines.md#L3-L9

Nanocode asks contributors to compare performance on interleaved runs and record accepted sizes and counts. Its generated rules come from metric descriptions. The memory script reads simulator rows and writes measurements per backend and mode to `$UPHILL_METRICS`. The configuration takes the maximum retained-memory ratio and records the invariant verdict separately.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L22-L26

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/rules.md#L1-L10

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/uphill.yaml#L77-L85

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/metrics/memory.py#L5-L27

Uphill substitutes the target for one miss at a time, recomputes the weighted category score and ranks the gains. It omits gains below half a point. If no individual miss qualifies, it tries fixing all misses in the list together. The JSON report gives the metric, item or count, value, target and gain. It estimates neither cost nor user benefit.

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/engine/src/score.rs#L200-L286

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/engine/src/report.rs#L484-L497

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/docs/reference/scoring.md#L117-L126

**Worked calculation from saved values.** Four Codex modes exceed the 1.05 ratio target, yet the saved invariant verdicts pass. The simulator also allows per-message and fixed overhead. Assume the eight recorded cases recur and the six local memory metrics have equal weight.

Improving only `codex/paged` to target moves the maximum from 1.20 to 1.15. Uphill's curve moves the metric from 84 to 86, worth a third of a category point. Bringing all four to target scores 90, worth one point. That yields one grouped opportunity. The grouping follows the score calculation. It provides no evidence that the modes share excess allocations. A lead could give one worker that question before commissioning any changes.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/uphill.baseline.yaml#L142-L170

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/memory-invariant.md#L7-L26

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/engine/src/score.rs#L289-L340

**Check the adapter before dispatch.** In this revision the simulator prints peak and limit between the body ratio and prefix. Applying the adapter's regular expression to a synthetic row ending in `0.10 11000000 - stable  PASS` captures `11000000` as the prefix and `- stable  PASS` as the verdict. The adapter would emit a failed invariant. Removing the two extra fields restores a pass. Our first assignment would be to reconcile the formats and remeasure. The saved baselines cannot establish a current defect.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/memory.rs#L636-L644

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/memory.rs#L1139-L1160

**Choose the acceptance rule separately.** A failed script fails the run. A script can also succeed and report a broken link. In Uphill's fixture, shrinking a bundle ranks above fixing that link and the default command exits zero. With `--require-targets`, failed checks and missed numeric targets fail the run. Use it where all selected targets are mandatory. Numeric lists use the configured aggregate, so check each required case separately if even one outlier matters.

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/cli/tests/cli.rs#L264-L300

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/engine/src/report.rs#L118-L183

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/cli/src/score.rs#L386-L429

For timings, `--compare` reports a change at a median difference of at least 5% with at least seven eighths of available pairs agreeing. An item with no pair disappears from the timing comparison. Verify coverage before treating a quiet report as evidence. Comparison alone does not reject a regression. The `--require-baseline` gate also flags improvements.

https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/crates/engine/src/compare.rs#L92-L166

## Who actually assigned work

Goempo's instructions prioritize the lowest unmet milestone, require verification on the same commit and call for reverting regressions. The retrospective credits the lead with assigning packages. The replay agent sent agent 5 the missing ValidatorConfig operation at block 4,165,889.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/GOAL.md#L3-L16

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/LOOP.md#L5-L13

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L73

The team credits agent 5 with the `changeValidatorStatus` repair. The [handler and fixture landed at `dd8b16ec`](2026-12-16-agent-communication.md#when-can-a-worker-go-directly-to-a-peer). The progress log reports agreement through block 4,165,926 on `d3b6743`, 17 commits later. The advance belongs to the combined revision. At 4,165,927 another operation charged 100 gas too little. The retrospective attributes the next fix to rereading the validator array length. A later replay without reference corrections reached its requested stop at 10,129,393. The log records progress but cannot establish that every verification step ran.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L123-L134

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L107-L110

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl#L9-L18

## When to retire the proposal

TempoLang reports a 68% faster block builder in isolation. Under load on a different revision, small blocks made fixed costs dominate. The team left pipelining off by default and retested after changing block cadence and intake. At 150,000 offered transactions per second, the team reported losses of 4.2% cold and 4.0% warm in two runs per arm. [Later review](2026-12-16-campaign-leadership.md#did-the-new-conditions-change-the-decision) distinguishes the retest from the earlier results the team withdrew.

Another three-run comparison reports a drop in root time on the leader’s path from 20.6 to 14.6 ms per block while throughput fell 12.2% cold and 13.5% warm. [We could not match the reported build `807f595c`](2026-12-16-campaign-leadership.md#did-the-new-conditions-change-the-decision) to a commit in the reviewed history. Use the report to choose what to remeasure. Require a verified build before using the size of the loss to rank candidates.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L4378-L4436

**Scope.** We inspected pinned source, recalculated scores and checked synthetic text. We found no evidence that Nanocode automatically launched workers from Uphill reports. We did not run upstream programs or observe private sessions.
