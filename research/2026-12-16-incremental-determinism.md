# How can agents make a production path replayable in stages?

December 16, 2026 · Evidence for [building a custom simulator](../methods/deterministic-simulation.md#what-should-the-first-writer-build) and [dividing implementation work](../methods/parallel-implementation.md#should-the-software-change-before-adding-writers).

**Our synthesis.** Start at the decision another agent must reproduce. Trace which external inputs can change it in the actual build. If one recorded input settles the claim, hand off that case. If several callers depend on the same uncontrolled clock, give one writer the clock interface and its simulation replacement. Split work on the callers once the verifier can vary that clock and replay both outcomes.

**Our proposed control without compiler support.** Replay the real caller at different times with the same simulated clock readings. Then vary only the simulated readings across a deadline. If outcomes still follow host time, investigate that dependency before adding explorers. Credit the tested path only.

We reviewed TempoLang history through `2bf936ba`. Source paths refer to that revision unless specified. We ran no upstream code and found no record tying these edits to particular agent assignments.

## What changes when more agents edit the path?

**Mark the boundary.** TempoLang introduced a compiler check that follows direct calls from marked functions. A declared `world` function is a seam where another build can supply the host operation. The check stops there. The team marked consensus, protocol and networking code, exempted a fetch program and reported byte-identical builds for eight targets. Its `scripts/det-facts.py:2–7,47–66` lists the dependencies of a function in a selected build by scanning the text. Use it to find shared inputs. The [simulator still has to supply the values](dst/tempolang.md#where-the-compiler-stops).

https://github.com/tempoxyz/tempolang/commit/4f465a8d68f3b7debeecbdd45794a33345036e6f

https://github.com/tempoxyz/tempolang/commit/99c7698749c4a8208636597ad96ee2e5d0e6637b

**Catch omissions.** When coverage expanded to `node`, `exec`, `store` and `xe`, the compiler saw a combined program without file paths. A separate meter checks that each in-scope file with functions declares a mode. The generator marks its output too. A writer can exempt one function with a reason. The compiler stops following calls at that *escape*. Paired fixtures expect a call to an escaped clock reader to pass and a direct clock read in its caller to trigger error 201 (`docs/HILLCLIMB.md:1944–1962`, `src-tl/tl0c/det.tl:675–747`, `src-tl/tests/det.run:50–57`, `tests/det/ok_det_fn_escape.tl:5–12` and `tests/det/reject_det_fn_escape_callee.tl:4–15`).

https://github.com/tempoxyz/tempolang/commit/f6ef3a61b7252f18af09aaae81d91171e8598295

**Narrow the exceptions.** The team reports cutting the consensus path's unchecked lines from 1,143 to zero. In `e9d589f1` the proposer stopped exempting its entire wait function. Only the sleep moved behind `pr_fx_nap`. Reproducing whether the child finishes in time still requires controlling the clock and when the child publishes its result.

**Who must update the harness?** The same commit changed worker startup to use `nd_fork` and updated five harness manifests. The retained harness replaces that call with `mch_fork`. When one agent changes a call another intercepts, ask the verifier to show which function each build actually invoked.

https://github.com/tempoxyz/tempolang/commit/e9d589f1ec8a8e913007b4cef756ccb38258a1b4

See `src-tl/node/propose.tl:4153–4199` in its parent and `2257,3826,4155–4201` after, `src-tl/node/fpx.tl:201–224` in both and `tests/conc/fpx.files:233–238` at the review pin.

## Can two passing edits exceed one limit?

**Which change counts as progress?** A floor on deterministic lines penalized deleting checked code. TempoLang made the count and percentage informational. It caps unmarked files, escaped function lines and the gap on the consensus path. The gap excludes declared seams. To stay within the escape limit, a later change moved a call from an exempt worker loop into a checked helper (`src-tl/node/rpc_fw.tl:1785–1799`, `src-tl/xe/xe_in.tl:89,996–1029`).

https://github.com/tempoxyz/tempolang/commit/a3d561fb27126edb8e1c3bff8cd0eefac26a9040

https://github.com/tempoxyz/tempolang/commit/3ea023d30e96de3f67ad19adac0f2c2b115e12f5

**Our recount.** We applied the directory rules in `docs/ARCHITECTURE.md:3526–3559` to the source. Of 335 in-scope files with functions, 295 are on the consensus path as defined by those rules. All 26 individually escaped functions and the one escaped file fall outside that path. Counting each function from its first attribute or declaration through its closing brace gives 1,285 lines in those 26 functions plus 1,067 in `src-tl/net/p2p_fetch.tl`. That leaves **three lines** under the shared limit of 2,355.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/scripts/meter.d/det.sh#L28-L70

See `scripts/meter.sh:78,248–251,402–419` and `src-tl/tl0c/checked.tl:120–127,215–228,413–459`. The meter counts annotated lines. The build checks the calls.

**Predicted integration conflict.** Suppose two writers each add two lines inside different escaped RPC functions. Each branch fits at 2,354. Together they reach 2,356. Neither edit changes the consensus gap. We recommend [rechecking the combined revision](../methods/parallel-implementation.md#when-the-base-moves) against the agreed scope and limits. Give the verifier any proposed rule changes separately. Review new escapes, seams and exclusions by name even if deletions elsewhere absorb the increase.

TempoLang asks agents to rebase and run affected checks locally. Its light workflow describes itself as non-blocking (`AGENTS.md:3–12`, `.github/workflows/light-gate.yml:3–12,45–46`).

## What can still vary with zero reported gap?

**Who chooses the seed?** In the index test `200000 3 0 0`, the first random draw supplies the index seed, the next two select the operation and free slot, and the fourth supplies the first digest word. We calculate seed `0x80c66b7eb0a92c79`, word `0x7986c62ead4c4559` and initial hash table position 64,919. The test build omits the production caller (under `src-tl/tests/`, `d3e_dix.files:1–4`, `d3e_dix.run:5–10`, `d3e_dix.tl:80–93,134–147,194–232`).

The caller mixes the clock and process ID, both declared inputs. Keep that digest word and substitute process ID 42 and clock readings of 100 and 101 nanoseconds. The predicted cells are 9,071 and 34,103. With `K = 0x9E3779B97F4A7C15`, the seed is `clock XOR (pid × K)` and the cell is the high 16 bits of `(word XOR seed) × K`, using 64-bit wrapping products.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/node/state_disk3_xe.tl#L227-L247

See `src-tl/xe/xe_sys.tl:66–74,207–209,258–263`, `src-tl/node/state_disk3_dix.tl:21–37,69–98,140–153` and `docs/HILLCLIMB.md:2041–2045`.

**Our handoff.** Lookups can agree despite different placements. For a dispute about placement, hand the verifier the effective seed and operation sequence. For a dispute about how the caller chose that seed, preserve both host values and run the real caller. More trials of the isolated test cannot settle the second question.
