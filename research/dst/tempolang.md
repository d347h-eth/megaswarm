# TempoLang

## DST-04 — Differential execution as a simulator oracle

**What can the swarm trust the reference to decide?** Our synthesis is to give the verifier two distinct questions. Did the new backend preserve the interpreter's behavior? Compare the outcome and resulting state of each call. Did both paths apply the right rule? If writers can change that rule, require an independent expectation for the affected state. Both paths could agree on the wrong account.

**Which histories merit simulation?** For a known stale value, try a two-call fixture first. Set a value, skip its assignment on the next call and check exactly what changed. Generate sequences when the preceding calls that matter are unknown. Preserve the lifetime of the production state between calls. Starting a fresh process for each would hide TempoLang's example.

Static review of `sources/tempolang` at `2bf936ba925554f72f92a017c396aa3cfaeee8b7`. Bare filenames in DST-04 refer to `src-tl/dst/`. We ran no upstream code.

### When success hides the wrong balance

TempoLang describes the interpreter as its independent reference for `gen0`, the backend the node uses. The team reports finding a miscompile when it switched the simulator to that backend. A local variable declared inside a skipped branch could retain a previous call's value. The project records the fix as `f4f2327c` (`docs/BUGS.md:754`).

The driver parses the program once. A separate host runs the generated module. The team reports about 0.2 seconds to build that host per program and estimates 2.4 seconds to rebuild the whole simulator each time. Each call costs a pipe round trip. The host build omits the node bindings. Both paths limit list walks to 4,096 links. This leaves node storage and longer walks outside the comparison (`stdin.tl:1–14`, `main.tl:1145–1168`, `native_g0.tl:269–331`, `scripts/dst-host.sh:18–27`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/ARCHITECTURE.md#L11272-L11304

**Seed 1, mode 0.** This is our prediction from the retained `stale` mutant. We found no saved run of this failure. SplitMix64 chooses calls and arguments in sequence. The generator can adjust an amount using a bound evaluated by the interpreter. A change in interpreter state can therefore change later inputs even at the same seed. Host process scheduling remains uncontrolled (`rng.tl:5–56`, `main.tl:174–235,419–446,736–755,876–965`, `modes.tl:426–470,541–567,613–650,684–700,742–814`, `store.tl:79–94`).

1. **Set the local.** In `tests/dst/stale.tl:1–18`, `f(2, x)` sets `y = x` and adds it to balance 2 and the total. The first call uses `x = 0x6f9b6dae6f4c57a887b341d690d7a28a`, the low 128 bits of draws 14–17 selected by the initial upper bound.
2. **Revert, then skip.** `f(0, max_u256)` reverts with `Big` before assigning `y`. Next, `f(1, 0)` skips the assignment. The interpreter clears locals on entry. The mutant removes the generator's `g0_zlets` call, leaving the first amount in the module's persistent word. Both paths report success on this third call. Only the mutant adds that amount to balance 1 and the total. Even twice the amount fits under the cap, and the balances still sum to the total (`src-tl/interp.tl:1118–1139`, `src-tl/gen0.tl:1100–1122,1531–1538`).
3. **Catch the difference.** The host receives the simulator's writes and the call. It undoes the call's writes on failure if rollback is enabled, then returns the outcome and final values of written cells. The driver rejects faults and compares success or the exact revert name, then every scalar and map cell over the key pool, even after a revert. Expect exit 1 at zero-based `op#2`, reporting `cells differ after op f` at `bal[1][0]`. The diagnostic identifies the cell but omits its values (`native_g0.tl:199–263,342–384`, `g0host.tl:264–330`, `main.tl:820–874,979–1051`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/dst/main.tl#L979-L1051

### What if both paths agree?

**A separate rule can catch a shared mistake.** Once cells agree, the driver checks each path's state invariants. Both skip transition invariants (`src-tl/interp.tl:1374–1398`, `store.tl:603–651`). A separate language test credits `bal[b]` while recording shares for `a`. Both paths consume the same edited program. The checked-in expectation records failure of the per-account conservation rule at `op#5` on seed `0x5eed0001` (`tests/lang2/hand_cons_mutant.tl:1–21`, `hand.tl:1–11,216–234`, `scripts/lang2-test.sh:75–85`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/golden-tl/lang2/hand_cons_mutant.hand.out#L1-L2

**Frozen output checks repeatability.** The TIP-20 cases pin stdout hashes from the former Rust DST. The FNV-1a trace includes seed, operation indices and `ok` or error names. Arguments and cell values are absent. Two histories can match the same summary while crediting different accounts (`src-tl/tests/dst.run:1–14`, `scripts/test.sh:634–661`, `rng.tl:58–95`, `main.tl:1052–1110,1201–1234`).

**An independent recording can settle specific effects.** Recorded `tl-ref` sessions provide expected outcomes and selected cells for TIP-20. Replay compares both paths, then loads reference values into both stores. Later matches after a correction describe calls from restored state. The trace control changes one outcome and one cell and requires two divergent operations on each path. Live comparison requires `TL_REF` (`tests/oracle/traces.txt:1–10`, `src-tl/oracle/replay.tl:25–41,553–561,695–745,969–1025`, `tests/oracle/run.sh:196–205,259–277,395–409`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/oracle/run.sh#L259-L277

### Who gets the repair?

Upstream directs agents to run affected groups before pushing. The regular driver retains four seeds of 5,000 operations for `stale`. The core group plants the bug for one seed and requires exit 1 plus `cells differ after op f`. Its dropped-limb mutant accepts any DST failure at the chosen seed. We found no evidence of a separate judge or an agent assignment for either failure (`AGENTS.md:3–12`, `src-tl/tests/dst.run:28–29`, `scripts/test.sh:742–767`).

**Suggested handoff.** Let an explorer supply the program, revision, compiler and host builds, mode, seed and call prefix. For the planted failure, a verifier can give the altered driver `tests/dst/stale.tl` on stdin and arguments `1 1 5000 0 1` to print calls and native outcomes (`main.tl:985–1007,1169–1186`). If the calls differ, check whether the interpreter state used to generate them already diverged. If they match, verify the skipped declaration should read zero and capture both balances. Give the confirmed discrepancy to the backend owner. Keep the expected balance and control with the verifier. Require the integrated build to pass the original history. Check that reintroducing the error still fails at the same cell.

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

## DST-06 — Complementary protocol simulations

**Must the receiver use a certificate or fetch it in time?** For the first question, give one agent a fixed sequence. In TempoLang's regression 12 a voter in round (view) 81 must withhold its vote until given the certificate for parent view 1, then vote to notarize the proposal. If timely retrieval matters, leave the evidence with a peer. Simulate the race between reply and timeout (`simplex_regress.tl:340–360`, `tests/simplex_regress.run:1–2`).

Source review of TempoLang at `2bf936ba925554f72f92a017c396aa3cfaeee8b7`. Driver filenames refer to `src-tl/drivers/`. Other `.tl` and `.run` paths start at `src-tl/`. We ran no upstream code.

### Which question needs another driver?

- **Are the rules safe?** Both protocol sweeps exercise models. `proto_dst` checks safety under conflicting votes and progress in eligible views after recovery. `proto_ext_dst` adds failed certification and epoch changes. Its listed mode 0 checks safety and counts detected mutants without requiring any. Comparing one participant's new votes with Commonware needs mode 1 (`proto/dst.tl:1–23,553–600`, `proto_dst.tl:91–100,121–130`, `proto/simplex_ext.tl:24–39,47–52`, `proto_ext_dst.tl:840–853,944–993`, `tests/proto_ext_dst.run:1–2`, `proto/simplex_oracle.tl:3–12`).
- **Does the model permit this vote?** `simplex_dst` checks the real voter's output against what the model permits given the same deliveries, including conflicting proposals. Its six-view bound cannot exercise eviction from the voter's 64-view window. `simplex_long_dst` drops the model comparison to explore hundreds of views, checking votes, finalized chains and progress directly (`simplex_dst.tl:312–369,373–376,455–476,690–696`, `proto/simplex.tl:78–82`, `consensus/simplex.tl:82–88`, `simplex_long_dst.tl:343–382,455–509,1451–1461`).
- **Could a crash tear a vote record?** Use the VOPR in DST-05. The long driver's persistence hook does nothing. The team explicitly excludes Byzantine peers and the certificate resolver from the VOPR (`vopr.tl:48–53`, `simplex_long_dst.tl:384–386`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/HILLCLIMB.md#L2071-L2075

### A valid proposal arrives with evidence missing

**Team report.** Over 300 seeds targeting 200 views, disabling proposal-driven fetching yielded 13 refusals (code 13) and four stalls (code 20). Enabling it yielded zero failures.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/ARCHITECTURE.md#L5069-L5076

**Source-derived replay.** Take `simplex_long_dst 1 200 1592591032 1 33 1 2000000 0 0 0 3`. Change only the final argument to 2 for the positive case. Bare line numbers refer to `simplex_long_dst.tl`.

1. **Schedule the gap.** We calculated 15% drop and 10% duplication settings, maximum delay 15 and stabilization at virtual time 5,933 from eight SplitMix64 draws. Until then, partitions, crashes and reordered deliveries are possible. Afterward timers precede the earliest due delivery. Node 3 can still act as a lagging leader, proposing on the oldest eligible parent. For each skipped view, some honest voter must have held a certificate (a nullification). The receiver may lack one (70–78, 174–188, 400–428, 1188–1224, 1366–1397, 1495–1534, 1567–1572, 1592–1659).
2. **Fetch the evidence.** Both modes retain background repair and reuse stored certificates. Only mode 2 requests missing nullifications for the proposal, targeting the leader first. The simulated leader can supply any nullification an honest voter held. The driver uses the real resolver and voter but supplies zeroed signatures and its own request policy. The production validator limits its search to 256 views and verifies signatures (631–641, 693–705, 760–769, 857–863, 926–985, 992–1024, 1081–1100, `net/sxres.tl:590–601,679–715`, `sx_validator.tl:1501–1508,1540–1565,1615–1624`).
3. **Judge a refusal.** A voter needs all intervening nullifications to notarize. Check 13 trips when it instead casts a fresh nullify vote while holding the lagging leader's proposal and parent evidence but missing a nullification. The proposal must have arrived after stabilization. With up to 16 requests in flight, the check requires a delay of at least `55 + 34 × floor((view − parent view) / 16)` virtual time units from receipt for this seed (474–494, 631–636, 1109–1157, `net/sxres.tl:71–76`, `consensus/simplex.tl:1097–1143,1880–1896`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/simplex_long_dst.tl#L1109-L1157

### What the verifier can credit

The driver prints the first failure code and returns 1 on any failure. Both listed mode 3 controls require only exit 1. Exhausting the step budget can yield code 20 and satisfy the test. We found no trace identifying which check tripped at seeds 1592591032 and 1592591068. Mode 2 schedules 42 runs with 41 distinct inputs. Seed 1592591032 already occurs in 1592591000–1592591039. VOPR options 1, 4 and 5 also reuse three of the five `simplex_dst` voter mutants. Count each defect once and record which histories exposed it (1560–1567, 1583–1591, 1662–1673, 1740–1764, 1805–1808, repository `scripts/test.sh:638–657`, `vopr.tl:725–735`, `consensus/simplex.tl:132–142`, `simplex_dst.tl:713–738`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/tests/simplex_long_dst.run#L6-L11

**Proposed handoff.** Keep the judge with a verifier who records the revision, build, arguments and first failure code. Set argument 9 to the receiver index plus one for an `X` record with time, view, parent and first missing view (258–263, 1145–1153, 1709–1719). Require code 13 and the matching record for a refusal claim. Extra sends consume random draws. If mode 2 misses the gap, ask the explorer for a fixed sequence of deliveries that reaches it in both modes. Capture the request, reply and vote times. Assign the first missing action to its owner. The verifier should check timely retrieval through the integrated validator and repeat the control. We found no agent handoff.

## DST-07 — Storage and restart histories

**Which state may come back?** When a project promises durability on acknowledgment, record that acknowledgment and the next pending changes outside the restarting process. Require **all reads to fit one legal state**. Demanding the newest value everywhere can reject a legitimate rollback. Letting each key roll back independently can accept half a commit.

We traced a failure reported in TempoLang's ledger through the code at `2bf936ba925554f72f92a017c396aa3cfaeee8b7`. We ran no upstream code. Driver filenames refer to `src-tl/store/drivers/`.

### Block 2 acknowledged, block 3 in flight

TempoLang reports recovering block **0** with a planted error. The retained `crash_kept_ack_nosync` case runs `sh tests/store/crashmc.sh 1 6 2 1 0 8 3 64 0 0 6 1 3` on the edited copy. This selects seed 1, six blocks and a path that keeps unfinalized changes in memory (`tests/store/crashmc.sh:7–16`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L629

1. **Record the acknowledgment.** At block 2 the driver drops the unfinalized layers, commits from staging and records 2 when finalization returns. The edit skips syncing both copies of the write-ahead log record. While finalizing block 3 the driver allows recovery to 2 or 3 (`v2_dst.tl:980–992,3712–3718,3746–3783,3794–3800`, `src-tl/store/v2_wal.tl:516–523,537–564,629–648`).
2. **Interrupt a write.** Before each write or sync, the simulated disk sends a separate process the operation, bounds, durable image changes and pending writes. Pending writes can land whole, stop at a 512-byte sector boundary or disappear. The checker tries every combination in issue order up to three writes and 64 combinations. At point 16, before a 4,096-byte write at offset 16,384, five writes are pending. The first sample loses all five (`src-tl/store/simdisk.tl:52,609–625,668–695`, `v2_dst.tl:3382–3444,3596–3638`).
3. **Reopen.** A fresh child applies that outcome. With no record to replay, `v2w_open` succeeds. Block 0 fails the range check before any root comparison. For a legal block the checker compares its root, account and slot reads, then the root after staging a probe. The parent process receives separate model snapshots for each block. An in-memory trie computes both expected roots from the writes (`v2_dst.tl:489–543,2792–2811,2932–2965,3172–3200,3327–3363,3677–3686`, `src-tl/store/v2_wal.tl:1611–1640,1827–1836`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/store/drivers/v2_dst.tl#L3095-L3162

### Which checks need simulated power loss?

The team reports 3,381 recoveries at 184 crash points for the broader default workload, including interruptions during recovery (`src-tl/tests/crashmc.run:1–10`, ledger above).

**Known regression.** Two opens of a real file without intervening blocks suffice for the metadata bug fixed in `b1dd9c68`. One case expects the second open to fail before the timed process kills begin. Another restores the same defect and interrupts creation on the simulated disk (`docs/BUGS.md:301`, `tests/store/v2_kill.sh:70–94`, `tests/bugrev/v2_meta_reopen.rev:1–13`, `tests/bugrev/crash_meta_reopen.rev:1–14`).

**Known replay target.** The nonce database test reloads a checkpoint and targets epoch R. Canary 3 stops log replay at R−1. The height check accepts that shortened target. The independent read check still expects a nonzero value for key 512 × R, first written at R. The retained test requires exit 1 alone. The seed leaves forked reader timing uncontrolled (`src-tl/tests/ndb_dst.tl:34–36,58–96,150–188,357–370,474–505`, `src-tl/tests/ndb_dst.run:15`, `scripts/test.sh:638–656`).

**Rollback and restart.** After a revert, `state_dst.tl:6–14,234–273,303–345` rebuilds arrays from the operation log and compares reads, incremental roots and full roots. The wrapper checks genesis, capacity and five mutants separately (`tests/store/state_dst.sh:24–42`). To check if workers rebuild the right root, `r3_dst.tl:6–18,38–47,2150–2162` restarts them over a fresh model snapshot. Canary 90 keeps a stale one, though even a timeout satisfies its nonzero exit check (`tests/store/r3_dst.sh:346–363`).

**What supplies the answer?** The record table test copies state per pending block (`v3_rt_dst.tl:1–15`). For stored pages and logs, `v2g_dst.tl:7–28` uses a model. Two other drivers trust v2 itself for batched reads and roots (`v3_pf_dst.tl:1–15`, `v3_r3p_dst.tl:1–15`). Even after simulated crashes `sd_batch_dst.tl:1–12` checks batches against individual reads on the same device. All can miss errors shared with their reference.

### What qualifies for a repair?

The crash driver divides points across processes, each stopping checks at its first failure. For this case `bugrev` requires a changed copy, nonzero exit and the named range error with 0 recovered, but accepts other point numbers and write outcomes. It requires one verdict per selected case (`v2_dst.tl:2596–2603,3657–3665,4007–4022,4241–4244`, `tests/bugrev/run.sh:161–185,283–300`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/crash_kept_ack_nosync.rev#L10-L13

Our [earlier review](../2026-12-14-git-history.md#2-tempolangs-tests-also-need-tests) found compilation stopped a different mutation before its two-step comparison with a reference map could demonstrate the expected root disagreement (`tests/bugrev/xe_seam_noacc_cc_refck.rev:17–22`, `src-tl/tests/refck_d3xe.tl:18–26,69–76`). Upstream directs agents to run affected checks (`AGENTS.md:7–12`). We found no full trace or agent handoff for the reported storage failure.

**Suggested handoff.** Preserve the revision, compiler, edit, command, lane count and failure line. Have the verifier retain the model and match the phase, bounds and lost writes on replay. Give a confirmed early acknowledgment to the log owner. Require the integrated build to retain block 2 or 3 and the planted variant to lose both again. Restoring sync can renumber operations. The simulated device syncs when the caller waits for completion. Use a file-backed test for actual sync timing, directory persistence or concurrent merges. For errors confined to memory, check reads before restart. The team reports that this caught a defect the crash enumeration missed (`src-tl/store/v2_wal_sim.tl:79–107`, `docs/DISK_NODE.md:486–489,499–513`).

## DST-40 — Reference-supplied inputs in live simulation

**Who must choose the input?** With an unused hash and an empty slot, one fixed call tests the 300-second expiry boundary. If early rejections block exploration of later effects, let the reference supply a valid argument. Credit the candidate for what it does with that argument. If selecting it matters, test the candidate's caller separately.

We inspected TempoLang at `2bf936ba925554f72f92a017c396aa3cfaeee8b7` and decoded saved reference traffic. We ran no upstream code and found no corresponding candidate log or agent handoff. Bare filenames refer to `src-tl/oracle/`.

### Reaching the last slot

TempoLang needs a slot argument (`idx`) to look up the expiry of a hash in a ring. Its `check_and_mark_expiring_nonce` operation requires that index to equal its stored pointer. The production node reads the pointer to supply the argument. The test build removes those bindings (`examples/precompiles/nonce.tl:30–35,149–175,209`, `tests/oracle/run.sh:96–108`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/node/pc_lg_nonce.tl#L387-L398

**Recorded evidence.** We expanded the v3 reply deltas in `tests/oracle/nonce-T15.trc.gz` (`docs/ARCHITECTURE.md:11753–11776,11902–11916`). Using the recorded pointers and key lists, our SplitMix64 calculations for T15 seeds 1 and 2 matched all 4,000 calls, 1,301 time settings and 106 storage edits. Each of 2,624 `WITNESS` replies supplied the current pointer, changing the zero placeholder 2,380 times.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/oracle/nonce-T15.trc.gz

1. **Set up the wrap.** The driver keeps just the first and last six slots under observation. After call 239 of seed 1, an `ENV` edit moves the pointer from 6 to 2,999,995. Four successful marks advance it to the last slot, bypassing millions of ordinary writes (`live.tl:51–64,111–130,1364–1401`, `gen_nonce.tl:1–18,71–144`).
2. **Supply the index.** On the 255th call (zero-based replay step 267 including 13 edits), `EXTERNS2` supplies timestamp 1,750,003,471. The generator chose a hash of 32 `0x44` bytes and an expiry 300 seconds later. `WITNESS` returns index 2,999,999. The driver copies the returned arguments into `OP`. Rust calls its own implementation with just hash and expiry (`oracle/src/proto_programs.rs:59–64,192–211`, `oracle/src/precompiles/nonce.rs:174–184`).
3. **Check the writes.** The reference returns `OK`. Three of 58 observed cells change. The expiry becomes 1,750,003,771, the empty last slot receives the hash and the pointer wraps to zero (uncompressed bytes 123624–124247 from `WITNESS` through `CELLS`, starting at byte zero).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/oracle/live.tl#L1110-L1149

### What the next agent can judge

`oracle_live` sends requests serially to `tl-ref` and optionally records both directions. Offline replay feeds those pairs to the same comparator. The interpreter and linked native module use the pending `WITNESS` reply in preference to `OP` arguments. Each must match the outcome, including any rejection reason, and the listed cells. Both stores then receive reference values, so later agreement can depend on a correction (`src-tl/drivers/oracle_live.tl:126–147`, `live.tl:514–560`, `replay.tl:695–745,811–827,891–945,969–1055,1155–1175`).

**Proposed control.** The team reports no surviving nonce mutations, counting compiler rejections and excluding witness checks (`docs/ARCHITECTURE.md:12003–12023`, `scripts/mutate.sh:518–520`). Call the operation directly from the state before call 255, changing only the index to zero. Require `WitnessMismatch` and unchanged cells. Editing only `OP` would leave the effective argument intact.

**Which test catches the planted bug?** The planted `n-expiry-lt` changes `<= 300` to `< 300`. If executed on the recording, expect the first difference at step 5. The sixth call reuses a live hash at the boundary. The mutant would report `InvalidExpiringNonceExpiry` where the recording says `ExpiringNonceReplay`. The offline gate expects a compiler rejection, recorded as a skipped replay. With `TL_REF`, the interpreter test retries selected diagnostic failures without the conflicting clauses and accepts exit 1 alone. It uses seed `0x7e577000` for 1,500 steps. The unmodified live nonce test checks both paths over two 400-step seeds (`tests/oracle/mutants.txt:45,188`, `tests/oracle/static.txt:1–5,27–29`, `scripts/test.sh:980–989`, `tests/oracle/run.sh:69–74,157–169,322–348,395–453`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/oracle/run.sh#L412-L435

**Check the scope.** The default 400 calls include both examples. If full replay (`TL_HEAVY=1`) reaches its coverage check with every call matching, we predict `2/3` against a required `2/2`. The recording never calls the current program's third operation, `get_nonce` (`tests/oracle/traces.txt:18`, `tests/oracle/run.sh:45,230–257`, `src-tl/node/pc_lg_nonce.tl:18–26`, `replay.tl:1081–1100`).

**Suggested handoff.** Have the verifier retain the trace and control the comparison. Send the program and compiler revisions, both summaries and the first differing result or cell with the failing prefix. The operation owner can replay the decompressed trace without Rust. Require the verifier to repeat that check on the integrated build (`src-tl/drivers/oracle_replay.tl:7–21`). Pin the generator and `tl-ref` builds for fresh histories. For a disputed index, reproduce its selection through the node entry point before assigning a caller repair.
