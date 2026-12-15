# Deterministic simulation comparisons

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
