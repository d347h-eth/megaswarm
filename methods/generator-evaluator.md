# Generator and evaluator

Choose this when one agent can revise an artifact, but judging it independently is valuable. The work can be **sequential**. The reason for another context is that a generator can rationalize its own choices. Unlike parallel review, the critic's observations drive successive attempts. Unlike a competition, each round can refine a single candidate.

## First establish who can judge

With no agreed audience or owner of tradeoffs, stop at the unresolved decision. A convincing critic cannot supply missing intent. If independent evidence could narrow the choice, use `methods/parallel-investigation.md`. If the owner can supply example judgments and evaluate a proposed outcome, try a bounded loop.

## What teams tried

**Anthropic, frontend and application experiments.** The author gave both roles the criteria, calibrated the evaluator with worked scoring examples, and let it inspect the running result directly. Its critique went back to the generator, which could refine or change direction. Runs took 5–15 iterations and up to four hours. Scores plateaued, wording steered different outputs toward the same style and the author sometimes preferred an intermediate attempt. Criteria alone helped on the first pass.

For a longer build, a planner expanded the brief. Generator and evaluator agreed what the next increment must demonstrate before implementation. A failed criterion returned the work for repair. One reported comparison spent $200 over six hours versus $9 over 20 minutes solo. Scope, budget and harness all changed. Later, moving from Opus 4.5 to 4.6, the author dropped per-increment grading in favor of a final pass and found even that redundant on easier work.

https://www.anthropic.com/research/harness-design-long-running-apps (frontend experiment and updated harness)

**Limits.** In Anthropic's separate 12-hour game-building simulations, changing prompts from self-organization to prescribed roles or a lead hierarchy did little for the poor results. Even high merge rates could coexist with a poor product. In a four-project frontend study, Rizk and colleagues report more tokens consumed by judges than by generators under all three architectures. Some model pairings also lost visual evaluations. These experiments leave open whether a team beats a strong solo agent at equal spend on real user preferences.

https://www.anthropic.com/research/multiagent-systems (Measuring coordination)

https://das.encs.concordia.ca/pdf/rizk_MSR2026.pdf (RQ2, tables 3–6)

## Adapt the loop

1. Have the decision owner supply contrasting examples and non-negotiable behaviors. Check whether the critic can distinguish them and explain the difference. Reserve separate examples or a final owner review to challenge apparent progress.
2. Share the criteria with the generator. Give the critic the actual output, access to relevant behavior and a fresh context without the writer's defense. Require a concrete observation per judgment. Treat unobserved behavior as unresolved. Route ambiguity to the owner.
3. Hand a specific failure back to one writer. Retain earlier candidates and the unchanged baseline. If the critic changes its standard, rejudge them together before using its feedback to choose a winner.
4. Compare with one writer given the same criteria and budget. Measure accepted improvements, reviewer time, disagreement with the owner and cost per round. Stop at acceptance, a plateau, drift, repeated human reversals or the review limit. Falling back to one writer and a final human decision is reasonable.

This procedure is synthesis. If the owner can only compare alternatives in pairs, see “Preference targets” in `methods/competitive-implementation.md`.
