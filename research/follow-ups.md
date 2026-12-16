# Swarm studies and follow-up checks

The December 15, 2026 review traced gaps in the original research to the decisions they affect. Fifteen studies and checks are complete. [SW-14](#sw-14--a-real-assignment-with-a-solo-comparison) remains deferred. The [DST studies](dst/README.md) have a separate index.

## Measurement and verification

### SW-01 — From measurements to recurring assignments

[Decide whether to dispatch](../operation.md#choose-the-next-assignment-from-measurements) and how many independent assignments a measurement supports. [The evidence](2026-12-15-recurring-assignments.md) includes a directed handoff at Goempo. We found no evidence that Uphill dispatched workers.

### SW-02 — Independent evaluation before the first worker starts

[Decide which results can advance automatically](../operation.md#protect-the-decision) and what a retry proves. [The evidence](2026-12-15-independent-evaluation.md) traces Tempo's verifier and Nanoeval's reported retry comparison. The missing-input case is a source-based prediction. No upstream task ran here.

https://github.com/tempoxyz/tempo-evals

https://github.com/nanocodexyz/nanoeval

### SW-03 — Proofs and compiler-enforced guarantees

[Decide when a proof can settle acceptance](../methods/adversarial-verification.md#when-can-a-proof-settle-acceptance) and which assignments still need executable checks. [The evidence](2026-12-15-proof-obligations.md) traces an independently supplied statement and a compiler change that leaves TempoLang's saved translation results stale. We checked source and hashes without running upstream code.

https://github.com/gakonst/swarms-proofs/blob/acb6f80bcceb692f36173655918ecddb0cfa8f01/README.md

### SW-04 — Reducing evidence before it reaches the lead

See [Assignments and handoffs](../operation.md#assignments-and-handoffs) for when one script suffices, how to trace a summary back to each attempt and when to stop waiting. [The evidence](2026-12-15-evidence-reduction.md) distinguishes Nanocode's output limits from omissions in a worker report. The displayed log example exceeds its reported size and the recursive calibration missed its target. We inspected source and checked synthetic examples without running upstream code.

https://nanocode.xyz/experiments/code-mode-is-necessary

## Swarm operations

### SW-05 — Launching and recovering distributed work

[Claims, interruptions and recovery](../operation.md#claims-interruptions-and-recovery) covers when to monitor, resume or repeat a job. [The evidence](2026-12-15-distributed-execution.md) compares Goempo's reported recovery with Nanocode's separate launch and task claims. The simulator example assumes a supplied task list. We inspected source without running upstream code or verifying Tempo's private workflow.

### SW-06 — Authority across workers, judges and publishers

[Where should delegation stop?](../coordination.md#where-should-delegation-stop) covers who directs the judge and what authorizes publication. [The evidence](2026-12-15-delegated-authority.md) traces a Nanocode helper's result and a Centaur workflow that can publish an agent's text. We inspected pinned source and test fixtures without running upstream code or verifying deployed permissions.

### SW-07 — What later agents should inherit

[Decide what to pass on](../coordination.md#what-should-the-next-round-inherit) when a rule changes or an approach fails. [The evidence](2026-12-15-inherited-knowledge.md) traces a correction into Nanoevolve's prompt builder and a rejected idea into a later Goempo trial. We found no delivered campaign prompt or measured advantage over independent starts.

### SW-08 — Integrating concurrent changes without losing evidence

[When the base moves](../methods/parallel-implementation.md#when-the-base-moves) keeps findings where their assumptions hold, checks the entire batch and pauses affected writers during repeated conflicts. [The evidence](2026-12-15-concurrent-integration.md) traces TempoLang's repair and a possible gap in Nanocode's check selection. The Nanocode and Bun incident histories come from earlier comparisons. Cursor's results cannot isolate one change.

### SW-09 — Human supervision and intervention

[When to interrupt the rider](../operation.md#when-should-the-lead-interrupt-the-rider) covers who needs a correction and how to verify it. [The source walkthrough](2026-12-15-supervision.md) shows how Nanocode can acknowledge a correction at finish and Centaur can deliver it to a later turn. The essay gives no measured savings in supervision time.

https://www.paradigm.xyz/writing/swarms

### SW-10 — Choosing models and testing changes to the swarm

[Decide whether to keep a change](../operation.md#should-we-keep-a-change-to-the-swarm) for the role and workload tested. [The evidence](2026-12-15-model-evaluation.md) traces a lead overriding the worker default and a harness assignment that can change on session reuse. We checked published comparisons and source without running upstream code or verifying provider records.

### SW-11 — Enforcing shared rules across independent writers

[Decide which rules to give writers](../methods/parallel-implementation.md#which-rules-belong-in-every-assignment) and when a repair needs the rule owner's approval. [The evidence](2026-12-15-shared-rules.md) traces Goempo's import check, Nanocode's counted exceptions and Commonware's maintainer decision. We predicted the import rejection from source. We found no record of that rejection or who could grant an exception.

## Product judgment and abandoned swarms

### SW-12 — Product decisions under weak automated checks

[Would another critic help?](../methods/generator-evaluator.md#would-another-critic-help) covers when to return a decision to the owner and what to check next. [Three firsthand reports](2026-12-15-product-judgment.md) trace a human override of two reviewers, changes to agent assignments after late product objections and a combined design approved for release. None measures user preference or compares equivalent solo work.

### SW-13 — When teams abandoned a swarm

Before [shrinking a swarm](../operation.md#spending-rises-while-accepted-progress-stalls), check whether the smaller team still catches the failure that justified the split. [Three team reports](2026-12-15-abandoned-swarms.md) cover Sonar replacing a two-agent repair workflow, HoneyBook reducing parallel review and Gitar retiring agents for comment filtering. The effect of agent count alone remains unresolved.

## Follow-up checks

### SW-15 — Independent editorial review

A fresh reader used the guides at `418d0fe` to staff a hypothetical assignment and adapt to a revised requirement. The follow-up clarified [staffing with limited review capacity](../README.md#should-you-swarm), [when dependent writers can resume](../methods/parallel-implementation.md#when-the-base-moves) and [how to reserve a single final check](../operation.md#protect-the-decision). The handoff guidance now links to [decomposition](../coordination.md#decompose-the-assignment).

### SW-16 — Further adversarial retrieval and selection checks

The [replay pilot](README.md#execution-client-replay-pilot-on-december-15-2026) found the same repair split with and without Megaswarm. In the [optimization pilot](README.md#optimization-pilot-on-december-15-2026), only the guided readers obtained timing records. The [recovery alarm pilot](README.md#recovery-alarm-pilot-on-december-15-2026) scored questions first, then gave each pair identical evidence. All four chose the right owner. The three pilots show no consistent decision advantage.

## Deferred comparison

### SW-14 — A real assignment with a solo comparison

The [selection pilots](#sw-16--further-adversarial-retrieval-and-selection-checks) measured recommendations. A comparison on a real assignment would need separate authorization, [a capable solo baseline](../operation.md#is-the-swarm-helping) and independent acceptance. Compare accepted results, regressions, elapsed time, total spend and human intervention. Separate the effect of coordination from the effect of additional compute.
