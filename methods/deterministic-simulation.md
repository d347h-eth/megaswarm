# Deterministic simulation testing for coding swarms

Use deterministic simulation testing (DST) to **find which order of events breaks a guarantee**. Keep the code that makes the disputed decision and give the runner control over what can happen next. Before dispatching repairs, check that another worker can replay the failure and identify the broken guarantee.

One runner can explore many schedules. [TempoLang reports](../research/dst/tempolang.md#reported-results-and-retained-checks) that early VOPR failures exposed simulator defects, including writes that continued after a crash. [Check what the simulator still exercises](#does-the-simulator-still-match-production) before adding agents to [investigate distinct causes](#when-should-the-swarm-spend-more).

## Would a fixed case settle the question?

Start with a real caller. Identify the allowed faults, when the guarantee applies and which observation would disprove it. If one scripted interruption reproduces a violation and isolates the cause, assign one repair owner. If only the sequence of completed calls matters, try [stateful property-based testing](../research/2026-12-16-stateful-properties.md#which-histories-justify-another-agent). [Choose the search](adversarial-verification.md#which-histories-are-worth-exploring) separately from how to judge it.

**Hypothetical upload.** Suppose a service accepts an upload under a new immutable key. Whenever status says `ready`, a fresh client must immediately be able to fetch the original bytes. After faults stop and a refresh reads those bytes, the next query must say `ready`. If the service promises only to queue uploads, check the queue at acknowledgment.

[Interrupt delivery](../research/dst/tempoflare.md#can-the-toy-claim-an-archive-that-never-happened) after saving a pending upload but before sending it. Reopen and check status before retry. A premature `ready` and a client miss already give one writer a regression. To investigate a late reply racing the retry timer, keep both events possible.

## What should the first writer build?

Start from the closest existing test. Give one writer the smallest change that lets the runner choose the disputed order. Ask for a command another worker can run from clean state and two histories the verifier can tell apart.

- **Events arrive as arguments.** A [small event queue](../research/dst/goempo.md#seed-7-from-delivery-to-verdict) can order messages and timers. Record identity, due time and insertion order. Deliver one eligible event, enqueue the work it creates and advance time when idle. Replay ties consistently and try both orders where permitted.
- **Tasks compete inside a component.** Reuse a [deterministic runtime](../research/dst/commonware.md#what-repeats) for the relevant spawns, waits, wakeups, joins, timers, randomness and I/O. Check the actual build for blocking calls and host clocks. [Repeating the inputs](../research/dst/nanorust.md#one-bounded-assignment) can leave thread order uncontrolled.
- **The environment chooses the order.** If a simulated wait remembers an early notification that [the native wait can lose](../research/dst/reth.md#one-test-two-different-waits), check the native path. For hosted exploration, require the order, request and response. [Tempo’s image workflow](../research/dst/tempo.md#what-the-host-can-add) shows how it prepared a workload. [Antithesis reports actual runs](../research/dst/comparisons.md#dst-29--antithesis-as-an-external-execution-environment) in a separate campaign. Use the target environment to settle questions about hardware, interoperability or elapsed performance.

**Upload example, continued.** Keep the real sender, retry, restart, refresh and status logic. Let a simulated store save the upload but delay visibility. Make the reply and retry timer due together. Deliver the reply first in one run and fire the timer first in another. Honor cancellations. Record the actual order, any second send and when the bytes become visible. Query status while the bytes are hidden and [read through a fresh client](../research/dst/tempoflare.md#can-the-toy-claim-an-archive-that-never-happened) at each `ready` before time advances.

### When should the simulator change?

Ask the verifier for [two histories that should produce different verdicts](../research/2026-12-16-simulator-history.md#when-should-a-simulated-component-be-replaced). Use the first gap to choose the next edit.

- **Both run but look identical to the judge.** Capture the effect at the decision, before a retry or later success can erase the difference. A read after retry cannot establish immediate visibility.
- **One is impossible in the harness.** If a substitute [always fills a gap before restart](../research/dst/tempo.md#why-the-first-simulator-misses-this-failure), run the real component that can leave it open. Keep [a working producer](../research/dst/goempo.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine) when the receiver needs a valid input to proceed.
- **Only the response to an event is disputed.** Give the [consumer a fixed input](../research/dst/tempolang.md#dst-06--complementary-protocol-simulations). Before [retiring the longer history](../research/2026-12-16-simulator-history.md#what-survives-moving-a-check-out-of-simulation), check who still demonstrates that the producer emits the event in time.

**When can more writers join?** Trace each uncontrolled value to its source. Give [one writer the shared clock, randomness or I/O interface](../research/2026-12-16-incremental-determinism.md#what-changes-when-more-agents-edit-the-path). Assign independent callers to other writers once a verifier can vary that input and replay the decision. Check which implementation each build actually uses. A [declared input](../research/2026-12-16-incremental-determinism.md#what-can-still-vary-with-zero-reported-gap) can still read host time.

Track remaining unchecked code and named exceptions. [Recheck the combined revision](../research/2026-12-16-incremental-determinism.md#can-two-passing-edits-exceed-one-limit) when writers share a limit. Review new exclusions even if deletions offset them. [A floor on checked lines](../research/2026-12-16-incremental-determinism.md#can-two-passing-edits-exceed-one-limit) can penalize simplification.

## What must the verifier see?

Have the verifier derive the expected effects [independently of any shared rule](../research/dst/tempolang.md#what-if-both-paths-agree). Record the participant, operation, attempt, virtual time, request, reply and state changes outside the component that can fail.

- **Competing work.** Show that both requests arrived [before releasing a busy actor](../research/dst/tempo.md#dst-11--applying-commonware-to-existing-actors). For [agent-generated setup](adversarial-verification.md#did-the-agent-produce-the-intended-state), check the target state and pending replies at handoff.
- **Durability.** Record [submission and acknowledgment separately](../research/dst/nanocode.md#dst-01--virtual-execution-and-durable-agent-sessions). Inspect durable contents before [reopening can finish writes](../research/dst/commonware.md#what-can-reopening-change). Read [actual values with empty caches](../research/dst/tempoflare.md#dst-18--storage-device-and-reopen-checks) before retry. For a commit in flight, require all reads to fit [one legal state](../research/dst/tempolang.md#dst-07--storage-and-restart-histories). If [the recorder can fail too](../research/dst/tempo.md#dst-15--antithesis-and-multi-node-zones), check that a lost receipt cannot credit the wrong request.
- **Safety and progress.** Check for forbidden effects throughout. For recovery, [restore the promised conditions](../research/dst/tempolang.md#safety-under-faults-progress-after-recovery). If a specific request must finish, follow [that request](../research/dst/goempo.md#dst-33--delayed-certification-in-the-voter) to [actual completion](../research/dst/nanoevolve.md#dst-38--slot-deadlines-and-pending-work). To credit a particular recovery action, withhold just that action after witnessing the same pending work. Another route to success leaves its necessity open.
- **Service during isolation.** To test new work during a partition, keep the required links blocked and issue a fresh request. [TigerBeetle’s default recovery check](../research/dst/comparisons.md#what-the-pinned-simulator-judges) can finish without a new request. Account for [in-flight sends and alternate routes](../research/dst/commonware.md#what-crosses-the-cut). If lagging participants need help, [keep finished peers communicating](../research/dst/tempo.md#dst-13--four-validators-in-the-proposed-harness).

## Does the simulator still match production?

Recheck the assumptions a change could invalidate before sending more agents through the same harness.

1. **Inputs.** For [new state or handlers](../research/2026-12-16-simulator-correctness.md#which-changes-does-the-checker-notice), have the writer show how the simulation accounts for them or justify their exclusion. Even an existing handler can take a new branch. Trace the decisive input from a production caller and [show that the simulator delivers it](../research/2026-12-16-simulator-correctness.md#can-this-driver-reach-the-disputed-branch). [Match stable recordings by request](../research/dst/tempoflare.md#one-recording-three-comparisons) so retries can reorder calls. Flag missing answers. Model changing replies or observe the service.
2. **Faults.** Record the operation each fault actually interrupted. To [verify a pause](../research/2026-12-16-simulator-correctness.md#did-the-simulated-fault-actually-take-effect), queue work that runs in a control. Check which handlers and callbacks stop during the pause. A quiet interval without eligible work proves little.
3. **Restored state.** Save a checkpoint. [Explore a branch that changes the disputed field](../research/2026-12-16-simulator-correctness.md#can-the-next-explorer-trust-a-restored-state), then restore. Independently rebuild the checkpoint state from startup. Give both copies the next event that reads the field. Compare eligible actions and effects. The snapshot and its hash can omit the same field.

If the driver and product changed together, [run the old product under both drivers](../research/2026-12-16-simulator-correctness.md#which-results-must-the-lead-reopen) where compatible. Show that the new driver exposes the old defect before crediting the repair. Rerun affected histories if execution could have changed. If only the verdict rule changed, rejudge complete saved observations.

## Can the judge catch the defect?

Agree on which checks can block acceptance. Keep the cases, observations and verdict under independent control. For the hypothetical upload, exercise three cases through the actual acceptance path.

1. **Legitimate history.** While bytes are hidden, the service withholds `ready`. End faults, release visibility and witness the refresh read the bytes. Require `ready` on the next query and a matching client read.
2. **Known violation.** In a disposable build, mark the upload ready on the store's reply. Require premature `ready` and a failed client read for the same key. An unrelated crash or timeout earns no detection credit.
3. **Missing evidence.** Remove a required result. Require acceptance to stop. [Match planned cases to actual invocations](../research/dst/reth.md#when-a-false-record-makes-a-test-pass), observations and verdicts on the submitted build through [the last event that can change the outcome](../research/dst/nanoevolve.md#how-could-incomplete-work-score-higher).

If the judge changes, [compare both versions on the same histories](../research/dst/comparisons.md#what-changed-during-the-rqlite-campaign). Reserve a separate case to check whether detection improved beyond the known defect. [Revisit decisions](competitive-implementation.md#when-the-evidence-changes) that relied on a broken check.

## Who gets the next assignment?

**Prove one handoff.** Give the verifier the command, revision, toolchain, build settings, binaries, dependencies, starting state, raw inputs, seeds and event trace. Include the last agreed state and first violation with expected and actual values. Replay on the unchanged build in a fresh process. Compare decoded operations, scheduling choices, virtual times, faults and observations. [Successful replay can reproduce a failure](../research/dst/tempolang.md#what-to-hand-off).

- **Replay diverges.** Give the harness owner the first unavailable action or changed event. Never silently substitute another choice.
- **Setup falls short.** Give the scenario author the last witnessed step and first missing prerequisite. A [better input](../research/2026-12-16-simulation-campaigns.md#what-should-the-next-agent-try) can guide another attempt. Keep the verdict on the prescribed case.
- **The alarm is disputed.** Give the verifier the rule, actual delivery history and [the interval the monitor observed](../research/dst/commonware.md#dst-27--commonwares-false-stall-and-planted-stall). [Challenge the detector](adversarial-verification.md#would-the-protection-reject-the-wrong-behavior) with both timely delivery and a genuine miss.
- **A violation reproduces on the unmodified build.** Assign one writer per confirmed cause. Keep the original and shorten it only if [both histories expose the same disagreement](../research/dst/nanorust.md#what-must-survive-reduction).

**Can two explorers finish independently?** In the upload example, once the immediate read is observable, [split the investigation](adversarial-verification.md#run-a-verification-wave) if both explanations remain plausible. One explorer varies restarts to find a saved upload that was never sent. Another holds requests fixed and varies visibility relative to replies and retries. Both use the same protected client check. A read added for replay settles only that execution.

## When should the swarm spend more?

Keep [confirmed regressions](adversarial-verification.md#keep-generating-useful-work) fixed. Spend the remaining budget on histories that could change the decision. Reserve capacity to confirm findings on the integrated build.

**After a repair.** Give writers [a focused case](../research/dst/nanocode.md#dst-03--how-the-simulator-becomes-a-development-gate). On the combined build replay the original and the controls. Require the trigger again or show why the repair prevents it. [Unchanged input can decode to zero commands](../research/dst/tempo.md#why-the-first-simulator-misses-this-failure). A passing regression [leaves failures outside that case open](../research/2026-12-16-simulation-campaigns.md#does-a-passing-regression-close-the-investigation).

**Choose the next search.** After a shared change, identify an affected path outside the fixed cases. Show the runner can reach it before widening the sweep. For [bounded model checking](../research/2026-12-16-bounded-model-checking.md#which-choices-must-fit-in-one-search), verify the actual combinations explored. A restart in one search and a retry in another leave their race untested. Require [every assigned slice to finish](../research/2026-12-16-bounded-model-checking.md#what-can-one-shard-settle) before claiming coverage within the bound. Exhausting a search budget alone establishes no violation of a service deadline.

**Check where time went.** Measure [time spent on runs that can exercise the target](../research/2026-12-16-simulation-campaigns.md#which-work-actually-got-the-time). Count distinct orders reached and checks completed. Exclude runs that stop before recovery when counting recovery checks. If [one search branch holds most of the work](../research/2026-12-16-bounded-model-checking.md#can-more-workers-share-the-expensive-part), split it further. Shift capacity to unfinished checks on the combined build before adding more writers.

**Can workers share setup?** Share preparation only before [the first operation exposed to faults](../research/dst/commonware.md#where-does-fault-counting-start). Use [private storage copies](../research/dst/commonware.md#what-crosses-a-restart) when only durable bytes matter. For live state, preserve elapsed time and fork [before dispatch](../research/dst/comparisons.md#which-pending-command-survives). A guest checkpoint can omit a command still queued on the host. Submit commands to each copy and verify delivery. Replay from startup if earlier events are disputed. Compare a suspect cached result with [a clean build](../research/dst/nanorust.md#dst-37--cache-isolation-for-concurrent-clients).

**When should a result wake an agent?** Preserve witnesses by [violated rule and first differing event](../research/2026-12-16-simulation-campaigns.md#could-the-report-hide-another-cause) before shortening reports. Give related failures to one investigator until replay distinguishes causes. Let the runner try more seeds while it can resolve an open question. Stop when the required cases are settled, attempts repeat one gap or review capacity runs out. Report unresolved cases and [what would justify another round](../operation.md#should-the-swarm-wake-again).

This guide is Megaswarm's synthesis. The [implementation studies](../research/dst/README.md) and [comparison](../research/dst/synthesis.md) distinguish observed code, reported results and proposed assignments. Few reports follow a failure through independent acceptance of a repair. The benefit of additional coding agents at equal cost remains open.
