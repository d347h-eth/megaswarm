# Did the second marketplace observation cause new work?

This exercise applies the Commonware research in `research/2026-12-14-commonware.md` to ArtGod's existing `newer-source-race` case. It follows the simpler exercise in `playbooks/artgod-first-campaign.md`.

**Question.** Can we tell the difference between an old validation completing correctly while newer work stays pending, and a run that happened to start another validation for some unrelated reason?

A final price and an empty queue can look identical in both cases. The evidence must cover the interval after the old proof commits and before a new proof can repair any mistake.

## First pass with the saved recording

At review the worktree for `feature/deterministic-system-testing` was `$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing`, at `650a783e`. Commands and file names here are relative to that worktree. The saved guest was built from `12a15b51d6407654f9b4e907572663d6aab0106c`. Use the guest revision for source comparisons.

The retained receipt is `tmp/dst-grill/vm-verification.json`. From a prepared checkout the existing reader can inspect the execution with `yarn simulation inspect --run tmp/simulation-qemu/run-rWvjnK`. If the local recording is absent, restrict the review to source. This is a historical case, so a later source revision needs a fresh recording for qualification.

### Assignment for a fresh session

```text
Read only. Use one lead and at most three independent reviewers. No file
edits, worktrees, VM launches, new test executions or live service calls.

Review ArtGod's newer-source-race case at the revision in the saved
receipt. Separate the setup, the rule that must hold, and the evidence
needed to distinguish it from ordinary duplicate input.

One reviewer derives the rule and its preconditions from the domain
contract and the real intake path. Find the exception most likely to
make a repeated marketplace response produce different behavior.

A second reviewer reads only the saved execution and reconstructs the
observed order of events. Identify the first observation that rules out
the old proof satisfying the newer requirement.

The third reviewer checks the evaluator. State which bad observations
the existing tests already reject. Design one matched control that
would establish whether the setup depends on the intended input.

The lead reconciles the three answers. Report what the run demonstrated,
what was inferred, and the smallest remaining comparison. Stop there.
```

## What the recorded case establishes

The scenario starts with an unsigned OpenSea REST listing. Its first response omits a venue price summary. The next response supplies the summary for the same terms without changing the canonical price. The original validation reply is held while that change enters the system.

I checked the report hash and both serial log hashes against the local receipt. The `newer-source-requirement` checkpoint records four observations.

1. **Original.** Generation 1 was pending under lease version 1. No proof had completed.
2. **Admitted.** Generation 2 was pending under the same lease. Its required time had advanced by 6,000 ms. The placement change ID went from 1 to 3. That gap in identifiers does not count changes for this order.
3. **Old completion.** With the fresh response still held, the stored proof was 3,882 ms earlier than generation 2 required. Generation 2 was still pending, now under lease version 2.
4. **Fresh completion.** A distinct proof was 1,748 ms later than the requirement. The pending flag cleared. The order and chain revisions stayed at zero throughout.

The time differences express proof eligibility against the required timestamp. They are not measurements of RPC latency. The run reported successful replay, disk parity and property checks. I inspected the existing record without launching another VM.

### Where the code establishes those distinctions

- `docs/development/07-deterministic-system-testing-scenarios.md` describes the generation-only race and the ordinary repeat poll.
- `scripts/simulation/guest/newer-source-race.mjs` lines 202–254 establish the initial input, lease and transport window. Lines 277–314 identify the material observation. Lines 316–391 separate older proof completion from final settlement.
- `indexer/src/infra/offchain/sqlite-orderbook.ts` lines 362–397 and 534–548 distinguish an ordinary identical poll from pending changes, stream input and exceptional confirmation work. Check the active freshness conditions before treating the poll as a control.
- `indexer/tests/order-validation-demand.test.ts` exercises admission during RPC and the second validation at the domain and persistence boundary.
- `scripts/simulation/guest/newer-source-race.test.mjs` lines 314–339 supply incorrect observations to the checker. They cover premature clearing, changing the required time, rolling the generation back and settling with an insufficient proof.

## Proposed control for a separately authorized experiment

Keep the market, order, same-chain history, elapsed poll opportunity, lease, original transport window and fresh-response observation policy the same. Change one fact. In the second completed REST traversal, return the original listing again with the same fingerprint. Withhold only the added price summary. This keeps the second poll observable.

Before drawing conclusions, establish that the original placement is applied, there is no pending placement change, the order is outside any exceptional confirmation path, and no other trigger intervenes. Record delivery of the repeated listing and durable advancement of the market read. Absence of an order-specific change is meaningful only if the poll really completed.

**Prediction.** The clean repeated listing should leave the original material change and validation generation intact. The first adequate proof should discharge that original work. The positive case should retain the newer obligation at the corresponding point.

The current positive driver explicitly waits for a newer generation and then for another validation. Replacing the response without changing those expectations would manufacture a timeout. Use an independently specified control completion condition. Do not weaken the positive case. Establish progress at the repeated poll, then judge the original validation's durable completion within its normal deadline.

If the second generation appears in both cases, identify the actual source of the second trigger. If the repeated poll did not finish, the original attempt expired or a different revision intervened, classify the comparison as inconclusive. A watchdog timeout by itself proves none of these cases.

**Decision rule.** Check existing lower-cost coverage first. Run a fresh pair through QEMU only if production scheduling or the real worker handoff remains material and the work is authorized. Keep both executions and reject any comparison that changes the evaluator's shared rule. This proposed control was not run during the research.
