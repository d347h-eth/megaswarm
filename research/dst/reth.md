# Reth

## DST-24 — Introducing Shuttle into existing concurrency code

**Can the original defect still happen under the scheduler?** Our synthesis is to start with one regression. Suppose a failed producer must release a waiting consumer. A scripted error can check what the consumer returns. Reuse a scheduler if the order of waiting and notification matters and it can control both sides. If the adapter replaces the operation suspected of losing a wakeup, retain a native test for that claim.

**What should agents migrate first?** Give one writer the task creation, wait, wakeup and join for that path. Route them through a selectable backend, including the clock if a deadline can decide the outcome. Have a verifier follow both compiled paths into dependencies and identify waits, wakeups and inputs outside the scheduler. Supply a recorded reply if its contents suffice. Keep real I/O tests when the question concerns how it arrives.

### One test, two different waits

Static review of Reth’s shallow snapshot, December 15, 2026. This trace follows a retained regression. I found no failing schedule or run log for it. No upstream code ran. Bare filenames refer to `crates/concurrency/src/sync/`.

https://github.com/paradigmxyz/reth/tree/1d336e6c29b35a765b8c63960be1855b10689157

1. **Select the build.** The ordered iterator requires `reth-tasks/rayon`. The task crate forwards `fuzz` to `reth-concurrency` and checks backend agreement at compile time. Only `fuzz` together with `--cfg dst` selects Shuttle. The synchronous `#[reth_concurrency::test]` wraps the whole test in `Runtime::run`, which calls the body directly on native builds (`crates/tasks/Cargo.toml:41–44`, `crates/tasks/src/lib.rs:7–24,42–46`, `mod.rs:1–20,65–75,105–108`, `crates/concurrency/macros/src/lib.rs:118–134`, `runtime.rs:40–52`).
2. **Trigger the panic.** In `for_each_ordered::tests::panic_does_not_deadlock_consumer`, the input is `0..256`. At item 128 the producer yields and panics with `intentional`. The caller takes results in index order. Each of 100 iterations must catch that exact panic.
3. **Native.** The consumer holds the slot mutex, checks for a value, checks the panic flag and waits on a condition variable. The regression comment describes a possible missed notification between the flag check and the wait. The producer now sets the flag and takes each slot’s mutex before notifying. Even if the flag changes just after the check, the mutex holds back the notification until the consumer enters the wait. The yield alone cannot force that timing.
4. **Simulated.** A logical producer runs the iterator serially. On panic it sends `Err(())` to each slot’s unbounded channel before resuming the panic. The error can queue before the receiver waits. At slot 128 it ends consumption, the scope drains and the panic reaches the assertion. Removing the native lock would leave this path untouched. A test requiring two iterator callbacks to meet at a barrier is compiled out (`iter.rs:1–11`, `channel.rs:140–191,519–528`, `pool.rs:410–473`).

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/tasks/src/for_each_ordered.rs#L325-L348

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/tasks/src/for_each_ordered.rs#L64-L194

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/tasks/src/for_each_ordered.rs#L242-L264

### What replay controls

In simulation, all 100 iterations share **one fixed round-robin execution** on one OS thread. This runtime exposes no schedule seed. Shuttle retains steps in memory, with no step limit or saved failure schedule. Reth advises bounding time and memory externally and restarting the worker after failure (`runtime.rs:6–10,26–39`, `deterministic.rs:259–309`).

The clock jumps to the next deadline when only its driver can run and timer notifications have finished. A runnable polling loop can prevent that jump. The ordered test has no deadline. Elsewhere the task manager replaces a shutdown yield loop with one-millisecond simulated sleeps, yet still receives events over native Tokio channels. Shuttle cannot control those channels or OS I/O. A native blocking call can stop the whole thread (`crates/tasks/src/task_manager.rs:21,125–136,151–181`, `crates/tasks/src/lib.rs:8–10`, `mod.rs:1–6`, `runtime.rs:71–78`).

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/concurrency/src/sync/deterministic.rs#L211-L309

### What CI and reviewers can establish

The unit workflow requests `--features fuzz,reth-tasks/rayon --locked` twice. One job uses native primitives. The other sets `RUSTFLAGS="--cfg dst"` and uses the `dst` nextest profile, which excludes specific socket and filesystem cases. Both jobs are advisory during migration. The `unit success` aggregate depends only on test, state and doc (`.github/workflows/unit.yml:80–101,127–137`, `.config/nextest.toml:28–48,105–115`).

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/.github/workflows/unit.yml#L235-L246

Separately, `lint success` includes `clippy-dst`. It checks selected libraries for native primitives. Across workspace targets it flags native spawning, runtime access, clocks and `tokio::select!`, whose default polling order uses host randomness. These checks skip dependencies and allow direct Tokio synchronization (`.github/workflows/lint.yml:115–132,209–223,588–596`, `.config/async-primitives/clippy.toml:1–5,93–95`).

Reth asks agents to add regressions and show another test fails on the same defect before deleting a redundant test. The iterator, fault and assertion share a file and code owners. I found no separate approval rule for changing the judge or record of an agent resolving this case (`AGENTS.md:28–41`, `.github/CODEOWNERS:42`).

### Proposed verification before expanding

Have the verifier retain the assertion and record the revision, lockfile, toolchain, flags, profile and test name. Rerun the workload in a fresh worker. On the same simulated build, compare the iteration, slot, panic, wait and notification sequence. Give the adapter owner the first divergence.

In a disposable simulated build, withhold only the error for slot 128. Require a deadlock with the consumer blocked there and the sender still alive. A timeout alone is inconclusive. In a separate native build, remove the notifier’s lock and witness a missed notification between the flag check and the wait. If that order remains unobserved, leave detection open.

Give one repair owner a reproduced failure on unmodified code. Expand simulation to another path when the verifier can repeat the clean pass and the planted failure on the integrated build. If the next question requires two wakeup orders, demonstrate both before dividing exploration among agents. Keep the native race with the native test.

## DST-25 — Assertions for Bedrock

**Do agents need to see what happens after a mismatch?** When later events matter, we recommend letting the workload continue and budgeting for a verifier to collect the comparisons and check for gaps. For a fixed case, one test can decide directly. Reth’s executor test mines two transfers, requires two intermediate roots from the node and compares the last with the committed block’s state root (`crates/ethereum/node/tests/e2e/executor_replay.rs:64–72,126–129`).

### Where the Reth example stops

Static review, December 15, 2026. Reth’s workspace includes `reth-dst`, which depends on Bedrock’s assertion library. No other locked package depends on `reth-dst` (`Cargo.toml:27,498`, `Cargo.lock:8507–8514`). Searching both pinned trees for `reth-dst`, its macros and the output setting turned up calls only in Reth’s README examples. I found no Reth workload using them, campaign verdict, matching run log or agent handoff. No upstream code ran.

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/Cargo.lock#L1695-L1701

1. **Compare.** Suppose the roots differ in the README’s `always!` example. The macro evaluates the condition and any details once. Bedrock constructs an `Always` record with `Bool(false)`, result `false`, the constant message and source location. The example omits the block identity and both roots, so a verifier cannot repeat the comparison from this record.
2. **Report.** The first call caches the output choice for the process. Without `BEDROCK_ASSERTIONS_PATH` the arguments still evaluate, but the reporter skips serialization and writing. Setting it later has no effect. With a file, Reth adds `timestamp_unix_nano` from `SystemTime` before taking the writer lock, includes non-null details and appends one JSON line. The macro returns `()` even for a false result. Reporting errors panic with the assertion name. The 16 KiB limit includes the newline.
3. **Decide.** Bedrock’s `holds()` reads one stored result. One false observation violates `Always`. The `Sometimes` check “recovery exercised” needs at least one true result, which can come later. A collector must decide which evaluations count together and when to stop waiting. I found no such aggregation for these examples. [Shuttle](#dst-24--introducing-shuttle-into-existing-concurrency-code) schedules adapted tasks. It controls neither this clock nor the file writes.

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/dst/README.md#L3-L22

https://github.com/paradigmxyz/reth/blob/1d336e6c29b35a765b8c63960be1855b10689157/crates/dst/src/lib.rs#L22-L111

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/crates/bedrock-assertions/src/assertion.rs#L30-L85

### When a false record makes a test pass

Bedrock tests its own monitor. Two tests request `exit 0` and `exit 42` in the idle container on separate forks of a ready virtual machine. Each checks the returned code. The monitor independently observes the exit through Podman and writes an `Always` comparison with zero.

**A populated log can lack every application check.** The monitor defaults to `/bedrock/assertions.jsonl` even when the variable is unset. Bedrock mounts this file into containers and forwards its lines to the serial console under the `assertions` tag. Mounting it alone leaves Reth reporting disabled (`guest/workload-monitor/src/main.rs:21–24,90–103`, `nix/podman-initrd.nix:321–341`, `guest/init:127–156,196–213`).

Each test polls its branch’s log in 200 ms steps for up to 20 virtual seconds. It matches the kind, message and both operands. Exit 0 requires a true result. Exit 42 requires **false**. A missing match fails. Without the VM device or required environment variables, the tests can print `SKIP` and return successfully. Bedrock’s CI requests the suite (`.github/workflows/nix.yml:39–59`). I found no execution record.

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/guest/workload-monitor/src/main.rs#L120-L158

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/tests/integration/workload_monitor.rs#L23-L123

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/tests/integration/common.rs#L136-L183

### Proposed handoff

Have the verifier name the required checks before dispatch, collect both roots independently for the same block and use a fresh log per attempt. Require agreement to pass and a substituted wrong root to fail. Withhold a report and require an incomplete verdict. If each follower must recover, a true result from a different follower leaves that obligation open.

Ask the explorer for the build, starting state, inputs, fault order and first differing block. Replay on the same build and compare events by block and participant. Route the first replay divergence to the harness owner. Give one writer the reproduced mismatch. Keep the checks with the verifier and replay the case and controls on the integrated build.
