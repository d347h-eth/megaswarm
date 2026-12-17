# Megaswarm

## Should you swarm?

**Swarm** when agents can test competing hypotheses, deliver independently verifiable changes or [challenge a consequential assumption](methods/parallel-investigation.md#what-could-make-every-reader-wrong).

**Stay solo** while every path depends on the same missing observation or decision. If you can verify only one alternative, [use one writer](coordination.md#when-the-evaluator-determines-the-split).

[Find bottlenecks and verification gaps worth targeting](discovery.md) · [Resolve blockers and decide when to stop](#after-dispatch)

## Choose by what comes back

- [Parallel investigation](methods/parallel-investigation.md) for independent findings that inform one decision.
- [Parallel implementation](methods/parallel-implementation.md) for complementary changes that must work together.
- [Competitive implementation](methods/competitive-implementation.md) for alternatives judged against the same baseline. [Decide when to stop searching](methods/competitive-implementation.md#is-another-wave-justified).
- [Generator and evaluator](methods/generator-evaluator.md) for successive revisions of one artifact.
- [Adversarial verification](methods/adversarial-verification.md) for counterexamples and gaps revealed by corpus replay, fuzzing or invariant checks.
- [Deterministic simulation testing (DST)](methods/deterministic-simulation.md) when reproducing a failure depends on event order.

## Organize the agents

1. [Choose a topology](coordination.md#choose-a-topology) and [challenge the split](coordination.md#who-checks-the-plan) where one mistake could spread. Set ownership, write boundaries, [shared implementation rules](methods/parallel-implementation.md#which-rules-belong-in-every-assignment) and independent acceptance authority.
2. [Challenge the evaluator](operation.md#protect-the-decision). Before unattended execution, [test whether the swarm enforces its verdict](infrastructure.md#can-we-trust-the-swarm-to-run-unattended).
3. [Choose infrastructure](infrastructure.md) and [reserve capacity for retries and review](infrastructure.md#can-we-fund-the-next-wave) before [dispatch](operation.md#assignments-and-handoffs).

## After dispatch

- Workers are blocked. [Check what can run now](coordination.md#which-work-is-ready-now) or [resolve the shared dependency](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).
- A worker disappears. [Locate surviving work before retrying](operation.md#claims-interruptions-and-recovery).
- A worker stalls. [Check which model ran](coordination.md#did-the-requested-model-actually-run) and decide whether to [resume, fork or restart](coordination.md#keep-the-session-fork-it-or-start-fresh).
- Evidence proves unreliable. [Withdraw affected verdicts and trace dependent work](methods/competitive-implementation.md#when-the-evidence-changes).
- A ruling changes. [Notify affected workers and retire stale instructions](coordination.md#which-messages-cannot-wait).
- Campaigns compete for attention. [Identify decisions for the rider](operation.md#which-work-deserves-the-riders-attention).
- Agents are busy but little work is accepted. [Trace where progress stopped](operation.md#where-did-progress-stop).
- A finding changes the plan. [Reassign work](coordination.md#when-should-the-lead-reorganize-the-swarm) or [challenge the shared design](coordination.md#change-ownership-or-challenge-the-architecture).
- Results arrive. [Verify the combined result](operation.md#is-the-result-ready-for-acceptance) and [compare accepted progress with solo work](operation.md#is-the-swarm-helping).
- A wave ends. [Choose the next step or stop](operation.md#choose-the-next-assignment-from-measurements). Decide [what the next workers should inherit](coordination.md#what-should-the-next-round-inherit) and [when to restart recurring work](operation.md#should-the-swarm-wake-again).

## Return an execution strategy

Justify the choice against the strongest simpler alternative. Cite the evidence and its limits. Specify first assignments, handoffs, acceptance criteria, budget and stop conditions. For solo work, state what would justify adding agents.

[Research, evidence and credits](research/README.md) · [AGPL-3.0-only](LICENSE)
