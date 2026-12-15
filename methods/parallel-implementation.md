# Parallel implementation

Use several writers when **different changes must survive together** and each owner has a way to make progress without waiting for the others. If the same behavior has several possible implementations and only one should survive, use `methods/competitive-implementation.md`. If the shared decision still determines every edit, resolve it first or parallelize investigation alone.

Choose who distributes work in `coordination.md` under “Choose a topology”. Goempo describes named owners, Anthropic's compiler workers chose their own tasks and Cursor delegated planning by scope. These arrangements can all produce complementary changes.

## Run a wave

Synthesis for adapting these topologies to an existing project.

1. Have the lead name the shared behavior, who can change each interface, and the first combined observation that could disprove compatibility. Settle a prerequisite decision once. Delay dependent writers until they can target an agreed revision. A stack of dependent changes offers little concurrent work.
2. Assign independent slices to separate writers. Give each its adjacent consumers, allowed scope, base, local evidence and handoff target.
3. Return small reviewable changes with the tested revision and unresolved assumptions. Qualify the combination independently. Tempoflare's scripts pair the real host with a toy core in one test and replay the combined core under Node in another. Neither alone establishes deployed behavior.
4. Reassign freed agents to the next independent gaps. Collapse to one owner when everyone is waiting on the same check, shared decisions churn or review cannot keep up. See `operation.md` for interrupted claims and accounting.

A decision owner need not personally merge every patch. Keep the target project's publication rules. TempoLang's December 2 instructions retired its PR queue despite the older README. Its push run at `2bf936ba` still ran checks and 12 of 20 jobs failed. Commonware had protected main and required checks at the December 14 review. These observations establish neither the cause of the failures nor the fastest safe policy for another swarm.

See `research/2026-12-14-git-history.md` §§2, 3 and 5 for policy history, overwritten changes and integration coverage, and `research/2026-12-14-commonware.md` §6 for the protected branch.

### When the base moves

**Preserve both edits.** Compare the writer's original diff with what the patch adds to the current base. Look for a lost fix even after a clean merge. Keep the reproducer. Reuse a review finding if the relevant code and assumptions are unchanged. Test results and timings stay with the tested tree, build and inputs.

**Check the whole batch.** Select checks from all changes since the last accepted revision. A tool that defaults to the last commit can miss earlier writers. Include affected callers and build modes. TempoLang reports that after a rebase two modes linked a required file only for a substitute driver. Checking both with that driver would miss the broken default. Have the verifier run affected checks and required gates on one combined revision. If the base moves again, reassess the diff and check the new combination before accepting it.

**Pause only affected writers.** Let owners handle routine updates where permitted. If writers keep undoing each other's work or the combination changes faster than it can be checked, pause edits to that area. Give one neutral reviewer the patches and expected results to reconcile. Have the common owner settle any design dispute. Resume from the checked combination and reissue only obsolete assignments.

See `research/2026-12-15-concurrent-integration.md` for the repair, how a check can miss an earlier patch and where Cursor intervened.

## Differential execution

**Playbook for a reference-driven build.** Use a trusted implementation to turn the first disagreement into the next assignment. This is our adaptation of Goempo's build and Anthropic's compiler experiment.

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
