# Nanoevolve

## DST-20 — Simulating the search controller

**Can a timed-out writer supply the next parent?** Our recommendation is to decide separately how the swarm scores the session and whether anyone may reuse its patch. A timeout can leave a valid improvement on disk. Script one interruption after the edit, let the real controller judge the result and inspect the next assignment. That can test a fixed rule in two jobs.

**When is simulation worth the work?** If a retry arriving before a review could change which patch gets copied or whether another job gets funded, let a tester vary deadlines and completion order. Keep the real planning, accounting and eligibility code. Replaying recorded worker outputs saves model calls but requires keeping the simulation in sync with the worker protocol. Check process cleanup, checkout reuse and actual charges separately.

### Two jobs that distinguish the policies

Static review, December 15, 2026. No upstream code ran. Bare Rust filenames refer to `src/`.

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

**Native code.** The subprocess runner tries to stop the process group on timeout and returns `timed_out=true`. A missing cost file defaults to zero. The job records the flag and still stages changes. With changed lines it can commit, score and request review. Eligibility requires a passing evaluation and an audit value below one, defaulting to zero. The timeout flag has no veto. Even the separate `AttemptStats::classify_program` checks eligibility before timeout (`agent.rs:179–218,233–235`, `db.rs:98–118,150–153`, `pool.rs:153–179`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L15-L71

**Source-derived prediction.** Start from a baseline with one worker, one island, no independent seeds and the default MAP-Elites selector. Suppose the first writer times out after a unique edit that clears every gate and beats the baseline. Allow a second launch. The only island candidate, only elite and global best are now the same patch. Every parent choice gives it to writer two. With no editable change the first result is `noop` and the baseline remains the parent (`config.rs:218–224,239–244`, `run.rs:99–164`, `engine.rs:171–199`, `db.rs:225–264`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

### One timeout in the simulator

**Calculated from source.** The CLI parses positional counts and returns before loading a target. Use `nanoevolve dst 4 1` for four seeds of one tick each. Following the module comment with `dst --seeds 4 --ticks 1` would request 25 seeds of four ticks (`main.rs:72–85`, `dst.rs:1–7,188–201`).

1. **Draw.** Each seed starts with a fresh two-island archive containing a zero-score baseline. The fourth seed is `15755400384260043840`. The generator sets the low bit and discards one draw. The next draw, `6663832982193383260`, gives zero modulo ten, selecting `AgentTimeout`. The following draw picks island zero (`util.rs:56–76`, `dst.rs:61–87,103–125`).
2. **Account.** At tick zero the operator bandit picks its first untried arm, Mutate. The simulator assigns `TimedOut`, score zero. In `AttemptStats`, one attempt equals zero passes plus one failure. Mutate gets one pull with zero reward and no win. Only the baseline stays in the archive. The timeout satisfies the assertions and the CLI can print a digest (`pool.rs:17–38,68–79,116–146`, `bandit.rs:78–139,150–174`).
3. **Replay.** FNV-1a covers the tick, class, score bits, operator, island, fault, running attempts and passes, then the final counters. The CLI combines seeds by XOR. The expected `4 1` digest is `7f9961957c62eae7`. XOR with the `3 1` result `62f515aaf6f4e54a` isolates the fourth seed's `1d6c743f8a960fad` (`dst.rs:18–59,164–201`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/dst.rs#L103-L196

**What actually runs?** Each tick finishes before the next begins. In longer runs the bandit selects each operator index once before balancing reward against exploration with UCB1. The simulator never executes a mutation. Island choice is random. The island and model bandits sit idle. After insertion `ArchivePool` checks bounds and the eligibility of its reported best. It supplies no parents (`pool.rs:393–418,454–472,893–903`, `bandit.rs:78–110,142–180`).

The first three seeds above all draw “migration”, which inserts a passing entry with a score below 0.5 and moves nothing. “Collapse” simply records an agent error. A guard rejection and worktree conflict become `Disqualified` and `SetupError` directly (`dst.rs:126–162`).

**What stays outside?** No agent, clock, worktree or evaluator participates. The native loop fills free slots against reported spend, records returning jobs and replans using `Db` and `select`. External wave sizing also reads recorded results. Neither scheduler runs here. An evaluator killed by a signal with no output file gets one retry under the same ID in native execution. The simulator turns `EvalCrash` directly into `EvalFailed` (`run.rs:94–164`, `engine.rs:171–199,617–651`, `select.rs:22–61`, `db.rs:298–311`, `evaluate.rs:21–65`).

### What can a verifier trust?

**Tests.** CI requests `cargo test`. Tests compare repeated digests and vary seeds. They pin no expected digest. A separate loop counts 50 synthetic attempts. In `run_seed`, omitting a call to `record` can leave both sides of the accounting equality balanced. Even removing all insertions after the baseline could preserve the digest because it omits archive contents and the pool never drives the next tick (`.github/workflows/ci.yml:13–21`, `dst.rs:203–257`, `tests/evolve_alloc.rs:138–147`).

**A stronger check for rejection.** A retained test runs the binary against a toy Git repository with shell agents. A reviewer disqualifies the first edit. The next worker repeats it and the test requires stage `duplicate`. Production compares Git trees. The simulator labels a duplicate `Noop` without comparing anything (`tests/e2e.rs:17–46,58–97`, `evaluate.rs:290–331`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/tests/e2e.rs#L168-L180

**Team instructions.** Mutation agents may never change their evaluator. Count timeouts as failures, keep rejected rows, replace a whole benchmark cell on rerun and review scoring or retry changes separately. Someone else must recompute surprising wins. The instructions also call for synthetic benchmarks before changing defaults (`AGENTS.md:5–23`).

**Reported runs.** The team reports synthetic comparisons over eight seeds of 80 programs each. With real agents, it found circle packing too easy to distinguish variants. Both benchmarks use the native binary. The driver logs a nonzero binary exit and excludes that run from means while printing the requested seed count. I found no evidence that this affected those results. The shallow snapshot yielded no saved controller DST trace or agent handoff (`bench/bench.py:48–82,110–125,177–200`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/README.md#L180-L207

### Proposed handoff

For a digest mismatch, keep the revision, binary, seed index and tick count. The CLI prints only the aggregate. Isolate a seed by comparing successive prefixes, then trace the first differing tick's draws, class, operator and counters on the same build. Record the archive separately.

For the two-job test, have an independent verifier retain the build and manifest, planned IDs, edits, completion order, costs and expected parent. Reconcile each launch and each evaluator invocation, including retries, against the recorded verdicts. Deliberately omit the timeout from a copy of the results and require the verifier to name the missing ID.

Give one controller writer the shortest reproducible violation of the agreed reuse rule. Keep the judge with the verifier. Require the original case, the no-edit control and detection of the omission after integration. If the rule is unclear, withhold the patch from later workers until the project owner decides.

## DST-21 — Candidate acceptance in the MEV example

**Can a swarm rank a verified output?** Our synthesis is to require evidence that the evaluator reached every event that could change the score. A later event can cancel credit for an already verified result. Withhold the patch from other writers until an independent verifier can establish where each replay ended.

**When is a smaller check enough?** To catch an implementation that always skips work, give it one input with a required output and one where an empty answer is correct. Count allocations around those calls if that is the contract. Add a simulated history when a rollback or reload can change the next answer. If the full suite would crowd out independent review, reserve wider seed sweeps and additional ledger checks for finalists. Keep checks that could reverse the ranking in every comparison.

Static review, December 15, 2026. No upstream code ran. Paths start at `examples/mev/` unless marked as repository paths. Bare Rust filenames are under `engine/src/dst/`. The shallow clone lacks the manifest's base ref `mev-tigerstyle-v2` (`target_v2/nanoevolve.json:1–12`). This traces the files at the pinned revision.

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev

### What must pass before scoring?

The task requires all 11 historical cases and allocation-free planning (`target_v2/task.md:3,16`). The evaluator checks four release commands in order. On a nonzero return it reports `ok=false`, stage `test`, `dst`, `alloc` or `build`, and score zero. The reporter exits zero. It never checks how many tests ran.

1. **Strategy tests.** The `strategy` substring selects a planted ten-step result, an empty result and allocation checks. One latency test times a synthetic graph. The real snapshot benchmark is ignored (`engine/src/strategy/mod.rs:979–1050,1081–1120,1411–1416`).
2. **Pipeline smoke test.** `smoke_calm` requests 60 ticks with seed 1. Traffic continues with reorgs, outages and reloads disabled. The assertion requires zero violations. An empty plan skips route replay and creates no attempts for the safety checks (`pipeline_dst.rs:95–136,773–776,2393–2398,2442–2449,2599–2606`).
3. **Allocation tests.** `pipeline_alloc` checks that a deliberate allocation registers. Its chaos tests require zero violations and zero allocations on the calling thread inside `on_block` and `decide`. Seed 7 requests 300 ticks with the ledger and requires plans, routes and a reorg. Seeds 1–4 request 150 ticks each without the ledger and require routes **in aggregate**. Neither requires a receipt.
4. **Binary build.** `check` stops here. Baseline `prepare` and candidate `eval` both request all 11 cases. Optional `quick` takes the first four and `holdout` selects six other fixed cases (`target_v2/scenarios.json:5–215`, `target_v2/holdout.json:5–110`, repository `src/engine.rs:388–405`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/target_v2/evaluate.py#L10-L72

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/tests/pipeline_alloc.rs#L53-L89

### Which defects can the tests see?

**A selected negative control.** Three DST test names also contain `strategy`. They exercise validation, corrupt reloads and a planted fault in a separate model. On seed 21, ten scripted ticks advance the virtual clock, run the model and check invariants. The test requires a recorded success, corrupts the active strategy and demands exactly `StrategyInvalid` (`mod.rs:51–75,278–295,658–683,721–726,776–781`, `fault_world.rs:970–979,1541–1549`, `engine_sim.rs:1093–1099`).

**The candidate pipeline.** Each tick draws faults. A cluster outage freezes progress. Otherwise the simulator delivers blocks or a replacement branch, polls a parameter file and calls the real planner. It checks restored state, receipt count, routes and decisions. Parameters start at defaults and reload from generated files. The backtest reads the worktree parameters. The planner and simulated world share arithmetic from editable `engine/src/venues/mod.rs:29–59`, so agreement can preserve the same error (`pipeline_dst.rs:551–561,763–775,1141–1153,1670–1727,1815–1822,2079–2106,2121–2158,2308–2335`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/dst/pipeline_dst.rs#L2203-L2236

**Available separately.** A 16-seed chaos test requires all 4,000 ticks and some sends. Another test increments the engine nonce after 20 clean ticks with calm seed 3. Expect `Inv::Nonce` because the count exceeds the world's receipts by one. Any violation passes the test (`pipeline_dst.rs:2329–2332,2691–2699,2711–2724,2743–2746`).

The filters also omit the slot driver tests and the 1,024-seed adversarial suite. The latter checks fault counts, accounting and false confirmations across 48 scheduled slots per seed. A simulated RPC stall skips a slot. Only four seeds use the disk ledger (`live_pipeline_dst.rs:485–519`, `adversarial_dst.rs:116–128,303–313,958–970,1010–1014`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/dst/adversarial_dst.rs#L1048-L1088

### How could incomplete work score higher?

**Source-derived counterexample.** Suppose replay reaches the recorded trigger. A local virtual machine verifies one proposed result. A later transaction would reduce that row's positive score to zero. If execution fails before its callback, `replay_block` returns an error. The caller ignores the return value and scores the events already received. The row can still carry `verified=true` and the positive score (`engine/src/state/replay.rs:105–148`, `engine/src/main.rs:166–178,337–375,506–552`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/main.rs#L562-L638

An absent trigger or two unsuccessful child exits yield a zero row. A subprocess timeout raises an exception. The evaluator takes the first row from each successful output without matching its name, sums `auction_eth` and reports `ok=true` even with error rows. Verification count and median planning time are metrics.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/target_v2/evaluate.py#L64-L102

**What might stop it?** Nanoevolve checks the copied harness and scans the diff for forbidden strings and lost test markers. Staging reverts edits under the in-repository target directory, even though the manifest lists its parameters as editable (`target_v2/nanoevolve.json:4–8,30–39,99–105`, repository `src/worktree.rs:86–109`, `src/guard.rs:79–125`, `src/config.rs:335–340`).

A prospective leader repeats ordinary `eval`. One matching score can end confirmation. A reviewer can veto it. Eligibility requires `ok` and an audit mark below one, defaulting to zero. None of those checks requires a successful replay summary (repository `src/config.rs:103–113`, `src/evaluate.rs:201–235,290–315`, `src/engine.rs:238–247,278–297`, `src/db.rs:150–153`).

**Team instructions and reports.** The team requires separate review of judge changes and bars ranking partial runs against complete ones. Its older `mevsim` report describes a score inflated by omitting unseen competition (`README.md:21–32,49–59`). I found no saved v2 replay or candidate ledger showing this interruption or an affected winner.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/AGENTS.md#L15-L23

### Proposed handoff

Give one evaluator maintainer the shortest recording with the trigger and decisive later event. Keep the judge separate from candidate writers. Have a verifier retain the candidate and evaluator revisions, binaries, parameters, executor, case IDs, block hashes, cached state and recorded RPC responses. Require one fresh result per case, the trigger observation, every transaction executed and the final gas check against the header. Recompute from the exact verified output.

Reject the interrupted run even if every row says verified. Keep a complete zero-result case eligible. Withhold ranking until both controls work and rerun the full comparison.

For a simulator failure preserve the configuration, seed, tick budget and allocation probe. Repeat the detailed run and compare prefix hashes to locate the first differing tick. Retain the smallest failing prefix, named violation and clean control. The standalone command derives suite seeds and uses `small()`, so its defaults cannot reproduce the allocation tests (`pipeline_dst.rs:2017–2025,2238–2263,2521–2543,2563–2571`, `engine/src/main.rs:226–255`).

## DST-22 — Cross-chain simulation in the HL-MEV example

**Did recovery make the next operation possible?** If one system can reverse its half while the other keeps its result, record what each completed. Let the real planner see the outstanding work. Check that the same obligation clears before another operation starts.

To check only whether pending work blocks a new plan, vary one input. A retained test sets the outstanding amount and checks that the planner now returns nothing (`cross_chain/planner.rs:742–770`). Add a shared event queue when the order of completion, reversal and recovery matters. That requires modeling each system's pending requests and replies.

Static review, December 15, 2026. No upstream code ran. Paths start at `examples/hl-mev/`. Rust paths start at `engine/src/` unless specified.

### What actually interacts?

The two commands share generator and hash code (xoshiro256++ and FNV-1a). Each combines digests in seed order. Their clocks, random streams and state are separate. They exchange no events (`dst/prng.rs:15–28,68–94,98–134`, `dst/hl_dst.rs:83–105,431–439,714–749`, `cross_chain/dst.rs:10–26,147–153,367–400`).

- **`dst`** updates one graph. The harness checks that planned routes avoid halted venues or settled outcomes. A rollback (reorg) reduces the block number without restoring the graph. A nonempty plan counts as executed (`dst/hl_dst.rs:464–469,515–524,555–565,596–598,655–687`).
- **`hl-eth-dst`** updates both sides from a common random movement. Stale data or latency skips reconciliation, planning and the inventory check even if the harness already counted a reorg. A partial fill scales the result but leaves the full planned quantity unless a reorg intervenes. The harness applies the planner's response without independent confirmation (`cross_chain/dst.rs:147–181,189–194,213–241,285–325`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/hl-mev/engine/src/dst/hl_dst.rs#L655-L687

**Separate stress tests.** In the full-market model a delayed completion or drop affects a shared loss calculation before the next subsystem checks permission. Peak inventory takes the larger of two totals. The adversarial cross-chain model sums covered and outstanding amounts, generates its own entries and calls the recovery planner. Neither 1,024-seed test joins the two commands (`dst/hl_dst.rs:1077–1092,1165–1169,1240–1246,1274–1284,1662–1671`, `cross_chain/dst.rs:522–552,565–595,604–618,906–929`).

### Two plans before the first recovery call

**Team report.** A retained test attributes 263 violations in 5,000 ticks of seed 361 to inventory left open. It requires zero violations and more than one executed plan. The team still warns of breaches on long runs (`README.md:61–72`). The shallow snapshot lacks the original trace or an agent handoff.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/hl-mev/engine/src/cross_chain/dst.rs#L896-L904

**Two-tick predictions from source.** Both digests assume binary64 arithmetic and a direct call to `run_cross_dst_seed(361, …)` with just two ticks. Start with other defaults. Setup consumes 128 draws for nine assets. The reorg rolls are 67 and 5,514 against a threshold of 100 in 10,000. No other fault fires (`cross_chain/types.rs:5–11,329–343`, `cross_chain/dst.rs:40–109,147–230`).

1. **Tick zero.** `scan_all` selects asset zero. The model reverses the Ethereum side after the HyperCore side completes. It charges a cost for immediate compensation and carries no quantity forward.
2. **Tick one.** The harness skips `plan_inventory_unwind`. The next plan leaves about 0.279 units open. Only inventory above three times the configured limit per asset counts as a violation. Both assertions already hold. Removing the recovery call would leave the predicted per-seed digest `d2d868e89ac8e347` unchanged.
3. **Change only `eth_reorg_bps` to zero.** The first plan leaves about 0.310 units. Tick one applies the opposite amount before scanning again. Nonzero inventory would block another plan. The draws and verdict match. Now expect one recovery call and digest `79f02ca0f0582786` (`cross_chain/planner.rs:167–217,317–345,356–390,546–566,586–623`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/hl-mev/engine/src/cross_chain/dst.rs#L243-L275

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/hl-mev/engine/src/cross_chain/dst.rs#L300-L385

### Can this regression veto a candidate?

**Standalone evaluator.** The `alloc` filter selects a cross-chain planner test. It skips the regression and both stress tests. The script requests `dst` twice for seeds 0–4, 100 ticks each. It never requests `hl-eth-dst`. The CLI asserts zero violations and the script compares digests. The simulation uses default parameters. Only the scored backtest receives the supplied file (`target/evaluate.py:84–104`, `engine/tests/hl_alloc.rs:306–314,436–455`, `main.rs:57–64,88–108,171–197`, `dst/hl_dst.rs:376–385`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/hl-mev/target/evaluate.py#L23-L61

**Native controller.** The example manifest uses `evaluate` and lacks required `editable`, `evaluator` and `task` fields. Loading stops before evaluation (`target/nanoevolve.json:1–53`, repository `src/config.rs:203–212,293–298`, `src/json.rs:415–419`).

### How to test a repair

**Proposed handoff.** Keep the judge separate from writers as the team requires (repository `AGENTS.md:10,17–23`). Have a verifier retain both two-tick cases, build, settings and each side's outcomes by operation ID. The CLI starts at seed zero and prints the aggregate. On divergence compare draws and inventory at the first differing tick.

In the case that needs recovery, suppress the call. Separately erase the balance without confirmation. Require the judge to reject both even if the second variant admits another plan. If either passes, repair the judge first. Give one planner maintainer the shortest failure that reproduces with enough capacity to recover. Require the integrated build to clear that obligation before admitting more work, retain detection of both defects and pass the full regression.

## DST-38 — Slot deadlines and pending work

**What must happen before time runs out?** Does the project promise to admit, examine or finish an eligible item? For admission alone, script arrivals just before and at the cutoff. For completion, observe the result for that same item. Vary arrivals, competing work and clock readings around the real polling loop when their order can change which item finishes. A simulated delay can test scheduling policy. Measuring actual latency still takes a timed run.

Static review, December 15, 2026. Paths below start at `examples/mev/engine/src/` unless specified. Use `rg -a` for `landing/live_loop.rs`, which contains NUL bytes. No upstream code ran.

### Two slots, one burst, no scan

Test C attributes starvation to block replay consuming the slot. Its stated check requires some scanning whenever pending work arrives with time left (`dst/live_pipeline_dst.rs:275–310,391–399`). With `seeds=1`, `slots_per_seed=2` and other defaults, the suite calls `run_slot_dst` with seed `0x4c4956450000`. We calculated the following sequence from source.

1. **Supply time.** The three draws per slot choose a reorg, delay and arrival. The head advances from 100 to 101 and 102. Even a reorg draw cannot produce a gap here. The driver keeps up and both branches advance by one. Each fresh clock advances once, by 500 then 112 ms (`dst/prng.rs:83–95,105–112,122–134`, `dst/live_pipeline_dst.rs:33–47,97–117,329–377`).
2. **Credit the burst.** `LiveSlotDriver::advance_to` discards the fetched logs and records the injected delay as `sync_ms`. It leaves `pending_scanned` and `slot_elapsed_ms` at zero. Only after return does the harness draw arrival values 5,359 and 1,377 modulo 10,000. The second falls below 3,000. Since 112 is below 11,000 ms, the harness credits 64 scans.
3. **Change only the deadline to 112 ms.** Now the report records one starvation event and zero scans. Neither delay exceeds the deadline plus 500 ms grace. Both reports have zero violations, so the suite returns `all_passed=true` both times. The per-seed digest stays `75d66f138517ce19`. FNV-1a covers only head, sync time and reset count.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/landing/live_loop.rs#L778-L874

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/dst/live_pipeline_dst.rs#L352-L450

**The retained test is stricter.** It repeats 25 seeds of 200 slots, compares digests and separately requires some scans and zero starvation on the first run. We calculate 1,472 bursts and 94,208 credited scans without a single scan call. Even the high latency test tops out at 800 ms (`dst/live_pipeline_dst.rs:485–550`).

### What can the live counter establish?

Despite the sharing claim in `landing/live_loop.rs:814–815`, only the simulator calls this driver. `cmd_live` checks wall time against a cutoff 10,500 ms after the head timestamp (12,000 minus 1,500). A newer head can also stop polling (`main.rs:832–837,2686,2925–2928,3344–3365`).

**Possible schedule.** With polling enabled and the same head, start waiting up to 50 ms at +10,499 ms. One eligible item returns at +10,501. The loop adds the filtered count to `pending_scanned`, then sees the cutoff has passed and breaks before simulating that item. Even within budget a cap limits how many filtered items reach simulation (`main.rs:2308–2317,3744–3751`, `landing/ws.rs:853–874`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/engine/src/main.rs#L3878-L3935

**Candidate checks.** Both v2 and `target_live` in evaluator mode select strategy, pipeline smoke and allocation tests, then build for backtests. Neither selects Test C. The v2 manifest lists the driver and tests as protected. Team instructions require separate review of judge changes. I found no saved slot trace or agent handoff in the shallow snapshot (`examples/mev/target_live/evaluate.py:70–88,122–148,368–379`, `examples/mev/target_v2/nanoevolve.json:4–11,99–105`, repository `AGENTS.md:17–23`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/examples/mev/target_v2/evaluate.py#L25-L64

### How to credit a scheduling repair

**Proposed handoff.** Have an independent verifier retain the build, seed, settings, input order and clock readings. Record each item's ID, arrival, eligibility, head, cutoff, start and result time or reason for skipping. Investigate the first differing event if replay diverges on the same build.

If completion is owed, require a timely control to pass. Suppress the call and delay its return past cutoff separately. Require the judge to distinguish missing from late even with identical filtered counts. Give one scheduler maintainer the shortest failing schedule. Credit the repair only when the same eligible item finishes on time after integration under the same workload and cutoff. Keep the controls as regressions.
