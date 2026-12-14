# Parallel implementation

Use several writers when **different changes must survive together** and each owner has a way to make progress without waiting for the others. If the same behavior has several possible implementations and only one should survive, use `methods/competitive-implementation.md`. If the shared decision still determines every edit, resolve it first or parallelize investigation alone.

Choose who distributes work in `coordination.md` under “Choose a topology”. Goempo had named owners, Anthropic's compiler workers claimed ready tasks and Cursor delegated planning by scope. These arrangements can all produce complementary changes.

## Run a wave

Synthesis for adapting these topologies to an existing project.

1. Have the lead name the shared behavior, who can change each interface, and the first combined observation that could disprove compatibility. Settle a prerequisite decision once. Delay dependent writers until they can target an agreed revision. A stack of dependent changes offers little concurrent work.
2. Assign independent slices to separate writers. Give each its adjacent consumers, allowed scope, base, local evidence and handoff target. Send a newly discovered conflict to the common owner. Pause affected slices, resolve once and reissue only the obsolete assignments.
3. Return small reviewable changes with the tested revision and unresolved assumptions. Inspect against the current combined base for stale overwrites. Qualify the combination independently. Tempoflare's toy host test and its combined core replay covered different combinations. Neither alone established the deployed system's behavior.
4. Reassign freed agents to the next independent gaps. Collapse to one owner when everyone is waiting on the same check, shared decisions churn or review cannot keep up. See `operation.md` for interrupted claims and accounting.

A decision owner need not personally merge every patch. Keep the target project's publication rules. TempoLang's December 2 instructions retired its PR queue despite the older README. Push checks still ran and 12 of 20 jobs failed at the sampled head. Commonware instead had protected main and required checks. Neither case establishes the fastest safe policy for another swarm.

See `research/2026-12-14-git-history.md` §§2, 3 and 5 for policy history, overwritten changes and integration coverage, and `research/2026-12-14-commonware.md` §6 for the protected branch.

## Differential execution

When one mismatch hides later ones, change **how work is discovered** before adding workers. You need a trusted reference, comparable inputs and a strict run independent of diagnostic interventions.

1. Replay the same inputs on the candidate and reference. Record the last agreement, first disagreement, differing field and exact versions. That first gap belongs to one owner.
2. **For sequential state**, Goempo's diagnostic survey applied reference state corrections after mismatches to expose later ones. Its marked state directories are refused by the node. **For separable components**, Anthropic compiled most files with GCC and varied which subset the new compiler handled, narrowing failures by substitution. Mixed success qualifies neither a clean replay nor the whole replacement. The compiler still relied on GCC for a specific x86 boot step.
3. Group symptoms by plausible common cause. Send each owner the smallest differing input, reference observation and any interventions. Verify independently before counting distinct fixes.
4. Reproduce the discrepancy, integrate the correction and measure again from uncontaminated state. Advance only on strict agreement across the required scope. Keep unsupported paths explicit. Stop when the agreed milestone holds or no independent investigation remains. Without a safe way past the first gap, stay serial.

Goempo's measured prefix advanced from 3,857 to 3,864 across nine commits. The improvement belongs to the combined revision. See `research/2026-12-14-git-history.md` §4 for the diffs and `research/2026-12-14-repository-evidence.md` under “Goempo turned a disagreement into a handoff” for the worker exchange.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md (Prestate healing survey)

https://www.anthropic.com/research/building-c-compiler (parallelizing the Linux build)

https://github.com/gakonst/goempo/commit/e84bda4f6665b95b429a03365e29e06df286eb12

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/node.go#L105-L115

## Repeating a change at scale

Repeated work multiplies a bad instruction as quickly as a good one. Adapt the wave when many agents will apply the same rule or a single expensive evaluator must serve all of them.

1. **Challenge the common instructions on a sample.** In Anthropic's migration kit trial, two translators took different approaches in separate locations and an inspector compared them. Of 14 material differences, both were wrong on one. Ten rule amendments followed. Use the reference to adjudicate differences before distributing the rule. Treat repeated failures as possible defects in the shared instructions. The kit's three trials are separate from Bun's original run.
2. **Bound shared execution.** Bun's agents interfered with each other's uncommitted changes. The team settled on four worktrees with 16 agents apiece, restricted shared operations and later grouped compiler diagnostics by crate for parallel repairs. See “Implementer, independent reviewers and fixer” in `coordination.md` for the roles within a group. In the kit's third trial a centrally run survey build found two errors, then zero after repair. Workers used diagnostics from one build per round. Protect the shared evaluator from workers and refresh the evidence after each combined round. Discard assignments made obsolete by a shared fix.
3. **Group repeated work for review, retain exceptions.** Microsoft CoreAI's Compose used a persistent session per target with non-overlapping write scopes. On 350 repositories the first iteration grouped 4,036 edit occurrences into 11 groups. Only 285 targets passed both checks, 64 failed corpus tests and one timed out. Expert feedback guided two further iterations. Review common decisions together, then inspect outliers and individual verdicts before acceptance. The reported first-round 4h45 excluded human review, preparation and follow-up. It establishes no saving over one agent.

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L17-L51

https://bun.com/blog/bun-in-rust (False starts and the compiler-error workflow)

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L116-L161

https://arxiv.org/html/2612.06202v1 (Compose §§2, 5.2–6)
