# Megaswarm

Decide whether several coding agents can do better than one on **this assignment**. Get domain rules, permissions and acceptance authority from the target project.

## Should you swarm?

Can another agent make independent progress or judge something the writer may miss? Who can reconcile the results in time?

- **One dependent chain, one shared failure or a small change?** Start solo. Try probing a reference or restarting with a concise handoff. Reconsider when a check exposes separate failures.
- **Unclear intent?** Return the decision to its owner. Investigate only uncertainties independent evidence can resolve.
- **Scarce compute or review?** Reserve capacity to confirm and integrate. If only one attempt can be judged, use one writer.

In one repository-building study, teams using the same model throughout gained 1.2–4.7 percentage points on hidden tests at 2.6–3.8× the estimated inference cost when allowed to finish. Solo agents led at the study's $3 checkpoint. See “Is the swarm helping?” in `operation.md` for the comparison and limits.

## Choose by what comes back

Read **one** guide for the next result. The advice on selecting and combining methods is our synthesis. Each guide identifies the reports, code or measurements behind it.

- **Distinct findings or plans, one decision.** `methods/parallel-investigation.md` covers independent review and conflicting accounts. Useful when writes would collide. Anthropic, Centaur and ProgramBench.
- **Complementary changes.** `methods/parallel-implementation.md` covers ownership and integration. For rewrites or serial debugging with a trusted reference see “Differential execution”. For migrations see “Repeating a change at scale”. Goempo, Anthropic, Bun and Microsoft.
- **Competing alternatives, at most one winner.** `methods/competitive-implementation.md` covers optimization and evolutionary search. For pairwise judgments see “Preference targets”. Nanoevolve, TempoLang and Goempo.
- **One artifact to revise.** `methods/generator-evaluator.md` covers independent critique when automated checks are weak and an owner can calibrate subjective judgment. Anthropic's application experiments.
- **Counterexamples or stronger verification.** `methods/adversarial-verification.md` covers stateful failures, agent-generated scenarios, historical defects and continuous discovery. Commonware StateLens, TempoLang and Antithesis.

## Organize the agents

The topology determines who assigns work, shares information and resolves conflicts. Use `coordination.md` to split work, compare Goempo's designated owners with Cursor's recursive planners and other arrangements, and decide what each agent sees.

**Combine methods where the handoff is clear.** Parallel investigators can supply one writer with verified findings. One owner can run a competition and return a winning patch for integration. Independent reviewers can challenge each group's work, as in Bun. A calibrated critic can guide revisions. Adversarial verification can challenge the judge before selection or the combined result afterward.

**Already running?** In `operation.md`, see “Adapt a running swarm” for duplicate work, recurring mistakes, overloaded planners, slow review, plateaus or rising costs. See “Claims, interruptions and recovery” for lost workers and late results.

## Return an execution strategy

Compare with the strongest simpler alternative and cite evidence and limits. Identify missing prerequisites. Explain who gets which assignment, what they may see or edit, who verifies it, how results generate new work and when to scale back or stop within budget. For solo work, give the reason, evidence and condition for reconsidering.

These guides are current. See `research/README.md` for historical studies, corrections, optional ArtGod exercises and how to update the guidance.
