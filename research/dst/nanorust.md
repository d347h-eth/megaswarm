# Nanorust

## DST-23 — Generated programs, independent comparisons and reduction

**Which comparisons does the swarm need?** Before assigning test generation, have the verifier name the operation, the implementations that must run it and the result each must report. For a compiler change, a working binary tells you little if another compiler supplied the function under review. Require evidence that the candidate handled that function and the program called it. Mark missing comparisons as open.

**Our synthesis.** Use one fixture for a known rule. Nanorust checks that constant folding replaces `40 + 2` with `42` in `tests/ui/middle-end/fold/add-constants.nir:1–14`. When agents need to discover which combinations of operations change runtime behavior, generate programs and budget for multiple builds of each. If the same program fails only under a particular thread order, consider [controlling task execution](commonware.md#what-repeats).

Static review, December 15, 2026. Paths below are relative to `bin/nanorust-sim/src/` unless rooted at the project level. I found no saved run or agent handoff for this example and ran no upstream code.

https://github.com/nanocodexyz/nanorust/tree/e14ead20c838ed6e62a6a0d3bb73130e58c636b8

### One program, up to three observations

Nanorust defines correctness against rustc with LLVM by output, exit status and panics. Its design describes running each generated input every available way (`AGENTS.md:3–7,18–21`, `docs/DESIGN.md:54–58`). The first program in `--check front` shows what that can mean for a single source file.

1. **Reference.** Start at seed 0, the first seed in the sweep. The generator appends a probe that adds 250 to 9 as an unsigned eight-bit integer. With overflow checks enabled, the program built by rustc should panic if the probe runs. The harness records stdout, exit code, panic location and message. If rustc rejects the source, the harness counts it as unsupported and ends this comparison (`front.rs:719–744,900–905,980,1393–1402,1514–1550`).
2. **Native execution.** When the Nanorust plugin is available, rustc builds the same source with function bodies supplied by Nanorust's front end. The harness records refusals and requires a body count in the build log. Even zero satisfies that check. A difference from the reference produces `FrontSpliceDiffers` and ends the check before interpretation (`front.rs:1413–1563`).
3. **Interpretation.** If reached, Nanorust builds its own intermediate representation (IR) with a clock fixed at zero. Some unsupported constructs end the comparison early. Otherwise the interpreter runs `crate::run` with a host modeling output and panics. A disagreement with rustc produces `FrontDiffers`. Both Nanorust paths can share a lowering mistake. The rustc result gives an independent check on that step (`front.rs:994–1037,1567–1618`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/front.rs#L1514-L1618

**Planted discrepancy.** With `--seed 0 --check front --canary front-overflow-unchecked`, Nanorust lowers addition without the overflow check. For the probe, the wrapped value is 3. The plugin also receives the canary. Which comparison catches it depends on reaching the probe and which path compiled it. An earlier panic can preempt it. This is a prediction from code (`crates/sim-core/src/canary.rs:414,621`, `crates/rustc_codegen_nanorust/src/front.rs:27–41,91–115`, `crates/interp/src/lib.rs:408–412,451–464`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/crates/front/src/lower.rs#L5792-L5821

**Check the reason.** The canary runner tries up to eight front seeds without reduction. It counts a failing process with a violation for the designated check as a catch. A different failure in that check also qualifies. Require a clean run without the canary and the expected discrepancy with it (`main.rs:33–36,556–565,817–869`).

### What must survive reduction?

The front check returns its source (`front.rs:984–992`). Two other checks generate different inputs from the same seed (`main.rs:470–479,751–758`). Their reducers preserve different evidence.

- **Whole Rust program.** `rust` checks that generating the program twice gives identical results. It compares unoptimized LLVM with optimized LLVM and available backends on status, stdout and normalized stderr. Plugin and cross-target availability change the list. Unsupported cases can be skipped. Although `AGENTS.md:20` names Forge, the configuration list has no Forge entry. A reduced mismatch must still disagree with the reference under the same configuration. An output difference could become an exit difference (`programs.rs:129–188,191–301`, `toolchain.rs:137–141,167–181,197–242,393–406`).
- **Generated IR.** `native` takes three calls per export. It compares interpreter results with distinct native objects on x86-64 and, when available, AArch64 under QEMU. Partial runs can report `ok`. The reducer can delete calls and instructions while preserving a mismatch class that names only the function. Arguments, target, optimization and differing values can change (`ir/check.rs:11–12,65–75,233–250,262–369,796–842`, `ir/native.rs:19–39,110–140`, `ir/reduce.rs:97–132,492–520`).

**Keep the calls.** For generated IR, the native failure reproducer includes the ordered calls and arguments. The IR file from `--emit` contains only the module. Replaying such a file with `--nir` can succeed with zero calls compared. Check the call list and count before crediting agreement (`main.rs:746–758`, `ir/check.rs:345–403,845–869`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/ir/check.rs#L345-L403

**What does the reducer's own test establish?** For a selected expression, the Rust test requires the text to survive in at most 12 statements. One canary returns the original program unchanged. This checks that shrinking works for that marker. Preserving a particular compiler disagreement still needs a replay (`programs.rs:13–14,453–486`, `rust/reduce.rs:19–45`).

### One bounded assignment

Nanorust directs agents to take separate write scopes and keep `scripts/check` passing. It asks for a canary with each new invariant. I found no separate approval rule for changing the judge (`AGENTS.md:18–38`). The default sweep budgets 200 seeds for IR, 100 for native, 10 for whole Rust programs and 30 for front. It disables native reduction during the sweep. CI builds the workspace and invokes the script (`scripts/check:4–10`, `.github/workflows/ci.yml:53–73`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/sweep.sh#L4-L27

**What repeats?** The seed determines the generated input. The runner uses real threads, processes and elapsed time. Comparing object bytes from one and four threads samples executions without fixing their order (`main.rs:615–649`, `toolchain.rs:457–477`, `front.rs:1638–1663`).

**Suggested handoff**

1. Let a runner distribute seeds. Ask the explorer to save the original input, calls, revision, toolchain (`rust-toolchain.toml:1–3`), plugin, target, flags, skips and first difference. The printed replay gives seed, check and canary. Copy the reproducer out of temporary storage (`main.rs:433–443,517–540`).
2. Have the verifier replay both sizes on the unchanged build. If the operation, implementation or first disagreement changes, keep the original and tighten the reduction rule. Give one writer the reproduced discrepancy. Reserve changes to the reference and acceptance checks for independent review.
3. Before accepting the repair, the verifier should rerun both cases on the integrated build, retain a focused regression and confirm the planted discrepancy still fails for the expected reason.

## DST-35 — Shared work across machines

**What may the replacement repeat?** Nanorust aims to compile a shared action once. It also limits waiting and lets builds proceed when another checkout's output cannot be restored (`docs/DESIGN.md:64–68`). For a simple ownership dispute, its server test already claims with two identities, expects a conflict, renews and releases (`tests/ui/store/c36_o1_cas_sharded_scale.rs:254–264`). Simulate competing arrivals, expiry and publication when their order decides whether to rebuild. If repeating the effect is unsafe, test whether the old holder can still write after takeover.

**Static review, December 15, 2026.** These are calculated histories of simulated builds. The shallow clone contains one commit. I found no matching run trace or agent handoff and ran no upstream code. Driver files below are under `bin/nanorust/src/`, simulator files under `bin/nanorust-sim/src/`.

### What does the next build see?

Both simulators use the driver's client decisions. They order events by virtual milliseconds, then insertion order. Each mixes the seed differently and draws more inputs during scheduling (`crates/sim-core/src/prng.rs:7–49`, `flightsim.rs:99–137,361–414`, `meetsim.rs:119–171,449–522`, `lease.rs:209–225`, driver `mirror.rs:682–709`).

**Shared file lock, seed 157.** Unit 3 stores key 1, version 0 at 868,973 ms. Unit 4 wakes 12 ms later, looks up that pair and restores it. Unit 2 arrives at 1,486,548 ms and compiles the same pair again. `Flight` requests a lookup only when a waiter sees a free or stale lock. The simulation skips the wrapper's initial cache lookup (`flight.rs:161–197,214–235`, `flightsim.rs:187–199,215–230,249–262,344–359`, `wrapper.rs:3022–3041`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust/src/flight.rs#L214-L235

**Three machines, seed 2.** Unit 8 claims key 0, version 0 on table 0 at 934,591 ms and crashes at 937,766 before renewing. Its nested build for key 3, version 1 renews at 945,836, consuming a random draw. The original lease expires at 964,591. Two waiters take turns claiming the key. Each must restore a match. Both miss, release and start compiling without leases. Unit 0 starts at 964,606 and unit 2 at 964,654. Unit 2 uploads first at 975,125, then unit 0 at 990,650. **Both can pass.** Nanorust deliberately avoids making each unsuccessful waiter hold up the next (`meet.rs:6–14,187–205,231–268,341–403`, `meetsim.rs:240–260,299–307,332–374,417–465`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/meetsim.rs#L332-L374

**How much takeover is checked?** Either client can compile unleased after ten minutes of waiting. A local crash drops the lock. After advancing wall time beyond the 30-minute break threshold, the simulator requires a lease without polling for a new version of every key. It counts holders only on the current inode. Remotely, even a hung build can renew until the server refuses. A separate record detects overlapping grants per table. After draining events, the simulator probes only missing pairs from one random machine each. It requires a lease without polling only if that route has service. The probe can reach a different table (`flight.rs:4–10,84–98`, `flightsim.rs:203–212,344–359,415–465`, `meetsim.rs:128–136,188–219,434–447,522–566`).

### Would a release prove publication?

The simulator and driver share the upload-before-release order. The simulator checks whether **any** upload made the pair visible in one global set. A previous upload can hide an early release. The real push can log `push-failed` and still attempt release. A tier waits only until a deadline for forwarding and can decide locally with `LeaseShard`. The simulator uses `meet::Table` and fixed routes (`meet.rs:417–422`, `meetsim.rs:128–136,188–193,235–238,377–423,456–460`, driver `mirror.rs:482–507,609–630`, `serve.rs:6–12,1761–1825`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust/src/mirror.rs#L482-L507

**Suggested handoff.** Require a clean `nanorust-sim --seed 2 --check keys` on the pinned revision and toolchain. Repeat with `--canary meet-serializes-misses`. Expect `MeetSerializesMisses` for unit 0 after 112 polls. For seed 157, compare the clean run with `--canary flight-recompiles-coalesced`. Expect `FlightRecompiledCoalesced` for unit 4. The automated canary sweep tries up to 128 seeds from zero and credits a failed process reporting any `StoreKeys` violation across eleven checks (`main.rs:33–36,485–497,517–540,817–845`, `crates/sim-core/src/canary.rs:545,561–566,711–717,732–737`).

Have the explorer retain the event order, table, holder, pair, lookup and first violation. The report omits the history (`meetsim.rs:28–35`). If replay diverges or the control misses, investigate the harness first. Assign one writer a reproduced violation such as compiling after a confirmed match. Have an independent verifier keep that case, control the checks and repeat the comparisons after integration. For a disputed upload, track the publishing attempt and verify the bytes from the waiting machine before expanding the seed sweep.

## DST-36 — Startup and forwarding

**Which part of a handoff should the swarm simulate?** Nanorust shares remote connections across builds. Slow startup allows a direct connection. An idle daemon must stay alive while clients or forwards remain (`docs/DESIGN.md:49–52`).

**Our synthesis.** To test the exit rule alone, give `node::watch` a retired daemon past its grace period with no clients and one pending forward. Expect `Stay`, then `Exit` with zero pending. Simulate when agents need to discover which orders of arrival, departure and forwarding reach that decision. To establish delivery after a crash, track the individual upload through the real queue to its destination.

**Static review, December 15, 2026.** We calculated each seed's first arrival and subsequent events from source. We ran no upstream code and found no matching trace or agent handoff. Driver paths are under `bin/nanorust/src/`, simulator paths under `bin/nanorust-sim/src/`.

### What did the daemon owe at exit?

The simulator drives production `Starter::next` and `node::watch` with simulated probes, locks and process events ordered by virtual millisecond, then insertion. The seed selects fault rates, 6–32 starters (the design says up to 24) and an idle limit of 1–15 seconds. Production defaults to 600 seconds. The simulator draws probe and upload delays as events unfold (`crates/sim-core/src/prng.rs:7–54`, `nodesim.rs:9–25,123–157,249–309,455–536`).

**Slow start, seed 35.** Starter 17 spawns at 4,634 ms. Readiness is due at 6,473. A silent probe at 5,634 ends the one-second wait. The starter kills the child and goes direct before submitting anything. `node-ensure-slow` requires elapsed or counted time above 3,200 ms at decision. With `--canary node-no-fallback`, the same probe triggers `node-uses-unusable` (`node.rs:8–17,219–267`, `nodesim.rs:181–246,321–348`).

**Orderly exit, seed 45.** Starter 6 arrives at 23,203 ms and uses daemon 0 at 23,369. Four uploads increment its pending count. The client leaves at 40,102. Two forwards finish by 44,861. With `--canary node-exit-drops-forwards`, the watcher ignores pending work. Polling every 500 ms, it first sees 8,622 ms or more of idle time at 48,851 and retires the daemon. After two seconds' grace, expect **`node-forwards-lost` at 50,851 with two pending and zero open**. Either positive count triggers the check. Normally the final forward completes at 65,167, allowing retirement at 65,351 and exit at 67,351 (`node.rs:17–19,325–351`, `nodesim.rs:214–224,367–399,411–451`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust/src/node.rs#L325-L351

**Crash, seed 329.** Starter 12 uploads at 6,745 ms and leaves at 7,135. A fault kills daemon 0 at 8,811. The watcher and the scheduled forward at 35,436 skip dead daemons. The final check looks for undecided starters. This stranded forward alone raises no violation (`nodesim.rs:342–385,411–414,512–519`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/nodesim.rs#L360-L450

### What would justify a repair?

**Check actual receipt.** The simulator opens a client immediately on `Use`. Real wrappers probe again after startup. The model misses socket replacement between the driver and wrapper probes (`driver.rs:1160–1163`, `daemon.rs:60–87,140–203`, `wrapper.rs:3022–3025`, driver `mirror.rs:71–78`). A simulated forward carries only a daemon number (`nodesim.rs:82–95,368–385`). A real batch can return 200 when a full queue drops the forward. Failed sends also reduce the pending count. Despite the design's description, the stats response omits forward counters (`serve.rs:301–326,1385–1469,1609–1621,1854–1859`). For disputed delivery, match the upload to a receiver record.

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust/src/serve.rs#L1385-L1469

**Suggested handoff.** Before a sweep, replay `nanorust-sim --seed 45 --check keys` on the pinned revision and toolchain (`rust-toolchain.toml:1–3`). Require a clean baseline and the predicted violation with the exit canary. The sweep credits any `StoreKeys` violation from a failed process across eleven checks (`main.rs:485–497,817–845`, `crates/sim-core/src/canary.rs:570–571,727–737`). Have the explorer save event order, probes, daemon, counts and exit cause. The report omits the history, and edits can shift later draws (`nodesim.rs:27–35`, `main.rs:517–540`). Investigate replay divergence first. Assign one writer a reproduced premature exit. Have an independent verifier retain the case and repeat both checks after integration.

## DST-37 — Cache isolation for concurrent clients

**Which result belongs to each checkout?** Nanorust lets checkouts reuse builds by input and combines simultaneous requests for one object (`docs/DESIGN.md:39,43–49`). For a fixed set of inputs, its C37 server test already compares the manifest, action and blob bytes for each of 64 clients reading 16 bundles (`tests/ui/store/c37_cas_keepalive_and_throughput.rs:149–206`).

**Our synthesis.** When order matters, simulate competing reads, edits and evictions in one history. Nanorust tests them separately. A valid blob can belong to the wrong build. Reserve a clean build of each disputed revision as an independent comparison.

**Static review, December 15, 2026.** We calculated these schedules from the pinned source (`crates/sim-core/src/prng.rs:7–54`). We ran no upstream code and found no matching run trace or repair handoff. Client counts refer to simulated requests, builds or test threads. Nanorust instructs coding agents to take separate write scopes and add canaries (`AGENTS.md:18–21,33–38`). Driver files are under `bin/nanorust/src/`, simulator files under `bin/nanorust-sim/src/`.

### Where does the simulator stop following the reader?

**Seed 0, tier.** The scheduler picks one unfinished request per step. Request 18 leads the fetch of blob 2 at step 3. Request 20 joins at 6. At 12 the upstream supplies 23 corrupt bytes for a 29-byte blob. The driver's `tier::admit` rejects them. After release at 39, the judge expects blob 2 absent from the shared map for request 20 at 44 and request 18 at 62. With `--canary tier-stores-unchecked`, expect `tier-stores-bad` at 12. Ordinarily both admission and this check use `check_upload`. The later comparison with generated bytes can catch a shared mistake. The server uses a different waiting mechanism with a timeout (`swarm.rs:305–424,844–853`, `tier.rs:16–46,58–63`, `remote.rs:66–77`, `serve.rs:335–342,1170–1186,1219–1238`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/swarm.rs#L351-L415

**Same seed, separate builds.** Client 9 starts `core_0` at step 1. Client 11 waits at 10. Client 9 stores a random digest at 24. At 27 client 11 counts a restore without reading the result. The edit check starts a new graph. An edit to `core_1` invalidates `mid_2` and then `leaf_0`. The test removes affected keys itself and checks only that direct edits change keys and unaffected crates keep theirs. It never asks either client to read the dependent output. The wrapper matches manifests against checkout inputs and restores actual files (`swarm.rs:454–512,546–565,600–618,634–680,756–841`, `wrapper.rs:2049–2068,2081–2124`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/swarm.rs#L781-L841

### Was the evicted object in the hot cache?

The cluster model in `cas_sim.rs` discards the waiter list on completion without delivering replies (`cas_sim.rs:512–537,1088–1103`). A separate 160-step test drives the driver's `CasCore`. It compares blob hits with generated bytes and hashes but takes the victim's identity from the core itself (`cas_sim.rs:1217–1219,1461–1549`).

**Seed 26.** After 358 cluster steps and 3,428 random draws including setup, the core test starts with empty caches and continues the same random sequence. In shard 0, step 28 reloads blob 12 into the 512-byte hot cache. Step 45 hits it. The read leaves it oldest in the separate object index. At 47, adding blob 1 raises demand from 999 to 1,123 bytes against a 1,024-byte limit. The core evicts blob 12 and the probe requires a miss before caching blob 1. With `--canary cas-hot-cache-ghost-entry`, expect `CasHotCacheGhostEntry` here. Seed 0 should report the same kind at step 51 on **deletion** of blob 42. A real server GET also updates object recency and can change the victim (`cas_sim.rs:21–28,933–981,1018–1030,1061–1103,1138–1176,1559–1572`, `cas_core.rs:820–834,874–880,1922–1928,2064–2069,2162–2172,2256–2267`, `serve.rs:949–972,1638–1662`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/cas_sim.rs#L1490-L1549

**When a miss proves little.** If no blob insertion triggered an eviction probe, the fallback divides 512 bytes across 64 hot shards. Each gets 8 bytes. Blobs start at 96 bytes. C37's separate eviction test divides 8 KiB into 128 bytes per hot shard and uploads 1,024-byte blobs. Its required 404s can occur without any hot entry to invalidate (`cas_sim.rs:25–26,1687–1713`, `cas_core.rs:11,1739–1748,1864–1872,1943–1947`, `serve.rs:1739–1743,2236–2242`, `storecmd.rs:254–264`, `tests/ui/store/c37_cas_keepalive_and_throughput.rs:238–260`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/tests/ui/store/c37_cas_keepalive_and_throughput.rs#L238-L260

**Suggested handoff.** Replay `nanorust-sim --seed 26 --check keys` clean and with the ghost canary on the pinned toolchain. The canary sweep credits any failed process reporting a `StoreKeys` violation across eleven checks. It can stop at seed 0. Reports omit the schedule (`rust-toolchain.toml:1–3`, `main.rs:485–497,517–540,556–565,817–845`, `cas_sim.rs:651–659`, `crates/sim-core/src/canary.rs:556,577,725–726,742–749`). Have the explorer save event order, prior hit, victim and probe. Investigate the first divergence on replay. For a disputed restore, also capture each checkout's manifest, requested key and received bytes. Give one writer a reproduced discrepancy. Have an independent verifier keep the regression and repeat the clean-build comparisons and controls after integration.
