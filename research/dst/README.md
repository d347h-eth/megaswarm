# Deterministic simulation testing for coding swarms

The [framework guide](../../methods/deterministic-simulation.md) draws on [33 implementation studies and five related comparisons](synthesis.md). The review concluded on December 15, 2026. The original study IDs are preserved, including the gap at DST-30.

These studies cover how teams hardened their systems and how agents could use those checks. Each finding links to its evidence and limits. Source paths refer to the upstream revisions below. The studies distinguish reported outcomes from predictions based on source, proposed controls and measured runs. No simulator was run for this inventory.

## References

https://www.paradigm.xyz/writing/swarms

https://www.paradigm.xyz/writing/swarm-riders-and-swarm-native-companies

## Nanocode

Revision `7cf552eee843cf9b06a1258b0f3ab511665b9c13`

https://github.com/nanocodexyz/nanocode

### DST-01 — Virtual execution and durable agent sessions

[Keep a client observation outside the restart](nanocode.md#dst-01--virtual-execution-and-durable-agent-sessions) when retries could mask lost work. The seed example is source-derived. No matching runtime failure trace was found.

### DST-02 — Worker claims, takeover and child agents

[Test a delayed acknowledgment on either side of takeover](nanocode.md#dst-02--worker-claims-takeover-and-child-agents). The seed 34 sequence is calculated from source. No matching run trace was found.

### DST-03 — How the simulator becomes a development gate

[Choose what a focused simulation can decide](nanocode.md#dst-03--how-the-simulator-becomes-a-development-gate) and verify that a planted defect triggers the intended check. The plans are source-derived. No matching failure trace or full run was found.

### DST-39 — Partitioned claims and renewal under a capacity limit

[Check who held the slot when a worker renewed](nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit) before assigning a capacity fix. The cap applies per partition. Both partitions share one lapse budget in the calculated example. No matching run trace was found.

## TempoLang

Revision `2bf936ba925554f72f92a017c396aa3cfaeee8b7`

https://github.com/tempoxyz/tempolang

### DST-04 — Differential execution as a simulator oracle

[Decide when agreement needs an independent expectation](tempolang.md#dst-04--differential-execution-as-a-simulator-oracle). The team reports a local variable retaining its previous value. We calculated the seed 1 prefix from source. No matching run trace or agent handoff was found.

### DST-05 — A custom VOPR and enforced determinism

[Separate safety during faults from progress after recovery](tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism). The original campaign traces and any agent handoff remain unverified.

### DST-06 — Complementary protocol simulations

[Separate using a certificate from fetching it in time](tempolang.md#dst-06--complementary-protocol-simulations). The team reports 17 failures with proposal-driven fetching disabled. The retained controls require exit 1. No trace identifies the check each seed triggered.

### DST-07 — Storage and restart histories

[Check that every read fits one legal recovered state](tempolang.md#dst-07--storage-and-restart-histories). The team reports block 0 after acknowledging block 2 in a planted test. No full trace or agent handoff was found.

### DST-40 — Reference-supplied inputs in live simulation

[Separate using an argument from choosing it](tempolang.md#dst-40--reference-supplied-inputs-in-live-simulation). We decoded 4,000 recorded calls. The predicted full replay coverage mismatch remains untested.

## Commonware

Revision `c4cfe2a21a5281be721069f987417096edc3dc4a`

https://github.com/commonwarexyz/monorepo

For the distinction between merged and experimental work, see the [Commonware review](../2026-12-14-commonware.md).

### DST-08 — A reusable deterministic runtime

[Decide whether to continue one history or give workers independent copies](commonware.md#what-crosses-a-restart). No per-seed run trace was available.

### DST-09 — Simulated networks and consensus

[Check what can still arrive during a partition](commonware.md#dst-09--simulated-networks-and-consensus) and which events the monitor can see. The schedule follows the source. No matching run trace was found.

### DST-10 — Storage fault fidelity and affordable exploration

[Decide when to start injecting faults and what to check before retry](commonware.md#dst-10--storage-fault-fidelity-and-affordable-exploration). No individual traces were available for the 358 reported attempts.

https://github.com/commonwarexyz/monorepo/pull/5832

https://github.com/commonwarexyz/monorepo/pull/6087

## Tempo

Revision `c4e6bd50f78e30d66920787ca54aad77da151231` is the **PR 9920 snapshot**.

https://github.com/tempoxyz/tempo

DST-11, DST-14 and DST-15 use the pre-series ancestor `7587e586b0bd22341b9ef7b1409e34cca6d210d3`. The December 14 main snapshot `2f636c428357a2826bfb9be7b4d55bea2866c18a` was unavailable locally. The four pull requests below were open at the [dated review](../2026-12-14-git-history.md#6-tempos-recovery-work-is-a-stack-of-experiments).

### DST-11 — Applying Commonware to existing actors

[Check whether requests actually competed](tempo.md#dst-11--applying-commonware-to-existing-actors) and whether startup exercised authentication. Both cases are source-derived. No matching run trace or agent handoff was found.

### DST-12 — Executor, marshal and restart recovery

[Choose which recovery decisions to keep in production code](tempo.md#dst-12--executor-marshal-and-restart-recovery) and when to observe state before retry. The original 480 schedules were unavailable for independent verification.

The stacked PRs share work. The comparison follows `80ec6669`, `2d2f4454`, `38adc35b`, `5fcb18e8` and `220f9b58`.

https://github.com/tempoxyz/tempo/pull/9917

https://github.com/tempoxyz/tempo/pull/9918

https://github.com/tempoxyz/tempo/pull/9919

### DST-13 — Four validators in the proposed harness

[Keep finished peers voting while a laggard catches up](tempo.md#dst-13--four-validators-in-the-proposed-harness). The retained test counts hints across the network. No trace establishes whether the isolated validator used a hint.

https://github.com/tempoxyz/tempo/pull/9920

### DST-14 — Antithesis and Reth state-root checks

[Decide when a hosted run can settle a disputed read](tempo.md#dst-14--antithesis-and-reth-state-root-checks). The example is derived from source. No matching hosted trace was found.

### DST-15 — Antithesis and multi-node zones

[Check whether one payment can satisfy another request](tempo.md#dst-15--antithesis-and-multi-node-zones) when a driver loses a confirmation. The example is derived from source. No matching hosted trace was found.

## Goempo

Revision `1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794`

https://github.com/gakonst/goempo

### DST-16 — A small Go event simulator as an acceptance gate

[Decide when an event queue suffices](goempo.md#dst-16--a-small-go-event-simulator-as-an-acceptance-gate) and how to expose a contribution other participants could mask. The snapshot lacks a per-event trace of the reported simulation runs.

### DST-33 — Delayed certification in the voter

[Decide whether the same pending work must resume](goempo.md#dst-33--delayed-certification-in-the-voter). The missed retry is a prediction from source. No failing trace was found.

### DST-34 — Reproducing a mixed-client stall in the validator engine

[Keep a working producer when the receiver is under test](goempo.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine). The reported stall on old code lacks a trace of the receiver's decision.

## Tempoflare

Revision `acbcd49d930def407e5e31c7b3da532532581d2a`

https://github.com/gakonst/tempoflare

The [earlier check of host and core combinations](../2026-12-14-git-history.md#5-tempoflare-exercised-several-different-meanings-of-end-to-end) explains what each test exercised.

### DST-17 — Simulated Cloudflare host

[Separate a local commit from delivery and visibility](tempoflare.md#dst-17--simulated-cloudflare-host). The example is calculated from source. The reported toy campaign lacks per-seed traces in this snapshot.

### DST-18 — Storage device and reopen checks

[Read the committed value with empty caches](tempoflare.md#dst-18--storage-device-and-reopen-checks) even when the saved root agrees. The seed 7 failure is calculated from source. No matching trace was found.

### DST-19 — Recorded inputs plus simulated adversity

[Match recorded answers by request](tempoflare.md#dst-19--recorded-inputs-plus-simulated-adversity) and verify which faults occurred. The x86 output survives. The rollback sequence is a prediction from source.

## Nanoevolve

Revision `008d6df3d7333a3adafb9ef68c57fb6ec7e0e864`

https://github.com/nanocodexyz/nanoevolve

DST-20 examines the search controller. The remaining cases examine simulators that judge candidate implementations.

### DST-20 — Simulating the search controller

[Decide whether a timed-out writer can supply the next parent](nanoevolve.md#dst-20--simulating-the-search-controller). The timeout digest is calculated from source. No matching run trace was found.

### DST-21 — Candidate acceptance in the MEV example

[Check that replay reached the last event that could change the score](nanoevolve.md#dst-21--candidate-acceptance-in-the-mev-example). The interruption is a prediction from source. The shallow clone lacks the configured base ref and a matching campaign trace.

### DST-22 — Cross-chain simulation in the HL-MEV example

[Check whether later work depended on recovery](nanoevolve.md#dst-22--cross-chain-simulation-in-the-hl-mev-example). The two-tick comparison is calculated from source. No trace of the 263 reported violations was found.

### DST-38 — Slot deadlines and pending work

[Distinguish time left from work finished](nanoevolve.md#dst-38--slot-deadlines-and-pending-work). The two-slot replay is calculated from source. No trace of a scheduling repair was found.

## Nanorust

Revision `e14ead20c838ed6e62a6a0d3bb73130e58c636b8`

https://github.com/nanocodexyz/nanorust

### DST-23 — Generated programs, independent comparisons and reduction

[Decide which comparisons must survive reduction](nanorust.md#dst-23--generated-programs-independent-comparisons-and-reduction). The example follows a planted discrepancy in source. No run log or agent handoff was found.

### DST-35 — Shared work across machines

[Decide when another worker can reuse a finished result](nanorust.md#dst-35--shared-work-across-machines). The two histories are calculated from source. No matching run trace or agent handoff was found.

### DST-36 — Startup and forwarding

[Distinguish a delayed start from an exit with work pending](nanorust.md#dst-36--startup-and-forwarding). The three histories are calculated from source. No matching run trace or agent handoff was found.

### DST-37 — Cache isolation for concurrent clients

[Check what each reader received and whether the evicted object was in memory](nanorust.md#dst-37--cache-isolation-for-concurrent-clients). The schedules are calculated from source. No matching run trace or agent handoff was found.

## Reth

Revision `1d336e6c29b35a765b8c63960be1855b10689157`

https://github.com/paradigmxyz/reth

### DST-24 — Introducing Shuttle into existing concurrency code

[Check whether the original defect can still occur](reth.md#dst-24--introducing-shuttle-into-existing-concurrency-code). The simulated regression replaces a native condition variable with a channel. No failing schedule was found.

### DST-25 — Assertions for Bedrock

[Check which observation made a test pass](reth.md#dst-25--assertions-for-bedrock). Bedrock tests its own exit monitor. The pinned sources show Reth examples but no Reth workload using them or verdict for a run.

## Related comparisons

### DST-26 — Commonware's experimental StateLens workflow

[Check what the runner inherits at handoff](commonware.md#dst-26--commonwares-experimental-statelens-workflow). The reported controls used hand-written setups. No matching replay logs or verified agent handoff were found.

PR 4997 was a draft against `fuzzing` at the reviewed snapshot `69a9aaa00eb42e809b51dc4acbf35709695dfad5`.

https://github.com/commonwarexyz/monorepo/pull/4997

### DST-27 — Commonware's false stall and planted stall

[Check what was still owed when the wait began](commonware.md#dst-27--commonwares-false-stall-and-planted-stall). The planted case survives in source. No original crash input or matching run trace was found.

The reviewed `fuzzing` snapshot was `49e1e2e2c8a5824f9545304de334f215de90f18d`. Its parent `ae28317360911438ba27169bd7f77e208300f9e9` landed PR 6237.

https://github.com/commonwarexyz/monorepo/pull/6237

### DST-28 — TigerBeetle's VOPR as a design reference

[Keep the required fault in place while testing a fresh request](comparisons.md#dst-28--tigerbeetles-vopr-as-a-design-reference). The seed 123 options are calculated from source. The 2023 repair stall is a team report without a matching trace here.

Revision `7837010de8437bff16dd43953853d638625960f1`

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/docs/internals/vopr.md

https://tigerbeetle.com/blog/2023-07-06-simulation-testing-for-liveness/

### DST-29 — Antithesis as an external execution environment

[Check which judge caught the planted defect](comparisons.md#dst-29--antithesis-as-an-external-execution-environment). The report shows 39 distinct run IDs for 46 reported runs. No raw histories or parallel comparison were available.

https://antithesis.com/blog/2026/mutation-testing/

### DST-41 — Sharing a ready Bedrock guest

[Fork before dispatch](comparisons.md#dst-41--sharing-a-ready-bedrock-guest) when tests need the same running guest. The missing scheduled command is a prediction from source. No matching run trace was found.

[DST-25](reth.md#dst-25--assertions-for-bedrock) uses Reth's pinned Bedrock revision `1d75d79122a6204efb61cbf1026513e655f38586`.

https://github.com/oss-garage/bedrock

## Synthesis and guidance

### DST-31 — Compare the implementation studies

[What must a swarm reproduce to judge a repair?](synthesis.md) covers all 33 implementation studies and five related comparisons. Independent repair handoffs are sparsely documented. Gains over solo work remain unmeasured.

### DST-32 — Write guidance for building a project-specific DST framework

[Build the smallest simulator that can expose a disputed decision and hand off a reproducible failure](../../methods/deterministic-simulation.md). No study here established a gain over one coding agent at equal cost.
