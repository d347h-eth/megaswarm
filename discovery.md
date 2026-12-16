# What is worth swarming on?

Ask one investigator for **the first probe worth funding**, the strongest competing use of that budget and the observation that would reverse the choice. If the target and measurements already exist, [decide whether to dispatch](operation.md#choose-the-next-assignment-from-measurements).

## Where to look first

Trace a required outcome from a real caller through execution to verification. Look for recurring incidents, retries and workers waiting on the same decision. Confirm that the affected path is reachable on the named revision before assigning repairs. A credible breach of a required guarantee can outweigh many small savings.

### How does a symptom become a target?

**What grows faster than useful output?** Vary one suspected driver while holding others stable. For example, does the cost follow total volume, item count or concurrent workers? Separate costs that accumulate across attempts from peaks within one attempt. Turn the [observed relationship](research/2026-12-16-swarm-discovery.md#how-does-a-symptom-become-a-target) into a limit competing implementations must meet at the same load. Specify the behavior they must preserve to prevent a win by skipping work.

**Can a reference generate assignments?** Turn an [agreed objective into executable milestones](research/2026-12-16-swarm-discovery.md#what-does-a-reference-establish). Identify the last point of agreement and the first observable divergence. Give that divergence to one owner. Use [differential execution](methods/parallel-implementation.md#differential-execution) to expose independent failures. Remeasure after each accepted repair to identify the next assignment.

### Would removing a mechanism help?

Trace a change that forces several owners to edit together. Which handoffs protect a required guarantee? Which exist only to keep duplicate state or rules in sync? Compare eliminating the duplication with making reconciliation faster.

Before funding parallel rewrites, ask an independent reader to [find a caller or recovery path that still needs the mechanism](research/2026-12-16-swarm-discovery.md#would-removing-a-mechanism-help). Use that evidence to decide what can disappear, what must move to a single owner and what needs a protected check. If one unsettled interface blocks every writer, [settle that boundary first](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).

### Which change would save agents more time?

- **Bound the gain.** If the slow step became free, what would finish sooner? Follow the last dependency blocking acceptance. A local saving may increase capacity while [leaving completion time unchanged](research/2026-12-16-swarm-discovery.md#what-bounds-the-gain). Check which outcome matters.
- **Compare over the same period.** For compute, multiply avoidable cost per occurrence by actual occurrences. For elapsed time, count only delays on the critical path, counting shared waits once. Exclude work merely shifted to another agent. [Frequency can reverse the ranking](research/2026-12-16-swarm-discovery.md#which-change-would-save-agents-more-time). Check whether repeated readings came from independent runs or one cached result.

### Why look beyond one replay?

Identify a required outcome the current checks could miss. Can the judge reject a known violation? Can a different event order change the result? Use a fixed case if it settles the question. If [a wider sweep could expose distinct failures](research/2026-12-16-swarm-discovery.md#why-look-beyond-one-replay), choose what to vary and [how another worker can reproduce the failure](methods/deterministic-simulation.md). One runner can explore many schedules. Add investigators when they can pursue different causes. Keep confirmed cases as regressions and [define what warrants another investigation](operation.md#should-the-swarm-wake-again).

**What did extra coverage buy?** In [coverage-guided fuzzing](research/2026-12-16-coverage-guided-fuzzing.md#should-the-lead-fund-another-round), a newly reached branch can belong to the generator or checker. Count distinct behaviors that reached a meaningful verdict. Extend the run while it exercises new parts of an unresolved rule within budget. Add an investigator for a different hypothesis about what the judge misses.

## What earns more investment?

Choose the cheapest probe that distinguishes the leading explanations. Specify the affected case, baseline, minimum useful gain or required behavior, independent check and spending limit.

- **Start with one owner** for a single repair or a missing observation every proposal depends on. If the investigator keeps repeating one test, [try a fresh session](coordination.md#keep-the-session-fork-it-or-start-fresh).
- **Build the evaluator first** when a serious violation can escape or repeated manual review would cost more than building, maintaining and checking it. [Challenge the judge](operation.md#protect-the-decision) before letting it select winners.
- **Dispatch a wave** when agents can return distinct evidence, independently checkable contributions or competing solutions. [Choose the method](README.md#choose-by-what-comes-back) and [reserve capacity to judge the results](infrastructure.md#can-we-fund-the-next-wave).
- **Recommend no campaign** if even the best plausible outcome cannot justify setup, trials and review. Name what could change that decision. Return unresolved priorities to the owner.

These choices are [Megaswarm's synthesis](research/2026-12-16-swarm-discovery.md).
