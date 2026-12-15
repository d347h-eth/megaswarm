# Tempo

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
