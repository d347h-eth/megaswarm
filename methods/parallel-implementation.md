# Parallel implementation

Use several writers when **different changes must survive together** and each owner has a way to make progress without waiting for the others. If the same behavior has several possible implementations and only one should survive, use `methods/competitive-implementation.md`. If the shared decision still determines every edit, resolve it first or parallelize investigation alone.

Choose who distributes work in `coordination.md` under “Choose a topology”. Goempo describes named owners, Anthropic's compiler workers chose their own tasks and Cursor delegated planning by scope. These arrangements can all produce complementary changes.

## Run a wave

Synthesis for adapting these topologies to an existing project.

1. Have the lead name the shared behavior, who can change each interface, and the first combined observation that could disprove compatibility. Settle a prerequisite decision once. Delay dependent writers until they can target an agreed revision. A stack of dependent changes offers little concurrent work.
2. Assign independent slices to separate writers. Give each its adjacent consumers, allowed scope, base, local evidence and handoff target. Send a newly discovered conflict to the common owner. Pause affected slices, resolve once and reissue only the obsolete assignments.
3. Return small reviewable changes with the tested revision and unresolved assumptions. Inspect against the current combined base for stale overwrites. Qualify the combination independently. Tempoflare's scripts pair the real host with a toy core in one test and replay the combined core under Node in another. Neither alone establishes deployed behavior.
4. Reassign freed agents to the next independent gaps. Collapse to one owner when everyone is waiting on the same check, shared decisions churn or review cannot keep up. See `operation.md` for interrupted claims and accounting.

A decision owner need not personally merge every patch. Keep the target project's publication rules. TempoLang's December 2 instructions retired its PR queue despite the older README. Its push run at `2bf936ba` still ran checks and 12 of 20 jobs failed. Commonware had protected main and required checks at the December 14 review. These observations establish neither the cause of the failures nor the fastest safe policy for another swarm.

See `research/2026-12-14-git-history.md` §§2, 3 and 5 for policy history, overwritten changes and integration coverage, and `research/2026-12-14-commonware.md` §6 for the protected branch.

## Differential execution

When one mismatch hides later ones, change **how work is discovered** before adding workers. You need a trusted reference, comparable inputs and a strict run independent of diagnostic interventions.

1. Replay the same inputs on the candidate and reference. Record the last agreement, first disagreement, differing field and exact versions. That first gap belongs to one owner.
2. **For sequential state**, Goempo reports applying reference corrections after mismatches to expose later ones. The node refuses directories marked by that diagnostic mode. **For separable components**, Anthropic reports compiling most files with GCC and varying which subset the new compiler handled. Some pairs failed together despite passing separately. Mixed success cannot qualify the whole replacement. A specific x86 boot step still relied on GCC.
3. Group symptoms by plausible common cause. Send each owner the smallest differing input, reference observation and any interventions. Verify independently before counting distinct fixes.
4. Reproduce the discrepancy, integrate the correction and measure again from uncontaminated state. Advance only on strict agreement across the required scope. Keep unsupported paths explicit. Stop when the agreed milestone holds or no independent investigation remains. Without a safe way past the first gap, stay serial.

Goempo's log reports a matching prefix of 3,857 at `2529d0d` and 3,864 at `6ebe692`. Nine commits separate the measured revisions, including both precompile and executor changes. Credit the combined revision. See `research/2026-12-14-git-history.md` §4 for the diffs and `research/2026-12-14-repository-evidence.md` under “Goempo turned a disagreement into a handoff” for the worker exchange.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md (Prestate healing survey)

https://www.anthropic.com/research/building-c-compiler (parallelizing the Linux build)

https://github.com/gakonst/goempo/commit/e84bda4f6665b95b429a03365e29e06df286eb12

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/node.go#L105-L115

## Repeating a change at scale

Repeated work can multiply a bad instruction. The following advice draws on separate reports from Anthropic's migration kit trials, Bun's port and Microsoft CoreAI's Compose study.

1. **Challenge the common instructions on a sample.** In the kit's first trial two translators took different approaches and an inspector compared them. Of 14 material differences, both were wrong on one. Ten rule amendments followed. Use the reference to adjudicate differences before distributing the rule.
2. **Bound shared execution.** Bun reports interference between workers, then four worktrees with 16 agents apiece and restrictions on shared operations. For parallel repairs, workers used diagnostics saved by crate and grouped by file. See “Implementer, independent reviewers and fixer” in `coordination.md`. The kit separately prescribes one survey build per round. In its third trial a human ran the builds, with two errors reported and then zero after repair. Refresh evidence after each round and retire obsolete assignments.
3. **Group repeated work for review, retain exceptions.** Compose gives each target a persistent session within an iteration and parallelizes disjoint writes. The first iteration across 350 repositories grouped 4,036 edit occurrences into 11 groups. Only 285 targets passed both checks, 64 failed corpus tests and one timed out. Expert feedback guided two further iterations. Inspect outliers and individual verdicts before acceptance. The reported first 4 hours 45 minutes included 1 hour 55 minutes of automated review but excluded preparation, human review and follow-up. No solo comparison was reported.

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L17-L51

https://bun.com/blog/bun-in-rust (False starts and the compiler-error workflow)

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L116-L161

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/prompts/05-survey-build.md#L12-L31

https://arxiv.org/html/2612.06202v1 (Compose §§2, 5.2–6)
