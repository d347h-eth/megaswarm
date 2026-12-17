# Deterministic simulation comparisons

## DST-28 — TigerBeetle’s VOPR as a design reference

**Which peers may recovery depend on?** If a quorum must still serve clients, keep the failed links blocked and send a fresh request. If the promise is catch-up after everyone returns, heal everyone. Our recommendation is to script one interruption first. Seeded exploration earns its cost when earlier crashes, missing records or message order can change how production code retries.

### What restarting a replica could hide

**TigerBeetle's July 2023 account.** A replica that could send but never hear back kept provoking view changes. Healing that one-way partition could hide the stall. The team had already fixed the bug when it added a liveness phase that kept failures outside a healthy quorum in place.

The new phase exposed a different loop. Replica A needed log entries 5 and 6. B held only 6 of the pair and C only 5. Round-robin retries always asked B for 5 and C for 6. Without a reboot to reset A's counter, VOPR timed out with repairs pending.

https://tigerbeetle.com/blog/2023-07-06-simulation-testing-for-liveness/

### What the pinned simulator judges

Static review of `sources/tigerbeetle` at `7837010de8437bff16dd43953853d638625960f1`. No upstream code ran. We found no matching failure trace. Zig paths below are under `src/` unless noted. Journal repair now favors eligible peers with low latency and sometimes samples randomly (`vsr/replica.zig:8441–8494`, `vsr/repair_budget.zig:28–35,108–166`).

1. **Generate faults.** The docs recommend replay by commit and seed. Pin the build too. We calculated the options for seed 123 in source order for a 64-bit target. The default accounting build draws one compaction setting and three cache flags before choosing network parameters. Draw 22 gives **0%** chance of starting a partition despite asymmetric mode. The testing build gets **3%** at draw 18 but selects symmetric partitions. Neither generates the one-way partition above (`docs/internals/vopr.md:29–46`, `docs/internals/HACKING.md:48–60`, root `build.zig:214–223`, `vopr.zig:155–171,383–468`, `stdx/prng.zig:110–149,229–260,324–351,462–465`).
2. **Check safety throughout.** Each tick interleaves simulated packet and disk completions, advances clocks and runs production replica code. A checker compares commit checksums across replicas at the same operation. The simulator limits which replicas can suffer storage faults per region. A selected quorum can still lack repair data (`testing/cluster.zig:63–77,526–599,995–1003`, `testing/cluster/state_checker.zig:222–235`, `testing/storage.zig:1123–1156`, `vopr.zig:1010–1017`).
3. **Change conditions.** Once clients reach the reply target and a running replica has the latest available release, VOPR samples a core containing at least a view-change quorum. If the safety budget expires first, it selects everyone. It restarts or resumes core members as needed, stops injecting core storage faults and opens links within the core. Outside partitions persist. Congestion and queue overflow can still delay or drop packets (`vopr.zig:272–343,902–931,1733–1779`, `testing/storage.zig:976–985`, `testing/cluster/network.zig:132–159`, `testing/packet_simulator.zig:366–443`).
4. **Read the verdict.** The default run allows ten million ticks for outstanding requests, upgrades, commit and journal convergence, sync and checkpoint agreement. It requires no fresh request. At timeout, pending work the checker considers recoverable triggers exit 128 with the seed and reason. Missing quorum or repair data can produce a warning followed by `PASSED`. An outside primary sharing a core member's view can trigger an unsupported case with exit 0. `--lite` skips convergence entirely (`vopr.zig:78–88,300–302,345–381,792–854,874–891,933–959,1438–1441,1722–1731`, `testing/cluster.zig:48–53`).

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/src/vopr.zig#L322-L381

Real process scheduling remains outside VOPR. TigerBeetle's separate Vortex harness runs processes in Linux namespaces. Its seed narrows the scenario but leaves timing nondeterministic (`vortex.zig:1–4,23–42,76–85`).

### A cheaper test for the missing reply

The scripted three-replica test also defaults to 123. Automatic partitions leave client links open. After registration the script drops incoming `.request` messages at the primary, including copies forwarded by backups. Heartbeats can still pass. After asking for an echo the test expects **only the registration reply** and no primary abdication. Two replies remain a TODO. A neighboring test blocks incoming traffic from backups alone and expects abdication and both replies (`vsr/replica_test.zig:450–495,2214–2253,2740–2748,2854–2897`, `vsr/client.zig:279–324,739–753`, `vsr/replica.zig:6455–6471,11418–11446`, `testing/packet_simulator.zig:348–362`).

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/src/vsr/replica_test.zig#L450-L495

### Which checks transfer?

[TempoLang](tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism) credits TigerBeetle's design. Its driver links the Simplex voter, heals all four nodes after 20 seconds and requires three more finalized blocks per node within 30 seconds. Catch-up counts. The team reports a stall when its harness failed to supply old certificates to a restarted voter.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/HILLCLIMB.md#L1684-L1709

[Tempoflare](tempoflare.md#dst-17--simulated-cloudflare-host) gives a toy follower 60 more seconds to archive its target after stopping losses and crashes. Visibility lag remains. A lost write and a hidden write can look identical to a reader. Neither study establishes reuse of TigerBeetle code. Both replay commands can succeed by repeating a failure with matching steps, verdict and partial event hash. We found no evidence of coding agents handling these failures.

**Proposed handoff.** Have one explorer return the revision, binary, flags, seed, blocked routes and retry trace. The independent verifier owns the progress rule and controls. On replay, investigate the first differing event. For the echo, allow forwarding alone and require the reply. Then block both routes to the old primary and check whether the same request finishes through a new one. Assign a writer only a reproduced violation under the agreed conditions. After repair, retain both cases and withhold the echo reply to confirm the alarm still fires.

## DST-29 — Antithesis as an external execution environment

**Which check earned the result?** Our synthesis is to test the judge locally on a valid history, then change one outcome to violate the promise. If both pass, investigate what the judge missed. Consider hosted exploration when the remaining question is which ordering of real processes and permitted faults can produce the disputed history.

### What changed during the rqlite campaign?

**Antithesis report, September 25, 2026.** Antithesis tested its verification workflow on deliberately modified builds of rqlite. The report describes Antithesis’s work and establishes no adoption by the rqlite team. An agent inferred properties, configured three voters and a read replica, tracked acknowledged writes and checked reads. Antithesis scheduled workloads under network faults and crashes and offered logs and replay. The agent revised planted defects, workloads, checks and fault settings.

The authors report 19 injections over 46 runs of 15–60 minutes each, about 24 cumulative hours against a 100-run ceiling. They count 11 of 13 properties falsified, three only after changes to drivers or checks.

https://antithesis.com/blog/2026/mutation-testing/

**Our recount of the interactive results.** Four properties show a catch on the first displayed attempt and eleven on the last. The 42 attempts reference 19 variants and 39 distinct run IDs. Three runs appear under two properties each. The diagram alone cannot verify the 46-run total.

- **Workload.** With variant `m06`, run `9acfb172` caught disagreement between replicas while the intended snapshot check never ran. After the driver tracked which nodes rebuilt, `25453b1a` showed the variant's marker in the failing history. Four nodes, one rebuilt, held three versions of the data.
- **Judge.** For `m13`, doubling the duration yielded 7,627 passes (`7c829c2f`). In `96ae333c` a new internal check comparing announced and stored progress failed 1,652 times. Both original external checks still passed, 474 and 314 times. That comparison alone cannot show a client lost an acknowledged write after failover.
- **Two unresolved claims.** Five targeted reads returned HTTP 503, leaving freshness open. Testing durability after cluster loss remained inconclusive because container kills still allowed disk writes to finish. The authors suggest storage faults.

### What should another agent accept?

**Published instructions, September 23, 2026.** Antithesis suggests one agent per property to predict failures. It requires a causal explanation and evidence that the variant's marker preceded the failure in the same history. If only variants changed, rerun those variants. Changes to the application, workload or checks require a fresh baseline and a full sweep. The report template separates catches after assertion changes. These instructions cannot establish which steps the campaign followed.

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/static-validation.md#L92-L114

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/sweep-and-verdicts.md#L207-L240

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/sweep-and-verdicts.md#L282-L293

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/evidence-and-report.md#L257-L261

**Tempo at `7587e586`.** In [DST-14](tempo.md#dst-14--antithesis-and-reth-state-root-checks) the command can succeed after the server rejects a proof request. In [DST-15](tempo.md#dst-15--antithesis-and-multi-node-zones) the check matches payments to ledger entries by recipient and amount. The host can pause instrumented threads. The project still needs to show which proof the judge checked or which request a payment satisfied. Tempo's workflows specify image publication. Neither launches a hosted run.

**Proposed handoff.** Have an independent verifier freeze the original check and reserve a second faulty case. Let an explorer vary the workload and return image digests, configuration, run ID, replay reference, fault order, inputs, observations and first failing assertion. The verifier replays on the same build and investigates the first differing event. If the check changes, compare both versions on the same histories. Keep the regression and test the reserved case before crediting broader detection.

We reviewed the report and source only. Raw histories, platform internals and any advantage from parallel agents remain unverified.

## DST-41 — Sharing a ready Bedrock guest

**Fork before dispatch.** When several tests need the same running processes and elapsed virtual time, we recommend one runner holding a ready guest and a private branch per case. This saves repeated boots. If only stored bytes matter, [copy the store](commonware.md#what-crosses-a-restart). Start from boot to test startup, change a loaded image or reconstruct setup after losing the checkpoint tree.

Bedrock puts the integration tests in one binary. The first caller boots with seed `0xbed0_0001`, kernel, initramfs, compose file and images. Only `idle` signals ready. Check any other required service independently. The cached handle lives in this process (`tests/integration/main.rs:1–6`, `common.rs:31–38,155–160,185–216`, `workloads/integration-tests/compose.yaml:1–25`).

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/tests/integration/common.rs#L136-L216

### Which pending command survives?

The scheduled test queues `echo scheduled-probe` on the guest host for 10 virtual milliseconds after the fork. It requires a successful response containing the marker, no earlier than scheduled. Reaching the deadline one second after the scheduled time without a response fails. This bounds the wait but leaves the precise delivery time open.

**Predicted failure.** Insert a checkpoint immediately after scheduling, then fork twice before advancing time. Each child inherits copy-on-write memory, registers, devices, virtual clock and seeded generator. But `sched_bash` already handed the command to the VM. The channel assumes idle I/O at fork and copies only its registration. It clears the request, queue and response. Both children could miss the same command and reach the deadline (`crates/bedrock-lab/src/branch.rs:757–771`, `rng.rs:220–231`, `crates/bedrock-vmx/src/vm_state.rs:1967–2032`).

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/tests/integration/bash_io.rs#L74-L117

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/crates/bedrock-vmx/src/vm_state.rs#L248-L262

An input source can still have a command **waiting to be queued**. The lab copies that command, the exhaustion flag, consumed inputs, partial serial line and normally the source cursor. Replacing the source preserves the pending command and exhaustion flag. An old command can run first or an exhausted stream can suppress new commands (`branch.rs:651–720,795–814`).

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/crates/bedrock-lab/src/checkpoint.rs#L246-L293

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/crates/bedrock-lab/src/branch.rs#L651-L720

### What the replay tests check

**Siblings.** The test drives two forks from ready one after another. Each echoes a marker and reads the boot ID, then requests another 50 ms. The test compares nonempty, equal-length streams of deterministic exit records by index after removing host time, sequence and diagnostic fields. It skips costly memory hashes, ignores command status and output, and keeps serial lines separate. Agreement from one boot leaves [application correctness](reth.md#dst-25--assertions-for-bedrock) open (`common.rs:40–120`).

**Rewind.** A separate test requests one second, rewinds 500 ms, checks the time and looks for `post-rewind` in a new command's output. Rewind returns an exact match or forks the latest reachable ancestor before the target and calls `run_until` once. It ignores early stops such as an action response. Retain ancestor handles and verify the actual stop time (`inner.rs:99–107`, `branch.rs:487–537`).

**Time alone cannot identify the starting point.** Scheduling advances no virtual time. The inserted checkpoint and ready have the same timestamp. Rewind searches from the descendant first, so it can select the checkpoint after scheduling. It never resubmits later manual commands. The lab's `InputRecording` captures randomness and requests only with an attached input source. It excludes replies. The seeded test needs a separate command log (`branch.rs:382–404,757–771,795–814`, `rng.rs:65–105`).

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/tests/integration/determinism.rs#L9-L94

https://github.com/oss-garage/bedrock/blob/1d75d79122a6204efb61cbf1026513e655f38586/crates/bedrock-lab/src/checkpoint.rs#L307-L354

**Proposed handoff.** Have explorers return build and input hashes, seed, checkpoint and branch IDs, timed commands, responses and the first failed assertion. Check which checkpoint rewind returned. For this case use the saved ready handle, restore capture on each branch, resubmit the command and repeat the fork. Require matching events through the same failed check. Send the first divergence to the harness owner. Verify the original test passes and omitting the command triggers the deadline. Keep both controls with the regression. Assign an application repair only after verifying delivery.

Static review, December 15, 2026. CI requests the suite (`.github/workflows/nix.yml:39–59`), but missing prerequisites can produce a successful skip. I found no matching run trace or agent handoff in the shallow snapshot. No upstream code ran.
