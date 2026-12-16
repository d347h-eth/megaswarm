# Deterministic simulation testing for coding swarms

Use deterministic simulation testing (DST) when the swarm needs to **discover which order of events breaks a project promise and give another worker that same history**. A simulator runs the code under test while a runner chooses inputs, faults and when work resumes. One runner can try many choices. Pay for another coding agent when it can test a distinct explanation or independently challenge the verdict.

This is Megaswarm's synthesis. The upload example is hypothetical. The [implementation studies](../research/dst/README.md) and [comparison](../research/dst/synthesis.md) distinguish source predictions from reported results. Few reports follow a failure through independent acceptance of a repair. Whether another coding agent improves results at equal cost remains open.

## Would a fixed case settle the question?

If the unknown is which sequence of completed calls reaches a state, try [stateful property-based testing](../research/2026-12-16-stateful-properties.md#which-histories-justify-another-agent). Give explorers distinct histories and require the verifier to witness the target transition. Add scheduling control when outcomes also depend on the order of pending work.

Find the promise in the project's contract, follow a real caller through the decision and identify who can observe a violation. Agree with the owner on allowed faults, what survives each one and when the obligation begins. A failure outside those assumptions can raise a new question. Keep it separate from grounds for rejection.

**Suppose a build service accepts an upload under a new immutable key.** Whenever status says `ready`, a fresh client must immediately be able to fetch the submitted bytes. Once faults stop and a refresh reads those bytes from the store, the next status query must say `ready`. A crash can lose outgoing work after a local commit. The store can acknowledge a write before readers see it.

If your project promises only that it queued the upload, check the queue at acknowledgment. A missing object then tells us little.

Try one interruption in an existing test. Save a pending upload, crash before dispatch, reopen and ask for status before retry. If it says `ready` and the client gets a miss, one owner has a regression to fix. If the concern is what happens when a late reply races the retry, keep both operations possible and vary their order.

**Who supplies the decisive input?** Giving [a receiver its missing evidence](../research/dst/tempolang.md#dst-06--complementary-protocol-simulations) tests how it uses it. To test retrieval, leave the evidence with a peer and run the real request, timer and retry logic. [Keep a working producer](../research/dst/goempo.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine) if every broken peer could stall before supplying the receiver's input.

## What should the first writer build?

Trace the existing test entry point into the production decision. Check which code the test build replaces and what its runner can already vary, observe and replay. Give one writer the missing controls for that path. Ask for one command that runs a case from clean state and two orders the verifier can distinguish.

For the upload, keep the real sender, retry, restart, refresh and status code. Supply a clock and a store that can record bytes and expose them to readers at different times. Let the service decide when to send and what status to return.

**How can writers extend deterministic control?** Trace the uncontrolled input back to its production caller. Give [one writer the shared clock, randomness or I/O boundary](../research/2026-12-16-incremental-determinism.md#what-changes-when-more-agents-edit-the-path). Split work on the callers once a verifier can vary the input and replay the decision. Track remaining unchecked code and explicit exceptions across the combined revision. A target for total checked lines can penalize deleting unnecessary code.

**Where can the order change?**

- If messages and deadlines enter as arguments, [a small event queue](../research/dst/goempo.md#seed-7-from-delivery-to-verdict) can suffice. Enqueue each outgoing operation and timer with an ID, due time and insertion order. Run one eligible event, feed its result back and enqueue whatever the component requests next. When idle, jump to the next due time. Make ties repeatable. Try both orders if the project permits both.
- If tasks compete inside a component, [reuse a deterministic runtime](../research/dst/commonware.md#what-repeats) where possible. Route task creation, waits, wakeups, joins, timers, randomness and relevant I/O through it on that path. Check dependencies for native blocking calls, host time and independent randomness. A [seed that repeats generated inputs](../research/dst/nanorust.md#one-bounded-assignment) can still leave thread order uncontrolled.
- Trace the same regression through the native and simulated builds. [Reth's simulated wait](../research/dst/reth.md#one-test-two-different-waits) uses a channel that can retain an early notification. A lost wakeup on the native condition variable still needs a native check. If a substitute [always fills gaps](../research/dst/tempo.md#why-the-first-simulator-misses-this-failure) before announcing new data, run the real component to discover gaps during restart.

**How will the writer vary a history?** Start with explicit choices around one decision. Interrupt just before and after it. Then enumerate short sequences or let a seed choose among eligible actions and permitted faults. Record the actual choice and outcome at each step. If the next recorded action is unavailable on replay, report where the histories diverged. Never silently choose a replacement.

**Which orders must the verifier cover?** Use [bounded model checking](../research/2026-12-16-bounded-model-checking.md#which-choices-must-fit-in-one-search) when a small set of choices must be explored together. If a restart can race a retry, require a search that permits both in the same history. One reproduced violation can justify rejection. Credit only the combinations and bounds the runner finished. Use seeded simulation for longer histories.

**Try two orders.** Let the store save the upload but delay visibility. Make the successful reply and the retry timer due together. Deliver the reply first in one run and fire the timer first in another. Honor cancellations and record any second send. Query status while the bytes are hidden. A fresh client sees the same miss as in the lost dispatch case.

[Distinguish dispatch, completion and visibility](../research/dst/tempoflare.md#can-the-toy-claim-an-archive-that-never-happened) for that key and attempt. Tempoflare's toy checks stored bytes directly, so its archive check can miss a client read failure.

When replies are stable, [match recordings by request](../research/dst/tempoflare.md#one-recording-three-comparisons) so retries can change the order. Flag missing answers. If answers can change, model that change or observe the service. Record which operation each fault actually interrupted. A retry that combines writes can eliminate later interruptions.

**Should the simulator grow or shrink?** Give the verifier [two histories that require different verdicts](../research/2026-12-16-simulator-history.md#when-should-a-simulated-component-be-replaced). If both can occur but look identical, improve the observation. If a substitute rules one out, restore the missing interaction. A direct test can settle how a consumer handles an event. Keep a separate case for the producer when the question is whether it emits that event in time.

## What must the verifier see?

Before agents generate cases, name the implementations, calls and observations required for acceptance. Have the verifier derive expected effects independently and keep a record outside the component that can fail. For each attempt capture the participant, operation ID, virtual time, request, result and relevant state changes. Compare effects even when calls succeed. If a reference shares the disputed rule, [derive the affected value separately](../research/dst/tempolang.md#what-if-both-paths-agree).

**Did the case reach the decision?** To test priority, check both requests arrived [before releasing a busy actor](../research/dst/tempo.md#dst-11--applying-commonware-to-existing-actors). For an [agent-written setup](adversarial-verification.md#did-the-agent-produce-the-intended-state), check the state and pending replies at handoff. To credit a particular recovery action, withhold just that action in a second run. Require the same pending work first. Recovery by another route leaves the proposed cause open.

**What must survive a restart?** Record [submission and acknowledgment separately](../research/dst/nanocode.md#dst-01--virtual-execution-and-durable-agent-sessions). Inspect durable contents before reopening if [reopening can finish writes](../research/dst/commonware.md#what-can-reopening-change). Read [actual values with empty caches](../research/dst/tempoflare.md#dst-18--storage-device-and-reopen-checks) before retry. If a commit was in flight, require [all reads to fit one legal state](../research/dst/tempolang.md#dst-07--storage-and-restart-histories). Interrupt [a separate recorder](../research/dst/tempo.md#dst-15--antithesis-and-multi-node-zones) too. Check whether losing one receipt lets an earlier outcome satisfy another request.

**When is progress owed?** Check forbidden effects throughout the run. For the upload, read as soon as status says `ready`, before advancing time. For recovery, [restore the promised conditions](../research/dst/tempolang.md#safety-under-faults-progress-after-recovery) and follow [that same item](../research/dst/goempo.md#dst-33--delayed-certification-in-the-voter) to completion. A later success on another item can hide a missed retry. For a completion deadline, check [when the item actually finished](../research/dst/nanoevolve.md#dst-38--slot-deadlines-and-pending-work). If a step limit ends the search before the required observation, the case is inconclusive.

For service during isolation, [keep the failed links blocked and require a reply to a fresh request](../research/dst/comparisons.md#dst-28--tigerbeetles-vopr-as-a-design-reference). Account for [pending sends and alternate routes](../research/dst/commonware.md#what-crosses-the-cut). If stragglers need help, [stop new work but keep finished peers communicating](../research/dst/tempo.md#dst-13--four-validators-in-the-proposed-harness).

## Can the judge catch the defect?

Agree with the project owner on which checks can block acceptance. Before widening the search, have an independent verifier run three controls through the actual acceptance path.

1. **A legitimate history passes.** Require the service to withhold `ready` while the bytes are hidden. End faults, release visibility and witness the refresh read those bytes. Now require `ready` on the next query and compare the client's read with the original upload.
2. **A known defect fails for the expected reason.** In a disposable build, restore an old bug or mark the upload ready on the store's reply. Show the change took effect while the object was hidden. Require the premature `ready` and failed client read for the same key. A timeout, unrelated crash or missed setup earns no detection credit.
3. **Missing evidence blocks acceptance.** Remove a required result. Match planned cases to actual invocations, settings, observations and verdicts on the submitted build. A missing implementation or empty call list leaves a comparison open. [A reported success can omit a check](../research/dst/reth.md#when-a-false-record-makes-a-test-pass). Keep ranking and reuse blocked until every required case passes through [the last event that can reverse credit](../research/dst/nanoevolve.md#how-could-incomplete-work-score-higher).

Keep the accepted cases, comparisons, observations and verdict outside candidate writers' control. If writers can change the checks, withhold acceptance until the verifier can reproduce the result independently.

**Can the simulator still test a changed handler?** Have the verifier trace the decisive input from a production caller and [show that the simulator delivers it](../research/2026-12-16-simulator-correctness.md#can-this-driver-reach-the-disputed-branch). A call count can hide a missing argument. If the runner restores a snapshot, feed the same next event to a restored copy and to one rebuilt from startup. Compare their decisions. A matching hash can miss a field the simulator never saved.

**Did the judge change?** In the [rqlite campaign report](../research/dst/comparisons.md#what-changed-during-the-rqlite-campaign), a new internal check failed while both original external checks kept passing. Review judge changes separately. Compare both versions on the same histories and reserve a second defect before crediting broader detection. If the old check missed a required violation, [revisit the decisions that depended on it](competitive-implementation.md#when-the-evidence-changes).

## Who gets the next assignment?

**Prove one handoff.** Give the verifier the exact command, revision, toolchain, dependencies, flags, binaries, initial state, raw inputs, seeds and event trace. Include the last agreed state and first violation with expected and actual values. On the unchanged build, compare decoded operations, choices, times, faults and observations through the violation. [Successful replay can reproduce a failure](../research/dst/tempolang.md#what-to-hand-off) and a matching digest can omit timestamps.

**Where should replay start?** Use a fresh process when the inputs suffice. If live state matters, give the verifier a private fork of a verified checkpoint [before dispatch](../research/dst/comparisons.md#which-pending-command-survives). Forking can drop queued work. Resubmit the commands and verify each delivery. Replay from startup if the checkpoint is unavailable or earlier events are disputed.

- **Different replay?** Give the harness owner the first differing event. Resolve it before assigning a product fix.
- **Missing prerequisite?** Give the scenario author the last witnessed step and let them change only the setup or allowed fault choices. Leave the continuation and checks with the verifier.
- **Wrong alarm or escaped defect?** Have the verifier [challenge the protection](adversarial-verification.md#would-the-protection-reject-the-wrong-behavior). [Commonware's checker](../research/dst/commonware.md#dst-27--commonwares-false-stall-and-planted-stall) could count a delivery during its own queries and then wait for another.
- **Confirmed violation without a planted defect?** Give one writer the failure and limit edits to the affected implementation. Shorten the history only if [both sizes replay the same disagreement](../research/dst/nanorust.md#what-must-survive-reduction) on the required implementations. Keep the original.

**Can a second investigator finish independently?** Suppose the corpus records `ready` and a successful read after a retry. Could a client read the bytes immediately? Give one owner the missing observation first. Have the verifier enforce the invariant on replay by reading through a fresh client at every `ready`. That settles the new execution only.

If both explanations remain plausible, [split the investigation](adversarial-verification.md#run-a-verification-wave). One explorer seeds a fuzzer with the upload and varies restarts and retries to find a committed upload that was never sent. Another holds the requests fixed and varies when a stored object becomes visible relative to the reply and status query. Give each a budget and the same protected read check. Have the verifier distinguish missing dispatch from acknowledged but hidden bytes before assigning repairs. Merge duplicate failures.

## When should the swarm spend more?

Give writers [a focused regression](../research/dst/nanocode.md#dst-03--how-the-simulator-becomes-a-development-gate) for each confirmed failure. On the combined revision, have the verifier require the original case to pass and repeat the controls. Require the triggering conditions again or show how the repair prevents them. [The same input can decode to zero commands](../research/dst/tempo.md#why-the-first-simulator-misses-this-failure) on another revision.

**More schedules?** Widen a sweep when shared changes affect other paths or an untested order could change acceptance. First show the runner can vary that order. Leave enough time to replay findings on the integrated build. Let the runner distribute seeds and interruption points. Stop when required cases are settled, attempts repeat the same gap or review capacity runs out. Report missing cases to the project owner.

**Which results warrant an investigator?** Check [how much time went to runs capable of testing the disputed behavior](../research/2026-12-16-simulation-campaigns.md#which-work-actually-got-the-time). Count distinct orders reached and obligations checked. Preserve examples by violated rule and first differing event before a summary drops slower failures. Give one investigator related cases until replay distinguishes separate causes.

**Cheaper setup?** Share preparation only before [the first operation exposed to faults](../research/dst/commonware.md#where-does-fault-counting-start). Give workers [private storage copies](../research/dst/commonware.md#what-crosses-a-restart) when only durable bytes matter. Preserve elapsed time for pending deadlines. For a disputed cached build, [compare against a clean build of the requested revision](../research/dst/nanorust.md#dst-37--cache-isolation-for-concurrent-clients).

**A different environment?** Consider [hosted exploration](../research/dst/tempo.md#dst-14--antithesis-and-reth-state-root-checks) when local scheduling cannot vary the decisive order and a verifier can recover that order, request and response. A retry can sample another case. Stop extending the model when actual disk behavior, interoperability, host visibility or elapsed performance decides the claim. Carry the same inputs and expected effects into a real run. Report which build and histories passed, what remains uncontrolled and who can accept the result.
