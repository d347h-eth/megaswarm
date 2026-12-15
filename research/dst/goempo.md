# Goempo

## DST-16 — A small Go event simulator as an acceptance gate

**When is a small event queue enough?** Our synthesis is to ask where the competing choices occur. If production components accept explicit time and messages, let a queue choose the next delivery or deadline, resolve ties reproducibly and record the choices. A single invalid input can usually be checked with a fixture. If tasks race inside a component, a queue around it may expose the symptom without controlling the order needed to reproduce it. Consider [controlling task execution](commonware.md#what-repeats) there.

**Make the candidate's contribution observable.** If the rest of the system can finish without a worker's implementation, a passing run gives weak evidence for that contribution. Ask the scenario author to make the contribution necessary or have a separate observer verify it directly. Compare participants' observations for agreement and check the resulting artifact against the project's rules. If the participant and verifier share the disputed implementation, seek an independent reference for that part.

### What the Goempo checks establish

Every simulated validator must advance on a common chain. A fresh verifier then checks one validator's blocks and certificates using the same code Goempo uses for mainnet. The later mixed-client runs show how other validators could mask a defect.

Static review, December 15, 2026. Bare Go filenames are under `internal/sim`. Other paths are relative to Goempo's root, including `README.md` and `FRONTIER.md`. No upstream code was run.

https://github.com/gakonst/goempo/tree/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794

### Three fixed cases

Goempo asks agents to supply time and randomness as inputs so tests can repeat. Here the real Simplex voter, threshold signatures and distributed key generation (DKG) run inside simulated nodes. These nodes exchange Go values and build empty blocks carrying the parent's state root. After genesis they redistribute key shares to fixed members. This leaves wire compatibility, transaction execution, fresh key generation after genesis and process recovery outside the test (`README.md:5–7`, `node.go:63–74,139–150,180–211,388–413`, `FRONTIER.md:148`).

Each test requires `Run` and `Verify` to succeed. The leader and retry timeouts are one second, notarization two seconds. The default cap is two million events (`sim.go:14–23,319–323`).

- **Seed 1, four validators.** Latency 10–50 ms, no loss or outages. Reach height 24 within 600 virtual seconds and cross at least three eight-block epochs. The key check compares only the first eight identity bytes at genesis and the first transition.
- **Seed 7, five validators.** Latency 5–200 ms, 10% loss probability, node 2 offline from 3 to 15 seconds. Reach 20 within 1,200 seconds and cross at least two ten-block epochs. Node 0 must record zero failed reshares.
- **Seed 11, seven validators.** Latency 5–150 ms, 5% loss probability. Nodes 1 and 5 go offline at 1 and 2 seconds and return at 9 and 12. Reach 36 within 1,200 seconds and cross at least three twelve-block epochs. Node 0 needs only one successful reshare.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/sim/sim_test.go#L12-L56

### Seed 7, from delivery to verdict

This path follows the source. The snapshot contains no event log identifying exactly which packets arrived.

1. **Schedule.** The seed determines validator keys and a PCG stream for the network. After genesis, each node starts at virtual time zero. On each send, `flush` discards packets from offline senders, draws for loss, then draws latency for survivors. A heap orders deliveries and voter deadlines by time, breaking ties by insertion sequence. The clock jumps to each event (`sim.go:73–89,142–175,187–198,265–295,319–345`).
2. **Vote.** In epoch 0, view 1, node 1 proposes. Its notarize vote carries the digest. A peer missing the block requests it and returns `Undecided`. An arriving block can trigger reevaluation. Four matching votes can form a notarization. Application certification lets a voter sign for finalization (`internal/consensus/elector.go:35–39`, `internal/consensus/voter.go:160–180,320–349,387–461,640–657,693–705`, `node.go:277–289,415–451`, `sync.go:10–73`).
3. **Pause node 2.** Deliveries and timers for that node in `[3000, 15000)` ms count as events but are skipped without incrementing `Dropped`. At 15,000 ms a scheduled tick resumes the same in-memory voter if the run lasts that long. An old-epoch message can elicit the missing boundary block and finalization from a peer. No test requires the outage to overlap a boundary (`sim.go:148–175,286–288,319–345`, `sync.go:27–42,75–101,201–208`).
4. **Judge the transition.** At heights 9 and 19 each node recomputes the boundary outcome from dealer logs. With too few usable logs, it keeps its old output and share. That transition still counts. At node 0 this would fail the seed 7 assertion even if the chain verifies. A conflicting finalized ancestor fails locally. At collection each node's shared prefix must match node 0 and every head must reach 20. Exhausting time, events or the queue short of target yields `ErrStalled` (`node.go:350–366`, `sync.go:110–209`, `sim.go:308–373`, `internal/dkg/ceremony.go:203–218`, `internal/consensus/chain.go:49–55`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/sim/sim.go#L319-L373

### What independent verification means

`Verify` reads node 0's encoded chain from genesis. It checks heights, parent hashes and presence of consensus context. A fresh `consensus.Chain` checks supplied finalizations against epoch, block hash, context and signatures. Boundaries allow a later view in the same epoch. Each boundary must be certified before installing the next epoch's identity. The verifier shares Goempo's codecs and cryptography, trusts the simulated genesis and never reconstructs votes or dealer selection (`verify.go:32–114`, `internal/consensus/chain.go:142–230`).

**Source-derived check.** On an otherwise valid seed 7 chain certified at every height, clearing certificate 8 leaves a linked ancestor covered by 9. Clearing 9 instead triggers `ErrUncertTail` at that boundary. The tip also needs a certificate. Separate mainnet fixture tests require rejection of a wrong digest, epoch, view and tampered batch (`internal/consensus/chain_test.go:70–109`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/sim/verify.go#L65-L114

### Local rules and reported runs

The lead assigned one owner per package. Workers rebased, verified and pushed small changes to a shared local repository. Only the lead published to GitHub (`docs/HOW-IT-WAS-BUILT.md:53–75`).

Goempo requires a local build and `scripts/verify.sh` before pushing. Scores count only on a passing commit. The script runs these cases in `go test -count=1 ./...` alongside formatting, vet and Tiger. Agents must preserve checks and add a regression that fails before repair. The same file defines cases and assertions. I found no separate approval mechanism for judge changes or record of a worker receiving a failing simulator seed (`GOAL.md:3–13`, `LOOP.md:5–13`, `AGENTS.md:113–117`, `scripts/verify.sh:1–10`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/AGENTS.md#L43-L86

- **R6 simulation.** The report for `625567f` records 24, 20 and 36 verified certificates respectively and zero failed ceremonies in both faulty networks. The shallow clone lacks that revision. Later work changed the voter (`docs/HOW-IT-WAS-BUILT.md:147,186,206`).
- **R3 historical replay.** Agents compared gas, receipts root, bloom and state root with recorded mainnet headers through height 49,399,999 across seven binaries (`docs/HOW-IT-WAS-BUILT.md:81–87`).
- **R6e mixed clients.** Three Rust votes could hide a Goempo defect. With two Goempo validators, finality stopped at 3,590. Both returned `Undecided` on children of a notarized parent awaiting finalization. A separate engine regression withheld finalization messages and reportedly stalled at height 4 on old code. An accidental rerun of the old binary stalled at 2,529. After enabling execution on that branch, the team reports 120 blocks requiring both Goempo votes and an hour without forks or stalls (`internal/validator/engine_test.go:346–375`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L148

An earlier mixed run shows a handoff outside the simulator's reach. A Rust validator's empty block 1 changed the state root. The devnet worker sent raw blocks to the validator agent. Restricting genesis to the supported forks let the same binary advance.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/DEVNET.md#L143-L191

### Suggested handoff

Have a worker return the revision, Go 1.26.10 and vendor snapshot, complete configuration, first failing check and affected height or node. Replay with `go test -count=1 -v ./internal/sim -run '^TestFaultyNetworkStaysSafeAndLive$'`. Record events through the first failure. The built-in summaries follow successful run and verification checks and provide no schedule digest. Compare time, sequence, recipient and payload on unchanged code. A changed send order shifts later random draws.

Give one owner the failing transition. Have the verifier retain the original test, confirm the fault is still injected after repair, check that removing certificate 9 still fails and rerun the gate on the integrated revision. For a claim about compatibility with another client, exercise both clients where progress depends on the behavior under review.

## DST-33 — Delayed certification in the voter

**Must the same work resume?** A count can show that work continued. To judge a retry, follow one request through the wait, approval and first permitted action. For Goempo's local rule, one voter can receive a valid notarization and retry before timeout (`internal/consensus/voter.go:493–517`). Four signers and message delivery earn their cost when testing agreement after a skipped round.

Goempo reports adopting Commonware's rule to certify before voting to finalize (`docs/HOW-IT-WAS-BUILT.md:206`). The previous voter could vote immediately on notarization. Commit `869e15b` added the application callback and test together. The old interface cannot run this test unchanged. I found no failing trace, agent handoff or independent review of this case.

https://github.com/gakonst/goempo/blob/e4552588f6a1d23ea2c09d3b3cacdba3f41abb52/internal/consensus/voter.go#L582-L599

https://github.com/gakonst/goempo/commit/869e15bf4727a6824c1e8de9340ccfdcdce6eb2e

**Fixed schedule from source at `1e6bc8b`.** No upstream code ran. Bare filenames refer to `internal/consensus`.

1. **Reach the wait.** Four voters start with fixed keys. Before delivery the test sets `Undecided` for all leaders in views 0–15 in a shared map. Other payloads default to `Accept`. In epoch 3, view 1, leader 0 broadcasts its notarize vote. Peers verify the proposal. Three matching votes produce a notarization. Now `Certify` returns `Undecided` and the voter withholds its finalize vote (`voter_test.go:12–52,69–103`, `elector.go:35–44`, `voter.go:160–180,320–349,387–414,640–657,693–705`).
2. **Cross a timeout.** Broadcasts go to peers in send order. Only an empty queue advances time by 50 ms. At 2,000 ms all four vote to skip view 1. A quorum lets view 2 build on genesis and reach its own pending certification (`voter_test.go:105–146`, `voter.go:132–140,244–254,300–318,719–730,751–782`).
3. **Release at 3,050 ms.** The test requires zero finalized outputs and checks every broadcast. One premature finalize vote fails even without a quorum. The test switches all entries to `Accept` and calls `Reevaluate` on each voter. Each retries in view order. The prior nullify vote bars signing for view 1. View 2 gets a finalize vote. A quorum produces finalized outputs (`voter.go:733–749`). Each wait allows 4,000 steps.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/consensus/voter_test.go#L168-L190

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/consensus/voter.go#L416-L461

**What can pass?** The test records no `Certify` calls and ultimately requires only one finalization per voter. We predict that even if `Reevaluate` omitted `certifyAll`, view 2 could time out at 4,000 ms and a fresh view 3 could satisfy the count. The real validator's `Certify` reuses verification and may request missing blocks. The fake leaves that path untested (`internal/validator/app.go:63–96`).

**Proposed handoff.** Replay `go test -count=1 -v ./internal/consensus -run '^TestVoterCertifyGatesFinalize$'` with Go 1.26.10 and the pinned vendor tree. Have a verifier retain the schedule and record time, deliveries, verdicts and votes by voter, view and digest. Require `Undecided`, then `Accept`, a finalize vote on reevaluation and matching finalizations for the same view 2 proposal. In separate copies, require one early `KindFinalize` vote from voter 0 to fail `voter_test.go:180` and a skipped retry to fail the new check. Send a missing wait to the scenario author and a reproducible violation to the voter owner.

## DST-34 — Reproducing a mixed-client stall in the validator engine

**What must survive a smaller reproducer?** Give one repair owner the last committed state, the input already usable, the confirmation still missing and the next decision that failed. If only the order matters, withhold that confirmation in a test. When all simulated peers share the defect, a stall can move one step earlier. Keep a working producer so a reviewer can tell whether the receiver mishandled an input or never saw it.

**Goempo's incident.** On the private devnet, Rust leaders built on block 3,591. It was notarized, so it could serve as a parent while finality stood at 3,590. Both Goempo validators returned `Undecided` on the children, leaving two votes where three were required.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/DEVNET.md#L159-L191

**History check, December 15, 2026.** On `92b8df1`, a parent ahead of the committed head blocked proposals and left verification undecided (`internal/validator/app.go:17–29,77–104`). Four old Goempo engines could therefore stall before anyone supplied a child. Commit `3c791cf` added the regression, packet filter and repair together. All seven changed files match the reported rerun revision `e3ac1c6`. The team reports a stall at height 4 on old code. I found no trace of that run. Copying the whole test file back to `92b8df1` would require adapting it to the earlier `Chain` interface. No upstream code ran here.

https://github.com/gakonst/goempo/commit/3c791cf1ef5d773b472ede9a2f611d4e641d1565

### What the regression actually checks

Bare Go filenames refer to `internal/validator` at `1e6bc8b`.

1. **Withhold delivery.** Seed 7 drives keys and distributed key generation (DKG). Four Goempo engines process encoded packets in send order. Time advances by 25 ms only when the queue empties. The filter drops finalize votes and certificates before peer delivery, leaving notarizations and local votes intact. It targets view 5 of epoch 0 until all heads reach 10, then view 5 of epoch 1 until all reach 30. Epochs span 20 blocks (`engine_test.go:17–29,120–122,182–213,224–279,346–366`).
2. **Extend the branch.** After application approval, the voter can use a notarized parent before finalization. The engine walks stored parents back to its committed head, reverses the path and supplies it to the builder and verifier. Finalizing a descendant lets each engine commit pending ancestors in order (`internal/consensus/voter.go:132–140,300–343,387–414,425–454`, `app.go:17–49,79–111`, `engine.go:562–589,612–703`).
3. **Judge progress.** Each phase checks engine errors and allows 400,000 steps. The test compares hashes from genesis through 30 against node 0 and requires node 0 to reach epoch 1. **A filter that drops nothing could pass.** The ordinary test already demands matching chains through 62. The regression never checks for a drop or a pending parent at the child vote (`engine_test.go:255–293,360–375`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/validator/engine_test.go#L346-L375

**How much execution is needed?** `memChain` checks links, copies the parent's state root and supplies fixed players. A companion test withholds finalization at heights 11–18 and checks that the DKG outcome at 19 names three dealers (`engine_test.go:50–106,383–437`). For branch execution alone, `TestLocalExecutesOnPendingBranch` uses the real builder and temporary storage. It requires the same child to execute with its pending parent and fail directly on genesis. Building must leave the head unchanged (`cmd/goempo/validator.go:139–181`, `internal/node/local.go:285–357,390–403`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/local_test.go#L80-L116

### How to credit the repair

**Proposed comparison.** Have an independent reviewer keep the filter and assertions fixed. Replay `go test -count=1 ./internal/validator -run '^TestEngineBuildsOnNotarizedUnfinalizedParent$'` with Go 1.26.10 and the pinned vendor tree (`AGENTS.md:50–61`). Record packets, drops and head hashes. Flag the first difference on repeated runs of the same build. Confirm dropped votes in both targeted rounds on the integrated build.

In disposable copies, restore the two old checks one at a time. The old proposal check should prevent a leader from building on the pending parent. The repaired leader should succeed. Then supply that same valid child to both receiver versions while the parent is still pending. Require `Undecided` with the old verification check and a notarize vote followed by matching commits after repair.

**When is a mixed run worth it?** Goempo must propose and vote alongside Rust validators (`GOAL.md:13`). Verify the running binaries first. A failed replacement reproduced the halt at 2,529. With Goempo `e3ac1c6` and Rust `c8b89f9b6d`, stopping one Rust signer made both Goempo votes necessary for new certificates. The devnet agent reports 120 blocks of progress and a separate hour without forks or stalls over 30 seconds. The team describes separate validator and devnet assignments. I found no record of who wrote or independently accepted this regression (`docs/HOW-IT-WAS-BUILT.md:188–197,217–218`).

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L169

The harness infers participation from progress. Its monitor can skip a lagging peer at a height without revisiting it. Require per-peer hashes and Goempo's vote on a Rust child while its parent is pending to credit that exact path. The private run leaves that timing unconfirmed and says nothing about deployed validators (`scripts/devnet/devnet.sh:239–270`, `scripts/devnet/monitor.py:69–110`, `scripts/devnet/votes.py:4–11`).
