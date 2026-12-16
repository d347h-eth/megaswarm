# When does a replay difference justify a repair?

December 16, 2026 · Evidence for [differential execution](../methods/parallel-implementation.md#differential-execution) and [checking the judge](../methods/deterministic-simulation.md#can-the-judge-catch-the-defect).

**Our synthesis.** Before splitting a list of failures among writers, trace one disputed value from production through capture, conversion and comparison. If all the cases lack the same evidence, assign one agent to recover it. Split repairs only when each violation reproduces independently under the intended conditions.

We compared Tempo's PR 9920 snapshot with its ancestor before the simulation series. The corpus tree and other source files cited below are identical at both revisions. Paths use the first revision. Historical results come from commit messages. We ran no upstream code and found no case logs tying a replay to an agent assignment.

https://github.com/tempoxyz/tempo/tree/c4e6bd50f78e30d66920787ca54aad77da151231

https://github.com/tempoxyz/tempo/tree/7587e586b0bd22341b9ef7b1409e34cca6d210d3

## What is worth capturing once?

**Reported measurements.** On 100,000 dense Moderato blocks with 8,745,524 transactions, Tempo reports 1,130 seconds to build the corpus. With one binary and 16 workers, two runs took 267 seconds each against the local database and 13.47 and 13.45 seconds from the corpus. We calculate that five replays would repay capture time if either path settled the question. These November 2 timings cover different checks. They tell us little about current throughput or the benefit of adding agents.

https://github.com/tempoxyz/tempo/commit/3dcfe402cf8b9871f019bba5d8381cd686a0151c (Status)

**What the archive confirms.** Tempo builds a corpus by executing each accepted block on its parent state. It records the block and senders, prior values for keys read or changed, code references and historical block hashes. Capture checks changes against archive records and affected values against the canonical post-state. It reproduces the block and individual transactions from the record. The capturing executor supplies intermediate results, including receipt and outcome digests. Agreement alone cannot settle a rule both builds share (`crates/corpus/src/exec/capture.rs:62–175,220–256`, `crates/corpus/src/types.rs:194–239`).

**Can one transaction settle it?** Block replay checks recorded changes and post-execution rules. Standalone replay restores the saved executor counters and applies earlier recorded changes even for omitted transactions. Keep the whole block for admission under cumulative limits because some internal counters cannot be restored. Shadow comparison against a proposed rule change also requires block input (`crates/corpus/src/exec/block.rs:196–215,320–341`, `crates/evm/src/block.rs:367–399`, `bin/tempo/src/corpus.rs:105–110`).

## When must the owner reacquire state?

**Reported loss.** From the T14 upgrade, an account extension can hold a configuration commitment. Older records could still decode while missing extension writes. Tempo recommended recapturing Moderato from block 45,680,169, the start of the November 25 fill, through the published tip. We could not verify that refill.

https://github.com/tempoxyz/tempo/commit/e855271fb5e2ea99e96a3cc475dd4d38af2b51da

**Trace both consumers.** Historical replay preserves the extension in initial accounts and transaction changes. It compares the changes against the record. The fuzz input for the same block carries the header, transactions, senders and `PreState::Exact`. Its accounts have balance, nonce, code and storage. The type has no extension field. A fresh capture can restore historical evidence while conversion still loses it (`crates/corpus/src/types.rs:118–152,272–275,410–458`, `crates/corpus/src/exec/db.rs:152–165,283–299`, `crates/corpus/src/fuzz.rs:295–354`, `crates/fuzz-types/src/lib.rs:89–96`).

**Our handoff.** Preserve the old case. Have the verifier compare the disputed value in the archive, stored record and actual runner input. If the record lost a write, give the affected interval to the corpus owner and [recheck decisions based on it](../methods/competitive-implementation.md#when-the-evidence-changes). If only conversion loses it, use historical replay for that claim and give the missing representation to the harness owner.

## Did the candidate reach the decision?

**Reported limit.** On a development node, every T13 block tested under T14 was inconclusive. The proposed upgrade read the configurable account precompile before executing transactions. The historical inputs lacked that account. The executor still requests it. Capturing the same canonical reads again could leave every worker blocked. Obtain the extra value or evidence of absence at that same parent and recheck both paths (`crates/evm/src/block.rs:274–292,898–900`, `crates/corpus/src/exec/db.rs:88–102`).

https://github.com/tempoxyz/tempo/commit/0fe724b50121a0d82c4594d2bec225ae42a57fb2 (Validation)

**Prediction from the pinned rules.** Shadow replay first verifies the historical block. Both supported candidates, T14 and T15, have a `skip-header-checks` rule introduced by that fork. Blocks already at or past the candidate are skipped. Every eligible comparison therefore assumes at least one header verdict and counts it as expected. A clean comparison yields `Expected`. Plain `Match` is unreachable with these files. Even `--fail-on-findings` permits skipped blocks (`crates/corpus/src/exec/replay.rs:427–430,738–766`, `crates/corpus/src/exec/shadow/expectations/mod.rs:178–206`, `crates/corpus/src/exec/shadow/expectations/t14.json:14–18`, `crates/corpus/src/exec/shadow/expectations/t15.json:31–35`, `crates/corpus/src/exec/shadow/mod.rs:99–112`, `crates/corpus/src/exec/shadow/analysis.rs:34–67`, `bin/tempo/src/corpus.rs:180–204`).

**A separate control.** T15 requires execution to check the next validator set at an epoch boundary against initialized parent configuration. Shadow setup clears the proposer, which bypasses this check. In the executor test, block 4 ends a five-block epoch. With the proposer present, the correct set must pass and a wrong set must trigger a parent-state mismatch. Without the proposer the wrong set passes this step. Have the verifier require both outcomes with the proposer present (`tips/tip-1158.md:71–97`, `crates/corpus/src/exec/block.rs:275–292`, `crates/evm/src/block.rs:487–527,1681–1769,1817–1831`).

**Would exporting the block help?** Tempo reported five epoch-boundary divergences in the fuzz harness. The harness copies chain ID and fork schedule onto the development chain. Its epoch lasts 302,400 blocks against 21,600 on Presto and Moderato. Only one in fourteen network boundaries meets the development height test. For example, the formula at height 302,399 gives next epoch 14 on the network and 1 in the harness. We lack the five inputs to attribute each discrepancy (`crates/corpus/src/fuzz.rs:269–293`, `crates/fuzz-engine/src/chain.rs:13–46`, `crates/chainspec/src/genesis/dev.json:22`, `crates/chainspec/src/genesis/moderato.json:22`, `crates/chainspec/src/genesis/presto.json:26`, `crates/evm/src/lib.rs:303–311`, `crates/evm/src/block.rs:498–502,537–540`).

https://github.com/tempoxyz/tempo/commit/1e0c2aa5508de61d155f0f360cac93f4ff6abe33

## What can the swarm reduce?

**Reported practice.** Tempo describes an advisory minimized subset for the merge queue and full historical replay for releases. The workflow submits a replay event. We could not verify the external run, minimization algorithm or selected blocks. A block list records a checkpoint. The reader selects sections by the first block's parent when available, so the same list can select blocks after a refill. Preserve the snapshot, selected IDs and case hashes with both builds and their rules (`.github/workflows/network-e2e.yml:168–213`, `crates/corpus/src/fuzz.rs:356–399`).

https://github.com/tempoxyz/tempo/commit/6648604da5147dcae99f1cf9a8360441fdfc0cd4 (Why)

**Can the smaller case still check the property?** Coverage collection can disable invariants. Even with checks enabled, compare two tests of the same liquidity mint. On development genesis, the `TEMPO-AMM-EXIT` probe simulates a withdrawal and the test expects the check to pass. With only the state the mint read, the probe needs an extra read. Execution still succeeds. The test expects one subject evaluated, zero armed and zero failures. The check never applied. In a transfer test, removing a slot needed by execution itself produces `IncompletePreState` (`crates/fuzz-engine/src/invariants/mod.rs:1–6,25–28`, `crates/fuzz-engine/src/tests.rs:212–216,526–554,1244–1266,1664–1675`).

**Our selection rule.** Let one runner try a short list first. Protect known regressions, rare transitions and their passing neighbors even when they add no new code coverage. Drop a duplicate only after the verifier sees the same obligation exercised by a retained case with checks enabled. Reserve a fresh interval outside tuning and add separate cases for behavior absent from accepted history. [Shorten one failure](dst/nanorust.md#what-must-survive-reduction) only while preserving the disputed operation, relevant inputs, first differing field and both observed values. Keep the original for acceptance.

## Who gets a mixed result?

**What shadow compares.** The candidate runs each transaction from the recorded executor state. Both views advance by the canonical transaction changes. Candidate setup survives on untouched fields. If a differing transaction's canonical rerun disagrees with the record, stop and resolve the baseline. Otherwise the judge compares outcome, output, ordered logs and net state changes. A gas difference alone raises no finding. The fee exception for a changed slot requires equal values at hook entry and evidence for both final writes. A test leaves a storage change unexplained even though a fee hook wrote that slot (`crates/corpus/src/exec/shadow/mod.rs:151–229`, `crates/corpus/src/exec/shadow/analysis.rs:82–121`, `crates/corpus/src/exec/shadow/expectations/mod.rs:124–170,572–588`).

**Prediction from two fixtures.** Suppose the first transaction needs uncaptured state and the second differs only in outcome, an unexpected revert. With pre-block and post-block effects matching, expect three of four boundaries evaluated, one unexplained difference and a block verdict of `Findings`. The same missing read without the revert would yield `Inconclusive`. Recover the full evidence before dispatch because the report shows at most eight samples per block (`crates/corpus/src/exec/shadow/analysis.rs:20–50,82–121,142–163`, `crates/corpus/src/exec/shadow/expectations/mod.rs:680–713,730–742`).

**Our dispatch.** Give the first read to the corpus owner. The verifier can investigate the second transaction in parallel if the required behavior is defined on that historical prefix. Derive the expected effect independently and check any exception against a nearby incorrect effect. For a claim about successive candidate actions, require the candidate to produce its own prefix. Assign one writer per confirmed cause. Repeat the original cases and [controls](../methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) on the combined build without corrections. Leave unresolved comparisons open.
