# Nanorust

## DST-23 — Generated programs, independent comparisons and reduction

**Which comparisons does the swarm need?** Before assigning test generation, have the verifier name the operation, the implementations that must run it and the result each must report. For a compiler change, a working binary tells you little if another compiler supplied the function under review. Require evidence that the candidate handled that function and the program called it. Mark missing comparisons as open.

**Our synthesis.** Use one fixture for a known rule. Nanorust checks that constant folding replaces `40 + 2` with `42` in `tests/ui/middle-end/fold/add-constants.nir:1–14`. When agents need to discover which combinations of operations change runtime behavior, generate programs and budget for multiple builds of each. If the same program fails only under a particular thread order, consider [controlling task execution](commonware.md#what-repeats).

Static review, December 15, 2026. Paths below are relative to `bin/nanorust-sim/src/` unless rooted at the project level. I found no saved run or agent handoff for this example and ran no upstream code.

https://github.com/nanocodexyz/nanorust/tree/e14ead20c838ed6e62a6a0d3bb73130e58c636b8

### One program, up to three observations

Nanorust defines correctness against rustc with LLVM by output, exit status and panics. Its design describes running each generated input every available way (`AGENTS.md:3–7,18–21`, `docs/DESIGN.md:54–58`). The first program in `--check front` shows what that can mean for a single source file.

1. **Reference.** Start at seed 0, the first seed in the sweep. The generator appends a probe that adds 250 to 9 as an unsigned eight-bit integer. With overflow checks enabled, the program built by rustc should panic if the probe runs. The harness records stdout, exit code, panic location and message. If rustc rejects the source, the harness counts it as unsupported and ends this comparison (`front.rs:719–744,900–905,980,1393–1402,1514–1550`).
2. **Native execution.** When the Nanorust plugin is available, rustc builds the same source with function bodies supplied by Nanorust's front end. The harness records refusals and requires a body count in the build log. Even zero satisfies that check. A difference from the reference produces `FrontSpliceDiffers` and ends the check before interpretation (`front.rs:1413–1563`).
3. **Interpretation.** If reached, Nanorust builds its own intermediate representation (IR) with a clock fixed at zero. Some unsupported constructs end the comparison early. Otherwise the interpreter runs `crate::run` with a host modeling output and panics. A disagreement with rustc produces `FrontDiffers`. Both Nanorust paths can share a lowering mistake. The rustc result gives an independent check on that step (`front.rs:994–1037,1567–1618`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/front.rs#L1514-L1618

**Planted discrepancy.** With `--seed 0 --check front --canary front-overflow-unchecked`, Nanorust lowers addition without the overflow check. For the probe, the wrapped value is 3. The plugin also receives the canary. Which comparison catches it depends on reaching the probe and which path compiled it. An earlier panic can preempt it. This is a prediction from code (`crates/sim-core/src/canary.rs:414,621`, `crates/rustc_codegen_nanorust/src/front.rs:27–41,91–115`, `crates/interp/src/lib.rs:408–412,451–464`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/crates/front/src/lower.rs#L5792-L5821

**Check the reason.** The canary runner tries up to eight front seeds without reduction. It counts a failing process with a violation for the designated check as a catch. A different failure in that check also qualifies. Require a clean run without the canary and the expected discrepancy with it (`main.rs:33–36,556–565,817–869`).

### What must survive reduction?

The front check returns its source (`front.rs:984–992`). Two other checks generate different inputs from the same seed (`main.rs:470–479,751–758`). Their reducers preserve different evidence.

- **Whole Rust program.** `rust` checks that generating the program twice gives identical results. It compares unoptimized LLVM with optimized LLVM and available backends on status, stdout and normalized stderr. Plugin and cross-target availability change the list. Unsupported cases can be skipped. Although `AGENTS.md:20` names Forge, the configuration list has no Forge entry. A reduced mismatch must still disagree with the reference under the same configuration. An output difference could become an exit difference (`programs.rs:129–188,191–301`, `toolchain.rs:137–141,167–181,197–242,393–406`).
- **Generated IR.** `native` takes three calls per export. It compares interpreter results with distinct native objects on x86-64 and, when available, AArch64 under QEMU. Partial runs can report `ok`. The reducer can delete calls and instructions while preserving a mismatch class that names only the function. Arguments, target, optimization and differing values can change (`ir/check.rs:11–12,65–75,233–250,262–369,796–842`, `ir/native.rs:19–39,110–140`, `ir/reduce.rs:97–132,492–520`).

**Keep the calls.** For generated IR, the native failure reproducer includes the ordered calls and arguments. The IR file from `--emit` contains only the module. Replaying such a file with `--nir` can succeed with zero calls compared. Check the call list and count before crediting agreement (`main.rs:746–758`, `ir/check.rs:345–403,845–869`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/ir/check.rs#L345-L403

**What does the reducer's own test establish?** For a selected expression, the Rust test requires the text to survive in at most 12 statements. One canary returns the original program unchanged. This checks that shrinking works for that marker. Preserving a particular compiler disagreement still needs a replay (`programs.rs:13–14,453–486`, `rust/reduce.rs:19–45`).

### One bounded assignment

Nanorust directs agents to take separate write scopes and keep `scripts/check` passing. It asks for a canary with each new invariant. I found no separate approval rule for changing the judge (`AGENTS.md:18–38`). The default sweep budgets 200 seeds for IR, 100 for native, 10 for whole Rust programs and 30 for front. It disables native reduction during the sweep. CI builds the workspace and invokes the script (`scripts/check:4–10`, `.github/workflows/ci.yml:53–73`).

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/sweep.sh#L4-L27

**What repeats?** The seed determines the generated input. The runner uses real threads, processes and elapsed time. Comparing object bytes from one and four threads samples executions without fixing their order (`main.rs:615–649`, `toolchain.rs:457–477`, `front.rs:1638–1663`).

**Suggested handoff**

1. Let a runner distribute seeds. Ask the explorer to save the original input, calls, revision, toolchain (`rust-toolchain.toml:1–3`), plugin, target, flags, skips and first difference. The printed replay gives seed, check and canary. Copy the reproducer out of temporary storage (`main.rs:433–443,517–540`).
2. Have the verifier replay both sizes on the unchanged build. If the operation, implementation or first disagreement changes, keep the original and tighten the reduction rule. Give one writer the reproduced discrepancy. Reserve changes to the reference and acceptance checks for independent review.
3. Before accepting the repair, the verifier should rerun both cases on the integrated build, retain a focused regression and confirm the planted discrepancy still fails for the expected reason.
