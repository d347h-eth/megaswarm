# Which observations justified a campaign?

December 16, 2026 · Evidence for [discovering work worth swarming on](../discovery.md).

The teams chose targets within existing projects. Their reports do not establish a general ranking of project priorities. The probes and assignment choices below are Megaswarm's synthesis. We inspected source, history and reports without running the workloads.

## How does a symptom become a target?

**Nanocode's account.** A server with about 190 concurrent turns and a 32 GiB limit grew its heap by about 150 MiB per running turn. A profile showed three to five copies of the same message bytes per session. The team specified one owner for those bytes, a separate allowance per message for bookkeeping and stable request prefixes across reloads.

The simulator checks retained heap against a default allowance of 1.05 times history bytes plus 1 KiB per message plus 2 MiB. A pass alone cannot establish unique ownership or show how much capacity the server regained. Nanocode's Uphill configuration [tracks a ratio and a separate verdict](2026-12-15-recurring-assignments.md#what-uphill-can-propose).

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/memory-invariant.md#L3-L26

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/src/memory.rs#L1284-L1315

**Our first probe.** Replay a representative session with more bytes at fixed message count, then more messages at fixed bytes. Measure heap after each turn and peaks during it. If each extra byte costs several retained bytes, profile who still holds them. If only peaks rise, investigate temporary buffers. Reject a saving obtained by dropping history or changing the required prefix.

## What does a reference establish?

**An assigned goal.** Goempo's retrospective starts with a request for a Go node like zempo. The team used zempo's achievements as milestones and tracked how far replay agreed with mainnet from genesis. Borrow that way of making a chosen ambition testable. The account gives no reason to prioritize a rewrite elsewhere.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L7-L26

**Our inference.** A lead can assign the [first disagreement or a diagnostic survey](../methods/parallel-implementation.md#differential-execution). Substituting reference state can expose further failures. Matches after that substitution cannot extend a claim of agreement from genesis.

## Which change would save agents more time?

**Nanocode's ranking.** Agents are asked to rerun affected checks before pushing. A November 20 study at `0189c135a` combined build timings with edit history and ranked avoiding repeated Python data generation first. The Python build script depended on compression code that pulled in core crates, so core edits triggered it again. In 30 days, 175 of 2,558 commits touched the relevant dependency chain.

The report estimates 18–22 seconds saved per affected edit versus about 110 seconds per fresh machine for sharing a compiled C archive. The analyzer sorts estimates per cold build alongside estimates per commit. It weights potential time saved rebuilding dependents by the fraction of commits touching their dependency.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L31-L34

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/build-critical-path.md#L3-L43

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/runtime/build-opt/src/analyze.rs#L618-L653

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-build/src/analyze.rs#L72-L83

**Our comparison.** Suppose agents use one fresh machine, leave C inputs unchanged and wait for each build in full. At four affected edits, investigate the archive first (110 seconds against 72–88). At ten, investigate Python rebuilds first (180–220 seconds against 110). These projections exclude setup. Commit counts alone cannot tell us how often agents waited.

**Our first assignment.** Have one agent count fresh builds and affected reruns in the last batch's logs. Trace an affected edit to the last result blocking submission. The checker can run simulations alongside compilation. If simulation always finishes last and would remain unchanged, leave compilation alone for this goal. Nanocode's Uphill build probe times workspace checks and caches results by commit and a hash of selected changes. Repeated readings of a cached result cannot establish timing variation.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-build/src/check.rs#L1017-L1071

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/metrics/build.py#L13-L78

**When to add a second writer.** If the wait for Python regeneration justifies [comparing alternatives](../methods/competitive-implementation.md#run-a-bounded-comparison), try both ideas in the report. One agent caches compiled Python bytecode. Another breaks the dependency on core compression code. Have a verifier time complete checks on the same edits and compare outputs with a clean build, including after a Python input changes. With room to judge only one change, keep one writer.

## Would removing a mechanism help?

**Trace the obligation.** Nanocode's plan to retire the OneLog writer mapped callers to capabilities. It called for moving approval holds into a shared library so one caller, Pyramid, could drop its copy. Buffered submission could go because the new writer recorded facts directly. Commit `22068ef` removed the OneLog writer and several simulation files including `threadholds.rs`. Downstream migration and equivalent coverage remain unverified here. Our first check would follow a held request through restart and verify who may release it.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/thread-scope-on-gatelog.md#L45-L62

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/thread-scope-on-gatelog.md#L101-L116

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/thread-scope-on-gatelog.md#L158-L176

https://github.com/nanocodexyz/nanocode/commit/22068ef3fcbb924aee7b8b5830a81eafab4d1054

## What bounds the gain?

**Test the ceiling.** TempoLang profiled repeated decoding and hashing. On a single validator offered 150,000 transactions per second, reusing hashes and decoding lazily cut leader CPU per transaction. Throughput gained nothing at the default block cadence because the faster leader waited longer. With full blocks proposed immediately, the team reports a 4.6% gain.

The team rejected another shortcut under similar load. Skipping an empty segment would also skip required state updates. The encoding round trip alone took about 13 microseconds in a 100-millisecond execution window. Bypassing it would add a second import path.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1865-L1883

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1746-L1784

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1514-L1531

## Why look beyond one replay?

Nanocode keeps seed 112 for a crash while handling a completion. Its repair report describes a restored agent missing a call. With the task board enabled, the fix passed all 400 cases in the smaller sweep. Across 8,000 seeds, failures fell from 30 to four. The wider sweep exposed remaining failures. Production frequency and the benefit of adding coding agents remain unknown.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/cfo.sh#L165-L169

https://github.com/nanocodexyz/nanocode/commit/37fc0e861d97700e63b82c30a4dec8dca1387daa
