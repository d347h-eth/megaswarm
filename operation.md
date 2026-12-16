# Operating a swarm

Use the coordination guide to [split the assignment](coordination.md#decompose-the-assignment), choose a topology and decide what each agent sees. Use this guide to supervise the resulting work. The operating recommendations are our synthesis.

## Assignments and handoffs

Work backward from what the swarm must demonstrate. For each independent contribution, decide who can change it, who will judge it and what another worker could do with a rejection. Reserve enough verification capacity to judge the combined result.

Give each worker one decision, evidence to return and a stopping condition. Ask for the tested revision, artifact or witness, failed attempts, deviations, uncertainty and next blocked decision. Keep large logs available by reference. Before dispatching a follow-up, check whether another result already resolved or invalidated it. See [Goempo's handoff between owners](research/2026-12-14-repository-evidence.md#goempo-turned-a-disagreement-into-a-handoff).

https://github.com/gakonst/goempo/commit/2529d0d126e0bc8520348ab32aaa0ccb3bf38db0

**Who should read hundreds of reports?** If fixed rules can answer the question, one agent with a script suffices. Give workers independent groups of traces when interpreting them requires judgment. For a small batch, read the reports directly.

**Did every worker return a verdict?** When a script collects replies, ask for typed fields such as the test result and a link to its evidence. Record each worker's status separately. A completed worker can report a failed test. A failed or interrupted worker may return no verdict. Track each ID until the harness reports a terminal state or the cutoff leaves it unresolved. [Nanocode still counts a closing worker as active](research/2026-12-15-evidence-reduction.md#what-a-successful-wait-can-hide).

**What can the lead skip?** Have the script match reports against the planned case IDs and flag gaps. Group repeated symptoms and show a count and one witness per group. Retain the case IDs and pointers to each attempt's tested build, input and exact observation. Count repeated delivery once. Keep each attempt and its cost. Show conflicting verdicts together for a [check that can resolve them](methods/parallel-investigation.md#dispatch-one-pass).

**How long can the lead wait?** Set the worker cutoff early enough to reserve time and capacity for repairs, reconciliation and verification. Shrink the batch if it cannot fit. Check reports as they arrive. Retrieve the original for a clipped report. One confirmed violation of a mandatory condition can rule out a candidate before the cutoff. Keep acceptance blocked while required evidence is missing or disputed.

## Choose the next assignment from measurements

1. **What changed?** Compare the report with the raw observation on the named revision. Send a disagreement to the measurement owner. A reproducible violation of a required case goes to the component owner. If a count has no preferred direction, flag the change for review and stop there.
2. **Is an experiment worth assigning?** An improvement over the last accepted result may still miss the target. A regression may still meet it. Check mandatory constraints first. Use projected gains to propose experiments. Let the lead decide which gap limits the whole workload and is worth the cost of verifying a change.
3. **How many workers can make progress?** If several misses may share a cause, ask one investigator to distinguish them. [Split independent repairs](coordination.md#decompose-the-assignment) when each has a reproducible case. If ideas compete for one outcome, [compare alternatives](methods/competitive-implementation.md#run-a-bounded-comparison) only when verification capacity permits. Record each owner, hypothesis and budget.
4. **When should the loop stop?** Set the acceptance rule before dispatch. Require complete results and enforce mandatory checks and resource limits. For optimization, confirm an end-to-end gain beyond noise. Remeasure on the accepted revision. Retire resolved or stale assignments and keep regression checks. After rejection, keep the incumbent until new evidence justifies another attempt.

See [the measurement study](research/2026-12-15-recurring-assignments.md) for a possible reporting error in Nanocode, Uphill's grouped proposals, Goempo's reported dispatch and TempoLang's rejected local gain.

## Should the swarm wake again?

**What needs to outlive the run?** Even a two-week launch rehearsal can use [one bounded loop](research/2026-12-16-autonomous-campaigns.md#one-start-for-two-weeks-of-work). Keep a standing campaign when new cases keep arriving or work repeatedly waits for review or deployment. Save each case's baseline, evidence, rejected approaches, current owner and the event that could unblock the next decision. Let the agents stop while they wait.

**Which worker does this event justify?** On a scheduled check or notification, compare the failure, workload and time window with open cases. Route repeat reports to the current owner. Have [one dispatcher](infrastructure.md#3-distributed-coordination) check the revision and active workers before assigning the next step. A [later check on the same commit](research/2026-12-16-autonomous-campaigns.md#could-the-next-round-duplicate-a-worker) can unblock review. A failure on a superseded commit may need no worker.

**Are several investigations stuck at the same step?** If a broken profiler blocks them all, assign one repair to its owner. Resume the blocked work once a replay shows agents can collect the missing evidence.

**Did the repair work?** In a [regression campaign](research/2026-12-16-autonomous-campaigns.md#from-alert-to-recovery), let the release owner decide what ships. Deployment wakes a verifier to check which requests received the fix and compare them with similar requests at baseline. Close on recovery. If the gain is partial, keep the remaining gap assigned. If nothing improved, reopen the diagnosis with the failed prediction.

**Are agents creating their own work?** Limit automatic review and repair rounds. At the limit, [pause both sides](research/2026-12-16-autonomous-campaigns.md#when-review-keeps-restarting) and bring unresolved findings to the decision owner. Before reverting a rejected fix, check that queued or surviving workers cannot restore it. Record what would justify trying again.

## Adapt a running swarm

Use the last round's evidence to decide which assignments to pause, which can continue and what would justify restarting. The responses below are adaptations of the cited cases.

### Which work deserves the rider's attention?

**Which gains are worth keeping?** Group proposals by the user task they change. Show a before-and-after trace or recording and the cost of keeping each change. If two efforts speed up the same step, have one owner measure what the second adds with the first in place. [Anthropic's engineers](research/2026-12-16-swarm-rider.md#which-gains-were-worth-keeping) judged 2 ms per send too little to justify maintaining a build plugin.

**Should the swarm keep optimizing this score?** Check the winner on [a workload users rely on](research/2026-12-16-swarm-rider.md#what-did-the-benchmark-leave-out). If a better score brings no measurable benefit to that task, pause the search and propose measuring the task directly. If gains on one workload hurt another, show both results and ask the rider which takes priority and what loss would rule out the change. Recheck the incumbent under the agreed criteria.

**Do workers need information or a ruling?** Trace [what delayed one release](research/2026-12-16-swarm-rider.md#why-were-agents-waiting). If the rider keeps reporting whether builds passed, arrange for agents to receive results for their own revisions within existing permissions. If several passing changes compete for the same release, bring their impact and dependencies to the person who decides what ships.

**Room for another campaign?** Match the [rider's inbox](research/2026-12-16-swarm-rider.md#can-the-rider-take-on-more) against blocked work. Check how long decisions waited, when work resumed and which results passed review. If rulings arrive too late to change the work or the next round would overwhelm review, recommend deferring the lowest-priority effort.

### When should the lead interrupt the rider?

**Can the project already answer?** If a migration breaks a supported file format, give the failing file to the parser owner. If support is undecided, pause removal of the reader and ask the human who owns compatibility. Also seek approval before exceeding delegated limits on spending, access or publication. Keep independent work moving.

**What should the rider see?** At checkpoints, report what now passes on which revision, missing checks and remaining budget. Group requests for the same ruling. Show one case that separates the options, the lead's recommendation, the cost of each choice and which work waits for an answer.

**Who needs the correction now?** For isolated work near completion, checking the patch can cost less than redirecting the worker. If a step cannot safely continue or run twice, pause or cancel affected work and [verify what actually stopped](#claims-interruptions-and-recovery). Record the revised rule, update pending tasks and send it to affected writers, reviewers and their delegates. Replace any assignment that contradicts it.

**Did it take effect?** [An acknowledgment alone cannot show which rule the worker used](research/2026-12-15-supervision.md). Ask each affected owner what changed and what already ran. Where available, match the instruction revision and attempt ID to each result. Test the distinguishing case on the combined revision. Hold late patches and approvals until you verify they still apply. Report what passed and what remains blocked.

### Workers keep fixing the same failure

Compare the first failing observations behind the claims. If two names describe one defect, keep one writer, collect any distinct evidence and retire duplicate claims. Anthropic's compiler history shows two claims for one defect. If one failure hides all later ones, preserve the strict run and try a separate diagnostic survey. Redistribute work only when owners can reproduce distinct problems. See “Self-assignment from a pool of ready work” in `coordination.md` and “Differential execution” in `methods/parallel-implementation.md`.

### Reviewers keep finding the same mistake

Pause work using the suspect instruction. Have an independent reader check one disputed example against the reference. If the shared rule was wrong, correct it once and verify the correction on a sample before resuming. Recheck earlier results that relied on the rule. See the translation trial in “Repeating a change at scale” in `methods/parallel-implementation.md`.

### The swarm agrees on an unsupported interpretation

Trace the agreement back to its source. Repeating a shared assumption adds no independent support. Give a fresh reader the original obligation and observations without the proposed answer. If the judge accepts a known violation, suspend affected decisions until it can reject that case. If the obligation itself is ambiguous, seek a ruling from its owner. See “Discovery and validation need different context” in `methods/parallel-investigation.md` and “Would the protection reject the wrong behavior?” in `methods/adversarial-verification.md`.

### Planners reverse one another or the lead falls behind

For contradictory decisions, pause the affected work and have the common planner settle the question once. Send the ruling to both groups and check the first combined change. For a backlog of unrelated decisions, give a planner an area it can resolve independently. If completed patches are waiting for one integrator, let owners reconcile local changes where permitted and reserve shared review for interactions. This combines lessons from distinct Cursor experiments. See “Recursive planners and workers” in `coordination.md`.

### The evaluator or reviewer cannot keep up

Pause new assignments. Reserve time to confirm the strongest outstanding result. Serialize measurements that interfere, as in TempoLang. For repeated changes, group common edits for review while retaining exceptions and per-target verdicts, as in Compose. Resume only when results can be judged within the remaining budget. If verdicts are missing or misleading, suspend acceptance and follow “Protect the decision” below. See “When the evaluator determines the split” in `coordination.md` and “Repeating a change at scale” in `methods/parallel-implementation.md`.

### Competing candidates plateau

Check whether the evaluator still distinguishes candidates from the incumbent. If it cannot, stop ranking. Otherwise inspect actual ancestry and prompts. When every worker inherited the same failed idea, try an independent start. When distinct attempts stall, a different strategy or model may merit a bounded trial. Honor the controller's stop decision. Keep the incumbent if confirmation is unaffordable or gains disappear. See Nanoevolve's rotation and Goempo's rejected gain in `methods/competitive-implementation.md`.

### Spending rises while accepted progress stalls

**Which contributions changed a decision?** Trace each accepted change or rejection to the evidence a worker supplied. If only discovery benefited from parallel work, keep [independent probes](methods/parallel-investigation.md#what-supports-this-division) and use one writer. Try [one final critique](methods/generator-evaluator.md#what-teams-tried) if repeated reviews added little. Stop dispatching if even the strongest remaining candidate cannot be checked in time.

**Can we drop a reviewer?** Compare both reviews of the same revision. Have the acceptance owner judge [new findings and those the smaller team missed](research/2026-12-15-abandoned-swarms.md#which-findings-disappeared). One missed blocker can outweigh several new suggestions. Restore the check or reviewer that caught it and verify the repair before accepting the patch.

**Can one agent now finish?** Replay the failure that justified the handoff. If a solo writer used to [lose an early clue](research/2026-12-15-abandoned-swarms.md#could-the-writer-also-find-the-fault), check whether it can now carry that clue through to a tested repair. Retire the handoff for similar work if [a broader comparison](#is-the-swarm-helping) shows that one agent meets the same requirements and saves time or money where the team is constrained. Keep acceptance independent.

## Claims, interruptions and recovery

**Who owns the task, what is still running and what has passed?** Each question can have a different answer. For a short, isolated investigation, a finding and its source may suffice. For work that can outlive an agent, record the claim, revision, inputs, target, host, job ID, cancellation authority and per-attempt outputs outside the conversation.

If agents keep losing progress, [decide what needs to persist](infrastructure.md#4-durable-agent-infrastructure). A restored parent may still need to account for each child's assignment.

**Did the request reach its destination?** If a helper forwards work, [trace the same attempt from startup to receipt](research/dst/nanorust.md#dst-36--startup-and-forwarding) before retrying. An empty queue can also follow a failed send.

**Choose recovery by the consequence of running twice.** Make work available when its dependencies pass. On interruption, locate the original attempt and check ownership at the point where the worker can affect shared state.

- **Shared effects.** Monitor a surviving job or retrieve its result. Even after a lease is released, [check that the replacement can retrieve the expected artifact](research/dst/nanorust.md#dst-35--shared-work-across-machines). Before resuming from a checkpoint, confirm the old writer can no longer change it and validate the saved state. If a write's outcome is unknown, pause dependent actions until a receipt or independent observation resolves it. A new assignment alone cannot stop an old process.
- **Isolated attempts.** A bounded retry can save time if it cannot affect the original or distort its measurement. Keep both costs and results. Before accepting a verdict, account for outstanding attempts and investigate conflicting observations. If the two runs compete for the resource being measured, run them in turn.

**Decide what a late result can change.** Check the current claim and tested revision before applying a worker's output. If expiry permits takeover, [test a delayed reply before and after the replacement claim](research/dst/nanocode.md#dst-02--worker-claims-takeover-and-child-agents). If the task system cannot enforce ownership, have one authorized owner apply results from isolated attempts. Keep useful evidence from superseded workers. A late counterexample that reproduces on the current revision can reopen a decision even after the original author lost the claim.

**Separate completion from acceptance.** Compare the observed effects and coverage with the assigned target. A successful exit can leave required work unfinished. A completed investigation can reject its candidate. See [Goempo and Nanocode](research/2026-12-15-distributed-execution.md) for surviving jobs, separate launch and work claims, and the limits of cancellation.

## Protect the decision

**What may the swarm accept automatically?** Within the project's approval rules, limit automation to claims the verifier can establish independently. Derive required cases, expected effects and thresholds from the assignment. Freeze them before dispatch. If a check covers only part of a claim, let workers use it for feedback and reserve the decision for a reviewer.

**Could skipping work improve the result?** Where the evaluation is repeatable, run a known solution and a plausible shortcut through the same submission, scoring and selection path. Require the solution to pass and the shortcut to fail for the predicted reason. When [a test passes by detecting a fault](research/dst/reth.md#when-a-false-record-makes-a-test-pass), require the recorded violation. A skipped test can also exit successfully. Then withhold a required input or verdict. If the affected candidate can still win, assign the verifier to repair the check before funding a search.

**What if the full check is expensive or can run only once?** For costly checks, try the controls on [one representative case](research/2026-12-15-independent-evaluation.md) first. If only one run is available, apply the controls to the repeatable stages. Tell the decision owner what remains unverified and what the final run must show. Reserve it for a frozen combined revision that has passed local checks. If it fails or leaves a required claim unresolved, withhold acceptance.

**Who can change the verdict?** If the writer or its code can alter the reference, cases, scoring or recorded observations, withhold automatic acceptance. Have a reviewer reproduce the result with independently retained checks. At selection, match the cases actually exercised against the frozen list. Require a passing verdict for each mandatory case on the submitted revision. Keep incomplete candidates out of selection, including [selection as parents for later agents](methods/competitive-implementation.md#when-agents-should-build-on-each-other).

If quality depends on judgment, [calibrate a critic with the decision owner](methods/generator-evaluator.md#adapt-the-loop) and reserve disputed choices for that owner. A worker can propose a change to the criteria. Only the authorized owner can adopt it.

**What does a retry establish?** Match each planned attempt to its revision, observations and verdict. Separate wrong results, timeouts and missing evidence. Use retries to diagnose failures and decide what still needs work. To compare strategies, keep first attempts visible and count all costs. If retries are part of the strategy, compare under the same budget and declared retry rules. To replace a run's score, repeat the full set on one build. See [how omitted work and selective retries change a score](research/2026-12-15-independent-evaluation.md).

If the evaluator changes, suspend selection and review the change separately. Repeat the controls on the affected stages before relying on them again. Nanocode instructs agents to count failed attempts and review scoring changes separately. TempoLang fixed a runner that silently lost expected results.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L41-L49

https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117

## Is the swarm helping?

**Compare against a capable single agent.** Give fresh sessions comparable tasks, the same evidence, tools, evaluator and acceptance authority. Try the strongest cheap intervention, such as asking one agent to probe the reference first. Compare at a fixed total spend and, separately, at a fixed deadline. Charge planning, workers, failed attempts, waiting, confirmation and integration to the swarm. Keep incomplete attempts visible and compare the same assigned cases.

Count distinct accepted outcomes, missed obligations and later reversals. Report time to a defensible result, total spend and reviewer minutes alongside them. If nothing qualified, report the spend and zero wins. Distinguish a faster submission from a faster accepted result. Expand only if another independent contribution can be judged and the gain matters under the binding constraint.

### Should we keep a change to the swarm?

**Which role is worth changing?** If probing a reference consumes most of the budget, try cheaper investigators with the same lead writing the code. If the writer has to repeat every probe, try one agent. Set the minimum worthwhile saving or quality gain and the regressions that would rule it out.

**What actually changed?** Start both setups from the same revision on the same cases. Vary one factor where possible. For each attempt, compare the assigned role, model, effort, prompt and harness revision with what the agent used and did. Record unknowns. Count overrides and fallbacks with the setup that allowed them. If the lead [overrides the worker model](research/2026-12-15-model-evaluation.md), judge the selection policy. If a model switch also changes effort, judge the combination.

**Would the gain survive another round?** Compare wins and losses by task. Repeat close comparisons to estimate variation and confirm on cases kept out of tuning. Adopt the change only for work where it reliably meets the target and passes mandatory checks. Keep the current setup if the result is uncertain. Reverse a rollout if a required check regresses or the gain disappears after review and repair.

### What the cost comparisons measure

**Repository construction.** The entrypoint's ranges come from four comparisons of solo agents with teams using the same model. The authors tested GPT-5.6 Sol on 30 random NL2Repo tasks and three Sol generations on 30 random ProgramBench tasks. They compared mean test scores when agents stopped and scored snapshots at common spending levels, pricing all generations at GPT-5.6 Sol rates. They reconstructed some snapshots from recorded edits. Solo led at $3 in all four comparisons. A different budget can change the ordering.

On 10 of 30 ProgramBench tasks the gain changed sign across two GPT-5.6 Sol comparisons. Worker reasoning effort also changed on 15 tasks. On harder tasks, prompting one agent to probe the reference recovered much of the gain with GPT-5.6 Sol, with little benefit on the later models. In extended runs, restarting solo sessions from the same code helped early. Of three selected hard cases, the clearest late team advantage at equal cost came on `delta`, chosen in part for its large earlier gain.

https://arxiv.org/html/2611.33893v1 (sections 2–5, tables 3–5, appendices A.2, C and E.1)

**Nanocode, December 4, 2026, preliminary.** The team reports 66.2% with subagents off versus 64.1% stock on 49 common Terminal-Bench CPU tasks with GPT-6.2 Sol at max effort. The reported $1.73 versus $3.18 per pass are figures for the respective runs. The article gives no cost comparison restricted to those 49 tasks. The disabled run had reached 181 of 260 trials.

https://nanocode.xyz/experiments/measuring-the-harness (Subagents and Effort)

We counted 200 passes, 109 failures and one error across 310 distinct task and repeat pairs in the later public Sol run. This is one configuration on 62 tasks. It cannot settle the earlier on/off comparison.

https://github.com/nanocodexyz/nanocode-eval-results/blob/69c8a2938515cecd828bb4acededd970a3b6958d/data/nanoeval/runs/731a3429-nanocode-gpt-6.2-sol/attempts.jsonl

### What activity counts miss

- **Leave time to combine results.** The Nanocodex recursive harness notes report three zero scores when the lead ran out of time, once with 30 of 31 workers finished. The calibration missed its target and recorded changing source revisions for an unchanged binary. This was long-context classification, with no held-out coding result. Budget for the slowest necessary reply and reconciliation.
  https://github.com/gakonst/nanocodex-rlm/blob/36be57b5eeacbb57ef5c8b226043abf50f3df3a9/THREAD_NOTES.md#L336-L444
- **Misleading scale.** Commonware's four nearly simultaneous PRs formed a dependency chain. Sixteen PR descriptions shared one session reference. Neither PR count nor co-author trailers measure parallel agents. See `research/2026-12-14-commonware.md` under “Assistant use, parallel work and organizational practice” and its linked Git evidence.
