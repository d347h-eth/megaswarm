# Generator and evaluator

Choose this when one agent can revise an artifact but tends to rationalize its own choices. The work can be **sequential**. A critic in a separate context observes the result and feeds its objections back to the writer. Each round can refine a single candidate.

## First establish who can judge

With no agreed audience or owner of tradeoffs, stop at the unresolved decision. A convincing critic cannot supply missing intent. If independent evidence could narrow the choice, use `methods/parallel-investigation.md`. If the owner can supply example judgments and evaluate a proposed outcome, try a bounded loop.

## Would another critic help?

**Our synthesis from [three firsthand accounts](../research/2026-12-15-product-judgment.md).** Add a critic if it can independently observe behavior the writer may miss. If a rule admits several interpretations, ask the product owner which actions to allow and which to block, even when all critics agree. Give one writer the ruling and have the reviewer check both cases in the running product. If product corrections keep arriving after integration, settle those edge cases with the owner before dispatch and put the answers in the next assignments.

When judges favor different designs, ask which parts the owner wants to keep. Budget a fresh review for any combination. If the owner must compare competing designs but has time to assess only one, start with one writer.

## What teams tried

**Anthropic's frontend experiment.** The author gave both roles the criteria, calibrated the evaluator with worked examples and let it inspect the running result. Its critique went back to the generator. Runs took 5–15 iterations and up to four hours. Scores plateaued and the author sometimes preferred an intermediate attempt. He also preferred prompted first drafts to unprompted ones before the critic intervened. Give the solo control the same criteria to isolate the value of critique.

**Longer builds.** Starting from the same game-maker prompt on Opus 4.5, a planner expanded the scope to 16 features over ten sprints. Generator and evaluator agreed on each increment and a failed criterion triggered repair. The author reports six hours and $200 for the full harness versus 20 minutes and $9 solo. Play worked only in the full build, which still had defects. Scope and spend differed, so the result cannot isolate the evaluator's contribution.

With Opus 4.6, grading moved from each sprint to the end of a build. The author found it redundant on easier work. On a harder audio workstation task he reports three build and review rounds, with the critic catching missing core interactions. End-of-build review can still trigger another build.

https://www.anthropic.com/research/harness-design-long-running-apps (frontend experiment and updated harness)

**Related evidence.** Anthropic's separate 12-hour game-building simulations varied coordination prompts. The authors judged the results poor even when teams merged most changes. Rizk and colleagues report higher token use for final judges than for generators across three architectures on four frontend projects. Those judges evaluated outputs separately from the internal repair loop. Neither study estimates the benefit of this critic at equal spend on real user preferences.

https://www.anthropic.com/research/multiagent-systems (Measuring coordination)

https://2026.msrconf.org/details/msr-2026-technical-papers/38/Bridging-Design-and-Implementation-A-Study-of-Multi-Agent-LLM-Architectures-for-Auto

## Adapt the loop

1. Have the decision owner supply contrasting examples and non-negotiable behaviors. Check whether the critic can distinguish them and explain the difference. Reserve separate examples or a final owner review to challenge apparent progress.
2. Share the criteria with the generator. Give the critic the actual output, access to relevant behavior and a fresh context without the writer's defense. Require a concrete observation per judgment. Treat unobserved behavior as unresolved. Route ambiguity to the owner.
3. Hand a specific failure back to one writer. Retain earlier candidates and the unchanged baseline. If the critic changes its standard, [rejudge affected comparisons](competitive-implementation.md#when-the-evidence-changes) before using its feedback to choose a winner.
4. Compare with one writer given the same criteria and budget. Measure accepted improvements, reviewer time, disagreement with the owner and cost per round. Stop at acceptance, a plateau, drift, repeated human reversals or the review limit. Falling back to one writer and a final human decision is reasonable.

This procedure is synthesis. If the owner can only compare alternatives in pairs, see [preference targets](competitive-implementation.md#preference-targets).
