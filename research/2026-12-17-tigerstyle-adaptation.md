# How should a lead adapt TigerStyle for independent writers?

December 17, 2026 · Evidence for [which rules belong in every assignment](../methods/parallel-implementation.md#which-rules-belong-in-every-assignment).

Georgios Konstantopoulos uses TigerStyle twice in *Effective Swarm Riding for Engineers*. He suggests naming it when commissioning a reimplementation, citing Tatami and Goempo. He separately recommends rewriting dependencies. Goempo reports that its lead prepared the rules, checker configuration and verification script before dispatching package owners.

https://www.paradigm.xyz/writing/swarms

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L73

**Our synthesis.** Ask one writer for a change the local rules permit and a second for the assumption it could break. Settle the disputed case before repeating the instruction across a swarm. We inspected source and Git history without running the projects. These examples cannot isolate the effect of TigerStyle on swarm productivity or correctness.

## Which rules cross language boundaries?

[Nanocode's Rust guide](https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/TIGER_STYLE.md#L26-L32) ties lifecycle and ownership rules to the SDK's [agent instructions](https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L12-L18). All three bindings credit those instructions. We found no separate TigerStyle guide in the inspected bindings.

- [TypeScript](https://github.com/nanocodexyz/nanocode-ts/blob/a4c8bfd3ce63a74e23c2ba884a1228bd9d620918/AGENTS.md#L5-L14) translates the Rust enum rule into a discriminated union. Only closing and closed sessions carry a completion promise (`src/Session.ts:33–36,206–217`).
- [Swift](https://github.com/nanocodexyz/nanocode-swift/blob/df06855f74f97ec8f7545a76462ae18962f787ca/AGENTS.md#L7-L17) keeps the lock restriction on the Rust side and explicitly permits a lock around shared Swift tables (`Sources/Nanocode/Runtime.swift:151–168`).
- [The C binding](https://github.com/nanocodexyz/libnanocode/blob/e52214ed27ef9a6b65a7ee5bf115c2807b4aeffe/AGENTS.md#L7-L17) requires a lock-free queue on the Rust side and specifies when the host may receive callbacks. After successful startup in poll mode, the sender queues messages and `nanocode_poll` delivers them. Startup errors can call the host directly (`src/bridge.rs:35–51,191–195,249–276,292–308`).

**Our synthesis.** Give a shared guarantee to both writers and ask the verifier to observe it from the caller's side. For poll mode, queue a message, confirm the callback waits for a poll and check what the host receives. A queue implementation check alone cannot settle callback timing.

Nanocode [selects correctness and style](https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/uphill.yaml#L114-L119) from Uphill's TigerStyle pack. The pack [recognizes six languages](https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/packs/tigerstyle/metrics/syntax.ts#L4-L16), but its [integer width check](https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/packs/tigerstyle/metrics/tigerstyle.ts#L148-L149) applies only to Rust and Zig. We found no evidence that all three bindings run this pack.

## Can a writer replace fixed storage with bounded growth?

TigerBeetle calls for both fixed upper bounds and no allocation after initialization. Tempoflare explicitly adopts static allocation. Its build configuration divides a shared memory budget among fixed arrays in the state store. A writer who respects the item limit but allocates another buffer during execution would still violate that design.

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/docs/TIGER_STYLE.md#L96-L156

https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/src-tl/cf/store_cfg.tl#L1-L24

At that revision see `README.md:43–49` and `src-tl/cf/store.tl:139–155,2628–2635`.

Goempo describes its approach as TigerStyle in Go. Its instructions prefer startup allocation where feasible. One commit replaced a fixed stack with one that grows on demand. Execution with and without tracing checks the required depth before growing and returns overflow above 1,024 slots.

https://github.com/gakonst/goempo/commit/0fed644b22e7630ddbd48eca76968bb7c9ab6eb6

At this commit see `README.md:5–8`, `AGENTS.md:7–13` and, under `internal/evm/`, `frame.go:5–7,28–30,92–97`, `evm.go:119–125,160–181` and `trace.go:113–125,134–147`.

**What would settle it?** Derive the limit independently of the candidate. Give the verifier a stack with distinct values. Require both paths to preserve the values across growth, accept the final slot and report overflow on the next push. If allocation itself is forbidden, check it separately.

The commit reports replay CPU time falling from 326.6 to 280.1 seconds with the growing stack on a shared host. We counted 19 commits between the stated baseline and this change (`git rev-list --count 0f24ec7..0fed644^`), including edits to replay. The recorded change also adds read-ahead. The report separates the timings but gives no revision for the stack-only trial. To credit the speedup, repeat just that change on a common base.

## Can another writer rely on the stated limit?

TigerBeetle suggests checking a property on both sides of a handoff. Nanocode carries this into Rust and spells out the failure behavior. A broken internal invariant calls for a panic. Malformed external input gets a typed error. Exhaustion must reach the caller as a limit error or backpressure. The project gives its agent instructions precedence over its TigerStyle guide.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/TIGER_STYLE.md#L3-L24

**Follow the actual handoff.** Nanocode asks writers to bound every queue. Its simulator checks messages in flight against a channel capacity. The session event subscriber uses an unbounded channel instead. With an open reader, the sender queues the event and warns at powers of two starting at 1,024 unread events. That threshold imposes no backpressure here. We cannot infer an actual backlog or rule out an upstream limit.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/types/src/events/stream.rs#L173-L243

At the same revision see `AGENTS.md:5–18`, `bin/nanocode-sim/src/sync.rs:830–859,871–875`, `crates/core/types/src/events/stream.rs:617–622` and `crates/core/sync/src/mpsc.rs:110–120,133–152,401–409,585–589`.

Ask the verifier to pause the reader, attempt a send beyond the proposed cap and check what the reader receives after resuming. If the sender can proceed, locate any other limit or ask the owner what should happen before assigning a repair.

## Can a fallback satisfy a rewrite?

Nanorust asks agents to follow Nanocode's adaptation. It explicitly permits a reported fallback to LLVM for unsupported constructs. Its verifier compares outcomes and reports fallback crates separately. By inspection, agreement can return success even when a crate fell back.

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/AGENTS.md#L7-L16

Under `bin/nanorust/src/` see `wrapper.rs:1306–1342` and `verify.rs:81–109,440–481`.

Allow downstream work if the fallback meets the agreed integration requirement. Keep the replacement assignment open until the verifier confirms that the new backend produced the result for that crate.

## Should the lead commission a dependency rewrite?

TigerBeetle excludes dependencies beyond its Zig toolchain. Goempo restricts outside code for node logic. A separate instruction change allowed a library for detecting leaked goroutines in tests. A later commit added that dependency and used it in RPC tests. The order is visible in Git. Who negotiated the exception remains unknown.

https://github.com/tigerbeetle/tigerbeetle/blob/7837010de8437bff16dd43953853d638625960f1/docs/TIGER_STYLE.md#L474-L479

https://github.com/gakonst/goempo/commit/1796ff549fd7edd789a865e55f7e9121373fbdb6

https://github.com/gakonst/goempo/commit/4e67d1c8b41293dcbe686ef089ae017f82668930

At the latter commit see `go.mod:5–9` and `internal/rpc/serve_test.go:12–35`.

Nanocode prefers the standard library, then workspace code, then a small crate with no dependencies of its own. It asks for justification and cost evidence (`TIGER_STYLE.md:44–49` at the Nanocode revision above). Tempo directs Rust writers and reviewers to search existing libraries and prefer upstream operations (`AGENTS.md:5–7`). Tempo's guidance makes no claim of adopting TigerStyle.

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/.agents/skills/tempo-rust-style/SKILL.md#L17-L29

Identify which role the dependency may serve before assigning a rewrite. Permission to use it for verification can leave the production restriction intact. If reuse is preferred, require a demonstrated gap in the permitted implementation before commissioning a replacement.

## When should a proposal stay experimental?

TempoLang explicitly cites TigerStyle on allocation and tested two ideas from TigerBeetle's architecture. The team retained single-core execution for the workload studied and rejected a separate prefetch phase for the CPU cache. Its node comparison reported matching chains and no throughput gain from that phase. The report supports selective borrowing for that workload. It leaves project-wide adoption open.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/xe_tigerbeetle.md#L13-L52

See `scripts/engine/xe_tb.sh:196–207,214–258` for the original build and the patched build with the new behavior off and on. The script compares chains from the first round.

If a lead wants every writer to adopt a technique for speed, first assign one comparison under the intended workload. Keep the existing behavior checks fixed. Drop the proposed requirement if the expected benefit fails to appear.
