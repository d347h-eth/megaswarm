# When should a swarm use stateful property-based testing?

December 16, 2026 · Evidence for [adversarial verification](../methods/adversarial-verification.md#did-the-agent-produce-the-intended-state).

**Our synthesis.** Keep a fixed case when one history settles the claim. Use stateful property-based testing to discover which sequence of calls breaks a rule. A runner varies operations and arguments, preserving state between calls and checking the rule as it goes. Add [deterministic simulation](../methods/deterministic-simulation.md#would-a-fixed-case-settle-the-question) if the order of pending tasks, messages or timers also matters.

**Tempo's two-call regression should end in a rejected rotation.** A successful rotation of a validator through this fixture's handlers needs at least 17 calls. Even then, one check could accept the wrong set of active validators.

We compared Tempo PR 9920 at `c4e6bd50f78e30d66920787ca54aad77da151231` with its ancestor `7587e586b0bd22341b9ef7b1409e34cca6d210d3`. The cited December files match. We ran no upstream code and found no matching trace, agent handoff or comparison with solo work.

## Did the regression reach rotation?

**Retained evidence.** A February 17 test describes two calls as a shortened invariant failure. It skipped when `isTempo` was true and counted migration indices up from zero. By March 13 the same inputs selected index 14 first, with migration counting down. The original failing assertion and runtime remain unknown (`tips/ref-impls/test/invariants/ValidatorConfigV2.t.sol` at `de556e6d` lines 51–90, 773–783, 835–836, 1247–1261 and `3b4b1b71` lines 65–96, 840–851, 907–911, 1320–1334).

https://github.com/tempoxyz/tempo/blob/de556e6d5e8d89df8abdbaabec7380fc072de15f/tips/ref-impls/test/invariants/ValidatorConfigV2.t.sol#L1247-L1261

https://github.com/tempoxyz/tempo/blob/3b4b1b713dc9af8e88d1032623690508308d7c2a/tips/ref-impls/test/invariants/ValidatorConfigV2.t.sol#L71-L96

**Predicted December replay of `test_regression_migrateAndRotate`.** Assume empty registries, positive block height and successful setup on a fork supporting migration. Solidity lines refer to `tips/verify/test/invariants/ValidatorConfigV2.t.sol`. Rust lines refer to `crates/precompiles/src/validator_config_v2/mod.rs`.

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/tips/verify/test/invariants/ValidatorConfigV2.t.sol#L1524-L1538

1. **Prepare.** The suite targets its own contract, which defines 11 handlers, and supplies no explicit selector list. Setup writes the V1 owner directly and creates five funded actors, a pool of 500 addresses and 15 V1 validators. It deactivates indices 3, 7 and 11. The test's own record of expected values, called ghost state, starts with no V2 entries (Solidity 19–105, 320–415, `tips/verify/test/TempoTest.t.sol:88–90`, `tips/verify/test/invariants/InvariantBaseTest.t.sol:126–150,331–352`).
2. **Migrate.** Caller seed 9,080,296,786,710 gives remainder 2 modulo 4 and 10 modulo 100, selecting the next index and the V1 owner. The separate index seed goes unused. V1 index 14 should become active V2 slot 0. The handler compares activity against V1 but copies the endpoints from V2 itself (Solidity 961–1041, Rust 870–890, 910–996).
3. **Try rotation.** Caller seed 10,000,000,000 selects the owner. Its top byte is zero, so the handler proceeds even before initialization. Slot 0 is the only active choice. Rust should return `NotInitialized`. The handler accepts that and other known errors, including `InvalidSignature`. The test calls `invariant_validatorConfigV2Global`. Its migration check `VALV2-24` skips the snapshot lookup because the expected key still matches V1 (Solidity 221–232, 274–313, 337–347, 840–875, 943–956, 1107–1125, 1449–1477, Rust 67–72, 691–705).

## What would test a successful rotation?

**Proposed control.** Repeat `handler_migrateValidator(0, 0)` fifteen times. Witness each append from V1 index 14 down to 0 since Rust can count a skipped entry as processed. Require `handler_initializeIfMigrated(0)` to initialize V2. Then `handler_rotateValidator(0, 0, 3)` selects the owner, slot 0, a fresh key and an IPv4 endpoint. The saved key seed 100,000 generates an IPv4-mapped IPv6 endpoint, rejected at T14 even after initialization (Solidity 115–122, 153–219, 405–415, 1060–1099, Rust 311–332, 923–955, 1009–1034, `crates/precompiles/src/ip.rs:69–81`, `tips/tip-1152.md:86–94`).

**Expected result.** TIP-1017 preserves the active slot and appends an inactive snapshot. Require 12 active validators among 16 entries, the new key at 0 and the original key at 15. Run the global check again. To check slot preservation alone, Tempo already has a fixed test rotating a newly added validator after two migrations (`tips/tip-1017.md:212–225,303–317,457–478`, `tips/verify/test/ValidatorConfigV2.t.sol:115–132,345–379`, Rust 715–757).

**What the judge sees.** The handler models both entries from the previous identity, new key and block height. Its count assertions compare ghost values. The global checks compare actual count, addresses, keys, indices and heights to those predictions. In a disposable test, change only the old key's `validatorByPublicKey` reply to show a zero deactivation height. We predict `VALV2-19` will accept the matching key, address and index. Require `VALV2-24` to reject the apparently active snapshot (Solidity 877–942, 1107–1164, 1394–1416, 1449–1477).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/tips/verify/test/invariants/ValidatorConfigV2.t.sol#L1444-L1477

**Can the wrong members pass?** TIP-1017 requires exact active membership in any order. `VALV2-15` checks length and active status. Vary only the list from `getActiveValidators()`. Reversing it should pass. Substituting the inactive snapshot should trip `VALV2-15`. Repeating one active entry in place of another should escape it. Have a verifier compare the entire unordered list against the expected members, reject duplicates and repeat all three controls (`tips/tip-1017.md:466–472`, Solidity 247–253, 1193–1219, Rust 291–302).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/tips/verify/test/invariants/ValidatorConfigV2.t.sol#L1193-L1219

## Which coverage claims transfer?

**March 20 report.** Tempo attributes missed success paths to unsuitable callers and incorrectly signed test inputs. It also corrected two expectations after rotation. Address lookup should find the active slot and the old key should survive in a snapshot. The authors report hitting 62 of 62 instrumented branches in five runs at depth 1,000. They say setup completed migration. The committed setup leaves migration and initialization to the fuzzer. The run's starting state remains uncertain (March file at `24dc3881`, lines 71–102, 271–287, 402–411, 1320–1371, 1445–1473).

https://github.com/tempoxyz/tempo/commit/24dc38814a580b3a73b088378973054851510166

https://github.com/tempoxyz/tempo/blob/24dc38814a580b3a73b088378973054851510166/tips/ref-impls/test/invariants/ValidatorConfigV2.t.sol#L71-L102

**Separate nightly failure.** On May 8 Tempo reported that splitting handlers raised the minimum SV2 count from 32 to 58 in ten runs at depth 1,000 with a fixed seed. On May 21 it reported nightly runs with zero SV2 coverage and removed the minimum checks. The December suite still requires zero violations. Track missing cases separately (`tips/verify/test/invariants/SignatureVerifier.t.sol:40–62,674–699`).

https://github.com/tempoxyz/tempo/commit/a9606245d0768d7d490139ae4e1b67adb07a353f

https://github.com/tempoxyz/tempo/commit/abcedc54220e97ce1de7aa29f66c5c701e69dddb

**December configuration.** The README suggests `fuzz500` to match CI. The Specs workflow requests patched Forge with local Rust precompiles and `forge test -vvv` under `default` and `next`. Its final check permits skipped builds and tests. The `default` profile sets T15 with 10 runs at depth 50. The `next` profile sets T16 without a separate depth. The `fuzz500` profile sets 500 runs at depth 500. Both explicit invariant settings enable `fail_on_revert`. Handlers can catch errors and return normally (`tips/verify/README.md:7–12,37–42`, `tips/verify/foundry.toml:1–25`, `.github/workflows/specs.yml:40–42,242–246,284–305,322–359`).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/.github/workflows/specs.yml#L298-L335

**Record the actual fork.** The validator invariant requests T2 inline for all three profiles. Setup switches to T14 if it detects T15 or later. Native dispatch exposes migration from T2 through T14. A job label leaves the effective fork open (Solidity 14–17, 73–77, `tips/verify/test/TempoTest.t.sol:57–74`, `crates/precompiles/src/validator_config_v2/dispatch.rs:15–49`).

## Can the model predict the disputed value?

**A copied value.** Tempo's transaction suite explicitly selects 74 handlers. `handler_multipleNonceKeys` picks one of five actors and two counters from disjoint key ranges. Failure on the first can end the attempt. On success the helper copies an increased counter into ghost state. The N6 check can detect a later change to that tracked key. A jump of two during the call could already be in both values. Predict the increment from the previous value and confirmed operation.

See `tips/tip-0001.md:237–241,307–311` and `tips/verify/test/TempoTransactionInvariant.t.sol:53–156,179–181,659–719`. Under `tips/verify/test/helpers`, follow `ActorManager.sol:9–12,64–73`, `GhostState.sol:10–14,176–187`, `HandlerBase.sol:183–202,405–428` and `InvariantChecker.sol:18–26,33–46,69–85`.

**An independent prediction.** Tempo's Rust `proptest_insert_remove_contains` generates 1–49 operations over 20 possible values so keys can recur. A separate vector predicts each insert or removal result before the call. Size and presence of expected members are checked at the end. To judge intermediate membership, compare after each step (`crates/precompiles/src/storage/types/set.rs:285–360,938–1000`).

## Which histories justify another agent?

**Proposed split.** First have one author [prove the setup](../methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) and a verifier [challenge the checks](../methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior). For claims about later operations, share the verified migration and initialization sequence, giving each explorer independent state. Keep a separate test for reaching initialization. One explorer tests repeated rotations of a migrated slot. Another varies whether ownership transfers before or after rotation. The snapshot should retain the address at rotation. Let one runner vary seeds (Solidity 783–821, 877–903, Rust 719–746, 833–857).

Keep the build, command, settings, initial state, seed, raw calls, decoded actors and slots, outcomes and first disagreement. Count skipped handlers, caught errors, successful transitions and checks separately. Missing evidence leaves the case open. Have the verifier replay from clean state and shorten only while the same transition and verdict repeat. Route a missed state to the author, a wrong verdict to the verifier and a confirmed violation to one repair owner. Stop when attempts repeat the same gap. Reserve time to recheck the original and controls on the integrated build.
