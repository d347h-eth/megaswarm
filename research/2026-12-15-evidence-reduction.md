# Which reports can the lead leave unread?

December 15, 2026 · SW-04 · Supports “Assignments and handoffs” in `operation.md`.

**Our synthesis.** One agent can use a script to identify the failing tests. Deciding whether two failures have the same cause may require reading both traces. Split independent investigations and keep each verdict accessible even after one owner takes both failures.

**Try removing one result.** Suppose a build requires 300 test cases. Replace case 204's report with a second copy of 117's. There are still 300 reports, but only 299 distinct cases. The summary should name 204 as missing. If a retry of 117 passes after a failure, the lead needs both attempts. A group such as “12 timeouts” should lead to the 12 case IDs, then to each attempt's build, input and timeout record.

## What one script can do

Nanocode's December 4, 2026 Code Mode example counts lines containing `ERROR` in 20 files and returns the counts and leader, `gateway` with 47. The example measures how much text reaches the agent. It offers no comparison of swarm outcomes.

**Size check.** The article reports 1,285,645 bytes reduced to 689. Using the displayed paths and setting every other error count to zero still gives 833 bytes for the compact JSON array of `path` and `errors` pairs, 43 for the repeated winner and 18 for the enclosing object with `top` and `counts`. Our synthetic minimum is 894 bytes. The exact saving remains unresolved.

https://nanocode.xyz/experiments/code-mode-is-necessary (The Log Benchmark)

## What a successful wait can hide

**Nanocode 1.0.** Paradigm's December 15 Code Mode example starts three workers with an `output_contract` for `passed` and `patch`. The parent collects only completed outputs. It removes every ID outside `pending` and `running` from its wait set. The release treats `closing` as active too. The snapshot reviewed here follows the release tag by one README-only commit.

https://www.paradigm.xyz/writing/nanocode (Code Mode, figure B)

https://github.com/nanocodexyz/nanocode/blob/861875010af41e2a7c92ffddaa5c763fac154547/crates/runtime/subagents/src/model.rs#L326-L355

**Our three-worker check.** Suppose one worker completes with `passed=false`, one fails and one is closing. The illustrated loop would return only the first report and stop waiting. A lead needs the failed test, the failed attempt and the outstanding ID to decide what to fix, recover or keep waiting for.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Source walkthrough.** Suppose two Nanocode agents are running. As soon as one finishes, `wait_agent` can return both rows with `timed_out` false. When the second finishes, the next wait can omit the first agent's previously delivered `status.output`. Retrieve it with `list_agents` including completed agents and outputs. Check the agent ID and completion revision before using it. Task text is a poor key. The wait shortens it to at most 160 bytes without marking the cut in that field (`crates/runtime/subagents/src/tools.rs:444-464,2483-2501,2625,2699-2714`, `crates/runtime/subagents/src/runtime.rs:2294-2341,8878-8895,8915-8959,9730-9742`).

**Truncation.** Code Mode marks the missing middle of oversized text and records truncation independently of success. For a wait inside a script, the simulator expects one further completion request to reach the parent after a cut, zero after a full delivery. This check cannot detect a script that prints only passing cases (`crates/runtime/code-mode/src/code_mode/output.rs:5-60,138-160`, `crates/runtime/code-mode/src/code_mode/mod.rs:2273-2285,2996-3023`, `bin/nanocode-sim/src/agents.rs:1219-1221,1414-1463,1648-1696`).

**Conflicting attempts.** In Nanocode's separate [distributed check](2026-12-15-distributed-execution.md#how-one-nanocode-check-could-run-twice), the merger preserves a failure if it sees both verdicts. Collection can end after one result per ID, leaving a contrary attempt unseen. Even with both rows, the CPU total counts only the retained row per ID (`scripts/fanout:290-311,582-617`).

## When the records need judgment

https://github.com/gakonst/nanocodex-rlm/tree/36be57b5eeacbb57ef5c8b226043abf50f3df3a9

**Experiment policy.** In the OOLONG-Synth calibration, workers classified questions in disjoint chunks. The lead's instructions required checking the partitions and reconciling processed and per-label totals. These totals can balance even if a worker counts one record twice and skips another (`src/config.rs:9-22`).

**Enforcement.** The runner limits active children and total sessions. It returns each report as text and records its byte count on completion. The lead must check the contents. The root has a timeout. The child waits here have no shorter deadline (`src/tools/spawn_agent.rs:68-96,297-366,426-470`, `src/strategies/recursive.rs:21-35`, `src/strategies/mod.rs:19-31`).

**Reported result.** The lead had 420 seconds, up to 32 worker sessions and at most 16 workers active together. Cases `17000244` and `18000229` scored zero waiting on one worker each. In `18000214` the lead recovered from a faulty script and ran out of time even after 31 workers and repairs finished. Shorter child deadlines and spare sessions for retries were proposed for a later experiment (`THREAD_NOTES.md:336-376,395-409,523-544`).

Across 36 cases the authors reported a mean of 0.7234 against 0.6732 for the stock agent. The paired 95% interval for the gain included zero. The 128K group regressed and the 256K group missed the target. The same binary was attributed to several source revisions. This calibration cannot establish a coding benefit on unseen tasks (`THREAD_NOTES.md:158-206,351-376,425-444`). We inspected source and reports without running upstream code.
