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

## DST-09 — Simulated networks and consensus

**What can still arrive during a partition?** To check whether all validators stop finalizing and then recover, we would keep the production voters, signature checks and retries. Let the explorer control the links carrying votes and certificates. Commonware's mock applications can still share blocks through an in-memory relay. Include that path if missing blocks matter. To test the monitor alone, one reporter and two valid certificates suffice.

Source review, December 15, 2026, at the DST-08 revision. The schedule follows the Ed25519 test. No upstream code ran. Paths beginning with `simplex/` are under `consensus/src/`.

### What crosses the cut?

1. **Schedule ten validators.** Each production engine runs a batcher, voter and resolver. Channels 0, 1 and 2 carry votes, certificates and requests for missing certificates. The mock application always approves certification. This fixed case uses the [DST-08 runtime](#what-repeats) with seed 42. Shuffling ready tasks and sampling link delays share a random stream. Virtual time advances in 1 ms cycles with idle jumps (`simplex/mod.rs:1023–1071,1190–1248,4170–4286`, `simplex/engine.rs:216–294`, `runtime/src/deterministic.rs:263–273,539–547`).
2. **Isolate two groups of five.** Once every reporter has seen a finalized view of at least 50, the test removes 50 directed links one at a time. Each side alone lacks the seven votes for a fresh certificate (`simplex/mod.rs:51–81,1290–1335`, `simplex/scheme/ed25519.rs:1–17`, `utils/src/faults.rs:78–96`).
3. **Follow a vote from 0 to 5.** Both remain tracked. The network processes earlier sends before removing that link. A link task already waiting to deliver a vote can finish after removal. Subsequent sends on that route drop until reconnection. Intact links use a 10 ms mean delay, 1 ms jitter and no random loss (`simplex/actors/voter/actor.rs:369–389`, `p2p/src/simulated/ingress.rs:282–297`, `p2p/src/simulated/network.rs:706–716,818–845,852–923,939–979`, `p2p/src/simulated/transmitter.rs:241–251,280–304`, `simplex/mocks/application.rs:449–482`, `simplex/mocks/relay.rs:48–89`).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/p2p/src/simulated/network.rs#L1546-L1593

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/src/simplex/mod.rs#L4288-L4362

### What does a quiet minute establish?

The test allows ten seconds for outstanding work, then subscribes to each reporter for 60 seconds. Suppose validator 5 reports a verified finalization two seconds into that watch. This would trigger “engine should not notarize or finalize anything”. A verified notarization alone would escape. The voter reports both events, but only finalization updates the subscription (`simplex/actors/voter/actor.rs:1013–1040`, `simplex/mocks/reporter.rs:147–157,190–218,376–381`).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/src/simplex/mocks/reporter.rs#L277-L310

After reconnection each validator must reach a finalized view at least 50 above its own new baseline before the run's 900-second virtual deadline. Skipped views count toward that distance. The test also rejects reported faults, invalid signatures and blocked connections. It never compares finalized block digests across validators.

**Proposed handoff.** Commonware names one reviewer team for all files (`.github/CODEOWNERS:1–4`). Have a verifier retain the test and feed each valid certificate separately to the reporter. If both must trigger the alarm, require the revised check to reject each event and accept a quiet minute.

Replay twice with `just test --profile slow -p commonware-consensus test_partition_ed25519`. Return the revision, lockfile, toolchain, features and seed. Record link removals and deliveries by validator and virtual time through the first alarm or missed target. Resolve any replay divergence first. For validator 5, trace the certificate's view and signers back to their votes. If the certificate predates the split, ask the explorer to account for its delayed arrival. If recovery fails twice, give the engine owner the retained case and first missing vote or retry. Recheck the split and recovery after integration (`p2p/TESTING.md:45–49`, `AGENTS.md:43–55,64`, `justfile:146–163`).

### What gates a change?

In December 2024 Commonware reported running simulations on every commit. At this snapshot, pull requests, merge groups and pushes to main trigger Linux Coverage. It selects the `all` profile including this slow test. Its `Upload` job requires successful coverage partitions. On pull requests the job named `Slow-Tests` checks Fast's test matrix, which omits slow tests on that event. Merge groups and main pushes add them on macOS (`macros/impl/src/lib.rs:378–394`, `nextest.toml:6–19`, `.github/workflows/fast.yml:3–12,65–69,261–275,295–317,709–724`, `.github/workflows/coverage.yml:3–14,41–64,84–93`).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/docs/blogs/commonware-the-anti-framework.html#L138

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/workflows/coverage.yml#L132-L154

Generated cases have different replay inputs. Retain the test name and `MINIFUZZ_BRANCH` token or the cargo-fuzz target and crash file (`consensus/fuzz/README.md:46–56,86–89`). The separate Slow workflow skips its fuzz jobs on draft pull requests (`.github/workflows/slow.yml:87–115`).

The [saved sample](../evidence/2026-12-14-commonware.json) records successful Fast and Slow runs on one push and lists `Upload` as required at a later head. The sample supplies no partition trace, per-commit history or agent handoff.

https://github.com/commonwarexyz/monorepo/actions/runs/49353335305

https://github.com/commonwarexyz/monorepo/actions/runs/49353335347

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

## DST-26 — Commonware's experimental StateLens workflow

**What does the runner inherit?** To check that a replica can verify and certify its first block on genesis, use Commonware's single-validator test (`consensus/src/marshal/standard/mod.rs:3079–3148`). If agents can vary the history and leave work pending, we would also check the transition as the runner takes over and compare pending replies against a known setup. Each check caught a mistake the other missed.

Source review, December 15, 2026. PR 4997 was a [draft against `fuzzing`](../evidence/2026-12-14-commonware.json) at review. Paths below refer to this draft. No upstream code ran.

https://github.com/commonwarexyz/monorepo/tree/69a9aaa00eb42e809b51dc4acbf35709695dfad5

### Two controls on the same setup

The TS-9002 comparison starts the existing marshal scenario and a hand-written reconstruction in separate deterministic runners, each given 64 zero bytes. The reconstruction stores the first block as verified, calls verify and certify on that block and checks the replies. Its final observation requires successful certification with no fetch or local wait. The ordinary control withholds the initial write (`statelens/differential/src/tests.rs:126–194`, `statelens/differential/src/cards/ts9002.rs:39–48,72–173`).

**Reported at `392b116687` with uncommitted changes.** All four TS-9002 variants reached 5/5 and matched the reference after settling. Two deliberately changed versions tell us what each check missed.

- Preparing the final witness too early still produced the same settled state. The validator reported `PARTIAL 4/5`. The handoff mark must immediately follow the read. The helper timestamps witness construction, so a reviewer still needs to check whether the values came from a fresh read (`statelens/docs/SPEC.md:7666–7672`).
- Leaving an extra reply ready for the next fetch still earned `REACHED 5/5`. Only the comparison of resolver state caught it (`statelens/differential/src/digest.rs:166–171,217–227`).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/docs/SPEC.md#L7509-L7546

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/runtime/target_states.rs#L629-L666

**Replay limit.** Both sides run the same implementation, and settling can erase a timing difference. The fixture calls `done` itself, without the trusted runner's actor reports at release and end. The pinned script sends the fixture logs to `reach-verdict`, which now requires both reports. We predict `NO CONTINUATION` for an otherwise successful replay at this revision (`statelens/scripts/differential.sh:145–159`, `statelens/scripts/statelens.py:7202–7218,7578–7582,12241–12260`, `statelens/docs/SPEC.md:7548–7571`).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/test_statelens.py#L7300-L7352

### What can the reviewer credit?

**Draft workflow.** The prompt assigns the agent setup and witness code. The controller connects them to the existing driver, which reclaims control and checks safety over a fixed window in the same simulation. It never waits for progress (`statelens/prompts/synthesize.md:3–22,50–61`, `statelens/scripts/statelens.py:6468–6504`).

The controller replays empty input, then repeats with one earlier setup event withheld. It checks identities, order, the handoff and whether the control distinguishes the target. It allows up to three revisions and replays the retained version once more. Changed stage lines can leave `REACHED` annotated `nondeterministic` (`statelens/scripts/statelens.py:6913–6951,7050–7065,7120–7124,7430–7505,7616–7620,10847–10857,11072–11088,11235–11254`).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/test_statelens.py#L7534-L7546

**Separate experiment at `653279b8af` with uncommitted changes.** On three standard marshal bases, hand-written TS-0002 setups printed `reach 4/4` and passed both actor checks. The controller returned `UNVERIFIED 3/4` because of the final stage's entity bindings and control declaration. The authors leave real-agent synthesis unverified. We found no matching raw replay logs (`statelens/docs/SPEC.md:5248–5249,5417–5421`, `statelens/.gitignore:1–2`).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/docs/SPEC.md#L5286-L5295

**After edits.** The controller replays all retained cases for shared setup changes. A module-only edit rechecks siblings that name it and flags the rest. A build repair can change an audited predicate while its name and location still pass lint. The instrumentation campaign marks that coverage `UNVALIDATED` (`statelens/scripts/statelens.py:8291–8315,8939–8955,11327–11364,11391–11417,11520–11564`).

**Our handoff.** Give an independent reviewer the instrumented base, build, saved attempt diff (`statelens/scripts/statelens.py:10912–10931`), input and all three replay logs. Resolve the first divergent observation before assigning a repair. After integration, rerun any skipped case the decision depends on and renew any stale audit.

## DST-27 — Commonware's false stall and planted stall

**Was delivery still owed when the wait began?** Before assigning a stall to the sender, check for completion during the verifier's own reads. A fixed history can test the verdict. To discover whether delivery can interrupt those reads, schedule the production actor alongside the checker. Commonware runs one actor with a mock application and certificates, saving the cost of consensus and leaving agreement between nodes untested.

Source review, December 15, 2026. [The earlier account](../2026-12-14-commonware.md#a-false-stall-caused-by-when-the-test-looked) describes the race. PR 6237 changed only `store.rs` on `fuzzing` at `ae28317`. The [reviewed snapshot](../evidence/2026-12-14-commonware.json) at `49e1e2e` follows it with the same file. No original crash input, run trace or agent handoff was found. No upstream code ran.

### Why did the checker expect another delivery?

In parent `013e77f`, the progress check SF-1 sees no pending acknowledgment. It awaits the processed height `p`, the reported block by digest and block `p+1` by height. During those queries the application can receive `p+1` and hold its acknowledgment. That delivery enters the starting count. The actor allows only one outstanding acknowledgment, so waiting for further progress produces a false stall.

https://github.com/commonwarexyz/monorepo/blob/013e77ffede76b2597afe243a0e98d896cd55a86/consensus/fuzz/experimental/marshal/src/marshal/store.rs#L1274-L1321

SF-1 already required a floor set since restart, a report covering every such floor's round, a local reported block at or below `p` and a stored successor. The fix checks that the tip announced to the application covers `p+1` and rechecks pending acknowledgments. If none are pending, it records the count and submits the report without yielding. On `Feedback::Ok` it allows five 20 ms virtual sleeps, each followed by a mailbox query. A rise in `p` or a new delivery above `p` suffices. A duplicate at `p` no longer counts (`store.rs:399–423,1069–1084`).

https://github.com/commonwarexyz/monorepo/blob/ae28317360911438ba27169bd7f77e208300f9e9/consensus/fuzz/experimental/marshal/src/marshal/store.rs#L1300-L1364

### Which deliveries distinguish the cases?

The actor waits for storage sync and never dispatches above its finalized tip. A tip announcement can precede sync. If the actor omits the announcement, SF-1 can miss a stall entirely (`consensus/src/simplex/marshal/mod.rs:314–339`).

https://github.com/commonwarexyz/monorepo/blob/ae28317360911438ba27169bd7f77e208300f9e9/consensus/src/simplex/marshal/core/actor.rs#L1963-L2007

The tests extend a 29-step script including a graceful restart. `FuzzRng` uses the byte `[0]` to shuffle ready tasks. The harness delays archive syncs eight scheduler turns (`store.rs:768–848,1106–1115`, `runtime/src/deterministic.rs:582–615`).

- **No obligation.** Supply block 2 without a finalization covering it. The actor must wait.
- **Delivery due.** Report finalization 15, acknowledge blocks through 13 and prune away block 9. Setting a floor at 9 now waits for that block. Reporting finalization 13 should clear the wait and release the stored block 14 (`store.rs:433–438,851–866`, `consensus/src/simplex/marshal/core/actor.rs:2778–2845`).
- **Planted stall.** Repeat the second script in buffered mode. The reporter retains block updates from 14 onward with their acknowledgments and returns success. The application never sees those blocks (`store.rs:82–129`).

The first two scripts need only finish without panic in buffered and unbuffered modes. The plant expects `SF-1 violated` without checking which height triggered it or whether the hook intercepted it. The test trace omits SF-1's decision (`store.rs:974–1041`).

https://github.com/commonwarexyz/monorepo/blob/ae28317360911438ba27169bd7f77e208300f9e9/consensus/fuzz/experimental/marshal/src/marshal/store.rs#L2668-L2767

**Proposed handoff.** Keep the `exp_marshal_actor_standard_store_cert_mock` crash file, build, features and decoded operations. Replay twice on the failing revision. Resolve the first difference in query replies, delivery order or acknowledgments. Send a stale baseline to the checker author. Before assigning a missed delivery to the actor owner, independently confirm the stored finalization, completed sync, cleared floor and available capacity (`consensus/fuzz/experimental/README.md:74–80,115–117`).

After integration, have an independent verifier reproduce delivery during the queries without an alarm and run both `sf1_` tests. For the buffered pair, record SF-1 waiting for 14 in both, then normal receipt in one and interception with the matching alarm in the other. Keep that detail with the review. After a storage model change shifted schedules, Commonware chose to assert just the invariant name in permanent planted tests.

https://github.com/commonwarexyz/monorepo/commit/1dca1a8d773304c32a5e690a17d6be3e403d9c76
