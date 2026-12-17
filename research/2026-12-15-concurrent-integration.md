# What did the combined check cover?

December 15, 2026 · SW-08 · Supports “When the base moves” in `methods/parallel-implementation.md`.

**Which evidence survives another writer's change?** Our synthesis is to test whether the new combination changes what the evidence depended on. A finding about unchanged logic may still apply. A measurement of the previous combination cannot settle the performance of the new one. These examples show where to look for that distinction. They do not establish a universally preferable merge policy.

## A dependency lost during a rebase

TempoLang's bug log traces a build failure to a rebase conflict. From `93a993e6` the default test driver used `sys_argv`. After the conflict the build included `sys.tl` only when a caller overrode the driver. The team reports error 65 in both `full` and `disk3`, discovered when the disk test failed to build. It credits `d14cc23d` with restoring the dependency in both modes.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L824

The pinned source confirms the driver calls the function and both build commands now include its definition regardless of `DRIVER`. The ordinary test requests both modes without setting an override. The XE test explicitly substitutes a driver in both. Even a pass on both XE builds would leave the reported failure untested. Our check after reconciling the edits would cover both drivers in both modes.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/drivers/node_state_disk.tl#L211-L215

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/sys.tl#L60-L68

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/node/state_disk/build.sh#L115-L122

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/node/state_disk3/run.sh#L113-L122

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/node/state_disk3/xe.sh#L51-L53

**Keep measurements with the build.** In a separate change TempoLang timed `11e503ab2` against `e5336fa3e`, then rebased onto `847f6023d` and rebuilt the compiler seed twice. The team identifies checks on the predecessor of the rebased head and explicitly leaves the new combination untimed. A performance decision on that combination would require a fresh comparison.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/PERF.md#L534

## How a check can miss the first writer

Nanocode instructs writers to take exclusive scopes, rebase, preserve a peer's conflicting change, reapply their own and rerun affected checks. Its checker also needs the right comparison point.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L31-L36

**Example derived from source.** Suppose one writer changes the root `Cargo.lock` and the next commit changes only `README.md`. In a clean checkout at the upstream tip with that history available, the default check uses `HEAD~1`. Only the README enters the diff. The rule selecting the whole workspace on a lockfile change never sees that edit. An explicit `--base` preceding both commits restores that coverage. We have no record of a missed check in a run.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-build/src/check.rs#L374-L405

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-build/src/check.rs#L470-L486

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/runtime/build-opt/src/plan.rs#L17-L42

## When to intervene

Cursor's February browser report describes removing a bottleneck where every change waited for one integrator. Workers had private copies. The team tolerated temporary breakage and proposed checking release snapshots.

https://cursor.com/blog/self-driving-codebases (Removing the integrator and Commit correctness)

Cursor's July report describes a neutral agent resolving merge conflicts and a reconciler combining conflicting design documents. When workers flagged an overgrown file, the system blocked new commits while another agent split it. In the Grok 4.5 SQLite runs, the most contested file saw 7,771 conflicts under the old harness and 47 under the new one. The runs differed in duration and several mechanisms changed together. These counts cannot isolate the effect of pausing writers.

https://cursor.com/blog/agent-swarm-model-economics (Failure modes and A deep dive into the runs)

## What the history established

The earlier comparison in `research/2026-12-14-git-history.md` §3 found that Nanocode's `175237f0` changed 17 paths. The correction at `9411da76` described stale whole-file overwrites and restored the exact prior tree. The actor remains unknown.

Bun's review story points to the subject of `90111846` for a fix in `parse_color_mix`. The diff changes six other files. The [comparison of the commits](2026-12-16-swarm-topologies.md#independent-review-and-validation) locates the repair two commits earlier in `b6024405`. Only the story credits the reviewer.

We relied on those archived comparisons. The local shallow snapshots lack the incident history. We inspected source and reports without running upstream code.
