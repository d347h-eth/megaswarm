# Organizing a swarm

Start with the work that can proceed independently. Then choose who distributes it, who resolves disagreements and who judges the combined result. The choices below are our synthesis. Each example describes a particular implementation or report.

## Decompose the assignment

Take two proposed assignments. If one worker paused, what could the other still return that a judge could check? If either worker's first decision could invalidate both assignments, give that decision to one owner first. Separate files can still encode incompatible answers. Conversely, two agents can study the same file independently.

- **Unknown behavior.** Split observable questions. One worker can probe an executable while another derives expectations independently. Give the reconciled findings to a single writer if the edits are coupled. See `methods/parallel-investigation.md` under “What supports this division?” for the ProgramBench comparison.
- **Known behavior, several contributions.** Split by responsibility where each owner can demonstrate part of the result. Name the combined observation that individual owners cannot establish. If all workers need one new interface, settle it once, then release the dependent work. See “Run a wave” in `methods/parallel-implementation.md`.
- **One outcome, competing hypotheses.** Assign different ways to improve the same baseline. Keep them separate until judged. If you need pieces of two entries, evaluate their combination as a new candidate. See “Run a bounded comparison” in `methods/competitive-implementation.md`.
- **A questionable guarantee.** Divide histories or historical defect classes among explorers. Separate the author who tries to reach a state from the runner that decides what happened there. See “Turn evidence into assignments” in `methods/adversarial-verification.md`.

### When the evaluator determines the split

**One failure masks the rest.** Preserve the strict result. If a reference can substitute for a faulty component or restore state in a diagnostic copy, use it to expose later disagreements. Group those by likely cause before assigning writers. Goempo found eight mismatching blocks in just two unimplemented precompiles. If you cannot isolate another failure, keep one owner on the first. See “Differential execution” in `methods/parallel-implementation.md`.

**One check serves many workers.** Decide what can run separately. TempoLang distributes independent mutation cases, yet its optimization target serializes measurements sharing a run directory. Bun distributed diagnostics from a shared build. Where cases can run independently, enumerate them first and reconcile every verdict. Where concurrent checks interfere, share a result from one revision or schedule comparisons in turn. Cap new assignments at what can be judged. See `research/2026-12-14-git-history.md` §§1–2 and “Repeating a change at scale” in `methods/parallel-implementation.md`.

## Choose a topology

### Lead and designated owners

Use this when responsibility is clear and decisions cross a few known boundaries. The lead assigns questions to readers or exclusive edits to writers, resolves conflicts and checks the combined result. Let owners settle local requests directly when the shared contract holds. Sending every request through the lead adds waiting.

Goempo's lead set the milestones and checks, assigned disjoint packages and reassigned workers as capabilities came online. Workers requested interface changes directly from each other, shared large inputs and integrated small verified changes from separate checkouts into a local shared origin. Shared files required reconciliation. Only the lead published externally.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

### Self-assignment from a pool of ready work

Use this when many independent failures are already visible and workers can recognize which one to take next. Workers choose and claim work as they become available. Have a shared check decide which failures still reproduce after integration. The cost shifts to keeping claims distinct, current and recoverable. Keep one owner for a disputed dependency.

Anthropic's compiler agents claimed tasks through files synchronized by Git and merged other workers' changes. This worked across many failing tests. Sixteen agents converged on the same Linux build failure when it became the only obstacle. The reported nearly 2,000 sessions and just under $20,000 give scale, without a solo control.

https://www.anthropic.com/research/building-c-compiler

**Two names can hide one task.** At `5dd334b2`, two claim files describe the same ARM Q-register encoding defect. A fix landed at `feb149df` and `0d17ad8a` removed one claim as already solved by another agent. Another commit removed three stale claims. Compare the failing observations before dispatch. See “Claims, interruptions and recovery” in `operation.md` for handling abandoned work.

https://github.com/anthropics/claudes-c-compiler/tree/5dd334b2216202b63a006ee8b10fc867a2ce01a6/current_tasks

https://github.com/anthropics/claudes-c-compiler/commit/feb149dfab4e4dd45ea5aff102f14ac2c2b75e4f

https://github.com/anthropics/claudes-c-compiler/commit/0d17ad8ac110ef7da801e096deb77a87ecc700a1

https://github.com/anthropics/claudes-c-compiler/commit/002201a46270d25e40c6fe0d6a5df44e693c14cf

### Recursive planners and workers

Use this when one lead cannot keep discovering and assigning work across several evolving areas. Give each planner responsibility for decisions and combined results within its area. Keep a decision shared by two branches with their nearest common planner. Extra planners help only if they can decide independently.

Cursor's workers took narrow tasks in private copies and returned one handoff to the requesting planner. Planners reconsidered the current tree as reports arrived. Cursor used shared decision documents and reconciliation when planners disagreed.

Earlier experiments exposed different limits. A shared coordination file stalled on locks. Removing the lock left ownership unclear. An overloaded executor stopped delegating or declared victory too soon. One dedicated integrator became a bottleneck at hundreds of workers.

In Cursor's SQLite experiment an old Grok run accumulated over 70,000 merge conflicts before being paused early. The replacement saw under 1,000 over four hours. Several mechanisms changed together. The withheld query suite measures a subset of compatibility. These results cannot isolate one mechanism or establish a benefit over one agent.

https://cursor.com/blog/scaling-agents

https://cursor.com/blog/self-driving-codebases

https://cursor.com/blog/agent-swarm-model-economics

### Implementer, independent reviewers and fixer

Use this within a batch when an error in a shared instruction could spread. An implementer proposes a change, reviewers challenge it in separate contexts, and one fixer reconciles the findings. A common owner decides whether the rule itself must change. Reserve review capacity for other batches affected by that decision. This group can work inside a larger swarm of designated owners or pull one case at a time from a pool.

Bun used one agent proposing a repair, two adversarial reviewers and one applying feedback per group of diagnostics. The separate reviews still cost time and require combined verification. For a single artifact that needs repeated critique, the writer can revise it directly. See `methods/generator-evaluator.md`.

https://bun.com/blog/bun-in-rust (compiler-error workflow)

### Controller and competing populations

Use this when a judge can rank alternatives repeatedly and earlier results can inform later attempts. The controller picks parents and allocates experiments. Each writer owns one candidate. The evaluator scores it, and requested audits should finish before the controller distributes a new leader. Reserve capacity for losing entries and confirmation. For one comparison, a lead can assign alternatives directly.

Nanoevolve implements populations, migration between them and optimizer rotation. Shared ancestry limits the independence of later ideas. See “When agents should build on each other” in `methods/competitive-implementation.md` for the distinct selection paths and the audit handoff.
