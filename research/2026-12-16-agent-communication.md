# Which agent needs to hear this before handoff?

December 16, 2026 · [Choosing a topology](../coordination.md#choose-a-topology) · [What each agent sees](../coordination.md#what-each-agent-sees)

**Our synthesis.** Send a live message when a peer can act on it before the next handoff or would otherwise keep working under an obsolete assumption. Send a reproducible discrepancy to its owner. Take conflicting assumptions to the planner responsible for both sides. Publish the ruling once, notify affected workers and check its effect. Leave routine status to the completion report.

We checked team accounts, Git history, source, fixtures and published run records. We ran no upstream code.

## When can a worker go directly to a peer?

**Goempo's account.** Workers asked for changes across package boundaries by directed messages. The replay worker sent mismatching calls to the precompiles owner. The lead retained reassignment and publication. [Cursor's browser team](2026-12-16-swarm-topologies.md#planning-and-reconciliation) instead routed a worker's handoff to the requesting planner, which could revise the plan as results arrived. Different projects and workloads leave the faster route open.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L76

**Our reconstruction.** Times are Git committer timestamps on November 17, 2026, in UTC. We lack the message itself and its delivery time.

1. **02:26:36.** The progress record names the recipient (agent 5), block 4,165,889, transaction 0, the target and selector `0xa1b3f4a9`. The suspected gap was missing handling for that call.
2. **02:36:23.** Four commits later `dd8b16ec` adds the handler and a replay fixture matching that block and selector. The fixture records 35,574 gas used. The test checks storage and logs, but skips its gas comparison for this top-level call.
3. **03:43:10.** The progress log reports agreement through 4,165,926 on `d3b6743` and a discrepancy of 100 gas on a different selector at 4,165,927. We count 17 commits in `dd8b16ec..d3b6743`. The record supports the handoff, leaving the contribution of any single edit open.

https://github.com/gakonst/goempo/blob/232a62940ba63bbb5ac4195488867653e7393edf/FRONTIER.md#L31

https://github.com/gakonst/goempo/blob/dd8b16ec4da8776d22a565972e84ecb56420b10e/internal/tempo/precompiles/testdata/mainnet/t0_2_vc_a1b3f4a9_4165889.json#L6-L25

https://github.com/gakonst/goempo/blob/a4aa4e65a79a26bea808f4d1043f3b9decf09d27/FRONTIER.md#L42

Under `internal/tempo/precompiles/` at `dd8b16ec` see `validator_config.go:370–374` and `replay_test.go:185–213,251–257`.

**Our split.** Keep the end-to-end comparison with the finder. Give the owner the failing input, revision, expected and actual effects and the next check waiting on it. If the repair would change what peers may assume, escalate that decision before changing callers.

## Does a live channel pay?

**Samway et al.** In asynchronous ProgramBench teams, the lead already received terminal outputs. The experiment added messaging among active agents, including the lead. With delegation across planning, implementation and verification and a cap of five workers, the authors report these differences from the same teams without the tool (200 tasks, three trials, paired 95% intervals in reward points).

- With GPT-5.6 Sol throughout, reward changed by +0.4 ± 1.2. Workers sent the lead 14.2 messages per task and one another 0.7.
- With GPT-5.6 Luna throughout, reward changed by −7.1 ± 2.3. Those counts were 10.4 and 0.3. The harness rejected 50% of worker calls to the tool against 1% for Sol, often for argument or addressing errors.

This comparison cannot isolate peer messages or blame the loss on rejections. A frequent question asked where to find the reference after a build overwrote the working copy. We would supply the location at launch. On matched tasks, compare rejected sends, avoided rework, time to acceptance and total spend with and without live messaging.

https://arxiv.org/html/2610.17471v1 (§§3, 8, C.10 Table 6, D.3)

## When does writing once help?

**Our recount of Destefanis and Aste.** On two synthetic Python tasks with Claude Sonnet 4.6, requiring shared files by instruction had opposite effects. With eight agents, mean output tokens fell from 288,735 to 167,834 (−41.9%) for a specification split among agents. They rose from 220,011 to 241,366 (+9.7%) for a chain of steps already producing files.

We filtered `agent_count=8` and averaged `total_output_tokens` by `artefact_policy` (`allowed` versus `mandatory`), pooling all splits and team structures, 90 runs per arm per task in `data/{family-1-full,family-2-full}/master/runs.csv`. The tasks had only four parts. The main collection allowed reads outside the workspace, including other agents' prompts. These counts describe generated tokens. They establish no billing or quality advantage.

https://arxiv.org/html/2608.16801v1 (§§3–6, 9–10)

https://github.com/giuseppedestefanis/when-agents-coordinate/tree/2dd7e8db9f7ef2231df7a7a2b637b9c022d3f0b8/data

**Did a broadcast reach anyone?** In a separate sixteen-step chain with files allowed, we joined `runs.csv` to `edges.csv` by run ID under `data/h8-16agent/master/`. Across 20 runs each at eight and sixteen agents, message events stayed nearly flat (939 and 936). Broadcast labels rose from 247 to 679. Twelve sixteen-agent runs had no messages classified as addressed to a specific agent. Ten had only broadcast labels. All twenty show a workspace read after a peer write to that path. For example, in `a16-peer-allowed-r02` agent 4 created `resolve_customer.py` and agent 5 read it later (edges 210 and 217 by CSV line).

**Source check.** Section 4 describes twelve runs as coordinating by broadcast alone. Its parser normalizes labels such as `team` to `*` and counts sends. The released server says a message was delivered even when the store flagged an unknown recipient. Polling requires an exact match with the agent's ID. Under that code a send to `team` would reach no ordinary `agent-N` inbox. We cannot confirm the historical runtime or exclude other channels. The graph records attempts. Likewise, the paper's “introductions” are first contacts inferred without message content.

https://github.com/giuseppedestefanis/when-agents-coordinate/blob/2dd7e8db9f7ef2231df7a7a2b637b9c022d3f0b8/agent_comms/message_protocol/store.py#L116-L163

At the same revision under `agent_comms/` see `runner/workspace.py:59–77,128–151,268–295`, `task_generator/instance.py:170–177`, `message_protocol/server.py:51–76`, `parser/build.py:146–181` and `parser/addressing.py:70–75,104–117`.

**Our decision.** Publish a shared fact once if many peers are restating it. Where the deliverable already carries the handoff, test whether a second record changes anything. For a critical broadcast, match each intended recipient to the action or check it changed. Count repeated sends separately from first contacts and check how much work recipients had to redo.

## Which workers must apply a shared ruling?

**TempoLang.** A December 2 ruling named two scoring scripts. When the ruling was recorded at `92e170c9`, `xe_box.sh` already treated a memory limit reached by file cache alone as valid. The other still disqualified runs with a positive `max` event count. Four commits later `960c5a0b` updated `mio_sum.py` and added a test comparing eligibility across seven examples. The record shows different implementations. It cannot tell us who heard the ruling.

https://github.com/tempoxyz/tempolang/blob/92e170c942422c5a401f2fa7cd9e422a7c3b6381/docs/engine/disk_budget.md#L187-L193

https://github.com/tempoxyz/tempolang/blob/960c5a0b8da23c3447bda226338c6e14a4d73a00/tests/harness/guards.sh#L431-L484

**Our control.** Give both owners the same example. A peak of 6 GiB of anonymous and shared memory under a 24 GiB cap with 120 limit events and no out-of-memory event should remain eligible. Also ask whether the 90% threshold uses the raw value. Both scripts round first. At 89.99% both would round to 90.0% and reject a run that passes a literal comparison. Agreement leaves that interpretation to the rule owner.

Under `scripts/engine/` see `xe_box.sh:152–189` in both trees and `mio_sum.py:279–296` then `282,319–344`. [Revisit decisions made under the previous rule](../methods/competitive-implementation.md#when-the-evidence-changes).

## Can an urgent change leave an older task queued?

**Nanocode source prediction.** A peer can send findings. The worker prompt says to continue without waiting for a reply to a queued send. Replacing an assignment requires an authorized `delegate` message. Suppose the lead sends two distinct delegations to a running child. Assume a steerable turn, successful deliveries, no recovery or closure and capacity for a follow-up.

1. The lead sends assignment A with deferred priority and gets `queued`.
2. A later urgent assignment B steers the active turn and replaces its task. A submission under the original instruction revision would now be superseded.
3. When the revised turn finishes, A is still queued. It starts separately and replaces B with the older text under a newer instruction revision. An urgent message changes delivery order. It does not withdraw a pending assignment.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/runtime/subagents/src/harness.rs#L776-L819

Under `crates/runtime/subagents/src/` see `model.rs:191–197,239–255,282–293,357–362`, `task_tree.rs:95–109`, `harness/turns.rs:19–70,86–98,139,229–249`, `harness.rs:872–895,1008–1013,1088–1105` and `runtime.rs:2545–2560,2583–2621,2945–2952,3032–3051,7041–7075,8695–8707`.

**What counts as a duplicate?** A resumed tool call can reuse a receipt matching sender session, recipient and call ID. A new call with the same text can create a second message (`tools.rs:2197–2249`, `runtime.rs:8449–8477`, `message.rs:161–194`). Give affected owners the current decision and what it supersedes. Retire superseded assignments. If an obsolete turn can still run, [hold affected work](../operation.md#when-should-the-lead-interrupt-the-rider) until the verifier sees the current ruling applied to the combined revision. [Acknowledgment alone can mislead](2026-12-15-supervision.md#one-ruling-two-possible-answers).

## Can quiet reviewers still see one another's answers?

At the same Nanocode pin, suppose an agent completed a proposal and is working again. A peer in the same task tree with `list_agents` can see the running entry and previous `last_output` by default. Setting `include_output=false` omits that output, but the shortened task remains. For [independent discovery](../coordination.md#what-each-agent-sees), try marking one disposable result and see which peers can read the marker in their own sessions. Check shared files too. Withhold peer conclusions until each reader has committed to an answer.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/runtime/subagents/src/runtime.rs#L2367-L2388

See `runtime.rs:2804–2842,2862–2879,7053–7075,9687–9688` and `tools.rs:396–409,2540–2606,2811–2825`. We found no trace establishing either Nanocode scenario in a live campaign.
