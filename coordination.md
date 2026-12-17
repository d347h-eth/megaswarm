# Organizing a swarm

Start with two proposed assignments. **If one worker stopped, what could the other still return that a verifier could check?** If the answer is nothing, settle the dependency first.

The target project sets permissions and acceptance rules. The choices below are Megaswarm's synthesis of [team reports and implementation evidence](research/2026-12-16-swarm-topologies.md).

## Decompose the assignment

Split by what workers can establish independently. Two readers can study the same file. Writers editing separate files can still make incompatible decisions.

- **Unknown behavior.** [Split observable questions](methods/parallel-investigation.md#dispatch-one-pass). One reader can probe a reference while another derives expectations independently. [Reconsider who should write](methods/parallel-investigation.md#who-should-write-next) once the cause is clear.
- **Complementary changes.** [Assign each owner a demonstrable part](methods/parallel-implementation.md#run-a-wave). Name the interaction only the combined revision can prove. Give one owner the first working version of a shared interface. If successive waves keep waiting for it, [reconsider the boundary](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).
- **Competing solutions.** [Give each writer a different hypothesis](methods/competitive-implementation.md#run-a-bounded-comparison) against the same baseline. Evaluate any combination of entries as a new candidate.
- **A disputed guarantee.** [Divide histories or defect classes](methods/adversarial-verification.md#turn-evidence-into-assignments) among explorers. Give the verifier control of the continuation and verdict.
- **Missing intent.** Send the decision to its owner. Keep only investigations that could supply new evidence for the ruling.

### Who checks the plan?

Ask for an independent challenge when one assumption could misdirect several workers. Give a fresh reader the original goal, limits and access to the affected callers. Before showing the split, ask [what the swarm must deliver, preserve or retire](research/2026-12-17-planner-verification.md#which-obligations-did-the-planner-miss). Compare with the actual briefs. Which obligation lacks an active owner? Which planned change invalidates another worker's starting point?

- **Proposed shared component.** Ask [which existing path comes closest](#change-ownership-or-challenge-the-architecture) and what it demonstrably lacks. If one probe can settle the choice, [skip the design panel](research/2026-12-17-planner-verification.md#when-should-a-design-review-hold-up-the-writers). Before waiting for another review, name the decision it could reverse and the latest time a writer could still act on it. Start permitted work common to both plans.
- **Two valid changes could undo each other.** Ask each writer for a case that [passes its own checks but breaks the other requirement](research/2026-12-17-planner-verification.md#could-both-writers-be-right). Give one owner both requirements for the contested decision. If the second writer builds on the first, pass along the behavior to preserve and replay both cases after the handoff.
- **A finding contradicts the plan.** Ask the lead which assignment changed or [what evidence ruled the finding out](research/2026-12-17-planner-verification.md#did-the-lead-use-the-contrary-evidence). Give the writer the decisive observation. If several agents keep reconstructing it, try one owner from investigation through repair. Keep independent acceptance.
- **Required work looks infeasible.** Compare the forecast with verified completions and remaining capacity. [Revisit priorities](research/2026-12-17-planner-verification.md#when-should-the-lead-reopen-the-split) as that evidence changes. If several assignments depend on a failed assumption, ask for a fresh split of just those obligations.

Keep a local repair with its owner. If the lead repeatedly ignores verified results, ask the rider to reconsider who plans the work. Before transferring control, have the successor [reconstruct current rulings](#keep-the-session-fork-it-or-start-fresh), surviving work and unresolved checks. Judge the new split by whether the missing result reaches its caller and [survives verification](operation.md#where-did-progress-stop).

### When the evaluator determines the split

**One failure masks the rest.** Preserve the first strict failure. Use a [diagnostic copy with reference substitutions](methods/parallel-implementation.md#differential-execution) to expose later disagreements. Group them by cause before assigning writers. If none can be isolated, keep one owner on the first.

**One check serves many workers.** Enumerate cases and reconcile every verdict. [Share a result](research/2026-12-16-swarm-topologies.md#parallel-reviews-and-shared-checks) when workers need the same observation from the same build. Run interfering measurements in turn. If build slots are scarce, prepare patches independently and [reserve a host for the native check](infrastructure.md#where-should-agents-run). Match its revision and local edits to the reviewed patch.

**One final review is available.** Use one writer if only one competing alternative can be judged. Complementary work can share a review when each owner checks their part and the reviewer can verify the [combined revision](methods/parallel-implementation.md#when-the-base-moves).

### Which work is ready now?

Replan when a result arrives, a required input changes or a task stalls. Ask each waiting owner **what exact result would let them start, who can supply it and which check will become possible**. Include dependencies outside the current batch. A parent task can be waiting for a child that is free to run.

- **Split** once each worker can return a checkable result without the other's unfinished edits. [Release ready work](research/2026-12-16-dynamic-scheduling.md#how-many-workers-could-make-progress-now) as inputs pass verification. A slow unrelated worker need not hold up the next assignments.
- **Merge** investigations that reproduce the same cause. When writers keep changing each other's assumptions, give [one owner the contested decision](research/2026-12-16-dynamic-scheduling.md#where-should-the-lead-split-or-merge-work). Keep distinct failing cases. Split again after a working handoff demonstrates the shared rule.
- **Retire** work whose result can no longer change the decision. Confirm the original problem disappeared on the integrated revision. Stop or redirect pending attempts, account for [surviving work](operation.md#claims-interruptions-and-recovery) and notify downstream owners. If a prerequisite failed, decide whether to repair it, replace it or withdraw dependent work.

**Is there a real cycle?** Follow the waits and check who can actually claim work. If a worker can produce the missing input, let it proceed. If the chain loops back with nobody able to start, settle the disputed decision or supply an agreed input so one side can demonstrate its behavior. If the work is inseparable, [give one writer the coupled part](research/2026-12-16-dynamic-scheduling.md#which-result-unlocks-the-next-test). Verify the real interaction before closing the dependency.

**Which task gets the next slot?** Prefer work that makes a consequential test possible or releases blocked owners who can act on the result. When a required task repeatedly loses to cheaper starts, identify what would slip if it waited another round. If that would block acceptance, [reserve the next slot it can use](research/2026-12-16-dynamic-scheduling.md#what-can-changing-priority-fix). Check that the allocation actually advances a waiting task. If review is full, fund verification first.

**Reuse or start fresh?** [Retain the worker](#keep-the-session-fork-it-or-start-fresh) for a related follow-up that can use its trace. Give an unrelated investigation or blind challenge a clean session. Avoid [interrupting unfinished work](research/2026-12-16-dynamic-scheduling.md#when-should-an-idle-slot-stay-empty) just to fill a slot. Confirm that the worker claimed the new task and received its brief. A dispatcher can count an [idle agent still assigned elsewhere](research/2026-12-16-dynamic-scheduling.md#should-the-dispatcher-reuse-an-idle-agent).

Ask whether a milestone restricts starting work or only accepting it. [Explore early](research/2026-12-16-dynamic-scheduling.md#when-can-work-move-ahead-of-the-milestone) only where permitted, with a fixed input and budget. Keep the milestone open until its required check passes.

## Choose a topology

Choose who assigns work, who resolves disagreements and who can accept the combined result. Mix topologies where the handoff is clear. A [designated owner](#lead-and-designated-owners) can distribute independent failures from a shared queue while the lead retains the integration decision. As results arrive, [recheck readiness](#which-work-is-ready-now) and [revisit ownership](#when-should-the-lead-reorganize-the-swarm).

### Lead and designated owners

Use stable ownership when interfaces are known and the work crosses few boundaries. Give each writer exclusive authority over its edits. Let owners [request changes from peers directly](research/2026-12-16-swarm-topologies.md#designated-owners-and-direct-requests) within the agreed contract. [Route a change to the contract](#which-messages-cannot-wait) to the owner who can settle it for both sides.

### Self-assignment from a pool of ready work

Use a pool when independent cases arrive faster than a lead can assign them. Workers claim ready cases as they finish. Before assigning a second writer, check whether [different task names describe one defect](research/2026-12-16-swarm-topologies.md#claims-and-duplicate-work). Retest remaining cases after integration. When the pool collapses to one shared blocker, give it one owner.

Have competing launchers [settle claims together](infrastructure.md#3-distributed-coordination). Check [which claims count against a shared limit](research/dst/nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit) and how to [recover abandoned work](operation.md#claims-interruptions-and-recovery).

### Recursive planners and workers

Delegate planning when several areas can advance on separate decisions and one lead cannot keep them supplied. Each planner owns its area's combined result. Workers return findings and unresolved dependencies to that planner. Take cross-area disagreements to the nearest planner with authority over both.

If every patch queues behind one integrator, let owners integrate routine work where permitted and [send disputed interactions to a reconciler](research/2026-12-16-swarm-topologies.md#planning-and-reconciliation). Remove a planning layer that only forwards decisions.

### Implementer, independent reviewers and fixer

Use separate roles when one mistaken rule could spread across a batch. Let reviewers challenge the proposal independently, then give one fixer the reconciled objections. Escalate errors in the shared rule before applying local repairs everywhere. Reserve review capacity for affected work. [Keep an additional reviewer](operation.md#spending-rises-while-accepted-progress-stalls) when their findings justify the cost. For one artifact, the [original writer can revise it](methods/generator-evaluator.md).

### Controller and competing populations

Use a controller when a judge can rank candidates repeatedly and audited results can guide later attempts. The controller allocates experiments and selects parents. Each writer owns one candidate. Check [which parents the controller actually sends](research/2026-12-16-swarm-topologies.md#competing-populations) and keep unreviewed winners out of [later assignments](methods/competitive-implementation.md#when-agents-should-build-on-each-other). For one comparison, a lead can assign alternatives directly.

## When should the lead reorganize the swarm?

**What changed since dispatch?** Name the next decision and the evidence that could change it. Keep the current split if changing owners would only repeat the investigation. If finished work is waiting for review, [check it](operation.md#the-evaluator-or-reviewer-cannot-keep-up) before adding writers.

- **Several investigations point to one repair.** If every report depends on the same measurement, have a verifier check the effect by another route. Give one writer the smallest input that isolates the cause. Keep distinct cases for replay. [Matching symptoms can hide separate causes](research/2026-12-17-swarm-reorganization.md#how-many-repairs-do-the-findings-justify).
- **One failure hides the rest.** With an executable reference, have a verifier [expose later failures](methods/parallel-implementation.md#differential-execution) while the owner fixes the first. Add writers only for failures that reproduce independently on equivalent inputs. Recheck which assignments survive the first repair.
- **A comparison settles a design choice.** Once the agreed test distinguishes the alternatives on the intended workload, give one owner the [selected interface](research/2026-12-17-swarm-reorganization.md#when-can-competitors-start-building-together). Move contenders onto complementary changes they can verify against it. Keep a rival if it still tests an open question or serves a distinct workload. Verify the combination before adopting it.
- **Everyone waits for the lead.** If unrelated work queues for assignment, [let workers claim ready cases](#self-assignment-from-a-pool-of-ready-work) within their authority. If workers keep reversing the same decision, [give it one owner](research/2026-12-17-swarm-reorganization.md#which-decisions-stay-central). The lead can set one priority while workers divide the work themselves.

### Change ownership or challenge the architecture?

Ask each writer **what would still block the next edit if everyone agreed on the design?** If a single ruling clears the wait, [propagate the decision](#which-messages-cannot-wait). If the conflict keeps returning, give an independent reviewer the conflicting changes and affected callers. Ask each owner to confirm or contest the finding with a reproducible case.

- **Independent changes collide in one place.** Pause writes there. Give one agent the [smallest split that would let both owners proceed](research/2026-12-17-swarm-reorganization.md#should-writers-share-more-code-or-less). Resume separate ownership once each can demonstrate its change and a verifier can exercise the interaction. Keep one writer if the edits must still move together.
- **Separate paths keep needing the same correction.** Give one writer the common rule. Have each caller's owner bring a case that could require different behavior. Keep the verifier's expected result independent of the shared implementation.
- **Every proposal assumes the same mechanism is necessary.** Ask a fresh reader [which caller still needs it](research/2026-12-17-campaign-learning.md#who-challenges-an-inherited-design). If only one exception survives, narrow the work to it. If the verifier can exercise the affected callers without it, [test removal](operation.md#did-the-simplification-remove-work) before funding more optimizations.

For a recurring defect, give a background reviewer the rule and a legitimate exception. Send confirmed violations to the writers and [disputed rules](operation.md#reviewers-keep-finding-the-same-mistake) to the owner.

### Which assignments survive the change?

If only the explanation is in doubt, give a fresh investigator the original observations. If the check was faulty, [withdraw dependent verdicts](methods/competitive-implementation.md#when-the-evidence-changes) and keep the patches for rechecking. Preserve work that can still affect acceptance. If no current assignment serves the new goal, [rebuild around the next decisive check](research/2026-12-17-swarm-reorganization.md#recover-the-team-or-replace-the-assignments). If no affordable check could change the decision, stop.

Retire superseded requests and [locate surviving jobs](operation.md#claims-interruptions-and-recovery). Confirm the previous owner can no longer change the transferred work. Give the new owners the trusted revision, rulings, counterexamples and remaining budget. Tell the verifier which assumption changed.

At the next comparable edit, check whether the predicted wait or repeated repair disappeared and the result still passed integration. Include time spent on the switch. If the cost merely moved to another worker or reviewer, [reconsider the split](operation.md#should-we-keep-a-change-to-the-swarm).

## Which role needs a different model?

Spend additional reasoning where **a mistaken judgment would send several workers in the wrong direction**. Examples include choosing between designs, interpreting a disputed guarantee and reconciling incompatible results. Give the disputed judgment to a capable lead or independent verifier. If nobody can test the proposed answer, spend the next attempt on a distinguishing check. Return unresolved intent to its owner.

Try a cheaper worker for a bounded probe or a change with a stable interface and an independent check. Ask for the revision, input, predicted effect, observed result and replay command. Have the verifier repeat the decisive case and a nearby case that should still pass. If verification requires repeating the search, narrow the assignment or keep it with one writer.

### What would another attempt change?

- **Every worker lacks the same input, tool or ruling.** Assign the prerequisite once. Challenge a disputed check before judging worker ability.
- **The worker still has a useful lead.** Keep it for the next discriminating test. If it keeps repeating one explanation, [restart with the verified evidence](#keep-the-session-fork-it-or-start-fresh) and ask for a competing explanation.
- **Parts work alone and fail together.** Transfer the smallest failing combination to one integration owner. Preserve both local results. Ask which assumption fails across the handoff.
- **The same local obligation fails under a trusted check.** Confirm the worker had the required inputs, permissions and time. If the miss persists, [try a more capable worker](research/2026-12-16-model-allocation.md#who-should-get-the-next-attempt) on that case within the remaining budget. Decide in advance which result would justify another attempt. Failure alone cannot identify a model limit.

**What crosses the handoff?** Preserve the original task, current rulings, evidence and a recoverable checkpoint. [Locate surviving work](operation.md#claims-interruptions-and-recovery) before authorizing another writer. For interrupted work, transfer observations that would be expensive to reconstruct. For a suspect diagnosis, give the replacement a chance to interpret the facts independently. If the edits themselves are suspect, retain a clean starting point as well. [Evidence on transferring history varies](research/2026-12-16-model-allocation.md#what-should-the-replacement-inherit) with the direction and reason for the switch.

**Was it worth it?** If the replacement saw the earlier findings, credit the handoff. To compare models, match the hints and [verify the actual model, effort and starting tree](research/2026-12-16-model-allocation.md#did-the-model-selector-change-the-model). Count [lead effort, review and rework](research/2026-12-16-model-allocation.md#does-the-cheaper-team-beat-doing-it-solo), including [work a new planner commissions](research/2026-12-16-model-allocation.md#can-changing-the-planner-change-the-worker-bill). Keep the switch only if [accepted work improves at comparable cost or time](operation.md#should-we-keep-a-change-to-the-swarm). No general price or failure-count threshold is established.

## Where should delegation stop?

**Can a writer assign a helper?** Check the helper's account, inherited roles, tools, writable files and [share of the budget](infrastructure.md#can-we-fund-the-next-wave). A request to avoid edits relies on cooperation unless the workspace enforces it. Return work outside the assignment to the lead.

**Can that helper judge the patch?** If the writer can redirect the review or select what reaches the approver, use the findings for repairs. Assign acceptance checks to an independent reviewer reporting directly to the decision owner. For blind review, check which peer reports the reviewer can read.

**Who controls publication?** A workflow that publishes every draft lets the writer choose the message. Where approval is required, bind it to the exact artifact and destination. Verify that publication stops if either changes or approval is missing. An independent lead may combine verification, approval and publication if authorized for all three.

See [how delegated authority reaches the result consumer](research/2026-12-15-delegated-authority.md).

## What each agent sees

Share the objective, current rulings, starting revision, permitted inputs and edits, judge, budget and [required handoff](operation.md#assignments-and-handoffs). Decide which conclusions must remain independent. Check actual visibility through prompts, files, inherited history and [the agent directory](research/2026-12-16-agent-communication.md#can-quiet-reviewers-still-see-one-anothers-answers). For independent judgments, collect each answer before sharing proposals. If a reader already saw a peer's answer, count it as informed review or rerun blind where independence matters.

- **Independent discovery.** Give readers original evidence and a question. Withhold suspected answers and peer conclusions. For [validation](methods/parallel-investigation.md#discovery-and-validation-need-different-context), reveal the specific claim and ask a fresh reader to disprove it.
- **Complementary work.** Share confirmed facts, interfaces and coverage boundaries. Notify affected workers immediately when a decision invalidates their assignment.
- **Competing ideas.** Withhold sibling solutions for independent starts. For refinement, disclose an audited parent, its limitations and selected attempts. Record shared ancestry.
- **Critique and repair.** Give the [critic](methods/generator-evaluator.md#adapt-the-loop) the artifact and criteria without the writer's defense. Return a failed criterion and witness to the writer. Give a [scenario author](methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) the last stage reached. Keep the verdict logic and withheld cases with the verifier. Once a case informs a repair, count it as known.

### Which implementation rules reach each role?

Give writers, reviewers and fixers the same approved version of each [applicable rule](methods/parallel-implementation.md#which-rules-belong-in-every-assignment). Check which instructions each role actually receives, including [guides outside the edited directory](research/2026-12-17-implementation-instructions.md#can-each-worker-find-the-governing-instructions). A [custom brief](research/2026-12-17-implementation-instructions.md#what-happens-when-a-lead-customizes-several-roles) can replace one role's defaults and extend another's. Limit [temporary exceptions](research/2026-12-17-implementation-instructions.md#where-does-a-temporary-exception-end) to the experiment that needs them.

Before extending a [new or revised rule](research/2026-12-17-implementation-instructions.md#which-review-comments-should-change-future-assignments) to more workers, ask its owner for a violation and a similar case to allow. Have a writer and a reviewer judge both independently. Compare each answer with the owner's ruling. If either misses a case, supply any missing instructions and take unresolved conflicts to the owner. When a correction affects acceptance, confirm [a new review ran](research/2026-12-17-implementation-instructions.md#did-the-corrected-review-run) under the revised rule.

### Which messages cannot wait?

Send a [live update](research/2026-12-16-agent-communication.md#does-a-live-channel-pay) if another worker could use it now to avoid invalid work or unblock a decision. Keep routine progress for the handoff.

- **One peer can act within the agreed rules.** [Send the owner](research/2026-12-16-agent-communication.md#when-can-a-worker-go-directly-to-a-peer) the revision, failing input, expected and observed effects, and the blocked check. The owner verifies the local change. The finder repeats the wider comparison. For planner-routed work, return both results to the assigning planner.
- **Findings overlap or conflict.** Compare the first differing observation under the same assumptions. Keep one repair owner for duplicates and preserve distinct witnesses. For incompatible interpretations, send both cases and the affected work to the nearest lead authorized to decide. Pause only the dependent edits.
- **A ruling changes several assignments.** Publish the decision once, name what it replaces and notify every affected writer and verifier. Share the corrected requirement with independent investigators while withholding proposed solutions. Check [queued follow-ups](research/2026-12-16-agent-communication.md#can-an-urgent-change-leave-an-older-task-queued). An urgent correction can arrive first and an older task can still start later. [Check that affected workers applied the ruling](operation.md#when-should-the-lead-interrupt-the-rider) before accepting dependent work.

**What changes as the swarm grows?** If each of `n` workers sends one update to every peer, that round costs `n × (n − 1)` deliveries. If several agents keep requesting the same fact, [put it in the shared brief](research/2026-12-16-agent-communication.md#when-does-writing-once-help). When one output already supplies the next worker's input, try dropping the extra report. If the lead spends its time forwarding routine requests, let the two owners talk directly within their authority.

Count repeated questions and rejected sends separately from useful exchanges. A single broadcast can still demand a read from every worker. Verify who received it before relying on it. Keep the change if comparable assignments show less waiting or rework without more missed corrections or higher total cost. Restore direct contact if decisions arrive late. There is no established team-size threshold for switching channels.

### Keep the session, fork it or start fresh?

- **Retain** a worker that can use its last trace to correct a report or choose a distinguishing input.
- **Fork** when independent follow-ups need the same costly investigation. Check [which turn and corrections survived](research/2026-12-16-swarm-context.md#which-history-survives). Count an inherited assumption as one source.
- **Restart** an investigator that keeps testing one example while obligations go unchecked. Supply the same code, original scope and verified coverage. Protect the reference across the first build. Compare [new cases settled at equal spend](research/2026-12-16-swarm-context.md#when-did-a-restart-help), including repeated work. An early gain can disappear by the end.
- **Rebuild** when continuity is uncertain. Recover the ruling, revision, unresolved checks and remaining limits from outside the conversation. Make them mandatory in the brief. If they do not fit, split the task or narrow it with the owner. Leave prior explanations optional.

**Test the handoff.** Change a requirement on a disposable task. [Rebuild before and after acknowledgment](research/2026-12-16-swarm-context.md#can-the-brief-lose-a-correction), then after compaction and restart. Verify the next worker receives the ruling and can retrieve the evidence. Withhold the newly required verdict. If the old result still passes, [repair the acceptance check](operation.md#protect-the-decision).

### What should the next round inherit?

**What must survive?** Send an isolated failure and the reviewer's reason to its owner. If several workers repeat it, [check the shared instruction](operation.md#reviewers-keep-finding-the-same-mistake). For changed criteria, [verify the ruling](operation.md#when-should-the-lead-interrupt-the-rider) before carrying results forward. For recurring defects, preserve the trigger and required behavior. After a rewrite, have a verifier [plant the fault on a disposable copy](research/2026-12-17-campaign-learning.md#can-a-historical-check-still-protect-the-next-campaign). Require the current path to reject it for the intended reason before relying on the inherited check.

**Who needs the advice?** Send a tactic only to workers facing the same constraint. Include a similar case where it should be skipped. Before wider use, compare [fresh workers with and without the advice](research/2026-12-17-campaign-learning.md#should-every-worker-receive-the-lesson) on unseen cases under the same budget. Check who acted on it, gains and losses by case and the cost of producing it. Withdraw advice that causes an unacceptable miss and confirm it no longer reaches new workers.

**Does an old rejection still apply?** Keep the rejected approach, revision, workload and full verdict. Before steering workers away from it, [check the original reason](research/2026-12-15-inherited-knowledge.md). When the condition changes, [retest the decision](operation.md#when-should-a-lead-reopen-an-approach) and update pending prompts. If the original judgment was unsound, [trace the decisions that depended on it](methods/competitive-implementation.md#when-the-evidence-changes).

**When should workers start fresh?** If writers repeatedly work around an [inherited constraint](research/2026-12-17-campaign-learning.md#who-challenges-an-inherited-design), ask a fresh investigator [which caller still needs it](#change-ownership-or-challenge-the-architecture). Withhold the old rationale until the investigator commits to a prediction. If competing writers stall, try [restarting from the verified incumbent](research/2026-12-17-campaign-learning.md#what-should-a-fresh-search-team-keep) with prior attempts out of view. Keep current obligations, judge and stop conditions. Compare accepted progress against continuing from that checkpoint.
