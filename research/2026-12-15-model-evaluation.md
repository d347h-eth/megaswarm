# When should we switch worker models?

December 15, 2026 · SW-10 · Supports [“Is the swarm helping?”](../operation.md#is-the-swarm-helping).

**Our synthesis.** Try cheaper investigators when the writer can check their findings quickly. Give them separate behaviors to probe and ask for inputs and observed outputs the writer can replay. Count the writer's rework when comparing the team with one agent doing the whole job.

We checked two published studies and inspected source and test fixtures. We did not run upstream code or verify provider records.

## What did changing the default worker model buy?

**Reported setup.** Lyu, Yin and Zhang compared two worker defaults on ten ProgramBench tasks, once each. Both used Claude Code 2.1.283 at high effort with an Opus 5.5 lead free to delegate. The authors report the session setting. Individual worker effort remains unverified.

**What ran on `solar`?** The Opus team started 12 workers and passed 85.5% of hidden tests at $107. With Haiku 4.5 as default, the lead still chose Opus for 5 of 14 workers. This run needed continuation after the lead stopped with workers active. It scored 81.5% at $99. Solo scored 72.9% at $41. The authors priced logged usage at list rates, excluding unlogged auxiliary calls.

**Our count from table 18.** In eight fully scored pairs, the team with Haiku as default scored higher three times, lower three times and tied twice. The Opus team was cut short on `delta`, and the Haiku configuration cost $160 on `lightningcss` without a score. Summing all ten displayed costs gives $534 with the Haiku default and $777 with Opus. The reported means of 95.6 and 95.5 cover different sets of scores.

https://arxiv.org/html/2611.33893v1 (section 2.2 and appendix F.1, table 18 and “Validity”)

**Our decision.** Test the cheaper default with overrides allowed if the cost difference matters. Keep the incumbent pending confirmation. Requiring every worker to use Haiku would need a separate trial. Check effort too. In the paper's NL2Repo comparison under Codex 0.147, GPT-5.6 Sol workers used `xhigh` and Luna workers used `medium` (table 3 and appendix A.1).

## What if we change only the planning workers?

**A different comparison.** Samway and colleagues used a custom harness on 200 ProgramBench tasks, three runs per configuration, with GPT-5.6 at medium effort throughout these comparisons. The Sol lead could work while its agents probed a reference executable. With planning instructions, teams averaged 3.6 workers under either model. Mean reward and inference cost per task went from 0.636 and $1.24 with Sol workers to 0.605 and $0.50 with Luna workers.

**Check the role.** The same lead with Luna workers assigned implementation averaged 0.563 at $0.45. A solo Sol agent instructed to plan, implement and verify averaged 0.577 at $0.38. The lead chose how many workers to use and the study did not equalize spending. On Commit0-Lite, where workers saw stubs and tests, implementation led among single-stage instructions in eight of ten settings. That comparison covered just 16 libraries and one run per setting.

https://arxiv.org/html/2610.17471v1 (sections 2–3 and 5–6, tables 2–4 and appendix C.13)

Those results warrant testing the [division of work](../methods/parallel-investigation.md#what-supports-this-division) where discovering behavior is expensive. Neither study establishes how often an independent reviewer would accept a change to an existing project.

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
