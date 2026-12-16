# When should a swarm expand or shrink a simulator?

December 16, 2026 · [Designing a project-specific simulator](../methods/deterministic-simulation.md#what-should-the-first-writer-build)

**Our synthesis.** Ask a verifier for two histories that should get different verdicts. If the judge cannot tell them apart, change what it observes. If a simulated component rules one history out, give one writer the missing interaction. When replacing a simulation with a direct check, ask who will still exercise the code that produces the disputed events.

We traced two Git histories. We ran no upstream code and found no record tying these changes to a particular division of agent work.

## When should a simulated component be replaced?

**Tempo reused a fixed test's controls.** Before the December 12 proposal, an actor test could already withhold persistence, then persist two blocks and require the third acknowledgment to wait. Commit `80ec6669` moved the harness out of the actor tests so both fixed tests and generated histories could drive the real executor against a simulated engine and block dispatcher (`mod.rs:29–38` and `actor/tests/mod.rs:11–21` under `crates/consensus/src/executor`).

https://github.com/tempoxyz/tempo/blob/07c2f8b8b8c71ce5fb479353c172b982a64f3885/crates/consensus/src/executor/actor/tests/finalization.rs#L96-L135

**Our prediction for a pair of controls.** A report must never claim a block ahead of delivery. Start at height 0, report 0 and finish at 1. In one history, report block 1 just before delivery. In the other, report it just after. Use the correct block hashes in both. We have no trace of an executor producing the premature report. Line numbers refer to `crates/consensus/src/dst/executor.rs`.

- **Original.** Both histories pass the block check. After delivering any remaining blocks, the runner compares each reported height with the final delivered height, 1 (`80ec6669:1–16,112–117,747–797,1246–1261,1450–1487`).
- **Next commit.** The harness records how many reports already existed at each delivery. The report for block 1 has index 1 counting from zero. In the early case, two reports already existed at delivery. Since 2 exceeds 1, the checker excludes that delivery and rejects the report. In the timely case only one report existed at delivery, so the checker accepts it (`5a58bf13:1013–1028,1296–1302,1478–1493`).

https://github.com/tempoxyz/tempo/blob/80ec6669d4b473c95487d7190771f89a16b01445/crates/consensus/src/dst/executor.rs#L1472-L1487

https://github.com/tempoxyz/tempo/commit/5a58bf139401d8f77a395212dd68e21a17ea2a56

The next change checks the block's durability at the instant of acknowledgment. Waiting for the collector to run could let another actor step hide a premature acknowledgment (`80ec6669:1028–1056` and `8a1d313d:654–692,1072–1112`). Both changes precede the restart tests.

https://github.com/tempoxyz/tempo/commit/8a1d313daf3693a8ad8a1143f535d7664bdae355

**Shared code, separate execution.** The team warns that building with the node enables real-time waits, preventing virtual time from skipping idle intervals (`80ec6669`, `crates/consensus-dst-harness/README.md:3–15`). The proposal adds a separate CI invocation for simulations.

https://github.com/tempoxyz/tempo/blob/c7b53298737c04121368cb5c494388f49d74c5dd/.github/workflows/test.yml#L251-L254

**When more observation cannot help.** Even after executor restarts arrived at `2d2f4454`, the scripted dispatcher [always supplied the parent before announcing the new tip](dst/tempo.md#why-the-first-simulator-misses-this-failure). The missing-parent repair at `38adc35b` precedes `e4fc7346`, which added Commonware's marshal and resolver as a second option. The marshal chooses which ancestors to fetch. This mode preserves the ordering rule by recording dispatch and checking it at publication (`executor.rs:299–334,1957–1970` and `executor/marshal.rs:142–193,391–427` under `crates/consensus/src/dst`). The proposals were open at the December 14 review.

https://github.com/tempoxyz/tempo/blob/e4fc734657f400a471097b72769a2c25201b7063/crates/consensus/src/dst/executor/marshal.rs#L142-L193

## What survives moving a check out of simulation?

**Nanocode's merged retry changes.** Cancellation can leave a retry pending. When the next call reuses that index, its failure could wrongly settle the abandoned retry. We traced `bin/nanocode-sim/src/antigravitydurable/retry.rs` across PR 1445. We count simulated sends returned by `retry::simulate` for one successful seed. Each epoch runs the agent under test.

https://github.com/nanocodexyz/nanocode/commit/d03d92b76ffebac6c764e53c8839b98b3c131152

1. **Expand.** The merge base tests one turn through two failed attempts and recovery (`6a469daa:68–97,149–193,222–245`). At `3418fc24` five epochs test recovery, two ways to exhaust retries and cancellation followed by either success or failure on the reused index. The last case adds a warmup call. We count `4 + 5 + 3 + 2 + 3 = 17` sends (`364–381,423–487,511–524,557–576,707–814`). The next commit reports 18 for its parent (`6ea3bffe`, message lines 3–5). We found no trace resolving the difference.
2. **Share setup.** At `6ea3bffe` the harness uses one agent for recovery, cancellation during backoff and a failed call reusing index 1. It now checks that the retry payload names that index. Six sends through the agent plus four in direct client checks give ten. A separate observer test supplies events directly (`415–512,514–564,614–669,673–736`).
3. **Separate two removals.** At `72cea174` the team reports reverting a special HTTP 503 classification and removing its canary. They also dropped the cancellation sequence while retaining a test for stale retries. Three recovery sends and four client sends remained (`244–386,422–492`). The commit reports catching the stale-retry mutation on all eight seeds.

https://github.com/nanocodexyz/nanocode/blob/3418fc247488ae9726545fc6ea18d98715640a2b/bin/nanocode-sim/src/antigravitydurable/retry.rs#L707-L814

https://github.com/nanocodexyz/nanocode/commit/6ea3bffe3f2ee34df1a7cf462947b188a40632e5

https://github.com/nanocodexyz/nanocode/commit/72cea17461166dfd93127715d6215c75be84ec07

**Why eight catches can represent one history.** The observer test runs before entering the seeded epoch. It supplies pending retries for indices 1 and 2, then a new start and failure for 1. The planted defect skips clearing index 1, so that failure would settle the old retry. Without the defect, only the later failure of 2 should settle a retry. This check needs no scheduler (`7cf552ee`, `bin/nanocode-sim/src/antigravitydurable.rs:350–355,1409–1415,1518–1523`).

The file merged at `b9094c49` matches `7cf552ee`. Client checks have grown to nine sends and recovery still takes three. This file no longer tests whether cancellation lands between attempts or whether the runtime emits a new start for the reused index (`retry.rs:187–192,254–312,337–417,452–534`). The observer source is unchanged since `d03d92b7`. Elapsed savings and coverage elsewhere remain unknown.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/antigravitydurable/retry.rs#L452-L521

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/types-core/src/events/observed.rs#L134-L175

## What can workers change independently?

**Our recommendation.** Give one worker a fixed test that can control the inputs to the disputed decision. Share those controls when adding generated histories. Check which build features govern the clock. If both paths lack evidence of when an event occurred, [assign the missing observation once](../methods/adversarial-verification.md#run-a-verification-wave).

One worker can test the consumer with supplied events while another checks whether the producer emits those events in the disputed order. Give both the same event identities. For the retry example, keep the direct observer check. If cancellation timing matters, retire the old case only after a verifier sees the replacement reproduce a retry, cancellation before the next send and reuse of that same index.
