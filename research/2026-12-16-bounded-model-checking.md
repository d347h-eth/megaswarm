# When should a swarm check a bounded set of schedules?

December 16, 2026 · [Designing a simulator](../methods/deterministic-simulation.md#what-should-the-first-writer-build) · [Running a verification wave](../methods/adversarial-verification.md#run-a-verification-wave)

**Our synthesis.** Use a fixed regression for a known order. Use bounded model checking when agents can name a small set of choices whose interactions must be covered together. Keep [seeded simulation](dst/tempolang.md#dst-05--a-custom-vopr-and-enforced-determinism) for longer histories and faults the checker abstracts away. One runner can divide the search. Give another coding agent a distinct question about the model, the implementation or the evidence required to accept a result.

We inspected TempoLang at `2bf936ba925554f72f92a017c396aa3cfaeee8b7` and its history. We ran no upstream code. The parallel workers below are processes. We found no agent handoff or comparison with solo work for these searches.

## Which choices must fit in one search?

**Choose what to enumerate.** TempoLang's VOPR can tear a journal write. Its explicit-state checker `sx_mc` keeps the journal in memory and makes persistence a no-op. It varies the order of message deliveries, timeouts, crashes and callbacks. After a crash the real voter restores from its journal. A separate model checks which fresh votes the voter's information permits (`src-tl/drivers/vopr.tl:367–380`, `src-tl/consensus/simplex.tl:1229–1256`, `src-tl/drivers/sx_mc.tl:617–619,726–806,958,1081,1116–1127,1259–1325`).

**Divide the states.** The parent builds a frontier breadth first. Workers take states from a shared counter and search depth first. The header describes private visited tables. The code shares one table of 64-bit fingerprints. Workers can repeat work and a collision can skip a state (`sx_mc.tl:71–77,2002–2037,2444–2463,2653–2688,2759–2777,2825–2855`).

**Team reports.** The initial default suite checked 12 of 14 transition categories against the model. The later suite reached 14 of 14 across six configurations. Allowing two votes from a faulty peer exposed the rejection of conflicting votes. Allowing a certificate across two voting rounds (views) exercised jumps past views.

https://github.com/tempoxyz/tempolang/commit/663f46892d9a59ac7f2fb3b5586e0d847aca62ec

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/ARCHITECTURE.md#L4718-L4751

**Our reconstruction.** The summary takes the maximum view and maximum crash count separately. Both default and heavy suites yield bounds of two views and one crash. We decoded the nine four-bit fields in each configuration, low bits first. In the default search `0x800000111` allows one view and one crash. The two-view case `0x810000021` allows one certificate and no crash. **None of the twelve configurations for the unmodified voter combines two views with a crash.** A separate run with planted defects allows both (`sx_mc.tl:3357–3382,3421–3435,3454–3467`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/sx_mc.tl#L3232-L3319

**Why keep the omission visible?** The team reports trying two views, a crash and a certificate together. A vote looked forbidden because the model had forgotten which earlier views were nullified. The voter recovered that information from the journal. After correcting the model, the team ran the search for eleven minutes on twelve workers without finishing and left it out of both suites (`docs/ARCHITECTURE.md:4734–4743`, `sx_mc.tl:1086–1114,1156–1175`). Ask a verifier to compare what each side recovered before assigning a voter repair. Keep the combined case open even if the individual checks pass.

**Recovery has a separate bound.** The default base case tests progress from every visited state. The other five select fingerprints divisible by eight. Each selected state gets one prescribed recovery schedule. Every honest voter must finalize a block beyond the highest view anyone had finalized before recovery, within three timeout rounds. This leaves other recovery orders open even after a complete safety search (`sx_mc.tl:2194–2263,2466–2479,3322–3347`).

## Can more workers share the expensive part?

**Separate the caller from the callback.** For a stalled vote, we would ask one investigator how the voter handles pending certification. Both the VOPR and `sx_mc` simulate that answer. A second can independently check when the node must answer using `node_mc`, which invokes the real certification function. Have the verifier exercise the production wrapper too. It can request a missing block or run verification before calling that function (`src-tl/drivers/vopr.tl:249–254`, `sx_mc.tl:574–611`, `src-tl/consensus/simplex.tl:1592–1639`, `src-tl/node/val_glue.tl:7475–7504`).

**A small counterexample first.** The retained #119 control removes verification of a held block. In `node_mc`'s P1 fixture we predict that delivering block 1 and immediately asking to certify it (`b1 c1`) suffices. With the change, the slot remains `Have` and certification returns 2 for pending. The checker expects 1 for this valid block. Certifying before arrival should return 2. Check the block's timestamp too. The real function can defer a future block using the host clock.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/mc_certify_pending_119.rev#L1-L12

See `src-tl/node/voter.tl:126–132,409–415,765–775,797–809,1933–1970,3476–3512` and `src-tl/drivers/node_mc.tl:688–735,754–794,840–897`.

**Our count.** P1 chooses arrival, verification or certification for each of three blocks. With `h` already held, `3 − h` new arrivals and `2h` calls on held blocks can continue. The other `2(3 − h)` calls end their branches. Duplicate arrivals are skipped. Counting each prefix once through depth five gives 2,307 prefixes and 2,004 answers, matching the team report (`src-tl/tests/node_mc.run:1–2`, `docs/ARCHITECTURE.md:4753–4771`).

The first event number modulo the worker count selects the process. Only events 0, 3 and 6 are arrivals. With three workers, each gets three first events. All three expanding branches go to worker zero. For a clean P1 search we predict **2,301 prefixes for worker zero and three each for the others**. Measure elapsed time per branch and split the long branches further before adding capacity.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/node_mc.tl#L899-L966

## What can one shard settle?

**Which event allowed progress?** TempoLang's shared-memory checker `mc` schedules participants and store buffer flushes in instrumented production code. A producer and consumer exchange three items through a two-slot ring. With a fence omitted, the test expects completion with wait timeouts available and a deadlock without them. Each search allows two preemptions. Ask whether progress depends on the timeout before crediting the wake itself.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/conc/cases#L4-L12

**Check every assigned slice.** The light workflow partitions cases four ways. Within a case, processes split schedules by hashing the first deviation from the default. Each starts with the default schedule and replays prefixes in fresh processes. A run limit can produce `mc: ok` with `cut` and exit zero. The wrapper rejects a cut on an ordinary case. For a planted defect it checks the named error on the first failing shard in index order.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/conc/run.sh#L110-L168

See `.github/workflows/light-gate.yml:55–78`, `tests/conc/xq.files:1–8`, `src-tl/xe/xe_ring.tl:530–542`, `src-tl/tests/mc_xq.tl:46–54,90–138,264–280,310–315` and `src-tl/tests/mc.tl:548–570,646–667,674–736,1345–1385,1406–1458,1482–1520`.

**Our handoff.** A verifier can reject a claim on [one reproduced counterexample](../methods/deterministic-simulation.md#who-gets-the-next-assignment) within the contract. Keep the build, configuration, bound, shard, failing choices and first violated rule. The printed switch list stops at 40 deviations. Retain the inputs to rerun the shard. To credit full coverage within the bound, require every promised combination and confirmation that each slice finished. When a search exceeds budget, offer the owner a narrower check and report what remains unresolved.
