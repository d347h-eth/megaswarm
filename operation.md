# Operating a swarm

Use `coordination.md` to split the assignment, choose a topology and decide what each agent sees. Use this guide to supervise the resulting work. The operating recommendations are our synthesis.

## Assignments and handoffs

Give each worker one decision it can advance, the evidence to return and a stopping condition. On return, ask for the tested revision, artifact or witness, failed attempts, deviations, uncertainty and the next blocked decision. Keep large logs available by reference. Before dispatching a follow-up, check what the other results have already resolved or invalidated.

Goempo's progress notes record sending a fee discrepancy at block 3,663 to agent 5. After a correction the next reported mismatch concerned token creation at 3,858. The new measurement identified a concrete next task. See `research/2026-12-14-repository-evidence.md` under “Goempo turned a disagreement into a handoff”.

https://github.com/gakonst/goempo/commit/2529d0d126e0bc8520348ab32aaa0ccb3bf38db0

## Choose the next assignment from measurements

1. **Resolve blockers first.** Compare the report with the raw observation. Nanocode's memory adapter can misread a passing simulator result as a failure. Send that disagreement to the measurement owner. Send a reproducible failure of a required case to the component owner.
2. **Choose one experiment.** When required cases pass, use repeated target misses or regressions to find work. Uphill ranks potential category points. One entry can group several cases. Have the lead pick a case that limits the whole operation, name the suspected cause and budget, and record who takes it.
3. **Set the acceptance rule before dispatch.** Require complete results and enforce each mandatory check and resource limit. For an optimization, also require an agreed end-to-end gain beyond noise. TempoLang kept pipelining off by default after a faster block builder lost throughput under load.
4. **Measure again on the accepted revision.** Once a target holds, retire the assignment and keep the regression check. Drop stale proposals when the bottleneck moves. After a rejection, keep the incumbent and record what new evidence could justify another attempt.

See `research/2026-12-15-recurring-assignments.md` for Goempo's reported handoff, a worked Uphill ranking and the Nanocode adapter check.

## Adapt a running swarm

Use the last round's evidence to decide which assignments to pause, which can continue and what would justify restarting. The responses below are adaptations of the cited cases.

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

Identify which workers supplied distinct evidence that changed a decision. Drop redundant roles first. For example, retain parallel probes with one writer if only discovery helped, or use one final critique if repeated rounds added little. Compare the smaller arrangement with solo work under the same constraint before expanding again. See “What supports this division?” in `methods/parallel-investigation.md` and “What teams tried” in `methods/generator-evaluator.md`.

## Claims, interruptions and recovery

**Ask the replacement to locate the original run before launching another.** Goempo reports that a server restart dropped agents while background replays continued. A second writer could put the same checkpoint at risk.

1. **Prepare for takeover.** Make tasks claimable once their dependencies pass. Budget model turns, build cores and measurement time separately. Record the claim, revision, inputs and target outside the session. Include the host, job ID, who can stop it and where each attempt saves logs, checkpoints and results.
2. **Confirm ownership before shared writes.** Nanocode's hosted dispatcher can launch a child before securing the task. Check the task's current claim ID. Expiry permits takeover. Until a new claim replaces it, the old ID can still pass the board's holder check. After takeover it fails.
3. **Check execution at the host.** Monitor a surviving job or retrieve its result. Even after cancellation, confirm the old writer stopped and validate its checkpoint before resuming. If a write's outcome remains unknown after a disconnect, report it and pause dependent work. A restored session alone cannot resolve it.
4. **Repeat only when safe.** A second copy of a slow, isolated check may save time at extra cost. Bound retries, keep attempts separate and resolve conflicting verdicts before acceptance. Nanocode's distributed simulator runner can stop collecting after one result per task, even with another reply pending.

**Separate completion from acceptance.** Nanocode's `nc-board run` defaults to marking exit zero as done if it still holds the claim. Its agent example releases unresolved tasks. Goempo's replay can exit zero after an early stop. Check the achieved height against the target and inspect mismatches. A completed investigation can reject its candidate. Before accepting a patch, confirm the current claim, identify the tested revision and check the patch against the current base.

See `research/2026-12-15-distributed-execution.md` for Nanocode's cancellation controls, the limits of automatic takeover and Goempo's checkpoint rollback. For Nanocode's reverted stale overwrite and the uncertainty about its author, see `research/2026-12-14-git-history.md` §3.

## Protect the decision

**Before dispatch, test the judge.** For automated selection, have an independent verifier freeze the cases, expected effects and thresholds. Run a known solution and a plausible shortcut through the same submission and reporting path. Require the solution to pass and the shortcut to fail for the predicted reason. Then withhold a required input or verdict. If the comparison still declares a winner, assign the verifier to repair it before funding a search.

Tempo's batch task illustrates why. A successful transaction can request payment to the right address yet deliver it elsewhere. The verifier checks both the request and the receipt for each recipient. If the recipient setting disappears, both checks can run over an empty list. Compare the cases actually checked with the frozen list. See `research/2026-12-15-independent-evaluation.md` for the test fixture, scoring and limits.

**Keep control through scoring.** Check that neither the writer nor its code can alter the cases, reference, scoring rules or collected evidence. Match each planned attempt to its revision, raw observations and verdict. Distinguish wrong results from timeouts and missing evidence. Count every attempt and its cost. Use selective retries for diagnosis. To replace a score, repeat the full set on one build. If the evaluator changes, suspend selection, review the change separately and repeat the controls before comparing afresh.

Nanocode's agent instructions require counting failed attempts and separate review of scoring changes. Check compliance in the actual run. TempoLang fixed a runner that silently lost expected results. These precedents matter when the same swarm can propose both code and a more permissive definition of success.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L41-L49

https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117

## Is the swarm helping?

**Compare against a capable single agent.** Give fresh sessions comparable tasks, the same evidence, tools, evaluator and acceptance authority. Try the strongest cheap intervention, such as asking one agent to probe the reference first. Compare at a fixed total spend and, separately, at a fixed deadline. Charge planning, workers, failed attempts, waiting, confirmation and integration to the swarm. Record actual models and harness revisions. Keep incomplete attempts visible and compare the same assigned cases.

Count distinct accepted outcomes, missed obligations and later reversals. Report time to a defensible result, total spend and reviewer minutes alongside them. If nothing qualified, report the spend and zero wins. Distinguish a faster submission from a faster accepted result. Expand only if another independent contribution can be judged and the gain matters under the binding constraint.

### What the cost comparisons measure

**Repository construction.** The entrypoint's ranges come from four comparisons of solo agents with teams using the same model. The authors tested GPT-5.6 Sol on 30 random NL2Repo tasks and three Sol generations on 30 random ProgramBench tasks. They compared mean test scores when agents stopped and scored saved snapshots at common spending levels, pricing all generations at GPT-5.6 Sol rates. Solo led at $3 in all four comparisons. A different budget can change the ordering.

On 10 of 30 ProgramBench tasks the gain changed sign across two GPT-5.6 Sol comparisons. Worker reasoning effort also changed on 15 tasks. On harder tasks, prompting one agent to probe the reference recovered much of the gain with GPT-5.6 Sol, with little benefit on the later models. In extended runs, restarting solo sessions from the same code helped early. Of three selected hard cases, the clearest late team advantage at equal cost came on `delta`, chosen in part for its large earlier gain.

https://arxiv.org/html/2611.33893v1 (sections 2–5, tables 3–5, appendices C and E.1)

**Nanocode, December 4, 2026, preliminary.** The team reports 66.2% with subagents off versus 64.1% stock on 49 common Terminal-Bench CPU tasks with GPT-6.2 Sol at max effort. The reported $1.73 versus $3.18 per pass are figures for the respective runs. The article gives no cost comparison restricted to those 49 tasks. The disabled run had reached 181 of 260 trials.

https://nanocode.xyz/experiments/measuring-the-harness (Subagents and Effort)

We counted 200 passes, 109 failures and one error across 310 distinct task and repeat pairs in the later public Sol run. This is one configuration on 62 tasks. It cannot settle the earlier on/off comparison.

https://github.com/nanocodexyz/nanocode-eval-results/blob/69c8a2938515cecd828bb4acededd970a3b6958d/data/nanoeval/runs/731a3429-nanocode-gpt-6.2-sol/attempts.jsonl

### What activity counts miss

- **Leave time to combine results.** The Nanocodex recursive harness notes report three zero scores when the lead ran out of time, once with 30 of 31 workers finished. The calibration missed its target and recorded changing source revisions for an unchanged binary. This was long-context classification, with no held-out coding result. Budget for the slowest necessary reply and reconciliation.
  https://github.com/gakonst/nanocodex-rlm/blob/36be57b5eeacbb57ef5c8b226043abf50f3df3a9/THREAD_NOTES.md#L336-L444
- **Misleading scale.** Commonware's four nearly simultaneous PRs formed a dependency chain. Sixteen PR descriptions shared one session reference. Neither PR count nor co-author trailers measure parallel agents. See `research/2026-12-14-commonware.md` under “Assistant use, parallel work and organizational practice” and its linked Git evidence.
