# Adversarial verification and continuous discovery

Use agents to **find counterexamples** or **expose gaps in the checks**. Start with one required behavior, when it must hold and what would disprove it. Split the investigation when workers can test distinct explanations or independently challenge a verdict.

## Turn evidence into assignments

Choose what to vary separately from how to judge the result. A recorded history can seed a fuzzer. A deterministic simulator can run the generated operations under different schedules. An independent verifier can check an invariant after each step and compare selected effects with a reference. Use only the parts needed to settle the claim. This is [Megaswarm's synthesis of the evidence](../research/2026-12-16-verification-synthesis.md).

### Which histories are worth exploring?

- **A known failure.** Replay the original on the affected build. If the verifier can already reproduce a violation and identify the responsible decision, give it to one repair owner.
- **A workload to preserve.** Use [corpus replay](../research/2026-12-16-corpus-replay.md#what-is-worth-capturing-once) for repeated comparisons. Check that capture and conversion retain the state the candidate and the verifier need. Restoring reference state between calls lets the verifier [judge individual calls](../research/2026-12-16-verification-synthesis.md#can-a-replay-settle-one-claim-and-leave-another-open). Require the candidate to produce its own history for a claim about cumulative behavior.
- **An unknown sequence of operations.** Use [stateful property-based testing](../research/2026-12-16-stateful-properties.md#which-histories-justify-another-agent). Give explorers different ways to reach the target. Record which operations succeeded, were rejected or were skipped. A long sequence can end before the disputed transition ever happens.
- **Many possible inputs.** Use [coverage-guided fuzzing](../research/2026-12-16-coverage-guided-fuzzing.md#what-does-the-runner-reward) when new branches help select inputs for further mutation. The generator or checker itself can account for new coverage. Keep confirmed regressions and rare required cases even if the fuzzer drops them.

### What should the swarm simulate?

Use a scripted interruption if it settles the claim. Use [deterministic simulation testing (DST)](deterministic-simulation.md) when the swarm needs to discover and replay the order of messages, timers or interruptions that exposes a failure.

When both the requests and the schedule matter, start from a short history that reaches the decision. Hold the operations fixed and vary one ordering. Then vary the setup around a revealing order. [Check what actually ran](../research/2026-12-16-verification-synthesis.md#can-fuzzing-and-deterministic-simulation-use-the-same-case). An earlier change can make a later operation ineligible or change what the same seed selects.

### Which checks can decide the claim?

**Invariant testing.** Have the verifier derive the expected effect from the prior state and the operation. Copying the implementation's answer into the model can hide the error. Check the exact subject and step. A correct final total can hide an invalid intermediate state.

For each required behavior, ask [what the check actually did](../research/2026-12-16-invariant-coverage.md#what-belongs-in-the-denominator). Was it enabled? Did it evaluate this case? Did it make an assertion (*armed*)? Did it report a violation (*fired*)? Even an armed check can skip [the comparison that matters](../research/2026-12-16-verification-synthesis.md#can-the-same-observations-require-different-verdicts). If the setup can only supply one side of a comparison, change the setup before running more seeds.

**Differential fuzzing.** Run generated cases through both implementations. Require equivalent starting conditions, the same applicable rules and [comparable observations](../research/2026-12-16-differential-fuzzing.md#which-observations-overlap). Have the verifier adjudicate disagreements against the contract. If both paths share the disputed rule, challenge it with an independent expectation. For a fixed specification, [check what a proof can settle](#when-can-a-proof-settle-acceptance).

**Can the verifier trust the setup and the judge?** To challenge a proposed cause, [withhold one event](#did-the-agent-produce-the-intended-state). Check that earlier steps still agree and whether the target is still reached. Once the history qualifies, test the judge by [restoring a known defect](#would-the-protection-reject-the-wrong-behavior) in a disposable build. Show the defect ran. Require rejection for the intended reason, a passing control and [blocked acceptance when evidence is missing](deterministic-simulation.md#can-the-judge-catch-the-defect).

## Run a verification wave

1. **Qualify one case.** Have an independent verifier demonstrate the controls above. Keep acceptance checks and original evidence outside the writers' control. If several agents will propose checks, give [one owner the shared observations and registration](../research/2026-12-16-invariant-coverage.md#can-the-checks-be-written-in-parallel) first.
2. **Divide hypotheses.** Give each explorer a distinct history, input family or fault boundary and [a budget that leaves time for replay](../infrastructure.md#can-we-fund-the-next-wave). Ask which observation would distinguish its explanation. Let the runner distribute additional seeds. Count distinct required behaviors witnessed and judged.
3. **Replay before assigning fixes.** Retain the builds, initial state, raw input, decoded operations, effective schedule, applicable rules, first discrepancy and verdict. The verifier replays from a known start and [reduces the case](../research/dst/nanorust.md#what-must-survive-reduction) only while the same decision, comparison and discrepancy survive. Keep the original.
4. **[Route each unresolved claim](../research/2026-12-16-invariant-coverage.md#who-gets-the-next-case).** A missed transition goes to the scenario author. Lost state or a changed replay goes to the harness owner. A false verdict goes to the verifier. [One report can contain both a real disagreement and an untested case](../research/2026-12-16-corpus-replay.md#who-gets-a-mixed-result). Assign one writer per distinct cause reproduced on an unmodified build.
5. **Confirm or stop.** Recheck the original and the controls on the combined revision. Require the trigger again or show why the repair prevents it. Keep a regression. Stop when the claim is settled, further trials repeat one gap or review capacity runs out. Withhold acceptance for unresolved requirements.

## Did the agent produce the intended state?

**Playbook for agent-generated scenarios.** Our adaptation of Commonware's StateLens prototype. Use it when agents can vary the history that leads to a state and an independent runner can take over there. Without an observable handoff, assign that missing observation first.

1. **Separate the obligation from the setup.** An analyst derives the property and permitted histories from the project's authoritative sources. The lead and verifier agree on actors, events, what would witness each stage, what must still hold at handoff and what the runner will judge afterward. Mark unsupported claims explicitly.
2. **Dispatch distinct histories.** Give each author one target and a bounded number of attempts in an isolated environment. Allow only setup changes. Keep the continuation, observations and verdict with the verifier. Require the setup diff, replay input and expected event sequence. The controller inspects edits, builds the combined case and runs it.
3. **Challenge the cause.** Require every stage and the target state at handoff. For a controllable history, replay it with one earlier event withheld. Give the control a way to finish without the withheld event. Check that preceding stages still agree for the same entities. If the control also reaches the target, the proposed cause is unproven. If it misses a prerequisite, the comparison is inconclusive. Preserve both traces.
4. **Route the next attempt.** Send the author the last witnessed stage and first missed event, or ask for a control that distinguishes the competing causes. If the event occurred but the evidence is ambiguous, send the observation gap to the verifier. Recover missing reports and isolate crashes before attributing a defect. Stop retrying when the runner lacks a required capability, attempts repeat the same gap or the budget expires.
5. **Judge the continuation separately.** Once the setup qualifies, let the trusted runner exercise the behavior under test. Retain a passing history with its coverage limits. For a violation, independently reproduce it, rule out a faulty checker or invalid input, then give one repair owner the trace, revision and smallest reproducer. A successful replay can reproduce a failure.
6. **Recheck after integration.** Repeat the original history, control and continuation against the combined revision. A fix that merely prevents the setup from being reached leaves the original claim unverified. If the accepted contract changed, return that decision to its owner. Close with separate results for state reached, behavior observed and remaining gaps.

**Prototype limits.** StateLens was a draft against the research branch `fuzzing` at review. The controller checks edits against a permitted module and returns stage evidence to the author. Those checks provide no guarantee of sandbox isolation. The prototype allows a narrow exception to the control when no earlier harness event exists and witnesses meet stronger requirements. Record whether the control ran and justify any exception.

`REACHED` judges the setup. [Check when the final observation was made and what pending work the runner inherits](../research/dst/commonware.md#dst-26--commonwares-experimental-statelens-workflow). Separately, the instrumentation campaign can finish `READY` after building targets and running its test gate, before fuzzing. A repair that changed audited files can leave coverage `UNVALIDATED`. Require a fresh audit before crediting those checks.

https://github.com/commonwarexyz/monorepo/pull/4997

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L210-L244

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L507-L528

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7430-L7635

**Separate Commonware examples.** PR 5832 merged into main. Its storage test copies prepared state and the authors report 358 interruption attempts. This illustrates how to give explorers independent starting copies. It supplies no evidence of StateLens deployment or swarm speedup.

https://github.com/commonwarexyz/monorepo/pull/5832

PR 6237 merged into `fuzzing`. A checker could wait for a delivery that had already happened. The authors paired a normal delivery with a case that withholds it. Before accepting a checker repair, [verify that the same delivery was due in both runs](../research/dst/commonware.md#dst-27--commonwares-false-stall-and-planted-stall) and that withholding it triggered the specific stall alarm. The check still depends on the actor reporting a high enough tip. See `research/2026-12-14-commonware.md` §§2–4 for the code and branch history.

https://github.com/commonwarexyz/monorepo/pull/6237

## When can a proof settle acceptance?

**Our synthesis.** Invite competing rewrites when an independent verifier can check each against the same approved statement. For complementary proofs, assign distinct lemmas and have the verifier check the assembled proof against the full claim. Keep definitions, preconditions, allowed assumptions and the checker under the project owner's control. If a worker needs a stronger precondition, send the owner the proposed change and the cases it would exclude.

**Could a candidate skip required work?** A theorem about every successful compilation can still hold when the compiler refuses a required input. Check completion separately before ranking candidates. Recheck the proof or compiler guarantee on the combined revision. Match the exact statement and code, establish that callers meet the preconditions and check whether the verdict proves or refutes the claim.

**Would a cheaper check decide it?** One confirmed counterexample can reject a universal claim. Keep the input, expected effect and failing build as a regression assignment. One runner can settle a fixed case or exhaust a small agreed domain. If coverage falls short, narrow the conclusion and return the remaining decision to the owner. [See how compiler changes and counterexamples affect acceptance](../research/2026-12-15-proof-obligations.md).

## Would the protection reject the wrong behavior?

**Playbook for historical defects.** Our adaptation of TempoLang's `bugrev` work. Use a past mistake to find where the same class could still escape. The work product is evidence for a particular protection and the next gap worth investigating.

1. **Choose a bounded set of failures.** The lead groups old fixes by underlying cause and assigns one owner per distinct class. Each owner returns a historical revision, the incorrect behavior, its correction and the rule expected to prevent recurrence. Record deliberately planted faults separately. Merge duplicate assignments.
2. **Agree on what counts.** Before dispatch, an independent verifier lists the selected cases and the exact rejection each must trigger, such as a named diagnostic at the affected line or a specific runtime discrepancy. Establish a passing result on the unmodified base. If the base fails, resolve that first.
3. **Challenge each protection.** In a disposable copy, have the class owner restore just the defect and return the diff. The verifier confirms the mutation took effect, runs the unchanged check and repeats it on the restored clean revision. Require one named verdict per selected case. An unrelated failure, timeout or absent result gives no credit. Record a confirmed detection and go to step 6. Route inconclusive runs to the verifier before dispatching repairs.
4. **Investigate survivors.** If the path was never reached, hand the case to a scenario author. If the effect escaped observation, assign the verifier a better witness. If another guard intervened, record which guard acted. If the mutation is equivalent under the contract, retire it with the reason. Otherwise assign one owner to strengthen the missing protection.
5. **Prove the change and integrate it.** Have the verifier demonstrate the escape under the old protection and the intended rejection under the new one. Retain a legitimate neighboring case that must still pass. Integrate the protection and its challenge, keeping the deliberate defect out of the accepted implementation. Recheck both outcomes on the combined revision.
6. **Choose the next challenge.** Record the class, actual protection, witness and any unresolved cases. Ask another worker to try a different occurrence the rule might miss. Reopen the class when the check regresses. Stop the round when every selected case is accounted for or review capacity runs out. Report missing or inconclusive results separately from confirmed detections.

**Evidence and limits.** TempoLang's catalog assigns classes to workers, including stale reads to the records worker. A class marked “enforced” needs at least one real historical defect rejected at compile time. Other instances can escape. The catalog distinguishes test-only and planted-only evidence. Its results describe `d340ce2c`. The later tree at `2bf936ba` contains 320 mutation descriptions, which can overlap.

The runner records selected cases before dispatch, demands one named verdict per case and clears inherited sharding for the inner check. In the push run at `2bf936ba`, case `xe_seam_noacc_cc_refck` expected a root mismatch. The job log records compiler error 136 for an instruction budget. That gives no credit for detecting the intended violation.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L47-L67

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/run.sh#L283-L300

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/xe_seam_noacc_cc_refck.rev#L15-L22

https://github.com/tempoxyz/tempolang/actions/runs/49313535977/job/151737226187

## Keep generating useful work

**Which cases should keep running?** Replay protected cases unchanged on the next revision. Let explorers vary copies separately. Before [pruning the corpus](../research/2026-12-16-corpus-replay.md#what-can-the-swarm-reduce), verify that the retained cases still exercise every required comparison with checks enabled. If a new build drops a comparison, investigate the lost evidence before crediting fewer failures.

TempoLang's ledger asks contributors to add each measurement in a separate file with a ratchet, a limit that future contributions must preserve. The non-blocking push workflow splits mutation cases across six shards. A separate nightly execution workflow can open an issue on failure. Issue 1189 records such a failure. Automatic dispatch to agents and resolution remain unverified.

**Synthesis.** Tighten the recorded limit only after a confirmed improvement. When a scheduled run fails, [recover a lost verdict](../operation.md#claims-interruptions-and-recovery) or [challenge the detector](#would-the-protection-reject-the-wrong-behavior) if it missed a real defect. Restore trustworthy reporting before [waking workers on new failures](../operation.md#should-the-swarm-wake-again). See [the sampled failures and issue](../research/2026-12-14-git-history.md#2-tempolangs-tests-also-need-tests).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L30-L49

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml#L80-L103

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml#L41-L59

**Separate agent experiment.** An Antithesis agent varied the workload and checks on deliberately faulty rqlite builds. The authors count 11 of 13 inferred properties falsified across 19 injections and 46 runs. In one case a new internal check failed while both original external checks kept passing. [Credit the check that caught the defect](../research/dst/comparisons.md#dst-29--antithesis-as-an-external-execution-environment) and reserve a second case for independent review. The original suite's detection rate and any benefit from parallel agents remain unknown.

https://antithesis.com/blog/2026/mutation-testing/
