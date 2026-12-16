# What is worth swarming on?

Ask one investigator for **the first probe worth funding**, the strongest competing use of that budget and the observation that would reverse the choice. If the target and measurements already exist, [decide whether to dispatch](operation.md#choose-the-next-assignment-from-measurements).

## Where to look first

Trace a required outcome from a real caller through execution to verification. Look for recurring incidents, retries and workers waiting on the same decision. Confirm that the affected path is reachable on the named revision before assigning repairs. A credible breach of a required guarantee can outweigh many small savings.

### How does a symptom become a target?

**What grows faster than useful output?** Vary one suspected driver while holding others stable. For example, does the cost follow total volume, item count or concurrent workers? Separate costs that accumulate across attempts from peaks within one attempt. Turn the [observed relationship](research/2026-12-16-swarm-discovery.md#how-does-a-symptom-become-a-target) into a limit competing implementations must meet at the same load. Specify the behavior they must preserve to prevent a win by skipping work.

**Can a reference generate assignments?** Turn an [agreed objective into executable milestones](research/2026-12-16-swarm-discovery.md#what-does-a-reference-establish). Identify the last point of agreement and the first observable divergence. Give that divergence to one owner. Use [differential execution](methods/parallel-implementation.md#differential-execution) to expose independent failures. Remeasure after each accepted repair to identify the next assignment.

### Would removing a mechanism help?

Look for changes that repeatedly force several writers to keep duplicate rules or state in sync. Ask the owner to [show which paths actually run](research/2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer). A run that never needs an optional path says little about whether it can go.

Ask an independent reader to [find a caller or recovery path that still needs the mechanism](research/2026-12-16-swarm-discovery.md#would-removing-a-mechanism-help). Have a verifier [identify checks that must survive deletion](research/2026-12-16-architecture-discovery.md#which-checks-can-retire-with-the-code). A comparison between two implementations can retire with one of them. A check that each request takes effect once may still matter.

Compare removal with making reconciliation cheaper. If the cost [moves to another component](research/2026-12-16-architecture-discovery.md#did-the-work-disappear-or-move), measure both versions on the same history. [Settle shared responsibilities before adding writers](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).

### Which change would save agents more time?

- **Bound the gain.** If the slow step became free, what would finish sooner? Follow the last dependency blocking acceptance. A local saving may increase capacity while [leaving completion time unchanged](research/2026-12-16-swarm-discovery.md#what-bounds-the-gain). Check which outcome matters.
- **Compare over the same period.** For compute, multiply avoidable cost per occurrence by actual occurrences. For elapsed time, count only delays on the critical path, counting shared waits once. Exclude work merely shifted to another agent. [Frequency can reverse the ranking](research/2026-12-16-swarm-discovery.md#which-change-would-save-agents-more-time). Check whether repeated readings came from independent runs or one cached result.

### Why look beyond one replay?

Use a fixed case if it settles the question. If [a wider sweep could expose distinct failures](research/2026-12-16-swarm-discovery.md#why-look-beyond-one-replay), [choose which inputs or histories to vary](methods/adversarial-verification.md#which-histories-are-worth-exploring). If event order can change the result, show [how another worker can replay that order](methods/deterministic-simulation.md). Keep confirmed cases as regressions and [define what warrants another investigation](operation.md#should-the-swarm-wake-again).

**What did extra coverage buy?** In [coverage-guided fuzzing](research/2026-12-16-coverage-guided-fuzzing.md#should-the-lead-fund-another-round), a newly reached branch can belong to the generator or checker. Count distinct required behaviors the verifier could judge. Give the runner more trials while it reaches new parts of an unresolved rule within budget. Add an investigator for a different explanation of what the judge misses.

## What earns more investment?

Choose the cheapest probe that distinguishes the leading explanations. Specify the affected case, baseline, minimum useful gain or required behavior, independent check and spending limit.

- **Start with one owner** for a single repair or a missing observation every proposal depends on. If the investigator keeps repeating one test, [try a fresh session](coordination.md#keep-the-session-fork-it-or-start-fresh).
- **Build the evaluator first** when a serious violation can escape or repeated manual review would cost more than building, maintaining and checking it. [Challenge the judge](operation.md#protect-the-decision) before letting it select winners.
- **Dispatch a wave** when agents can return distinct evidence, independently checkable contributions or competing solutions. [Choose the method](README.md#choose-by-what-comes-back) and [reserve capacity to judge the results](infrastructure.md#can-we-fund-the-next-wave).
- **Recommend no campaign** if even the best plausible outcome cannot justify setup, trials and review. Name what could change that decision. Return unresolved priorities to the owner.

These choices are [Megaswarm's synthesis](research/2026-12-16-swarm-discovery.md).
