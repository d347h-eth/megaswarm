# Which simulation results should wake a coding agent?

December 16, 2026 · [When to widen a sweep](../methods/deterministic-simulation.md#when-should-the-swarm-spend-more) · [Recurring assignments](../operation.md#should-the-swarm-wake-again)

**Our synthesis.** Give the runner more time when it can reach an untested order. Give an investigator a replay when the cause is unclear. Before dispatch, check how much time went to the relevant test, whether its assertion ran and which results survived reporting. We compared historical source, test fixtures and team reports. We ran no upstream workloads.

## Which work actually got the time?

**TigerBeetle's Continuous Fuzzing Orchestrator (CFO).** The team reports operating 1,000 cores across fuzzers in February 2025. The earlier scheduler chose each launch with probability proportional to the job's weight. Long storage runs could consume most of the time even with few launches. Separately, launching jobs more frequently reportedly raised CPU utilization from 25% to 80%. Neither figure measures discoveries or coding agents.

https://tigerbeetle.com/newsletters/2025-03-05-february-in-tigerland/ (CFO)

**Our recount.** The scheduler author published two local 20-minute samples with main and two pull requests. Summing the runtime estimates across 23 rows in each, we get 148 of 1,473 units for the four VOPR variants on `bb40482` before fair scheduling and 289 of 1,833 after. That is 10.0% and 15.8% of the pool's estimated runtime. The estimates count short jobs for at least a second and miss time during compilation. Launch counts remain unknown.

**How much could test recovery?** Remove the two `lite` variants from the numerator. They return before convergence. The remaining modes took **6.4% and 8.3%** (94 and 152 units). Even those can exit early. Ask the verifier how many recovery checks actually completed. Neither sample gives that count.

https://github.com/tigerbeetle/tigerbeetle/commit/fd20fa17db34dbb22889f97e7afff54a1dd5a102 (message lines 5–31, 37–101, `src/scripts/cfo.zig:95–114` and `src/vopr.zig:337–381` at this revision)

**Check the final weights.** In a later snapshot from February 7, the runner picks the active commit and fuzzer with the least virtual runtime. It draws a fresh seed, adds one unit at launch and charges each running job 1,000 units divided by its weight per half-second tick. PR labels can change the work at the next refresh.

The code checks an equal split between main and pull requests, then overwrites those weights. With one PR on a distinct commit labeled only `fuzz vopr`, main gets four VOPR tasks at weight two and fifteen others at one, including the new `signal` target. The PR gets VOPR and a canary. The final weights total **23 to 3**. This predicts scheduling priorities only. We could verify neither the deployed revision nor actual runtime shares for this case.

https://github.com/tigerbeetle/tigerbeetle/blob/04fc94c72252eb3ce9f8d7b833c2b474e9c7e626/src/scripts/cfo.zig#L624-L669

See also lines 63–93, 210–224, 241–256, 278–294, 441–463 and 526–621. The supervisor repeats bounded runs (`src/scripts/cfo_supervisor.sh:11–22`).

**Before adding writers,** check which pull requests compete with the integrated build for simulation time. If the required checks on either side stop finishing, shift runner capacity there or limit concurrent changes.

## Could the report hide another cause?

**Source prediction at the same revision.** Consider five distinct failing seeds with equal counts and different durations for one commit and fuzzer. The default merge for DevHub keeps the four fastest failures. If all four trigger the same assertion, a slower failure of another rule disappears. With all four slots filled by failures, the merge also loses the count of passing runs for that pair. The default view further selects at most one row per branch and fuzzer. The canary deliberately fails for seeds divisible by 100 and DevHub reverses its verdict.

See `src/scripts/cfo.zig:311–350,817–831,843–885,905–915,939–1005` and `src/fuzz_tests.zig:108–121`.

https://github.com/tigerbeetle/tigerbeetle/blob/04fc94c72252eb3ce9f8d7b833c2b474e9c7e626/src/devhub/devhub.js#L77-L125

**Our dispatch.** Preserve examples by violated rule and first differing event before shortening the report. Send additional seeds for a suspected common cause to one verifier. Split repairs only when replays distinguish causes. We had no DevHub archive to measure lost cases.

**Is the check still reachable?** Nanocode removed a different kind of canary. A planted fault went undetected on 16 seeds and again on 400. The team reported that the mutated branch had become unreachable. Ask the harness owner whether the obligation moved before retiring its check.

https://github.com/nanocodexyz/nanocode/commit/a19891490ee65cf22720bf694e0e5792589a97cb

## What should the next agent try?

**Commonware's draft StateLens controller.** In [target-state synthesis](dst/commonware.md#dst-26--commonwares-experimental-statelens-workflow), an agent writes the setup to reach a reviewed state. When the prescribed replay misses a stage, a runner can try up to 64 other inputs by default. It derives them from the target, base and attempt. Launching the same search twice repeats the inputs.

A controller test allows five alternatives. The third reaches all four stages. The search stops and tries a control on that input. The original verdict remains **partial, two of four**. The next prompt includes the better input's location and changed choices. Changing the prescribed values requires review. A separate fixture keeps a crash for investigation and ends attempts on that pair. An error in the agent's setup instead prompts repair. These tests use a stub agent and scripted replays.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/test_statelens.py#L8290-L8352

See `statelens/config.env:54–57`, `statelens/scripts/statelens.py:436–438,7694–7722,9189–9216,10878–10889,11030–11035,11074–11087,11645–11714` and `statelens/scripts/test_statelens.py:7927–7930`.

**What does a setup verdict establish?** In the reviewed draft of PR 4997 against `fuzzing`, the controller restricts the agent's edits to the setup module. Edit checks alone cannot guarantee isolation. `REACHED` concerns the setup. The controller accepts an omitted control only if no earlier harness event exists and held stages use exact or construction witnesses. [An extra reply can still affect the continuation](dst/commonware.md#two-controls-on-the-same-setup).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L507-L528

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7430-L7635

The separate instrumentation campaign can finish `READY` after building the targets and running its test gate, before any fuzzing. A repair touching audited files can leave coverage `UNVALIDATED`. [Check which edits need a fresh audit](dst/commonware.md#what-can-the-reviewer-credit) before trusting further results.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L210-L244

## Does a passing regression close the investigation?

**Nanocode history.** A completion woke the root agent, which could crash after replying. On restart it missed a call. The team pinned seed 112 alongside a wider board test. The repair report names `2dabed2b1` as the measurement base. All eight shards of the pinned job failed on master and the fix passed. That is one seed. The [gate study](dst/nanocode.md#which-checks-would-run) explains the repeated batches on a later build.

https://github.com/nanocodexyz/nanocode/commit/6938c9c46f7ae5220e0d50e5be2f3ecf0c121bec

https://github.com/nanocodexyz/nanocode/commit/37fc0e861d97700e63b82c30a4dec8dca1387daa (message lines 3–44, `bin/nanocode-sim/cfo.sh:182–184`)

**What remains open.** The first 400 board seeds improved from 399 to 400 passes. Across 8,000, failures fell from 30 to four. All four remaining seeds (2212, 2791, 3964 and 4011) were outside the short run and showed the same symptom of a missing call. Restoring the old pinning condition reproduced the original failing sets. The report also records unrelated gate failures on both builds.

We would give one investigator the four cases and the fixed seed as a control. Compare the first missing event after restart before calling these duplicates. Require the integrated build to exercise the disputed recovery again. The report supplies neither per-seed histories nor a record of agents handling the remaining cases.
