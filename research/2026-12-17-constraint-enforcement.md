# Which implementation checks can a swarm rely on?

December 17, 2026 · Evidence for [protecting acceptance](../operation.md#protect-the-decision) when [independent writers share a rule](../methods/parallel-implementation.md#which-rules-belong-in-every-assignment).

**Our synthesis.** Ask what the next agent will rely on. A shared ceiling can settle whether the batch fits its budget. If each writer must preserve a behavior, require a separate verdict for each obligation on the combined revision. Have an independent verifier test the interaction that neither writer can check alone.

We inspected source, commit history and fixtures. We did not run upstream checks, verify hosted branch protection or measure productivity.

## Can one writer's improvement hide another's regression?

**TempoLang records a missed detection.** The team tracks how many places in input handling can halt the process. A regression test deliberately replaced one refusal with a halt. The team reports 4,607 sites against a ceiling of 4,613. Adding one still fit. The regression test failed because the checker accepted the planted defect.

- [The first correction](https://github.com/tempoxyz/tempolang/commit/ea33e47437bb9d37591116db4fb9d329ae5448b7) tightened the ceiling to 4,607. [Another change](https://github.com/tempoxyz/tempolang/commit/46261957cceed5727e5c731029c9246e76262f36) removed four exits elsewhere and tightened it again to keep the same test working.
- [The team then changed six cases](https://github.com/tempoxyz/tempolang/commit/37deb841bfbcf9179c29ce5e7904a4072a28ad67) to check their own functions. At the [reviewed revision](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/zone_region_halt.rev#L1-L13), the comment still describes the global check. The test now requires a rejection naming the function and identifying more than one halt site.

**What the exception allows.** The function already declares `@halts("unreviewed")` and has a halt guarding an internal state. Counting sites could still miss moving that halt to the input check. Ask the rule owner to review which paths may halt. The source comments put the oversized input beyond the stated gas budget. Have the verifier establish that the target build admits such an input before claiming a live failure.

See `src-tl/node/pc_zone.tl:67–70,597–613,635–641`, `scripts/meter.sh:263–271,283–298,314–337`, `tests/bugrev/run.sh:174–184` and `docs/ARCHITECTURE.md:2499–2513,2531–2535`. The first two commits report the counts. We checked commit metadata and the current tests without reconstructing the old builds.

## Could the repair disable the protection?

**One obligation, three compiler challenges.** In the [same TempoLang tree](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L349-L351), a list can exceed a fixed loop budget. The regression suite tries three edits to one checked function.

- Restore the short budget. The compiler should reject a possible trap (65).
- Stop the process before the budget runs out. The original proof can succeed, but a separate rule forbids the halt here (224).
- Give the loop enough steps to exhaust any input count. The count still comes from outside and lacks the required upper bound (211).

These are planted alternatives, each with an expected compiler error. The team describes the original failure as a trap in one place and an undercount in another (`docs/BUGS.md:188,722`). The tests establish which rejection the authors require. They leave the historical runtime outcome open.

See `src-tl/node/rpc_pool.tl:620,661–669`, `src-tl/tl0c/safety.tl:3906–3918,4811–4822,9073–9085`, `src-tl/tl0c/taint.tl:24–40,595–604` and `tests/bugrev/` files `pool_al_fuel.rev`, `pool_al_halt.rev`, `pool_al_taint.rev`. The [runner](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/run.sh#L247-L299) checks that each edit applied and that the compiler emitted the expected diagnostic at the target statement or just before it. It requires one verdict per selected case. The project directs agents to run affected checks locally before pushing. The workflow splits cases six ways and describes itself as non-blocking (`AGENTS.md:5–12`, `.github/workflows/light-gate.yml:3–12,80–103`).

## What did the writer actually assert?

**Goempo's TigerStyle checks.** The team reports that the lead set up verification before assigning packages. [One repair](https://github.com/gakonst/goempo/commit/938537a0214d39fccfca1e5ac79f6a0641b94f41) cites Tiger rules TS-S02 and TS-S21. A fixture reader already stopped after 1,024 blocks. The repair asserts that no bytes remain and bounds each block's size. Its compile-time comparison relates a byte limit to a block count. That comparison alone cannot justify either limit.

**Where the checker stops.** Tiger can recognize an assertion after a capped loop without proving it checks for leftover input. Its limit rule checks whether named constants participate in an assertion. Either rule can stop the [local verification script](2026-12-15-shared-rules.md#goempo-gives-storage-a-filesystem). We found no transcript showing which findings the writer received.

See [Goempo's account of the package owners](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L73). Under `vendor/github.com/kapetan-io/tiger/internal/` at this revision see `rules/rules.go:95–104,209–212`, `analyzers/boundedloop/cap.go:214–235,333–346` and `analyzers/limitrelate/limitrelate.go:1–11,63–74,120–143`.

**Our recount.** Following [the fixture reader](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/tempo/executor/executor_test.go#L19-L43), we read each four-byte big-endian length and skipped its payload in the seven `internal/tempo/executor/testdata/*.blk` files. Five contain one block, one contains 12 and one contains 41. None exercises the count limit. Before a peer relies on complete reads of a larger corpus, challenge the reader alone with 1,024 and 1,025 valid records. Require the first to finish and the second to fail specifically on unread data.

## Did the claimed mutation run?

**Nanocloud's typed outcomes.** A replica can tell a worker that a script never ran or that its outcome is unknown. Both are legal values. The simulated host can apply a write and then return an error. The `hand-call-error-not-run` mutation changes the replica's answer in that case from `Unknown` to `NotRun`. Invariant I11 matches that answer to a recorded write by script ID. A retry could repeat the effect.

See [the mutations and scoring logic](https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/bin/nanocloud-dst/mutations.sh#L36-L70). Follow the result through `crates/nanocloud/src/sessions.rs:59–71`, `crates/nanocloud/src/replica.rs:1041–1053,2110–2129` and, under `bin/nanocloud-dst/src/`, `hands.rs:194–207`, `sim.rs:130–140,848–859`, `world.rs:174–211`, `check.rs:81–92,379–403` and `main.rs:28–33,80–100,166–195`.

**Source prediction.** The mutation script checks that the edit changes the file and the program builds. It credits the first `FAIL` line, even for an unrelated panic. A filter matching no mutation leaves the missed count at zero and returns success. The ordinary seed sweep requires the expected pass count and zero failures. The [CI job](https://github.com/nanocodexyz/nanocloud/blob/49cb98d501d7bed7e8018ade3084405653426374/.github/workflows/ci.yml#L28-L55) runs that sweep and omits the mutation script. The instructions separately require a mutation for each new replica guarantee (`AGENTS.md:4–8`, `bin/nanocloud-dst/sweep.sh:12–24`).

Require the mutation name, seed and I11 witness alongside a passing unmodified replay. The audit keeps only its first eight failures. Isolate the case if another failure obscures the intended one. If only the sweep ran, leave detection unverified. If the judge rejects the change but a controller advances it, [check that handoff separately](../infrastructure.md#can-we-trust-the-swarm-to-run-unattended).
