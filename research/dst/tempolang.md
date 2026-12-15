# TempoLang

## DST-05 — A custom VOPR and enforced determinism

**When is a stall a failure?** Our synthesis is to give scenario authors the project's permitted faults and give the verifier the conditions under which progress is owed. If a pause is allowed while a dependency is unavailable, check safety throughout the interruption, restore the required conditions and measure progress from that point. If service must continue through the fault, waiting for recovery would miss the violation.

Decide whose progress counts and what proves it. Catching up to old work may satisfy a recovery goal while leaving new work blocked. If the search budget runs out before the required observation, return an unresolved case. A simulator's step limit alone supplies no project deadline.

**Which behavior needs simulation?** A scripted crash, a replaceable storage hook and an observer that survives the crash can expose an early acknowledgment. Vary peer order and timers when they determine whether the error becomes visible. TempoLang's VOPR keeps the real voter and remembers votes even if the voter forgets them. Its compiler restricts sources of nondeterminism. The driver still has to control their values and check the outcome.

Source review of `sources/tempolang` at `2bf936ba925554f72f92a017c396aa3cfaeee8b7`. Driver citations refer to `src-tl/drivers/vopr.tl`. No upstream code was run.

### Where the compiler stops

TempoLang credits TigerBeetle for the fault model and two phases. Its own rationale is that tl0's direct call graph and lack of a hidden runtime make transitive checks cheap. Build lists select the host functions. The VOPR links the real Simplex voter to simulated hooks in one process (`docs/HILLCLIMB.md:1702–1709`, `src-tl/tests/vopr.files:1`, `src-tl/node/val_glue.tl:1674–1685`).

`tl0c` walks from `@deterministic` roots, stopping at declared `world` functions and explicit `@nondeterministic` function escapes. It rejects reachable raw clock and randomness calls. A fixture expects error 201 when a helper bypasses the declared clock. That clock itself can read real time. The check misses values flowing back from those functions, some address dependencies and races in forked workers (`src-tl/tl0c/checked.tl:120–127`, `src-tl/tl0c/det.tl:675–747,819–855,955–994`, `tests/det/reject_det_clock.tl:6–14`, `src-tl/tests/det.run:4–9`, `docs/HILLCLIMB.md:2056–2070`). The simulated world, voter and driver all opt in. The driver's argument readers are declared inputs (`src-tl/world/sim.tl:453`, `src-tl/consensus/simplex.tl:2241`, driver 971–999, 1090).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/tl0c/det.tl#L675-L747

### Seed 1, mutant 3, check 4

The team reports this failure for a planted durability bug. The code explains how it happens. No trace in the snapshot identifies the node, view or crash time.

1. **Schedule four voters.** One SplitMix64 stream chooses fault rates, clock offsets and drift, then individual faults and the next ready delivery or timer. Loss, duplication, delays, clogs and partitions can reorder or suppress messages. Pauses defer due work. Packets due while down are discarded. With nothing ready, virtual time advances by at most 20 ms (driver 55–65, 689–720, 775–807, 862–938, `src-tl/world/sim.tl:95–127,171–197,257–275,320–336`).
2. **Acknowledge too soon.** Deliveries and timers invoke `sx_on_vote`, `sx_on_cert` and `sx_on_timeout`. Enqueuing a new vote requires a token from `sx_journal`. Mutant 3 makes the persistence hook return while the latest 64-byte record awaits the next write. The call order holds while durability fails (driver 345–366, 582–631, `src-tl/consensus/simplex.tl:1229–1277,1297–1302,1329–1343`).
3. **Catch the forgotten vote.** Before network loss, `vflush` records each fresh vote by node and view. A crash clears the pending write. Restart retries transient reads, keeps complete records and calls `sx_restore` to rebuild the voter's own votes. The simulator's ledger survives. Voting to notarize a different block in the same view trips check 4 even if no peer received both votes (driver 514–579, 636–684, `src-tl/consensus/simplex.tl:1984–1996,2097–2142`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/vopr.tl#L514-L579

### Safety under faults, progress after recovery

Checks 5–6 catch voting to both nullify and finalize, or to finalize a different block from the earlier notarize vote. On finalization the driver reconstructs missing ancestors, checks that the chain extends the previous tip and compares block IDs and rolling chain hashes per height (checks 1–3). The driver retains the first failure (driver 129–135, 260–327, 525–539).

After 20 virtual seconds the driver heals links, disables injected faults, resumes or restores every voter and records each one's height. Delays and drift remain. Each must advance three blocks within 30 seconds or trigger check 7. Catch-up counts. Equal final heights are unnecessary. One potential gap is that exhausting four million steps during recovery exits without a final progress check. I found no reported instance (driver 55–65, 810–860, 939–942, `src-tl/world/sim.tl:383–398`).

The harness uses round-robin leaders. A block's 32 bytes encode ID, view, height and parent ID. Three distinct voters suffice for the driver to announce a certificate without signatures or certificate bytes. This leaves execution, actual state roots, block retrieval, BLS verification, Byzantine tolerance and real disk sync untested (driver 198–258, 425–462, 595–609, `src-tl/consensus/simplex.tl:1944–1975`, `src-tl/drivers/sx_validator.tl:889–909,2626–2628`, `docs/HILLCLIMB.md:2071–2075`).

### Reported results and retained checks

The team reports zero failures in 20,000 seeds of the unmodified protocol in 3 min 12 s. In 500 seeds per mutant it caught finalize after nullify 476 times, dropped retransmissions 484, early acknowledgement 450, reduced quorum 138 and lost journal 277. Reduced quorum first stalled at seed 3. Conflicting finalization appeared at seed 38. Option 9 deliberately exceeds the single journal's recovery model with latent corruption (113 catches, first at seed 5, check 4).

Two early failures exposed simulator defects. Writes landed after death. Now only a prefix of a torn record lands, and the handler drops subsequent writes and queued votes. Restarted voters could miss old notarizations forever, so the driver now gossips certificates and resends recent ones on timeout (driver 367–390, 464–510, 544–549, 622–630, `src-tl/world/sim.tl:402–428`). The shallow snapshot lacks the original failing runs and repair history.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/HILLCLIMB.md#L1877-L1896

`swarm` loops over consecutive seeds. It requires zero failures normally and **any** failed check for a nonzero option. The default list retains 300 normal seeds, replays 7 and 174 and 50 seeds per mutant except 100 for reduced quorum. `TL_HEAVY=1` adds 20,000 normal seeds, 2,000 per mutant and 500 for option 9. These lists check exit status alone (driver 1020–1059, `src-tl/tests/vopr.run:1–15`, `src-tl/tests/vopr.heavy:1–10`, `scripts/test.sh:610–662`).

### What to hand off

For the reported check 4 failure, the driver would return exit 1 from `vopr seed 1 3`. Yet `vopr replay 1 3` succeeds if two in-process runs match on event hash, steps and verdict, even if both fail. The hash covers event kind, node and two fields. It omits the separate timestamp printed by `vopr trace 1 3`. Compare fresh-process traces at the first differing line. The team reports seed 174's hash `b0aead4f14834a80` and repeatable cross-process outputs. The lists pin no hash (driver 175–194, 945–968, 1060–1088).

Upstream directs agents to run affected local checks and push directly. The light workflow omits the general driver group. A standing seed campaign is proposed. I found no VOPR dispatch record, protected judge or evidence of agents resolving these failures (`AGENTS.md:3–12`, `.github/workflows/light-gate.yml:3–7,125–179`, `docs/EXEC_ENGINE.md:922–938`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/AGENTS.md#L3-L12

**Suggested division of work.** If recovery stalls, have the scenario author show that the required peers, messages and timers became available. A missing prerequisite may implicate the simulator. For a reproduced violation, give the repair owner the revision, compiler and driver hashes, command, verdict and trace through the violation. The evaluator retains the case and judge, checks that the repair survives the same crash and requires the mutant to trip the intended check. A changed draw order can make a seed pass by missing the crash.
