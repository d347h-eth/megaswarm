# Parallel investigation and review

Split the investigation when agents can **change the same decision with independent evidence**. One lead adjudicates. If each probe depends on the last answer, keep one investigator. This playbook is Megaswarm's synthesis.

## Dispatch one pass

1. **Define the decision.** For a black-box reference, divide the observable behaviors. For a [proposed redesign](../research/2026-12-16-campaign-leadership.md#what-reached-the-next-swarm), one reader might check the reference, another compare viable designs under the project's constraints and a third trace which callers each must serve. For a disputed result, separate reconstructing the run from challenging the judge. Omit roles that cannot return distinct evidence.
2. **Fix the scope.** Give each reader a separate session, the same revision, the relevant workload and a budget. [Choose what they can see](../coordination.md#what-each-agent-sees). Keep writes with one owner during investigation.
3. **Require a witness.** Ask for the claim, exact source or observation, strongest counterexample, remaining uncertainty and the next test that would distinguish explanations. Have the lead check decisive evidence, group duplicates by cause and preserve dissent.
4. **Account for every question.** Keep usable results if a worker fails. [Recover a missing answer](../operation.md#claims-interruptions-and-recovery) only if it matters and budget remains. If answers conflict, compare assumptions and commission one test that distinguishes them. A vote cannot resolve missing evidence.

## Who should write next?

Decide how many writers the evidence justifies. Hand over the tested revision, the behavior that must survive, the smallest case that distinguishes the options and the name of the verifier.

- **No writer yet.** Return missing intent to its owner. If the evidence depends on an unobserved event, [verify that the setup reached it](adversarial-verification.md#did-the-agent-produce-the-intended-state). Stop if no affordable probe could change the decision.
- **One writer.** One repair addresses the findings or the verifier can [judge only one alternative](../coordination.md#when-the-evaluator-determines-the-split). Keep an independent check.
- **Competing writers.** Only one design should survive, but a cheaper probe cannot distinguish the options. [Commission isolated prototypes](competitive-implementation.md#when-do-rival-designs-need-separate-writers) against a common outcome.
- **Complementary writers.** Several changes must work together. [Split implementation](parallel-implementation.md#run-a-wave) when each owner can demonstrate a contribution and the verifier can test their interaction.

If several proposals need the same prerequisite, give it one owner. Let others continue only where their findings will remain useful whichever option wins.

## Discovery and validation need different context

**Discovery.** Give readers the original evidence and shared rules. Leave proposed solutions out of an open investigation. For an independent review, share the change without the author's defense or peer conclusions.

**Validation.** Once a reviewer names a defect, give a fresh reader the precise claim to challenge. Ask which changed lines and which execution support it. Check the tree actually tested. A commit subject can describe a different change. [Compare the review accounts and implementation evidence](../research/2026-12-16-swarm-topologies.md#independent-review-and-validation).

## What supports this division?

In a [planning experiment](../research/2026-12-16-swarm-topologies.md#how-much-work-should-readers-take-on), delegating only planning achieved similar mean reward at about half the cost of allowing delegation throughout. Both setups used teams. This supports trying parallel investigation with one writer when the reference hides important behavior. It establishes no general worker count or benefit over solo work.

Judge the pass by [which decisions the independent findings changed](../operation.md#spending-rises-while-accepted-progress-stalls). If readers only repeat each other's findings, stop adding reviewers.
