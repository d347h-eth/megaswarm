# When can changing the software free another writer?

December 16, 2026 · Supports [Should the software change before adding writers?](../methods/parallel-implementation.md#should-the-software-change-before-adding-writers)

**Try one handoff.** Can each writer now catch a mistake before the other's work lands? Keep the split if it saves more waiting and review than the new interface costs.

We inspected source, Goempo history and published results. We ran no upstream code. These comparisons leave the effect of restructuring alone unmeasured.

## Which paths still connect the writers?

Lyu, Yin and Zhang found more modules and shorter functions in extended team runs. They traced 22 team regressions and 27 solo regressions to specific causes. In 15 of each, a shared path rejected valid inputs from other features. In 14 of those 15 team cases, the agent ran checks that missed the newly excluded inputs. On `solar`, the lead rejected strings followed by a newline. All 27 subsequent checks used single-line programs.

**Who provides the callback?** In a separate Lua comparison the lead built the core and delegated nine libraries. Of the 76 tests that only the solo version passed, 69 needed access to the evaluator's call stack. Nobody built that interface. This was one GPT-5.6 Sol run per setup, two hours for the team and four for the solo agent.

https://arxiv.org/html/2611.33893v1 (§5.2, tables 6–7 and appendix G.3, figure 10)

## Can each writer check their side?

**Commonware tests in-memory, Tokio and io_uring storage with one suite.** One case removes and recreates a blob under the same name. The new blob must start empty. After a write to it, the old handle must still read the old contents.

A verifier demanding identical replies could reject a valid backend. A separate case removes a blob and writes through the old handle, asking for durability. Success and a missing-blob error are both allowed. A second owner of the handle must see the write and the name must stay removed. Each backend writer can check this contract independently of [schedule exploration](dst/commonware.md#what-repeats).

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/lib.rs#L830-L858

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/storage/mod.rs#L601-L638

See also `runtime/src/storage/mod.rs:286–300,684–735` and, under `runtime/src/storage/`, `memory/mod.rs:1005–1015`, `tokio/mod.rs:904–914` and `iouring.rs:1310–1317`.

**Goempo's local test can skip the handoff.** The team reports separate RPC and executor agents. Its [layer rules](2026-12-15-shared-rules.md#goempo-gives-storage-a-filesystem) allow the adapter `rpcexec` to import both packages. The adapter first ran the virtual machine directly. After the executor added `ApplyCall`, the adapter kept the original path as a fallback.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L69-L73

https://github.com/gakonst/goempo/blob/201f3638ac4a5fda8ec16942c13de6f8204dd45a/internal/rpcexec/rpcexec.go#L150-L209

https://github.com/gakonst/goempo/commit/ef8274a227e3b77028172816aad4345d89ad1ea1

https://github.com/gakonst/goempo/blob/5f60de70cc7612c6c4855f1d2e3536e00b5b35f5/internal/rpcexec/apply.go#L107-L161

At `1e6bc8be`, the node supplies `Blocks`. The token name test omits it, so its request would take the fallback. The executor's own gas test calls `ApplyCall` directly. Both could pass with the adapter sending the wrong arguments.

**Proposed control.** In a disposable build, have `ApplyCall` return a distinctive error only when `SkipFeeCharge` is set. Require it through the node's `eth_call`, then restore normal execution and check the answer. Identify a caller that still needs the fallback before keeping it.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/rpcexec/apply.go#L132-L189

At this revision see `tiger.layers.yaml:155–201`, `internal/node/view.go:102–111`, `internal/rpc/calls.go:241–257`, `internal/rpcexec/rpcexec.go:217–229`, `internal/rpcexec/rpcexec_test.go:31–58` and `internal/tempo/executor/call_test.go:11–42`.

## Which edits inherit a shared cost?

**Could an optional feature prevent recovery?** Mohamed Hegazy reports that Claude Code loaded much of the CLI before automatic updates could run. A failure in any of those components could prevent startup. While deciding which changes needed human approval, the team began narrowing that path. The report gives no separate estimate of time saved. We would make an optional component fail and verify that the updater can still run.

https://claude.dev/blog/our-prs-doubled-every-45-days/ (December 8, 2026, “From one to zero”)

**Does a system edit require recompiling Python?** Nanocode reports median workspace checks of 35.1 seconds after a `nanocode-sys` edit and 2.0 seconds after a simulator edit at `0189c135a`. Each of five interleaved runs per crate added a public function. In a separate 42.4-second check after a `nanocode-sys` edit, the Python data build script ran for 30 seconds alongside other work. The team proposed caching compiled Python. Savings on focused checks remain unknown.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/docs/build-critical-path.md#L3-L38

In the later tree, the script still compiles Python modules and compresses data files in one invocation. Compression depends on `nanocode-sys` (`crates/core/python-data/Cargo.toml:14–18`, `crates/core/compression/Cargo.toml:13–14`, `AGENTS.md:20–22`). Try isolating compilation before splitting the system library. Time the writer's actual check. Confirm an unrelated system edit skips compilation and a Python edit that changes the output triggers it. Compare each result with a clean build to catch stale reuse.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/python-data/build.rs#L100-L149

## How much freedom can the checker give writers?

TempoLang proposes letting agents edit an execution schedule while the compiler rejects illegal reorderings. Its example uses proposed syntax that cannot compile. The compiler does check narrower claims about operations. One test declares balance updates additive, then counts new holders by reading the recipient's balance. It expects rejection for both balances because sender and recipient can coincide.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/hillclimb/examples/validator.sched#L1-L24

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/hillclimb/facts_reject_value_read.tl#L1-L32

See `src-tl/tlc.tl:1172–1197,1748–1770,2714–2738`, `src-tl/tests/hillclimb_facts.run:42–49` and `tests/hillclimb/facts/facts_reject_value_read.out:1–3`.

**A hidden read changes the answer.** The example permit specification takes signature validity as a boolean. Its expected analysis calls the nonce increment additive. The node reads the current nonce to check the signature. We would try two permits from one account in reverse order. The one signed for the next nonce could now fail. We found no evidence that the node reordered these calls.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/HILLCLIMB.md#L956-L961

See `examples/tip20.tl:87–90,239–254`, `tests/hillclimb/facts/tip20.out:43–45` and `src-tl/node/pc_tip20.tl:1914–1942,1963–1988`.

## Which rule should have one owner?

TempoLang's review assigned one group to consolidate transaction receipt encoding across three paths. The three callers now share the code that locates a memo and encodes the receipt tail. An upstream flag update had shifted some memo reads by one byte. Comparing three users of a shared helper could miss a common error. A separate test derives the offset from the original transaction bytes and checks it after admission changes the flags.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L75-L96

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/tests/xe_cdprop.tl#L629-L739

See `docs/BUGS.md:416` and, under `src-tl/xe/`, `xe_seal.tl:872–904,1109–1114,2668–2678`, `xe_x3.tl:4100–4116` and `xe_x4.tl:2161–2172,2217–2223`.

**Check the cost of sharing.** TempoLang reports all six chains replayed successfully on its own full validator. We recalculated median receipt time from three runs per version with `TL_XE=3`. It rose from 297.5 to 326.8 ns per transaction with the first shared encoder. The follow-up benchmark of the version that landed was interrupted. A smaller offline comparison was noisy. The final performance cost remains open.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1533-L1556
