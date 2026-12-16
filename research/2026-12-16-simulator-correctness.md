# Does the simulator still exercise the changed behavior?

December 16, 2026 · Evidence for [qualifying a simulation](../methods/deterministic-simulation.md#can-the-judge-catch-the-defect).

**Our synthesis.** When agents change a shared simulator or the code it drives, have the writer name the decision that changed. Ask an independent verifier to trace its inputs from a real caller, witness the same decision under simulation and show which effect would expose a mistake. A handler can run on every build and never receive the decisive input. If all explorers depend on the same missing observation, give the harness to one owner first.

We inspected pinned sources, fixtures, Git changes and team reports. We ran no upstream code. The proposed assignments are ours. We found no agent dispatch records for these cases.

## Which changes does the checker notice?

**TempoLang.** The `sx_mc` model checker includes the real voter. At run time a lint reads the voter source again, rejects unlisted declarations it recognizes and requires a positive call count for each `@run` handler it finds. Mode 3 runs the mutants alone and skips the lint. We matched all 72 global declarations and all five handler names to the lists, and the counter increments to the calls. The lists say nothing about a new use of an existing variable.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/sx_mc.tl#L2927-L2946

TempoLang paths start at `src-tl/` in this revision. See `tests/sx_mc.files:1–2`, `consensus/simplex.tl:142–1480,1691–1882` and `drivers/sx_mc.tl:79–85,957–958,1004–1005,1017–1018,1030–1031,1080–1081,2330–2331,3040–3139,3389–3424`. The build wrapper is `scripts/sx_mc.sh:1–16` at the repository root.

**Parallel edits.** Run the verifier against the exact source used for the build. If a second writer changes an existing handler body between compilation and lint, the binary can exercise the old behavior while the new source still passes the name check. This is a risk inferred from the two reads.

## Can this driver reach the disputed branch?

**Suppose a writer changes certificate delivery.** The validator can pass verified certificate bytes to `sx_on_cert`. Both the checker and [the VOPR](dst/tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism) call it with length zero. The checker rejects a saved nonzero length. More schedules under these drivers cannot test whether the bytes reach the finalization callback.

See `drivers/sx_validator.tl:2048–2073`, `drivers/sx_mc.tl:1080–1082,1730–1739`, `drivers/vopr.tl:594–605` and `consensus/simplex.tl:99–101,1523–1534,1828–1834`.

**A smaller check that can decide it.** We decoded both `Z` records in the election fixture. Each has four header bytes, a 32-byte payload and two 48-byte signatures. For view 3 the parent is 2. For view 7 it is 5. For each, `simplex_elect` expects one callback with the correct epoch, view, digest and all 132 certificate bytes. It then resets the voter and supplies three votes for the same block. That case requires one callback for the view with length zero.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/consensus/fixtures/cw_elect_2026_10_0.txt#L117-L118

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/simplex_elect.tl#L349-L384

**Proposed control.** In a disposable build, make the callback always receive length zero. We predict failure 8 on the certificate case and a passing votes-only comparison. Have the verifier check both records ran. The driver requires at least one `Z` case. This checks byte delivery, leaving certificate authenticity to another check. The fixture generator is absent (`consensus/cw_elect_fixtures.tl:1–14`, `consensus/codec.tl:146–180,238–255`, `drivers/simplex_elect.tl:105–110,219–228,238–243,261–283,399–418,435–443`).

## Can the next explorer trust a restored state?

**A snapshot and its fingerprint can share an omission.** TempoLang uses one walk to save, restore and hash the model checker's state. During depth-first exploration it also replays selected paths from reinitialized voters. The trigger is a new state's fingerprint divisible by 64. A mismatch signals 90. The initial breadth-first loop lacks this replay check (`drivers/sx_mc.tl:1450–1478,1823–1837,1905–1971,1986–1996,2453–2463,2494–2545,2592–2624,2759–2808`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/ARCHITECTURE.md#L4705-L4717

**Team report.** Omitting `sx_anc_jn` triggered 90. Omitting `sx_proposed` failed liveness. The latter records the last proposed view and can prevent proposing again (`consensus/simplex.tl:1447–1465`). A value left over from a sibling history could suppress the next proposal. We did not find the original traces.

**Our control.** Save a checkpoint, explore a branch that changes the disputed field and restore the checkpoint. Have the verifier reconstruct that checkpoint independently from startup. Give both copies the same next event that reads the field. Compare the eligible actions and emitted effects. An omitted field can remain invisible to both hashes until its value changes something the walk includes.

## Did the simulated fault actually take effect?

**Which code needed repair?** TigerBeetle reports an assertion caught a simulator error after a timing change. Seed `5422620330620096919` accompanies the patch replacing an assertion that a replica was unpaused with a guard that skips its tick.

https://tigerbeetle.com/newsletters/2026-10-12-september-in-tigerland/

https://github.com/tigerbeetle/tigerbeetle/commit/ffa0542eaf8992dbb523be44b00193010f3807d1

**Where did progress stop?** Seed `16386448353927633962` accompanies a production repair. The newsletter describes a block never requested. The commit describes a peer repeatedly stopping before it could respond. Both boundaries matter. A request has limited space and a busy peer can skip the rest of a batch. The patch rotates pending reads while building requests (`src/vsr/replica.zig:3375–3385,11307–11338`). Before dividing repairs, ask the verifier for the block's position in each outgoing batch and which reads the peer actually started. We lack the original trace.

https://github.com/tigerbeetle/tigerbeetle/commit/1717efc2279889885eb2e351ac289d8466a70fa3

**Which activity stops?** At the later pin, a pause skips the replica tick, storage completions and append-only log processing. Clocks advance. Network delivery checks whether the message bus is enabled. Pausing leaves it enabled. Consider a normal, open replica with idle sync and an empty receive buffer. If a valid same-view peer ping is delivered during the pause, we predict handler entry and a pong attempt. This is a source prediction, separate from the reported tick defect.

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/src/testing/cluster.zig#L526-L600

Under `src/` see `vopr.zig:856–865,1687–1712`, `testing/cluster.zig:626–636,672–685`, `testing/storage.zig:372–413`, `testing/packet_simulator.zig:366–385,460–499`, `testing/cluster/network.zig:69–74,113–126,182–196,297–343` and `vsr/replica.zig:1294–1300,1633–1657,1679–1683,1694–1723,1763–1802,1845–1865`.

**Our control.** If the claim requires a fully stopped process, monitor handler entry as well as tick and storage callbacks during the pause. Require the same message to exercise the handler in an unpaused control. A quiet interval without a due message leaves the distinction open.

## Which results must the lead reopen?

**Our recommendation for parallel edits.** If one writer changes the driver while another changes production, have the verifier run the old implementation under both drivers where compatible. Check the same event reached the same decision. If the new driver now exposes an old defect, require it to reject the old implementation and accept the repair on that case. If the failure disappeared because the driver skipped the event, withhold credit.

[Reopen dependent approvals and rejections](../methods/competitive-implementation.md#when-the-evidence-changes) back to the change that broke the assumption. Rerun affected histories when the fault or restored state could have changed execution. If complete observations survive and only their interpretation changed, rejudge them. Independent investigations can continue.
