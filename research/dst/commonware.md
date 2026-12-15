# Commonware

## DST-08 — A reusable deterministic runtime

**Can workers share the cost of setup?** Our synthesis is to ask whether two runs with identical stored data but different elapsed time would test the same claim. If an outstanding deadline matters, continue the original history or replay its prefix. Preserve the remaining time, relevant scheduling state and the verifier's observations. A fresh clock could turn a missed deadline into a pass.

If the claim depends only on durable contents at the split, prepare that state once and give each explorer an isolated copy. Assign different subsequent operations or fault choices. Identical copies with the same default random stream can repeat the same exploration. Have the verifier compare the recovered value with an expectation recorded before the interruption.

**When is a shared runtime worth using?** A storage adapter that fails one specific operation can settle a question about write order. A deterministic runtime becomes useful when task scheduling, time and storage interact and the production code delegates those choices to it. Check which inputs can still escape that control before dividing the search.

Source review, December 15, 2026. Paths and line numbers refer to this revision. No upstream code was run.

https://github.com/commonwarexyz/monorepo/tree/c4cfe2a21a5281be721069f987417096edc3dc4a

### How a seed reaches an interrupted deletion

Commonware wanted to reproduce failures such as a message arriving before initialization while keeping production Rust code intact. Route task creation, timers, randomness, network, DNS and storage through the runtime wherever they affect results. Direct Tokio calls, host clocks and independent entropy can escape replay. The production `Metadata` store requires only storage, clock and metrics (`AGENTS.md:9–10,55`, `runtime/src/lib.rs:3–19`, `storage/src/lib.rs:113–129`).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/docs/blogs/commonware-runtime.html#L86-L102

1. **Arrange both placements.** For each placement, the test searches seeds 0 through 63. Each attempt starts empty and syncs key 0 after every update. Two generations put the newest copy in the left blob. Three put it in the right.
2. **Interrupt deletion.** Production `destroy` removes the older blob first. The test sets a 50% failure rate per removal. The runtime audits each attempt and can inject an I/O error before deleting the blob. The test resets the fault policy and stops at the first error with exactly one name left in a partition scan. Missing that state for either placement fails the test.
3. **Judge the survivor.** The root returns a boolean and `start_and_recover` supplies a checkpoint. `Runner::from(checkpoint)` runs a new root. Production initialization picks the highest valid version. The test compares the value at key 0 with the generation count chosen before the fault. Reversing the deletion order would leave a valid but stale copy.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/storage/src/metadata/mod.rs#L377-L431

Production path in `storage/src/metadata/storage.rs:99–126,385–398,596–618`. Removal in `runtime/src/storage/audited.rs:51–69` and `runtime/src/storage/faulty.rs:776–792`.

### What repeats

`Runner::seeded` supplies one `StdRng` to the scheduler, storage and context. Each iteration drains ready task IDs, shuffles batches larger than one and polls in order until the batch ends or the root finishes. Newly woken tasks queue for later. The deletion test spawns no competing tasks. Even here, deferred writes consume random draws and can change which removal fails (`runtime/src/deterministic.rs:263–281,533–567,587–685,949–993,1546–1575`, `runtime/src/storage/faulty.rs:483–510,622–625,1022–1046`).

While the root remains pending, each batch advances simulated time one cycle (default 1 ms). An idle executor jumps to the next alarm, checks the deadline before waking sleepers and continues past stale alarms. With neither work nor alarms it panics. One test aborts a child with a one-second alarm and still requires the parent's two-second sleep to finish (`runtime/src/deterministic.rs:373–462,2234–2273`).

`context.auditor().state()` returns a rolling four-byte CRC32C in hex. Each event hashes the previous digest, label and payload as length-prefixed fields. Polls include task IDs and labels. Removal events omit results, and collisions are possible. A runtime test runs five yielding tasks twice per seed for 0 through 999, comparing **both** digest and completion order. Another requires the pair to differ for seeds 12345 and 54321. The deletion test saves neither the selected seed nor the digest (`runtime/src/deterministic.rs:164–235,625–629,2034–2060,2134–2155`).

### What crosses a restart

- **Continue one history.** The runner drops tasks, applies the crash policy to unsynced changes and snapshots durable contents. A propagated panic resumes after cleanup without returning a checkpoint. Recovery preserves the clock, cycle, absolute deadline, RNG position, auditor, DNS mappings, fault and panic settings. Metrics and shutdown state reset. Pending tasks, alarms and connections disappear (`runtime/src/deterministic.rs:687–745,1023–1075`).
- **Reuse expensive setup.** `checkpoint.fork_storage()` (tests or `test-utils`) gives each attempt an independent copy with default faults, epoch time, seed 42, a fresh auditor and no timeout. Deleting a blob in one fork leaves it in the next. A fork would erase a nearly exhausted deadline (`runtime/src/deterministic.rs:263–273,486–496,2348–2365`).

Commonware's sync test reuses a prepared store and varies the interruption point on each copy. It checks reopened state against recorded values before retrying. A loop runs those attempts. This shows how to isolate exploration without requiring an agent per attempt.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/storage/src/qmdb/current/sync/tests.rs#L802-L899

### When work happens outside the executor

With `external`, each cycle sleeps in real time. Idle jumps and automatic stall detection disappear. Tests expect a receiver waiting on a one-second host thread to stall without the feature and complete with it. Optional `pace` holds early results until a virtual target and blocks the executor for late ones. That can deadlock if completion needs the same thread. External values and unpaced arrival times still need control (`runtime/src/deterministic.rs:23–35,374–405,445–460,1437–1502,2988–3006,3029–3046`, `runtime/src/lib.rs:1362–1383`).

### Hand off one failure

Commonware directs agents to start narrow and add a failing test before claiming a cause. Contributors can propose changes to the search, assertion and implementation together. The same reviewer team owns all three. The test itself enforces no separation between authors and reviewers (`AGENTS.md:43–55,64`, `.github/CODEOWNERS:1–4`, `runtime/TESTING.md:64–70`).

**Proposed handoff.** Replay the search with `just test -p commonware-storage test_interrupted_destroy_keeps_newest_generation`. Record the seed, generation count and surviving name at the scan. Include the revision, lockfile, toolchain, features, runtime settings and expected versus observed value. Compare digests at matching stages on unchanged code. Give the implementer one failing case. Have a reviewer retain it, check that reversing deletion order breaks the assertion and require the one-copy observation again for both placements after repair.

For this property alone, a worker could fail the second removal in a storage adapter and reopen. Confirm filesystem or thread behavior separately if the claim depends on it.

Fast CI includes an `external` runtime job (`.github/workflows/fast.yml:332–338,587–591`). The saved successful run provides only aggregate outcomes, leaving per-seed execution and agent involvement unverified (Megaswarm `research/evidence/2026-12-14-commonware.json:171–180`).

https://github.com/commonwarexyz/monorepo/actions/runs/49353335305

## DST-10 — Storage fault fidelity and affordable exploration

**Could retry hide the defect?** Commonware's replica must reopen at a consistent commit even when synchronization fails. A retry could repair a stale key index. We would keep production sync, startup and reads in the test. Share only the preparation that precedes the first operation at risk. Give the verifier expected values for each permissible commit before explorers interrupt storage.

**Can the worker name the operation to interrupt?** For a failure deleting old data, start with Commonware's focused test. Both databases already hold all 300 updates. Sync persists the journal, checks its operation root, saves the bitmap metadata and records the new pruning boundary and its digests before deleting older blobs. The test makes every removal fail, requires a database error, restores removals and reopens. Startup finishes pruning. The replica must have the source's operation root and canonical database root, with its lower bound at the requested boundary. This case cannot expose a replica midway through catch-up.

Source review, December 15, 2026, at the DST-08 revision. No upstream code ran. See `storage/src/qmdb/sync/engine.rs:737–759`, `storage/src/qmdb/current/sync/mod.rs:286–298` and `storage/src/journal/authenticated.rs:681–688,1048–1057`.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/storage/src/qmdb/current/sync/tests.rs#L672-L756

### Where does fault counting start?

1. **Share the histories.** The broader test records both source roots and the written value by log end after each of 300 updates to one key. It prunes and syncs the source, then prepares two replicas in separate forks, each pruned at position 256 and synced. One has 300 updates, the other 280. Each attempt copies its pair of stores into a fresh runner seeded with 42. The snapshot owns the bytes. A test deletes a blob in one fork and finds it intact in the next (`runtime/src/storage/memory/mod.rs:62–67,162–182`, `runtime/src/deterministic.rs:263–273,486–496,2348–2365`).
2. **Interrupt replica sync.** The test reopens the source **before** arming the counter. Replica journal recovery runs inside sync. For `n` starting at zero, `allow(n)` admits `n` mutations and refuses every later one until disarmed. The wrapper counts creations, nonempty writes, resizes, both sync methods and removals before forwarding them. Reads and opening existing blobs consume no allowance. Sync must fail exactly when the wrapper refuses a mutation (`runtime/src/mocks.rs:1764–1791,1822–1848,1890–1993`, `storage/src/qmdb/sync/engine.rs:263–278`).
3. **Judge before retry.** With 280 updates and zero allowance, the first mutation never reaches storage. Expect the original log end and 32 copies of byte 23 at the key (round 279 cast to a byte). After each failure the test disarms the counter and reopens. The recovered end must lie between the original and target ends inclusive. Both roots and the lookup must agree with **one** source entry. The canonical root omits the in-memory index. Only then does the test retry and reopen again to check the canonical root. The 280 case must recover strictly between the endpoints at least once (`storage/src/qmdb/current/mod.rs:1208–1232`).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/storage/src/qmdb/current/sync/tests.rs#L758-L900

### What can reopening change?

Both checks reopen within the same runner. PR 6087 models behavior the storage contract allows. By default each pending write or resize has a 50% chance of deferral per opportunity. A runtime test polls a resize to zero once, drops its future, then writes and syncs four bytes. Across seeds 0–31 it requires both an intact result and a case where four bytes are durable at sync but a later live read fails. That read can advance the pending resize (`runtime/TESTING.md:35–45`, `runtime/src/storage/faulty.rs:166–194,1022–1046`, `runtime/src/storage/iouring.rs:6–22`).

https://github.com/commonwarexyz/monorepo/pull/6087

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/storage/faulty.rs#L3812-L3851

Reopening settles pending mutations, then flushes or discards that blob's unsynced changes together, with equal probability by default. Inspect `logical_blob` first to see what was durable **before** reopen. The refusal sweep cannot tear a write. To model torn writes, configure byte retention and take a crash checkpoint before reopening. A modeled crash drops unapplied work (`storage/TESTING.md:31–35,56`, `runtime/src/lib.rs:1081–1106`, `runtime/src/deterministic.rs:707–714,1098–1107`, `runtime/src/storage/faulty.rs:44–69,809–899`).

Commonware's native Tokio and io_uring tests drop handles and reopen within the process. For a claim about actual process loss, restart against the target filesystem at the same interruption and repeat the checks before retry (`runtime/src/storage/shared.rs:166–212`, `runtime/src/storage/tokio/mod.rs:2914–2932`, `runtime/src/storage/iouring.rs:2569–2587`).

### What did sharing setup save?

PR 5832 reports cutting 716 history builds to three and test time from 18.44 to 5.03 seconds (72.7%) on macOS with Rust 1.100.0, one nextest thread and compilation excluded. The authors report 170 attempts for the current replica and 188 for catch-up in both versions. By the pinned loop's counting rule, 358 attempts include 356 interruptions and two final successes. No per-attempt trace was available to compare fault locations. The timing tells us nothing about agent productivity.

https://github.com/commonwarexyz/monorepo/pull/5832

**Proposed handoff.** Let one runner sweep the allowances. Record the revision, build, replica length, allowance, first refused operation and blob, and the expected and observed values at first reopen. Replay twice with `just test -p commonware-storage test_current_sync_interrupted_persist_is_retried`. If the refused operation differs, resolve that first. Give the writer one reproducible failure. Have a reviewer retain the case, check that substituting the previous commit's value fails before retry, and require intermediate recovery again after repair.
