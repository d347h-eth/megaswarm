# What changed when teams moved swarm state?

December 16, 2026 · Evidence for [choosing swarm infrastructure](../infrastructure.md).

We inspected published accounts, revision histories, implementation paths and experiment records. We did not run upstream workloads or observe private deployments. The guide's five stages are our synthesis. No source here follows one team through all five or establishes an agent count at which to switch.

## From Markdown plans to a queryable work queue

**Operator account.** In October 2025 Steve Yegge described agents losing their place among 605 Markdown plans. He switched them to a dependency graph. In a separate exercise he had an agent turn a Wyvern TODO list into 128 issues and queried which high-priority work was ready. This supports extracting open assignments and relationships from prose. It gives no controlled estimate of swarm throughput.

https://steve-yegge.medium.com/introducing-beads-a-coding-agent-memory-system-637d7d92514a

**Use in a swarm.** In March 2026 Tim Sehn reports using Gas Town 0.12.1, Beads 0.60.0 and Claude Code. He asked the coordinating agent to create issues, order them for parallel execution and dispatch workers on DoltLite. He also reports intervening over workers merging directly to the main development branch. Queryable assignments still left an integration decision to the operator. Sehn's company builds Dolt.

https://www.dolthub.com/blog/2026-03-24-a-week-in-gas-town/

**Which copy decided readiness?** The Beads release history shows several changes in direction. In 0.9.0, JSONL became authoritative and SQLite a cache. Version 0.24.3 records a fix for stale local data overwriting the pulled file. Version 0.50.0 made Dolt the default for new projects. Dolt's team describes combining queries and version history in one store. Version 1.0.1 records a migration fix for lost dependencies and labels on older JSONL exports. The issue count alone could miss both losses.

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/CHANGELOG.md#L17748-L17752

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/CHANGELOG.md#L16108-L16113

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/CHANGELOG.md#L13227

https://www.dolthub.com/blog/2026-10-23-beads-birthday/

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/CHANGELOG.md#L12363

**Where is a claim exclusive?** In the December snapshot, Beads worktrees normally share one workspace. The Dolt implementation retries conflicting claims and verifies ownership. Across synchronized replicas, the documented lease stays local even when the issue's assignee becomes visible elsewhere. The safeguard against reclaiming a peer's lease requires a configured replica identity. A shared history alone cannot settle a race to dispatch the same issue on two disconnected replicas.

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/docs/reference/worktrees.md#L6-L13

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/internal/storage/dolt/issues.go#L353-L404

https://github.com/gastownhall/beads/blob/4c21ddec803fe9c9c36e23d4605b0eade98af753/docs/multi-agent/federation.md#L192-L217

## What can stay local?

**One controller.** Nanoevolve can prepare prompts and worktrees for an external launcher. A headless command reads the prompt and returns a reply. The controller can ingest and judge the resulting change. Its program database appends candidates to a locked JSONL file outside the target repository. That lock protects appends. It supplies no claim on the work of producing a candidate.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/README.md#L5-L17

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L213-L219

**Existing tracker.** OpenAI's Symphony draft keeps prompt and runtime policy in the repository's `WORKFLOW.md`. Sections 7.4 and 8 specify one authority for dispatch, reconciliation before launch, and restart from tracker and filesystem state. A separate persistent scheduler database is optional. The spec gives no basis for running two independent dispatchers over the same issue pool without coordinating their claims.

https://openai.com/index/open-source-codex-orchestration-symphony/

## One task protocol across machines

**Nanocode source.** The same board logic reads directory events or a PostgreSQL log. The CLI selects one store using `NC_BOARD_DIR` or `NC_BOARD_SQL`. The PostgreSQL startup migration prepares tables. We found no transfer of existing directory assignments in that path. The SQL client can wake on notifications and reread on a timer. The [launcher history](2026-12-14-git-history.md#3-nanocode-assigns-work-before-spending-inference) shows the move to claiming before starting a command. The [hosted dispatcher](2026-12-15-distributed-execution.md#which-claim-does-the-replacement-hold) can reserve a launch before the worker acquires the task.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L44-L86

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L919-L1002

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L1180-L1198

**What ends the assignment?** The published `nc-board run` example wraps `claude -p`. It sets `--on-exit release` to return unresolved work. The default mode can mark it done on exit zero. The [launcher and host take different paths](2026-12-15-distributed-execution.md#which-claim-does-the-replacement-hold).

**Which messages matter?** The agent instructions use replies for progress, labels for artifact references and child tasks for follow-ups. The board runtime also supports steering. Its finish path checks the claim and rejects completion while steering messages await acknowledgment. A CLI reply uses a separate operation. Acknowledgment still leaves the judge to verify the correction. The CLI's default `init` grants everyone all board capabilities, including management.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/SKILL.md#L12-L48

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/board-fold/src/lib.rs#L680-L689

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/board.md#L30-L36

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L412-L429

## What survives moving an agent?

**Session versus workspace.** Nanocode's GateLog journals a session on SQLite, PostgreSQL or Cloudflare Durable Objects. Its release account describes keeping the model loop apart from native tool execution on remote machines called Hands. Nanocode reports production use in Paradigm's Centaur and Tempo's private Pyramid. The public design for moving Pyramid thread functions from OneLog to GateLog concerns session recovery. It does not document a task board migration or identify Pyramid's full deployment.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/README.md#L11

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/README.md#L47-L72

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/README.md#L84-L101

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/thread-scope-on-gatelog.md#L1-L22

**Nanocloud on December 11.** The Kubernetes service uses PostgreSQL to assign partitions to replicas. Sessions on a scope's hosted Hand share its workspace. A native Hand serves its chosen directory. A turn can request a change of Hand while no turn is queued or started. The switch increments the session epoch and changes routing. The API documents an unknown outcome for a dispatched call whose result cannot be recovered after a disconnect.

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/README.md#L1-L25

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/docs/API.md#L148-L174

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/crates/nanocloud/src/api.rs#L37

**Which children survived?** This snapshot documents direct subagents for Claude sessions and says a late child result waits for another turn. The service checks for running children before idle shutdown, yet both stop and disconnect paths request cancellation. Restoring the parent's journal can recover records of children whose work still needs reassignment.

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/docs/API.md#L197-L199

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/crates/nanocloud/src/platform.rs#L173-L201

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/crates/nanocloud/src/platform.rs#L895-L907

## What did the Cloudflare swarm finish?

Nanocode's release account describes stateless Workers running the harness and Durable Objects storing session journals. It also lists a Vercel Workflow deployment, which we did not assess. The durable-cloudflare repository describes the default split deployment and a separate swarm Worker configured for up to 10,000 remote subagents. The following experiments exercised different paths.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/README.md#L148-L161

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/README.md#L17-L25

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/worker/swarm.ts#L19-L27

**Live, November 13.** The team's log reports two runs of 1,000 remote children. The script asks each child for a string containing its index. The parent waits on eight IDs at a time and counts terminal states. The log reports parent memory resets when polling 256 at a time and provider rate limits during the runs. Both the size of the wait and the provider's capacity mattered. The script measures orchestration and supplies no engineering acceptance test.

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/DECISIONS.md#L270-L272

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/scripts/swarm-live.mjs#L17-L18

**Local mock provider, November 15.** In a run with 10,000 leaves and 100 coordinators the team reports zero lost leaves. A separate 2,000-leaf test passed a restart after completion. When interrupted during spawning, all 40 coordinators finished but the mock saw only 3,934 of 4,000 expected leaf calls. Interrupting mid-turn yielded 43 coordinator completions and 3,896 leaf calls. A missing call cannot be converted directly to a count of missing workers. These are historical run reports. We found no matching rerun establishing the result on the release build.

**What the harness checks.** With sharding enabled the script tracks root children separately from the mock provider's leaf identifiers. It restarts the local runtime and checks for missing completions and repeated calls. The global index lets the mock notice missing leaves that a parent listing only coordinators would miss. For a coding campaign the corresponding evidence would be each original assignment's result and revision, checked by its judge.

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/DECISIONS.md#L901

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/scripts/hillclimb.mjs#L295-L358

## Who operates shared execution?

**Self-hosted control.** Centaur's deployment guide places the API and durable state over PostgreSQL, with Kubernetes sandboxes running CLI harnesses. It supports local k3s and external managed PostgreSQL. Slack is one client. When the workflow handler restarts, completed steps can return cached values. A [batch assigns distinct sessions and returns individual outcomes](2026-12-14-git-history.md#7-centaur-has-a-concrete-parallel-review-primitive). Review the failed member's obligation before proceeding. The examples establish an implementation and deployment choices, with no measurement of operator time saved.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/README.md#L18-L26

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/architecture.mdx#L26-L41

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/architecture.mdx#L92-L100

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/deploying-in-production.mdx#L542-L547

**Team orchestration on hosted sandboxes.** Ramp's January Inspect account describes running alternatives in separate Modal environments and recommends giving the parent tools to start and check sessions. Modal describes periodically refreshed filesystem snapshots, session locks and queues for client prompts. Those coordinate access to a session. Neither account establishes exclusive ownership of a shared coding task across sessions, or a productivity gain from launching competing copies.

https://builders.ramp.com/post/why-we-built-our-background-agent

https://modal.com/blog/how-ramp-built-a-full-context-background-coding-agent-on-modal
