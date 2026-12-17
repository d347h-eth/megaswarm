# Which implementation should the next agent extend?

December 17, 2026 · Evidence for [reconciling parallel implementations](../methods/parallel-implementation.md#did-two-writers-take-on-the-same-behavior).

**Our synthesis.** Reconcile ownership when writers solve the same problem in different files, work around the same decision or make a peer depend on a new mechanism. Ask what each contribution would still do if the others landed first.

We inspected Git history and source without running upstream code. The TempoLang cleanup explicitly describes a swarm. The other changes illustrate constraints a lead can test.

## When can a temporary boundary go?

Tempo asks agents to [show a caller in the same change](https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/.agents/skills/tempo-rust-style/SKILL.md#L29-L39) and restricts single-use helpers. A swarm may also need a temporary interface while another writer changes the caller. Assign its retirement to someone who can observe both sides.

**TempoLang's cleanup swarm.** The G1-C workstream [introduced trusted forwarding functions](https://github.com/tempoxyz/tempolang/commit/cb48f2840940adcbbb3a1a88ba9de5c5ff4bfdcf) so one module could pass compiler checks while its neighbors remained unchecked. It [replaced four forwarders](https://github.com/tempoxyz/tempolang/commit/956bc7589141b0dbaee650f028bdd46923d26796) with a local error builder. When a second module needed it, the team [moved the builder](https://github.com/tempoxyz/tempolang/commit/1164067ce9bba1dc8843a13851d09304fb9c0bc8) there. Every build of the first module already included the second. A [later change](https://github.com/tempoxyz/tempolang/commit/3805c9015131a1d177df9cb0af4aa8872ab7c527) reports dropping seven more forwarders as their callees gained checks. This sequence follows commit messages and changed paths. It does not establish worker counts.

**Where should sharing stop?** In the [later tree](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/node/rpc_override.tl#L214-L220), the shared error function sets the negative sign. A trace with an out-of-range transaction index and an override specifying both `state` and `stateDiff` each reach it with code 32602. A different caller reports a revert through the original builder with positive 3. Substituting `rom_m_fail(3)` for `rc_fail_msg(0, 3)` would report −3. Give the verifier all three cases. Share formatting only if each caller can still supply the right sign.

At that revision under `src-tl/node/` see `rpc_trace_call.tl:236–239,265–275`, `rpc_override.tl:612–613,633–639`, `rpc_call.tl:393–399,1888–1899,1966–1972` and `rpc.tl:1192–1193,1236–1245,3324–3330`. The source predicts the effect of this proposed control. We found no record of the mistaken substitution.

## What follows the code into a shared dependency?

**Verification can lose sight of a moved operation.** TempoLang [consolidated private helpers](https://github.com/tempoxyz/tempolang/commit/585c2283d2785fda490e35ce0fe0348bac6a39b1) but [retained variants](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/HILLCLIMB.md#L3432-L3458) for vector operations and restricted builds. Its [model checker setup](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/conc/run.sh#L47-L91) instruments the standard modules used by instrumented files. One planted fault makes a helper announce completion before copying its answer. The test requires a race report naming either the original file or the shared copy routine's file. Ask the verifier to repeat the fault after extraction and identify where detection moved.

At `2bf936ba` see `tests/conc/xseal.files:17–25`, `tests/bugrev/xsl_answer_early.rev:1–12`, `src-tl/xe/xe_seal.tl:104–105,1763–1777,2192–2200` and `src-tl/std/bytes.tl:27–33`.

**One writer's build can change another's experiment.** In [Tempo's simulation proposal](dst/tempo.md#dst-13--four-validators-in-the-proposed-harness), the follow engine needs a runtime feature that makes the simulator wait in real time according to the authors. The proposal [made the feature optional](https://github.com/tempoxyz/tempo/commit/0e46b4c740b752a46f4c0287c014cc37f5c1e2b2) and [separated the simulation run](https://github.com/tempoxyz/tempo/commit/c7b53298737c04121368cb5c494388f49d74c5dd). The [harness instructions](https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus-dst-harness/README.md#L3-L15) still call for building alone. Have the affected writer compare enabled features and elapsed time on the same simulated history before combining jobs. We have no timing result for that comparison.
