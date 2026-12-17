# Choosing swarm infrastructure

**Which decision is the swarm losing, repeating or waiting on?** Keep the existing CLI while it can still do the work. Change the mechanism responsible for the delay or lost decision.

- [Assignment and ownership](#five-stages) belong to the lead or shared task board.
- [Spending authority](#can-we-fund-the-next-wave) belongs where workers and their delegates can incur costs.
- [Worker context](coordination.md#keep-the-session-fork-it-or-start-fresh) comes from the brief or session journal. Share [confirmed rules](coordination.md#what-should-the-next-round-inherit) separately.
- [Execution and acceptance](#can-we-trust-the-swarm-to-run-unattended) need evidence of what ran, the verdict and what the controller allowed next.

## Five stages

These are [Megaswarm's synthesis](research/2026-12-16-swarm-infrastructure.md). Skip stages that solve a problem you don't have. One local agent can need durable recovery. Several build hosts can take orders from a single dispatcher.

### 1. Local swarm

**One lead can reconcile the work.** Give writers isolated checkouts, versioned instructions and one shared record of assignments and evidence. Let [owners settle local requests directly](research/2026-12-16-swarm-topologies.md#designated-owners-and-direct-requests). Name who accepts the combined revision.

If workers duplicate repairs, check whether [separate claims describe the same defect](research/2026-12-16-swarm-topologies.md#claims-and-duplicate-work). Resolve the overlap before automating assignment.

### 2. Structured local orchestration

**The lead keeps reconstructing what is ready.** [Make assignments and blockers queryable](#moving-live-work-out-of-markdown). With one dispatcher, test whether the tracker and workspaces suffice to recover an interrupted assignment. [Symphony specifies this design](research/2026-12-16-swarm-infrastructure.md#what-can-stay-local). A controller’s candidate history alone cannot establish who holds a task.

For a launcher that starts a command per task, [claim the task first](research/2026-12-14-git-history.md#3-nanocode-assigns-work-before-spending-inference) and renew while it runs. A [hosted dispatcher can reserve a launch before the worker claims the task](research/2026-12-15-distributed-execution.md#which-claim-does-the-replacement-hold). Verify both records before relying on ownership. Check for surviving jobs before releasing work and verify the artifact separately from exit status.

### 3. Distributed coordination

**Launchers can assign the same work.** Settle competing claims at one authority or partition the work into disjoint pools. [Sharing task history can leave leases local](research/2026-12-16-swarm-infrastructure.md#from-markdown-plans-to-a-queryable-work-queue). Check that [capacity limits cover every claimant](research/dst/nanocode.md#dst-39--partitioned-claims-and-renewal-under-a-capacity-limit) competing for a scarce resource.

- If writers contend over one shared plan, [delegate private assignments](coordination.md#recursive-planners-and-workers) and let a planner reconcile the results.
- Attach progress and artifact references to the task. For a [correction that changes acceptance](operation.md#when-should-the-lead-interrupt-the-rider), require acknowledgment and verify the effect. Check who can edit board status before trusting it as evidence of approval.
- If only builds are scarce, [distribute checks](research/2026-12-15-distributed-execution.md#how-one-nanocode-check-could-run-twice) while keeping assignment local. Allocate model sessions, builds, timed comparisons and review [separately](coordination.md#when-the-evaluator-determines-the-split).

### 4. Durable agent infrastructure

**Replacing a worker loses expensive progress.** Find out what survives first. If a job ID lets a fresh worker [collect an existing result](research/2026-12-15-distributed-execution.md#goempos-surviving-replays-and-a-later-rollback), keep that ID and its inputs outside the conversation. Persist session journals and checkpoints when a short handoff cannot recover the work.

A restored session can [list children that stopped when the parent disconnected](research/2026-12-16-swarm-infrastructure.md#what-survives-moving-an-agent). Reconcile the original assignments against actual jobs and individual outputs. [Resolve uncertain effects](operation.md#claims-interruptions-and-recovery) before retrying.

### 5. Shared agent platform

**Several campaigns need the same rules across sessions.** Let a [durable workflow](research/2026-12-16-swarm-infrastructure.md#who-operates-shared-execution) schedule named workers, preserve partial results, wait for rulings and [resume a case when its next step is ready](operation.md#should-the-swarm-wake-again). A failed review leaves that reviewer's question open. Keep [publication authority](coordination.md#where-should-delegation-stop) explicit. Stay with a launcher if one lead can already recover the queue and judge every handoff.

## Can we fund the next wave?

1. **Protect completion.** Allow for [the lead to reconcile results](research/2026-12-16-swarm-economics.md#what-activity-counts-miss) before the deadline. Set the worker cutoff early enough for bounded retries, review and integration. Reserve the calls and sessions those steps need. [A free slot can coexist with an exhausted session allowance](research/2026-12-16-swarm-economics.md#what-does-finishing-a-turn-free).
2. **Price the next start.** Subtract spend, remaining commitments and protected reserves from the cap. Fund only the attempts that fit. Check the size of [automatically proposed waves](research/2026-12-16-swarm-economics.md#when-can-a-wave-exceed-the-limit) before launching them.
3. **Reserve once.** For a hard cap, have all launchers check and reserve against one balance, including tool charges. Deduct each child’s allowance from the parent’s remaining reservation. [Individual checks can let two siblings spend the same balance](research/2026-12-16-swarm-economics.md#can-siblings-pass-the-same-spending-check). [Test concurrent requests](research/2026-12-16-swarm-economics.md#a-reservation-under-contention) that fit separately but exceed the cap together.
4. **Settle by attempt.** Move reported charges from reserved to spent. Count a repeated receipt for the same charge once. Investigate conflicting amounts under one ID. Keep the balance committed through cancellation or restart until descendants and pending charges are accounted for. Pause new spending if an unknown charge could exhaust the cap. Give every [safe retry](operation.md#claims-interruptions-and-recovery) its own reservation.

**Shared quota?** Check which clients share a limit. Include the lead, workers, retries and speculative duplicates using that quota. On [temporary throttling](research/2026-12-16-swarm-economics.md#whose-calls-slow-down), honor the delay, reduce concurrent calls and increase gradually after success. For exhausted credit, wait for a reset or new authorization.

**Another worker?** Name the distinct evidence it can deliver in time. If review is full, fund verification first. Recalculate the reservation before [changing model or effort](research/2026-12-15-model-evaluation.md#which-worker-records-would-we-trust).

## Can we trust the swarm to run unattended?

First [test the evaluator](operation.md#protect-the-decision). Use [this proposed rehearsal](research/2026-12-16-swarm-qualification.md#testing-the-handoff-with-two-reviewers) to separate two decisions.

**Will the controller enforce a known verdict?** Use the real dispatcher, journal and collector on disposable work. Script the verdicts. Independently record launches, charges and downstream actions.

- [Lose the launch reply](research/2026-12-16-swarm-qualification.md#did-the-worker-start) and restart the dispatcher. Try a surviving worker and a request that never started. Recover the survivor or launch the missing worker. If the outcome stays unknown, hold its reservation and pause the retry.
- Withhold a required approval. Deliver duplicate, obsolete and superseded replies. [Match identities and revisions](research/2026-12-16-swarm-qualification.md#which-workers-finished) before counting success. A required rejection must block the action. All current approvals together should trigger it once.
- Force a paid retry and a duplicate receipt. Check both the cumulative charge and refusal of a start beyond the cap. Keep dispatch under a lead until the rehearsal passes on the intended host.

**Does delegation improve judgment?** Give [fresh reviewers](research/2026-12-16-swarm-qualification.md#what-can-real-reviewers-settle) known failures and clean changes. Withhold later fixes and the independent judge's cases. Compare with [one reviewer at equal total spend](operation.md#is-the-swarm-helping). Trace missed defects and false alarms through the final action. A missed blocker rules out unattended approval. [Check whether the cases can expose a difference](research/2026-12-16-swarm-qualification.md#could-the-benchmark-distinguish-the-policies) before interpreting a tie. Confirm any narrower use on unseen work.

## Moving live work out of Markdown

Separate [making assignments queryable](research/2026-12-16-swarm-infrastructure.md#from-markdown-plans-to-a-queryable-work-queue) from [switching the storage backend](research/2026-12-16-swarm-infrastructure.md#one-task-protocol-across-machines). The following handoff is Megaswarm’s proposal.

1. Choose one wave. Preserve assignment IDs, blockers, routing labels, owners, pending decisions and references to each attempt's evidence. Keep instructions in version control and [private findings](coordination.md#what-each-agent-sees) out of competitors' view.
2. Pause dispatch. Account for active claims, jobs and writers. Retire the old launcher's authority before the new one assigns anything. Leave the old record readable.
3. Compare which workers can claim which tasks. Withhold a required approval in a disposable copy and verify integration stays blocked. Matching task counts can hide lost dependencies.
4. Test [takeover and late replies](#can-we-trust-the-swarm-to-run-unattended). If a stale worker can overwrite a result, keep one lead in charge of applying isolated outputs.

## Where should agents run?

- **Local or self-hosted.** Keep workers near shared inputs when moving them costs more than the parallel work saves. [Hosting the workflow](research/2026-12-16-swarm-infrastructure.md#who-operates-shared-execution) still leaves a choice of who operates the database.
- **Cloud sandboxes.** Give concurrent writers [separate environments](research/2026-12-16-swarm-infrastructure.md#who-operates-shared-execution). Confirm the starting revision and claim ownership separately. Routing messages to sessions does not prevent duplicate assignments.
- **Cloud workers with durable sessions.** Check what the journal can restore and [test collection under load](research/2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish). Match expected child IDs and results after a restart. [Nanocode’s interrupted mock run](research/2026-12-16-swarm-qualification.md#which-workers-finished) had completed coordinators and missing worker calls.
- **Hybrid.** Reserve remote machines for native tools. Check the destination's revision, local edits and writable directories. [Different sessions may share a workspace](research/2026-12-16-swarm-infrastructure.md#what-survives-moving-an-agent).

## Is the change worth keeping?

Compare similar waves under the [same budget and judge](operation.md#should-we-keep-a-change-to-the-swarm). Count duplicate starts, lost assignments and repeated calls after recovery. Include hosting costs, operator time and verification delays alongside accepted results. If polling exhausts parent memory, [try smaller batches](research/2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish) and [measure the time to collect all replies](research/2026-12-16-swarm-diagnosis.md#is-the-observer-falling-behind). If the judge is saturated, [reduce dispatch](operation.md#the-evaluator-or-reviewer-cannot-keep-up).
