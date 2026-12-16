# Megaswarm

Would several coding agents outperform one on **this assignment**? Get domain rules, permissions and acceptance authority from the target project.

- **No assignment yet?** [Find work worth funding](discovery.md).
- **Already running?** [Go to the current result or blocker](#after-dispatch).
- **Extending Megaswarm?** [Research backlog](#research-backlog).

## Should you swarm?

What could another agent discover, implement or challenge independently? Who can reconcile the results in time?

- **Small change, one shared failure or one dependent chain.** Start solo. Probe a reference or restart with a concise handoff. Reconsider if independent failures emerge.
- **Unclear intent.** Ask the owner. Investigate only what evidence can settle.
- **Limited compute or review.** If you can judge only one alternative, use one writer. Complementary changes can [share a final review](coordination.md#when-the-evaluator-determines-the-split).

In [one repository-building study](operation.md#what-the-cost-comparisons-measure), teams using one model throughout gained 1.2–4.7 percentage points on hidden tests at 2.6–3.8× the estimated inference cost when allowed to finish. Solo agents led at $3.

## Choose by what comes back

Start with one playbook. Each distinguishes our synthesis from team reports and implementations.

- **Findings or plans.** [Investigate in parallel](methods/parallel-investigation.md#dispatch-one-pass) even when edits would collide. Give one writer the findings if repairs are coupled.
- **Complementary changes.** [Divide ownership and integrate a wave](methods/parallel-implementation.md#run-a-wave). If writers keep blocking each other, [check the architecture](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).
  - [Use differential execution](methods/parallel-implementation.md#differential-execution) to expose separate repairs against a reference (Goempo, Anthropic).
  - [Repeat a transformation across targets](methods/parallel-implementation.md#repeating-a-change-at-scale) (Bun, Anthropic, Microsoft).
- **Competing alternatives.** [Run a bounded comparison](methods/competitive-implementation.md#run-a-bounded-comparison) or [select parents for evolutionary search](methods/competitive-implementation.md#when-agents-should-build-on-each-other) (Nanoevolve). For pairwise judgments see [preference targets](methods/competitive-implementation.md#preference-targets).
- **One artifact to revise.** [Pair a generator with an independent critic](methods/generator-evaluator.md) if the owner can calibrate judgment (Anthropic).
- **Counterexamples or stronger verification.** [Choose what to challenge](methods/adversarial-verification.md#turn-evidence-into-assignments).
  - [Explore event order with deterministic simulation testing (DST)](methods/deterministic-simulation.md) or [verify agent-generated scenarios](methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) (Commonware's StateLens prototype).
  - [Check a fixed specification](methods/adversarial-verification.md#when-can-a-proof-settle-acceptance) or [reintroduce historical defects](methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior) (TempoLang).

## Organize the agents

- [Split the work](coordination.md#decompose-the-assignment), [choose a topology](coordination.md#choose-a-topology) and decide [what workers see](coordination.md#what-each-agent-sees) and [who can approve](coordination.md#where-should-delegation-stop).
- [Test the evaluator](operation.md#protect-the-decision) with a solution, a shortcut and missing evidence. Before unattended work, [test whether the swarm enforces the verdict](infrastructure.md#can-we-trust-the-swarm-to-run-unattended) across restarts.
- [Choose infrastructure](infrastructure.md), [where workers run](infrastructure.md#where-should-agents-run) and [when to move beyond Markdown](infrastructure.md#moving-live-work-out-of-markdown).
- [Check spending limits, outstanding charges and review capacity](infrastructure.md#can-we-fund-the-next-wave) before [dispatch](operation.md#assignments-and-handoffs).

## After dispatch

- **Reports arrive.** [Check the combined result](operation.md#is-the-result-ready-for-acceptance). If the base changed, [recheck interactions](methods/parallel-implementation.md#when-the-base-moves).
- **A worker disappeared.** [Locate surviving work before retrying](operation.md#claims-interruptions-and-recovery).
- **An agent repeats one test or loses context.** [Rebuild the brief, fork the session or start fresh](coordination.md#keep-the-session-fork-it-or-start-fresh).
- **Faulty evidence.** [Withdraw affected verdicts and trace dependent work](methods/competitive-implementation.md#when-the-evidence-changes).
- **Progress stalls.** [Adapt the swarm](operation.md#adapt-a-running-swarm). Decide [what needs the human rider](operation.md#which-work-deserves-the-riders-attention) and [when to interrupt](operation.md#when-should-the-lead-interrupt-the-rider).
- **A wave finishes.** [Compare accepted progress with one agent](operation.md#is-the-swarm-helping). [Use measurements to reassign or stop](operation.md#choose-the-next-assignment-from-measurements).
- **Continuous campaigns.** [Which events warrant another worker?](operation.md#should-the-swarm-wake-again)

## Return an execution strategy

Name the decisive constraint, strongest simpler alternative, supporting evidence and its limits. For solo work, say what would justify another agent.

For a swarm, specify first assignments, prerequisites, permitted edits, handoffs and acceptance authority. Explain what would disqualify the result, what stays blocked without evidence and when to reassign, shrink or stop within time, spend and review limits.

See [evidence and corrections](research/README.md) for the studies and how to update the guidance.

## Research backlog

### Swarm research

See [study instructions](research/follow-ups.md#take-one-item-in-a-fresh-session) and [selection pilot limitations](research/follow-ups.md#sw-16--further-adversarial-retrieval-and-selection-checks).

- [SW-14 Real assignment with a solo comparison](research/follow-ups.md#sw-14--a-real-assignment-with-a-solo-comparison) when separately authorized

## License

Megaswarm's original content is licensed under the GNU Affero General Public License, version 3 only (`AGPL-3.0-only`). See `LICENSE` for the full terms.

Third-party material quoted or referenced in this repository remains subject to its original terms.
