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
