# Tempo

## DST-11 — Applying Commonware to existing actors

**Did the requests actually compete?** Our synthesis is to check queue replacement directly, as Tempo does in `executor/actor/tests/mod.rs:175–257`. To judge priority, run the production actor. Hold the engine's reply until a verifier sees both requests reach the actor. The expected order can occur even if one arrives too late to compete.

**Source review, December 15, 2026.** These fixed cases at `7587e586` predate [the proposed recovery harness](#dst-12--executor-marshal-and-restart-recovery). Paths start at `crates/consensus/src`. No upstream code ran. I found no matching failure trace or agent handoff.

### Which request gets the engine next?

Commonware schedules tasks and supplies a clock and metrics. Tempo replaces engine calls and chain reads to keep production block types, scheduling and convergence logic intact. It starts the real executor and mailbox with a fake engine, substitute marshal (block service) and finality recorder. For later reads to reflect earlier decisions, the fake maintains a block tree and canonical index (`executor/mod.rs:39–49,321–338`, `executor/actor/tests/harness.rs:1–12,590–627,1203–1249`, production `consensus/engine.rs:196–208`).

The opening comment in `arbitration.rs` says only the newest queued request survives. The tests require both replies in either arrival order. In production a build replaces a queued build. Verifications wait separately by round and candidate (`executor/actor.rs:1333–1346,1372–1410`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/consensus/src/executor/actor/tests/arbitration.rs#L1-L115

1. **Hold finalization.** Start at genesis under `deterministic::Runner::default()`. Script two valid `new_payload` replies for block P, first delayed, then immediate. A third call for P fails. Announce and deliver P at height 1. Wait for its digest in the call log, allowing 5,000 attempts with 1 ms sleeps (`executor/actor/tests/harness.rs:55–60,398–429,695–755,1267–1283`).
2. **Submit both.** Request a view 2 build on P, then verification of candidate C on P in view 3. Both replies must still be pending after 50 ms of runner time. The actor can read its mailbox while finalization holds the engine (`executor/actor.rs:519–534,572–575,1729–1745`).
3. **Release P.** After finality work, the build delivers P again before verification probes C. The fake accepts C because it now knows P. The test requires payload calls `[P, P, C]`, acknowledgment, a forkchoice update with build attributes, the expected proposal hash and a valid verdict. A separate test keeps the build result pending while verification proceeds (`executor/actor.rs:1747–1795,2554–2585,2620–2628`, `executor/actor/tests/scheduling.rs:55–102`).

### Can the snapshot authenticate itself?

The distributed key generation harness normally creates a trusted identity newer than the tip. If the certificate predates that identity, `verify_finalized_tip` treats the tip as historical and skips the signature check. The stale state test exercises recovery under this default (`dkg/manager/actor/tests/harness.rs:174–215`, `dkg/manager/actor/tests/mod.rs:620–662`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/consensus/src/startup.rs#L27-L84

Tempo uses Commonware randomness, threshold signatures and storage with substitute header, marshal and epoch services. An explicit startup case trusts the epoch 1 key. It preloads the snapshot's epoch 2 key and presents a tip signed by that key at height 22 (`test_utils.rs:38–94`, `dkg/manager/actor/tests/harness.rs:65–86,277–309`, `dkg/manager/actor/tests/startup.rs:42–55`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/consensus/src/dkg/manager/actor/tests/startup.rs#L352-L431

Initialization checks the tip against the configured or newer stored identity before the actor can recover from the snapshot header at height 19. The test requires “failed verification”, zero execution header reads and no epoch events. Reopening the same simulated partition must show the prior epoch and output or remain empty. A companion case trusts the epoch 2 key, starts the actor and checks the recovered output after stopping. Neither exercises disk crashes or marshal's choice of tip (`dkg/manager/actor/mod.rs:167–235,571–614`, `dkg/manager/actor/state.rs:87–96,521–565`, `consensus/engine.rs:264–285`).

### Proposed priority repair assignment

Let an explorer vary arrival and release times. Pending replies alone cannot establish receipt. Have a verifier record both requests at the actor before release. A separate Tempo test waits for the actor's verification counter in `executor/actor/tests/metrics.rs:140–167`. Delaying verification until the build starts should disqualify the setup. Reversing priority with both present should fail on `[P, C, P]`.

Replay `cargo test --locked -p tempo-consensus --lib a_newer_verification_leaves_a_queued_build_alone` twice with the same revision, toolchain, features, runner and script. Check the test ran and locate the first difference in arrivals, releases, calls or verdicts. Tempo enables `external` on Commonware 2026.11.0 and times probes with `std::time::Instant`. [DST-08](commonware.md#when-work-happens-outside-the-executor) describes pacing at a different revision. Exact timing remains unverified (`executor/actor.rs:82–88,2663–2677`, repository `crates/consensus/Cargo.toml:55`, `Cargo.lock:3575–3578`).

Give one writer the reproduced priority failure. Have the verifier keep the checks fixed and require `[P, P, C]` and both challenge outcomes after integration. CI selects consensus library tests. The same owners cover tests and actor. Passing runs and independent acceptance remain unverified (repository `.github/workflows/test.yml:209–221,247–250`, `.github/CODEOWNERS:16`).

## DST-12 — Executor, marshal and restart recovery

**Which parts of recovery must run for real?** Our synthesis is to keep the production code that decides what has survived. A small test with a prepared gap can check that decision in isolation. If agents need to discover whether normal execution can create the gap, split the events a substitute might combine, such as announcing a result, storing its prerequisites and making progress durable. Use the real component when the substitute would have to reproduce the very decision under investigation.

**Let the project's guarantee determine where the verifier looks.** For acknowledged work that must survive, preserve the last confirmed obligation outside the restart and inspect reopened state before retries. If rebuilding from peers is allowed, specify what may be missing and when recovery must finish. When both guarantees apply, judge each separately. A [checkpoint that preserves time](commonware.md#what-crosses-a-restart) matters for an outstanding deadline. A fresh clock can suffice for independent experiments starting from the same stored data.

### What Tempo's harness can expose

A node can have a signed finalization for block 2 while block 1 is still missing. If marshal takes 2 as the height to resume from, it skips 1 just as the executor needs 1 for startup.

**Author's report.** PR 9917 targeted main and reported 140 failures in 480 restart schedules before the repair and zero afterward. PR 9918 included the same repair. PRs 9917–9920 were open at the December 14 review (Megaswarm `research/2026-12-14-swarm-riding.md:461–473`, `research/2026-12-14-git-history.md:218–233`). I found one relevant regression input but no campaign corpus or per-schedule logs. The counts say nothing about production frequency or agent participation.

https://github.com/tempoxyz/tempo/pull/9917

**Source review, December 15, 2026.** No upstream code was run. Unless marked otherwise, citations use PR 9918 at `5fcb18e8`. Source paths start at `crates/consensus/src` and harness paths at `crates/consensus-dst-harness`.

### Why the first simulator misses this failure

`80ec6669` drove the real executor against a scripted marshal and in-memory engine. `2d2f4454` added epoch boundaries and up to four executor restarts from the contiguous acknowledgments or an older checkpoint. Both stores survive. Announcing a new tip inserts every intervening block into the scripted marshal first. That rules out this race by construction (`80ec6669` at `dst/executor.rs:1–16,238–258`, `2d2f4454` at lines 60–64, 861–870, 1294–1316, 1331–1432).

In the local history `38adc35b` added the repair and a hybrid-store test. Then `e4fc7346` added the Commonware marshal and resolver. `5fcb18e8` only moved test imports. Replaying the regression on the repair's parent would decode **zero commands**. Its decoder consumes the prefix as setup and reads byte 7 as the count (`2d2f4454` at `dst/executor.rs:281–299,369–394`).

https://github.com/tempoxyz/tempo/commit/38adc35b3456bf862a29e0a050be5bd97ff692ba

### The retained 18-byte regression

`4d5253480000000000000000021401bf38ff`

1. **Schedule.** `MRSH\0` selects Commonware's marshal. Seven zero setup bytes give a three-block chain after genesis, an available peer and one pending acknowledgment slot. `02` counts two commands. `14 01` announces height 2 and `bf 38` requests restart. Only the remaining `ff` feeds the deterministic runner's `FuzzRng`. The signed fixtures use a separate seed of 7 (`dst/executor.rs:65–69,299–334,405–429,510–523,561–571`, `dst/executor/marshal.rs:56–94,202–207,519–531,566–569`).
2. **Interrupt.** The test targets the interval after storing 2 and before fetching 1. Marshal decides when to fetch and dispatch. The driver samples processed height, cancels work, stops both actors and reopens the certificate archive and hybrid block store in the same runtime. The engine and simulated peer survive. At most two such restarts run. This leaves disk crashes, voting and transport untested (`dst/executor/marshal.rs:301–342,391–427,648–695`, harness `README.md:160–186`).
3. **Reopen.** With floor 2 and execution at genesis, startup backfill would need a local block 1. A miss can stop the executor. The repair verifies the first certificate and keeps the archived tip. If the tip is in epoch zero and the contiguous local chain from genesis falls short of the first certificate, marshal starts at genesis. Later snapshots may need their anchor and lack earlier verification keys (`executor/actor.rs:487–495,1233–1257,1851–1881`, `alias.rs:199–230,383–397,434–477`).
4. **Judge.** Each publication is checked against dispatch and the canonical hash immediately, before catch-up can mask an early report. The driver reannounces 2, restores normal responses and announces 3. It allows five simulated seconds for the processed cursor, execution head, finality and last report to reach 3. It checks consecutive canonical deliveries and increasing reports within each lifetime (`dst/executor/marshal.rs:141–173,465–516,691–695,724–764`).

The test requires one restart, one prefix repair, four deliveries including genesis, zero violations and identical reports on replay. The repair count confirms a gap. It cannot distinguish a missing parent alone from both bodies missing (`storage/hybrid/test/mod.rs:104–126`).

https://github.com/tempoxyz/tempo/blob/5fcb18e822f4a370a3df29b793b3220d47eb9324/crates/consensus-dst-harness/src/tests.rs#L279-L305

### What a passing replay leaves open

**Production startup.** Consensus and follow call `alias::marshal::init`. It checks the archive range and combines the selected floor with marshal's recovered cursor. Consensus passes the higher height to the executor and distributed key generation manager. The harness calls the shared `needs_genesis_repair` but selects its own start in `Pair::start`. Removing the production call alone could leave this test green (`alias.rs:173–181,207–231,255–288,307–365`, `consensus/engine.rs:160–208,264–277`, `follow/engine.rs:115–136`, `dst/executor/marshal.rs:339–366,391–401`).

**Lost progress.** The old cursor contributes to a backlog count. Restart replaces the comparison baseline with the recovered cursor. Only a later delivery command compares against that baseline. This input has none. Catch-up could hide a rollback. Whether any occurred in production is unknown. At PR 9920, announcements pass through a deferred adapter and both gaps remain (`dst/executor/marshal.rs:648–658,681–717`, `c4e6bd50` at lines 426–450, 543–551, 800–869, 937–958).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus/src/dst/executor/marshal.rs#L800-L869

**Which height counts?** In the PR 9919 work, `220f9b58` lets the fake engine accept a forkchoice update for a canonical ancestor while keeping its markers. A scripted test with first command `bf 4a` expects head 6, last report 4 and finalized marker 0 after restart. Acknowledgment requires accepted finality and the matching durable block. Startup reads the engine marker. With Commonware's marshal the final check still requires that marker to reach the tip (`220f9b58` at `executor/harness.rs:701–713,766–783`, `executor/actor.rs:377–410`, `dst/executor.rs:830–858`, `dst/executor/marshal.rs:507–515,757–763`).

https://github.com/tempoxyz/tempo/blob/220f9b5859bf74f02090004d5828613ca43a5513/crates/consensus-dst-harness/src/tests.rs#L365-L390

### Hand off one failure

**Available checks.** The hybrid-store test suffices for the gap predicate alone. It covers missing blocks, a later epoch and a complete prefix split across stores. The proposed Rust CI job runs the harness separately to avoid wall-clock pacing. Its random tests generate bytes without forcing the marshal prefix. Production code and simulation checks share consensus reviewers. I found no evidence of a protected judge or agent assignments (`storage/hybrid/test/mod.rs:104–132`, harness `README.md:3–19`, `src/tests.rs:6–48`, repository `.github/workflows/test.yml:209–221,251–254`, `.github/CODEOWNERS:1–17`).

**Proposed division of work.** Where fetch order matters, give searchers disjoint scheduler suffixes under the fixed two commands. Keep cases that reach the gap. Save revision, lockfile, toolchain and raw bytes. Replay twice with `cargo run --locked --release -p tempo-consensus-dst-harness --features dst -- restart.bin`. Violations give a failing exit code. Compare the full reports and audit digests on unchanged code. Several errors share `EXEC-MARSHAL` and return an empty digest, so preserve details and operation counts too (`dst/executor.rs:121–124,315–360`, harness `README.md:194–202`, `src/main.rs:10–25`).

Give the implementer the smallest reproducing case. Have an independent reviewer hold the harness fixed and confirm that the same commands reach the gap. To accept the production repair, require the old floor choice to fail and the repair to pass through production initialization. Until then, limit the claim to the shared predicate and simulated startup. Confirm disk durability separately with a real storage restart.

## DST-13 — Four validators in the proposed harness

**Which peers must keep running?** Our synthesis is to stop new work at the target but keep sending recovery messages until the last participant catches up or times out. Inject a known message to check one receiver. [DST-12](#dst-12--executor-marshal-and-restart-recovery) already supplies signed certificates from a fixed chain. Run four voting engines with separate stores to discover whether three can advance during isolation and still produce the signal the fourth needs.

**Source review, December 15, 2026.** PR 9920 was open at the December 14 review. I decoded the partition test at `c4e6bd50` without running upstream code. I found no matching run trace or agent handoff. Paths start at `crates/consensus/src`, with `cluster.rs` and `cluster/` under `dst/executor/marshal/`. Harness paths start at `crates/consensus-dst-harness`.

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus-dst-harness/README.md#L245-L287

### Did a later vote rescue validator 1?

The retained input is 27 bytes, shown in hex.

`534d504c00000000000005010533010404043001636f6e74726f6c`

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus-dst-harness/src/tests.rs#L464-L513

1. **Isolate.** `SMPL\0` selects the cluster. The next eight bytes specify two epochs of six heights and five commands. In decimal, `51 1` cuts validator 1's six directed links, `4 4 4` requests three 100 ms sleeps and `48 1` restores them. Only the trailing `control` seeds Commonware's scheduling. The driver decodes all commands but runs at most 20. A separate seed of 7 supplies the initial threshold key (`dst/executor.rs:68–89,342–375,468–489,589–593,622–627`, `cluster.rs:90–105,223–255,467–475,493–519,584–613`).
2. **Keep voting.** Each validator runs Simplex with threshold signatures, a resolver, marshal, executor and Tempo's distributed key generation (DKG) manager. DKG supplies dealer logs and boundary outputs. When a validator enters epoch 2 after height 11, the application bridge stops proposing blocks. The validator still votes to skip rounds. If validator 1 sees a later epoch on its backup vote channel while in epoch zero, the driver suggests that marshal fetch the height 5 certificate from the sender (`cluster.rs:169–206,283–332,346–381,412–427`, `cluster/application.rs:83–130,155–191`).
3. **Judge.** Reports must agree at shared heights. Marshal's processed height cannot regress between samples or outrun persistence or accepted finality. After healing, the driver budgets 5.32 simulated seconds for all four to process height 11 and enter epoch 2. Execution heads, finalized blocks, last reports and signing polynomials must agree. A failed ceremony can leave everyone agreeing on the old output (`cluster.rs:76–78,561–580,670–677,683–711,725–810`, `dkg/manager/actor/mod.rs:1338–1344,1380–1404`).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus/src/dst/executor/marshal/cluster.rs#L382-L411

**What the test misses.** It requires 12 link changes, a cursor sample before the final recovery period and `boundary_hints > 0`. The shared counter records calls to marshal from any validator at either boundary. It cannot show whether validator 1 fetched anything because of a hint.

The driver implements its own hint. Removing the call in the production epoch manager could leave this test green (`cluster.rs:265–269,394–411`, `consensus/engine.rs:501–517`, `epoch/manager/actor.rs:209–249`).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus/src/epoch/manager/actor.rs#L495-L532

**A separate journal test** requires identical reports on replay and at least four changes of signing polynomial across validators. It restarts only validator 0's Simplex engine twice, reusing its journal with a fresh adapter. Marshal, DKG, execution and storage stay live. A shared witness permits duplicates but rejects a signer finalizing and nullifying the same round across restarts (`cluster.rs:137–186,506,530–544,686–696`, `cluster/observer.rs:26–39,55–122`, harness `src/tests.rs:484–502`).

### Proposed handoff for a stalled validator

Let an explorer vary isolation time and save the smallest failure as raw bytes. Pin revision, lockfile and toolchain. Have a verifier replay twice with `cargo run --locked -p tempo-consensus-dst-harness --features dst -- partition.bin`. Compare reports and audit digests. A catch-up timeout returns `EXEC-SIMPLEX` and an empty digest, so keep the details and operation counts. The proposed CI job runs the tests separately, including the extra hint and link assertions (`dst/executor.rs:124–128,378–424`, harness `src/main.rs:10–25`, repository `.github/workflows/test.yml:209–214,251–254`).

Trace validator 1's missing boundary, sender, hint, fetch, delivery and epoch entry. If replay diverges, find the first changed event. Then withhold only its hints for that boundary after counting attempts. If it still catches up, look for another recovery path.

Before assigning a repair to the production epoch manager, reproduce the stall through that actor. Give one writer the failing input and trace. Have the verifier preserve the checks, repeat the case and control after integration and confirm that withholding the final delivery still fails the progress check.

The harness uses empty blocks, in-memory execution, fixed membership and simulated links. Test transaction execution, proposal estimation, membership changes, real transport and whole-node recovery separately.

## DST-14 — Antithesis and Reth state-root checks

**When would a hosted run earn its cost?** Our synthesis is to give one agent a fixed local case first. Does deleting a value produce the expected state root and a proof that the value is absent? If the answer depends on a read racing a database save, keep the real workers and storage. Try an external scheduler when the local runner cannot vary that timing and a reviewer can recover the order, request and verdict. The project still has to generate the disputed state and specify the right answer.

**Static review, December 15, 2026.** This example follows Tempo's pre-series source. No upstream code ran. Under `contrib/antithesis`, server files are in `reth-state-root/src`, drivers in `trie-shapes/src` and commands in its `bin/reth-state-root-commands`.

https://github.com/tempoxyz/tempo/tree/7587e586b0bd22341b9ef7b1409e34cca6d210d3/contrib/antithesis

### Did the reader actually check block 5?

1. **Generate.** Random keys rarely form deep branches. Tempo's driver uses `AntithesisRng` to generate groups with shared hash prefixes and revisit them. Suppose block 4 sets two such storage slots and block 5 clears them, with no further writes to either slot. The server mixes queued writes, random padding and prewarm hints, then syncs the operations to `blocks.jsonl` before production (driver `lib.rs:1–21,208–224,281–305`, `harness.rs:242–272`, server `main.rs:353–383`, `input.rs:29–73`, `journal.rs:51–62`).
2. **Judge the write.** Zero removes the slot from the model but leaves it on the list to check. Alloy's `HashBuilder` rebuilds the expected root from sorted maps. Reth's sparse trie task must match it. A mismatch reports an SDK assertion and returns a local error. The same model supplies the execution output and hashed updates, so a shared mistake translating writes can escape. No transactions execute here (`model.rs:34–74,158–249`, `main.rs:11–20,404–425`, `engine.rs:317–330,365–436`).
3. **Separate two heights.** With defaults and no earlier flush, the first save starts just before building block 7. The head of 6 exceeds the threshold of 5. A two-block lag leaves block data saved through 6 and state through 4. On acknowledgment the server replays model updates through 6, checks both heights and reads back even deleted slots through the combined view of memory and disk. It checks full hashed tables, root and stored trie nodes once the heights agree (`engine.rs:218–289`, `persistence.rs:19–36`, `main.rs:113–127,341–355,546–634`).
4. **Race the read.** After that acknowledgment, suppose a driver asks for the cleared slots at block 5. Proof reads can overlap a flush. Block 5 lies between the two heights, so “Proof served from masked blocks” evaluates true **before** the server consults the provider. A pause here could let persistence advance. The label alone establishes neither the actual source nor a returned proof (`main.rs:148–156,479–508`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/contrib/antithesis/reth-state-root/src/main.rs#L481-L542

**Two outcomes.** The command verifies returned proofs and proofs reconstructed from the execution witness against the model root for block 5. A mismatch fails the command. If the provider hits a specific known error anchoring the overlay, the server logs `proof_overlay_gap` and rejects the request. The proof driver can then exit successfully without checking it. Whether this timing triggers that error is unknown (commands `check.rs:14–30,60–103`, `main.rs:35–82`).

**A different sample can pass.** `eventually_persisted` asks for a flush, a tip check and eight proof requests at randomly selected blocks. It discards a false completion flag. `finally_recovered` retries incomplete checks within a 600-second retry window. A fresh sample can omit block 5. Neither command forces a restart (driver `harness.rs:32–36,274–318`, commands `main.rs:84–110`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/contrib/antithesis/trie-shapes/src/bin/reth-state-root-commands/main.rs#L35-L110

### What the host can add

**Intended launch.** Tempo delegates command timing and faults to Antithesis. Commands use a local Unix socket. The Dockerfile instruments the server alone for coverage and thread pauses. Tempo recommends `--fault-tolerance legacy`, allowing network faults and thread pauses but excluding container kills (driver `harness.rs:1–7,201–231`, `reth-state-root/Dockerfile:37–67`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/contrib/antithesis/README.md#L14-L39

**Publication.** The workflow is configured to publish two images. It pins the workload by digest in the configuration image and records both digests. There is no campaign step. I found no matching publication record, hosted trace or agent handoff in this snapshot.

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/.github/workflows/antithesis-reth-state-root.yml#L70-L120

**For recovery alone, reopen an active round locally.** The server recomputes roots from journaled updates through Reth's recovered `Finish` height, compares each with its header and checks persisted state at a nonzero head. Later block requests reuse journaled operations above it. Preserve the last acknowledged heights separately to detect rollback before replay hides it. Reopening draws a fresh round ID, so repeat the proof request with the new ID after matching the block and root (`engine.rs:125–164`, `main.rs:265–302,353–360,481–484`).

**Reth comparison.** Tempo locks Reth at `5895e5ed`, absent from the comparison clone (Tempo `Cargo.lock:10483–10485`). At `1d336e6c`, [Shuttle](reth.md#dst-24--introducing-shuttle-into-existing-concurrency-code) controls adapted primitives in fixed order and excludes OS I/O. Reth's [Bedrock macros](README.md#dst-25--assertions-for-bedrock) record observations when configured. False observations alone leave execution running. Neither supplies this read check.

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/dst/README.md#L12-L20

### Proposed handoff

Tempo checks which trie shapes the model actually reached. It bounds each default round at 64 blocks and resets the database after retirement. I found no retained failing case or planted defect for the proof check (driver `shape.rs:44–73,112–118`, server `main.rs:113–127,175–198,417–425`).

Have a verifier freeze the model and proof checks. First require a valid answer to pass and a substituted block 4 proof for the same slots to fail against block 5. Ask the explorer whether a flush between classification and provider access changes the answer.

Capture both image digests, revision, config, active data and journal before round cleanup. Return the host replay reference if available, fault settings, pause and save order, exact requests, responses, roots and first failing assertion. The journal omits proof requests and scheduling (`journal.rs:65–88`, `lifecycle.rs:65–92`).

Have the verifier replay on the same build. If the order differs, find the first changed event. A rejected request leaves proof correctness open. Give one writer the smallest confirmed failure. Retain it and have the verifier repeat the original read and the stale proof challenge on the integrated revision.

## DST-15 — Antithesis and multi-node zones

**Can one request make another look complete?** Our synthesis is to let the verifier match each confirmation to its outcome across processes. Before a hosted run, interrupt the process that records confirmations. Can an earlier payment now satisfy a later request?

**Source review, December 15, 2026.** At Tempo's pre-series revision `7587e586`, workload Rust paths start at `xtask/zones-antithesis/src`, deployment paths at `contrib/antithesis/zones`. No upstream code ran.

### Two withdrawals, one payment

**For queue progress alone, use the fixed restart.** Tempo's local test stops the withdrawal processor, requests 500,000 units and checks that the portal queue's tail exceeds its head. It restarts sequencer tasks and waits for the head to reach the old tail. Identifying the payment requires another observation.

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/zones/node/tests/it/restart_e2e.rs#L177-L262

1. **Generate.** After `first_seed` funds eight accounts, suppose two `parallel_driver_withdraw` processes pick the same recipient and 500,000 units each. They lease different funded senders and call the zone outbox. The sequencer submits a hash chain to the base chain (L1). A separate processor supplies the withdrawal data for payment (`main.rs:60–64,215–241,452–478,505–523,917–939`, repository `crates/zones/sequencer/src/withdrawals.rs:1–20`).
2. **Record A then B.** On a successful receipt each driver appends transaction hash, block number, sender, recipient and amount under a file lock. Other processes can read `/state/ledger.jsonl` on the workload volume even if a driver stops during its subsequent 90-second payment poll. That poll feeds `assert_sometimes!` (`main.rs:78–85,524–549,878–898`, `ledger.rs:88–101,154–175`, `docker-compose.yaml:166–181`).
3. **During faults.** `anytime_consistency` samples up to 16 settled transfers and withdrawals. It checks zone receipt status and height, skipping failed calls. Neither establishes L1 payment (`checks.rs:21–24,85–146,162–179`).
4. **After faults.** `eventually_settled` counts successful portal `WithdrawalProcessed` events from genesis by **recipient and amount**, consuming one per recorded withdrawal. Nodes must agree on the hash at the highest observed tip and reach every recorded zone transaction's height. The SDK assertions use the last complete poll in a 300-second retry window. If none completed, the command returns an error. `finally_ledger` repeats settlement and compares one zone node's balances with its transfer logs (`checks.rs:199–283,297–324,432–458`, `main.rs:1071–1089`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/xtask/zones-antithesis/src/checks.rs#L338-L407

**Prediction.** If the last complete poll at timeout sees only A paid, the assertion reports B missing. Interrupt A's driver between receipt and append. Now B alone consumes A's payment and the withdrawal assertion passes. Tempo's tests for torn lines and record round trips leave this pairing unchecked (`ledger.rs:222–293`).

### Challenge the check before scheduling faults

**Proposed local control.** Have the verifier retain both receipts independently. Derive each `senderTag` from sender, transaction hash and `WithdrawalRequested` fallback nonce. The portal emits that tag on payment. Accept two matching full payments. Require the interrupted case to flag B. Tempo's separate latency tracker uses tags but measures only the first installment and forgets pending requests on restart (repository `crates/zones/checker/src/latency.rs:23–37,51–78`, `crates/zones/contracts/src/runtime/tempo/ZonePortal.sol:1736–1746,1767–1781`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/contracts/src/zones/zone_portal.rs#L819-L852

**What hosting adds.** Local Compose starts three sequencers with two required for settlement, an RPC follower and one development L1 without consensus. Once the follower reaches height 5, the workload waits for commands. Tempo expects Antithesis to steer SDK choices, schedule commands and use coverage to explore faults. Nodes and provisioning tools carry instrumentation for thread pauses. The workload commands lack it. The local setup supplies no such pauses or schedule replay (`docker-compose.yaml:1–10,45–61`, `scripts/workload.sh:7–20`, `README.md:6–9,38–67`, `Dockerfile:1–3,45–78`, `main.rs:1091–1121`).

The image publication workflow pins node and workload digests in a tagged configuration image. It schedules no campaign. I found no matching hosted trace or agent handoff.

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/.github/workflows/antithesis-zones.yml#L86-L140

**Proposed handoff.** Have an explorer vary a node pause during settlement and return the host replay reference if available, exact images and configuration, command choices, pause and recovery order, raw ledger, receipts, portal events, poll heights and first failing assertion. The ledger alone cannot replay that order. Have the verifier replay on the same build and investigate the first divergence. Assign a recovery fix to one writer only if complete observations confirm the missing payment after healing. Have the verifier retain the case and repeat both controls after integration.
