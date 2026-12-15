# Adversarial verification and continuous discovery

Use agents to find **which claims can be broken** or **which protections would miss a break**. Split by property, history or plausible defect class. Several agents waiting for one unreproducible trace will rarely help. First establish a replayable witness, controllable setup or independent observations that can settle the dispute.

## Turn evidence into assignments

Pick the uncertainty that blocks the next decision. Withholding an event tests whether the **setup** depends on it. Reinstating a defect tests whether the **detector** rejects it. When both are uncertain, qualify the history first, then give the accepted case to the worker challenging the detector. A trusted runner can perform the independent check in either campaign.

## What should the swarm simulate?

**Start with a promise the project makes.** What could an independent observer see that would break it? If a fixed input or a scripted interruption settles the question, give that case to one owner. If [how a worker obtains a missing input](../research/dst/tempolang.md#dst-06--complementary-protocol-simulations) matters, let the worker request it and observe the reply. Supplying it directly tests what the worker does once it arrives. Consider deterministic simulation testing (DST) when agents need to explore different event sequences and another agent must be able to replay the decisive one.

**Our synthesis.** Run the production code that makes the disputed decision. Supply the inputs that can change it through the simulator, such as clock readings, message order or storage responses. For a priority test, [confirm both requests reached the actor](../research/dst/tempo.md#dst-11--applying-commonware-to-existing-actors) before it could choose. A late arrival can produce the same order. Derive allowed faults, recovery assumptions and limits from the target project. A failure outside those assumptions can prompt a new question but cannot by itself disqualify a candidate.

Consider [a hosted run](../research/dst/tempo.md#dst-14--antithesis-and-reth-state-root-checks) when a local runner cannot vary the timing that matters. Require evidence of which request the verifier checked. A retry may sample a different case. If separate processes record requests and outcomes, [interrupt the recorder](../research/dst/tempo.md#dst-15--antithesis-and-multi-node-zones) and check whether an earlier outcome can satisfy a later request.

- **Where does the order matter?** For messages and deadlines, a [seeded event queue](../research/dst/goempo.md#dst-16--a-small-go-event-simulator-as-an-acceptance-gate) can control delivery and tie breaks. If tasks race inside a component, use a [controllable runtime](../research/dst/commonware.md#what-repeats) or record that ordering as uncontrolled. More seeds cannot recover an ordering the model excludes. For a partition, [check what can still arrive](../research/dst/commonware.md#what-crosses-the-cut) through pending sends or a separate channel.
- **Can the original defect still occur?** Have a reviewer [trace the same regression in native and simulated builds](../research/dst/reth.md#dst-24--introducing-shuttle-into-existing-concurrency-code). If the simulator replaces the operation that can fail, keep a native check for that defect. If every simulated peer could stall before supplying the decisive input, [get it from a working peer](../research/dst/goempo.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine). If stragglers depend on peers that finished, [stop new work but keep those peers communicating](../research/dst/tempo.md#dst-13--four-validators-in-the-proposed-harness).
- **What must survive interruption?** Have the verifier record [when the project promises to preserve a request](../research/dst/nanocode.md#dst-01--virtual-execution-and-durable-agent-sessions). Inspect reopened state before retries. If the next commit was in flight, [check that every read fits the same allowed state](../research/dst/tempolang.md#dst-07--storage-and-restart-histories). If a substitute always supplies complete state, [exercise the real recovery path](../research/dst/tempo.md#dst-12--executor-marshal-and-restart-recovery) to expose missing data.
- **When is progress required?** If temporary stalls are allowed, [restore the required conditions](../research/dst/tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism) before measuring recovery. If work must continue during the fault, measure it then. For a quorum that must serve new work, [keep the affected links blocked and require a reply to a fresh request](../research/dst/comparisons.md#dst-28--tigerbeetles-vopr-as-a-design-reference). Later progress can hide an earlier loss. For a completion deadline, [check when the required item finished](../research/dst/nanoevolve.md#dst-38--slot-deadlines-and-pending-work) even if the scheduler reports time to spare.
- **Can explorers reuse setup?** Give them [independent storage copies](../research/dst/commonware.md#what-crosses-a-restart) when stored state suffices. Decide [which startup operations must face faults](../research/dst/commonware.md#where-does-fault-counting-start). Continue or replay the same history when resetting the clock would change the verdict. If a checkpoint preserves the clock but drops queued work, [fork before dispatch](../research/dst/comparisons.md#dst-41--sharing-a-ready-bedrock-guest) and verify delivery on each branch. If explorers share a build cache, [compare a disputed result with a clean build of the requested revision](../research/dst/nanorust.md#dst-37--cache-isolation-for-concurrent-clients).
- **Can the host lose work after a local commit?** If the store saves a summary separately, [read the committed value with empty caches](../research/dst/tempoflare.md#dst-18--storage-device-and-reopen-checks) before attributing loss to the next interruption. Vary [lost writes and delayed visibility](../research/dst/tempoflare.md#dst-17--simulated-cloudflare-host) independently. Ask the verifier to check dispatch, completion and readback for the same operation.
- **Which comparisons must survive reduction?** Before agents generate tests, name the implementations and observations required for acceptance. Have a verifier [replay the original and reduced cases](../research/dst/nanorust.md#what-must-survive-reduction) and confirm the same disagreement. A missing implementation or an empty call list leaves the comparison open.

**Prove one handoff before scaling.** Have a verifier accept a valid history and reject a known defect for the intended reason. If [the same work must resume](../research/dst/goempo.md#dst-33--delayed-certification-in-the-voter), track its identity through the wait and release. A later success can hide a missed retry. Let a runner distribute seed ranges. Add agents when they can investigate distinct questions, such as which delivery orders expose a failure and whether a restart can hide it. Have each explorer return the build, inputs, scheduling choices, first violation and expected result. If replay diverges on the same build, investigate the first differing event. If the checker misses the defect, challenge the protection below. Send reproduced violations to a repair owner.

Keep [a focused case](../research/dst/nanocode.md#dst-03--how-the-simulator-becomes-a-development-gate) for each confirmed failure. If retries can reorder calls with stable answers, [match recorded answers by request](../research/dst/tempoflare.md#dst-19--recorded-inputs-plus-simulated-adversity) and identify which operation each fault interrupted. Recheck that the triggering conditions still occur after edits, or show why the repair prevents them. Stop extending the model when the remaining decision depends on an external behavior a real run can settle more directly.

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

TempoLang's ledger asks contributors to add each measurement in a separate file with a ratchet, a limit that future contributions must preserve. The non-blocking push workflow splits mutation cases across six shards. A separate nightly execution workflow can open an issue on failure. Issue 1189 records such a failure. Automatic dispatch to agents and resolution remain unverified.

**Synthesis.** Tighten the recorded limit only after a confirmed improvement. When a scheduled run fails, first distinguish a lost verdict from an escaped defect. Restore trustworthy reporting before distributing product fixes. See `research/2026-12-14-git-history.md` §2 for the sampled failures and issue.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L30-L49

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml#L80-L103

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml#L41-L59

**Separate agent experiment.** An Antithesis agent varied the workload and checks on deliberately faulty rqlite builds. The authors count 11 of 13 inferred properties falsified across 19 injections and 46 runs. In one case a new internal check failed while both original external checks kept passing. [Credit the check that caught the defect](../research/dst/comparisons.md#dst-29--antithesis-as-an-external-execution-environment) and reserve a second case for independent review. The original suite's detection rate and any benefit from parallel agents remain unknown.

https://antithesis.com/blog/2026/mutation-testing/
