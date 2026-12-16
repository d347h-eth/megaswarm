# Parallel implementation

Use several writers when **different changes must survive together** and each owner can progress independently. If only one implementation should survive, [compare alternatives](competitive-implementation.md#run-a-bounded-comparison). If a shared decision still determines every edit, resolve it first or [parallelize investigation alone](parallel-investigation.md#dispatch-one-pass).

[Choose who distributes work](../coordination.md#choose-a-topology). Goempo describes named owners, Anthropic's compiler workers chose their own tasks and Cursor delegated planning by scope. When an executable reference exposes the next assignments, use [differential execution](#differential-execution). When one rule governs many edits, [divide targets and review the shared rule](#repeating-a-change-at-scale).

## Run a wave

Synthesis for adapting these topologies to an existing project.

1. Have the lead name the shared behavior, who can change each interface and what would disprove compatibility. For each shared prerequisite, choose a check that can run before the batch is complete. If the check needs a consumer, have one owner build the smallest slice that exercises it. Start dependent writers on the exact revision that passed.
2. Assign independent slices to separate writers. Give each its adjacent consumers, allowed scope, base, local evidence and handoff target.
3. Have writers return small changes, the tested revision and unresolved assumptions. The verifier [checks how the changes interact](#when-the-base-moves). Accept the combined revision only when it passes all required checks and has the necessary approvals.
4. [Reassign freed agents to independent gaps](../operation.md#choose-the-next-assignment-from-measurements) only if review can keep up. Keep one owner when everyone waits on the same decision. If the same dependency blocks successive waves, [consider changing the boundary](#should-the-software-change-before-adding-writers).

Let authorized owners integrate routine changes when they can reconcile their own scopes. Where the project requires central approval, give that owner the evidence for each batch and limit simultaneous writers to what the owner can judge. [TempoLang](../research/2026-12-14-git-history.md#which-integration-policy-is-current) required local checks before direct pushes and ran further checks afterward. [Commonware](../research/2026-12-14-commonware.md#6-review-and-measurement-under-frequent-integration) required checks on a protected branch. Neither policy alone establishes a quality advantage.

### Should the software change before adding writers?

Pick two edits that repeatedly block each other. For a single handoff, try a recorded input or give one owner both sides.

**Which paths still connect them?** Trace calls [in both directions](../research/2026-12-16-swarm-architecture.md#which-paths-still-connect-the-writers). Give one owner the first working round trip through a required callback. Before one writer tightens a shared check, collect valid inputs from the other writers and replay them through the change.

**Can the writers check their work separately?** If a live peer blocks testing, let the caller accept a substitute for just the operations it needs. Give both implementations [the same behavioral test with all permitted outcomes](../research/2026-12-16-swarm-architecture.md#can-each-writer-check-their-side). In a disposable build, break the real handoff and require the combined check to catch it. Retire temporary paths when their last caller moves.

**What should change in just one place?** Give one owner [the rule writers keep copying](../research/2026-12-16-swarm-architecture.md#which-rule-should-have-one-owner). Keep the verifier's expectation independent. Let agents [vary a narrower choice](../research/2026-12-16-swarm-architecture.md#how-much-freedom-can-the-checker-give-writers), such as batch order. Require the checker to reject a known unsafe swap. Replay accepted orders through the real caller to catch dependencies hidden from the checker.

**Would removing a dependency help?** If unrelated edits repeatedly trigger a costly build, [try isolating the step they invalidate](../research/2026-12-16-swarm-architecture.md#which-edits-inherit-a-shared-cost). If many writers need extra review because their changes can prevent startup, try deferring one optional feature. Have a verifier induce a failure in that feature and check recovery before asking the project owner to narrow review.

Compare time to local feedback and acceptance on similar assignments, including review and rework. Keep one owner if most edits still require both sides to change together.

### Which rules belong in every assignment?

Tell every affected writer which assumptions peers are building on, why they matter and who can change them. Point each writer to the rules specific to their component. Let them choose the implementation within those limits.

**When is a check worth adding?** A focused review may suffice for a single unusual case. If the same violation can recur across assignments and a cheap check can decide it, run that check before integration. Verify that it loads the agreed rules, covers the batch and blocks acceptance on failure.

**Could the wrong behavior still pass?** If two changes can obey the same rule yet affect a peer differently, have the verifier exercise that peer's code on a case that distinguishes the outcomes. Require the agreed result on the combined revision.

**Who handles a rejection?** Let writers repair their own patches within the rule. If [a proposed fix would widen the rule for peers](../research/2026-12-15-shared-rules.md), have the lead bring the narrowest exception, its reason and the affected assignments to the rule owner for one decision. Update affected instructions and checks, then verify one case under that ruling before [resuming dependent work](#when-the-base-moves).

### When the base moves

Use this check when a result was valid on its original revision. If the original judge, input or build was faulty, [revisit the verdicts themselves](competitive-implementation.md#when-the-evidence-changes) before carrying them forward.

**Who now depends on the old behavior?** Give one writer the transition. Before retiring the old path, [find its consumers again on the combined revision](../research/2026-12-16-architecture-evolution.md#who-started-depending-on-the-old-path). Ask other writers about pending changes. Give each affected owner a case that distinguishes the new behavior from the old fallback. Confirm the selected checks actually ran for those consumers.

Writers can prepare for a [new rule while it only reports violations](../research/2026-12-16-architecture-evolution.md#can-a-peer-rely-on-the-new-check-yet). Before relying on enforcement, have a verifier show that a violation blocks the actual handoff. An [older run](../research/2026-12-16-architecture-evolution.md#can-a-running-experiment-qualify-the-new-interface) can answer a new question if it recorded the necessary evidence. Testing changed behavior requires the new build.

**Identify what the evidence depends on.** Compare what each writer intended to preserve with what the combined patch does. Keep reproducers. Reuse a review finding while its code and assumptions still hold. Test results and timings describe only the tested tree, build and inputs. When two writers make incompatible assumptions, have their common decision owner settle the disputed behavior before they resume affected edits.

**Verify the interaction.** Select checks from all changes since the last accepted revision. A default comparison with the last commit can omit another worker entirely. If one writer supplied a substitute for a dependency another writer changed, exercise the real pair together. When a substitute remains necessary, state which interaction is still unverified. See Tempoflare's [partial integration checks](../research/2026-12-14-git-history.md#5-tempoflare-exercised-several-different-meanings-of-end-to-end).

**When can writers resume?** If a change invalidates a shared assumption, pause only the work that relies on it. A neutral reviewer can reconcile conflicting patches against the agreed behavior. Once the revised prerequisite passes its check, resume affected work on that revision. Reissue only obsolete assignments and recheck earlier results that depended on the old assumption.

If writers can keep working independently, judge one fixed snapshot while they prepare the next. Later edits need their own assessment before acceptance. Collapse to one writer if coordinated edits keep costing more than the independent work saves.

See [the integration study](../research/2026-12-15-concurrent-integration.md) for evidence on lost edits, checks that miss a writer and the difference between reviewing every merge and intervening on exceptions.

### Can two optimizations land together?

Ask each writer which wait should disappear, where the work moves and which other change could remove the same cost. Have one verifier compare the combined result against the unchanged incumbent under the same workload and [effective resource limits](../research/2026-12-16-system-wide-optimization.md#which-resource-limit-did-the-writers-share). If the choice includes shipping just one change, [test each separately on that base](../research/2026-12-16-system-wide-optimization.md#can-a-change-help-in-isolation-and-hurt-in-combination).

Keep the original build. Even a [disabled feature can add overhead](../research/2026-12-16-system-wide-optimization.md#is-the-disabled-build-a-valid-baseline). Check what work arrived and finished in each phase. If [one stalled producer leaves workers idle](../research/2026-12-16-system-wide-optimization.md#who-gets-the-displaced-wait), give one investigator the shared delay. Redirect the next writer to the wait that survives integration.

## Differential execution

**Playbook for a reference-driven build.** Use a trusted implementation to turn the first disagreement into the next assignment. This is our adaptation of Goempo's build and Anthropic's compiler experiment.

If the next request depends on a retry racing a reply, [choose where to control the order](deterministic-simulation.md#what-should-the-first-writer-build) before dividing the failures among writers.

**What can differential fuzzing compare?** Have a verifier [qualify the comparison](adversarial-verification.md#which-checks-can-decide-the-claim). Did both harnesses reach the same decision point from equivalent inputs and starting state? Did both [expose the disputed effect](../research/2026-12-16-differential-fuzzing.md#which-observations-overlap)? Give shared setup or translation failures to one owner before distributing mismatches.

**Who supplied the decisive input?** Let an explorer [borrow a valid argument from the reference](../research/dst/tempolang.md#dst-40--reference-supplied-inputs-in-live-simulation) to reach a later decision. If the candidate must choose that argument, have the verifier exercise its actual caller and record the choice before any substitution.

**Could both paths agree on the same mistake?** If writers change a rule both versions consume, have the verifier [derive an expected effect independently](../research/dst/tempolang.md#what-if-both-paths-agree). Check the affected state even when both calls report success.

1. **Set the first milestone.** The lead pins the reference, inputs, required observations and allowed exceptions. Give an independent evaluator control of the comparison and reserve time for a clean replay. If the replacement cannot run yet, assign owners only where reference inputs and outputs already let them demonstrate a slice. Give the first missing shared boundary to one writer.
2. **Establish strict progress.** Run both versions from equivalent starting state. Record the last agreement, first disagreement, differing field and both revisions. Give that first gap to its component owner. Keep the failing run intact.
3. **Look past the blocker.** On a separate diagnostic copy, the evaluator can restore reference state after a mismatch or substitute known-good components to isolate other failures. Record every intervention and exclude these runs from acceptance. If the reference cannot supply the relevant state, leave one writer on the blocker.
4. **Dispatch only independent repairs.** Give each owner the smallest failing input, its origin and the expected observation. A downstream failure on an already divergent input may disappear with the upstream fix. Require a failure from equivalent input before assigning a separate correction. Group repeated symptoms by likely cause. Ask each writer for a small patch, the same observation before and after the fix, and any request for another owner.
5. **Integrate and reassign.** The lead combines compatible fixes. The evaluator replays the combined revision from clean state without substitutions. If earlier agreement regresses, isolate the conflicting changes first. Otherwise retire obsolete findings and send the new first mismatch to its owner. If the parts pass separately but fail together, give one owner the smallest failing combination.
6. **Close on the strict result.** Advance to the next milestone only when required observations agree. At the budget limit, return the last verified revision and scope, first unresolved mismatch and any unsupported paths. Keep later diagnostic findings available as leads.

**What the teams demonstrated.** Goempo reports applying reference corrections in a survey. Its node refuses directories marked by that mode. Its progress log identifies token creation at 3,858 as the next gap after agreement through 3,857. Agreement reached 3,864 nine commits later, including both precompile and executor changes. Credit the combined revision. See `research/2026-12-14-git-history.md` §4 and `research/2026-12-14-repository-evidence.md` under “Goempo turned a disagreement into a handoff”.

Anthropic varied which files the new compiler handled while GCC compiled the rest. Some pairs failed together despite passing separately. A specific x86 boot step still relied on GCC.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md (Prestate healing survey)

https://www.anthropic.com/research/building-c-compiler (parallelizing the Linux build)

https://github.com/gakonst/goempo/commit/e84bda4f6665b95b429a03365e29e06df286eb12

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/node.go#L105-L115

## Repeating a change at scale

**Playbook for repeated transformations.** Use this when one rule can guide many independently reviewable changes. A wrong instruction can propagate through the entire batch. We combine Bun's division of labor with separate lessons from Anthropic's migration kit and Microsoft CoreAI's Compose study.

1. **Challenge the rule before distributing it.** The lead identifies the targets, dependencies, behavior to preserve and who decides exceptions. Pick a typical case and a likely exception. Give one agent the proposed instructions and another the same original behavior to reproduce independently. Have an inspector adjudicate disagreements against the reference and check for shared mistakes. Resolve ambiguity with the owner. Repeat the sample under the revised rule before expanding.
2. **Release a bounded batch.** Give each implementer a disjoint set of ready targets, the same rule revision and the accepted prerequisite changes. Isolate writes and reserve shared operations for the lead. Limit the batch to what reviewers and the common evaluator can finish. Require a patch or reason for no change against each target, with any exceptions called out.
3. **Separate proposal, challenge and repair.** Give reviewers the original behavior, rules and proposed diff without the implementer's defense. Ask for a specific discrepancy and its witness. One fixer applies confirmed local corrections. If a finding challenges the shared rule, pause affected work, resolve it once and identify every earlier target that needs rechecking. Unaffected groups can continue.
4. **Turn combined failures into assignments.** The lead integrates the batch and obtains independent diagnostics on that exact revision. Group failures by common cause. Send one shared defect to one owner and distinct local failures to their respective fixers. Refresh the diagnostics after integration and discard superseded assignments.
5. **Decide what remains.** Group repeated edits for human review but retain a verdict for every target. Inspect outliers and account for unchanged targets. Reopen failed or invalidated work with the relevant feedback. Timeouts and missing reports stay unresolved. Release dependent work only after its prerequisites pass. Finish when the combined checks and required approvals cover the agreed scope. At cutoff return the accepted revision, outstanding targets and blocking decisions.

**Evidence and limits.** The kit's first trial reported 14 material differences between translators, one on which both were wrong, and ten rule amendments. Bun reports interference between workers, then four worktrees with 16 agents apiece and restrictions on shared operations. For parallel repairs, workers used diagnostics saved by crate and grouped by file. See “Implementer, independent reviewers and fixer” in `coordination.md`. The kit separately prescribes one survey build per round. A human ran the builds in its third trial, reporting two errors and then zero after repair.

Compose gives each target a persistent session within an iteration and parallelizes disjoint writes. The first iteration across 350 repositories grouped 4,036 edit occurrences into 11 groups. Only 285 targets passed both checks, 64 failed corpus tests and one timed out. Expert feedback guided two further iterations. The reported first 4 hours 45 minutes included 1 hour 55 minutes of automated review but excluded preparation, human review and follow-up. No solo comparison was reported.

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L17-L51

https://bun.com/blog/bun-in-rust (False starts and the compiler-error workflow)

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L116-L161

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/prompts/05-survey-build.md#L12-L31

https://arxiv.org/html/2612.06202v1 (Compose §§2, 5.2–6)
