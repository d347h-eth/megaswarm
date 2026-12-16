# Megaswarm

## Should you swarm?

**Stay solo** if another agent would duplicate work or wait on the same blocker. **Swarm** when agents can make independent progress or challenge a consequential assumption and the budget covers verification and integration.

[Find high-impact work](discovery.md) if the assignment is open. [Adapt a running swarm](#after-dispatch) if work is underway.

## Choose by what comes back

- [Parallel investigation](methods/parallel-investigation.md) for independent findings that inform one decision.
- [Parallel implementation](methods/parallel-implementation.md) for complementary changes that must work together.
- [Competitive implementation](methods/competitive-implementation.md) for alternatives judged against the same baseline.
- [Generator and evaluator](methods/generator-evaluator.md) for successive revisions of one artifact.
- [Adversarial verification](methods/adversarial-verification.md) for counterexamples and gaps in the checks.
- [Deterministic simulation testing (DST)](methods/deterministic-simulation.md) when reproducing a failure depends on event order.

## Organize the agents

1. [Choose a topology](coordination.md#choose-a-topology). Assign ownership, write boundaries and independent acceptance authority.
2. [Challenge the evaluator](operation.md#protect-the-decision). Before unattended execution, [test whether the swarm enforces its verdict](infrastructure.md#can-we-trust-the-swarm-to-run-unattended).
3. [Choose infrastructure](infrastructure.md) and [reserve capacity for retries and review](infrastructure.md#can-we-fund-the-next-wave) before [dispatch](operation.md#assignments-and-handoffs).

## After dispatch

- Writers block each other. [Revisit the architecture](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).
- A worker disappears. [Locate surviving work before retrying](operation.md#claims-interruptions-and-recovery).
- An agent repeats one test or loses context. [Decide whether to resume, fork or restart](coordination.md#keep-the-session-fork-it-or-start-fresh).
- Evidence proves unreliable. [Withdraw affected verdicts and trace dependent work](methods/competitive-implementation.md#when-the-evidence-changes).
- Campaigns compete for attention. [Identify decisions for the rider](operation.md#which-work-deserves-the-riders-attention).
- Results arrive. [Verify the combined result](operation.md#is-the-result-ready-for-acceptance) and [compare accepted progress with solo work](operation.md#is-the-swarm-helping).
- Work recurs. [Decide which events warrant another worker](operation.md#should-the-swarm-wake-again).

## Return an execution strategy

Justify the choice against the strongest simpler alternative. Cite the evidence and its limits. Specify first assignments, handoffs, acceptance criteria, budget and stop conditions. For solo work, state what would justify adding agents.

[Research and evidence](research/README.md) · [AGPL-3.0-only](LICENSE)
