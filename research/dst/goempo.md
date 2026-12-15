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
