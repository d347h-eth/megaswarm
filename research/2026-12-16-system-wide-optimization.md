# Which gains survive another writer's change?

December 16, 2026 · [Combining optimizations](../methods/parallel-implementation.md#can-two-optimizations-land-together) · [Accepting a candidate](../methods/competitive-implementation.md#what-a-win-actually-establishes)

**Our synthesis.** Before parallel optimization, ask each writer which wait should disappear, where the work goes and which other proposal could change that prediction. Have an independent verifier compare the incumbent, each change alone and both together on the same workload and resource budget. If only one combination can ship, test it against the incumbent first. Fund the other comparisons when they can change which work to keep.

TempoLang's December 1 account of its execution engine attributes the records set so far in that campaign to agents profiling and editing their own areas. It leaves open who ran each earlier trial, how many agents worked concurrently and what the swarm saved. We inspected team reports and Git history. We ran no upstream code.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L140-L142

## Did a peer already remove the work?

**Withdrawn results.** TempoLang [withdrew results from older binaries](2026-12-16-campaign-invalidation.md#what-tempolang-withdrew) after discovering skipped updates. Use the November 27 profiles here to choose what to retest. Exclude them from ranking until rerun on a corrected build.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L9-L13

**November 27.** W2 of TempoLang's engine swarm profiled a validator for W1, W3, W4 and W5. W2 targeted repeated hashing on the serial thread. Batching hashes reportedly improved cold throughput 5.2% against `212f80e9`. By `dc22a16f` the proposal was neutral and stayed out. W1's feeder already computed the relevant hashes elsewhere.

https://github.com/tempoxyz/tempolang/blob/147db04ce561b5600ae2fe01a2b33280eb756e25/docs/engine/disk3_profile.md#L221-L249

https://github.com/tempoxyz/tempolang/commit/f75f488e546955e28325a0ff04e5a9e468dd4195

**Our check.** We counted 15 commits in `212f80e9..dc22a16f`, including the feeder. The changed outcome alone cannot isolate its contribution. Before extending W2's work, ask how often the integrated build still performs those hashes on the serial thread.

## Can a change help in isolation and hurt in combination?

W5 profiled the validator with a storage process called the stager disabled. The packaged build enabled it. W2 compared all four combinations of staging and pipelining at `147db04c` on a 10 GiB workload with node CPUs 0–7 and 50,000 transactions/s requested. Pipelining lets work on a new block overlap completion of its predecessor (`docs/engine/disk3.md:930–941,977–980` at `2bf936ba`).

**Our calculation from the withdrawn runs.** Take the median included transactions/s within each configuration and phase. Divide the stager-on median by the stager-off median and subtract one.

- Without pipelining, warm throughput went from 21,831 to 24,429 (+11.9%).
- With pipelining, warm throughput went from 17,607.5 to 12,053 (−31.5%). Every combined run fell below both pipeline-only runs.
- The same pipelined comparison in the cold phase went from 19,765.5 to 20,874 (+5.6%). Checking only cold throughput would miss the reversal.

The four configurations had one to three runs each, with profiling on the first run of each. W2 reported that the share of serial CPU spent attaching a pipelined block fell from 18.0% to 4.6% **in cold measurements**. Those samples cannot explain the warm slowdown. W2 flagged repeated index work and named W3 as investigating. The note does not establish a fix.

https://github.com/tempoxyz/tempolang/blob/166bcb52c13c017b8f1eb8e008abaacb5f7db219/docs/engine/disk3_profile.md#L262-L293

See lines 3–5 and 111–129 of the same report for the division of work. The launcher set `TL_D3_STX` and `TL_PIPE` from bundle markers when unset. A later change left an unset pipeline off. Have the verifier record the effective choices in each run. Give the owners the same warm history to identify where the paths first diverge before funding further work on attachment.

https://github.com/tempoxyz/tempolang/blob/147db04ce561b5600ae2fe01a2b33280eb756e25/scripts/harness/tempo#L317-L328

https://github.com/tempoxyz/tempolang/commit/77a2c2504d3620d1d0b1a94f1d2394ba082dfc9f

## Who gets the displaced wait?

**Another withdrawn profile at 75 GiB.** Intake could wait on staging. The sender waited for replies, so a stall reduced the actual load reaching the node. Matching the five listed stalls over half a second to the times the stager adopted a merge gives separations of 0.5, 0.6, 0.2, 0.5 and 0.6 seconds. That timing suggests a shared cause.

W1 added a way to read from an older view under specific checks. The profile asks W2 to avoid reloading a whole index and W4 to issue reads earlier. A later update reports the stager taking incremental changes while readers still reload the index.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/disk3_profile.md#L296-L343

https://github.com/tempoxyz/tempolang/commit/b39029d4671d67b42e41c84f0897574ab7b35624

**Our dispatch.** If intake stalls and execution workers go idle, give one investigator the shared wait. Match request arrivals, blocked work and completions across both processes. Let another check whether reads still block between merges. Redirect the next writer to the wait that survives the first change.

## Which resource limit did the writers share?

**TempoLang, December 1.** A node could see eight CPUs but use only four CPUs' worth of time. It reserved two for specific roles. A change removed those reservations and raised the front worker count from two to four. These workers are application processes. With three interleaved runs per arm and Rust replay on every chain, the team reports a 17.0% throughput gain. On six CPUs it reports 3.0%, below its evidence threshold at that sample size. Give candidate writers the same CPU allowance and have the verifier check how each build allocates it.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L901-L912

**Which tree ran?** The report describes applying `92c47eb0` to `a42e1c2f`. We found 89 intervening commits. Between the reported base and the patch's parent `f96f1963`, 147 paths under `src-tl/` differ (Git tree comparison with rename detection off), including `node/rpc_fw.tl`. The file `lib/layout.tl` is identical on both bases, consistent with applying that patch alone. The labels cannot establish the measured tree. Give the verifier the tested tree or the exact patch and base before attributing the gain.

https://github.com/tempoxyz/tempolang/commit/92c47eb0f8a055e39dd09fcefc80e41ef42ef7fc

## Is the disabled build a valid baseline?

**TempoLang, December 3.** A new option for asynchronous persistence landed off by default. The patch still adds two reads per pass through the writer loop (`src-tl/net/bstore.tl:884–890,1073–1090` against `cd296204:1015–1028`). In an unverified same-machine diagnostic with the option unset at 75 GiB, median throughput was 113,027 transactions/s in the parent and 106,511 with the patch (−5.8%). The revert message reports about 3% for a similar comparison. We cannot reconcile those estimates or attribute the cost to the reads.

https://github.com/tempoxyz/tempolang/blob/f2ca580c5f4a41b087ef596728a76421a13d2f87/src-tl/net/bstore.tl#L1073-L1090

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L268-L286

https://github.com/tempoxyz/tempolang/commit/6bc95451338e2b54d6ebcc11e74e27bc7fb2716e

The revert calls for finding the cause and demonstrating parity on one machine before reintroduction. Keep the unchanged parent for the verifier. Comparing only on and off in the patched binary would miss a cost shared by both.

## What did two accepted changes buy together?

Goempo measured cache retention, then parallel hashing on top. Between batches, `43525c3..a8c0120` changes only `FRONTIER.md` and `FRONTIER.jsonl`. We averaged the five times per arm in rows 37–38. On the same 20,000 blocks the first comparison took 44.6414 → 40.8580 s, the second 39.9298 → 37.5371 s. Subtracting the final mean from the first would credit the patches with 7.1043 s, including **0.9282 s between measurements of the same code**. The team explicitly disclaims a matched cumulative result.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl#L37-L38

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L56-L84

We could inspect the landed code at `e154047`. The measured hashing commit `a3bb5b8` was absent locally. Keep the two incremental decisions separate. If promotion depends on a cumulative gain, spend the next comparison on the original and integrated builds together.
