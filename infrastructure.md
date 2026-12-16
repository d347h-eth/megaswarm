# Choosing swarm infrastructure

**What must the next agent be able to recover, and who else could change it?** Keep the headless CLI if it can still do the work. Change the part that limits [accepted progress](operation.md#is-the-swarm-helping).

- **Which work is mine?** The lead or task board decides readiness, ownership and reassignment. [Move live work out of Markdown](#moving-live-work-out-of-markdown) when the launcher needs to query it.
- **Can another worker start?** [Check what the swarm has already promised to spend](#can-we-fund-the-next-wave).
- **Where did I stop?** [Reconstruct the worker's context](coordination.md#keep-the-session-fork-it-or-start-fresh) from a handoff or session journal.
- **What actually ran?** The job record points to the inputs, revision and output. [Test what the controller does with the verdict](#can-we-trust-the-swarm-to-run-unattended) before delegating follow-up actions.
- **What should the next wave know?** Keep confirmed rules and their rationale in versioned instructions. [Limit what workers inherit](coordination.md#what-should-the-next-round-inherit) from earlier attempts.

## Five stages

Megaswarm derived these stages from [implementations and campaigns](research/2026-12-16-swarm-infrastructure.md). Skip stages that solve a problem you don't have. A single laptop can need durable sessions. Several build hosts can take orders from one local lead.

### 1. Local swarm

**One lead can name every owner and reconcile the results.** Give each writer an isolated checkout. Keep standing rules in Markdown, patches in Git and a short shared record of assignments and evidence. Let workers request interface changes directly. Give one owner responsibility for integrating the combined revision.

[Goempo](coordination.md#lead-and-designated-owners) used a local Git origin and directed messages. [Anthropic](coordination.md#self-assignment-from-a-pool-of-ready-work) used Git-synchronized claim files. Two file names described the same defect. If workers keep selecting the same failure, reconcile the underlying cause before automating dispatch. A database can also accept two IDs for one defect.

### 2. Structured local orchestration

**The lead repeatedly reconstructs what is ready or who took it.** [Move open work](#moving-live-work-out-of-markdown) into a record the launcher can query. For a shared queue, claim ready work before paying for a model session. Hand the worker its task and claim, renew while it runs and explicitly release unresolved work. Pass its artifact to a separate acceptance check.

- **One controller chooses candidates.** [Nanoevolve](research/2026-12-16-swarm-infrastructure.md#what-can-stay-local) can prepare a wave, let an external launcher run the agents and ingest results into a file-backed population. A candidate history can be enough.
- **Workers take the next available task.** Nanocode's [directory board](research/2026-12-16-swarm-infrastructure.md#one-task-protocol-across-machines) adds claims and replies. Its published `nc-board run` example wraps `claude -p` and sets `--on-exit release` to return unresolved claims. The default can mark work done on exit zero.
- **A tracker already records blockers.** [OpenAI's Symphony spec](research/2026-12-16-swarm-infrastructure.md#what-can-stay-local) keeps workflow policy in Markdown. One dispatcher can recover from the tracker and workspaces without a separate scheduler database.

### 3. Distributed coordination

**Several launchers could give out the same work.** Route competing claims to one authority or give each dispatcher a disjoint pool. Nanocode's `nc-board` uses `NC_BOARD_DIR` locally or `NC_BOARD_SQL` for a shared PostgreSQL log. [Beads replicas](research/2026-12-16-swarm-infrastructure.md#from-markdown-plans-to-a-queryable-work-queue) can exchange issue history while leases remain local. Check which workers actually compete for the same claim and [capacity limit](research/dst/nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit).

**Who must act on a message?** Attach progress, artifact references and follow-up tasks to the assignment. If a correction invalidates the plan, require acknowledgment by the current holder and have the judge check the revised requirement. [Nanocode's board](research/2026-12-16-swarm-infrastructure.md#one-task-protocol-across-machines) can refuse completion with pending steering messages. An ordinary reply is informational. The CLI's default board grants everyone management rights, so keep approval independent.

**Is the shared plan itself contested?** [Cursor](coordination.md#recursive-planners-and-workers) saw stalls with a locked file and unclear ownership without the lock. If every worker must edit one plan, try private assignments and handoffs to a planner before moving that contention into SQL.

**Short of build capacity?** Let one lead dispatch checks to remote hosts. [Nanocode's SSH runner](research/2026-12-15-distributed-execution.md#how-one-nanocode-check-could-run-twice) leases CPUs for simulation jobs. The lead can keep running the agents locally. Budget model sessions, builds, measurement slots and human review [separately](coordination.md#when-the-evaluator-determines-the-split).

### 4. Durable agent infrastructure

**A short handoff loses expensive progress.** Persist each session's journal and checkpoints. Nanocode's GateLog supports SQLite, PostgreSQL and Cloudflare Durable Objects. Keep an external record of running jobs, artifacts and verdicts. [Goempo's replays](research/2026-12-15-distributed-execution.md#goempos-surviving-replays-and-a-later-rollback) outlived agents. If a replacement can collect the result from a job ID, start there.

**What comes back after restart?** [Nanocloud](research/2026-12-16-swarm-infrastructure.md#what-survives-moving-an-agent) can retain child records while cancelling running children. Reconcile original assignments against individual outputs before replacing missing workers. In [one interrupted simulation](research/2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish), every coordinator finished while expected worker calls were missing. If a remote command may have run, [resolve its effects before retrying](operation.md#claims-interruptions-and-recovery).

### 5. Shared agent platform

**Several operators or recurring campaigns need the same delegation, approval and recovery rules.** Give workflows responsibility for [waking workers when a case can advance](operation.md#should-the-swarm-wake-again), collecting partial results and waiting for decisions across restarts. Keep publication under the [authorized owner's control](coordination.md#where-should-delegation-stop).

[Centaur](research/2026-12-16-swarm-infrastructure.md#who-operates-shared-execution) stores requests and results in PostgreSQL and runs CLI agents in Kubernetes sandboxes. Slack and API clients can reconnect. Its workflow can preserve successful reviews when one reviewer fails. Keep that reviewer's question open. If one operator can already recover the queue and judge every handoff, a launcher may cover the same need.

## Can we fund the next wave?

**Our procedure.** Work back from the deadline. Book independent review of the integrated revision and leave the lead time to combine results. Reserve calls and sessions for those steps and for bounded retries. Set an earlier worker cutoff. [Finishing a turn can free a slot without restoring a session allowance](research/2026-12-16-swarm-economics.md#what-does-finishing-a-turn-free).

**How much is left?** Suppose the cap is $40. The planner and workers have spent $12. Outstanding jobs could still cost $8. Keep $10 for recovery and final checks. That leaves $10 for new work. If each probe needs up to $6 for the investigator and $2 for a writer to check the finding, fund one. Check even an automatically sized wave. [Nanoevolve can propose six starts with one left](research/2026-12-16-swarm-economics.md#when-can-a-wave-exceed-the-limit).

**Who can spend the last $10?** Have one lead or a shared launcher check and reserve the full $8 in one operation before dispatch. [Transfer part of the parent's reservation to each child](research/2026-12-16-swarm-economics.md#can-siblings-pass-the-same-spending-check). Test two simultaneous $8 requests with a mock provider. Only one should succeed. A hard cap requires enforceable bounds wherever agents can incur charges, including through tools and delegates.

**When is money available again?** Match charges to attempt IDs and move those amounts from reserved to spent. Count a repeated receipt once. Keep the unpaid balance reserved through cancellations and restarts until all attempts and descendants are accounted for. If an unknown charge could exhaust a hard cap, pause new spending. Give each [safe retry](operation.md#claims-interruptions-and-recovery) its own reservation within the task's retry limit.

**Who shares the provider quota?** Pace calls across all launchers sharing a request or token limit. Include the lead, automatic retries and speculative duplicates. On [temporary throttling](research/2026-12-16-swarm-economics.md#whose-calls-slow-down), honor the delay, reduce parallel calls and increase gradually after successful requests. If the allowance is exhausted, wait for a reset or new authorization.

**Would another worker change the decision?** Name the distinct evidence it could deliver in time. If review is full, fund verification first. For recurring work, [compare matched waves with and without that worker](operation.md#should-we-keep-a-change-to-the-swarm) at the same cap. Recalculate the reservation before [changing model or reasoning effort](research/2026-12-15-model-evaluation.md#which-worker-records-would-we-trust).

## Can we trust the swarm to run unattended?

**Can the dispatcher enforce the rule?** Start with [a verdict the evaluator can defend](operation.md#protect-the-decision). Script the verdicts so a wrong decision in this exercise can be traced to orchestration. For a live interruption, [locate the original attempt](operation.md#claims-interruptions-and-recovery) instead.

In our proposed exercise two reviews must clear a parser change before a full archive replay. Review A covers new files and B covers compatibility with old ones. Use the real dispatcher, journal and collector on disposable data. Allow $1 per start with a $3 review cap. Check the dispatcher's records against an independent observer's log of starts, charges and requests to a fake replay service.

1. **Lose B's launch reply and restart the dispatcher.** Try [both outcomes](research/2026-12-16-swarm-qualification.md#did-the-worker-start). Recover a surviving worker or establish that B never started and launch it. Either way expect $2 even if a receipt arrives twice. If B's fate stays unknown, hold its reservation and pause the retry. If B ran, failed and needed one paid retry, expect $3 and refuse another start.
2. **Watch the next job.** Two approvals on the target revision should start one replay of that revision. Repeat with B's approval withheld. Send a second copy of A's, then a pass from B's former owner after takeover. [A complete count can hide missing work](research/2026-12-16-swarm-qualification.md#which-workers-finished). B must remain unresolved. A rejection from the new owner must block replay.

If either check fails, keep dispatch under a lead until the repair passes the same exercise on the intended host. A pass supports automating the tested handoff within the project's permissions. It leaves the reviewers' judgment untested.

**Would we pay for two reviewers?** In a separate comparison, give [fresh agents past changes](research/2026-12-16-swarm-qualification.md#what-can-real-reviewers-settle) including a clean one and one that silently dropped a field when reading old files. Keep later fixes and the independent judge's fixtures private. Compare the pair with one reviewer assigned both questions [at equal total spend](operation.md#is-the-swarm-helping), including coordination and retries. Have the judge check missed defects and false alarms in both the reviews and the resulting launch decisions.

A missed blocker rules out unattended approval. If B found the field loss and the lead cleared the change anyway, repair the handoff and replay B's report. [A tie on easy cases](research/2026-12-16-swarm-qualification.md#could-the-benchmark-distinguish-the-policies) gives little reason to expand. If only format changes benefit from a second reviewer, try that narrower rule on unseen patches, including one that breaks old files without changing the format.

## Moving live work out of Markdown

**Our procedure for changing the task record.** The [Beads history](research/2026-12-16-swarm-infrastructure.md#from-markdown-plans-to-a-queryable-work-queue) shows two separate changes. Agents first went from reading plans to querying dependencies. Later the project changed the storage backend. In Nanocode, selecting PostgreSQL opens a board there without copying the directory board.

1. **Pick one wave.** Keep instructions and design rationale in version control. Give each open assignment a stable ID. Preserve blockers, routing labels, owners, pending decisions and references to each attempt's evidence. Keep [private findings](coordination.md#what-each-agent-sees) out of a board visible to competitors.
2. **Pause dispatch for that wave.** Let active claims finish or account for each surviving job and its writer. Retire the old launcher's authority. Transfer unresolved work to the new board, leaving the old record readable.
3. **Compare decisions.** Can the same workers claim the same ready tasks? Suppose integration requires an accepted patch and a separate review. With the writer done and review pending, integration must stay blocked. Losing one dependency or routing label can change the answer even if every task transferred.
4. **Check ownership before resuming.** Where launchers compete, have two request one disposable task. Interrupt the winner, reassign and [test how the collector handles the late reply](#can-we-trust-the-swarm-to-run-unattended). If a stale worker can overwrite the result, keep one lead in charge of applying isolated outputs.

## Where should agents run?

Hosting is a separate choice at every stage. Follow the scarce resource and the required isolation.

- **Local or self-hosted.** Keep execution near shared inputs when moving them costs more than parallel work saves. Centaur can run on local k3s. A team operating the platform can still delegate database operations to a managed provider.
- **Cloud sandboxes.** When overlapping writers each need a full environment, [Ramp's Inspect](research/2026-12-16-swarm-infrastructure.md#who-operates-shared-execution) illustrates starting separate sessions from prepared snapshots. Confirm the actual starting revision. A queue routing messages to sessions cannot prevent two sessions taking the same assignment.
- **Cloud workers with durable sessions.** For agents that spend much of a turn waiting on a model, Nanocode describes stateless Workers running the harness and a Durable Object storing each session. [Test how the parent collects replies](research/2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish) under memory and provider limits.
- **Hybrid.** Nanocode describes editing in a virtual filesystem and waking a remote machine for native tools. [It calls these machines Hands](research/2026-12-16-swarm-infrastructure.md#what-survives-moving-an-agent). Verify the destination's revision and uncommitted edits. Check for shared writes even with separate sessions. Nanocloud sessions using the same hosted Hand share a workspace.

## Is the change worth keeping?

Compare similar waves under the [same budget and judge](operation.md#should-we-keep-a-change-to-the-swarm). Count duplicate starts, lost assignments and repeated calls after recovery. Include hosting costs, operator time and waiting for verification alongside accepted results. If the parent stalls collecting replies, [wait on fewer IDs at once](research/2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish) before adding workers. If the judge is already saturated, [reduce dispatch](operation.md#the-evaluator-or-reviewer-cannot-keep-up).
