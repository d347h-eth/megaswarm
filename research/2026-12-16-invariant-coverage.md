# What can an armed invariant miss?

December 16, 2026 · Supports [adversarial verification](../methods/adversarial-verification.md#turn-evidence-into-assignments)

**Our synthesis.** An invariant is armed when it makes an assertion. A passing check on the total can miss an invalid first step. Before adding explorers, ask a verifier to show which part of the promise the check could reject.

## Who gets the next case?

List the required behaviors before dispatch. For each, keep the build, mode, triggering event, subject, observation and expected verdict. Count how many of those behaviors the verifier can settle. One check can combine several promises.

- **The check is unavailable.** Confirm the version and mode. Give one harness owner any missing capability.
- **The trigger never happened.** Give one [scenario author](../methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) the last witnessed event. Add explorers only for distinct histories a fixed judge can distinguish.
- **The trigger happened.** Give missing observations to the harness owner. If a known violation passed with complete evidence, assign a [check repair](../methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior). Suspend dependent approvals and challenge both judges on the same cases.
- **The check fired.** Have an independent verifier rule out a bad starting state or false alarm. Give one implementation owner the first reproduced violation on an unmodified build. Keep planted cases with the verifier.

Stop widening the search when the required cases are settled, attempts repeat a shared gap or review capacity runs out. [Withhold acceptance](../operation.md#protect-the-decision) for unresolved requirements.

## Can the checks be written in parallel?

**Reported integration.** Tempo introduced a registry so new models could reuse one reader. Later, five proposals for different areas each conflicted with a merged change and with one another. The team combined all five on one branch, reconciled reader interfaces and exclusions, and regenerated the catalog. The report identifies no agent assignments.

**Our proposal.** Give [one owner](../methods/parallel-implementation.md#should-the-software-change-before-adding-writers) the reader, registration and shared tests. Demonstrate a shared observation on one case before dispatch. Other writers return local predicates, required observations and paired passing and failing examples. The verifier repeats each pair through the combined runner.

Tempo commit messages, lines 6–10 and 5–15, 36–48 respectively.

https://github.com/tempoxyz/tempo/commit/a3039ffa62af06185c7c4679e81b18ab2a1b13e3

https://github.com/tempoxyz/tempo/commit/16e4740df51b6c2c588c482b86d2788c149e8fc7

## Could the first debit overdraw the account?

**Source review.** Tempo's `TEMPO-TIP20-TRANSFER-EVENTS` checks each token once per transaction if named by net storage changes or logs. It skips system steps outside transactions. It reconciles net changes with ordered events and checks intermediate balances where it knows the starting value.

**Test expectations.** Two balances start at 10. A receives 10 from B and sends 13 back. The check arms and holds. Reverse the order and the first debit overdraws A. The check fires even though the final balances agree. Separately, the engine's scripted lifecycle requires every applicable token check to arm.

**Limit.** In another fixture A sends 13 and receives 13 back in one transaction. The test expects the check to arm and pass. Unchanged balances have no opening value in the supplied changes, so only the net movement is checked. Across two transactions the engine retains both changes. These are synthetic cases.

**Proposed control.** Independently record A starting at 10 and B at 20. Replay the two events of 13 in both orders. We predict the current check alone passes both. To credit overdraft detection, require a pass when B pays first and a failure on A's debit when A pays first. Repeat the latter without A's opening value and [require an incomplete verdict](../methods/deterministic-simulation.md#can-the-judge-catch-the-defect).

Tempo paths start at `crates/`. The cited code matches across the pre-series revision and the consensus proposal. We ran no upstream code and established no product defect.

https://github.com/tempoxyz/tempo/tree/7587e586b0bd22341b9ef7b1409e34cca6d210d3/crates

https://github.com/tempoxyz/tempo/tree/c4e6bd50f78e30d66920787ca54aad77da151231/crates

`fuzz-engine/src/execute.rs:675–723`, `fuzz-engine/src/state.rs:408–410`, `fuzz-engine/src/invariants/mod.rs:54–76,210–218,250–254`, `invariants/src/tip20/checks.rs:88–143,188–221`, `invariants/src/tip20/mod.rs:658–699,713–728`, `fuzz-engine/src/tests.rs:453–479,1376–1379,1578–1598`.

**Reported false alarm.** The same judge once interpreted a mint to the zero address as a mint followed by a burn. The team changed the judge to read the next related event. The report concerns versions before T3, now excluded by the T13 minimum.

https://github.com/tempoxyz/tempo/commit/9634fed25ed0b19d7d7680c949a1706181a4086f

Commit message lines 3–12. `invariants/src/tip20/mod.rs:208–242,707–712` retains the distinction.

## What belongs in the denominator?

**Catalog recount.** The generated catalog has 134 distinct IDs. The transfer event and call checks share five earlier IDs under `covers`. Four checks belong to areas marked `unrun`. From registration we infer 130 checks plus five view counters and one trace counter on the main chain. Zones omit five more areas, leaving 54 checks plus two counters.

`invariants/INVARIANTS.md:3–142`, `invariants/src/lib.rs:129–154,195–258,331–347`, `fuzz-engine/src/engine.rs:103–106,153–164`, `fuzz-engine/src/ffi.rs:68–88`, `fuzz-engine/src/invariants/mod.rs:36–45,133–162`, `zones/fuzz-harness/src/engine.rs:73–78,96–107`.

**Eligibility.** Only `State` and `Blockchain` execute blocks. The main chain's `Transaction` mode decodes and identifies the sender. `TEMPO_FUZZ_INVARIANTS=0` disables checks without changing the catalog. Only blocks from T13 onward qualify. Check ranges include the start and exclude the end. Runtime gates narrow this further. The zone test expects an empty signature to arm `TEMPO-SV-SIZE` once at T14 and never at T13, when the service is absent.

`fuzz-engine/src/execute.rs:68–98,120–149`, `fuzz-engine/src/invariants/mod.rs:25–28,99–108,186–194`, `invariants/src/lib.rs:274–278`, `invariants/src/signature_verifier.rs:39–50,200–224`, `zones/precompiles/src/lib.rs:362–383`, `zones/fuzz-harness/src/tests.rs:418–438`.

**Judgment.** The library counts each subject sent to the judge as `evaluated`, each verdict as `armed` and each broken verdict as `fired`. An approval event alone reaches the transfer judge and gets no verdict. The engine sums by ID and omits zero evaluations. A positive total leaves the exact passing step unknown. Failures carry scope, subject and detail. Execution can continue after a failure. `FUZZ_ACCEPT` confirms output delivery. Trace counters measure retention. A failed view can fire under its own ID before the intended check runs.

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/Cargo.lock#L6670-L6672

https://github.com/tempoxyz/invariants-core/tree/bce1dca9752dd8ab9739efeb911db6919541144c/src

Library `meta.rs:7–18,32–39`, `check.rs:103–110,259–284,302–312`. Tempo `fuzz-engine/src/execute.rs:419–438`, `fuzz-engine/src/invariants/mod.rs:270–281`, `fuzz-engine/src/invariants/reader.rs:99–107,156–158,171–198`, `fuzz-types/src/lib.rs:13–19,261–275,297–321`.

**Incomplete runs.** If execution needs a value absent from an exact starting state, the block fails with `IncompletePreState`. If only an extra check needs it, execution can succeed with one evaluation and zero verdicts. A rejected block can contribute counts from earlier transactions while omitting their receipts. If an invariant failure prompts a recheck that finds a broken starting state, `BrokenPreState` and the starting failures replace the outcome.

`fuzz-engine/src/execute.rs:188–206,278–310,375–404,499–504`, `fuzz-engine/src/tests.rs:540–554,721–762,1664–1675`.

**Earlier campaign.** The registry commit (`a3039ffa`, message lines 36–43) reports 7,062 inputs, all 15,745 transaction traces retained and no firings. One check, `AMM5`, armed 92 times out of 100. The other eight remain unexplained.

## When can the lead retire a check?

**Our proposal.** Confirm which versions the owner still requires. Compare the old and new judges on that common scope and name the cases losing protection.

**Reported comparison.** Tempo raised the minimum to T13. We counted 146 catalog IDs in the parent and 134 afterward. All 12 removed checks expired before T13. The team reports comparing 5,484 Tuner inputs across T11–T15. For the 3,230 entirely at T13 or later, per-check counts, firings, error classes, rejection reasons and receipt counts matched. The runner deliberately skips checks on older blocks. We found no paired outputs to verify this report. Detection effectiveness and the benefit of additional agents remain open.

https://github.com/tempoxyz/tempo/blob/fa55151e8070d2e6def0f6c715c80c711c3338d2/crates/invariants/INVARIANTS.md#L7-L152

https://github.com/tempoxyz/tempo/commit/6648604da5147dcae99f1cf9a8360441fdfc0cd4

Commit message lines 6–16, 34–55. `fuzz-engine/src/tests.rs:688–719` specifies the boundary for a mixed input.
