# Which limit stops the next worker?

December 16, 2026 · Evidence for [funding the next wave](../infrastructure.md#can-we-fund-the-next-wave).

We traced launch decisions, cost records and retries in the pinned sources. The worked examples are predictions from code. We ran no upstream workloads and verified no provider invoices.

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
