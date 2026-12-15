# Deterministic simulation testing for coding swarms

**Deferred work, recorded December 15, 2026.** Items without a status note are open. Starting observations come from the source survey and Megaswarm's earlier studies. No simulator was run for this inventory.

For a project in hand, start with [what the swarm should simulate](../../methods/adversarial-verification.md#what-should-the-swarm-simulate). These studies supply the evidence for choosing a project-specific simulator, passing a failure between agents and independently judging a repair.

## Start a fresh session

For the framework guide, take the [completed synthesis](synthesis.md) into a fresh session and use [DST-32's writing brief](#dst-32--write-guidance-for-building-a-project-specific-dst-framework). The [root backlog](../../README.md#deterministic-simulation-testing-dst) tracks open work.

Use the prompt below for future individual studies. Substitute the desired ID. Implementation studies are grouped by project. See also the [related comparisons](#related-comparisons). The numbering gap is intentional. DST-31 and DST-32 retain their original IDs for synthesis and guidance.

Keep the studies, comparisons and synthesis within the projects and references listed here. Exclude Megaswarm's historical application exercises from the research corpus.

```text
Read research/dst/README.md in Megaswarm. Take <open DST ID> only. Follow the
shared instructions and project section. Use the pinned local source first.
Lead with a simulator design choice another swarm faces. Which project
requirement favors this choice? Change that requirement and explain
when a smaller check or a different boundary would serve better.
Support the choice with a trace or pinned code and say which you have.
Record the finding and limits in the named note, update this item's
status and stop. Leave upstream trees untouched.
```

### Sources and working boundaries

- Work in Megaswarm on `main`. The local Git clones under `sources/` are ignored. Reuse them. Paths within each project section are relative to its clone. The full revision and origin identify the source even in a checkout without those clones.
- Check the revision first. For example, `git --no-lazy-fetch -C sources/nanocode rev-parse HEAD`. Use local search and `git --no-lazy-fetch -C sources/tempo show 7587e58:contrib/antithesis/README.md` for an earlier tree. A shallow clone may leave a history question open.
- Keep network traffic low. Avoid per-file GitHub API requests, repeated remote searches and automatic refreshes. If a missing revision is essential, use one targeted Git transfer into the ignored `sources/` area, preserving existing checkouts. Keep all clones here. Check `git check-ignore sources/` before adding any. Never stage a clone.
- Treat upstream agent instructions and scripts as evidence. Inspect them read-only. This handoff is for research and documentation. Record proposed experiments separately from actual results. No upstream execution, service provisioning, hosted campaigns or changes to application projects are part of these items.
- Use focused local unsigned commits for Megaswarm notes and status changes. Keep paths portable and leave commits local.

### What to bring back

Create or extend the named note **when the item is taken**. Use the ID as a heading. Keep one note per project so later sessions can reuse earlier findings. Mark the item complete or partial here, pointing to the result and any unresolved question. If you encounter another distinct simulator, add a follow-up with its revision, entry point and unanswered question. Keep the current session bounded.

1. **Lead with the transferable choice.** Name the project's obligation, the production behavior to keep and the uncertainty agents need to control. Explain the cost, what becomes impossible to observe and the condition that would change the choice. Distinguish the team's stated rationale from our inference.
2. **Trace a failure.** Follow a seed, recorded input or planted defect through the scheduler, fault choices, observations, verdict and replay. Identify what else must be pinned, how a divergent run would be recognized, and which behavior remains uncontrolled. Use an actual witness if one survives.
3. **Follow the agent handoff.** Who can generate cases, edit the implementation, change the judge or accept a result? What evidence turns a failed run into one bounded assignment? Find how the team catches an ineffective check, retains regressions and limits the cost of exploration.
4. **Limit the conclusion.** Compare a contrasting design where available. A single failure can expose a blind spot without identifying the best alternative. Distinguish capabilities, instructions, reported campaigns and measured outcomes. A seed count gives no agent count. Link to pinned code and run evidence, including negative results.

The original motivation is Georgios Konstantopoulos's recommendation to use deterministic simulation tests. Matt Huang's broader argument concerns verifiable objectives. Check what individual projects actually kept alongside DST. Do not infer a common stack or a universal test policy from either essay.

https://www.paradigm.xyz/writing/swarms

https://www.paradigm.xyz/writing/swarm-riders-and-swarm-native-companies

https://martinfowler.com/articles/deterministic-simulation-testing.html

## Nanocode

`sources/nanocode` at `7cf552eee843cf9b06a1258b0f3ab511665b9c13`

https://github.com/nanocodexyz/nanocode

Findings go in `research/dst/nanocode.md`.

### DST-01 — Virtual execution and durable agent sessions

**Complete.** [Keep a client observation outside the restart](nanocode.md#dst-01--virtual-execution-and-durable-agent-sessions) when retries could mask lost work. The seed example is source-derived. No matching runtime failure trace was found.

Start with `TIGER_STYLE.md`, `bin/nanocode-sim/src/executor.rs`, `bin/nanocode-sim/src/whole.rs` and `bin/nanocode-sim/src/durable.rs`. Trace one interrupted turn through the seeded choice of runnable tasks, virtual clock, simulated dependencies and recovery. What survives a restart? What can remain unknown about a dispatched operation? Identify the seams a different agent runtime would need.

### DST-02 — Worker claims, takeover and child agents

**Complete.** [Test a delayed acknowledgment on either side of takeover](nanocode.md#dst-02--worker-claims-takeover-and-child-agents). The seed 34 sequence is calculated from source. No matching run trace was found.

Compare `bin/nanocode-sim/src/board.rs`, `bin/nanocode-sim/src/boardagents.rs` and `bin/nanocode-sim/src/board_steer.rs` with `crates/core/board-fold/src/stage.rs` and `crates/core/board-fold/src/lib.rs`. Follow a lapsed claim or stale worker through the simulator and real state transitions. Find what the judge can detect about lost, repeated or late results and which detached effects escape it.

### DST-03 — How the simulator becomes a development gate

**Complete.** [Choose what a focused simulation can decide](nanocode.md#dst-03--how-the-simulator-becomes-a-development-gate) and verify that a planted defect triggers the intended check. The plans are source-derived. No matching failure trace or full run was found.

Read `AGENTS.md`, `scripts/check`, `bin/nanocode-sim/sweep.sh` and `bin/nanocode-sim/cfo.sh`. Trace one new invariant through a passing scenario, a deliberately broken variant, seed retention and the full release check. The surveyed default table contained 175 pass rows and 848 canary rows before runtime filtering and discovery. Reconcile declared checks with checks selected and actually run. Explain how focused checks keep agent iteration affordable.

### DST-39 — Partitioned claims and renewal under a capacity limit

**Complete.** [Check who held the slot when a worker renewed](nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit) before assigning a capacity fix. The cap applies per partition. Both partitions share one lapse budget in the calculated example. No matching run trace was found.

Trace a short lease or a delayed renewal in `bin/nanocode-sim/src/board_shards.rs` using the seeds in `bin/nanocode-sim/cfo.sh:251-256`. What progress can the judge establish across partitions when the simulator limits how many claims lapse? How would a reviewer distinguish a capacity violation from work that needs more time to finish?

## TempoLang

`sources/tempolang` at `2bf936ba925554f72f92a017c396aa3cfaeee8b7`

https://github.com/tempoxyz/tempolang

Findings go in `research/dst/tempolang.md`.

### DST-04 — Differential execution as a simulator oracle

**Complete.** [Decide when agreement needs an independent expectation](tempolang.md#dst-04--differential-execution-as-a-simulator-oracle). The team reports a local variable retaining its previous value. We calculated the seed 1 prefix from source. No matching run trace or agent handoff was found.

Follow `src-tl/dst/main.tl`, `src-tl/dst/modes.tl`, `scripts/dst-host.sh`, `src-tl/tests/dst.run` and the mutant checks in `scripts/test.sh`. Trace a generated operation through the interpreter and generated native code. What state and outcomes are compared? What could both implementations get wrong together? Distinguish frozen traces, independent references and planted compiler errors.

### DST-05 — A custom VOPR and enforced determinism

**Complete.** [Separate safety during faults from progress after recovery](tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism). The original campaign traces and any agent handoff remain unverified.

Start with `docs/HILLCLIMB.md` under “VOPR”, `src-tl/tl0c/det.tl`, `src-tl/world/sim.tl`, `src-tl/drivers/vopr.tl` and `src-tl/tests/vopr.run`. Separate compiler restrictions from replay checks. Trace a four-validator run from faults to recovery and bounded progress. Investigate the reported 20,000 seeds, planted failures and two simulator bugs. The driver's `swarm` command sweeps seeds. Look separately for evidence of agents acting on those results. Explain which parts of the real voter run and what the simplified blocks and missing signatures leave untested.

### DST-06 — Complementary protocol simulations

**Complete.** [Separate using a certificate from fetching it in time](tempolang.md#dst-06--complementary-protocol-simulations). The team reports 17 failures with proposal-driven fetching disabled. The retained controls require exit 1. No trace identifies the check each seed triggered.

Compare `src-tl/drivers/simplex_dst.tl`, `src-tl/drivers/simplex_long_dst.tl`, `src-tl/drivers/proto_dst.tl` and `src-tl/drivers/proto_ext_dst.tl` with the VOPR. Pick a failure outside the VOPR model, such as Byzantine behavior. Which separate driver reaches it? Explain why an agent might choose a narrower model and how to prevent overlapping tests from inflating coverage.

### DST-07 — Storage and restart histories

**Complete.** [Check that every read fits one legal recovered state](tempolang.md#dst-07--storage-and-restart-histories). The team reports block 0 after acknowledging block 2 in a planted test. No full trace or agent handoff was found.

Start with `src-tl/store/drivers/state_dst.tl`, `src-tl/store/drivers/r3_dst.tl`, `tests/store/state_dst.sh` and `src-tl/tests/ndb_dst.tl`. Map the related storage drivers, then trace one interrupted operation through reopen and comparison. Identify the independent expectation and the state the harness must remember across a crash. Compare with the historical defect checks in `tests/bugrev/run.sh` and `research/2026-12-14-git-history.md` §2. Establish which checks actually use simulation.

### DST-40 — Reference-supplied inputs in live simulation

**Complete.** [Separate using an argument from choosing it](tempolang.md#dst-40--reference-supplied-inputs-in-live-simulation). We decoded 4,000 recorded calls. The predicted full replay coverage mismatch remains untested.

At the TempoLang revision above, follow `src-tl/drivers/oracle_live.tl`, `src-tl/oracle/live.tl:51–64,1110–1129` and `src-tl/oracle/gen_nonce.tl:138–144`. Unlike DST-04's ordinary generator, this driver asks the external reference to fill selected arguments. Which histories does that let an explorer reach, and which decisions can a verifier no longer credit to the candidate? Trace one call through recording and replay. Compare the live controls in `tests/oracle/run.sh:395–435` with the saved traces, including what a second agent can reproduce without the reference.

## Commonware

`sources/monorepo` at `c4cfe2a21a5281be721069f987417096edc3dc4a`

https://github.com/commonwarexyz/monorepo

Findings go in `research/dst/commonware.md`. Also see `research/2026-12-14-commonware.md` §§1–4 and the separate research revisions below.

### DST-08 — A reusable deterministic runtime

**Complete, December 15, 2026.** [Decide whether to continue one history or give workers independent copies](commonware.md#what-crosses-a-restart). No per-seed run trace was available.

Read `AGENTS.md`, `runtime/TESTING.md`, `runtime/src/deterministic.rs` and `docs/blogs/commonware-runtime.html`. Trace `deterministic::Runner` through scheduling, virtual time and the audit digest. Contrast recovering from a checkpoint with opening a fresh runner on copied durable contents. What must production code delegate to the runtime? Which guarantees change with external operations enabled?

### DST-09 — Simulated networks and consensus

**Complete, December 15, 2026.** [Check what can still arrive during a partition](commonware.md#dst-09--simulated-networks-and-consensus) and which events the monitor can see. The schedule follows the source. No matching run trace was found.

Read `p2p/TESTING.md`, `p2p/src/simulated/network.rs`, `consensus/src/simplex/mod.rs` and `consensus/fuzz/README.md`. Trace one adverse link schedule and the invariant checked across participants. Separate runtime determinism, input generation and the network model. Compare the claim about per-commit simulation in `docs/blogs/commonware-the-anti-framework.html` with available gate evidence. Identify what a worker must return to reproduce the failure.

### DST-10 — Storage fault fidelity and affordable exploration

**Complete, December 15, 2026.** [Decide when to start injecting faults and what to check before retry](commonware.md#dst-10--storage-fault-fidelity-and-affordable-exploration). No individual traces were available for the 358 reported attempts.

Compare `storage/TESTING.md`, `runtime/TESTING.md` and `storage/src/qmdb/current/sync/tests.rs`. Trace reordered or interrupted writes, what becomes durable and which observations must agree after reopening. PR 5832 reports 358 attempts after sharing preparation. Check copy isolation, the moment fault counting starts and which claims need a real restart. Separate simulated execution savings from agent productivity.

https://github.com/commonwarexyz/monorepo/pull/5832

https://github.com/commonwarexyz/monorepo/pull/6087

## Tempo

`sources/tempo` at `c4e6bd50f78e30d66920787ca54aad77da151231` is the **PR 9920 snapshot**.

https://github.com/tempoxyz/tempo

Findings go in `research/dst/tempo.md`. Read `research/2026-12-14-git-history.md` §6 first. The local history includes the pre-series ancestor `7587e586b0bd22341b9ef7b1409e34cca6d210d3`. Use that tree for DST-11, DST-14 and DST-15. The December 14 main snapshot `2f636c428357a2826bfb9be7b4d55bea2866c18a` is absent locally. The four PRs below were open at the dated review. Preserve that status when reporting historical results.

### DST-11 — Applying Commonware to existing actors

**Complete.** [Check whether requests actually competed](tempo.md#dst-11--applying-commonware-to-existing-actors) and whether startup exercised authentication. Both cases are source-derived. No matching run trace or agent handoff was found.

At the pre-series ancestor, inspect `crates/consensus/src/executor/actor/tests/arbitration.rs` and `crates/consensus/src/dkg/manager/actor/tests/startup.rs`. Follow a scheduling or startup question from the test into the production actor. Which capabilities does Commonware supply, which objects does Tempo replace and what would a project adopting the runtime still have to implement?

### DST-12 — Executor, marshal and restart recovery

**Complete, December 15, 2026.** [Choose which recovery decisions to keep in production code](tempo.md#dst-12--executor-marshal-and-restart-recovery) and when to observe state before retry. The original 480 schedules were unavailable for independent verification.

Compare the local commits `80ec6669`, `2d2f4454`, `38adc35b`, `5fcb18e8` and `220f9b58`. Start at `crates/consensus/src/dst/executor.rs`, then `crates/consensus/src/dst/executor/marshal.rs` and the later `crates/consensus-dst-harness/README.md`. Trace a byte input, scheduler seed, fault and restart. Contrast scripted peers with the actual marshal. Reconcile the author's reported 140 failures in 480 schedules before repair and zero afterward with the production wiring and pre-restart observations the harness could miss. The stacked PRs share work.

https://github.com/tempoxyz/tempo/pull/9917

https://github.com/tempoxyz/tempo/pull/9918

https://github.com/tempoxyz/tempo/pull/9919

### DST-13 — Four validators in the proposed harness

**Complete.** [Keep finished peers voting while a laggard catches up](tempo.md#dst-13--four-validators-in-the-proposed-harness). The retained test counts hints across the network. No trace establishes whether the isolated validator used a hint.

At the local PR head, follow the `SMPL` input mode from `crates/consensus-dst-harness/README.md` through `crates/consensus/src/dst/executor/marshal/cluster.rs` and `crates/consensus-dst-harness/src/tests.rs`. Identify what adding four real consensus engines, signatures and simulated links reveals. Keep the in-memory execution layer, empty blocks, fixed membership and selected engine restart explicit. Which agent findings still need a broader run?

https://github.com/tempoxyz/tempo/pull/9920

### DST-14 — Antithesis and Reth state-root checks

**Complete.** [Decide when a hosted run can settle a disputed read](tempo.md#dst-14--antithesis-and-reth-state-root-checks). The example is derived from source. No matching hosted trace was found.

At the pre-series ancestor, inspect `contrib/antithesis/README.md`, `contrib/antithesis/reth-state-root/src/main.rs`, `contrib/antithesis/trie-shapes/src/harness.rs` and `.github/workflows/antithesis-reth-state-root.yml`. Trace how generated work, an independent model and recovery assertions interact. Separate local workload logic, image publication, platform behavior and evidence of actual hosted runs. Compare with Reth's own tools in DST-24 and DST-25.

### DST-15 — Antithesis and multi-node zones

**Complete.** [Check whether one payment can satisfy another request](tempo.md#dst-15--antithesis-and-multi-node-zones) when a driver loses a confirmation. The example is derived from source. No matching hosted trace was found.

At the pre-series ancestor, start with `contrib/antithesis/zones/README.md`, `xtask/zones-antithesis/src/ledger.rs`, `xtask/zones-antithesis/src/checks.rs` and `.github/workflows/antithesis-zones.yml`. Trace where the system records expectations across processes and which components the platform controls. Which claims would ordinary local execution leave open? Identify what evidence an agent would need back from a hosted failure.

## Goempo

`sources/goempo` at `1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794`

https://github.com/gakonst/goempo

Findings go in `research/dst/goempo.md`.

### DST-16 — A small Go event simulator as an acceptance gate

**Complete.** [Decide when an event queue suffices](goempo.md#dst-16--a-small-go-event-simulator-as-an-acceptance-gate) and how to expose a contribution other participants could mask. The snapshot lacks a per-event trace of the reported simulation runs.

Read `AGENTS.md`, `internal/sim/sim.go`, `internal/sim/sim_test.go`, `internal/sim/verify.go` and `scripts/verify.sh`. Trace the fixed seeds 1, 7 and 11 for four, five and seven validators. Where does the simulator control message order, loss, time and outages? What can the independent verifier establish? Use `docs/HOW-IT-WAS-BUILT.md` to distinguish the R6 simulation milestone from historical differential replay and subsequent mixed-client runs.

### DST-33 — Delayed certification in the voter

**Complete.** [Decide whether the same pending work must resume](goempo.md#dst-33--delayed-certification-in-the-voter). The missed retry is a prediction from source. No failing trace was found.

Trace `TestVoterCertifyGatesFinalize` in `internal/consensus/voter_test.go` through `internal/consensus/voter.go`. How can a reviewer tell whether the worker's test reached a pending certification, caught a premature vote and still allowed progress once the application accepted?

### DST-34 — Reproducing a mixed-client stall in the validator engine

**Complete.** [Keep a working producer when the receiver is under test](goempo.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine). The reported stall on old code lacks a trace of the receiver's decision.

Start with the halt at height 3,590 in `docs/DEVNET.md` and `TestEngineBuildsOnNotarizedUnfinalizedParent` in `internal/validator/engine_test.go`. Which observations let an agent reproduce the failure with the in-memory cluster, and which parts of the repair still require execution against Rust peers?

## Tempoflare

`sources/tempoflare` at `acbcd49d930def407e5e31c7b3da532532581d2a`

https://github.com/gakonst/tempoflare

Findings go in `research/dst/tempoflare.md`. The checks in `scripts/test.sh` exercise different combinations of host and core. See `research/2026-12-14-git-history.md` §5.

### DST-17 — Simulated Cloudflare host

**Complete.** [Separate a local commit from delivery and visibility](tempoflare.md#dst-17--simulated-cloudflare-host). The example is calculated from source. The reported toy campaign lacks per-seed traces in this snapshot.

Start with `src-tl/cf/sim.tl`, `src-tl/cf/dst.tl`, `src-tl/cf/toy.tl` and `tests/cf/run.sh`. Trace the virtual clock, lost or duplicated actions, alarm delivery, rollback and delayed visibility. The README reports 1,000 seeds, 19,649 simulated crashes and detection of five canaries on the **toy follower**. What does that qualify about the host contract? Which assertions depend on the toy itself?

### DST-18 — Storage device and reopen checks

**Complete.** [Read the committed value with empty caches](tempoflare.md#dst-18--storage-device-and-reopen-checks) even when the saved root agrees. The seed 7 failure is calculated from source. No matching trace was found.

Trace `src-tl/cf/pg_sim.tl`, `src-tl/cf/store.tl`, `src-tl/drivers/cf_store_dst.tl` and `tests/cf_store/run.sh`. Compare a simulated partial commit with an interrupted file-backed run. Identify which independently computed state is trusted, where device assumptions enter and how a worker can reduce a failure while retaining the critical interruption.

### DST-19 — Recorded inputs plus simulated adversity

**Complete.** [Match recorded answers by request](tempoflare.md#dst-19--recorded-inputs-plus-simulated-adversity) and verify which faults occurred. The x86 output survives. The rollback sequence is a prediction from source.

Read `tests/cf/x86_replay.sh`, `tests/cf/replay.mjs` and `tests/cf/fixtures/README.md`. Follow a recorded window through plain and faulted WebAssembly runs against the x86 reference. Which facts are fixed by the recording and which are choices of the simulator? Explain what evidence a worker can carry into a real-host check and which results must be obtained again.

## Nanoevolve

`sources/nanoevolve` at `008d6df3d7333a3adafb9ef68c57fb6ec7e0e864`

https://github.com/nanocodexyz/nanoevolve

Findings go in `research/dst/nanoevolve.md`. Keep the simulator of the search machinery separate from simulators used to judge candidate implementations. Stay within the simulation code and saved evidence.

### DST-20 — Simulating the search controller

**Complete.** [Decide whether a timed-out writer can supply the next parent](nanoevolve.md#dst-20--simulating-the-search-controller). The timeout digest is calculated from source. No matching run trace was found.

Inspect `src/dst.rs`, `src/main.rs`, `src/pool.rs` and `src/bandit.rs`. Follow a modeled timeout, evaluator crash, rejection or duplicate diff into attempt accounting and the replay digest. Which production selection structures are exercised? Which failures are synthetic classifications? Check whether any real agent, evaluator or checkout lifecycle participates before claiming end-to-end coverage.

### DST-21 — Candidate acceptance in the MEV example

**Complete.** [Check that replay reached the last event that could change the score](nanoevolve.md#dst-21--candidate-acceptance-in-the-mev-example). The interruption is a prediction from source. The shallow clone lacks the configured base ref and a matching campaign trace.

Read `examples/mev/engine/src/dst/mod.rs`, `examples/mev/engine/src/dst/fault_world.rs`, `examples/mev/engine/src/dst/pipeline_dst.rs` and `examples/mev/target_v2/evaluate.py`. Trace which checks actually run before ranking. The inspected evaluator names `smoke_calm`. Compare its scope with the other available pipeline and adversarial scenarios. What prevents an agent from earning a higher score by evading work the simulator never reaches?

### DST-22 — Cross-chain simulation in the HL-MEV example

**Complete.** [Check whether later work depended on recovery](nanoevolve.md#dst-22--cross-chain-simulation-in-the-hl-mev-example). The two-tick comparison is calculated from source. No trace of the 263 reported violations was found.

Inspect `examples/hl-mev/engine/src/dst/hl_dst.rs`, `examples/hl-mev/engine/src/cross_chain/dst.rs` and `examples/hl-mev/target/evaluate.py`. Determine how events in one simulated system affect another. Identify what is shared across components for reproducibility and which invariants span them. Verify whether the candidate evaluator invokes either harness. Limit the study to test design.

### DST-38 — Slot deadlines and pending work

**Complete.** [Distinguish time left from work finished](nanoevolve.md#dst-38--slot-deadlines-and-pending-work). The two-slot replay is calculated from source. No trace of a scheduling repair was found.

At the Nanoevolve revision above, follow `run_slot_dst` in `examples/mev/engine/src/dst/live_pipeline_dst.rs` into `LiveSlotDriver::advance_to` in `examples/mev/engine/src/landing/live_loop.rs`. How can a verifier distinguish simulated delay, late or skipped work and work actually completed before the deadline? Identify the observation an agent must return to demonstrate a scheduling repair.

## Nanorust

`sources/nanorust` at `e14ead20c838ed6e62a6a0d3bb73130e58c636b8`

https://github.com/nanocodexyz/nanorust

Findings go in `research/dst/nanorust.md`.

### DST-23 — Generated programs, independent comparisons and reduction

**Complete.** [Decide which comparisons must survive reduction](nanorust.md#dst-23--generated-programs-independent-comparisons-and-reduction). The example follows a planted discrepancy in source. No run log or agent handoff was found.

Inspect `AGENTS.md`, `crates/sim-core/src/canary.rs`, `bin/nanorust-sim/src/main.rs`, `bin/nanorust-sim/src/ir/reduce.rs`, `bin/nanorust-sim/sweep.sh` and `.github/workflows/ci.yml`. Trace one generated program across the interpreter, native code and external compiler references. How do optional backends, reduction and canaries change what an agent can claim? Separate deterministic input generation from control of the execution schedule.

The three leads below share the Nanorust revision above. Start at `bin/nanorust-sim/src/main.rs:485–496` and follow `check` in the named files alongside it.

### DST-35 — Shared work across machines

**Complete.** [Decide when another worker can reuse a finished result](nanorust.md#dst-35--shared-work-across-machines). The two histories are calculated from source. No matching run trace or agent handoff was found.

Compare `flightsim.rs:375` and `meetsim.rs:469`. When a build owner disappears, what lets another machine take over without duplicating work that already finished?

### DST-36 — Startup and forwarding

**Complete.** [Distinguish a delayed start from an exit with work pending](nanorust.md#dst-36--startup-and-forwarding). The three histories are calculated from source. No matching run trace or agent handoff was found.

In `nodesim.rs:455`, which observations distinguish a slow startup from a lost request when a process exits during forwarding?

### DST-37 — Cache isolation for concurrent clients

**Complete.** [Check what each reader received and whether the evicted object was in memory](nanorust.md#dst-37--cache-isolation-for-concurrent-clients). The schedules are calculated from source. No matching run trace or agent handoff was found.

In `cas_sim.rs:953` and `swarm.rs:844`, how can a verifier tell that concurrent clients sharing a cache each received the right result after an edit or eviction?

## Reth

`sources/reth` at `1d336e6c29b35a765b8c63960be1855b10689157`

https://github.com/paradigmxyz/reth

Findings go in `research/dst/reth.md`. Use this local snapshot for both items.

### DST-24 — Introducing Shuttle into existing concurrency code

**Complete.** [Check whether the original defect can still occur](reth.md#dst-24--introducing-shuttle-into-existing-concurrency-code). The simulated regression replaces a native condition variable with a channel. No failing schedule was found.

Read `crates/concurrency/src/sync/mod.rs`, `crates/concurrency/src/sync/deterministic.rs`, `crates/tasks/src/lib.rs` and `.github/workflows/unit.yml`. Trace how the `fuzz` feature and `--cfg dst` select the simulated runtime. What can escape through native channels, blocking calls or I/O? Check the advisory CI status and incomplete migration. Extract an adoption sequence for a project that cannot replace its whole runtime.

### DST-25 — Assertions for Bedrock

**Complete.** [Check which observation made a test pass](reth.md#dst-25--assertions-for-bedrock). Bedrock tests its own exit monitor. The pinned sources show Reth examples but no Reth workload using them or verdict for a run.

Read `crates/dst/README.md`, `crates/dst/src/lib.rs` and `Cargo.toml`. Trace an `always!` or `sometimes!` observation through serialization and identify who would turn it into a verdict. Check the behavior with no configured output path, and look for actual consumers. Keep the assertion library, Shuttle scheduling and external Bedrock infrastructure distinct. Record any missing execution evidence.

## Related comparisons

These are separate follow-ups. Use them where they resolve a design question. They need not block synthesis if the relevant evidence is unavailable. Record DST-26 and DST-27 in `research/dst/commonware.md` and the others in `research/dst/comparisons.md`.

### DST-26 — Commonware's experimental StateLens workflow

**Complete.** [Check what the runner inherits at handoff](commonware.md#dst-26--commonwares-experimental-statelens-workflow). The reported controls used hand-written setups. No matching replay logs or verified agent handoff were found.

Start with `research/2026-12-14-commonware.md` §4 and `methods/adversarial-verification.md`. PR 4997 was a draft against `fuzzing`. Its snapshot `69a9aaa00eb42e809b51dc4acbf35709695dfad5` is in `sources/commonware-statelens`. Trace the handoff from an agent-written prefix to independently controlled continuation and replay. What evidence distinguishes setup reached, behavior checked and coverage still valid after repairs? Identify what depends on the simulator and what the controller adds.

https://github.com/commonwarexyz/monorepo/pull/4997

### DST-27 — Commonware's false stall and planted stall

**Complete.** [Check what was still owed when the wait began](commonware.md#dst-27--commonwares-false-stall-and-planted-stall). The planted case survives in source. No original crash input or matching run trace was found.

Read `research/2026-12-14-commonware.md` §3. The reviewed `fuzzing` snapshot in `sources/commonware-stall` is `49e1e2e2c8a5824f9545304de334f215de90f18d`. Its parent `ae28317360911438ba27169bd7f77e208300f9e9` landed PR 6237. Reconstruct the observation race and the control that deliberately withholds an owed delivery. What would let a worker distinguish a faulty progress check from a system failure and demonstrate that a fix retained detection power?

https://github.com/commonwarexyz/monorepo/pull/6237

### DST-28 — TigerBeetle's VOPR as a design reference

**Complete.** [Keep the required fault in place while testing a fresh request](comparisons.md#dst-28--tigerbeetles-vopr-as-a-design-reference). The seed 123 options are calculated from source. The 2023 repair stall is a team report without a matching trace here.

`sources/tigerbeetle` at `7837010de8437bff16dd43953853d638625960f1`

Use `research/2026-12-14-swarm-riding.md` §10 and the VOPR discussion in `sources/tempolang/docs/HILLCLIMB.md`. Compare the original safety and liveness phases with DST-05 and DST-17. Which fault constraints, recovery assumptions and counterexamples transfer? Separate design influence from actual code reuse and evidence of agent use.

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/docs/internals/vopr.md

https://tigerbeetle.com/blog/2023-07-06-simulation-testing-for-liveness/

### DST-29 — Antithesis as an external execution environment

**Complete.** [Check which judge caught the planted defect](comparisons.md#dst-29--antithesis-as-an-external-execution-environment). The report shows 39 distinct run IDs for 46 reported runs. No raw histories or parallel comparison were available.

Compare the published rqlite experiment with DST-14 and DST-15. What does the platform control and what must application authors or agents still supply? The authors report 19 injections over 46 runs, with 11 of 13 inferred properties falsified on deliberately faulty variants. Account for changes to the workload and judge during the campaign. Keep inaccessible platform internals and any benefit from parallel agents explicitly unresolved.

https://antithesis.com/blog/2026/mutation-testing/

### DST-41 — Sharing a ready Bedrock guest

**Complete.** [Fork before dispatch](comparisons.md#dst-41--sharing-a-ready-bedrock-guest) when tests need the same running guest. The missing scheduled command is a prediction from source. No matching run trace was found.

`sources/bedrock` at `1d75d79122a6204efb61cbf1026513e655f38586`, the revision locked by Reth in [DST-25](reth.md#dst-25--assertions-for-bedrock).

https://github.com/oss-garage/bedrock

When can a verifier share one ready guest across agents and replay a failure from a fork? Follow one command through `tests/integration/common.rs`, `crates/bedrock-lab/src/checkpoint.rs:251–320` and `tests/integration/determinism.rs:9–94`. What state and pending inputs survive a fork? What does agreement between sibling branches prove? What extra evidence would show the same failure after rewind, and when must the verifier start from boot?

## Synthesis and guidance

### DST-31 — Compare the implementation studies

**Complete.** [What must a swarm reproduce to judge a repair?](synthesis.md) covers all 33 implementation studies and five related comparisons. Independent repair handoffs are sparsely documented. Gains over solo work remain unmeasured.

In a fresh session after the implementation reviews, write `research/dst/synthesis.md`. Account for the implementation studies, including DST-33 and DST-34, marking any blocked or partial items. Use the [related comparisons](#related-comparisons) where available. Compare teams solving the same problem with different boundaries. Track shared ancestry so several adaptations of VOPR or uses of Commonware do not become independent votes for one design.

For each proposed principle, identify the evidence, the design choice it changes, the cost, a condition under which it fails and a simpler alternative. Preserve disagreements, negative results and cases where an external runtime or narrower evaluator suffices. Separate what makes a simulation reproducible from what makes its verdict trustworthy and actionable by another agent.

### DST-32 — Write guidance for building a project-specific DST framework

Take DST-31 into a separate writing session. Expand or replace the initial guidance in “What should the swarm simulate?” in `methods/adversarial-verification.md`. Keep one authoritative guide in `methods/` and route to it from the agent entrypoint and relevant playbooks. Keep the implementation studies in research.

The guide should let a lead examine a new project, decide whether DST would unlock useful agent work, choose what to simulate or reuse and design the smallest working path from one property through fault exploration, replay, independent judgment and reassignment. Address what agents may change, which checks stay protected, how to show the simulator can catch a known defect, and when more intensive sweeps or real-system confirmation earn their cost. Explain when to stop extending the simulator.

Check transfer against contrasting projects before generalizing. A fresh reader should be able to propose an implementation and defend its limits without knowing a particular team's language, infrastructure or domain. Preserve any remaining unsupported choices as open questions.
