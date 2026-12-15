# Nanocode

## DST-01 — Virtual execution and durable agent sessions

**When does the system owe the caller a result?** Our synthesis is to have the verifier record the request ID and the event that makes the work binding, outside the component that can crash. Interrupt just before and just after that event. Inspect reopened state before resubmission can hide a loss.

If the project guarantees recovery only after acknowledgment, a lost unacknowledged request alone does not establish a violation. A stronger promise covering every submission needs an earlier observation. If an external action may already have run, check its receipt independently. A duplicate detector can pass when the action never happened. Where completion is required, check that separately. Without reliable receipts, [report the uncertainty before retrying](../../operation.md#claims-interruptions-and-recovery).

**How much machinery is necessary?** Start by dropping and reopening the component if only the write policy matters. Add a seeded executor when the ordering of concurrent tasks decides which writes survive. Nanocode's simulator checks both attempted submissions and acknowledged turns, and counts external effects independently of the transcript.

Static review of the shallow local snapshot, December 15, 2026. Simulator Rust paths are relative to `bin/nanocode-sim/src/`. No upstream code ran.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

### One turn interrupted before inference

The project wants a seed to reproduce task order and requires agents to report uncertain dispatches. It routes time, randomness, identifiers, spawning and storage through replaceable interfaces and requires stable iteration order (`TIGER_STYLE.md:34-42`, `AGENTS.md:11-17`). The runtime scenario keeps the SDK, Claude client and turn log. A scripted model, simulated transport, keyed tool and in-memory gate store stand in for outside systems (`whole.rs:364-400,454-486,525-533,588-618`).

1. **Choose the case.** For `--scenario runtime --store log --seed 5`, I calculated the inputs from the labeled random streams. After initialization, the first four `whole-shape` draws give one root, two turns and one planned crash at 8,294 ms. There is no stop or cancellation. The network is calm but still delays replies. Selecting `--store memory` would disable crashes (`rng.rs:1-49`, `whole.rs:30-42,223-275`, `network.rs:19-28,46-59,168-200`).
2. **Schedule the turn.** The platform queues spawned tasks. Each epoch uses its own `scheduler N` random stream to pick one ready task per poll. Only when none is ready does virtual time jump to the next timer and wake all due tasks. An earlier crash deadline ends the epoch instead. A tie favors the timer. No timer means stuck. A task that never yields escapes this mechanism (`host.rs:98-127,142-178`, `executor.rs:74-87,167-175,195-251`, `whole.rs:1407-1448`).
3. **Interrupt the prompt.** The client records `turn-0` of `sim-root-0` in `World` before awaiting `prompt()`. The SDK buffers the prompt before submitting to the backend. Hosts without a durable input queue can opt into an immediate write. This simulator opts in and adds a 20,000 ms virtual wait before returning. The existing `prompt-unacked` mutation skips the write and keeps the wait. If the first wait starts before 8,294 ms, the crash falls inside it (`whole.rs:608-618,648-654,751-765,1295-1298`, `crates/core/agent/src/agent/handle.rs:1119-1185`, `crates/runtime/agent/src/gate_log.rs:493-520,776-812,2398-2404,2592-2628`, `crates/runtime/gates/src/facts.rs:2091-2101`).
4. **Judge before retry.** Tasks disappear. The clock, transport, client, observer and committed gate records survive. A fresh runtime tries to reopen the session, falling back to spawning it. Every started turn must still exist. Every turn the client acknowledged after flushing must be `Completed`. The expected failure is `acked_turn_lost` for the missing first prompt. This check covers an attempted submission even if `prompt()` never returned. A store read error also looks like absence (`whole.rs:662-749,803-814,1203-1239,1353-1405,1430-1454`).

The client skips acknowledged and failed turns, reuses outstanding IDs and limits retries on `Pending` to eight. A failed turn alone need not fail the seed. The verdict takes the first recorded violation or an error from the run (`whole.rs:816-853,867-898,1489-1499`).

### What the next model call can know

That interruption precedes dispatch. For a later interruption, recovering a session ID alone cannot tell whether a tool ran. The gate writer flushes a gated batch before dispatch. Recovery by key can return saved output, establish that dispatch never happened, or supply an unknown result. The simulator’s external tools default to unknown. A replayed Code Mode cell can use journaled results while a missing nested outcome remains explicitly unknown (`crates/runtime/gates/src/writer.rs:1095-1105`, `crates/runtime/gates/src/open.rs:419-480`, `crates/runtime/gates/src/effects.rs:12-30`, `whole.rs:409-414`, `crates/runtime/code-mode/src/code_mode/replay.rs:1216-1229,1253-1259`).

The scripted model can request `sim_effect` with a stable key. `World` rejects a second execution per key. Later requests are checked for tool/result pairing and earlier acknowledged prompts and answers. A count of zero can still pass. The separate `write_set --subject runtime` judge also checks for an unknown-outcome notice when a result was lost, but searches the last request for a shared marker, so one notice can cover several losses. The `durable` scenario separately models owners, fences and garbage collection (`server.rs:203-245,417-490`, `world.rs:99-109`, `writeset/real_runtime.rs:1220-1289`, `durable.rs:787-855,1086-1119`).

### Replay and review

The proposed comparison uses the same pinned build, default transport and local children.

```text
nanocode-sim --scenario runtime --store log --seed 5 --verbose --twice
nanocode-sim --scenario runtime --store log --seed 5 --verbose --mutation prompt-unacked
```

Keep the full invocation, shape, virtual timestamps, crash and reopen lines, first violation and digest. `--twice` repeats only a passing first run with a shifted clock origin. A changed trace digest or second failure triggers a first-difference report. Repeat a failing invocation separately. `NANOCODE_SIM_POLLS` reveals ready sets and choices beyond the hashed events. The mutation command counts **any** failing seed as detection. Require the expected missing turn and inspect read errors before assigning a persistence fix (`main.rs:1261-1297,2357-2376,2391-2400,3119-3137`, `host.rs:77-95`, `world.rs:78-93`, `executor.rs:195-227`).

**Evidence limits.** `bin/nanocode-sim/cfo.sh:110,165-166,1341-1348` declares a 16-seed canary with a random start and retains seed 48 for a lost snapshot answer. I found no matching runtime failure trace. `r2.log:11-18` reports 64 passes for `write_set --subject runtime`, a different workload. None of this measures agent productivity, real storage durability or live provider behavior.

**A narrower check exists.** Despite the simulator-only instruction, an explicit test target contrasts a missing default prompt with a surviving `Running` turn (`crates/runtime/agent/Cargo.toml:10,56-57`, `crates/runtime/agent/tests/gatelog_parity.rs:393-440`).

Nanocode instructs concurrent writers to own separate scopes, pair new invariants with mutations and run focused checks. Its benchmark review rule does not establish separate ownership of this simulator’s judge (`AGENTS.md:11,22,33-36,39-48`).

**Proposed handoff.** Give a missing record to the verifier first if a failed read could explain it. For a confirmed loss, give one writer the reproducible turn and implementation scope. The reviewer retains the scenario and assertions, reproduces the loss, sees the same interruption pass after repair and checks that the planted omission still fails for the intended reason.

## DST-02 — Worker claims, takeover and child agents

**When does a paused worker lose authority?** Hold back its acknowledgment until the lease expires. Deliver it just before a replacement claims the task, then reverse the order. If expiry revokes authority, both acknowledgments must fail. If expiry only permits takeover, the acknowledgment should succeed until the replacement wins. Neither verdict tells you whether the worker already acted.

**What must the verifier remember?** We would reconstruct deadlines from grants and renewals, retain the winning claim ID and track each message through delivery and acknowledgment outside the worker. Fixed event sequences suffice for the rule. Add scheduling and storage faults when a worker can miss a write's outcome and act on stale state.

Static review, December 15, 2026. Simulator paths start at `bin/nanocode-sim/src/` and fold paths at `crates/core/board-fold/src/`. No upstream code ran.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

### Two orders in one seed

Nanocode lets another worker claim a lapsed task. Until replacement, the holder can still acknowledge messages and finish once none remain pending (`docs/board.md:30-36`, fold `stage.rs:34-45,76-81`, `lib.rs:504-529,625-636,680-688,851-874,952-981`, `steer.rs:92-111,131-141`).

**Both cases are predictions from source.** I calculated the first 42 steps of seed 34 from the `board steer` random stream. The driver advances one clock, selects sends, cancellations, restarts or worker steps and feeds events into the production fold. Leases last 30 seconds. Times are milliseconds since setup (`rng.rs:1-56`, `board_steer.rs:25-27,152-190,255-299,406-473,519-581`).

1. **Replacement first.** Worker 1 claims `t1` at 1,910 and reads message 14 at 17,581. Its claim `agent:w1.7` lapses at 31,910. At 35,038 `agent:w3.23` takes over. Worker 1's acknowledgment at 39,728 should get `NotHolder`. Worker 3 reads 14 twice. Its finish at 44,907 should fail because 14 still awaits acknowledgment.
2. **Acknowledgment first.** On `t2`, `agent:w2.21` lapses at 60,694. Worker 2 can still acknowledge through message 33 at 62,942. The replacement `agent:w1.36` wins at 64,457.

**Planted failure.** `heed_from_stale_claim` bypasses the holder check. Worker 1 can clear message 14. Expect `heed: wanted rejected, the fold said Ok(24)`. The judge tracks deliveries by claim and rejects redelivery after acknowledgment or unexplained loss. Pending messages can pass. It trusts the fold's holder, so a wrong grant can supply its own expected answer (`board_steer.rs:63-68,87-93,225-238,301-404,582-596`, fold `access.rs:470-494`, `steer.rs:131-141,165-184`).

### What the other checks add

**Lost or repeated results.** `board` interrupts workers and injects errors before and after appends. Its separate model reconstructs grants and finishes from rows. The judge checks terminal phases, allows one more finish per reopening and compares terminal changes with what the watcher consumed in order. An unsettled write may have landed. The takeover counter includes attempts (`board.rs:774-790,1331-1361,1569-1624,2283-2324,2353-2372,2389-2404,2462-2535`).

**Child results.** With `--subagents-board-lagging`, `agents` checks list and wait answers against the registry with coordination disconnected. The audit disables lag and rejects repeated terminal entries or changes to previously observed results. On a runtime restart it reads both logs at audit time, usually from the same scope. Those reads cannot expose rows already missing from both. The coordinator counts completion after cancellation as late. It can acknowledge a final message the child never saw (`agents.rs:431-518`, `whole.rs:1425-1428,1474-1477`, `boardagents.rs:165-183,318-330,369-450`, `crates/runtime/subagents/src/board.rs:1402-1407,1426-1454`, `crates/runtime/subagents/src/steers.rs:98-136`).

**External writes.** `board` records simulated effects only within the worker's local lease. Its check catches recorded effects strictly after takeover, leaving ties within a millisecond unresolved. A detached job's write remains unknown without evidence from the destination. Nanocode also reports a risk of early expiry from a fast writer's clock, outside this shared-clock case (`board.rs:1204-1221,2325-2342`, `board_tasks.rs:324-339`, `bin/nc-board/src/cli.rs:1383-1396,1409-1423`, `docs/CONCURRENCY.md:313`).

### Proposed replay and assignment

```text
nanocode-sim --scenario board_steer --seed 34 --verbose --twice
nanocode-sim --scenario board_steer --seed 34 --verbose --mutation heed_from_stale_claim
```

`--twice` repeats a pass and compares verdicts and digests of logged events and a separate step test's deliveries. Failures return digest zero. Any failure under mutation counts as a catch. The project declares a 40-seed canary. I found no matching trace (`board_steer.rs:597-608,766-820,848-858`, `bin/nanocode-sim/cfo.sh:257-261`).

For an unmutated failure, give the fold owner the build, command and first disputed row. Capture reads separately since verbose output omits them. The reviewer keeps both event orders, verifies the replacement ID and pending message after repair and requires the specific planted failure.

## DST-03 — How the simulator becomes a development gate

**How much simulation should each writer run?** Our synthesis is to keep the cheapest check that can distinguish the proposed repair from the original failure in the writer's loop. If the disputed choice depends only on two stored values, a direct test may suffice. If the same values give different answers depending on arrival order, the simulator must control that order and expose which answer the client received.

When scenarios can be tied to the affected behavior, give writers a focused replay and reserve wider exploration for shared changes and integration. If the mapping is uncertain, have the verifier inspect which required cases the run actually exercised. Route a broken invocation to the gate owner. Credit a planted defect only when the intended check rejects it. This distinction also matters in [TempoLang's mutation sweeps](tempolang.md#reported-results-and-retained-checks).

**Evidence.** Nanocode asks concurrent writers to pair each new invariant with a mutation, rebase and rerun affected checks before pushing to master. It designates `scripts/check --full` as the release gate (`AGENTS.md:5,10-11,22,33-36`).

Static review, December 15, 2026. No builds or runs. Simulator paths below start at `bin/nanocode-sim/`. Citations to `nc-build` and `build-opt` refer to `bin/nc-build/src/check.rs` and `crates/runtime/build-opt/src/check.rs`.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

### A late child completion must preserve the answer

1. **Control.** Each `request_close` seed runs 12 cases. In `WaitRead`, the real SDK, Claude client, turn inbox and GateLog use in-memory gates and a scripted transport. The root delegates two lookups, releases the second child and calls `wait_agent` for each. Once both markers appear in history the model answers with both. A subsequent root call gets “one more detail” (`src/requestclose.rs:36-47,170-183,253-297,555-624,807-815,870-889`).
2. **Vary the order.** The seed and label `request_close WaitRead 0` drive the choice of ready tasks. Time advances when none is ready. This case sets no deliberate hang. Crashes or stalls trigger retries within six total epochs (`src/executor.rs:195-249`, `src/requestclose.rs:49-51,457-478,835-912`).
3. **Plant the defect.** With no active or resuming delegates, pending messages or ongoing restoration, `TurnInbox::children` preserves the live answer while completions drain. The mutation `late_pass_replaces_answer` lets a later completion replace it. If the addendum wins, expect `WaitRead` to fail with both markers missing (`src/requestclose.rs:78-108`, `crates/runtime/agent/src/turn_inbox.rs:1828-1855,1911-1976`, `bin/nanocode-sim/Cargo.toml:23`, `crates/nanocode/Cargo.toml:77-78`).
4. **Observe.** A fresh open must see `Completed`. Separately the host’s last published result must contain `found-alpha` and `found-bravo`. This permits extra text and repeated publications. It leaves real provider behavior and disk persistence open (`src/requestclose.rs:393-416,798-805,927-953,1031-1040`).

`cfo.sh:346-357` retains seeds 3 and 8 as ordinary pass rows alongside a 100-seed canary. I found no trace tying either seed to a catch. This proposed comparison uses one build. Repeat for seed 8 and any failing seed.

```text
nanocode-sim --scenario request_close --seed 3 --verbose --twice
nanocode-sim --scenario request_close --seed 3 --verbose --mutation late_pass_replaces_answer
```

`--twice` repeats only a passing first run. It checks the second verdict and a digest of case names and counts of epochs, crashes and model calls. Different schedules can agree. Repeat failures separately and compare `NANOCODE_SIM_POLLS` output. **Any** failing case, even a store setup error in another case, can produce `CAUGHT` and exit zero under mutation (`src/requestclose.rs:815-829,1073-1160`, `src/main.rs:1727-1733,2380-2400,2524-2532`).

### Which checks would run?

I reconstructed default Linux plans from source, assuming metadata and builds succeed. `scripts/check:59-68` delegates to Rust, which reads the table as text. `--plan` lists jobs. `--no-sim` skips simulation (`nc-build:128-144,967-1016`).

- **Full.** Start with 175 pass and 848 canary rows (`cfo.sh:47-1111`). The 74 names in the usage string omit `cold_resume_wire`, `log_query`, `nested_meta` and `prompt_cache`, dropping 8 passes and 87 canaries. Add ordinary and `--twice` passes for 19 unlisted names. That gives **205 pass and 761 canary jobs** with 964 distinct names because two rows repeat (`cfo.sh:424-427`, `build-opt:109-135,239-335`). Even accounting for special shell handling, the parser rejects 13 fallback names including `backend_facts`. Their 26 pass jobs would fail before simulation (`src/main.rs:352,454,642-715,2216-2229,2268-2270`).
- **Focused.** The diff and untracked files select crates and dependents. The planner follows textual module references and keeps names lacking an entry module. Changing only `src/requestclose.rs` reaches `request_close`, `host_interrupt` via its shared pump and those 13 missing entries. That gives **32 pass and 25 canary jobs**. Editing the table itself selects every scenario (`crates/runtime/build-opt/src/plan.rs:33-55`, `nc-build:374-405,470-505`, `build-opt:137-236`, `src/hostinterrupt.rs:47-53`, `cfo.sh:346-379`).
- **Cost.** Focused checks use a fast build and eight seeds per pass by default. Full checks use a release build and 64. Rows can set minima. A trailing `--seed` overrides the runner’s range, so each pinned row above repeats one seed across eight release batches. The 100-seed canary starts with `0..1` and `1..8`, then batches of up to 16. Workers skip queued batches after a catch. I count **121 focused versus 6,737 full batches** before skips (`src/main.rs:457-463,640`, `build-opt:5-8,311-388`, `nc-build:82-84,149-153,506-516,573-607,630-659`).

The release gate also checks compilation for native and Wasm targets, runs eight packages’ unit tests, tidy, state machine walks and canaries, and memory checks. Downstream checks depend on a configured consumer list (`nc-build:68-77,261-267,666-693,934-942,1017-1068`).

### What the lead can accept

The Rust gate rejects nonzero exits on pass jobs. A single canary batch with exit zero and a `MUTATION … caught by` line suffices, even for `canary:16:16`. A miss means no qualifying batch. A timeout or bad invocation can cause it. Preserve the build, flags, `output/check/sim-jobs.txt`, `output/check/sim.log` and the target directory’s `check-sim/sim-times.txt` before another check clears the logs. The report records a catching range and planned batch count. Only finished batches supply timings (`cfo.sh:183`, `build-opt:318-323,390-489`, `nc-build:536-555,630-659,694-699,828-830`).

`sweep.sh:10-22` sums reported failures, including caught seeds, discards the log and can miss a crashed batch with no result. Only the continuous runner here consults `--mutations`. It would add both Linux DNS canaries, weight random batches by time, enforce the 16-catch floor and record up to 32 failing pass seeds per job. Its tracked file ends inside a quoted block (`cfo.sh:1166-1216,1262-1300,1338-1349,1438-1530`, `src/main.rs:1482-1485`, `src/dns.rs:61-85`).

**Saved evidence.** `r2.log:11-19` reports 64 ordinary passes, eight with `--twice` and two mutations caught by 5 and 14 seeds for `backend_facts`, now rejected. The log identifies no build revision. No full run or agent speedup is established.

**Applying the principle here.** Give one writer a reproducible unmutated failure and the inbox code. The reviewer keeps the judge fixed and checks for the answer followed by the late addendum on both builds. Edits can change the order under the same seed. For a repair that preserves this sequence, require the original answer to survive and the planted replacement to fail specifically in `WaitRead`.
