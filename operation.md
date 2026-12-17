# Operating a swarm

The **lead** coordinates the agents and [intervenes when progress stalls](#when-to-intervene). The **rider** is the human directing the effort. The project sets acceptance and publication authority. The guidance is Megaswarm's synthesis.

## Assignments and handoffs

For each [independent contribution](coordination.md#decompose-the-assignment), name the owner, decision, scope of edits, judge and observation that would rule the result out. [Test the judge](#protect-the-decision) and [reserve time and spend for integration and review](infrastructure.md#can-we-fund-the-next-wave) before dispatch.

**What must come back?** Give the worker [context for its role](coordination.md#what-each-agent-sees) and a stopping condition. Require the artifact or witness, tested revision, inputs, deviations, failed attempts and remaining uncertainty. Identify the [next decision](research/2026-12-14-repository-evidence.md#goempo-turned-a-disagreement-into-a-handoff) and [who can act on it](research/2026-12-16-swarm-topologies.md#designated-owners-and-direct-requests).

**How should the lead collect results?** Read a small batch directly. Use a script when fixed rules can reduce many reports. Assign independent groups of traces to readers only where interpretation requires judgment.

- Match reports to planned IDs. Track worker status separately from the verdict. A [successful wait](research/2026-12-15-evidence-reduction.md#what-a-successful-wait-can-hide) can leave workers active. A completed worker can report failure.
- For automated collection, require a typed verdict and a pointer to the full evidence. Retain each attempt's build, input, observation and cost. Count repeated delivery once. When grouping symptoms, retain the count and [a witness for each distinct violated rule or first divergence](research/2026-12-16-simulation-campaigns.md#could-the-report-hide-another-cause).
- Retrieve clipped evidence. Send contradictory observations together for [a check that distinguishes them](methods/parallel-investigation.md#dispatch-one-pass).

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
- **An improvement target remains open.** Check mandatory constraints first. A gain can still miss a target, and a regression can still meet it. [Compare alternatives](methods/competitive-implementation.md#run-a-bounded-comparison) only if the remaining gain could justify another wave.
- **The objective is unclear.** [A metric without a preferred direction](research/2026-12-15-recurring-assignments.md#what-uphill-can-propose) needs a ruling. If the score no longer predicts the outcome, [revisit it with the rider](#which-work-deserves-the-riders-attention).

**Could a peer clear the finding without fixing it?** Have an independent verifier compare the original cases against [the same target](research/2026-12-17-quality-measurements.md#which-target-did-the-writer-inherit) on both revisions. Account for added, missing and skipped cases separately. If [coverage changed](research/2026-12-17-quality-measurements.md#did-the-swarm-introduce-the-regression), remeasure the baseline before assigning regressions. A team can meet its target while an individual defect persists. Recheck that case before closing the repair. For [improved detection](research/2026-12-17-quality-measurements.md#would-a-higher-score-demonstrate-a-repair), ask the verifier to show which previously missed violation the combined revision now catches.

### When should a lead reopen an approach?

Record the losing workload and revision, [why the approach lost](research/2026-12-16-campaign-leadership.md#which-condition-would-justify-a-new-assignment) and what would overturn the decision. If another change removes the wait or alters the available resources, ask one investigator to verify the change and rerun the decisive comparison on the current base. Apply the same conditions to the incumbent. Keep withdrawn measurements out of selection.

Separate **what to maintain, what to try next and what to enable**. A lead can [retain a better-tested implementation](research/2026-12-16-campaign-leadership.md#did-the-new-conditions-change-the-decision) while leaving it disabled. If a useful part could also help the incumbent, [test that part separately](research/2026-12-16-campaign-leadership.md#what-should-the-next-lead-authorize) before paying for the whole design.

When [handing the campaign to another lead](research/2026-12-16-campaign-leadership.md#what-reached-the-next-swarm), distinguish active code from merged but unused work. For [temporary paths](methods/parallel-implementation.md#did-two-writers-take-on-the-same-behavior), pass on the owner and the case that would allow retirement. Include rejected alternatives, unresolved checks, remaining budget and [who can authorize the next trial](#when-should-the-lead-interrupt-the-rider). Identify the next owner, hypothesis and spending limit. Stop if no affordable result would change a decision.

## Should the swarm wake again?

Use [one bounded loop](research/2026-12-16-autonomous-campaigns.md#one-start-for-two-weeks-of-work) for a finite goal. Keep a standing campaign when cases recur or decisions repeatedly wait on external events. Save the case, baseline, evidence, rejected approaches, owner and next event. Let workers stop while they wait. In a [simulation campaign](methods/deterministic-simulation.md#when-should-the-swarm-spend-more), the runner can keep exploring without waking a coding agent for every seed.

1. **Match the event.** Compare the failure, workload, revision and time window with open cases. Route repeats to the current owner. [A later check can unblock review](research/2026-12-16-autonomous-campaigns.md#could-the-next-round-duplicate-a-worker) without another patch. An obsolete revision may need no worker.
2. **Check eligibility.** [Classify the observation](#choose-the-next-assignment-from-measurements). Have [one dispatcher](infrastructure.md#3-distributed-coordination) check active attempts and [remaining budget including outstanding charges](infrastructure.md#can-we-fund-the-next-wave). Pause work requiring [a new ruling](#when-should-the-lead-interrupt-the-rider). When several investigations stall at the same tool, assign one repair and verify the blocked step by replay.
3. **Check the effect.** After an authorized change, [verify recovery](research/2026-12-16-autonomous-campaigns.md#from-alert-to-recovery) on affected cases against comparable baseline cases. Close on recovery. Assign a residual gap explicitly. If nothing improved, reopen the diagnosis with the failed prediction.

**Are agents creating their own work?** Limit automatic review and repair rounds. At the limit, [pause both sides](research/2026-12-16-autonomous-campaigns.md#when-review-keeps-restarting) and escalate unresolved findings. Before reverting a rejected change, retire queued attempts and [check for surviving workers](#claims-interruptions-and-recovery) that could restore it.

## When to intervene

### Where did progress stop?

Name the decision that is waiting and the last revision that earned acceptance. Compare one blocked contribution with one that got through. Follow the same attempt from assignment to execution, delivery, independent check and integration. **Intervene at the first missing result.** A busy worker or a completed turn alone says little about progress.

- **No visible result.** [Check the worker and the collector](research/2026-12-16-swarm-diagnosis.md#did-the-worker-finish-without-reaching-the-lead) before retrying. Compare completion time with [when the observer last looked](research/2026-12-16-swarm-diagnosis.md#is-the-observer-falling-behind). If a return is missing but the artifact survives, [recover the attempt](#claims-interruptions-and-recovery) and check the artifact. A batch can be waiting for just one child.
- **Everyone is busy, but one decision is stuck.** Ask each blocked owner which result would let it proceed. If they all name the same missing input, give it one owner and pause dependent starts. If the input exists, find [what still holds the slots](research/2026-12-16-swarm-diagnosis.md#what-is-delaying-the-next-launch). A reviewer or publishing step can be blocking collection after writers finish.
- **Completed work changes nothing.** Match each return to the current requirement, its consumer and the decision it changed. [Check for a finding nobody acted on](research/2026-12-16-swarm-diagnosis.md#what-actually-timed-out) before commissioning the same work. If the original need disappeared, close the assignment, cancel queued copies and keep stale results out of acceptance.
- **The checks pass but the handoff fails.** [Match each check to the changed revision](research/2026-12-16-swarm-diagnosis.md#is-the-lead-actually-checking-the-work) and an input that would expose the old behavior. Compare the [last working pair of components](research/2026-12-16-swarm-diagnosis.md#are-the-writers-converging-or-undoing-work) with the current pair. Give one investigator the first failing interaction. A check near a return in time may have exercised unrelated work.

If the split caused the stall, [reconsider who owns the next result](coordination.md#when-should-the-lead-reorganize-the-swarm). Change one constraint where possible. Confirm that the blocked contribution now reaches its owner, passes the relevant check and stays accepted through the next integration. If the queue merely moves, trace the next wait. If the intervention adds cost without improving [accepted progress](#is-the-swarm-helping), undo it or shrink the wave.

### Which work deserves the rider's attention?

**Which gains are worth keeping?** Group proposals by the outcome users experience. Show a before-and-after trace and [the cost of keeping the change](research/2026-12-16-swarm-rider.md#which-gains-were-worth-keeping). If two efforts accelerate the same step, measure what the second adds with the first in place.

**Is the swarm optimizing the wrong score?** Check the winner on [a workload users rely on](research/2026-12-16-swarm-rider.md#what-did-the-benchmark-leave-out). Reject violations of agreed requirements. If the score improves without helping the task, pause and propose measuring it directly. For an unresolved tradeoff, show both outcomes, ask which loss would be unacceptable and recheck both candidates under the ruling.

**Is attention limiting throughput?** Compare [pending rulings](research/2026-12-16-swarm-rider.md#can-the-rider-take-on-more) with blocked assignments. Track time to decision, when work resumed and what passed review. Defer lower-priority work when rulings arrive too late to matter. If people repeatedly [relay information](research/2026-12-16-swarm-rider.md#why-were-agents-waiting), give agents direct access to that evidence within existing permissions.

### When should the lead interrupt the rider?

Apply existing requirements directly. Escalate unresolved intent, conflicting priorities and requests beyond delegated spending, access or publication limits. Pause only the affected work.

**Ask for one decision.** Group requests for the same ruling. Give the revision, evidence, missing checks, remaining budget and blocked work. Show a case that distinguishes the options, the lead's recommendation and the cost of each choice.

**Propagate and verify the ruling.** Replace obsolete assignments. If an isolated patch is nearly complete, checking it may cost less than redirecting the writer. If a step cannot safely continue or repeat, [verify that it stopped](#claims-interruptions-and-recovery). Update affected writers, judges, delegates and [replacement briefs](coordination.md#keep-the-session-fork-it-or-start-fresh).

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

Before adding reviewers, [trace what their answers depend on](methods/parallel-investigation.md#what-could-make-every-reader-wrong). Check whether a dissenting result reached the lead. [Give a fresh reader the original observations](methods/parallel-investigation.md#discovery-and-validation-need-different-context) and a way to challenge the shared assumption. Suspend dependent decisions if the judge [accepts a known violation](methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior). Ask the owner to resolve ambiguity.

### Planners reverse one another or the lead falls behind

Look at the decisions waiting for the lead. If unrelated approvals queue behind one person, delegate routine rulings within established authority. If several agents need the same answer, give it to the [nearest common planner](coordination.md#recursive-planners-and-workers), notify affected owners and check the first combined change. If owners already agree, verify whether dependent failures clear as the change propagates. Look for shorter waits without more reversals.

### The evaluator or reviewer cannot keep up

Compare time waiting for review with time spent checking and repairing. If finished work piles up, reduce new starts and protect confirmation of the strongest result. [Serialize interfering measurements](coordination.md#when-the-evaluator-determines-the-split). If reviewers repeat the same work, [group common edits](methods/parallel-implementation.md#repeating-a-change-at-scale), retaining exceptions and individual verdicts. Resume only when review fits the [remaining budget](infrastructure.md#can-we-fund-the-next-wave). If the checks miss failures, repair them before adding reviewers. If verification keeps repeating the entire investigation, narrow what workers must return to one reproducible case. [Reconsider the split](#spending-rises-while-accepted-progress-stalls) if the lead still has to redo it.

### Competing candidates plateau

Stop ranking if the evaluator cannot distinguish candidates. Before [funding another wave](methods/competitive-implementation.md#is-another-wave-justified), check [which alternatives actually ran](research/2026-12-16-campaign-leadership.md#what-should-the-next-lead-authorize) and [what they inherited](methods/competitive-implementation.md#when-agents-should-build-on-each-other). If each repair revives an earlier failure, keep both cases. Check whether workers were changing each other's inputs. Pause overlapping writes, [locate surviving work](#claims-interruptions-and-recovery) and name one integrator. Have an independent verifier replay both cases on the submitted revision. Take conflicting requirements to their owner. Honor controller stops.

### Spending rises while accepted progress stalls

- **Which contributions changed a decision?** Keep [parallel probes](methods/parallel-investigation.md#what-supports-this-division) with one writer when only discovery benefited. Try [one final critique](methods/generator-evaluator.md#what-teams-tried) if repeated reviews added little. Stop dispatching when even the strongest remaining result cannot be checked in time.
- **Can a reviewer be dropped?** On the same revision, have the acceptance owner compare [added and missed findings](research/2026-12-15-abandoned-swarms.md#which-findings-disappeared). One missed blocker can outweigh several additions. Restore the check or reviewer that caught it.
- **Can one agent finish?** Replay the [failure that justified the handoff](research/2026-12-15-abandoned-swarms.md#could-the-writer-also-find-the-fault). Retire the handoff on similar work when a [broader comparison](#is-the-swarm-helping) confirms savings without losing required coverage. Keep acceptance independent.

## Claims, interruptions and recovery

**Is an attempt missing or is its verdict unreliable?** If the inputs, build, baseline or judge were faulty, [freeze dependent decisions](methods/competitive-implementation.md#when-the-evidence-changes) first. When work is also missing, locate surviving jobs and keep their outputs out of selection.

**What actually ran?** For work that can outlive an agent, keep the claim, revision, inputs, target, host, job ID, cancellation authority and outputs [outside the conversation](infrastructure.md#4-durable-agent-infrastructure). Trace each attempt from [dispatch to receipt](research/dst/nanorust.md#dst-36--startup-and-forwarding). An empty queue can follow a failed send. Restoring a parent session leaves each child's status to check.

**What would happen if it ran twice?**

- **Shared effects.** Monitor the old job or [recover its artifact](research/dst/nanorust.md#dst-35--shared-work-across-machines). A new claim cannot stop an old process. Confirm the former writer cannot change the checkpoint and validate the saved state before resuming. Resolve uncertain writes by receipt or independent observation before dependent work proceeds.
- **Isolated attempts.** Allow a bounded retry when it cannot change the original result or distort the measurement. Serialize attempts competing for the resource being measured. Retain both costs and results. Resolve conflicting evidence before acceptance.

**What can a late result change?** Check current ownership at the point of effect. If expiry permits takeover, [test delayed replies before and after reassignment](research/dst/nanocode.md#dst-02--worker-claims-takeover-and-child-agents). If ownership cannot be enforced, have one authorized owner apply isolated outputs. Retain counterexamples from superseded workers. One that reproduces on the current revision can reopen a decision.

Match [recovered outputs](research/2026-12-15-distributed-execution.md) to [acceptance requirements](#is-the-result-ready-for-acceptance). For remaining obligations, [rebuild the brief](coordination.md#keep-the-session-fork-it-or-start-fresh) and [fund the retry](infrastructure.md#can-we-fund-the-next-wave).

## Protect the decision

**What can the judge establish?** Freeze the cases, expected effects and thresholds before dispatch. Within the project's permissions, automate only decisions the verifier can establish independently. Use partial checks for feedback. If a writer can change the reference, cases, scoring or observations, require independent reproduction with protected checks.

**What blocks acceptance?** A [scoring command can succeed despite a missed target](research/2026-12-17-quality-measurements.md#would-a-higher-score-demonstrate-a-repair). If a check only reports violations of a mandatory rule, send the report to a reviewer who can withhold approval. A total can establish that the batch fits its budget. If each writer has a limit, check each separately.

**Can one writer rely on another's check?** Use types to exclude invalid states, compiler checks for bounds and [a linter for forbidden dependencies](research/2026-12-15-shared-rules.md#goempo-gives-storage-a-filesystem). A well-typed reply can still [misreport whether a write ran](research/2026-12-17-constraint-enforcement.md#did-the-claimed-mutation-run). Have the verifier check [each required effect](research/2026-12-17-constraint-enforcement.md#can-one-writers-improvement-hide-anothers-regression) on the combined revision and [replay the order](methods/adversarial-verification.md#what-should-the-swarm-simulate) if timing matters.

**Would the wrong repair still pass?** Send a known solution, a shortcut that skips work and a [repair that clears the first error but breaks the same promise](research/2026-12-17-constraint-enforcement.md#could-the-repair-disable-the-protection) through the same path. Require the solution to pass and both bad changes to fail for the [predicted reason](research/dst/reth.md#when-a-false-record-makes-a-test-pass). Withhold a required input in a separate attempt. Before relying on automatic acceptance, [verify the controller blocks both rejected and incomplete results](infrastructure.md#can-we-trust-the-swarm-to-run-unattended).

**What if there is only one full run?** Try the controls on [a representative case](research/2026-12-15-independent-evaluation.md) or on repeatable stages. Tell the owner what remains unknown. Reserve the final run for the fixed combined revision after local checks. Require every mandatory verdict before acceptance or [parent selection](methods/competitive-implementation.md#when-agents-should-build-on-each-other).

**Does the replay corpus preserve the evidence?** Trace the disputed value from capture through conversion to the input the judge actually read. [Recover missing state or repair the conversion](research/2026-12-16-corpus-replay.md#when-must-the-owner-reacquire-state) before assigning dependent fixes. [Assign reproducible disagreements separately](methods/adversarial-verification.md#run-a-verification-wave) from comparisons that never ran.

**Where did a bad approval originate?** Stop automatic promotion. If the judge passed a known violation, repair the check. If it rejected the work but the controller advanced it, [test the handoff](infrastructure.md#can-we-trust-the-swarm-to-run-unattended). Trace the controls through selection before resuming. [Revisit affected results](methods/competitive-implementation.md#when-the-evidence-changes).

**What does a retry establish?** Distinguish wrong results, timeouts and missing evidence. Retain first attempts and all costs. Compare strategies under the same budget and retry rules. To replace a score with new executions, [repeat the full set on one build](research/2026-12-15-independent-evaluation.md#what-to-check-in-other-runners).

**Who can change the criteria?** Workers can propose revisions. The authorized owner adopts them. Suspend affected selection and [review changes to the judge separately](research/2026-12-16-swarm-qualification.md#changes-to-the-judge). Repeat the controls. For subjective outcomes, [calibrate the critic](methods/generator-evaluator.md#adapt-the-loop) with the owner and reserve disputed choices for them.

## Is the swarm helping?

**What would another worker change?** Name an obligation one agent might miss or a delay the swarm could shorten. Decide what the lead can do concurrently and how soon a result must arrive to affect the decision. If the team keeps repeating the same handoff, [ask what would eliminate it](coordination.md#change-ownership-or-challenge-the-architecture).

- **A better answer.** If a writer and its tests assume the same disputed behavior, [probe it independently](research/2026-12-17-swarm-advantages.md#did-a-second-agent-change-the-answer). If the probe settles the question, return the case to one writer for repair and an independent verifier for confirmation. Try the same probe with one agent on comparable work.
- **A competing design.** Ask the lead [which part of the alternative survived](research/2026-12-17-swarm-advantages.md#which-part-of-a-rival-design-survived). If one component settled the dispute, narrow the next comparison to that decision and recheck the combined result.
- **Earlier delivery.** Look for [required contributions that can overlap](research/2026-12-17-swarm-advantages.md#could-the-lead-still-use-the-return). If the owner would have no time for repairs after the last worker returns, route decisive findings early or narrow the batch. Record when the combined result passes its required review, even if workers continue running.

Compare with a capable solo agent using the same cases, evidence, tools, judge and acceptance authority. Give it access to the same cheap probes and [fresh starts](coordination.md#keep-the-session-fork-it-or-start-fresh). To judge a policy that allows delegation, [count all assigned cases](research/2026-12-17-swarm-advantages.md#which-comparisons-count), including runs that stayed solo. To credit concurrency, show which work overlapped and how the lead used it.

Count distinct accepted results, missed obligations and later reversals at [equal spend and, separately, equal time](#what-the-cost-comparisons-measure). Include planning, coordination, failed attempts, waiting, confirmation and integration. Compare [time to acceptance](research/2026-12-17-swarm-advantages.md#which-budget-matters) where both succeeded. Report tasks solved only by each side, reviewer time and spend. If nothing qualified, report zero wins.

### Should we keep a change to the swarm?

Identify [which role could change the outcome](coordination.md#which-role-needs-a-different-model). Set the minimum worthwhile gain and the regressions that rule it out.

Start both setups from the same revision on the same cases. Vary one factor where possible. Check the actual role, model, effort, prompt and harness against the requested settings. Count [overrides and fallbacks](research/2026-12-15-model-evaluation.md) with the policy that allowed them. Record unknowns and judge bundled changes together.

Compare wins and losses by task. Repeat close comparisons and confirm on unseen cases. Adopt a change only for work where the gain survives review and repair. Keep the current setup if the evidence is inconclusive. Reverse a rollout if required checks regress or the gain disappears.

### What the cost comparisons measure

A larger final gain can disappear at a common spending limit. Compare the same tasks at the same cutoff and check which attempts contributed to each total. A score on shared tasks and a cost estimate across a different set cannot establish the cost of that gain. [See the study comparisons and their limits](research/2026-12-16-swarm-economics.md#what-the-cost-comparisons-measure).

### What activity counts miss

Count the decisions that independent work changed. Several patches may belong to a single chain, and a nearly complete batch can still miss the deadline for reconciliation. Check [what overlapped and what reached the decision owner](research/2026-12-16-swarm-economics.md#what-activity-counts-miss) before adding agents.
