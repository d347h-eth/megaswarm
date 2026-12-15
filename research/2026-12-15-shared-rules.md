# When two fixes satisfy the same checker

December 15, 2026 · SW-11 · Supports [Which rules belong in every assignment?](../methods/parallel-implementation.md#which-rules-belong-in-every-assignment).

**Can a writer fix a rejected dependency alone?** Our synthesis is to let the writer choose an implementation within the agreed boundary. If the fix widens what another writer can do, review the change to the rule separately. Even a successful combined check can use a rule the team never approved.

We inspected three shallow snapshots without executing upstream code. Line references below use each pinned tree.

## Goempo gives storage a filesystem

https://github.com/gakonst/goempo/tree/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794

**Worker instructions.** Storage must access files through the interfaces in `internal/io`. Writers add a layer entry with each new package. They may not change checker rules to make a gate pass. The storage entry allows `internal/io` and assertions. The I/O entry permits `os` (`AGENTS.md:13-17,41,83-86`, `tiger.layers.yaml:34-37,91-93`).

**Predicted rejection.** A direct `os` import in production storage would trigger TS-X03. Tiger suggests passing the dependency through an interface or adding `os` to the package's list. The latter would let every storage file import it. The analyzer skips `_test.go`. It flags an unlisted production package in a populated layer file but skips the check entirely if the file is absent.

Tiger paths start at `vendor/github.com/kapetan-io/tiger/internal/`. See `check/budget.go:84-95`, `layerfile/layerfile.go:46-48,64-79,243-251,309-344`, `analyzers/layers/layers.go:30-65,72-80` and `layerfile/messages.go:19-22`.

**What still needs checking.** Storage passes the supplied filesystem to the manifest reader. A recovery test crashes an in-memory filesystem and reopens the database. The permitted I/O package also exports `NewDirFS`, which calls `os.MkdirAll`. Calling it inside the reader could bypass the supplied filesystem without changing imports (`internal/storage/db.go:11,23,51-60,84-91`, `internal/storage/storage_test.go:93-119`, `internal/io/fs.go:26-48`).

Our proposed check makes the supplied filesystem return a unique error on opening `MANIFEST`. Use an error distinct from the missing-file case, which the reader accepts. Require the attempted open and the same error from `storage.Open`. This covers that read alone.

**Integration.** TS-X03 is blocking. A finding fails Tiger and thus the local verification script (`rules/rules.go:292-296`, `check/check.go:79-102,128-138`, `scripts/verify.sh:1-10`). The pinned instructions require local verification before pushing and count progress only on a verified commit. They require no CI result (`AGENTS.md:113-117`, `GOAL.md:3-7`).

The team reports that package owners shared the layer file, rebased, ran verification and pushed to a local repository. They rewrote code to fix findings. Only the lead pushed to GitHub. We found no recorded TS-X03 rejection or named authority to waive this rule (`docs/HOW-IT-WAS-BUILT.md:53-55,69-73,177-178`).

The instruction that `os` appears only under commands and I/O overstates the restriction. The validator has permission and uses it for key files. Its permission does not extend to storage (`AGENTS.md:15`, `tiger.layers.yaml:269-275`, `internal/validator/keys.go:174-180`).

One actual rejection concerned a separate requirement. Goempo reports dropping batched state prefetch despite nine passing local checks because it missed both performance criteria (`FRONTIER.md:462-488`).

## Nanocode can count exceptions

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

TigerStyle asks writers to explain deviations and dependency costs in commits. The dependency script follows workspace dependencies, skips development dependencies and rejects forbidden paths such as a core crate reaching runtime. It never reads commit messages. Only the layout guide names the script in this snapshot. We found no invocation from the standard check, so we would ask for its result separately (`AGENTS.md:15-22`, `TIGER_STYLE.md:3,44-49`, `crates/README.md:14`, `scripts/check-dependency-boundaries.mjs:5-18,53-86`, `scripts/check:59-68`, `bin/nc-build/src/check.rs:1017-1098`).

A different check, `--tidy`, scans selected directories for calls that can break deterministic replay. It allows exactly two lines matching `Instant::now` in the backoff implementation for host deadlines. An extra or missing match fails. Moving a call within the file could preserve the count while changing its purpose. We found the recorded reason and no named approver (`TIGER_STYLE.md:34-42`, `bin/nanocode-sim/src/tidy.rs:7-21,30-33,64-69,216-227,238-278`, `crates/core/sync/src/backoff.rs:15-22,44-52`).

The standard check runs `--tidy` inside the simulator step. With `--no-sim` that step is skipped (`bin/nc-build/src/check.rs:142-143,666-671,967-989,1017-1022,1096,1146-1153`, `bin/nanocode-sim/src/main.rs:1490-1507`).

## Commonware names a decision owner

https://github.com/commonwarexyz/monorepo/tree/c4cfe2a21a5281be721069f987417096edc3dc4a

The short entry point keeps the public API decision up front. New code defaults to ALPHA. WIP needs a maintainer request and disappears from ordinary consumer builds. The Fast workflow checks six stability levels and looks for unmarked public items. Success cannot establish that a maintainer requested WIP (`AGENTS.md:18-27`, `.github/workflows/fast.yml:596-625,650-651,679-702`).

Benchmark writers follow a separate guide that specifies mimalloc. The lint fixture pairs a system allocator with an expected error. We found no corresponding rejected worker submission (`AGENTS.md:67-77`, `CONTRIBUTING.md:90-92`, `.github/dylints/benchmark_allocator/ui/benches/main.rs:1-8`, `.github/dylints/benchmark_allocator/ui/benches/main.stderr:1-9`).
