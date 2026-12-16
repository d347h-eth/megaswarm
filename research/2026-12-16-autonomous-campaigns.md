# What should wake a coding swarm?

December 16, 2026 · Evidence for [“Should the swarm wake again?”](../operation.md#should-the-swarm-wake-again).

## From alert to recovery

**Reported production workflow.** Earlier automation left engineers searching Slack for unresolved cases. OpenAI's Performance Factory tracked over 1,700 investigations in just over three months, with causes identified in over 600 cases. Neither count measures repairs.

1. An alert opens a task that stores findings and status. The dispatcher assigns ready steps to Codex.
2. A separate session challenges the diagnosis. When image requests still failed after a file lookup service recovered, the reviewer reopened the investigation.
3. If the diagnosis holds, Codex proposes a patch for review. Comments can wake an agent. An engineer decides what ships.
4. Deployment wakes a verifier. Recovery closes the task. Partial recovery closes it and opens another for the remaining slowdown. No improvement reopens investigation.

**Shared failure.** An agent checks logs daily. One tool error blocking several investigations prompts a repair task. After human review and merge, the team tests whether agents can pass that step.

https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/ (November 19, 2026, introduction, “Dispatch loop that assigns work”, “The first workflow” and “Turn recurring failures into self-repair”)

**Limits.** These are successive turns. The account leaves parallel investigation of one case, exclusive claims across alerts and repair of the image failure unverified.

## When review keeps restarting

**Reported practice.** On Claude Code pull requests, parallel agents search for defects and another group votes on findings. An open finding blocks merge until fixed or dismissed with a reason. An agent's fix can trigger another review. One author stopped the loop on a CLI change after more than 50 rounds overnight. The team reports suppressing repeat findings, narrowing later passes to new changes and asking the author to reconsider after three rounds. The account describes a prompt at that point, with no evidence of a forced stop.

https://claude.dev/blog/solving-code-review-at-anthropic/ (October 15, 2026, “Layer by layer” and “How we make the reviewer better”)

**Across pull requests.** The December follow-up describes PR Steward waiting for a broken main branch to recover before updating affected branches. Separately, the product documentation warns that reverting a fix can elicit the same patch again. It advises stopping the agent first.

https://claude.dev/blog/our-prs-doubled-every-45-days/ (December 8, 2026, “From approval to merge”)

https://code.claude.com/docs/en/pr-steward-pull-requests (read December 16, 2026, “Undo a fix that PR Steward pushed”)

## Could the next round duplicate a worker?

We inspected two separate implementations without running them. Neither establishes how the teams above schedule work.

**Nanocloud.** Advancing a schedule and queuing its turn share one conditional write. Two accepted webhooks with the same body can queue two turns. Pausing blocks future ticks and hooks but leaves queued turns and permits manual runs. In a Claude session a child can still be working on a repair when the parent turn ends.

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/crates/nanocloud/src/platform.rs#L111-L123

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/crates/nanocloud/src/platform.rs#L1140-L1152

https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/docs/API.md#L195-L199

**Centaur.** Its PR manager ignores CI events for superseded commits. While a claim on a PR and commit holds, another failing result skips the fix turn, but a passing result can still trigger a merge check. The test expects one merge call after a later check succeeds on an already evaluated commit. The claim helper proceeds on store error, so this check alone cannot guarantee exclusivity.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/services/githubbot/src/pr-manager.ts#L426-L491

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/services/githubbot/src/pr-manager.ts#L150-L158

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/services/githubbot/test/pr-manager.test.ts#L580-L626

**Proposed check.** In a disposable run, deliver the same failure twice while a repair is underway. Expect one writer. Stop dispatch, confirm the writer has stopped, revert the patch and deliver the failure again. The lead should retain that evidence without restarting the rejected repair.

## One start for two weeks of work

**Reported staging campaign.** For the Claude Docs launch, Vivek Nair left a coordinator session running, delegating to subagents. Reversible fixes went to staging for another load test. Schema changes needed his approval. Claude tried shrinking a cache and dropped the change when a rerun implicated a different cache. Further profiling led to copy-on-write. The account describes continuous work toward a launch date and gives no evidence of recovery after a coordinator restart.

https://claude.dev/blog/chaos-loop-claude-docs-launch/ (November 17, 2026, “The chaos loop” and “A diagnostic loop”)
