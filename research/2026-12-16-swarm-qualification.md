# What does a passing swarm test establish?

December 16, 2026 · Evidence for [qualifying unattended work](../infrastructure.md#can-we-trust-the-swarm-to-run-unattended).

The parser exercise is our proposal. We inspected code and published accounts. We ran no upstream code and verified no provider charges.

## Did the worker start?

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Test design.** Nanocode's dispatcher simulator can return the same `Unknown` error after adding a worker to the pool or placing nobody. It discards the dispatcher after the pass. The simulated pool and in-memory board survive. A second start for the same launch record while the first worker lives is an error (`bin/nanocode-sim/src/dispatcher.rs:165–229,274–279,545–592,710–749`).

**Prediction from the planner.** Take one open task and a pending launch. If the pool lists a starting worker with that launch ID, the dispatcher can settle the launch and count the worker toward demand. With an empty pool the pending launch still occupies capacity. Once its claim expires, the planner can retry it if the work remains available and attempts remain (`crates/runtime/dispatcher/src/lib.rs:170–199,332–370`, `crates/core/dispatch/src/lib.rs:311–402`).

**Limit.** After crashes and lost launch replies stop, the simulator checks for stranded work and parked workers. A task blocked by an [oversized brief](2026-12-16-swarm-context.md#can-the-brief-lose-a-correction) escapes the stranded count. The budget check sums agents present in the pool. The separate [cost simulation](2026-12-16-swarm-economics.md#can-siblings-pass-the-same-spending-check) redelivers usage records and compares totals with unique steps. A campaign needs to match actual starts to charges and verdicts (`bin/nanocode-sim/src/dispatcher.rs:298–319,450–484,595–622,654–698`, `bin/nanocode-sim/src/cost.rs:297–307,476–516,695–709`).

**Interrupted delegation.** In a separate simulator test, `child-respawns-fresh` moves a restored child's old record under an orphan ID. Reissuing its task can trip a check for the same label under two session IDs. We found no matching Cloudflare rerun on this build (`bin/nanocode-sim/src/children.rs:1077–1102,1189–1190,1304–1319`, `bin/nanocode-sim/cfo.sh:179`).

## Which workers finished?

https://github.com/nanocodexyz/durable-cloudflare/tree/cae0ce9b0c4bd7a2451afeb8322672563b0d8ae1

**Reported failure.** In the [November 15 local Cloudflare experiments](2026-12-16-swarm-infrastructure.md#what-did-the-cloudflare-swarm-finish), restarting after completion passed. After a restart during dispatch all 40 coordinators finished with only 3,934 of 4,000 expected worker calls. The team attributes losses and reruns to reopening children under new session IDs (`DECISIONS.md:901`).

**False alarm.** An earlier check treated a third model call as a repeat. A slow tool could require a wait. With a 1 ms yield in a 2,000-worker test, the team reports 451 flagged workers by the old rule and zero by checking for calls at the same conversation length (`DECISIONS.md:631`).

**What the mock can miss.** The sharded script requests indexed strings like `ok-7`. The mock reads the index from the prompt but submits `ok`. It can mark a worker done on seeing a reply to the submission tool. A coordinator can stop waiting on an error. The final check counts completed entries. Substituting an unexpected index for a missing one could preserve that count (`scripts/hillclimb.mjs:85–90,162–198,323–358`).

## Could the benchmark distinguish the policies?

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

**Synthetic search.** Nanoevolve's benchmark runs the native loop on throwaway repositories. Four mock workers each edit a vector. Model names select step sizes and workers can mix in another vector from the prompt. Results influence later parent choices. The noisy evaluator retains the exact score separately (`bench/bench.py:66–123`, `bench/synthetic/mock_agent.py:11–34`, `bench/synthetic/evaluate.py:43–49`, `src/run.rs:94–178`, `src/engine.rs:171–206`). The [controller simulation](dst/nanoevolve.md#dst-20--simulating-the-search-controller) omits that feedback.

**What improved?** On noisy Rastrigin the team reports eight seeds of 80 programs. The mean gap between the best eligible candidate found and the one returned was 0.105 with MAP-Elites and 0.024 with weighted parent selection. The returned means were −4.818 and −4.806, higher being better. The 0.012 difference is smaller than either reported standard error (0.073 and 0.048). Adding back the gaps implies that weighted selection found a weaker best candidate on average, about −4.782 versus −4.713. Weighted selection trailed on all three noise-free tasks. The team kept MAP-Elites (`README.md:187–197`, `bench/bench.py:128–154`).

**What went untested?** The default MAP-Elites grid groups edits by best scenario and size. Each successful vector edit replaces one line and has only the `main` scenario. We expect just one occupied cell per populated island. This comparison tells us little about preserving diverse edits across cells (`src/config.rs:232–245`, `src/worktree.rs:109–122`, `src/db.rs:155–166,242–264`, `src/select.rs:71–89`).

**Should an analyst guide later writers?** The December 5 report compares two configurations of Claude Haiku 5.5 packing 26 circles, two seeds of 16 programs each. Adding an analyst every four programs gave a mean best sum of radii of 2.6338 versus 2.6331. Both exceeded 2.635 in their best run. The team judged the task too easy. It credits the analyst with spotting that the evaluator accepted NaN radii. The pinned check rejects them (`README.md:184–187,199–207`, `bench/packing/evaluate.py:25–42`).

**Limits of the comparison.** For packing the script uses the same score for selection and for judging the choice. The gap between best found and returned must be zero. At this revision the README's packing command defaults to 60 programs and six variants, none with an analyst. When configured, the analyst works alongside writers and can start after the final assignment. Check which prompts received its lessons and count its cost (`bench/bench.py:48–63,132–147,164–180`, `bench/variants.json:1–21`, `src/run.rs:180–200`, `src/engine.rs:93–99,949–978`).

## What can real reviewers settle?

**Team reports.** Anthropic has engineers confirm defects behind incidents and runs its reviewer on both historical failures and clean changes. A separate classifier routed too many safe changes for extra scrutiny. The team simplified that decision and tested on historical changes held out from tuning.

https://claude.dev/blog/solving-code-review-at-anthropic/ (October 15, 2026, “How we make the reviewer better”)

https://claude.dev/blog/our-prs-doubled-every-45-days/ (December 8, 2026, “Deciding what needs human review”)

OpenAI gives fresh investigators old alerts, withholds incident reports and checks transcripts for clues from later events. Traces can expire. A saved task still lets a separate grader assess the handoff.

https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/ (November 19, 2026, “Evaluate changes to your agents”)

**Our limit.** When only the saved task survives, test summary changes and leave diagnostic accuracy open. Neither team's account establishes a gain from adding a reviewer at equal spend.

## Testing the handoff with two reviewers

In our proposed exercise two reviews must clear a parser change before a full archive replay. Review A covers new files and B covers compatibility with old ones. Use the real dispatcher, journal and collector on disposable data. Allow $1 per start with a $3 review cap. Check the dispatcher's records against an independent observer's log of starts, charges and requests to a fake replay service.

1. **Lose B's launch reply and restart the dispatcher.** Try [both outcomes](#did-the-worker-start). Recover a surviving worker or establish that B never started and launch it. Either way expect $2 even if a receipt arrives twice. If B's fate stays unknown, hold its reservation and pause the retry. If B ran, failed and needed one paid retry, expect $3 and refuse another start.
2. **Watch the next job.** Two approvals on the target revision should start one replay of that revision. Repeat with B's approval withheld. Send a second copy of A's, then a pass from B's former owner after takeover. [A complete count can hide missing work](#which-workers-finished). B must remain unresolved. A rejection from the new owner must block replay.

If either check fails, keep dispatch under a lead until the repair passes the same exercise on the intended host. A pass supports automating the tested handoff within the project's permissions. It leaves the reviewers' judgment untested.

**Would we pay for two reviewers?** In a separate comparison, give [fresh agents past changes](#what-can-real-reviewers-settle) including a clean one and one that silently dropped a field when reading old files. Keep later fixes and the independent judge's fixtures private. Compare the pair with one reviewer assigned both questions [at equal total spend](../operation.md#is-the-swarm-helping), including coordination and retries. Have the judge check missed defects and false alarms in both the reviews and the resulting launch decisions.

A missed blocker rules out unattended approval. If B found the field loss and the lead cleared the change anyway, repair the handoff and replay B's report. [A tie on easy cases](#could-the-benchmark-distinguish-the-policies) gives little reason to expand. If only format changes benefit from a second reviewer, try that narrower rule on unseen patches, including one that breaks old files without changing the format.

## Changes to the judge

Nanocode instructs agents to count failed attempts and review scoring changes separately. TempoLang fixed a runner that silently lost expected results. These illustrate different reasons to [recheck the decision path](../operation.md#protect-the-decision) after a change to evaluation.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L41-L49

https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117
