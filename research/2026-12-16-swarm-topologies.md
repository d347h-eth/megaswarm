# How teams divided ownership

December 16, 2026 · Evidence for [choosing a topology](../coordination.md#choose-a-topology).

These reports describe different workloads, budgets and integration rules. They illustrate choices an operator can make. They do not rank the topologies on a common task.

## Designated owners and direct requests

Goempo's retrospective describes a lead setting milestones and checks, assigning disjoint packages and reassigning workers as capabilities came online. Workers requested interface changes directly from each other, shared large inputs and integrated small verified changes from separate checkouts into a local shared origin. Shared files required reconciliation. Only the lead published externally.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

The [recorded handoff](2026-12-14-repository-evidence.md#goempo-turned-a-disagreement-into-a-handoff) ties a disagreement to a change in another owner's package. In a separate survey the team attributed eight mismatching blocks to two unimplemented precompiles. [Differential execution](../methods/parallel-implementation.md#differential-execution) produced more observations than distinct repairs.

https://github.com/gakonst/goempo/commit/2529d0d126e0bc8520348ab32aaa0ccb3bf38db0

In the survey the evaluator could apply reference corrections. The node refuses directories marked by that mode. In the [strict progress record](2026-12-14-git-history.md#4-goempos-progress-record-against-the-actual-changes), token creation at block 3,858 followed agreement through 3,857. Nine commits later the score reached 3,864. Both precompile and executor code changed. Only the combined revision earned that score.

## Claims and duplicate work

Anthropic reports that compiler agents chose their own tasks, claimed them through files synchronized by Git and merged other workers' changes. This worked across many failing tests. Sixteen agents converged on the same Linux build failure when it became the only obstacle. To isolate failures they varied which files the new compiler handled while GCC compiled the rest. Some pairs failed together despite passing separately. One x86 boot step still required GCC. The report provides scale (nearly 2,000 sessions, just under $20,000) but no solo control or evidence of automated readiness checks.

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

Bun distributed saved compiler diagnostics by crate. TempoLang distributed independent mutation cases, yet its optimization target serialized measurements sharing a run directory. See the [playbook for repeated changes](../methods/parallel-implementation.md#repeating-a-change-at-scale) and [the campaign and test records](2026-12-14-git-history.md#1-tempolangs-optimization-recipe) in §§1–2. The work that can be checked concurrently differs even within a project.

### Independent review and validation

**Bun.** Reviewers looked for discrepancies against shared rules without seeing the implementer's reasoning. The author checked their findings and sampled the code directly. The account associates a catch in `parse_color_mix` with the subject of `90111846`. Its diff changes six other files. The relevant edit is in `b6024405`, two commits earlier under a different subject. The diff corroborates the repair. Attribution to a reviewer comes from the account.

https://bun.com/blog/bun-in-rust (adversarial review examples)

https://github.com/oven-sh/bun/commit/90111846a14c6b4b31e77dba0753466e4bedb776

https://github.com/oven-sh/bun/commit/b60244054391f2a61a41ef043f5b04c534cc749c

**Anthropic.** The public plugin instructs four reviewers to work in parallel, two on instruction compliance and two on bugs. Step 5 requests validation of the bug reviewers' findings before filtering. The separate hosted review report describes varying team size by change, ranking verified findings and leaving approval to humans. The share of Anthropic PRs with substantive comments rose from 16% to 54% after adoption. This measures comment coverage. It establishes neither a fixed hosted team size nor a causal reduction in defects.

https://github.com/anthropics/claude-plugins-official/blob/5d3e5a8b03bcf2b1bcac9e814d85779788f2871a/plugins/code-review/commands/code-review.md#L28-L59

https://claude.com/resources/articles/code-review

**Centaur.** The [implementation](2026-12-14-git-history.md#7-centaur-has-a-concrete-parallel-review-primitive) behind `ctx.run_agents` creates separate sessions, limits concurrency and returns an ordered outcome per request even on partial failure. The example assigns different review questions. The concurrency setting supplies no evidence about reviewer effectiveness.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/extend/workflows.mdx#L133-L172

### How much work should readers take on?

In a ProgramBench experiment, workers could probe a reference executable before the lead coded. With GPT-5.6 Sol in both roles, delegating only planning produced similar mean reward at about half the cost of allowing delegation throughout. Both configurations used teams.

A size experiment paired a Sol lead with 2, 4, 8 or 16 Luna workers. Planning continued to benefit while implementation and verification plateaued beyond four workers. This supports [reconsidering the split after investigation](../methods/parallel-investigation.md#who-should-write-next). The experiment establishes no general worker limit.

In a [separate messaging experiment](2026-12-16-agent-communication.md#does-a-live-channel-pay), enabling live messages among active agents had no clear effect on reward with Sol throughout and lowered it with Luna throughout. Workers mostly contacted the lead. The comparison cannot isolate the effect of peer messages.

https://arxiv.org/html/2610.17471v1 (sections 3, 5, 7 and 8, appendix C)

### When one instruction affects many writers

**Bun** reports interference between workers, then four worktrees with 16 agents each and restrictions on shared operations. Workers grouped diagnostics by file within each crate.

https://bun.com/blog/bun-in-rust (False starts and the compiler-error workflow)

**Anthropic's migration kit** reports 14 material disagreements between translators in its first trial, including one case where both were wrong, and ten rule amendments. The kit calls for one survey build per round. In the third trial a human ran the builds and reported two errors, then zero after repair.

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L17-L51

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/RUN-NOTES.md#L116-L161

https://github.com/anthropics/code-migration-kit-with-claude-code/blob/cf91c9d5068d9aaf95a36164169f08c3e636c909/prompts/05-survey-build.md#L12-L31

**Microsoft CoreAI's Compose** kept a session per target within each iteration and parallelized disjoint writes. Across 350 repositories, the first iteration grouped 4,036 edit occurrences into 11 groups. Only 285 targets passed both checks, 64 failed corpus tests and one timed out. Expert feedback guided two more iterations. The reported first 4 hours 45 minutes included 1 hour 55 minutes of automated review and excluded preparation, human review and follow-up. No solo comparison was reported.

https://arxiv.org/html/2612.06202v1 (Compose §§2, 5.2–6)

## Competing populations

**Nanoevolve at `008d6df3`.** The native runner can start independent searches from the baseline. MAP-Elites retains a high scorer for each feature combination in each population (island). The default features are best-scoring scenario and change-size band. Parents can come from these elites, island leaders or the global best. The native loop can periodically share winners across islands.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L151-L174

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L242-L277

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L151-L178

**What did writers inherit?** Before deciding whether to omit history, the prompt builder includes the parent report, any parent diff and available analyst lessons. The non-rotating external planner advances the launch count past the native independent-seed branch. [Check prompts and starting trees](../methods/competitive-implementation.md#when-agents-should-build-on-each-other) before counting independent solutions.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L93-L198

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L556-L565

**Who chooses the next parent?** With rotation enabled, the external `wave` planner selects across islands from the best, other high scorers and Pareto alternatives. It can switch optimizers after a plateau or an evaluation allocation is spent. It stops when all stall or the budget check fires. [The target settings](2026-12-16-campaign-invalidation.md#before-borrowing-tempolangs-target) determine whether switching resets the wave size.

**When is review binding?** The native runner applies a requested review verdict before returning the candidate. External ingestion saves the candidate before asking the caller for review. A missing audit mark counts as zero, so an otherwise eligible candidate can already influence selection. These are implementation paths. A campaign may use only some of them.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L47-L72

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L789

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L345
