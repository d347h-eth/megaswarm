# Operating a swarm

The **lead** coordinates the agents and [intervenes when progress stalls](#when-to-intervene). The **rider** is the human directing the effort. The project sets acceptance and publication authority. The guidance is Megaswarm's synthesis.

## Assignments and handoffs

For each [independent contribution](coordination.md#decompose-the-assignment), name the owner, decision, scope of edits, judge and observation that would rule the result out. [Test the judge](#protect-the-decision) and [reserve time and spend for integration and review](infrastructure.md#can-we-fund-the-next-wave) before dispatch.

**What must come back?** Give the worker [context for its role](coordination.md#what-each-agent-sees) and a stopping condition. Require the artifact or witness, tested revision, inputs, deviations, failed attempts and remaining uncertainty. Identify the [next decision](research/2026-12-14-repository-evidence.md#goempo-turned-a-disagreement-into-a-handoff) and [who can act on it](research/2026-12-16-swarm-topologies.md#designated-owners-and-direct-requests).

**How should the lead collect results?** Read a small batch directly. Use a [script for fixed comparisons](research/2026-12-15-evidence-reduction.md#what-one-script-can-do). When [readers interpret separate groups of records](research/2026-12-15-evidence-reduction.md#when-the-records-need-judgment), verify coverage by ID as well as totals.

- Match reports to planned IDs. Track worker status separately from the verdict. A [successful wait](research/2026-12-15-evidence-reduction.md#what-a-successful-wait-can-hide) can leave workers active. A completed worker can report failure.
- For automated collection, require a typed verdict and a pointer to the full evidence. Retain each attempt's build, input, observation and cost. Count repeated delivery once. When grouping symptoms, retain the count and [a witness for each distinct violated rule or first divergence](research/2026-12-16-simulation-campaigns.md#could-the-report-hide-another-cause).
- [Recover clipped or previously delivered output](research/2026-12-15-evidence-reduction.md#what-a-successful-wait-can-hide) before judging the worker. Send contradictory observations together for [a check that distinguishes them](methods/parallel-investigation.md#dispatch-one-pass).

### Is the result ready for acceptance?

Require a pass on every mandatory case for the submitted revision. A confirmed violation can rule out a candidate early. A missing or disputed result blocks acceptance. [Locate the attempt](#claims-interruptions-and-recovery) before retrying. If a bad result advanced, [trace the verdict through selection](#protect-the-decision).

Check [how complementary patches interact](methods/parallel-implementation.md#when-the-base-moves) or [what actually transferred from a winning candidate](methods/competitive-implementation.md#what-a-win-actually-establishes). If several paths survived integration, [identify which one each caller uses](methods/parallel-implementation.md#did-two-writers-take-on-the-same-behavior). Recheck after removing any path. Give the [authorized owner](coordination.md#where-should-delegation-stop) the verdict and remaining uncertainty.

Close a satisfied assignment, [assign a confirmed failure](#choose-the-next-assignment-from-measurements) or [wait for the event that can settle it](#should-the-swarm-wake-again). Evaluate [whether the swarm helped](#is-the-swarm-helping) separately.

### Did the simplification remove work?

Have the verifier replay a case that needed the old mechanism, including recovery if relevant. Check the caller's outcome independently. Where several paths now share a rule, [derive the expectation outside that rule](research/2026-12-16-swarm-architecture.md#which-rule-should-have-one-owner).

Ask which writers would still have to coordinate on the same follow-up edit. Trace [any work the surviving component absorbed](research/2026-12-16-architecture-discovery.md#did-the-work-disappear-or-move) under the original workload. If the caller or replacement cannot be exercised, report the deletion and leave the claimed benefit open.

## Choose the next assignment from measurements

Check the [raw observation behind the report](research/2026-12-15-recurring-assignments.md) on the named revision. Establish which code ran, what reached the consumer and which constraint still limits the outcome. Retire resolved assignments and keep the regression checks. [Recheck which workers can proceed](coordination.md#which-work-is-ready-now) before releasing another batch.

- **Missing prerequisite or suspect measurement.** Give one owner the setup or reporting failure. Hold dependent repairs. If a bad verdict already guided work, [trace what it influenced](methods/competitive-implementation.md#when-the-evidence-changes).
- **Required behavior failed.** Give the smallest reproducible violation to the responsible writer. Keep the original with the independent judge. Have one investigator distinguish shared causes before [splitting repairs](coordination.md#decompose-the-assignment).
- **The bottleneck moved.** Ask the current owner to [recheck the whole workload](methods/parallel-implementation.md#can-two-optimizations-land-together). If another change removed the wait, cancel redundant work. If the wait moved to a peer, give that owner the new trace. [Choose writers again](methods/parallel-investigation.md#who-should-write-next) if the work now splits differently.
- **An improvement target remains open.** Check mandatory constraints first. [Compare the baseline and target separately](research/2026-12-15-recurring-assignments.md#what-uphill-can-propose). A gain can still miss a target, and a regression can still meet it. [Compare alternatives](methods/competitive-implementation.md#run-a-bounded-comparison) only if the remaining gain could justify another wave.
- **The objective is unclear.** [A metric without a preferred direction](research/2026-12-15-recurring-assignments.md#what-uphill-can-propose) needs a ruling. If the score no longer predicts the outcome, [revisit it with the rider](#which-work-deserves-the-riders-attention).

**Could a peer clear the finding without fixing it?** Have an independent verifier compare the original cases against [the same target](research/2026-12-17-quality-measurements.md#which-target-did-the-writer-inherit) on both revisions. Account for added, missing and skipped cases separately. If [coverage changed](research/2026-12-17-quality-measurements.md#did-the-swarm-introduce-the-regression), remeasure the baseline before assigning regressions. A team can meet its target while an individual defect persists. Recheck that case before closing the repair. For [improved detection](research/2026-12-17-quality-measurements.md#would-a-higher-score-demonstrate-a-repair), ask the verifier to show which previously missed violation the combined revision now catches.

### When should a lead reopen an approach?

Record the losing workload and revision, [why the approach lost](research/2026-12-16-campaign-leadership.md#which-condition-would-justify-a-new-assignment) and what would overturn the decision. If another change removes the wait or alters the available resources, ask one investigator to verify the change and rerun the decisive comparison on the current base. Apply the same conditions to the incumbent. Keep withdrawn measurements out of selection.

Separate **what to maintain, what to try next and what to enable**. A lead can [retain a better-tested implementation](research/2026-12-16-campaign-leadership.md#did-the-new-conditions-change-the-decision) while leaving it disabled. If a useful part could also help the incumbent, [test that part separately](research/2026-12-16-campaign-leadership.md#what-should-the-next-lead-authorize) before paying for the whole design.

When [handing the campaign to another lead](research/2026-12-16-campaign-leadership.md#what-reached-the-next-swarm), distinguish active code from merged but unused work. For [temporary paths](methods/parallel-implementation.md#did-two-writers-take-on-the-same-behavior), pass on the owner and the case that would allow retirement. Include rejected alternatives, unresolved checks, remaining budget and [who can authorize the next trial](#when-should-the-lead-interrupt-the-rider). Identify the next owner, hypothesis and spending limit. Stop if no affordable result would change a decision.

## Should the swarm wake again?

Use [one bounded loop](research/2026-12-16-autonomous-campaigns.md#one-start-for-two-weeks-of-work) for a finite goal. For recurring cases, [wake the next owner on an event](research/2026-12-16-autonomous-campaigns.md#from-alert-to-recovery) that can advance the decision. Save the case, baseline, evidence, rejected approaches, owner and next event. Let workers stop while they wait. In a [simulation campaign](methods/deterministic-simulation.md#when-should-the-swarm-spend-more), the runner can keep exploring without waking a coding agent for every seed.

1. **Match the event.** Compare the failure, workload, revision and time window with open cases. Route repeats to the current owner. [A later check can unblock review](research/2026-12-16-autonomous-campaigns.md#could-the-next-round-duplicate-a-worker) without another patch. An obsolete revision may need no worker.
2. **Check eligibility.** [Classify the observation](#choose-the-next-assignment-from-measurements). Have [one dispatcher](infrastructure.md#3-distributed-coordination) check active attempts and [remaining budget including outstanding charges](infrastructure.md#can-we-fund-the-next-wave). Pause work requiring [a new ruling](#when-should-the-lead-interrupt-the-rider). When several investigations stall at the same tool, assign one repair and verify the blocked step by replay.
3. **Check the effect.** After an authorized change, [verify recovery](research/2026-12-16-autonomous-campaigns.md#from-alert-to-recovery) on affected cases against comparable baseline cases. Close on recovery. Assign a residual gap explicitly. If nothing improved, reopen the diagnosis with the failed prediction.

**Are agents creating their own work?** If fixes [trigger repeated reviews](research/2026-12-16-autonomous-campaigns.md#when-review-keeps-restarting), set a limit for automatic rounds. At the limit, pause both sides and escalate unresolved findings. Check whether the harness actually stops or only prompts the author. Before reverting a rejected change, retire queued attempts and [check for surviving workers](#claims-interruptions-and-recovery) that could restore it.

## When to intervene

### Where did progress stop?

Name the decision that is waiting and the last revision that earned acceptance. Compare one blocked contribution with one that got through. Follow the same attempt from assignment to execution, delivery, independent check and integration. **Intervene at the first missing result.** A busy worker or a completed turn alone says little about progress.

- **No visible result.** [Check the worker and the collector](research/2026-12-16-swarm-diagnosis.md#did-the-worker-finish-without-reaching-the-lead) before retrying. Compare completion time with [when the observer last looked](research/2026-12-16-swarm-diagnosis.md#is-the-observer-falling-behind). If a return is missing but the artifact survives, [recover the attempt](#claims-interruptions-and-recovery) and check the artifact. A batch can be [waiting for just one child](research/2026-12-15-evidence-reduction.md#when-the-records-need-judgment).
- **Everyone is busy, but one decision is stuck.** Ask each blocked owner which result would let it proceed. If they all name the same missing input, give it one owner and pause dependent starts. If the input exists, find [what still holds the slots](research/2026-12-16-swarm-diagnosis.md#what-is-delaying-the-next-launch). A reviewer or publishing step can be blocking collection after writers finish.
- **Completed work changes nothing.** Match the result to the current requirement and its consumer. If the need disappeared, cancel queued copies. Otherwise have the owner [confirm the reported effect](research/2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer) before commissioning another change.
- **The checks pass but the handoff fails.** Confirm that the writer and consumer exercised the [same path](research/2026-12-16-swarm-architecture.md#can-each-writer-check-their-side). If the writers depend on conflicting decisions, [resolve the conflict](research/2026-12-16-swarm-diagnosis.md#are-the-writers-converging-or-undoing-work) before retrying.

If the split caused the stall, [reconsider who owns the next result](coordination.md#when-should-the-lead-reorganize-the-swarm). Change one constraint where possible. Confirm that the blocked contribution now reaches its owner, passes the relevant check and stays accepted through the next integration. If the queue merely moves, trace the next wait. If the intervention adds cost without improving [accepted progress](#is-the-swarm-helping), undo it or shrink the wave.

### Which work deserves the rider's attention?

**Which gains are worth keeping?** Group proposals by the outcome users experience. Show a before-and-after trace and [the cost of keeping the change](research/2026-12-16-swarm-rider.md#which-gains-were-worth-keeping). If two efforts accelerate the same step, measure what the second adds with the first in place.

**Is the swarm optimizing the wrong score?** Check the winner on [a workload users rely on](research/2026-12-16-swarm-rider.md#what-did-the-benchmark-leave-out). Reject violations of agreed requirements. If the score improves without helping the task, pause and propose measuring it directly. For an unresolved tradeoff, show both outcomes, ask which loss would be unacceptable and recheck both candidates under the ruling.

**Is attention limiting throughput?** Match [pending rulings](research/2026-12-16-swarm-rider.md#can-the-rider-take-on-more) to blocked work. [Group related cases](research/2026-12-16-swarm-rider.md#which-incidents-need-attention-first) and surface the evidence that would change the highest-impact decision.

### When should the lead interrupt the rider?

[Apply existing requirements](research/2026-12-16-swarm-rider.md#which-gains-were-worth-keeping) within the project’s delegation limits. Escalate unresolved intent, conflicting priorities and requests beyond delegated spending, access or publication limits. Pause only the affected work.

**Ask for one decision.** Group requests for the same ruling. Give the revision, evidence, missing checks, remaining budget and blocked work. Show a case that distinguishes the options, the lead's recommendation and the cost of each choice.

**Propagate and verify the ruling.** Replace obsolete assignments. For an isolated patch, the lead can [apply the ruling at review](research/2026-12-15-supervision.md#one-ruling-two-possible-answers) if waiting cannot spread the mistake. If a step cannot safely continue or repeat, [verify that it stopped](#claims-interruptions-and-recovery). Update affected writers, judges, delegates and [replacement briefs](coordination.md#keep-the-session-fork-it-or-start-fresh).

[Acknowledging a correction](research/2026-12-15-supervision.md) can precede acting on it. Check what already ran and [what remains queued](coordination.md#which-messages-cannot-wait). Give each affected owner the same [case that separates the old and new interpretations](research/2026-12-16-agent-communication.md#which-workers-must-apply-a-shared-ruling). Compare the actual effects against the ruling, then repeat on the combined revision. Hold late approvals and [revisit decisions made under superseded criteria](methods/competitive-implementation.md#when-the-evidence-changes).

### Workers keep fixing the same failure

Compare the earliest failing observation, proposed cause, starting tree and input. Keep deliberate independent replication when it tests a contested claim. If [two claims name one defect](coordination.md#self-assignment-from-a-pool-of-ready-work), keep one writer and preserve distinct witnesses. If one failure hides others, [survey separately](methods/parallel-implementation.md#differential-execution). After the fix, check which failures remain before releasing more work.

### Reviewers keep finding the same mistake

Pause only work that depends on the disputed rule. Have an independent reader compare a rejected case with a similar case the owner allows.

- If writers and reviewers applied different instructions, [correct the briefs](coordination.md#which-implementation-rules-reach-each-role).
- If the shared rule is wrong, have its owner revise the instructions, [review changes to the judge separately](#protect-the-decision) and [notify affected agents](coordination.md#which-messages-cannot-wait).
- If each patch follows the rule but the combination fails, give [one investigator the failing interaction](#where-did-progress-stop).
- If the rule is sound and the violations are real, assign one owner per confirmed cause. Run a check across the batch if it can reliably distinguish the two cases at low cost.

[Verify the correction on a sample](methods/parallel-implementation.md#repeating-a-change-at-scale) before resuming. Recheck affected work, including earlier approvals.

### The swarm agrees on an unsupported interpretation

If multiple findings rely on the same measurement, [check its source](methods/parallel-investigation.md#what-could-make-every-reader-wrong). [Give a fresh reader the original observations](methods/parallel-investigation.md#discovery-and-validation-need-different-context). Suspend dependent decisions if the judge [accepts a known violation](methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior). Ask the owner to resolve ambiguity.

### Planners reverse one another or the lead falls behind

Look at the decisions waiting for the lead. If unrelated edits queue behind one integrator, [route only the disputed changes to a reconciler](research/2026-12-16-swarm-topologies.md#planning-and-reconciliation) where the project permits. If several agents need the same answer, give it to the [nearest common planner](coordination.md#recursive-planners-and-workers), notify affected owners and check the first combined change. If owners already agree, verify whether dependent failures clear as the change propagates. Look for shorter waits without more reversals.

### The evaluator or reviewer cannot keep up

Compare time waiting for review with time spent checking and repairing. If finished work piles up, reduce new starts and protect confirmation of the strongest result. [Serialize interfering measurements](coordination.md#when-the-evaluator-determines-the-split). If reviewers repeat the same work, [group common edits](methods/parallel-implementation.md#repeating-a-change-at-scale), retaining exceptions and individual verdicts. Resume only when review fits the [remaining budget](infrastructure.md#can-we-fund-the-next-wave). If the checks miss failures, repair them before adding reviewers. If the lead must repeat the investigation, [require a reproducible witness](methods/parallel-investigation.md#dispatch-one-pass) and check whether it resolves the disputed finding.

### Competing candidates plateau

Check [which alternatives actually ran](research/2026-12-16-campaign-leadership.md#what-should-the-next-lead-authorize) and [which proposals the current build still needs](methods/competitive-implementation.md#is-another-wave-justified). Hold selection if the evaluator cannot distinguish candidates. Honor controller stops. Preserve the last verified result and the condition that could justify reopening the search.

### Spending rises while accepted progress stalls

Identify [which decision changed](#what-activity-counts-miss) because of the last worker's contribution. If the reviewer and writer keep reopening the same issue, [stop the loop](methods/generator-evaluator.md#adapt-the-loop) and return the disputed case to its owner. Stop dispatching when even the strongest remaining result cannot be checked in time.

## Claims, interruptions and recovery

**Is an attempt missing or is its verdict unreliable?** If the inputs, build, baseline or judge were faulty, [freeze dependent decisions](methods/competitive-implementation.md#when-the-evidence-changes) first. When work is also missing, locate surviving jobs and keep their outputs out of selection.

**What actually ran?** For work that can outlive an agent, keep the claim, revision, inputs, target, host, job ID, cancellation authority and outputs [outside the conversation](infrastructure.md#4-durable-agent-infrastructure). Trace each attempt from [dispatch to receipt](research/2026-12-15-distributed-execution.md#what-a-restored-session-can-tell-you). Even a [drained queue can hide a failed send](research/dst/nanorust.md#what-would-justify-a-repair). Restoring a parent session leaves each child's status to check.

**What would happen if it ran twice?**

- **Shared effects.** Monitor the old job or [recover its artifact](research/2026-12-15-distributed-execution.md#goempos-surviving-replays-and-a-later-rollback). [A detached job can outlive its lease](research/2026-12-15-distributed-execution.md#which-claim-does-the-replacement-hold). Confirm the former writer cannot change the checkpoint and validate the saved state before resuming. Resolve uncertain writes by receipt or independent observation before dependent work proceeds.
- **Isolated attempts.** Allow a bounded retry when it cannot change the original result or distort the measurement. Serialize attempts competing for the resource being measured. Retain both costs and results. Resolve conflicting evidence before acceptance.

**What can a late result change?** Check current ownership at the point of effect. If expiry permits takeover, [test delayed replies before and after reassignment](research/dst/nanocode.md#dst-02--worker-claims-takeover-and-child-agents). If ownership cannot be enforced, have one authorized owner apply isolated outputs. Retain counterexamples from superseded workers. One that reproduces on the current revision can reopen a decision.

Match [recovered outputs](research/2026-12-15-distributed-execution.md) to [acceptance requirements](#is-the-result-ready-for-acceptance). For remaining obligations, [rebuild the brief](coordination.md#keep-the-session-fork-it-or-start-fresh) and [fund the retry](infrastructure.md#can-we-fund-the-next-wave).

## Protect the decision

**What can the judge establish?** Give an independent verifier control of the [required cases and expected effects](research/2026-12-15-independent-evaluation.md#one-transaction-three-recipients). Fix the acceptance thresholds before comparing attempts. Within the project's permissions, automate only decisions the verifier can establish independently. Use partial checks for feedback. If a writer can change the reference, cases, scoring or observations, require independent reproduction with protected checks.

**What blocks acceptance?** A [scoring command can succeed despite a missed target](research/2026-12-17-quality-measurements.md#would-a-higher-score-demonstrate-a-repair). If a check only reports violations of a mandatory rule, send the report to a reviewer who can withhold approval. A total can establish that the batch fits its budget. If each writer has a limit, check each separately.

**Can one writer rely on another's check?** Ask which violations the [compiler rules reject](research/2026-12-17-constraint-enforcement.md#could-the-repair-disable-the-protection) and which dependencies the [import checker forbids](research/2026-12-15-shared-rules.md#goempo-gives-storage-a-filesystem). A well-typed reply can still [misreport whether a write ran](research/2026-12-17-constraint-enforcement.md#did-the-claimed-mutation-run). Have the verifier check [each required effect](research/2026-12-17-constraint-enforcement.md#can-one-writers-improvement-hide-anothers-regression) on the combined revision and [replay the order](methods/adversarial-verification.md#what-should-the-swarm-simulate) if timing matters.

**Would the wrong repair still pass?** Send a known solution, a shortcut that skips work and a [repair that clears the first error but breaks the same promise](research/2026-12-17-constraint-enforcement.md#could-the-repair-disable-the-protection) through the same path. Require the solution to pass and both bad changes to fail for the [predicted reason](research/dst/reth.md#when-a-false-record-makes-a-test-pass). Withhold a required input in a separate attempt. Before relying on automatic acceptance, [verify the controller blocks both rejected and incomplete results](infrastructure.md#can-we-trust-the-swarm-to-run-unattended).

**What if there is only one full run?** Exercise the controls on [the stages you can repeat](research/2026-12-15-independent-evaluation.md#one-transaction-three-recipients). Tell the owner which stages remain untested. Reserve the final run for the fixed combined revision after local checks. Require every mandatory verdict before acceptance or [parent selection](methods/competitive-implementation.md#when-agents-should-build-on-each-other).

**Does the replay corpus preserve the evidence?** Trace the disputed value from capture through conversion to the input the judge actually read. [Recover missing state or repair the conversion](research/2026-12-16-corpus-replay.md#when-must-the-owner-reacquire-state) before assigning dependent fixes. [Assign reproducible disagreements separately](methods/adversarial-verification.md#run-a-verification-wave) from comparisons that never ran.

**Where did a bad approval originate?** Stop automatic promotion. If the judge passed a known violation, repair the check. If it rejected the work but the controller advanced it, [test the handoff](infrastructure.md#can-we-trust-the-swarm-to-run-unattended). Trace the controls through selection before resuming. [Revisit affected results](methods/competitive-implementation.md#when-the-evidence-changes).

**What does a retry establish?** Distinguish wrong results, timeouts and missing evidence. Retain first attempts and all costs. Compare strategies under the same budget and retry rules. To replace a score with new executions, [repeat the full set on one build](research/2026-12-15-independent-evaluation.md#what-to-check-in-other-runners).

**Who can change the criteria?** Workers can propose revisions. The authorized owner adopts them. Suspend affected selection and [review changes to the judge separately](research/2026-12-16-swarm-qualification.md#changes-to-the-judge). Repeat the controls. For subjective outcomes, [calibrate the critic](methods/generator-evaluator.md#adapt-the-loop) with the owner and reserve disputed choices for them.

## Is the swarm helping?

Name a result the extra worker should change or a wait it should remove. Trace one contribution through [the decision it changed](research/2026-12-16-agent-communication.md#when-can-a-worker-go-directly-to-a-peer) and verification on the combined revision. If the same handoff keeps consuming work, [challenge the shared design](coordination.md#change-ownership-or-challenge-the-architecture).

For a local comparison, give a capable solo agent the same workload, tools, budget and acceptance criteria. Include coordination, retries, review and integration. Report distinct accepted results, elapsed time, reversals and human intervention. Without a [matched solo run](research/2026-12-16-swarm-economics.md#what-the-cost-comparisons-measure), report the swarm’s outcome and leave its advantage open.

### Should we keep a change to the swarm?

Identify the role or handoff that could change the outcome. Set the minimum worthwhile gain and the regressions that rule it out.

Start both setups from the same revision on the same cases. Verify [which model and harness actually ran](coordination.md#did-the-requested-model-actually-run). If several things changed together, judge the combination.

Compare the decisions each setup got right or missed on [known failures and clean work](research/2026-12-16-swarm-qualification.md#what-can-real-reviewers-settle). Confirm the change on cases held out from tuning. Keep it only for workloads where the gain survives review and repair. If the evidence is inconclusive, keep the current setup.

### What the cost comparisons measure

Match costs to the tasks used for the verdict. A result on shared tasks and a cost estimate across different runs cannot establish the cost of that gain. See [Nanocode's comparison and its limits](research/2026-12-16-swarm-economics.md#what-the-cost-comparisons-measure).

### What activity counts miss

Count the decisions that independent work changed. Several patches may belong to a single chain, and a nearly complete batch can still miss the deadline for reconciliation. Check [what overlapped and what reached the decision owner](research/2026-12-16-swarm-economics.md#what-activity-counts-miss) before adding agents.
