# Megaswarm

Decide whether several coding agents can do better than one on **this assignment**. Get domain rules, permissions and acceptance authority from the target project.

## Should you swarm?

Can another agent make independent progress or judge something the writer may miss? Who can reconcile the results in time?

- **One dependent chain, one shared failure or a small change?** Start solo. Try probing a reference or restarting with a concise handoff. Reconsider when a check exposes separate failures.
- **Unclear intent?** Return the decision to its owner. Investigate only uncertainties independent evidence can resolve.
- **Scarce compute or review?** Reserve capacity to confirm and integrate. If only one attempt can be judged, use one writer.

In one repository-building study, teams using the same model throughout gained 1.2–4.7 percentage points on hidden tests at 2.6–3.8× the estimated inference cost when allowed to finish. Solo agents led at the study's $3 checkpoint. See “Is the swarm helping?” in `operation.md` for the comparison and limits.

## Choose by what comes back

Read **one** guide for the next result. The five end-to-end playbooks are Megaswarm's synthesis. Each distinguishes our procedure from what teams reported or implemented.

- **Distinct findings or plans, one decision.** `methods/parallel-investigation.md` covers independent review and conflicting accounts. Useful when writes would collide. Anthropic, Centaur and ProgramBench.
- **Complementary changes.** `methods/parallel-implementation.md` covers ownership and integration.
  - For a rewrite or serial debugging with a trusted reference, use “Differential execution” (Goempo and Anthropic).
  - For many targets sharing a transformation rule, use “Repeating a change at scale” (Bun, Anthropic and Microsoft).
- **Competing alternatives, at most one winner.** In `methods/competitive-implementation.md` use “Run a bounded comparison” for one wave or evolutionary search (Nanoevolve). For pairwise judgments see “Preference targets”.
- **One artifact to revise.** `methods/generator-evaluator.md` covers Anthropic's experiments with independent critique when automated checks are weak and an owner can calibrate judgment.
- **Counterexamples or stronger verification.** In `methods/adversarial-verification.md` pick the question blocking acceptance.
  - “Did the agent produce the intended state?” covers agent-generated scenarios (Commonware's StateLens prototype).
  - “Would the protection reject the wrong behavior?” turns historical defects into continuing assignments (TempoLang).

## Organize the agents

Use `coordination.md` to split work, compare Goempo's designated owners with Cursor's recursive planners and other topologies, and decide what each agent sees.

**Combine methods where the handoff is clear.** Parallel investigators can supply one writer with verified findings. One owner can run a competition and return a winning patch for integration. Independent reviewers can challenge each group's work, as in Bun. A calibrated critic can guide revisions. Adversarial verification can challenge the judge before selection or the combined result afterward.

**Already running?** In `operation.md`, see “Adapt a running swarm” for duplicate work, recurring mistakes, overloaded planners, slow review, plateaus or rising costs. See “Claims, interruptions and recovery” for lost workers and late results.

## Return an execution strategy

Compare with the strongest simpler alternative and cite evidence and limits. Identify missing prerequisites. Combine roles where judgment stays independent. Specify the first assignments, what each worker may see or edit, who verifies each result and when to reassign or stop within the time, spend and review limits. For solo work, give the reason, evidence and condition for reconsidering.

These guides are current. See `research/README.md` for historical studies, corrections, optional ArtGod exercises and how to update the guidance.
