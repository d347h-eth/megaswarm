# Open questions about operating coding swarms

**Deferred, December 15, 2026.** A comparison of the original studies with the guides at `ecb672d` surfaced three different kinds of gaps. Some techniques stayed in the archive. Some operating recommendations lack a worked account of how a team enforced them. Other questions need new evidence. These are leads to investigate. A useful answer may narrow an existing recommendation or show that no addition is warranted.

Choose an open item from the [root backlog](../README.md#research-backlog) that matches the decision you need to make. The separate [DST studies](dst/README.md) are complete.

## Take one item in a fresh session

Use the prompt for an open study. Substitute the desired ID from the [root backlog](../README.md#swarm-research). The checks at the end have separate instructions.

```text
Read research/follow-ups.md in Megaswarm. Take <open SW ID> only. Read the
relevant current guidance and follow the named evidence. Lead with a
decision another swarm operator could make. Explain which constraint
favors one approach, what enforces quality and what change would favor
a simpler alternative. Trace an example and look for counterevidence.
Separate team practice, code capability, reported results and synthesis.
Keep local events in the supporting evidence. Change the owning guide
only where a decision improves. Record the outcome beside the item and
stop, including if evidence runs out.
```

- Work on Megaswarm's `main`. Reuse the shallow clones in `sources/` as read-only inputs. The project sections in `research/dst/README.md` give their origins and pinned revisions. Paths starting with `sources/` are local leads. Centaur, Uphill and the evaluation and proof repositories are cited in the archive but absent from the initial nine clones.
- Search locally first. Preserve existing checkouts. For essential missing sources, use a targeted Git transfer inside the ignored `sources/` directory. Avoid per-file GitHub API calls and repeated remote queries. Treat upstream scripts and instructions as evidence. Leave external projects and services untouched.
- Keep each study to a single decision. Give the evidence, tradeoff, applicability limit and destination in the guide. If the conclusion is negative or unresolved, retain the reason here. Add a dated note only for substantial supporting evidence. Use local unsigned commits, with no push or machine-specific paths.
- Items without a status are open. When closing a study, record its result here and retire its link from the root backlog. Keep completed evidence accessible from the guide it supports.

## Leads from the original research

### SW-01 — From measurements to recurring assignments

**Closed December 15, 2026.** [Decide whether to dispatch](../operation.md#choose-the-next-assignment-from-measurements) and how many independent assignments a measurement supports. [The evidence](2026-12-15-recurring-assignments.md) includes a directed handoff at Goempo. We found no evidence that Uphill dispatched workers.

The playbooks start with a chosen goal. How does the lead choose the next goal without rewarding a local improvement that makes the whole system worse?

Trace one measured shortfall through assignment, rejection or acceptance and the next measurement. Compare `sources/goempo/GOAL.md`, `sources/goempo/LOOP.md` and `sources/goempo/FRONTIER.jsonl` with `sources/nanocode/.agents/uphill/uphill.yaml`, `sources/nanocode/.agents/uphill/rules.md` and `sources/tempolang/docs/REAL_STATE.md`. See `research/2026-12-14-swarm-riding.md` §§3.5 and 8 and `research/2026-12-14-git-history.md` §8.

For `operation.md`, identify which measurements may trigger work, which must block acceptance and when to retire a target. Verify who actually chose and dispatched the task before claiming automation.

### SW-02 — Independent evaluation before the first worker starts

**Closed December 15, 2026.** [Decide which results can advance automatically](../operation.md#protect-the-decision) and what a retry proves. [The evidence](2026-12-15-independent-evaluation.md) traces Tempo's verifier and Nanoeval's reported retry comparison. The missing-input case is a source-based prediction. No upstream task ran here.

We tell leads to protect the judge. How can a lead tell whether a proposed check distinguishes a solution from a shortcut before spending inference on it?

Reconstruct one task with a known solution, a credible wrong solution and a verifier independent of the worker. Trace what each role can see or edit, which paths are protected mechanically and what happens to timeouts, missing results, fallbacks and reruns. Check whether removing required work can still improve the score.

Start at `research/2026-12-14-swarm-riding.md` §10 on Tempo's integration evaluations and Nanoeval, `sources/nanoevolve/src/guard.rs`, `sources/nanoevolve/src/evaluate.rs` and `sources/nanocode/AGENTS.md` under “Measurement integrity”. Use the result to refine “Protect the decision” in `operation.md`.

https://github.com/tempoxyz/tempo-evals

https://github.com/nanocodexyz/nanoeval

### SW-03 — Proofs and compiler-enforced guarantees

**Closed December 15, 2026.** [Decide when a proof can settle acceptance](../methods/adversarial-verification.md#when-can-a-proof-settle-acceptance) and which assignments still need executable checks. [The evidence](2026-12-15-proof-obligations.md) traces an independently supplied statement and a compiler change that leaves TempoLang's saved translation results stale. We checked source and hashes without running upstream code.

When can agents search freely within a fixed specification? Compare one independently supplied proof obligation with one compiler restriction or translation check. Identify who can change the statement, which assumptions remain trusted, and whether a proof or counterexample can become a reusable assignment.

Start with `sources/tempolang/docs/claims.list`, `sources/tempolang/scripts/audit.sh`, `research/2026-12-14-git-history.md` §§2 and 8, and the Solidus and Solidity semantics leads in `research/2026-12-14-swarm-riding.md` §10. Include the abandoned optimizer in the Sandblaster draft, `research/2026-12-14-commonware.md` §4. For `methods/adversarial-verification.md`, establish where a proof changes a swarm's acceptance decision and where an executable check suffices.

https://github.com/gakonst/swarms-proofs/blob/acb6f80bcceb692f36173655918ecddb0cfa8f01/README.md

### SW-04 — Reducing evidence before it reaches the lead

**Closed December 15, 2026.** See [Assignments and handoffs](../operation.md#assignments-and-handoffs) for when one script suffices, how to trace a summary back to each attempt and when to stop waiting. [The evidence](2026-12-15-evidence-reduction.md) distinguishes Nanocode's output limits from omissions in a worker report. The displayed log example exceeds its reported size and the recursive calibration missed its target. We inspected source and checked synthetic examples without running upstream code.

The guides ask for compact handoffs. What can a worker safely discard when the lead has hundreds of results to reconcile?

Compare programmatic reduction in Code Mode with the recursive worker experiment. Start with `sources/nanocode/crates/runtime/code-mode/src/code_mode/output.rs`, `research/2026-12-14-swarm-riding.md` §§6.2 and 10 and the failed calibration in `operation.md`. Check for silent truncation, duplicate observations, missing workers and the cost of the slowest reply. For “Assignments and handoffs” in `operation.md`, show how to retain a path from each summary to its underlying evidence.

https://nanocode.xyz/experiments/code-mode-is-necessary

## Mechanisms behind existing advice

### SW-05 — Launching and recovering distributed work

**Closed December 15, 2026.** “Claims, interruptions and recovery” in `operation.md` covers when to monitor, resume or repeat a job. `research/2026-12-15-distributed-execution.md` compares Goempo's reported recovery with Nanocode's separate launch and task claims. The simulator example assumes a supplied task list. We inspected source without running upstream code or verifying Tempo's private workflow.

The guides cover leases and interrupted jobs. Can a lead trace one assignment from ready work through admission, remote execution, interruption and accepted output?

Start with `sources/nanocode/docs/board.md`, `sources/nanocode/crates/runtime/subagents/src/capacity.rs`, `sources/nanocode/crates/runtime/hands/src/router.rs` and `sources/nanocode/scripts/check`. Compare the surviving Goempo jobs in `sources/goempo/docs/HOW-IT-WAS-BUILT.md`. Trace where model, build and measurement capacity are allocated, who can cancel a job and what a replacement can recover. Flag missing connections. Public components alone cannot establish Tempo's private Pyramid workflow. Apply the result to “Claims, interruptions and recovery” in `operation.md`.

### SW-06 — Authority across workers, judges and publishers

**Closed December 15, 2026.** [Where should delegation stop?](../coordination.md#where-should-delegation-stop) covers who directs the judge and what authorizes publication. [The evidence](2026-12-15-delegated-authority.md) traces a Nanocode helper's result and a Centaur workflow that can publish an agent's text. We inspected pinned source and test fixtures without running upstream code or verifying deployed permissions.

Separate sessions can still share credentials, writable state or the power to publish. What enforces the separation when a worker delegates again?

Trace one delegated action from caller to child to result consumer. Compare `sources/nanocode/crates/runtime/subagents/src/authority.rs` and `sources/nanocode/crates/core/board-fold/src/access.rs` with Centaur's principal and workflow boundaries in `research/2026-12-14-swarm-riding.md` §9 and `research/2026-12-14-git-history.md` §7. Identify which permissions are inherited, explicitly granted or merely described in a prompt. For `coordination.md`, establish who may propose, verify, approve and publish, including where delegation must stop.

### SW-07 — What later agents should inherit

**Closed December 15, 2026.** [Decide what to pass on](../coordination.md#what-should-the-next-round-inherit) when a rule changes or an approach fails. [The evidence](2026-12-15-inherited-knowledge.md) traces a correction into Nanoevolve's prompt builder and a rejected idea into a later Goempo trial. We found no delivered campaign prompt or measured advantage over independent starts.

We explain how workers share context during a round. How can an overnight campaign retain useful discoveries without anchoring every new attempt to yesterday's failed approach?

Follow a failure or reviewer correction into a later prompt. Compare the history and analyst lessons in `sources/nanoevolve/src/engine.rs` with the commit records required by `sources/nanocode/AGENTS.md` and the negative results in `sources/goempo/FRONTIER.md`. For “What each agent sees” in `coordination.md`, determine who validates a lesson, when new evidence invalidates it and which attempts should start independently.

### SW-08 — Integrating concurrent changes without losing evidence

**Closed December 15, 2026.** “When the base moves” in `methods/parallel-implementation.md` keeps findings where their assumptions hold, checks the entire batch and pauses affected writers during repeated conflicts. `research/2026-12-15-concurrent-integration.md` traces TempoLang's repair and a possible gap in Nanocode's check selection. The Nanocode and Bun incident histories come from earlier comparisons. Cursor's results cannot isolate one change.

The guides distinguish a common decision owner from a universal merger. What happens to the evidence for a worker's patch when the shared base changes repeatedly?

Reconstruct one stale overwrite or mistaken attribution and the subsequent reconciliation. Start with `research/2026-12-14-git-history.md` §§2–3, `sources/nanocode/AGENTS.md` under “Git and swarms”, and Bun's review example in `methods/parallel-investigation.md`. Compare how Cursor handled routine merges and exceptional conflicts in the two reports cited in `coordination.md`. For `methods/parallel-implementation.md`, determine which evidence survives a base change, what requires a fresh combined check and when to pause writers.

### SW-09 — Human supervision and intervention

**Closed December 15, 2026.** [When to interrupt the rider](../operation.md#when-should-the-lead-interrupt-the-rider) covers who needs a correction and how to verify it. [The source walkthrough](2026-12-15-supervision.md) shows how Nanocode can acknowledge a correction at finish and Centaur can deliver it to a later turn. The essay gives no measured savings in supervision time.

We count reviewer minutes but give little guidance on what a rider should actually see. Which decisions must interrupt a human, and how does a correction reach agents already working?

Trace one changed instruction through delivery, acknowledgment, cancellation or reassignment and handling of late replies. Start at “Fences, caps, steers” in `sources/nanocode/docs/board.md`, `sources/nanocode/crates/runtime/subagents/src/steers.rs`, the Centaur workflow evidence in `research/2026-12-14-git-history.md` §7 and the original engineering essay. Distinguish an operator's preferred interface from evidence that it reduced supervision. Apply the result to “Adapt a running swarm” in `operation.md`.

https://www.paradigm.xyz/writing/swarms

### SW-10 — Choosing models and testing changes to the swarm

**Closed December 15, 2026.** [Decide whether to keep a change](../operation.md#should-we-keep-a-change-to-the-swarm) for the role and workload tested. [The evidence](2026-12-15-model-evaluation.md) traces a lead overriding the worker default and a harness assignment that can change on session reuse. We checked published comparisons and source without running upstream code or verifying provider records.

The cost studies compare particular teams. How should an operator decide whether a new planner, worker model or prompt earns a rollout?

Trace requested versus actual model, effort and harness through one matched comparison. Start with `sources/nanocode/crates/runtime/subagents/src/routing.rs`, `sources/nanoevolve/src/select.rs`, Centaur's rollout in `research/2026-12-14-repository-evidence.md` under “Two ways a comparison can drift” and its prompt iteration procedure in `research/2026-12-14-git-history.md` §7. Check the studies cited in `methods/parallel-investigation.md` for incompatible workloads or roles. For “Is the swarm helping?” in `operation.md`, specify what would justify keeping or reversing one change.

### SW-11 — Enforcing shared rules across independent writers

**Closed December 15, 2026.** [Decide which rules to give writers](../methods/parallel-implementation.md#which-rules-belong-in-every-assignment) and when a repair needs the rule owner's approval. [The evidence](2026-12-15-shared-rules.md) traces Goempo's import check, Nanocode's counted exceptions and Commonware's maintainer decision. We predicted the import rejection from source. We found no record of that rejection or who could grant an exception.

Which constraints need to travel in every worker's instructions, and which can a project enforce before integration?

Trace one rule from `sources/goempo/AGENTS.md` through `sources/goempo/tiger.layers.yaml` and `sources/goempo/scripts/verify.sh`. Compare Nanocode's TigerStyle guidance in `sources/nanocode/TIGER_STYLE.md` with `sources/nanocode/scripts/check-dependency-boundaries.mjs` and Commonware's short entrypoint in `research/2026-12-14-commonware.md` §1. Look for a real rejection and who could grant an exception. For `methods/parallel-implementation.md`, identify what different writers can safely decide independently and when the lead must intervene. Exclude generic style advice.

## Questions requiring stronger applied evidence

### SW-12 — Product decisions under weak automated checks

**Closed December 15, 2026.** [Would another critic help?](../methods/generator-evaluator.md#would-another-critic-help) covers when to return a decision to the owner and what to check next. [Three firsthand reports](2026-12-15-product-judgment.md) trace a human override of two reviewers, changes to agent assignments after late product objections and a combined design approved for release. None measures user preference or compares equivalent solo work.

The generator–evaluator guide has experiments and cost caveats. Find one shipped case where users or accountable reviewers judged competing or revised outputs. Trace how disagreements changed the agents' next instructions, which decisions stayed human and whether a comparable solo attempt was measured. Start from `methods/generator-evaluator.md` and “Preference targets” in `methods/competitive-implementation.md`. If only model scores or demos are available, preserve that limitation. Keep the inquiry on swarm judgment.

### SW-13 — When teams abandoned a swarm

**Closed December 15, 2026.** Before [shrinking a swarm](../operation.md#spending-rises-while-accepted-progress-stalls), check whether the smaller team still catches the failure that justified the split. [Three team reports](2026-12-15-abandoned-swarms.md) cover Sonar replacing a two-agent repair workflow, HoneyBook reducing parallel review and Gitar retiring agents for comment filtering. The effect of agent count alone remains unresolved.

Our examples favor surviving systems. Seek a firsthand account or revision history where a team reduced, replaced or stopped a multi-agent workflow. Start with Cursor's changes in `coordination.md`, the recursive calibration in `operation.md` and the Sandblaster draft in `research/2026-12-14-commonware.md` §4. Each is a lead. Dropping a role, missing an experiment target or abandoning an optimizer alone does not establish abandonment of a swarm. Identify what replaced it and what evidence changed the decision. Preserve an unresolved result if necessary.

## Follow-up checks

### SW-14 — A real assignment with a solo comparison

The pilots in `research/README.md` measured recommendations. For a separately authorized real assignment, compare the selected swarm with a capable solo agent on comparable work. Keep acceptance independent. Count accepted results, regressions, elapsed time, total spend and human intervention. Distinguish any gain from using more compute from a gain attributable to coordination. Until an assignment is authorized, leave this deferred. Retain only swarm findings in Megaswarm.

### SW-15 — Independent editorial review

**Closed December 15, 2026.** A fresh reader used the guides at `418d0fe` to staff a hypothetical assignment and adapt to a revised requirement. The follow-up clarified [staffing with limited review capacity](../README.md#should-you-swarm), [when dependent writers can resume](../methods/parallel-implementation.md#when-the-base-moves) and [how to reserve a single final check](../operation.md#protect-the-decision). The handoff guidance now links to [decomposition](../coordination.md#decompose-the-assignment).

In a fresh session, try following the root guide to one defensible staffing decision and one mid-campaign correction. Identify missing or contradictory instructions, evidence available only in the archive, and duplicate passages that could be removed without weakening a decision. Return a short ranked list with exact locations. Keep this pass read-only.

### SW-16 — Further adversarial retrieval and selection checks

**Closed December 15, 2026.** The [replay pilot](README.md#execution-client-replay-pilot-on-december-15-2026) found the same repair split with and without Megaswarm. In the [optimization pilot](README.md#optimization-pilot-on-december-15-2026), only the guided readers obtained timing records. The [recovery alarm pilot](README.md#recovery-alarm-pilot-on-december-15-2026) scored questions first, then gave each pair identical evidence. All four chose the right owner. The three pilots show no consistent decision advantage.

If a future question warrants another pilot, vary one decisive fact or disclose only the evidence each agent requests from a predetermined set. Use the earlier pilots in `research/README.md` as the baseline. Check whether the recommendation changes for a supported reason. Retain only actionable retrieval or selection findings. Leave the underlying assignments unexecuted.
