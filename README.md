# Megaswarm

Use this guide to decide whether several coding agents can do better than one on **this assignment** and to design their work. Get the domain rules, permissions and acceptance authority from the target project. Consulting this guide grants no execution authority.

## Should you swarm?

Name the next decision, what each additional agent could do **before** the others finish, and who or what can judge their contributions. Include the time to reconcile them.

- **One dependent chain, one shared failure, or a small change?** Start with one agent. Try probing a reference or restarting with a concise handoff. Reconsider when a check exposes separate failures or a second judge can catch consequential mistakes.
- **Unclear intent?** Keep the decision with its owner. If independent evidence could resolve a specific uncertainty, investigate that alone. Without a judge, more implementations just create more decisions.
- **Scarce compute or review?** Count how many results can actually be checked. Reserve capacity to confirm and integrate. If only one attempt can be judged, use one writer.

Delegation can lose even on large tasks. On sampled repository builds, teams gained roughly 1–5 percentage points on hidden tests at 2.6–3.8× the cost. At equal cost a solo agent matched or beat them. See `operation.md` under “Is the swarm helping?” for controls, harder cases and limits.

## Choose by what comes back

Read **one** relevant guide first. These choices are a synthesis. Each guide separates published practice, implementation evidence and proposed adaptations.

- **Distinct findings or plans, one decision.** `methods/parallel-investigation.md` covers separate contexts, review, conflicting accounts and missing answers. Start here when writes would collide. Anthropic, Centaur and ProgramBench.
- **Complementary changes that must work together.** `methods/parallel-implementation.md` covers feature ownership, self-claiming workers and recursive planners. For a rewrite with an executable reference or a serial debugging bottleneck, see “Differential execution”. For repeated changes or migrations, see “Repeating a change at scale”. Goempo, Anthropic, Cursor, Bun and Microsoft.
- **Alternative implementations, at most one winner.** `methods/competitive-implementation.md` covers bounded trials and evolutionary search with a comparable evaluator. Nanoevolve, TempoLang and rejected Goempo trials.
- **One artifact needs independent critique and revision.** `methods/generator-evaluator.md` covers subjective or weak automated checks when a decision owner can calibrate judgment. Anthropic's application experiments. For pairwise human judgments see “Preference targets” in `methods/competitive-implementation.md`.
- **Reproducible counterexamples or stronger verification.** `methods/adversarial-verification.md` covers stateful failures, agent-generated scenarios, historical defects and continuous discovery. Commonware StateLens, TempoLang and Antithesis.

Combine only when the output changes the next assignment. A verified counterexample can go to one implementation owner. A rewrite can open competition on a measured bottleneck once equivalence holds. Keep the evaluator independent throughout.

## Return an execution strategy

Use `operation.md` for task claims, durable execution, recovery and measuring the swarm itself. Explain the choice against the strongest simpler alternative, cite the evidence and its limits, identify missing prerequisites, then give the first assignments, what each may see or change, who accepts what, how the next tasks arise and when to stop. A single-agent recommendation needs only the reason, evidence and condition for revisiting it.

The current guidance is here, in `methods/` and in `operation.md`. See `research/README.md` for the historical studies, corrections, optional ArtGod exercises and how to update the guidance. No installation required.
