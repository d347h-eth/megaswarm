# Which writers can continue through a shared change?

December 16, 2026 · Evidence for [parallel implementation when the base moves](../methods/parallel-implementation.md#when-the-base-moves).

**Our synthesis.** Give one owner the transition and each dependent writer a case that distinguishes the old behavior from the new. Before retiring the old path, find consumers again on the combined revision. Ask writers which pending edits add more. Keep independent work moving and withhold acceptance where the changed assumption matters.

We inspected local Git histories, sources and team records. We ran no upstream code. Goempo names agent roles. TempoLang's commit order shows which changes met in the tree. It cannot identify simultaneous sessions or who knew about another writer's edit.

## Who started depending on the old path?

**TempoLang's plan.** The node used the `gen0` compiler backend while simulation and translation checks still exercised `gen.tl`. The team chose to move these checks to the shipping backend, keep the interpreter as a reference and retire the old generator. The authors report that two simulation drivers kept their expected output through the switch because it came from the interpreter and seed. They redirected the planted defects to the new generator.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/ARCHITECTURE.md#L11258-L11327

https://github.com/tempoxyz/tempolang/commit/0a9009c87359a0b9bac0e1f5abeb867db3ced3fc

**Our reconstruction.** We grouped `src-tl/tests/*.files` by Git blob ID, following the lists identical to `flow.files`. Each names the sources for a test driver.

1. At the planning commit, `125ef553`, six lists matched. By `85621cae` four more lists had appeared. All ten were byte-identical (`fb60c556`).
2. At `8f2301b4` the original six dropped the old simulation files. At `659e1809` they dropped `gen.tl`. That commit deleted the generator and `dst/native.tl` and said no build list still named the latter. **All four newcomers still named both**, at lines 12 and 17 of `aara`, `gens`, `hillclimb_facts` and `sugar`. These were eight missing references with one shared cause.
3. Eight commits later `fa968fa0` updated exactly those four. All ten lists matched again (`51d238f1`).

https://github.com/tempoxyz/tempolang/commit/125ef553af5cebea7f1c7908f977e2f43c41fc5e

https://github.com/tempoxyz/tempolang/commit/8f2301b4a941a77f208b02331766a0ff862bd2fd

https://github.com/tempoxyz/tempolang/commit/659e180931ee4e203e628a5522040bfa50447824

https://github.com/tempoxyz/tempolang/blob/659e180931ee4e203e628a5522040bfa50447824/src-tl/tests/aara.files#L9-L20

https://github.com/tempoxyz/tempolang/commit/fa968fa06a48d00d8b3bf422fb01c5355017612f

**Could the check have caught it?** The deletion revision already contained a check for missing paths across lists. Selecting `GROUP=drivers ONLY=tests/flow` would omit the core check and all four stale drivers. A later regression deliberately restores one bad entry and requires the lint to name it. The bug ledger records both a proposed and an implemented check. We found no run record for that intermediate tree.

https://github.com/tempoxyz/tempolang/blob/659e180931ee4e203e628a5522040bfa50447824/scripts/test.sh#L352-L364

See the same script at lines 19–22, 50–51, 185, 445–449 and 466–482. At `2bf936ba` see `docs/BUGS.md:811,829` and `scripts/test.sh:491–504`.

https://github.com/tempoxyz/tempolang/blob/0a0c391e9bb22eb0d283de249f31b6331e8d3156/tests/bugrev/list_deleted_file.rev#L1-L11

**Our dispatch.** Give one owner the four missed dependencies together. The test authors can prepare new inputs while that owner fixes the lists. Require the check across all lists on the combined tree as their edits land. Separately, ask the verifier to show that the simulation now runs the replacement and that its planted defects trigger the intended checks. Matching output alone leaves that handoff open.

## Can a peer rely on the new check yet?

**Commonware's Sandblaster draft.** The [reviewed draft](2026-12-14-commonware.md#an-adjacent-draft-deliberately-abandoned-an-optimization-direction) records stubs for agent D, then assigns that agent the specification interface and its lock. Other agents owned typed invariants and completeness checks. At stage S1 the build could report a mismatch. Enforcement waited for S5. The design reports completing those stages within the draft. This record establishes the division of work, leaving session timing and deployment open.

https://github.com/commonwarexyz/monorepo/blob/634fb1e2056725f79bc465ef0d922d787bd50378/sandblaster/front/INTERFACE_CHANGES.md#L251-L269

Under `sandblaster/` at that revision see `front/INTERFACE_CHANGES.md:141–144,380,581` and `DESIGN.md:1785–1799`. In `front/src/driver/gates.rs:411–430,678–692`, the mode for accepting a new lock can issue a permit to write it. The enforcing build checks the existing lock. One test removes the lock and requires the host build to fail with the lock diagnostic and emit no module.

https://github.com/commonwarexyz/monorepo/blob/634fb1e2056725f79bc465ef0d922d787bd50378/sandblaster/front/tests/build_loop.rs#L389-L407

**Our handoff.** Writers can prepare consumers against the report format. Before retiring a local safeguard, have the verifier show that the consumer's actual build rejects a mismatched contract for the expected reason and produces no accepted output.

## Can a running experiment qualify the new interface?

**Goempo's reported handoff.** Separate agents owned validator wiring and the mixed-client test network. On November 17 the [network worker sent raw blocks to the validator agent](dst/goempo.md#local-rules-and-reported-runs) after the clients disagreed on the first block. The next run restricted the starting rules to T13 and kept binary `d1a3576`. Its reported interval, 18:47 to 19:51 UTC, spans two relevant Git commits.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L188-L216

https://github.com/gakonst/goempo/blob/527988a95ca0d5a98410f67d34a6855d27e6518e/FRONTIER.md#L77-L78

**18:49, same call, new answer.** For custom networks `hardfork.At` used to return the latest rules, T15. In `2ec3459`, opening the local chain registers a schedule from its configuration. Unregistered chains still get T15. The new fixture expects T13 on its registered chain. Another test requires the old fallback on an unknown chain.

https://github.com/gakonst/goempo/commit/2ec34598c552d1c5a5146ab52f8b9cd348470a94

**Our proposed control.** The validator selects version 1 of the leader election rule at T12 or later. Even the later run with two Goempo validators on T13 cannot distinguish T13 from T15 through that selector. Give the validator writer a custom schedule stopping at T11. In fresh processes we predict version 0 after registration and version 1 without it. Have an independent verifier check the version the engine receives. The earlier pass still supports interoperability under the tested conditions.

See `internal/tempo/hardfork/hardfork.go:21–43,98–131` at `d1a3576`. At `2ec3459` see that file at lines 104–174, `hardfork_test.go:30–34` beside it, `internal/node/local.go:89–129`, `internal/node/forks_test.go:18–30`, `cmd/goempo/validator.go:205–212,256,324,363` and `internal/validator/engine.go:168–173,194–198`. For the later run see `FRONTIER.md:169` at `1e6bc8be` and `cmd/goempo/validator.go:209–216` at `e3ac1c6`.

**18:53, a new acceptance condition.** The network test added a scan for each Goempo participant's contribution in every epoch with an outcome. It infers participation from nonempty block metadata outside epoch boundaries. The team reports 152 of 152 outcomes during the long run and contributions in 162 of 162 epochs.

https://github.com/gakonst/goempo/commit/75cb1d8600296c29f87ef494313f5564abbd771a

**Our calculation.** With 60 blocks per epoch, boundaries satisfy `(height + 1) % 60 == 0`. Heights 566 through 9,703 contain 152 boundaries. The new scan defaults to height 1 through the latest finalized block on one node. Even starting at 1, reaching 162 requires at least height 9,719. The script scans after the timed run, which could explain the different windows. We lack the raw reports and the exact script revision used (under `scripts/devnet/` at `75cb1d8` see `monitor.py:69–92,109`, `dealers.py:24–46` and `devnet.sh:239–270`).

**Our decision.** Let the older run finish if its result still matters. Give a verifier the retained blocks and exact interval to check the new criterion independently. If the observations are missing, leave that claim open. Require a fresh run for behavior changed by the new binary.
