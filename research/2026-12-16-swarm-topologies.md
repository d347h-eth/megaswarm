# How teams divided ownership

December 16, 2026 · Evidence for [choosing a topology](../coordination.md#choose-a-topology).

These reports describe different workloads, budgets and integration rules. They illustrate choices an operator can make. They do not rank the topologies on a common task.

## Designated owners and direct requests

Goempo's retrospective describes a lead setting milestones and checks, assigning disjoint packages and reassigning workers as capabilities came online. Workers requested interface changes directly from each other, shared large inputs and integrated small verified changes from separate checkouts into a local shared origin. Shared files required reconciliation. Only the lead published externally.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

The [recorded handoff](2026-12-14-repository-evidence.md#goempo-turned-a-disagreement-into-a-handoff) ties a disagreement to a change in another owner's package. In a separate survey the team attributed eight mismatching blocks to two unimplemented precompiles. [Differential execution](../methods/parallel-implementation.md#differential-execution) produced more observations than distinct repairs.

https://github.com/gakonst/goempo/commit/2529d0d126e0bc8520348ab32aaa0ccb3bf38db0

## Claims and duplicate work

Anthropic reports that compiler agents chose their own tasks, claimed them through files synchronized by Git and merged other workers' changes. This worked across many failing tests. Sixteen agents converged on the same Linux build failure when it became the only obstacle. The report provides scale (nearly 2,000 sessions, just under $20,000) but no solo control or evidence of automated readiness checks.

https://www.anthropic.com/research/building-c-compiler

**Two names can hide one task.** At `5dd334b2`, two claim files describe the same ARM Q-register encoding defect. A fix landed at `feb149df`. The message for `0d17ad8a` credits another agent when dropping one claim. A separate commit removes three claims described as stale. The tree proves overlap in recorded claims. It cannot tell us how much effort was duplicated. See [claims, interruptions and recovery](../operation.md#claims-interruptions-and-recovery).

https://github.com/anthropics/claudes-c-compiler/tree/5dd334b2216202b63a006ee8b10fc867a2ce01a6/current_tasks

https://github.com/anthropics/claudes-c-compiler/commit/feb149dfab4e4dd45ea5aff102f14ac2c2b75e4f

https://github.com/anthropics/claudes-c-compiler/commit/0d17ad8ac110ef7da801e096deb77a87ecc700a1

https://github.com/anthropics/claudes-c-compiler/commit/002201a46270d25e40c6fe0d6a5df44e693c14cf

## Planning and reconciliation

**Cursor's early experiments.** A shared coordination file stalled on locks. Removing the lock left ownership unclear. A later executor given planning, implementation, review and completion decisions sometimes stopped delegating or declared victory too soon. In the February browser report, workers used private copies and returned one handoff to their requesting planner, which could replan as each report arrived. Cursor removed a dedicated integrator because routing every patch through it became a bottleneck.

https://cursor.com/blog/scaling-agents

https://cursor.com/blog/self-driving-codebases

**Cursor's July report.** In the later harness a reconciler combined conflicting design documents, and a neutral agent intervened on merge conflicts. Resolving exceptions differs from having every change wait for one integrator. In the SQLite experiment the old Grok 4.5 run accumulated over 70,000 merge conflicts before being paused inside two hours. The new run recorded under 1,000 in four hours. Several mechanisms changed together. The withheld query suite measured a subset of compatibility. These results cannot isolate one mechanism or establish a benefit over one agent.

https://cursor.com/blog/agent-swarm-model-economics

The [integration study](2026-12-15-concurrent-integration.md#when-to-intervene) covers a contested file in the later experiment. Goempo's direct requests and Cursor's planner routing give two precedents for [sharing interface decisions](../coordination.md#what-each-agent-sees).

## Parallel reviews and shared checks

Bun's account describes one agent proposing a repair, two adversarial reviewers and one applying feedback per group of diagnostics. The account gives no estimate of the benefit of the second reviewer.

https://bun.com/blog/bun-in-rust (compiler-error workflow)

Bun distributed saved compiler diagnostics by crate. TempoLang distributed independent mutation cases, yet its optimization target serialized measurements sharing a run directory. See the [transformation reports](../methods/parallel-implementation.md#repeating-a-change-at-scale) and [the campaign and test records](2026-12-14-git-history.md#1-tempolangs-optimization-recipe) in §§1–2. The work that can be checked concurrently differs even within a project.

## Competing populations

Nanoevolve's native runner supports migration between populations. Its external wave planner supports optimizer rotation with a different parent selection rule. The [selection paths and audit ordering](../methods/competitive-implementation.md#when-agents-should-build-on-each-other) matter when deciding whether one writer can build on another's result. A population label alone cannot establish which ideas a writer inherited.
