# Parallel implementation

Use several writers when **the changes must work together** and each owner can demonstrate progress independently. If only one design should survive, [compare alternatives](competitive-implementation.md#run-a-bounded-comparison). If a shared decision controls every edit, [investigate it first](parallel-investigation.md#dispatch-one-pass).

[Choose who distributes work](../coordination.md#choose-a-topology). Use [differential execution](#differential-execution) when a reference can generate new assignments. For [one rule applied to many targets](#repeating-a-change-at-scale), challenge the rule before distributing it.

## Run a wave

Megaswarm's synthesis of [how teams divided ownership](../research/2026-12-16-swarm-topologies.md).

1. **Check the prerequisite.** The lead identifies [what each writer can rely on](#which-rules-belong-in-every-assignment), who may change it and what would disprove compatibility. If the check needs a consumer, give one owner the first working round trip. Start dependent writers on the revision that passed.
2. **Divide ownership.** Give each writer its allowed edits, base revision, affected callers and the evidence the next worker needs. [Check which rules reach the writer and reviewer](../coordination.md#which-implementation-rules-reach-each-role). Name the interaction only the combined revision can establish.
3. **Reconcile the patches.** Ask for small changes, the tested revision and unresolved assumptions. If [two writers solved the same problem](#did-two-writers-take-on-the-same-behavior), settle which paths to keep and who owns each before final verification.
4. **Check the whole change.** Have a verifier [exercise the interactions](#when-the-base-moves) and, for optimizations, [measure the combined effect](#can-two-optimizations-land-together). For removals, [check which work actually disappeared](../operation.md#did-the-simplification-remove-work). Require all mandatory checks and approvals on the combined revision.
5. **Reassign from the result.** [Fill independent gaps](../operation.md#choose-the-next-assignment-from-measurements) only as fast as review allows. Give one owner a shared failure. If the same dependency stalls successive waves, decide whether to [change ownership](../coordination.md#change-ownership-or-challenge-the-architecture) or [change the software](#should-the-software-change-before-adding-writers).

Use the project's integration policy. Where authorized, let owners combine routine edits and [send conflicts to a reconciler](../research/2026-12-15-concurrent-integration.md#when-to-intervene). If approval is centralized, size the wave for that reviewer. [Local checks before publication](../research/2026-12-14-git-history.md#which-integration-policy-is-current) and [required checks on a protected branch](../research/2026-12-14-commonware.md#6-review-and-measurement-under-frequent-integration) both have precedents. Neither policy alone establishes a quality advantage.

### Should the software change before adding writers?

Pick two edits that repeatedly block each other. For a single handoff, try a recorded input or give one writer both sides.

- **A hidden dependency.** Check which implementation each worker exercised. A [local test can take a fallback](../research/2026-12-16-swarm-architecture.md#can-each-writer-check-their-side) while the intended caller selects a different path. Require the verifier to exercise the actual handoff.
- **A peer that cannot run yet.** Substitute only the operations the caller needs. Give both implementations [the same behavioral test with all permitted outcomes](../research/2026-12-16-swarm-architecture.md#can-each-writer-check-their-side). In a disposable build, break the real handoff and require the combined check to catch it.
- **A rule every writer copies.** [Consolidate ownership](../research/2026-12-16-swarm-architecture.md#which-rule-should-have-one-owner) and keep the verifier's expectation independent. Before allowing agents to change batch order, show that the checker rejects an unsafe swap and exercise accepted orders through the real caller. [TempoLang’s proposed schedule syntax](../research/2026-12-16-swarm-architecture.md#how-much-freedom-can-the-checker-give-writers) could not compile at the reviewed revision. Its tests cover narrower claims about individual operations.
- **One change delays unrelated writers.** [Isolate the expensive step](../research/2026-12-16-swarm-architecture.md#which-edits-inherit-a-shared-cost) they keep invalidating. If startup risk forces broad review, try deferring one optional feature. Demonstrate recovery from its failure before asking the owner to narrow review.

Consider [removing the dependency](../discovery.md#would-removing-a-mechanism-help) if its only job is to keep duplicate state in sync. Compare time to local feedback and acceptance, including review and rework. Keep one owner when most edits still require both sides to change together.

### Which rules belong in every assignment?

**We recommend [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/docs/TIGER_STYLE.md) as a baseline for shared implementation rules in systems software.** [Goempo’s lead prepared the rules and checker before assigning packages](../research/2026-12-17-tigerstyle-adaptation.md). That account leaves TigerStyle’s effect on productivity unmeasured. Decide what each side of a handoff and every competing implementation must guarantee.

Adapt the principles to the project's language, runtime, architecture and failure modes. Compare [Nanocode's Rust guide](https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/TIGER_STYLE.md) with the [agent instructions for its TypeScript, Swift and C bindings](../research/2026-12-17-tigerstyle-adaptation.md#which-rules-cross-language-boundaries). Writers can agree on interface behavior while following different local rules. Nanocode restricts locks in Rust and permits them for shared tables in Swift.

**What can each writer choose?** Ask the rule owner which departures would disqualify an otherwise acceptable patch. For each mandatory rule, specify how to verify it. Label preferences so reviewers can accept alternatives. [Goempo's growing stack and Tempoflare's preallocated buffers](../research/2026-12-17-tigerstyle-adaptation.md#can-a-writer-replace-fixed-storage-with-bounded-growth) can both respect a size limit. If allocation after startup is also forbidden, check that separately. [Test a proposed speedup](../research/2026-12-17-tigerstyle-adaptation.md#when-should-a-proposal-stay-experimental) before requiring it across the swarm.

**What does a score decide?** [Uphill's TigerStyle pack](https://github.com/wevm/uphill/tree/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/packs/tigerstyle) recognizes Rust, Zig, Go, Swift, C and TypeScript. [Its integer width check covers only Rust and Zig](../research/2026-12-17-tigerstyle-adaptation.md#which-rules-cross-language-boundaries). Verify which rules actually ran on each writer’s changes. Use measurements to [direct investigation](../operation.md#choose-the-next-assignment-from-measurements). If a target is mandatory, [check what blocks acceptance](../operation.md#protect-the-decision) when it is missed.

**What can a peer rely on?** Give adjacent owners a case they might judge differently. Ask where a limit takes effect and what the caller sees next. A [queue warning](../research/2026-12-17-tigerstyle-adaptation.md#can-another-writer-rely-on-the-stated-limit) can leave the sender free to continue. Settle disagreements before dispatch. Exercise the last allowed case and the next attempt through the actual handoff.

**What may workers reuse?** A [test dependency](../research/2026-12-17-tigerstyle-adaptation.md#should-the-lead-commission-a-dependency-rewrite) may be forbidden in production. An approved [fallback](../research/2026-12-17-tigerstyle-adaptation.md#can-a-fallback-satisfy-a-rewrite) can unblock peers while the replacement remains unfinished. Ask the verifier which implementation produced the result before closing the writer's assignment.

**What goes in the brief?** Tell affected writers and reviewers where the rule applies, why and who can change it. [Check that both roles apply the same rule](../coordination.md#which-implementation-rules-reach-each-role) while keeping their [judgments independent](../coordination.md#what-each-agent-sees).

**Who handles a rejection?** Writers correct local errors. For [a change to the shared rule](../research/2026-12-15-shared-rules.md), propose the narrowest exception to its owner. Explain why and which assignments depend on it. [Investigate recurring rejections](../operation.md#reviewers-keep-finding-the-same-mistake) before [resuming dependent work](#when-the-base-moves).

### When the base moves

A result can remain valid for an older revision. If its original inputs, build or judge were faulty, [revisit the verdict itself](competitive-implementation.md#when-the-evidence-changes).

1. **Find consumers again.** Put one writer in charge of retiring the old path. [Identify its consumers on the combined revision](../research/2026-12-16-architecture-evolution.md#who-started-depending-on-the-old-path) and ask peers about pending additions. Give each affected writer a case that distinguishes the new behavior from the old fallback. Confirm the selected checks ran for every affected consumer.
2. **Separate preparation from reliance.** Writers can prepare against [a check that only reports violations](../research/2026-12-16-architecture-evolution.md#can-a-peer-rely-on-the-new-check-yet). Before retiring an existing safeguard, show that a violation blocks the actual handoff. Keep dependent edits on hold if writers disagree about the rule. Send the dispute to their common decision owner.
3. **Identify what carries forward.** Keep a review finding while its code and assumptions hold. An [older run](../research/2026-12-16-architecture-evolution.md#can-a-running-experiment-qualify-the-new-interface) can answer a new question about the same execution if the observations cover it. New behavior requires a new build. Preserve reproducers.
4. **Verify the interaction.** Check all changes since the last accepted revision. Looking only at the latest commit [can omit a writer](../research/2026-12-15-concurrent-integration.md#how-a-check-can-miss-the-first-writer). Replace substitutes with real peers and test the pair. Name any [interaction still unverified](../research/2026-12-14-git-history.md#5-tempoflare-exercised-several-different-meanings-of-end-to-end).

Let independent writers prepare the next batch while a verifier judges a fixed snapshot. Once the shared prerequisite passes, resume affected work on that revision, replace obsolete assignments and recheck dependent results. Later edits need their own assessment.

### Can two optimizations land together?

Ask each writer **which wait or cost will disappear, where the work goes and which other proposal could change that prediction**. If [a peer already removed the work](../research/2026-12-16-system-wide-optimization.md#did-a-peer-already-remove-the-work), confirm what remains before continuing. TempoLang [withdrew the early measurements](../research/2026-12-16-campaign-invalidation.md#what-tempolang-withdrew). They suggest interactions to retest and cannot rank the changes.

- **Keep the original build.** A [disabled feature can add overhead](../research/2026-12-16-system-wide-optimization.md#is-the-disabled-build-a-valid-baseline). Have an independent verifier compare the integrated build with the unchanged incumbent on the same workload and [effective resource limits](../research/2026-12-16-system-wide-optimization.md#which-resource-limit-did-the-writers-share). Verify the active paths, delivered results and preserved guarantees.
- **Test the interaction.** If either change could ship alone, [compare each separately on that base](../research/2026-12-16-system-wide-optimization.md#can-a-change-help-in-isolation-and-hurt-in-combination) as well. Check whether a gain during startup becomes a loss under sustained load. If only the combination can ship, use separate runs when they could explain a failure or redirect work.
- **Check where the delay went.** Compare work arriving and finishing in each affected phase. A producer that stalls can [leave downstream processes idle](../research/2026-12-16-system-wide-optimization.md#who-gets-the-displaced-wait). Have one investigator trace the shared delay. [Redirect the next assignment](../operation.md#choose-the-next-assignment-from-measurements) to the constraint that survives integration.

### Did two writers take on the same behavior?

Ask which implementation the next worker should extend. Check the active callers on the combined revision. A [path retained for verification](../research/2026-12-16-architecture-evolution.md#who-started-depending-on-the-old-path) may have consumers that the first inventory missed.

- **Two implementations.** Give one writer responsibility for the chosen path. Preserve counterexamples from discarded work. Keep another implementation if a caller still needs it, a verifier [uses it as a reference](../research/2026-12-16-architecture-evolution.md#who-started-depending-on-the-old-path) or it merits a [bounded comparison](competitive-implementation.md#run-a-bounded-comparison). Otherwise leave it out and verify the exact artifact that remains.
- **Several workarounds.** Assign the disputed rule to one owner. Ask each peer for the input that justified its exception. If a temporary adapter survives the wave, name who will retry that input when the shared implementation changes. [Retire the adapter](../research/2026-12-17-architectural-drift.md#when-can-a-temporary-boundary-go) once its caller passes directly. Keep differences the callers still require.
- **A proposed abstraction.** Ask which repeated handoff or duplicate change it would eliminate. Defer it if the benefit depends on a hypothetical caller. If sharing changes [what a peer builds or observes](../research/2026-12-17-architectural-drift.md#what-follows-the-code-into-a-shared-dependency), have that peer repeat a decisive check. Keep the paths separate if sharing would hide a failure or invalidate a measurement.

## Differential execution

Use a trusted implementation to turn the first disagreement into the next assignment. This playbook adapts [Goempo's reference corrections](../research/2026-12-16-swarm-topologies.md#designated-owners-and-direct-requests) and [Anthropic's compiler experiment](../research/2026-12-16-swarm-topologies.md#claims-and-duplicate-work). Goempo’s [progress record spans successive binaries](../research/2026-12-17-swarm-reorganization.md#how-many-repairs-do-the-findings-justify). The final single-build replay below is our acceptance rule.

1. **Set the milestone.** Pin the reference, inputs, required effects and allowed exceptions. Give an independent evaluator the comparison and budget for a clean replay. Until the replacement runs, distribute only parts that reference inputs and outputs can qualify independently.
2. **Find the first divergence.** From equivalent state, record the last agreement, first differing field and both revisions. Give the gap to its component owner. Keep the failing run intact.
3. **Look past the blocker.** On a diagnostic copy, restore reference state after a mismatch or substitute known-good components. Record every intervention. Exclude these runs from acceptance. If no equivalent input exists, leave one writer on the blocker.
4. **Assign independent repairs.** A downstream failure on divergent input may disappear with the upstream fix. Require reproduction on equivalent input before splitting repairs. Give each owner the smallest failing input, its origin and the expected observation. Request a patch, before and after evidence and any request for another owner.
5. **Integrate and reassign.** Replay the combined revision from clean state without substitutions. If agreement regresses, isolate the smallest failing combination and give it to one owner. Otherwise retire obsolete findings and route the next divergence.
6. **Close on the strict result.** Advance only when required observations agree. At cutoff, report the last verified revision and scope, first unresolved mismatch and unsupported paths. Keep later diagnostic findings as leads.

**Can both implementations agree for the wrong reason?** For generated inputs, [check equivalent starting conditions](adversarial-verification.md#which-checks-can-decide-the-claim) and confirm both paths [expose the disputed effect](../research/2026-12-16-differential-fuzzing.md#which-observations-overlap). If they share a rule, [derive its effect independently](../research/dst/tempolang.md#what-if-both-paths-agree). Give shared translation or setup failures to one owner.

**Who chose the input?** An explorer can [borrow a valid argument](../research/dst/tempolang.md#dst-40--reference-supplied-inputs-in-live-simulation) to reach a later decision. To judge the caller, record its actual choice before substitution. If it depends on a retry racing a reply, [control that order](deterministic-simulation.md#what-should-the-first-writer-build).

## Repeating a change at scale

Use this when one rule can guide many independently reviewable changes. A bad instruction can spread across the whole batch. This playbook combines [three teams' experiences](../research/2026-12-16-swarm-topologies.md#when-one-instruction-affects-many-writers).

1. **Challenge the rule.** Identify targets, dependencies, preserved behavior and the owner of exceptions. Pick a typical case and a likely exception. Give one agent the proposed instructions and another the original behavior to reproduce independently. Check both against the reference. Resolve ambiguity and retest the revised rule before expanding.
2. **Release a bounded batch.** Assign disjoint ready targets on the same rule revision and accepted prerequisites. Isolate writes and reserve shared operations for one owner. Limit the batch to what reviewers and the evaluator can finish. Require a patch or a reason for leaving each target unchanged.
3. **Separate review and repair.** Give [independent reviewers](../coordination.md#implementer-independent-reviewers-and-fixer) the original behavior, rules and proposed diff without the writer's defense. Require a specific discrepancy and witness. One fixer applies confirmed local corrections. [Resolve a faulty shared rule](../operation.md#reviewers-keep-finding-the-same-mistake) before commissioning more repairs.
4. **Refresh assignments after integration.** Obtain independent diagnostics on the combined revision. Give one owner each shared defect and send distinct local failures to their fixers. Drop superseded tasks after rechecking.
5. **Account for exceptions.** Group repeated edits for human review while retaining a verdict per target. Inspect outliers and unchanged targets. Timeouts and missing reports remain unresolved. Release dependent work only after prerequisites pass. At cutoff return the accepted revision, open targets and blocking decisions.
