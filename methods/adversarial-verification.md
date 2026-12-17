# Adversarial verification and continuous discovery

Use agents to **find counterexamples** or **expose gaps in the checks**. Name the behavior, when it must hold and what would disprove it. Let a runner repeat trials. Add agents to test different explanations or independently challenge a verdict.

## Turn evidence into assignments

Decide what to vary, how to control execution and who judges the result. A fuzzer can vary a recorded history, a simulator can reorder pending work, and an independent verifier can check each transition. Use the smallest combination that settles the claim. This is [Megaswarm's synthesis](../research/2026-12-16-verification-synthesis.md). If the guarantee itself is unclear, [derive it from project evidence](../discovery.md#which-findings-can-become-invariants) first.

### Which histories are worth exploring?

- **Known trigger.** Replay the original on the affected build. If one fixed case establishes the violation and its cause, keep it as a regression and assign one repair owner.
- **A workload to preserve.** Use [corpus replay](../research/2026-12-16-corpus-replay.md#what-is-worth-capturing-once). Preserve the state the candidate and verifier each need. Restoring reference state between calls can [settle individual comparisons](../research/2026-12-16-verification-synthesis.md#can-a-replay-settle-one-claim-and-leave-another-open). Require the candidate to produce its own history for cumulative behavior.
- **Unknown sequence of calls.** Use [stateful property-based testing](../research/2026-12-16-stateful-properties.md#which-histories-justify-another-agent). Give explorers distinct routes to the target state. Show which operations succeeded, were rejected or were skipped.
- **Input selection.** When new branches help identify promising inputs, use [coverage-guided fuzzing](../research/2026-12-16-coverage-guided-fuzzing.md#what-does-the-runner-reward) to choose what to mutate next. Identify which new branches belong to the product and which belong to the generator or judge.
- **Competing events.** If a scripted interruption cannot settle the question, [control which pending operation runs next](#what-should-the-swarm-simulate).

### What should the swarm simulate?

Use [deterministic simulation testing (DST)](deterministic-simulation.md) to control and replay deliveries, deadlines, faults and restarts around the real decision. The search depends on what the verifier needs.

- **Cover a specific interaction.** Use [bounded model checking](../research/2026-12-16-bounded-model-checking.md#which-choices-must-fit-in-one-search) if the relevant states and choices can be enumerated within budget. Specify which faults must be possible together, the bounds and what the model omits. [TempoLang’s checker can exit successfully after a cutoff](../research/2026-12-16-bounded-model-checking.md#what-can-one-shard-settle). Its wrapper rejects a cut on an ordinary case. Verify which verdict reaches the lead.
- **Find a counterexample over longer histories.** Let the runner sample schedules and fault choices by seed. One confirmed violation can rule out a candidate even if the search ends early. A clean sample leaves other orders open.

If inputs and order both matter, start with a short history that reaches the decision. Vary the schedule with requests fixed, then vary the setup around a revealing order. [Check what actually ran](../research/2026-12-16-verification-synthesis.md#can-fuzzing-and-deterministic-simulation-use-the-same-case). Changing one early operation can change which later actions are possible or what the same seed selects.

### Which checks can decide the claim?

**Invariant testing.** Derive expected effects from the prior state and operation. [Copying the implementation’s answer](../research/2026-12-16-stateful-properties.md#can-the-model-predict-the-disputed-value) into the model can hide an incorrect transition. [A correct final total can hide an invalid intermediate step](../research/2026-12-16-invariant-coverage.md#could-the-first-debit-overdraw-the-account).

When a rule governs timing, separate [acting too early from failing to act when required](../research/2026-12-16-invariant-discovery.md#which-claims-deserve-separate-checks). For example, a request may need prior authorization and then be due on the next dispatch. Check premature delivery, omission past the deadline and a legitimate wait followed by timely delivery. Observe the recipient. A correct queue entry alone cannot prove delivery.

For each required behavior, [check what actually ran](../research/2026-12-16-invariant-coverage.md#what-belongs-in-the-denominator). An enabled check may evaluate a subject without making an assertion. Tempo counts subjects examined (*evaluated*), verdicts issued (*armed*) and violations (*fired*). Even an armed check can skip [the comparison that matters](../research/2026-12-16-verification-synthesis.md#can-the-same-observations-require-different-verdicts). If the setup supplies only one side of a comparison, fix it before spending more on seeds.

**Differential fuzzing.** Run generated cases through both implementations. Require equivalent starting conditions, applicable rules and [comparable observations](../research/2026-12-16-differential-fuzzing.md#which-observations-overlap). Have the verifier adjudicate disagreements against the contract. If both paths share the disputed rule, challenge it independently. For a fixed specification, [consider a proof](#when-can-a-proof-settle-acceptance).

### What work does a proposed invariant create?

Follow one allowed case and one violation through the current build. Assign the first missing step. Split later work only when each owner can demonstrate its contribution without guessing the earlier result.

- **The trigger never occurs.** Give a scenario author the last witnessed state. Start with a fixed case. [Generate histories](#which-histories-are-worth-exploring) if the sequence is unknown. If the failure depends on pending work or fault order, give one writer [the smallest missing simulation control](deterministic-simulation.md#what-should-the-first-writer-build).
- **The effect is invisible.** Have the harness owner capture the decisive observation before retry or recovery erases it. Ask another reader to [trace every path that can commit the effect](../research/2026-12-16-invariant-discovery.md#what-reaches-the-campaign), including alternate handlers.
- **The judge accepts the violation or rejects the allowed case.** Give the verifier both histories and the intended distinction. [Challenge the protection](#would-the-protection-reject-the-wrong-behavior) before assigning product repairs.
- **The violation survives independent replay.** Give one repair owner the earliest wrong decision. Keep the checker, original case and acceptance verdict with the verifier.

Keep drafts outside the approved checks. A rule owner settles the [claim and assumptions](../discovery.md#which-findings-can-become-invariants). The verifier demonstrates the controls below. Before pooling results, confirm [which rules each worker loaded](../research/2026-12-16-invariant-discovery.md#what-reaches-the-campaign) and which paths they exercised. Even identical revisions can load different local rules.

## Run a verification wave

1. **Qualify one case.** Have a verifier demonstrate that a legitimate case passes, a [known defect fails for the intended reason](#would-the-protection-reject-the-wrong-behavior) and [missing evidence blocks acceptance](deterministic-simulation.md#can-the-judge-catch-the-defect). If agents will propose checks, we recommend one owner for [the reader and registry where Tempo reported conflicts](../research/2026-12-16-invariant-coverage.md#can-the-checks-be-written-in-parallel). Keep acceptance outside candidate writers' control.
2. **Divide hypotheses.** Give each explorer a history, input family or fault boundary and [a budget that allows replay](../infrastructure.md#can-we-fund-the-next-wave). Ask which observation would distinguish its explanation. For [agent-generated scenarios](#did-the-agent-produce-the-intended-state), agree on the handoff before dispatch.
3. **Reproduce independently.** Retain the builds, rules, initial state, raw input, decoded operations, effective schedule, first discrepancy and verdict. The verifier first reproduces the discrepancy from a known start, then [reduces the case](../research/dst/nanorust.md#what-must-survive-reduction) only while the same decision, comparison and discrepancy survive. Keep the original.
4. **[Route each unresolved claim](../research/2026-12-16-invariant-coverage.md#who-gets-the-next-case).** Give a missed transition to the scenario author, lost state or a changed replay to the harness owner and a false verdict to the verifier. [One report can contain both a real disagreement and an untested case](../research/2026-12-16-corpus-replay.md#who-gets-a-mixed-result). Assign one writer per distinct cause reproduced on the unmodified build.
5. **Confirm or stop.** Repeat the original and controls on the combined revision. Witness the trigger again or show why the repair prevents it. [Retain the regression](#keep-generating-useful-work). Stop when the claim is settled, attempts repeat one gap or review capacity runs out. Withhold acceptance for unresolved requirements.

## Did the agent produce the intended state?

**Playbook for agent-generated scenarios.** Use it when agents can vary the setup and an independent runner can take over at an observable boundary. We adapted [Commonware's draft StateLens workflow](../research/dst/commonware.md#dst-26--commonwares-experimental-statelens-workflow). The reported controls used hand-written setups. Agent effectiveness remains open.

1. **Separate setup from judgment.** Derive the required history from the project's contract. Agree on actors, events, witnesses for each stage and what must still hold at handoff. Let authors change setup and supply stage witnesses. Have the verifier check those witnesses and control the continuation and verdict.
2. **Dispatch distinct histories.** Bound each author's attempts and isolate execution. Require the setup diff, input and expected event sequence. The controller checks the edits, builds the combined case and runs it. Check pending work and when the last observation was made. Settling the system first can erase evidence.
3. **Challenge the proposed cause.** Withhold one earlier event and give the control a way to finish. Require preceding stages to agree for the same entities. For a stalled delivery, [show the same item was due](../research/dst/commonware.md#dst-27--commonwares-false-stall-and-planted-stall) in both runs. If the target still occurs, the proposed cause is unproven. A missed prerequisite makes the comparison inconclusive. Retain both traces. Record any [exception to the control](../research/2026-12-16-simulation-campaigns.md#what-should-the-next-agent-try) and its limits.
4. **Return useful evidence.** Give the author the last witnessed stage and first missed event. If [another input reaches more stages](../research/2026-12-16-simulation-campaigns.md#what-should-the-next-agent-try), share the changed choices with the author. Keep the original verdict on the prescribed case. Retain any crash as a separate finding for verification. Stop retrying if a required capability is missing.
5. **Judge the continuation separately.** Require the independent runner to exercise the disputed behavior after handoff. Qualifying the setup alone earns no credit for the continuation. If an edit changes an audited check, [renew the affected audit](../research/dst/commonware.md#what-can-the-reviewer-credit). Recheck the setup, control and continuation on the integrated build. If the setup no longer works, establish whether the repair prevented the bad history or the harness stopped reaching it.

## When can a proof settle acceptance?

**Our synthesis.** Invite competing rewrites when an independent verifier can check each against the same approved statement. For complementary proofs, assign [distinct lemmas](../research/2026-12-17-planner-verification.md#when-should-the-lead-reopen-the-split) and have the verifier check the assembled proof against the full claim. Keep definitions, preconditions, allowed assumptions and the checker under the project owner's control. If a worker needs a stronger precondition, send the owner the proposed change and the cases it would exclude.

**Could a candidate skip required work?** [A theorem about every successful compilation](../research/2026-12-15-proof-obligations.md#which-decisions-still-need-execution) can still hold when the compiler refuses a required input. Check completion separately before ranking candidates. Recheck the proof or compiler guarantee on the combined revision. [Match the exact statement and code](../research/2026-12-15-proof-obligations.md#does-the-evidence-still-cover-this-build), establish that callers meet the preconditions and check whether the verdict proves or refutes the claim.

**Would a cheaper check decide it?** One confirmed counterexample can reject a universal claim. Keep the input, expected effect and failing build as a regression assignment. One runner can settle a fixed case or exhaust a small agreed domain. If coverage falls short, narrow the conclusion and return the remaining decision to the owner. [See how compiler changes and counterexamples affect acceptance](../research/2026-12-15-proof-obligations.md).

## Would the protection reject the wrong behavior?

**Playbook for historical defects.** Adapted from [TempoLang's `bugrev` work](../research/2026-12-16-verification-synthesis.md#which-protection-earned-credit). A detection establishes protection for that case. Other instances of the same defect class can still escape.

1. **Divide by cause.** Group defects by the protection they need. Give each group an owner and [check each distinct effect](../research/2026-12-16-invariant-discovery.md#how-many-assignments-does-a-defect-ledger-imply). Have the owner return a historical revision, the incorrect behavior, its correction and the rule expected to prevent recurrence. Separate real defects from deliberately planted examples.
2. **Agree on the verdict.** An independent verifier records the selected cases and the exact rejection each must trigger, such as a diagnostic on the affected line or a specific runtime discrepancy. Establish a passing result on the clean build first.
3. **Restore the defect.** In a disposable copy, have the worker restore just the defect and return the diff. The verifier confirms it took effect, runs the unchanged check and repeats it on the clean revision. Require one named verdict per case. An unrelated failure, timeout or missing result earns no credit. On a confirmed detection, proceed to step 6.
4. **Why did the defect escape?** If the path never ran, ask the scenario author to reach it. If an effect went unobserved, ask the verifier what would expose it and the harness owner to capture it. If another guard intervened, record which one and leave the intended check open. Retire an equivalent mutation with the reason. Otherwise assign one owner to strengthen the protection.
5. **Verify the repair.** Demonstrate the escape under the old protection and the intended rejection under the new one. Keep a legitimate neighbor that must pass. Integrate the protection and its challenge, excluding the deliberate defect. Recheck both outcomes on the combined revision.
6. **Choose the next challenge.** Record the actual detection and unresolved cases. Reopen the class if the check regresses or a distinct occurrence could escape it. Stop when the selected cases are accounted for or review capacity runs out.

## Keep generating useful work

**When should a finding reopen discovery?** After a confirmed escape, retain the failing history and identify the assumption the old check missed. Ask where else agents rely on that assumption. [Return to the rule owner](../discovery.md#which-findings-can-become-invariants) if its scope changed. Otherwise try one distinct occurrence against the existing check. Reopen affected cases after shared edits. Close duplicates once the same protection rejects every required violation.

**Which cases should keep running?** Replay protected cases unchanged on the next revision. Let explorers vary copies. Keep rare required transitions and confirmed regressions even if they add no new branches. Before [pruning the corpus](../research/2026-12-16-corpus-replay.md#what-can-the-swarm-reduce), verify that retained cases still exercise each required comparison with checks enabled.

**What changed the result?** If a comparison disappeared, [recover the missing verdict](../operation.md#claims-interruptions-and-recovery) or [challenge the detector](#would-the-protection-reject-the-wrong-behavior) before crediting fewer failures. When the judge changes, [credit the check that caught the defect](../research/dst/comparisons.md#dst-29--antithesis-as-an-external-execution-environment). Tighten a measured limit only after a confirmed improvement.

**What deserves another agent?** A [scheduled failure report](../research/2026-12-16-verification-synthesis.md#which-protection-earned-credit) can record an incomplete run. Check for an existing assignment before dispatch. For simulations, [check where exploration time went and which cases survived reporting](deterministic-simulation.md#when-should-the-swarm-spend-more). [Wake a worker](../operation.md#should-the-swarm-wake-again) when new evidence changes a decision or identifies an independent investigation.
