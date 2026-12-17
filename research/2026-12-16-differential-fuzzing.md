# When is a differential fuzzing failure ready for a repair owner?

December 16, 2026 · Supports [differential execution](../methods/parallel-implementation.md#differential-execution) and [adversarial verification](../methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior).

**Before assigning a divergence, check that both harnesses reached the disputed decision from equivalent inputs and exposed the relevant effect.** One owner can resolve a shared setup error. Have an independent verifier check the reference and the comparison before splitting repairs.

We inspected TempoLang at `2bf936ba925554f72f92a017c396aa3cfaeee8b7` and Tempo at `7587e586b0bd22341b9ef7b1409e34cca6d210d3`. Unless otherwise dated, the cited Tempo files are unchanged in the PR 9920 snapshot `c4e6bd50f78e30d66920787ca54aad77da151231`. We decoded saved fixtures and recalculated starting roots. We ran no upstream code and found no trace of an independent repair handoff or comparison with solo work.

## What can a matching state root miss?

**A transaction with no net effect.** Tempo's October report of eight blocks replayed against development nodes explicitly left subblock system transactions untested. On December 1 TempoLang reported that its Tuner driver rejected a block which Tempo executed successfully for zero gas. The driver computed outputs in build mode, where the builder refused system transactions. The repair let the driver validate and execute one already present in the supplied block (`src-tl/drivers/tuner_harness.tl:355–359`, `src-tl/node/import.tl:2142–2150,7718–7743`).

https://github.com/tempoxyz/tempo/commit/3bde631dcf98dbf44ae104f6a53e1cf20f4ca785

https://github.com/tempoxyz/tempolang/commit/dda26f82f70d4ea76c64e7ea24947a9bc266ac82

**Which rule applied?** The test script describes T12 seeds. The commit describes four initial cases and a fifth regression. We decoded the raw block at line 328 of the expanded `tests/tuner/vectors/block_system_tx_t3.req.gz`. Lines 8–9 schedule T3 at the block's timestamp of 1,776,780,000 and T4 at 1,778,767,200. The single transaction carries an empty metadata list and block number 1. The expected output records one successful receipt, zero gas, empty logs and identical starting and ending roots. A checker comparing only roots could miss an omitted transaction.

TempoLang field positions and fork lookup are in `src-tl/node/tempo.tl:62–77,108–112,238–241`, `src-tl/exec/gas.tl:112–133` and `src-tl/node/import.tl:492–518,1594–1657`.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/tuner/vectors/block_system_tx_t3.out#L1-L4

**Proposed control.** Require that receipt on T3. TIP-1046 changes the rule at T4. With a valid T4 header, require rejection specifically for including metadata. Omit that transaction, rebuild the header and require acceptance. Tempo separately tests acceptance and T4 rejection in `crates/evm/src/block.rs:2077–2094,2328–2347`.

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/tips/tip-1046.md#L73-L77

**Test the detector.** TempoLang's mutation restores refusal and requires the named fixture to differ. We predict `K 0 29 0` (block 0, system transaction error, transaction 0). Require that exact rejection. A separate balance control ignores process failure and checks only whether two output lines changed. If both lines were missing, the control could pass. Require both roots and a completed run before comparing values (`tests/bugrev/tuner_system_tx.rev:1–13`, `tests/bugrev/run.sh:174–184`, `src-tl/node/import.tl:32–61`, `src-tl/drivers/tuner_harness.tl:259–283`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/tuner/run.sh#L2-L40

## Can both sides still replay a saved case?

**Save the actual starting state.** The five fixtures preserve translated requests and expected driver outputs. The `tuner` test group runs the driver alone (`scripts/test.sh:1414–1425`). For the four requests with a block, we hashed slot keys and addresses with Keccak, built storage tries from nonzero slots and built the account trie from RLP-encoded nonce, balance, storage root and code hash. All four starting roots matched the saved `G` lines.

Code matched at all 25 addresses in Tempo's November 26 development genesis. One contract changed by November 30. At `0x5ad1000000000000000000000000000000000000` the code grew from 28,248 to 28,284 bytes and reached 32,506 at the December 11 pin. Substituting only the December code moved the T3 root from `3c8e729e` to `bf3db5d2` (prefixes). Code agreement alone cannot identify the original reference build.

Compare the following allocations with line 305 of the expanded `block_system_tx_t3.req.gz` and `block_txs.req.gz`, and line 197 of `state_transfer.req.gz` and `state_invalid.req.gz` in `tests/tuner/vectors/`.

https://github.com/tempoxyz/tempo/blob/023a76d2b424d98e2a9dceca20fe1f3b082edace/crates/chainspec/src/genesis/dev.json#L401-L404

https://github.com/tempoxyz/tempo/blob/4ad0afa9cc9d0348a8fe145dceaf3ef5c2b5b657/crates/chainspec/src/genesis/dev.json#L401-L404

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/chainspec/src/genesis/dev.json#L402-L405

**Using the saved accounts as overrides on the December allocation would fail.** Tempo replaces listed accounts whole and rejects changes to genesis code. Set one common allocation before execution. Independently compare the resulting state after overrides. Record the epoch length and resolved fork separately. Tempo can move a context header's timestamp to fit a fork. Tempo includes T16 while this driver accepts ordinals only through T15 (`crates/fuzz-engine/src/engine.rs:21–44,153–175`, `crates/fuzz-engine/src/chain.rs:13–45,62–78`, `crates/hardfork/src/lib.rs:252–260`, TempoLang `src-tl/node/import.tl:109–111,423–448`).

https://github.com/tempoxyz/tempo/blob/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates/fuzz-engine/src/state.rs#L293-L325

**Did the operation run?** In October Tempo reported rejecting about 80% of Tuner state and blockchain inputs before executing a transaction. Merging account slots left stale balances. After allowing whole replacements, a 60-second state comparison reported 7,549 edges on main and 11,126 on the branch, with zero findings. A separate November report counted 91% of precompile calls in transactions that never executed. The denominators differ. For a transfer claim, count transfers that actually ran on both sides. Keep earlier refusals for a separate validation question.

https://github.com/tempoxyz/tempo/commit/a6928b3315a94f1b61831f0a1855db90515ca583

https://github.com/tempoxyz/tempo/commit/848046fb980cfcb150f380a90c1045a68de682c1

## Which observations overlap?

**Tuner as documented.** TempoLang describes a shared library translating binary inputs into driver requests. It names Rift as the campaign runner. In the documented alternative, `tl-campaign` retains inputs reaching new edges in the first harness and saves `input.bin` and `reason.txt` per divergence signature. The first harness's edge count cannot establish what the second exercised. We could not inspect Tuner's runner, adapter or comparison rules. The example command supplies no campaign result.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/FUZZ.md#L3-L70

**Check the loaded versions.** Tempo's November 26 types used schema 6. TempoLang describes comparing state roots. On December 10 Tempo introduced schema 7 to support comparing per-block receipt roots and block access list hashes instead. The driver emits neither directly. Capture both libraries' reported capabilities, verify schema compatibility and require evidence of the fields actually compared (`crates/fuzz-types/src/lib.rs:16–22,296–334,428–449`, `crates/fuzz-engine/src/ffi.rs:68–92`).

https://github.com/tempoxyz/tempo/blob/023a76d2b424d98e2a9dceca20fe1f3b082edace/crates/fuzz-types/src/lib.rs#L21-L22

https://github.com/tempoxyz/tempo/commit/c2f47a620ca989beb8136ef3b74b11f8265614ef

**Proposed comparison for these sources.** Keep the raw results alongside each narrower verdict.

- For transaction decoding, compare type and recovered sender with the sender field left unset. Tempo can accept a supplied value without recovering it. The driver's transaction path attempts recovery. Neither path executes the transfer.
- For execution from common genesis, compare the applied block prefix, ordered receipt status, gas used, cumulative gas, logs and final state root. The T12 case (`tests/tuner/vectors/block_txs.req.gz:17,328` expanded, `tests/tuner/vectors/block_txs.out:1–48`) has 45 receipts, 20 with status zero, in one applied block. Tempo distinguishes halts from reverts and carries return bytes. The driver exposes only status for that distinction. TempoLang documents empty return data, refusal of exact partial states and no invariant checks. Test those obligations separately.
- For rejection, distinguish a failed call to the library from a decoded outcome. Tempo's buffer sizing test gets `FUZZ_REJECT` and succeeds on retry. The driver can report a request error and exit zero. Record the last rejection on the calling thread before another input overwrites it.

**Did they stop at the same check?** Tempo decodes and recovers one block at a time during preparation. The driver decodes all blocks before checking any sender. With multiple invalid blocks, these paths could surface different first errors. Isolate each refusal before assigning a repair. The adapter's handling of this case remains unknown.

**What can both omit?** Neither harness checks the header against a parent. Give a disputed parent link to a verifier who can exercise normal block import with a known parent. Repeating the same comparison cannot settle it.

See Tempo `crates/fuzz-types/src/lib.rs:238–249`, `crates/fuzz-engine/src/execute.rs:120–149,208–215,227–233,323–345,375–403,465–478`, `crates/fuzz-engine/src/tests.rs:481–500,526–538,832–844`, `crates/fuzz-harness/src/tests.rs:80–104` and `crates/fuzz-harness/src/lib.rs:101–117`. See TempoLang `src-tl/drivers/tuner_harness.tl:30–65,86–95,156–193,231–257`.

## Who gets the next assignment?

**Check both sides.** In a separate Lean versus compiler comparison, TempoLang attributes three disagreements in 1,000 programs with call depth enabled to one compiler bug. In another regression, D2, the Lean parser hid a local variable and returned zero where the native program correctly returned 42. Reprinting could move the triggering token. The runner reads the original text. Its general reducer can preserve the same mismatch category while changing exit values (`lean/examples/d2_match_local.tl:1–6`, `lean/Main.lean:225–230`, `lean/Tl0/Diff.lean:105–134,265–284`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/lean/README.md#L170-L183

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/lean/README.md#L215-L240

**Megaswarm handoff.** Save both builds, adapter, schema, command, settings, original bytes, translated requests, last agreement and first differing values. Give setup drift to the harness owner. Have the verifier derive the expected effect independently, replay both sides and [check any reduction](dst/nanorust.md#what-must-survive-reduction) against the same disputed decision. Assign one writer per independent cause. [Recheck the integrated build](../methods/deterministic-simulation.md#when-should-the-swarm-spend-more) on the original, reduced case and controls.

Let one runner vary seeds. Add an explorer when a missed decision calls for a different generator. If several assignments need the same missing observation, fund that first.
