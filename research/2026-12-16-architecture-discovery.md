# When should a swarm remove a mechanism?

December 16, 2026 · Evidence for [choosing a simplification](../discovery.md#would-removing-a-mechanism-help).

**Our synthesis.** Look for changes that repeatedly force several agents to maintain parallel paths. Ask one investigator which path actually runs, what it costs and which assignments would disappear with it. Ask another to find a caller that still needs it, especially after restart. Commission a bounded deletion once a verifier can check the surviving behavior independently of the code being removed.

We inspected Git history, source and team records. We ran no upstream workloads. The records establish some assignments by work area. They do not establish who wrote each change, simultaneous agent counts or savings over solo work.

## Which review findings deserve a writer?

**TempoLang's independent review.** The swarm's architecture group (ARCH) records findings from a review of `29a20b37`. Each work group must verify its findings, fix confirmed ones with the smallest change or challenge them with evidence. The table assigns three removals on one communication channel to the consensus group (CONS) and records two related features to keep. It also rejects a claim that the leader was polling without waiting. The team reports 702 polls in three seconds at `aca1aa76`, each requesting a one-millisecond timeout. That observation disputes the proposed cause on that workload. It leaves open whether polling costs too much.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L75-L92

**Was the feature even exercised?** The team withdrew an apparent 1.87% throughput gain from streaming selected transactions. It reports a diagnostic run with zero streams and 61 of 62 speculative builds used. The parent of the removal still shows a way this can happen. With streaming enabled, accepting the speculative child's block skips that send. If the child cannot supply a block, the other branch can still send. Before assigning a rewrite, ask a verifier to force both outcomes and confirm which path each run exercised.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/PERF.md#L284-L286

https://github.com/tempoxyz/tempolang/blob/56388ac915aa958a42259ba99a87d7e206727fe6/src-tl/node/val_glue.tl#L5352-L5378

**What actually disappeared?** The team also reports losses from overlapping builds and subdividing blocks. We counted 88 lines added and 2,057 deleted across 13 files at `7692112e`, matching the review. The speculative build remained, with its shared mapping reduced from 128 to 120 MiB. A separate mode still sends block parts. The RPC test dropped the check for a streaming hit. It still requires digest agreement and, with gossip enabled, inclusion of a transaction by another validator. These changes establish no measured saving in resident memory or end-to-end time.

https://github.com/tempoxyz/tempolang/commit/7692112ec4cb7657004a0858682f72cf0aa95d5f

Compare parent `56388ac9` and `7692112e` at `src-tl/node/propose.tl:3706–3716,3993–3995` then `3460–3467,3681–3683` and `tests/node/tlnet/rpc.sh:22–34,171–197` then `22–30,168–175`. See also `src-tl/node/val_glue.tl:4262–4268` and `src-tl/node/propose.tl:3814–3823` after deletion, and `docs/EXEC_ENGINE.md:5–16` and `docs/PERF.md:183–184,197` at `2bf936ba`.

## Which checks can retire with the code?

**Nanocode's planned split.** The [OneLog retirement plan](2026-12-16-swarm-discovery.md#would-removing-a-mechanism-help) calls for sharing approval holds so Pyramid can drop its copy. It distinguishes tracking tool effects from holding calls for approval. GateLog already tracked effects. The plan asks for simulations to move to GateLog or retire with their production code (`docs/thread-scope-on-gatelog.md:3–22,45–62,158–176`). The file survives unchanged across `22068ef`, which deleted the writer and both simulations below.

https://github.com/nanocodexyz/nanocode/commit/22068ef3fcbb924aee7b8b5830a81eafab4d1054

- **Implementation comparison.** The old `threadholds.rs` compared two implementations' replies, stored holds and uncertain calls. The comparison needs the retired implementation.
- **Independent expectation.** The old `holds.rs` kept its own expected calls. It checked that each expected call ran once with the right input and compared uncertain holds after reopening. A verifier can carry these checks forward if the caller still relies on those guarantees.

https://github.com/nanocodexyz/nanocode/blob/fd9b504a68472dea5761531d75c266fd35aec279/bin/nanocode-sim/src/holds.rs#L397-L421

At parent `fd9b504a` see `bin/nanocode-sim/cfo.sh:639–643` and, under `bin/nanocode-sim/src/`, `threadholds.rs:32–63,343–369,429–459` and `holds.rs:280–305,475–530,536–578,630–652,735–786`.

**What can the replacement demonstrate?** At `7cf552ee` we found two direct `GateHolds::open` calls in tracked Rust. Both are in one check of missing and corrupt records. Neither creates a hold. Repeating these calls cannot demonstrate recovery of an existing hold. We could not verify equivalent checks elsewhere or whether Pyramid retired its copy.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/silent_failures.rs#L925-L976

## Did the work disappear or move?

**Our prediction.** Start with an empty GateHolds session on a store that keeps records. Hold and then resolve one key at a time. Assume four distinct keys and all operations succeed. Resolution marks the entry and retains it. Each operation serializes the entire map. Eight writes encode `2 × (1 + 2 + 3 + 4) = 20` entries in total. Eight keys would encode 72 entries. This work already existed before the deletion. We have no measurements of downstream usage or regression.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/runtime/agent/src/gate_holds.rs#L69-L116

See also lines 30–59, 147–187 and 191–243. The ledger and the record check above match `22068ef`. Against `fd9b504a` the ledger changed imports and a type reference.

**Our handoff.** Give one reader the downstream caller and a second the former oracle. Pause immediately before resuming an approved call. Ask each reader to predict which call, input and uncertainty the next session should see. Resolve any disagreement with the owner. Have a verifier count each effect outside the restarting session. Compare total bytes written for the same history. Check which copy the next writer can stop maintaining. Missing caller evidence leaves that retirement open. [Split further edits](../methods/parallel-implementation.md#should-the-software-change-before-adding-writers) only when each worker can test its obligation independently.
