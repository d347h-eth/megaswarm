# Tempoflare

## DST-17 — Simulated Cloudflare host

**When should the swarm simulate a host?** Our synthesis is to start with one interruption. If a local commit can survive while the host loses an outgoing write, suppress that write and inspect what the application claims. Add a seeded host when retries, late wakeups and reordered replies can change that decision. Keep the application's real retry and completion logic. Model only the host behavior that can change what it observes.

**What would prove completion?** Give one explorer a lost write and another a successful write hidden from readers. Both can produce the same initial miss. Have the verifier record the local claim, what the host ran and what a client could read for the same key. If the project promises immediate readability, check at the claim. A later successful retry can erase the evidence.

### What Tempoflare modeled

Static review, December 15, 2026. No upstream code ran. Bare `.tl` filenames are under `src-tl/cf/`.

https://github.com/gakonst/tempoflare/tree/acbcd49d930def407e5e31c7b3da532532581d2a

Tempoflare specifies one event per transaction. Rollback discards writes and actions. After commit the host can lose actions, so the core must recover pending work from stored pages on a later tick and tolerate repeated answers. The team deliberately models lag in its R2 object store to avoid relying on immediate visibility (`README.md:167–185`).

The build substitutes a simulated host behind the event and page interface. It links a **toy follower** that archives generated blocks, leaving the production follower and JavaScript Worker outside the run. Fetches can disappear or return errors. Fetch and blob replies can repeat or arrive out of order (`abi.tl:7–27`, `src-tl/tests/cf_dst.files:1`, `dst.tl:87–102`, `sim.tl:575–603,623–668,718–730`).

### Can the toy claim an archive that never happened?

I calculated the following choices from the SplitMix64 stream for `cf_dst seed 4406 5`. This seed lies outside the reported campaign. The expected failure depends on the build reaching these steps.

1. **Wake.** The scheduler picks among due alarms, replies and RPCs, advancing virtual time when none are ready. Here RPCs are off. The initial tick requests block 1 of 23 with a window of one. Its answer is due at 88,588,909 ns, before the next alarm at 290 ms (`sim.tl:149–179,575–587,623–668,732–739,914–1024`, `dst.tl:491–547`, `toy.tl:237–253`).
2. **Commit.** On that answer, canary 5 writes archive position `a=1` alongside height and hash. It calls `pg_sync` and emits a blob write followed by a fetch for block 2. A crash before commit or a missing `pg_sync` would discard the writes and suppress both actions. Here the pages commit. Draw 32 gives 39,660, below the crash threshold of 78,295 per million. Draw 33 selects zero of two actions to run before the crash (`dst.tl:210–225`, `toy.tl:298–382`, `sim.tl:765–857`).
3. **Judge.** The archive position is within the new height, so the commit check allows it. After the crash, `cs_settled` finds no blob for block 1. Expect `result=fail 4` with `archived=0`. That field reports the verifier's last confirmed position. The toy already claims one (`dst.tl:364–454,593,631–657`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/src-tl/cf/sim.tl#L811-L858

**Control.** Without the canary the toy leaves the archive pending. The next event after a crash reinitializes the core. If no alarm remains, the simulator schedules one a second ahead plus jitter. A tick requests the next missing blob. A miss causes another write. Only matching bytes advance the archive (`abi.tl:40`, `sim.tl:589–603,743–755,861–868`, `toy.tl:237–253,399–432,481–523`).

**Blind spot.** A simulated write stores bytes immediately. A blob read sees them only if the visibility delay has elapsed when the answer arrives. Rewriting identical bytes preserves that visibility time. The archive check reads stored bytes directly. On a run with lag, canary 5 can pass that check while a reader would still miss (`sim.tl:670–715,889–911`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/src-tl/cf/dst.tl#L364-L454

### What did the campaign qualify?

The driver checks the toy's newly committed block bytes, monotonic height, running hash and archive progress. It compares `tf_status` replies with committed pages. The reference precomputes the chain in order but shares the toy's hash function. A shared hash bug could pass (`dst.tl:339–361,393–486,537–548`, `toy.tl:80–89,274–282`).

If unfinished at 20 virtual seconds, the driver stops injecting crashes, losses, errors and drops. Delays, duplicates and lag remain. It allows 60 more seconds to reach and archive the target with the expected hash. Exhausting two million loop iterations can give the same failure 7 as missing that deadline (`dst.tl:42–45,533–535,558–588`, `sim.tl:1048–1056`).

**Reported results.** Seeds 1–1,000 passed in about 0.9–1.3 seconds across 374,549 steps and 19,649 simulated crashes. Removing the block order check failed 997 seeds, keeping height in memory 921, omitting sync 1,000, relying on immediate visibility 783 and claiming the archive early 373.

**Limit.** The report attributes 7,725 misses to visibility lag. The counter also increments when a write never ran. Either cause can trip canary 4, which halts on an absent blob. Require evidence of the write before attributing a failure to lag (`sim.tl:889–897`, `toy.tl:412–432`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/README.md#L625-L635

**Gate.** `tests/cf/run.sh` compares interface constants, checks determinism diagnostics, sweeps consecutive seeds and replays 1, 8 and 124 by default. Each canary must fail somewhere and its first failing seed must fail alone. Any failure code suffices, even simulator capacity exhaustion (10). The script deletes its temporary logs. The team directs changes to main after tests pass. The driver's `swarm` is a loop over seeds. I found no per-seed trace, independent approval rule for checker edits or agent assignment from these runs (`README.md:39–50`, `tests/cf/run.sh:22–27,33–87`, `dst.tl:564–566,740–781`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/tests/cf/run.sh#L88-L120

### What should the verifier request?

**Proposed handoff.** Keep the revision, TempoLang submodule (`b534ce3d375c576fd8757ce16e614f3b70d1d10b`), compiler and binary hashes, seed, canary and first violation. Compare `cf_dst seed 4406 0` with the planted case. `cf_dst replay 4406 5` succeeds if two runs agree on steps, verdict and a hash of event and executed action kinds and lengths. The hash omits times and bytes. Record those separately and resolve the first divergence before assigning a repair (`sim.tl:773–777,831–833`, `dst.tl:783–807`).

Have the verifier retain the case and assertions. Require the same lost write, the premature claim and failure 4 before crediting detection. Give a writer only a reproduced defect in the target implementation. Recheck that recovery succeeds after repair and the canary still fails.

**Where to stop.** A second host takes work to keep in sync. The Worker starts blob writes asynchronously and can defer excess fetches that the simulator drops (`host/worker.js:845–890`, `sim.tl:628–645`). For a claim about that scheduling, observe dispatch, completion and readback on the actual host. Tempoflare reports recovery to block 30 after restarting local `workerd`. The optional `E2E=1` gate selects the compiled toy and skips rollback probes available with the hand-written toy. Neither establishes deployed behavior (`scripts/test.sh:41,48,70`, `tests/cf/e2e.mjs:133–149,216–234`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/README.md#L598-L624

## DST-19 — Recorded inputs plus simulated adversity

**What should stay fixed?** Our synthesis is to start with a direct comparison on recorded inputs when checking a port's calculations. If recovery can change the next request, hold the expected result fixed and let production code choose how to batch and retry. The recording must cover the requests those choices generate. If the service can change its answer between attempts, model that change or observe it live.

**Did the fault reach the intended work?** Ask the explorer which operation each fault interrupted. A restart can combine several pending writes into one, eliminating later opportunities to interrupt them.

### One recording, three comparisons

Static review, December 15, 2026. I inspected the saved data and traced the code without running it. Bare test filenames below are under `tests/cf/`. The planner is `src-tl/cf/plan.tl`.

**Reference.** Tempoflare requires its WebAssembly follower to match the x86 follower on blocks 51,774,052–51,774,056. I matched all five heights, hashes and transaction counts across the saved responses, input vectors and x86 output. The five raw block responses also match the vectors. The x86 output reports 12 transactions, `all_ok=5` and `fin_ok=5`. I counted 77 records in `calls.jsonl.gz`, including 44 proof requests. The fixture guide lists 79 calls (`fixtures/README.md:3–14,25–35`).

https://github.com/gakonst/tempoflare/tree/acbcd49d930def407e5e31c7b3da532532581d2a/tests/cf/fixtures/mainnet-51774052-5

1. **Follower alone.** `x86_replay.sh` first feeds the vectors directly to the WebAssembly follower with `--lines`, bypassing request planning. Both targets share follower source, so a common logic error can survive (`README.md:303–314`, `src-tl/cf/step.tl:57–79,95–111`, `replay.mjs:244–264`).
2. **Plain.** The simulated host delivers replies in order and jumps its clock to the next alarm when idle. It matches calls by method and parameters and can assemble a subset of recorded proof entries. It replaces the recorded finalized height of 51,774,409 (call 7) with 51,774,056. After learning that limit, the planner can fetch all five blocks, gather proofs and commit one window (`replay.mjs:68–128,381–403`, `plan.tl:1285–1344,1898–1927,2191–2222,2342–2389`).
3. **Rollback prediction.** At seed 1, `--scenario narrow-rollback` targets calls 1, 3, 4 and 6 to `pg_sync`. Three simulated oversized replies cut the window limit from eight blocks to one. The first sync traps on block 51,774,052. The host discards pending writes, logs and actions, then boots over unchanged pages. The limit resets to eight. The host has already sent all three oversized replies. If all five blocks now import together, sync 2 finishes the work. **Only one of four planned rollbacks would occur** (`replay.mjs:192–208,280–308,341–342,356–371`, `plan.tl:39,2295–2338,2357–2375,2479–2488`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/src-tl/cf/plan.tl#L2342-L2375

### What qualifies a failure for repair?

**Judge.** Each expected `blk` line must appear once by height, matching through the verdicts. Order and timing are ignored. The simulated host keeps logs from successful steps. A second line for 51,774,052 would fail even with correct final counters. After three extra ticks the judge checks the last available `tf_status` for height, hash, last line, five successes, five finalizations, zero bad blocks and 12 transactions. Missing answers, unexpected traps, batches over 100 calls and reaching 20,000 steps also fail the run (`replay.mjs:219–242,312–332,356–379`).

The judge reports injected rollbacks without requiring the planned count. A separate test corrupts a certificate on the state core and requires the specific bad block and at least two restarts (`replay.mjs:432`, `bad_ring.sh:10–21`, `bad_ring_check.mjs:7–16`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/tests/cf/replay.mjs#L381-L427

**Gate.** After named cases and individual interruptions, the default script adds 16 seeds combining lost or duplicate replies, shuffled delivery, restarts and other faults. Alternate runs narrow the window, a detail the failure label omits. To replay the first alone, use `--scenario all --seed 1001 --narrow 3`. I found no saved WebAssembly result for this window or record of an agent acting on it (`scripts/test.sh:49–51`, `x86_replay.sh:9–19`, `replay.mjs:271–285,334–354,387–399`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/tests/cf/replay.mjs#L451-L482

**Proposed handoff.** Have a verifier keep the recording, reference and judge. Save the revision, compiler and module hashes, Node version, scenario, flags and seed. Replay unchanged and compare requests, deliveries and syncs up to the first difference. Resolve missing answers or missed injections before giving a writer the failing block, expected result and plain run. Have the verifier recheck the interruption and both outcomes after repair.

**Real host.** Carry the inputs and expected block results into a Worker running the same core. The simulation uses maps and virtual time. Observe actual batch splitting, SQLite rollback and status after reopening, and measure elapsed time there. Keep an uninterrupted run too. The team reports that restarting every 60 blocks in a separate live test hid memory exhaustion after 100–150 blocks (`host/worker.js:517–555,882–929`, `follow_replay.sh:23–25`).

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/README.md#L917-L925
