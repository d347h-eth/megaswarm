# Which worker and harness actually ran?

December 15, 2026 · SW-10 · Supports [“Is the swarm helping?”](../operation.md#is-the-swarm-helping).

**Our synthesis.** Record which worker and harness actually ran, including any fallback or retained session. Check what the selector counts before attributing an outcome to a model.

We inspected implementation paths, instructions and test fixtures. We did not run upstream code or verify provider records.

## How could the recorded choice differ from execution?

**A thread can keep its old harness.** At the head of Centaur PR 1437, the Slack client assigns eligible Codex threads by hashing the thread ID. A non-default model bypasses the comparison. We recalculated the first 32 bits of SHA-256 for the two test IDs. At a 50% cutoff, the thread ending in `.000100` falls on the Codex side (93.32%) and `.000104` on the Nanocodex side (34.39%).

https://github.com/paradigmxyz/centaur/tree/f661fab321312a99d0c14e9d5c85fb03247fc68e

Suppose the second thread already uses Codex. On a session conflict the client can retry with the existing harness. If the response names Codex, the client rewrites the cohort to Codex before sending execution metadata. Counting only the final cohort hides the original assignment (`services/slackbotv2/src/harness-rollout.ts:11-42`, `services/slackbotv2/test/harness-rollout.test.ts:5-45`, `services/slackbotv2/src/index.ts:1114-1140,1222-1237,1364-1379`, `services/slackbotv2/src/session-api.ts:490-499,524-538,780-817,872-903`).

**Can the display settle it?** With the bundled settings the client reads GPT-5.6 Sol and low effort for both harnesses. Execution metadata can name a default model absent from the input. The Nanocodex adapter defaults to low effort and takes a first-message flag to add child tools. Its builder here supplies no model. These paths establish neither a served model nor a worker call (`harness/codex/config.toml:1-18`, `services/slackbotv2/src/console-session-link.ts:65-92`, `services/slackbotv2/src/session-api.ts:1345-1375`, `crates/harness-server/src/nanocodex.rs:60-88,141-163,299-309,346-385`).

**A prompt preview skips selection.** At a later Centaur revision, the team's instructions call for fresh local processes with identical probes before and after an edit. The preview starts from harness defaults and lacks the live thread. In the session runtime, a persona can replace an explicitly different model and drop its provider and effort. The test expects `ultra` to disappear. Check the composed instructions and then the turn that used them.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/.agents/skills/prompt-iteration/SKILL.md#L36-L74

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-session-runtime/src/lib.rs#L7207-L7262

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-session-runtime/src/lib.rs#L10526-L10559

## Which worker records would we trust?

**Check after dispatch.** With queued spawns and a router enabled, Nanocode can report `Running` from the requested options before routing. A routed choice must respect explicit model, harness and thinking settings. After creation the runtime reads the child's settings and updates its descriptor. Under unrestricted policy those fields can remain unknown. Match the agent ID to the later summary and retain turn records if settings change (`crates/runtime/subagents/src/tools.rs:340-363,1394-1397,1428-1470,1511-1536,1562-1592,1781-1797`, `routing.rs:8-58`, `runtime/lifecycle.rs:32-66` and `runtime.rs:7074-7099,9862-9881` in the same source directory).

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Check what the selector counts.** Nanoevolve's optional Thompson sampling favors model labels whose eligible children beat their parents. The parent can change between attempts. Two harnesses with the same explicit model and thinking level share a label, pooling both wins and spend. The external plan retains the separate settings. To test a harness change, give both versions the same parents and keep the execution records (`src/select.rs:22-61`, `src/engine.rs:171-205,223-235,583-604`, `src/config.rs:24-50`, `src/db.rs:150-153,309-311`).

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

**Check what the comparison omits.** After the [recursive calibration](2026-12-15-evidence-reduction.md#when-the-records-need-judgment), the Nanocodex experiment checks matching source fingerprints, case IDs and lengths. The run manifest records root effort. Each child call supplies its own effort. The paired comparison does not check either setting (`src/runner.rs:154-178`, `src/tools/spawn_agent.rs:158-191,249-263,292-320`, `eval/score_oolong.py:247-259,288-313`, `eval/compare_oolong.py:56-87`).

https://github.com/gakonst/nanocodex-rlm/tree/36be57b5eeacbb57ef5c8b226043abf50f3df3a9
