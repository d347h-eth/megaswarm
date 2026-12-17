# What is worth swarming on?

Start with **one decision the evidence could change**. For a broad goal such as simplifying a system, ask one investigator for a consequential cost or failure, its likely cause and the cheapest way to disprove that diagnosis. If you already have a measured target, [choose the next assignment](operation.md#choose-the-next-assignment-from-measurements).

## Where to look first

Trace a required outcome from a real caller through execution to verification. Look for repeated work, retries and writers waiting on the same decision. [Confirm which path runs](research/2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer) on the named revision. If the change may violate a required guarantee, [assign a check of that guarantee](methods/adversarial-verification.md#which-checks-can-decide-the-claim) before ranking savings.

When the questions can be answered independently, [split the investigation](methods/parallel-investigation.md#dispatch-one-pass). Ask what else the same budget could buy and which observation would reverse the ranking.

### How does a symptom become a target?

**What grows faster than useful output?** Ask a reader to distinguish the effects of volume, item count and concurrent workers. Separate repeated costs from peaks within one attempt. Turn the [observed relationship](research/2026-12-16-swarm-discovery.md#how-does-a-symptom-become-a-target) into a limit candidates must meet at the same load. Name the behavior they must preserve so skipping work earns no credit.

**Can a reference generate assignments?** Turn an [agreed objective into executable milestones](research/2026-12-16-swarm-discovery.md#what-does-a-reference-establish). Identify the last point of agreement and the first observable divergence. Give that divergence to one owner. Use [differential execution](methods/parallel-implementation.md#differential-execution) to expose independent failures. Remeasure after each accepted repair to identify the next assignment.

### Which findings can become invariants?

**Start with a consequence the project cannot afford.** Pick a decision where a wrong result might look successful. Ask what a caller must observe and what the existing checks could miss. A report can justify exploration immediately. Before letting a proposed invariant reject another agent's work, establish the rule and demonstrate the check.

1. **Split the evidence.** Pin the revision and [give readers distinct sources](research/2026-12-16-invariant-discovery.md#what-should-each-reader-return). From an issue, old fix or prior finding, reconstruct the trigger, harm and expected response. From designs and comments, extract assumptions that must hold for a decision to be safe. For a specification or paper the project relies on, preserve its preconditions and identify which apply to the implementation. Treat copies of one account as a single source.
2. **Require a testable claim.** Each reader returns the source passage, actor, trigger, required or forbidden effect, observation point and exceptions. Ask for one history that would disprove it. A reader can return no supported rule. Keep guesses about how to instrument it separate.
3. **Try to disprove the interpretation.** Give a fresh reader the proposed rule and original evidence. Seek a permitted history the rule would reject or a violation it would allow. For conflicting sources, compare versions and assumptions on the same case. Send unresolved intent to the rule owner. Use disputed claims only to choose where to observe.
4. **Reconcile before dispatch.** Have one reviewer merge equivalent claims while retaining sources. [Group findings by the protection they need](research/2026-12-16-invariant-discovery.md#how-many-assignments-does-a-defect-ledger-imply). Several reports can share one repair. [One report can imply several duties](research/2026-12-16-invariant-discovery.md#which-claims-deserve-separate-checks). Checking that an action never starts early leaves open whether it happens in time.
5. **Assign the missing evidence.** Ask a verifier what the current check would reject. If it already [checks each distinct obligation](methods/adversarial-verification.md#which-checks-can-decide-the-claim) and the case passes, retain it and close that investigation only. Otherwise [give the first gap to its owner](methods/adversarial-verification.md#what-work-does-a-proposed-invariant-create). Prioritize consequential gaps that can recur across assignments.

We adapted [a draft workflow with reported trials](research/2026-12-16-invariant-discovery.md#what-reaches-the-campaign). Its second audit prompt alone establishes no independent approval.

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
- **Keep one owner** for a single repair or a missing observation every proposal needs. If a probe keeps yielding the same answer, identify a [condition the probe never exercised](research/2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer). Add an investigator for a distinct explanation or an independent check.
- **Build the evaluator first** when a serious violation can escape the current comparison. [Challenge the judge](operation.md#protect-the-decision) before letting it select winners.
- **Fund a wave** if independent work can change the decision. [Choose who should write next](methods/parallel-investigation.md#who-should-write-next) and [budget for verification](infrastructure.md#can-we-fund-the-next-wave). If the next result is a finding or a stronger check, [choose the method by that outcome](README.md#choose-by-what-comes-back).

These choices are [Megaswarm's synthesis](research/2026-12-16-swarm-discovery.md).
