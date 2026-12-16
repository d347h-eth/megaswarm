# Which limit stops the next worker?

December 16, 2026 · Evidence for [funding the next wave](../infrastructure.md#can-we-fund-the-next-wave).

We traced launch decisions, cost records and retries in the pinned sources. The launch examples are predictions from code. The reservation exercise is our proposal. The [cost comparisons](#what-the-cost-comparisons-measure) use published results. We ran no upstream workloads and verified no provider invoices.

## Can siblings pass the same spending check?

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Direct delegation.** Nanocode's default spawn policy rejects explicit dollar budgets. When enabled, both immediate and queued spawns check a positive request against the lowest recorded limit on the caller and its ancestors. With a single $10 parent limit, two $8 requests could each pass. The check ignores spending to date and sibling commitments. The tool description assigns subsequent enforcement to the host. We could not verify a deployed host doing that (`crates/runtime/subagents/src/policy.rs:28–40`, `tools.rs:1134–1141,1378–1382,1611–1638,1917–1925`, `runtime.rs:5982–6004` in the same directory).

**Hosted dispatch.** A separate planner counts pool members and pending launches, skipping those already represented in the pool. It charges each proposed start before considering the next. The default assigns one unit per subagent and limits concurrent allocations to four per member, eight per project and eight overall within that root's pool. Removing a closed agent frees its unit. The planner never reads cumulative model spend (`crates/core/dispatch/src/lib.rs:251–274,311–435`, `crates/runtime/dispatcher/src/lib.rs:170–181,332–370`, `crates/runtime/subagents/src/hosting.rs:34–70,133–151`, `pool.rs:108–152`).

**How many retries?** The default limit counts two claims per launch record. Suppose both claims expire without placing a worker. In one pass the planner can propose cancelling the record and creating another for the same available task (`crates/core/board-fold/src/lib.rs:955–980`, `crates/core/dispatch/src/lib.rs:168–208,343–387,400–435,487–511,526–534`).

**What can we add up?** The cost ledger counts unpriced model steps and unpriced machine placements separately. It counts a step with the same key and payload once. Changing usage under that key is an error. An agent total includes descendants. Two commits from one turn can each show that turn's whole cost. Sum the agents' own charges once (`crates/core/cost-fold/src/lib.rs:48–85,110–160,327–344,396–408,429–469,513–530`).

The simulator can inject double counting, a skipped child and lost task inheritance. It redelivers existing records and checks totals against unique steps. These retries exercise delivery of accounting events. A second paid execution needs its own key (`bin/nanocode-sim/src/cost.rs:30–76,297–307,476–524,695–723`).

## When can a wave exceed the limit?

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

**Native runner.** Give Nanoevolve's fresh toy target just one extra setting, `budget_usd = 0.25`. Two slots are free. Each shell agent writes a fictional $0.25 cost. The runner checks reported spending before each launch. It fills both slots before collecting either result. The first return stops refills. Recording both brings the total to $0.50. Setting `max_programs = 1` would stop the second launch because that counter advances immediately (`tests/e2e.rs:17–46,70–84,107–119`, `src/run.rs:75–154`).

**Who incurred it?** Native audit cost joins the writer's total even when review uses another model. An optional per-model limit checks that combined amount by writer label. The optional concurrent analyst returns lessons without recording its session cost there. The runner adds evaluator charges from `eval_costs.jsonl` when readable, falling back to stored evaluation costs otherwise. Missing subprocess prices become zero. External ingestion takes elapsed time and leaves the writer's cost at zero (`src/run.rs:27–60,181–199`, `src/engine.rs:223–235,323–350,744–788,949–978`, `src/db.rs:76–96,298–311`, `src/select.rs:22–26`, `src/agent.rs:179–218`).

**External planner.** Set `budget_agents = 4` with default sizing, no rotation and an eligible model. Suppose the first three workers raise the best eligible score from 100 to 102. Three is below four, so the 2% gain doubles the next wave to six. The planner records nine plans in total even if the caller launches none of the second six. One winner could trigger the increase. The rule cannot tell what an extra worker contributed (`src/swarm.rs:34–52,124–190`, `src/engine.rs:617–651`). See [the separate controller simulation](dst/nanoevolve.md#dst-20--simulating-the-search-controller).

## What does finishing a turn free?

https://github.com/gakonst/nanocodex-rlm/tree/36be57b5eeacbb57ef5c8b226043abf50f3df3a9

**Reported calibration.** The Nanocodex team describes a one-level classification run limited to 32 workers in total, 16 concurrent and 420 seconds for the root. It reports three zeros from running out of time and no deliberate reserve for retries. The team proposed shorter child deadlines and a reserve for the next experiment. Recorded source revisions changed under an unchanged binary. The study establishes no coding gain from reserving capacity (`THREAD_NOTES.md:336–376,395–409,425–444,523–553`).

**Published harness.** A new child takes a concurrency permit and consumes an ID before construction. Returning the permit leaves the counter advanced. After 32 successful starts, the lead can still prompt a retained worker using a permit. A fresh 33rd child fails even with every permit free (`src/config.rs:93–107`, `src/tools/spawn_agent.rs:77–108,292–360,419–450`).

## Whose calls slow down?

https://github.com/nanocodexyz/durable-cloudflare/blob/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1/DECISIONS.md#L270

**Live report.** In two 1,000-child experiments the team reports HTTP 429 responses spreading completions into waves. It quotes $0.43 for the root and $0.46 for the children without breaking costs down by run. The task was to return indexed strings. The script sums child costs with zero for missing prices. These figures illustrate what a worker-only estimate could miss (`scripts/swarm-live.mjs:17–18,35–50`).

**Local mock.** With the rate limit enabled, an accepted speculative duplicate consumes another permit even though the script excludes it from child call counts. Starting the timer while queued behind a retry delay could send two requests about 36 ms apart. The team reports zero speculative duplicates in a 2,000-agent test after changing when they could start (`DECISIONS.md:595–606`, `scripts/hillclimb.mjs:129–150,179–200` at the same pin).

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Client controls.** Clones share a Claude client's admission state. Separately constructed clients have their own. With eight requests awaiting responses, a first HTTP 429 or 529 reduces the limit to four. A retry delay can pause admissions. Accepted requests under load gradually expand the window. The speculative timer starts after admission and a duplicate needs a free slot (`crates/backends/claude/client/src/lib.rs:165–174,2913–2916,2970–2975,3409–3439`, `admission.rs:30–128`, `crates/backends/claude/src/agent/request.rs:608–630`). The Codex client's retry classifier treats exhausted credit as terminal and can retry rate limits (`crates/backends/codex/client/src/transport/api_error.rs:11–49,161–175,264–284`).

## A reservation under contention

**Proposed exercise.** The cap is $40. The planner and workers have spent $12. Outstanding jobs could still cost $8. Reserve $10 for recovery and final checks. That leaves $10 for new work. If a probe needs up to $6 for investigation and $2 for a writer to check the finding, fund one.

Submit two such requests at once through the shared launcher with a mock provider. Only one can reserve the full $8. Its writer's $2 comes from that reservation. Record the outcome before starting either session. Test a lost acknowledgment while the reservation is held. See [how a planner can propose six starts with one left](#when-can-a-wave-exceed-the-limit).

## What the cost comparisons measure

Evidence for [comparing a swarm with one agent](../operation.md#is-the-swarm-helping).

**Repository construction.** Across four comparisons using the same model for solo and team runs, teams finished 1.2–4.7 percentage points ahead on hidden tests at 2.6–3.8× the estimated inference cost. Solo agents led at the $3 checkpoint in all four comparisons.

The authors tested GPT-5.6 Sol on 30 random NL2Repo tasks and three Sol generations on 30 random ProgramBench tasks. They compared mean test scores when agents stopped and scored snapshots at common spending levels, pricing all generations at GPT-5.6 Sol rates. They reconstructed some snapshots from recorded edits.

On 10 of 30 ProgramBench tasks the gain changed sign across two GPT-5.6 Sol comparisons. Worker reasoning effort also changed on 15 tasks. On harder tasks, prompting one agent to probe the reference recovered much of the gain with GPT-5.6 Sol, with little benefit on the later models. In extended runs, restarting solo sessions from the same code helped early. Of three selected hard cases, the clearest late team advantage at equal cost came on `delta`, chosen in part for its large earlier gain.

https://arxiv.org/html/2611.33893v1 (sections 2–5, tables 3–5, appendices A.2, C and E.1)

**Nanocode, December 4, 2026, preliminary.** The team reports 66.2% with subagents off versus 64.1% stock on 49 common Terminal-Bench CPU tasks with GPT-6.2 Sol at max effort. The reported $1.73 versus $3.18 per pass are figures for the respective runs. The article gives no cost comparison restricted to those 49 tasks. The disabled run had reached 181 of 260 trials.

https://nanocode.xyz/experiments/measuring-the-harness (Subagents and Effort)

We counted 200 passes, 109 failures and one error across 310 distinct task and repeat pairs in the later public Sol run. This is one configuration on 62 tasks. It cannot settle the earlier on/off comparison.

https://github.com/nanocodexyz/nanocode-eval-results/blob/69c8a2938515cecd828bb4acededd970a3b6958d/data/nanoeval/runs/731a3429-nanocode-gpt-6.2-sol/attempts.jsonl

## What activity counts miss

**Unfinished reconciliation.** The Nanocodex recursive harness notes report three zero scores when the lead ran out of time, once with 30 of 31 workers finished. The calibration missed its target and recorded changing source revisions for an unchanged binary. This was long-context classification, with no held-out coding result. Budget for the slowest necessary reply and reconciliation.

https://github.com/gakonst/nanocodex-rlm/blob/36be57b5eeacbb57ef5c8b226043abf50f3df3a9/THREAD_NOTES.md#L336-L444

**Misleading scale.** Commonware's four nearly simultaneous PRs formed a dependency chain. Sixteen PR descriptions shared one session reference. Neither PR count nor co-author trailers measure parallel agents. See the [session and commit evidence](2026-12-14-commonware.md#assistant-use-parallel-work-and-organizational-practice).
