# Parallel implementation

Use several writers when **different changes must survive together** and each owner has a way to make progress without waiting for the others. If the same behavior has several possible implementations and only one should survive, use `methods/competitive-implementation.md`. If the shared decision still determines every edit, resolve it first or parallelize investigation alone.

## Choose how agents get work

**Known boundaries → lead and owners.** Goempo's lead established the milestones and checks, gave workers disjoint packages and reassigned them as capabilities came online. Agents worked in separate checkouts, shared large inputs and sent interface requests directly to the responsible worker. Shared files were exceptions requiring reconciliation. Workers integrated small verified changes into a local shared origin. Only the lead published externally.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

**Many independent failures → workers claim their own tasks.** Anthropic's compiler agents chose work without a central allocator, claimed individual tasks through files synchronized by Git and merged other workers' changes. This worked when there were many failing tests. Sixteen agents converged on the same Linux build failure once it became the only obstacle. The nearly 2,000 sessions and just under $20,000 reported for the project give scale, without a solo control.

https://www.anthropic.com/research/building-c-compiler

**Two names can hide one task.** At `5dd334b2`, two claim files describe the same ARM Q-register encoding defect. A fix landed at `feb149df` and `0d17ad8a` removed one claim as already solved by another agent. Another commit removed three stale claims. Group pending work by failing witness and owner before dispatch, then recheck the shared revision before finishing. Even a perfect lock on a filename misses this overlap.

https://github.com/anthropics/claudes-c-compiler/tree/5dd334b2216202b63a006ee8b10fc867a2ce01a6/current_tasks

https://github.com/anthropics/claudes-c-compiler/commit/feb149dfab4e4dd45ea5aff102f14ac2c2b75e4f

https://github.com/anthropics/claudes-c-compiler/commit/0d17ad8ac110ef7da801e096deb77a87ecc700a1

https://github.com/anthropics/claudes-c-compiler/commit/002201a46270d25e40c6fe0d6a5df44e693c14cf

**A growing task tree overwhelms one planner → recursive planners and workers.** Cursor subdivided planning by scope. Workers got narrow tasks, a private copy and one handoff back to the requesting planner. Planners absorbed findings and replanned against the new tree. Keep shared design decisions at the planner common to both branches. Workers in disjoint files can still invent incompatible concepts. Cursor used shared decision documents and reconciliation for disagreements between planners.

- Their earlier single shared coordination file stalled on locks. Replacing the lock still left work without a clear owner. An overloaded executor later stopped delegating or declared victory too soon. A dedicated integrator also became a bottleneck at hundreds of workers. These are distinct iterations of the design.
- In Cursor's SQLite experiment an old Grok run accumulated over 70,000 merge conflicts before being paused early. The replacement saw under 1,000 over four hours. Multiple mechanisms changed together. The withheld query suite measures a subset of compatibility. The comparison isolates neither a single mechanism nor a benefit over one agent.

https://cursor.com/blog/scaling-agents

https://cursor.com/blog/self-driving-codebases

https://cursor.com/blog/agent-swarm-model-economics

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
3. Group symptoms by plausible common cause. Send each owner the smallest differing input, reference observation and any interventions. Goempo reported eight mismatching blocks in just two unimplemented precompiles. Verify independently before counting distinct fixes.
4. Reproduce the discrepancy, integrate the correction and measure again from uncontaminated state. Advance only on strict agreement across the required scope. Keep unsupported paths explicit. Stop when the agreed milestone holds or no independent investigation remains. Without a safe way past the first gap, stay serial.

Goempo's measured prefix advanced from 3,857 to 3,864 across nine commits. The improvement belongs to the combined revision. See `research/2026-12-14-git-history.md` §4 for the diffs and `research/2026-12-14-repository-evidence.md` under “Goempo turned a disagreement into a handoff” for the worker exchange.

https://github.com/gakonst/goempo/commit/e84bda4f6665b95b429a03365e29e06df286eb12

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/node.go#L105-L115

## Repeating a change at scale

Repeated work multiplies a bad instruction as quickly as a good one. Adapt the wave when many agents will apply the same rule or a single expensive evaluator must serve all of them.

1. **Challenge the common instructions on a sample.** In Anthropic's migration kit trial, two translators took different approaches in separate locations and an inspector compared them. Of 14 material differences, both were wrong on one. Ten rule amendments followed. Use the reference to adjudicate differences before distributing the rule. Treat repeated failures as possible defects in the shared instructions. The kit's three trials are separate from Bun's original run.
2. **Bound shared execution.** Bun's agents interfered with each other's uncommitted changes. The team settled on four worktrees with 16 agents apiece, restricted shared operations and later grouped compiler diagnostics by crate for parallel repairs. Each group had a fixer, two adversarial reviewers and an agent applying feedback. In the kit's third trial a centrally run survey build found two errors, then zero after repair. Workers used diagnostics from one build per round. Protect the shared evaluator from workers and refresh the evidence after each combined round. Discard assignments made obsolete by a shared fix.
3. **Group repeated work for review, retain exceptions.** Microsoft CoreAI's Compose used a persistent session per target with non-overlapping write scopes. On 350 repositories the first iteration grouped 4,036 edit occurrences into 11 groups. Only 285 targets passed both checks, 64 failed corpus tests and one timed out. Expert feedback guided two further iterations. Review common decisions together, then inspect outliers and individual verdicts before acceptance. The reported first-round 4h45 excluded human review, preparation and follow-up. It establishes no saving over one agent.

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L17-L51

https://bun.com/blog/bun-in-rust (False starts and the compiler-error workflow)

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L116-L161

https://arxiv.org/html/2612.06202v1 (Compose §§2, 5.2–6)
