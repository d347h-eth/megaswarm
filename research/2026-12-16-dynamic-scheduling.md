# Which work can the swarm start next?

December 16, 2026 · [Assigning ready work](../coordination.md#self-assignment-from-a-pool-of-ready-work) · [Changing assignments](../operation.md#choose-the-next-assignment-from-measurements)

**Our synthesis.** After a result lands, ask which agent can now return independently checkable work. Release it as soon as its prerequisites and budget allow. Keep a separate decision about what the project can accept. An open task, an available slot and a worker holding the right assignment are three different observations.

We checked team records, Git history, source and fixtures. We ran no upstream code. The worked queue examples below are predictions. We found no deployment trace confirming them.

## When can work move ahead of the milestone?

**Goempo's account.** The lead reassigned the encoding worker to storage and the types worker to execution and replay. Workers owned packages. The team reports starting the RPC worker at 01:35 UTC on November 17, 2026, before the first historical replay score at 01:52. The recorded corpus gave that worker an independent check. The RPC agent later used the executor agent's call interface.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L75

**Can the speed worker start?** The goal defers speed work (R7) until replay (R3) reaches the tip. Yet the retrospective dates speed work to 05:02–06:28. In the Git history we found the same rule at all three points below.

- At 06:31, commit `43d3c80` records replay through block 30,700,000.
- At 06:48, `d2cb26e` records R7. The headline 59,000 blocks/s covered blocks 1–4,165,926 and compared against an earlier Go build. R7's stated comparison requires the reference client on the same host.
- At 07:57, `8cba08d` records replay through 49,399,999, the end of the cache.

https://github.com/gakonst/goempo/blob/d2cb26e39a2c483c26035f6e8dce10508d4a0115/GOAL.md#L3-L16

https://github.com/gakonst/goempo/blob/8cba08df681762e8cd7060a183991ed1b83e43cb/FRONTIER.jsonl#L25-L28

See also the retrospective at lines 24–26, 132–151 and 156–162. The commits establish the order of entries on this branch. The team reports a separate comparison against Rust. Its R7 entry also contains other workloads (`FRONTIER.md:66` at `d2cb26e`). We cannot establish who authorized early work or whether it shortened the campaign.

**Our decision.** Ask the owner whether a prerequisite restricts exploration or only acceptance. While a start restriction applies, give spare agents other work. Otherwise let them probe a fixed input with spare capacity. Require the missing comparison before awarding the milestone. [Retire obsolete assignments](../methods/parallel-implementation.md#differential-execution) when the next replay removes their cause.

## Where should the lead split or merge work?

**Experiment.** Yang et al.'s Co-Coder works from a generated description of interfaces and dependencies. It groups related files, separates highly connected files and can split independent consumers of one input. An agent can start a file when its dependencies are complete. After testing, the lead sends repairs to implicated groups. If nearly every file depends on every other file, the authors describe the work collapsing into a single group.

https://arxiv.org/html/2606.00953v1 (§§3–6, Appendix A, Tables 2 and 4)

**Our recount.** For the 18 CodeProjectEval tasks (three runs per method, GPT-5-mini), we divided each task's reported mean pass count by its suite size and averaged those fractions. Co-Coder achieved 34.1%, one writer per file 23.3%, one agent 20.1%. Mean API costs were $0.67, $1.65 and $1.03. Co-Coder beat the file split on mean pass count on 16 tasks. Both passed zero on the other two. Co-Coder finished sooner than the file split on 15 of 18, excluding test time. The tasks concern Python repository generation. We cannot isolate the effect of scheduling from how the agents were grouped or how repairs were routed.

**Can dependency density choose the split?** For the 16 tasks with nonzero results, we correlated Table 4's printed edge density with the difference in mean tests passed between Co-Coder and solo in Table 2. We get Pearson `r ≈ 0.65`, matching the authors. Dividing each gain by its suite size gives `r ≈ −0.08`. Including the two tasks where both passed zero tests (`flask` and `portalocker`) gives `0.34` and `−0.25` respectively. Large suites can contribute more to the raw count. Before paying for another agent, identify the exact input it needs and a result it can check without its siblings.

**Who settles a shared decision?** Cursor reports that planners delegated the same design question twice. It changed the prompt to keep that choice with the planner. Several [other mechanisms](2026-12-16-swarm-topologies.md#planning-and-reconciliation) changed too. When writers make incompatible choices, give their shared decision to one owner. Continue independent probes and split the edits again after that owner demonstrates the agreed behavior.

https://cursor.com/blog/agent-swarm-model-economics#split-brain-design

## How many workers could make progress now?

**Beads prediction.** Consider four open tasks under one epic. Tasks B and C need A. D is independent. A needs X, an open ordinary issue outside this epic. Assume fresh local state and no other constraints.

1. The embedded `bd swarm validate` warns about X but computes two waves, A+D then B+C. It reports maximum parallelism two. `swarm status` counts A and D ready because it also looks only among siblings.
2. The blocker-aware `bd ready` query excludes A. Only D can start among the four. A spare worker can take X if authorized.
3. Once X clears, start A. If A finishes before D, B and C can now run alongside D. Three workers could progress together if their edits and checks permit. Recheck readiness at each completion before sizing the next group.

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/cmd/bd/swarm.go#L262-L314

At this pin see also `cmd/bd/swarm.go:109–133,468–557,736–821`, `cmd/bd/ready.go:214–247`, `cmd/bd/swarm_ready_fronts_test.go:39–83`, `internal/storage/issueops/blocked_consistency.go:1463–1467` and `internal/storage/sqlbuild/ready.go:153–162,241–249`.

**Which child can release the parent?** A graph test warns that a parent waiting for its child's own children will block them all. Its assertions check that the edge is stored. The Dolt test checks the actual blocked flags. For that direct case the parent waits and its descendants remain unblocked. A separate wait on an outside group blocks the parent's child too. At this depth the code exempts a parent's internal wait from propagating down its subtree. Before breaking a suspected cycle, check the worker that could satisfy the wait.

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/cmd/bd/graph_apply_execution_test.go#L370-L447

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/internal/storage/dolt/blocked_consistency_test.go#L476-L518

See `internal/types/types.go:1636–1660` and `internal/storage/issueops/blocked_consistency.go:1475–1498,1533–1557,1671–1724,1745–1756`. This direct-child result leaves deeper hierarchies and other paths open.

## Should the dispatcher reuse an idle agent?

**Nanocode prediction.** Under the default hosted policy, let the sole worker finish A and stay listed with its launch recorded as live. Post one eligible, unassigned task B for the same role, member and project. Assume no pending launches, errors, manual steering or further arrivals.

- **At the next pass**, the pool lists the completed worker as idle. The planner counts B as covered, with no spawn or wait action. Yet the hosted claim loop follows the worker's original launch record, which names A. We found no automatic delivery of B's brief to that worker on this path.
- **At the idle deadline**, five minutes from the first idle observation, a separate check of the pool can retire the worker even when the plan counted it as supply. With successful retirement, B can get a new launch on the following pass. We did not measure the delay.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/dispatch/src/lib.rs#L388-L462

Under `crates/` at this revision see `core/dispatch/src/lib.rs:144–162,213–241,311–342`, `runtime/subagents/src/pool.rs:95–169,188–192`, `runtime/subagents/src/hosting.rs:17–21,34–65,294–399` and `runtime/dispatcher/src/lib.rs:170–174,205–243`.

**Why test the actual pool?** In the dispatcher simulator, idle bots actively pick matching work. A separate hosted fixture posts all tasks before polling for placement. It can credit a worker that claimed the task and failed. Try a second arrival after completion. Require B's input in a new turn and a claim for B. Compare with posting B while A is busy and spare capacity remains.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/dispatcher.rs#L415-L448

See also `bin/nanocode-sim/src/dispatcher.rs:350–387`, `agents.rs:768–854` and `boardagents.rs:334–340` in that directory.

## What can changing priority fix?

**A launch that fits can still wait.** Use the simulator's planner and coder costs, five and three units. Set a cap of six with three already held by a busy coder. Assume no other limits or idle supply. With the planner ranked first, it cannot fit. The budget refusal holds back later launches in the pass, including a three-unit coder. Reverse the ranks and the coder fits. These are concurrency charges. The default hosted policy has only one role cost, so that difference requires other settings.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/dispatch/src/lib.rs#L258-L309

See also `core/dispatch/src/lib.rs:400–436` under `crates/` and `bin/nanocode-sim/src/dispatcher.rs:624–644`. We would move the cheaper task up if its result can unblock other agents now. If the expensive task owns a shared prerequisite, reserve its next opening. Repeatedly favoring cheaper work could starve it.

**A dependency that failed needs a decision.** In Nanocode, a task's parent and its required predecessors are distinct. A fresh claim requires every task named in `needs` to have succeeded. A parent link alone imposes no such wait. After retries run out, default failure cancels unfinished descendants and dependents. With `OnFail::Wait` the failing task stalls and can be reopened. Raising its dependent's rank settles neither condition.

Under `crates/core/board-fold/src/` see `lib.rs:504–542,1016–1058,1137–1164`, `tasks.rs:19–46,257–279,470–484,487–507,603–611` and `stage.rs:34–46,76–86`. The separate simulator tries reopening before cancellation (`bin/nanocode-sim/src/board_tasks.rs:17–19,374–399`).

**Our intervention.** Give one owner the shared blocker. Before releasing dependents, verify that owner delivered the promised result on the current revision. Confirm workers received the new work before [funding more starts](../infrastructure.md#can-we-fund-the-next-wave).

## Which result unlocks the next test?

**December 17 follow-up.** Geng and Neubig instructed a manager to group tightly coupled or cyclic files, prioritize work that unlocks tests or upstream inputs and reconsider available assignments after each merge. Their asynchronous harness allows an engineer to sit idle. This is a scheduling precedent. The prompts alone cannot show whether each assignment followed the policy.

The authors compare two runs on the same library. In one the manager left a component needed by many tests unassigned. The other gave it an owner. The reported pass rates were 8.7% and 34.3%. The trajectories also differed elsewhere, so the contrast cannot isolate the effect of the assignment. We would trace a blocked test to its missing input before spending more on parallel starts.

https://arxiv.org/html/2603.21489v2 (§§2.2, 2.4, 4.2–3 and Figure 4)

## When should an idle slot stay empty?

Chang et al. compared consecutive requests on one task with the same requests interleaved with four unfinished tasks from the same repository. Each task kept its own checkout. Across 200 focus tasks, completion fell by 6 to 15 percentage points for the seven tested model and harness combinations. We subtracted the two overall columns of Table 1. The study measures interruption within one session. It does not compare reusing a finished agent with launching a fresh worker.

Our choice is to preserve a productive session if a detour would interrupt its pending check. When deciding whether a spare assignment is worth taking, include the time to reconstruct the interrupted task and any repeated verification.

https://arxiv.org/html/2611.02017v1 (§§3.1, 4.1–3 and Table 1)
