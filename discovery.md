# What is worth swarming on?

Start with **one decision the evidence could change**. For a broad goal such as simplifying a system, ask one investigator for a consequential cost or failure, its likely cause and the cheapest way to disprove that diagnosis. If you already have a measured target, [choose the next assignment](operation.md#choose-the-next-assignment-from-measurements).

## Where to look first

Trace a required outcome from a real caller through execution to verification. Look for repeated work, retries and writers waiting on the same decision. Confirm which path runs on the named revision. A credible breach of a required guarantee can outweigh many small savings.

When the questions can be answered independently, [split the investigation](methods/parallel-investigation.md#dispatch-one-pass). Ask what else the same budget could buy and which observation would reverse the ranking.

### How does a symptom become a target?

**What grows faster than useful output?** Ask a reader to distinguish the effects of volume, item count and concurrent workers. Separate repeated costs from peaks within one attempt. Turn the [observed relationship](research/2026-12-16-swarm-discovery.md#how-does-a-symptom-become-a-target) into a limit candidates must meet at the same load. Name the behavior they must preserve so skipping work earns no credit.

**Can a reference generate assignments?** Turn an [agreed objective into executable milestones](research/2026-12-16-swarm-discovery.md#what-does-a-reference-establish). Identify the last point of agreement and the first observable divergence. Give that divergence to one owner. Use [differential execution](methods/parallel-implementation.md#differential-execution) to expose independent failures. Remeasure after each accepted repair to identify the next assignment.

### Which findings can become invariants?

Use an issue, design claim, specification or earlier failure to direct exploration. Before using it to reject work, [give readers different questions](research/2026-12-16-invariant-discovery.md#what-should-each-reader-return). One traces who owes what, when and under which assumptions. Another looks for a legitimate history the proposed rule would reject. Require the source and a distinguishing case. Let readers return no rule if the evidence falls short.

Keep disputed claims advisory. Send the distinguishing case to the owner of the rule. Have one reviewer reconcile parallel drafts and [group findings by the protection they need](research/2026-12-16-invariant-discovery.md#how-many-assignments-does-a-defect-ledger-imply). One writer can repair a shared omission while the verifier [checks each distinct obligation](methods/adversarial-verification.md#which-checks-can-decide-the-claim).

### Would removing a mechanism help?

Look for changes that repeatedly force agents to update several copies of a rule or reconcile duplicate state. Ask which handoffs protect the caller and which exist only to keep the copies in sync.

- **Is the path redundant?** Have its owner [show when it actually runs](research/2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer). A zero count on a workload that never needed the path tells us little.
- **What would break?** Ask an independent reader to [find a caller or recovery path that still depends on it](research/2026-12-16-swarm-discovery.md#would-removing-a-mechanism-help). Have the verifier [separate checks of the old mechanism from checks of the surviving guarantee](research/2026-12-16-architecture-discovery.md#which-checks-can-retire-with-the-code). A comparison can retire with the old implementation. A check that each request takes effect exactly once may still matter.
- **Which work would disappear?** Compare removal with cheaper reconciliation. Name a recurring coordination step the change should eliminate. Predict where [work could move instead](research/2026-12-16-architecture-discovery.md#did-the-work-disappear-or-move) so a verifier can [check the result after integration](operation.md#did-the-simplification-remove-work).

If nobody can verify the surviving behavior, assign that observation first. If every edit depends on one new interface, [settle the shared responsibility](methods/parallel-implementation.md#should-the-software-change-before-adding-writers) before splitting the work.

### Which change would save agents more time?

- **Bound the gain.** If the slow step became free, what would finish sooner? Follow the last dependency blocking acceptance. A local saving may increase capacity while [leaving completion time unchanged](research/2026-12-16-swarm-discovery.md#what-bounds-the-gain). Check which outcome matters.
- **Compare over the same period.** For compute, multiply avoidable cost per occurrence by actual occurrences. For elapsed time, count only delays on the critical path, counting shared waits once. Exclude work merely shifted to another agent. [Frequency can reverse the ranking](research/2026-12-16-swarm-discovery.md#which-change-would-save-agents-more-time). Check whether repeated readings came from independent runs or one cached result.

### Why look beyond one replay?

Use a fixed case if it settles the question. If [a wider sweep could expose distinct failures](research/2026-12-16-swarm-discovery.md#why-look-beyond-one-replay), [choose which inputs or histories to vary](methods/adversarial-verification.md#which-histories-are-worth-exploring). If event order can change the result, show [how another worker can replay that order](methods/deterministic-simulation.md). Keep confirmed cases as regressions and [define what warrants another investigation](operation.md#should-the-swarm-wake-again).

**What did extra coverage buy?** In [coverage-guided fuzzing](research/2026-12-16-coverage-guided-fuzzing.md#should-the-lead-fund-another-round), a newly reached branch can belong to the generator or checker. Count distinct required behaviors the verifier could judge. Give the runner more trials while it reaches new parts of an unresolved rule within budget. Add an investigator for a different explanation of what the judge misses.

## What earns more investment?

Choose the cheapest probe that distinguishes the leading explanations. Name the case, baseline, required behavior or minimum useful gain, independent check and spending limit.

- **Stop** if even the best plausible outcome cannot justify setup, trials and review. Record what could change that decision. Return unresolved priorities to the owner.
- **Keep one owner** for a single repair or a missing observation every proposal needs. If the investigator keeps repeating one test, [try a fresh session](coordination.md#keep-the-session-fork-it-or-start-fresh).
- **Build the evaluator first** if a serious violation can escape or repeated manual review would cost more than building and maintaining the check. [Challenge the judge](operation.md#protect-the-decision) before letting it select winners.
- **Fund a wave** if independent work can change the decision. [Choose who should write next](methods/parallel-investigation.md#who-should-write-next) and [budget for verification](infrastructure.md#can-we-fund-the-next-wave). If the next result is a finding or a stronger check, [choose the method by that outcome](README.md#choose-by-what-comes-back).

These choices are [Megaswarm's synthesis](research/2026-12-16-swarm-discovery.md).
