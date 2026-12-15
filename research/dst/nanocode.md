# Nanocode

## DST-01 — Virtual execution and durable agent sessions

**Keep the client’s memory outside the crash.** A runtime can forget a turn, accept the same prompt again and still produce the right final answer. Nanocode checks what survived **before** the client resubmits. It also counts external effects independently of the agent’s transcript. These two observations distinguish lost work from repeated work.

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

**Transfer.** Start with a drop-and-reopen check if only the write policy matters. Despite the simulator-only instruction, an explicit test target already contrasts a missing default prompt with a surviving `Running` turn (`crates/runtime/agent/Cargo.toml:10,56-57`, `crates/runtime/agent/tests/gatelog_parity.rs:393-440`). Add a seeded executor when task ordering matters. Preserve an independent client ledger and a tool receipt lookup. Without reliable receipts, surface uncertainty before anyone retries.

Nanocode instructs concurrent writers to own separate scopes, pair new invariants with mutations and run focused checks. Its benchmark review rule does not establish separate ownership of this simulator’s judge (`AGENTS.md:11,22,33-36,39-48`). For a swarm, let one agent search seeds, give the writer only the reproducible turn and implementation scope, and have a reviewer hold the scenario and assertions fixed. Accept a repair only after reproducing the original failure, seeing the same interruption pass and checking that the planted omission still fails for the intended reason.
