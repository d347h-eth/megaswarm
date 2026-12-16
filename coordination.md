# Organizing a swarm

Start with the work that can proceed independently. The target project sets the constraints, permissions and acceptance rules. The choices below are our synthesis. Each example describes a particular implementation or report.

## Decompose the assignment

Take two proposed assignments. If one worker paused, what could the other still return that a judge could check? Separate files can still encode incompatible answers. Two agents can study the same file independently.

If missing intent blocks both, ask the decision owner. If one shared failure blocks both, try a reference probe or [a fresh session](#keep-the-session-fork-it-or-start-fresh) before staffing another investigation.

- **Unknown behavior.** [Split observable questions](methods/parallel-investigation.md#dispatch-one-pass). One worker can probe an executable while another derives expectations independently. Give the reconciled findings to a single writer if the edits are coupled.
- **Known behavior, several contributions.** [Assign each owner a demonstrable part](methods/parallel-implementation.md#run-a-wave) and name what only the combined result can show. If all writers need one new interface, settle it once. For recurring delays, [test whether the software can give writers more independence](methods/parallel-implementation.md#should-the-software-change-before-adding-writers).
- **One outcome, competing hypotheses.** [Assign different ways to improve the same baseline](methods/competitive-implementation.md#run-a-bounded-comparison). Keep them separate until judged. If you need pieces of two entries, evaluate their combination as a new candidate.
- **A questionable guarantee.** [Divide histories or historical defect classes](methods/adversarial-verification.md#turn-evidence-into-assignments) among explorers. Separate the author who tries to reach a state from the runner that decides what happened there.

### When the evaluator determines the split

**Only one final review available?** Use one writer if the reviewer could judge only one competing solution. Several owners can share that review when they can check their own contributions independently and the reviewer can verify the [combined revision](methods/parallel-implementation.md#when-the-base-moves).

**One failure masks the rest.** Preserve the strict result. If a reference can substitute for a faulty component or restore state in a diagnostic copy, use it to expose later disagreements. Group those by likely cause before assigning writers. Goempo's retrospective attributes eight mismatching blocks to two unimplemented precompiles. If you cannot isolate another failure, keep one owner on the first. See “Differential execution” in `methods/parallel-implementation.md`.

**One check serves many workers.** Allocate model sessions, builds, scarce evaluation slots and reviewer time separately. TempoLang distributes independent mutation cases, yet its optimization target serializes measurements sharing a run directory. Bun distributed saved compiler diagnostics by crate. Where cases can run independently, enumerate them first and reconcile every verdict. Where concurrent checks interfere, share a result from one revision or schedule comparisons in turn. Cap new assignments at what can be judged. See `research/2026-12-14-git-history.md` §§1–2 and “Repeating a change at scale” in `methods/parallel-implementation.md`.

**When does a worker need a build host?** If slots are scarce, let agents prepare patches independently and [reserve a remote machine for the native check](infrastructure.md#where-should-agents-run). Before combining its result with a review, verify that both saw the same revision and local edits.

**A result changes the split.** If several agents need one missing observation, [assign the setup once](methods/adversarial-verification.md#turn-evidence-into-assignments). When a check exposes independent violations, [turn the evidence into repair assignments](operation.md#choose-the-next-assignment-from-measurements).

## Choose a topology

Choose how work gets assigned at the level where the decision arises. A planner can give one area to a designated owner, who can in turn distribute independent failures for workers to claim. Add a layer only if it removes a specific bottleneck. Keep one authority for the combined result.

### Lead and designated owners

Use this when responsibility is clear and decisions cross a few known boundaries. The lead assigns questions to readers or exclusive edits to writers, resolves conflicts and checks the combined result. Let owners settle local requests directly when the shared contract holds. Sending every request through the lead adds waiting.

Goempo's retrospective describes a lead setting milestones and checks, assigning disjoint packages and reassigning workers as capabilities came online. Workers requested interface changes directly from each other, shared large inputs and integrated small verified changes from separate checkouts into a local shared origin. Shared files required reconciliation. Only the lead published externally.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

### Self-assignment from a pool of ready work

Use this when many independent failures are already visible and workers can recognize which one to take next. Workers choose and claim work as they become available. Have a shared check decide which failures still reproduce after integration. The cost shifts to keeping claims distinct, current and recoverable. Keep one owner for a disputed dependency.

If several machines can assign work, [decide where claims are settled](infrastructure.md#3-distributed-coordination). If workers share one scarce resource, [check which claims compete for it](research/dst/nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit). A limit of one per partition lets two partitions grant two claims.

Anthropic reports that compiler agents chose their own tasks, claimed them through files synchronized by Git and merged other workers' changes. This worked across many failing tests. Sixteen agents converged on the same Linux build failure when it became the only obstacle. The report provides scale (nearly 2,000 sessions, just under $20,000) but no solo control or evidence of automated readiness checks.

https://www.anthropic.com/research/building-c-compiler

**Two names can hide one task.** At `5dd334b2`, two claim files describe the same ARM Q-register encoding defect. A fix landed at `feb149df`. The message for `0d17ad8a` credits another agent when dropping one claim. A separate commit removes three claims described as stale. The tree proves overlap in recorded claims. It cannot tell us how much effort was duplicated. See “Claims, interruptions and recovery” in `operation.md`.

https://github.com/anthropics/claudes-c-compiler/tree/5dd334b2216202b63a006ee8b10fc867a2ce01a6/current_tasks

https://github.com/anthropics/claudes-c-compiler/commit/feb149dfab4e4dd45ea5aff102f14ac2c2b75e4f

https://github.com/anthropics/claudes-c-compiler/commit/0d17ad8ac110ef7da801e096deb77a87ecc700a1

https://github.com/anthropics/claudes-c-compiler/commit/002201a46270d25e40c6fe0d6a5df44e693c14cf

### Recursive planners and workers

Use this when one lead cannot keep discovering and assigning work across several evolving areas. Give each planner responsibility for decisions and combined results within its area. Keep a decision shared by two branches with their nearest common planner. Extra planners help only if they can decide independently.

**Cursor's early experiments.** A shared coordination file stalled on locks. Removing the lock left ownership unclear. A later executor given planning, implementation, review and completion decisions sometimes stopped delegating or declared victory too soon. In the February browser report, workers used private copies and returned one handoff to their requesting planner, which could replan as each report arrived. Cursor removed a dedicated integrator because routing every patch through it became a bottleneck.

https://cursor.com/blog/scaling-agents

https://cursor.com/blog/self-driving-codebases

**Cursor's July report.** In the later harness a reconciler combined conflicting design documents, and a neutral agent intervened on merge conflicts. Resolving exceptions differs from having every change wait for one integrator. In the SQLite experiment the old Grok 4.5 run accumulated over 70,000 merge conflicts before being paused inside two hours. The new run recorded under 1,000 in four hours. Several mechanisms changed together. The withheld query suite measured a subset of compatibility. These results cannot isolate one mechanism or establish a benefit over one agent.

https://cursor.com/blog/agent-swarm-model-economics

### Implementer, independent reviewers and fixer

Use this within a batch when an error in a shared instruction could spread. An implementer proposes a change, reviewers challenge it in separate contexts, and one fixer reconciles the findings. A common owner decides whether the rule itself must change. Reserve review capacity for other batches affected by that decision.

Bun's account describes one agent proposing a repair, two adversarial reviewers and one applying feedback per group of diagnostics. The account gives no estimate of the benefit of the second reviewer. For a single artifact that needs repeated critique, the writer can revise it directly. See `methods/generator-evaluator.md`.

https://bun.com/blog/bun-in-rust (compiler-error workflow)

### Controller and competing populations

Use this when a judge can rank alternatives repeatedly and earlier results can inform later attempts. The controller picks parents and allocates experiments. Each writer owns one candidate. The evaluator scores it, and requested audits should finish before the controller distributes a new leader. Reserve capacity for losing entries and confirmation. For one comparison, a lead can assign alternatives directly.

Nanoevolve's native runner supports migration between populations. Its external wave planner supports optimizer rotation with a different parent selection rule. Check which path the controller uses. See “When agents should build on each other” in `methods/competitive-implementation.md`.

## Where should delegation stop?

**May a writer assign a helper?** A reproduction can proceed alongside a proposed patch if it fits the writer's [remaining allowance](infrastructure.md#can-we-fund-the-next-wave). Check the helper's account, inherited roles, tools and writable files. A request to avoid edits relies on cooperation unless the workspace enforces it. If delegation could exceed the assignment, return the decision to the lead.

**Can that helper judge the patch?** Use its findings for repairs. If the writer can redirect the review or choose which results reach the approver, assign an independent judge outside the writer's control. Have the judge [verify the combined revision](operation.md#protect-the-decision) and report directly to the decision owner. For blind review, also check which peer reports the judge can see.

**What triggers publication?** A workflow that posts every draft lets the writer choose the message without holding the posting credential. Where approval is required, the publisher must match the decision owner's approval to the exact artifact and destination. Check that publication stops if approval is missing or the artifact changes. For a single patch, one independent lead can verify, approve and publish if authorized for all three.

See [who can redirect a review in Nanocode and what Centaur does with a completed report](research/2026-12-15-delegated-authority.md).

## What each agent sees

Share the objective, applicable constraints, exact starting revision, allowed inputs and edits, how the result will be judged, the decision owner and the budget. Then choose what else to reveal according to the decision. Separate sessions can still read one another's work through files, prompts and shared histories.

**Independent discovery.** Give readers the original evidence and a question. Withhold the suspected answer, the author's defense and peers' conclusions until each returns an observation. For a later validation pass, deliberately reveal the specific claim and ask a fresh reader to disprove it. Compare Bun's reviewers with Anthropic's validation step in `methods/parallel-investigation.md` under “Discovery and validation need different context”.

**Complementary work.** Share confirmed facts, interface decisions and coverage boundaries. Alert a worker immediately if a change invalidates its assignment. Goempo describes direct requests. Cursor's February workers communicated through the planner. Our adaptation for decisions affecting multiple groups is to escalate to their common planner and return the resolution only to affected workers.

**Competing ideas.** To obtain independent starts, give each writer the same baseline and criteria without sibling solutions. To build on progress, disclose an audited parent, its measured limitations and selected prior attempts. Record the common ancestry. See “When agents should build on each other” in `methods/competitive-implementation.md`.

**Critique and repair.** Give the critic the artifact, criteria and direct observations. Return the failed criterion and a witness to the writer. A scenario author may need the last stage reached to repair a setup. Keep the verdict logic outside the author's control and reserve any final withheld cases. Once a case informs a repair, count it as known. See “Adapt the loop” in `methods/generator-evaluator.md` and “Did the agent produce the intended state?” in `methods/adversarial-verification.md`.

### Keep the session, fork it or start fresh?

**Keep a worker that can use its last observation.** A worker with the trace can correct an inconsistent report or try the next distinguishing input. Fork its session when two follow-ups can proceed separately and both need history that would be costly to reconstruct. Check [which corrections reached the fork](research/2026-12-16-swarm-context.md#which-history-survives). Count an assumption inherited by both workers as one source.

**Restart one investigator when its checks narrow.** If it keeps replaying one example while other requirements go untested, give a fresh session the same code, original scope and verified coverage. Let it choose the next probe. Protect a copy of the reference and check it survives the first build. Fresh sessions gained more in the first hour in [six ProgramBench comparisons](research/2026-12-16-swarm-context.md#when-did-a-restart-help). They finished clearly ahead in only one. Compare new cases settled at equal spend, including repeated work.

**Rebuild the assignment when continuity is uncertain.** Keep the owner's current ruling, revision, unresolved checks and remaining limits outside the conversation. Put these in the required part of the brief. If they won't fit, split the work or shorten the assignment with its owner. Leave prior explanations optional. Verify that a replacement can retrieve the evidence it needs.

**Try losing a correction.** On a disposable task, change a v2-only check to require reading v1 too. [Rebuild the brief before and after acknowledgment](research/2026-12-16-swarm-context.md#can-the-brief-lose-a-correction), then try compaction and restart. Inspect the worker's next input where possible. If the v1 requirement disappears, repair the handoff. Withhold the v1 verdict once. If the v2 result alone still passes, repair the acceptance check.

### What should the next round inherit?

**Who needs the correction?** Send an isolated failure and the reviewer's reason directly to one writer. For a gap in shared criteria, [obtain and verify the ruling](operation.md#when-should-the-lead-interrupt-the-rider). Give every affected worker the corrected requirement, including those starting independently.

**Could the explanation bias discovery?** Give a fresh investigator the symptom while withholding the proposed cause. Check the actual starting tree, prompt and shared notes before claiming independence. Rejecting a patch can still leave its author's advice in the next prompt.

**What would justify another try?** Keep the original revision, workload and full verdict. Before discouraging another attempt, have a reviewer check whether the reason for rejection still applies. Retire obsolete advice and update pending prompts. If the original judgment was unsound, [trace which other decisions depended on it](methods/competitive-implementation.md#when-the-evidence-changes).

See [how prompts can lose a reviewer's reason and why a team revisited a rejected change](research/2026-12-15-inherited-knowledge.md).
