# Megaswarm

Decide whether several coding agents can do better than one on **this assignment**. Get domain rules, permissions and acceptance authority from the target project.

Here to extend Megaswarm? Jump to the [research backlog](#research-backlog).

## Should you swarm?

Can another agent make independent progress or judge something the writer may miss? Who can reconcile the results in time?

- **One dependent chain, one shared failure or a small change?** Start solo. Try probing a reference or restarting with a concise handoff. Reconsider when a check exposes separate failures.
- **Unclear intent?** Return the decision to its owner. Investigate only uncertainties independent evidence can resolve.
- **Scarce compute or review?** Reserve capacity to integrate and verify. If you can judge only one competing implementation, use one writer. Independently checkable contributions from several writers can [share one final review](coordination.md#when-the-evaluator-determines-the-split).

In one repository-building study, teams using the same model throughout gained 1.2–4.7 percentage points on hidden tests at 2.6–3.8× the estimated inference cost when allowed to finish. Solo agents led at the study's $3 checkpoint. See “Is the swarm helping?” in `operation.md` for the comparison and limits.

## Choose by what comes back

Read **one** guide for the next result. The five end-to-end playbooks are Megaswarm's synthesis. Each distinguishes our procedure from what teams reported or implemented.

- **Distinct findings or plans, one decision.** `methods/parallel-investigation.md` covers independent review and conflicting accounts. Useful when writes would collide. Anthropic, Centaur and ProgramBench.
- **Complementary changes.** `methods/parallel-implementation.md` covers ownership and integration.
  - If several writers change the shared base, [decide which evidence still holds](methods/parallel-implementation.md#when-the-base-moves).
  - For a rewrite or serial debugging with a trusted reference, use “Differential execution” (Goempo and Anthropic).
  - For many targets sharing a transformation rule, use “Repeating a change at scale” (Bun, Anthropic and Microsoft).
- **Competing alternatives, at most one winner.** In `methods/competitive-implementation.md` use “Run a bounded comparison” for one wave or evolutionary search (Nanoevolve). For pairwise judgments see “Preference targets”.
- **One artifact to revise.** `methods/generator-evaluator.md` covers Anthropic's experiments with independent critique when automated checks are weak and an owner can calibrate judgment.
- **Counterexamples or stronger verification.** In `methods/adversarial-verification.md` pick the question blocking acceptance.
  - For failures that depend on timing or recovery, [choose between a fixed replay and deterministic simulation testing (DST)](methods/adversarial-verification.md#what-should-the-swarm-simulate).
  - “Did the agent produce the intended state?” covers agent-generated scenarios (Commonware's StateLens prototype).
  - “Would the protection reject the wrong behavior?” turns historical defects into continuing assignments (TempoLang).

## Organize the agents

Use `coordination.md` to split work, compare Goempo's designated owners with Cursor's recursive planners and other topologies, and decide what each agent sees.

**Combine methods where the handoff is clear.** Parallel investigators can supply one writer with verified findings. One owner can run a competition and return a winning patch for integration. Independent reviewers can challenge each group's work, as in Bun. A calibrated critic can guide revisions. Adversarial verification can challenge the judge before selection or the combined result afterward.

[Check what the evaluator can accept](operation.md#protect-the-decision) before dispatch. For recurring work, [decide whether a measurement warrants another assignment](operation.md#choose-the-next-assignment-from-measurements).

**Already running?** In `operation.md`, see “Adapt a running swarm” for duplicate work, recurring mistakes, overloaded planners, slow review, plateaus or rising costs. [Check when to interrupt the rider](operation.md#when-should-the-lead-interrupt-the-rider). If a worker disappears, [decide whether to wait, resume or retry](operation.md#claims-interruptions-and-recovery).

## Return an execution strategy

Explain which project constraint drives the choice. Cite the evidence, its limits and missing prerequisites. For solo work, say what would make another agent useful. For a swarm, explain what it adds over the strongest simpler alternative.

Specify the first assignments, what each worker may see or edit and who can accept the combined result. Name the observation that would disqualify it and how acceptance is blocked if evidence is missing. Combine roles where judgment stays independent. Say when to reassign, shrink or stop within the time, spend and review limits.

See [evidence and corrections](research/README.md) for the original studies, historical application exercises and how to update the guidance.

## Research backlog

These are open questions for fresh sessions. Pick **one** item. Each backlog includes a handoff prompt and starting evidence.

### Swarm research

[Instructions for a fresh session](research/follow-ups.md#take-one-item-in-a-fresh-session)

- [SW-03 Proofs and compiler guarantees](research/follow-ups.md#sw-03--proofs-and-compiler-enforced-guarantees)
- [SW-06 Delegated authority and isolation](research/follow-ups.md#sw-06--authority-across-workers-judges-and-publishers)
- [SW-10 Model choice and harness changes](research/follow-ups.md#sw-10--choosing-models-and-testing-changes-to-the-swarm)
- [SW-11 Enforcing shared rules across writers](research/follow-ups.md#sw-11--enforcing-shared-rules-across-independent-writers)
- [SW-12 Product decisions with weak checks](research/follow-ups.md#sw-12--product-decisions-under-weak-automated-checks)
- [SW-13 Abandoned swarms](research/follow-ups.md#sw-13--when-teams-abandoned-a-swarm)

### Follow-up checks

- [SW-14 Real assignment with a solo comparison](research/follow-ups.md#sw-14--a-real-assignment-with-a-solo-comparison) when separately authorized
- [SW-16 Further adversarial retrieval and selection checks](research/follow-ups.md#sw-16--further-adversarial-retrieval-and-selection-checks)

### Deterministic simulation testing (DST)

[Study instructions and local source revisions](research/dst/README.md#start-a-fresh-session)

- **Nanocode** — [DST-02 Worker takeover](research/dst/README.md#dst-02--worker-claims-takeover-and-child-agents)
- **TempoLang** — [DST-04 Differential execution](research/dst/README.md#dst-04--differential-execution-as-a-simulator-oracle), [DST-06 Protocol simulations](research/dst/README.md#dst-06--complementary-protocol-simulations), [DST-07 Storage and restart](research/dst/README.md#dst-07--storage-and-restart-histories)
- **Commonware** — [DST-09 Network and consensus](research/dst/README.md#dst-09--simulated-networks-and-consensus), [DST-10 Storage faults](research/dst/README.md#dst-10--storage-fault-fidelity-and-affordable-exploration)
- **Tempo** — [DST-11 Existing actors](research/dst/README.md#dst-11--applying-commonware-to-existing-actors), [DST-13 Four validators](research/dst/README.md#dst-13--four-validators-in-the-proposed-harness), [DST-14 Antithesis state roots](research/dst/README.md#dst-14--antithesis-and-reth-state-root-checks), [DST-15 Antithesis zones](research/dst/README.md#dst-15--antithesis-and-multi-node-zones)
- **Goempo** — [DST-33 Delayed certification](research/dst/README.md#dst-33--delayed-certification-in-the-voter), [DST-34 Validator stall](research/dst/README.md#dst-34--reproducing-a-mixed-client-stall-in-the-validator-engine)
- **Tempoflare** — [DST-18 Storage](research/dst/README.md#dst-18--storage-device-and-reopen-checks), [DST-19 Replay with faults](research/dst/README.md#dst-19--recorded-inputs-plus-simulated-adversity)
- **Nanoevolve** — [DST-20 Search controller](research/dst/README.md#dst-20--simulating-the-search-controller), [DST-21 Candidate acceptance](research/dst/README.md#dst-21--candidate-acceptance-in-the-mev-example), [DST-22 Cross-chain simulation](research/dst/README.md#dst-22--cross-chain-simulation-in-the-hl-mev-example)
- **Nanorust** — [DST-35 Shared work](research/dst/README.md#dst-35--shared-work-across-machines), [DST-36 Startup and forwarding](research/dst/README.md#dst-36--startup-and-forwarding), [DST-37 Cache isolation](research/dst/README.md#dst-37--cache-isolation-for-concurrent-clients)
- **Reth** — [DST-25 Bedrock assertions](research/dst/README.md#dst-25--assertions-for-bedrock)
- **Related comparisons** — [DST-26 StateLens](research/dst/README.md#dst-26--commonwares-experimental-statelens-workflow), [DST-27 False and planted stalls](research/dst/README.md#dst-27--commonwares-false-stall-and-planted-stall), [DST-28 TigerBeetle](research/dst/README.md#dst-28--tigerbeetles-vopr-as-a-design-reference), [DST-29 Antithesis](research/dst/README.md#dst-29--antithesis-as-an-external-execution-environment)
- **After the studies** — [DST-31 Compare implementations](research/dst/README.md#dst-31--compare-the-implementation-studies), then [DST-32 Write the framework guide](research/dst/README.md#dst-32--write-guidance-for-building-a-project-specific-dst-framework)

## License

Megaswarm's original content is licensed under the GNU Affero General Public License, version 3 only (`AGPL-3.0-only`). See `LICENSE` for the full terms.

Third-party material quoted or referenced in this repository remains subject to its original terms.
