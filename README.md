# Megaswarm

Decide whether several coding agents can do better than one on **this assignment**. Get domain rules, permissions and acceptance authority from the target project.

## Should you swarm?

Name the next decision. Can another agent make independent progress or judge something the writer may miss? Who can check and reconcile the results in time?

- **One dependent chain, one shared failure or a small change?** Start solo. Try probing a reference or restarting with a concise handoff. Reconsider when a check exposes separate failures.
- **Unclear intent?** Return the decision to its owner. Investigate only uncertainties independent evidence can resolve.
- **Scarce compute or review?** Reserve capacity to confirm and integrate. If only one attempt can be judged, use one writer.

On sampled repository builds, teams gained roughly 1–5 percentage points on hidden tests at 2.6–3.8× the cost. At equal cost a solo agent matched or beat them. See `operation.md` under “Is the swarm helping?” for the study, harder cases and limits.

## Choose by what comes back

Read **one** method guide for the next result. The selection advice is our synthesis. Primary sources sit beside the claims they support.

- **Distinct findings or plans, one decision.** `methods/parallel-investigation.md` covers separate contexts, conflicting accounts and missing reviews. Start here when writes would collide. Anthropic, Centaur and ProgramBench.
- **Complementary changes.** `methods/parallel-implementation.md` covers ownership and integration. For a rewrite with a reference or a serial debugging bottleneck, see “Differential execution”. For migrations see “Repeating a change at scale”. Goempo, Anthropic, Bun and Microsoft.
- **Competing alternatives, at most one winner.** `methods/competitive-implementation.md` covers bounded optimization trials and evolutionary search. For pairwise judgments see “Preference targets”. Nanoevolve, TempoLang and Goempo.
- **One artifact needs independent critique and revision.** `methods/generator-evaluator.md` covers subjective judgments and weak automated checks when an owner can calibrate the critic. Anthropic's application experiments.
- **Counterexamples or stronger verification.** `methods/adversarial-verification.md` covers stateful failures, agent-generated scenarios, historical defects and continuous discovery. Commonware StateLens, TempoLang and Antithesis.

## Organize the agents

Use `coordination.md` to decompose the assignment and compare topologies. The same implementation work might suit Goempo's designated owners, Anthropic's self-assigning workers or Cursor's recursive planners. Decide who allocates work, who owns shared decisions and who can judge the result.

**Combine methods where the handoff is clear.** Parallel investigation can supply one writer with verified findings. An implementation owner can run a competition within one boundary and return only the accepted patch for integration. Independent reviewers can challenge each group's work, as in Bun. If critique should guide repeated revisions, pair a generator with a calibrated evaluator. Adversarial verification can examine the combined result or challenge the evaluator before anyone relies on it.

## Return an execution strategy

Use `operation.md` for handoffs, recovery and measuring the swarm. Compare with the strongest simpler alternative and cite evidence and limits. Identify missing prerequisites. Explain who gets which first assignment, what they may see or edit, who verifies it, how results generate new work and when to stop within budget. For solo work, give the reason, evidence and condition for reconsidering.

These guides are current. See `research/README.md` for historical studies, corrections, optional ArtGod exercises and how to update the guidance.
