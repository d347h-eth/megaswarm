# How Commonware checks agent-assisted work

Research update, December 14, 2026

**The most useful idea for ArtGod is to prove that an experiment reached the intended state before judging the implementation.** In one Commonware research prototype, an agent describes the history that should produce a state. An independent runner checks the history, tries a control with an event withheld, and takes over before the behavior under test is judged. A passing final assertion alone would miss the case where the relevant event never happened.

A second useful practice has already landed in Commonware. A recovery test prepares the expensive part of its history once, makes independent copies of durable state, then interrupts each run at a different point. The authors report cutting test time by 73% while preserving 358 attempts.

For a worked ArtGod example, see `playbooks/artgod-validation-control.md`. The Git and GitHub measurements are summarized in `research/evidence/2026-12-14-commonware.json`.

## What Commonware's public evidence supports

Commonware was already present as a library in the Tempo executor research. This study examines its own repository, associated testing work and public engineering record.

Commonware and Tempo announced their partnership on November 7 and 8, 2025 respectively. Tempo adopted the library, became a core contributor and led a $25 million strategic investment. I did not find an announcement confirming a recent transfer of the Commonware team to Paradigm. The engineering findings below stand independently of that question.

https://commonware.xyz/blogs/welcome-tempo

https://tempo.com/blog/tempo-commonware/

### Assistant use, parallel work and organizational practice

I read the history of `commonwarexyz/monorepo` at `c4cfe2a21`. Of 2,720 commits reachable from that revision, 304 had at least one Git co-author trailer naming Claude, Codex, ChatGPT, OpenAI, Cursor or Gemini. A Claude attribution appears as early as October 20, 2025. The repository introduced agent guidance in August 2025 and deterministic restart support in December 2024.

https://github.com/commonwarexyz/monorepo/commit/1016f5a734155efaaf585529a4703c6d107eb743

https://github.com/commonwarexyz/monorepo/commit/55121a5a5b7c5335f4a9e1afcbda9a622e76e500

https://github.com/commonwarexyz/monorepo/commit/0606847753aeaf28da3c22b4d90a50ec5646d3d8

Those dates establish that the testing environment predates the recent swarm discussion. Trailers can be omitted, inherited or applied to a combined change. They do not reveal the number of agents, token spend or simultaneous sessions.

I also inspected the most recent 1,200 public pull requests at sampling time. Three equal windows, the first 13 UTC days of October, November and December 2026, contained 146, 160 and 255 newly opened requests. The numbers targeting a branch other than main were 75, 32 and 175. Some targeted a standing research branch. Of the December 175, 18 targeted `fuzzing`. The API shows the base at retrieval, which may have changed since opening.

Two concrete examples explain why I would avoid treating PR volume as a measure of parallel reasoning.

- Four draft PRs opened within ten seconds on December 14. I checked the Git parents. Each of the last three commits directly follows the preceding PR's head. The proposed sequence adds isolated simulated hosts, a link scheduler, simulated network behavior, then reuse by the P2P implementation. This is a reviewable dependency chain. The timestamps tell us when the requests were published.
  https://github.com/commonwarexyz/monorepo/pull/6246
  https://github.com/commonwarexyz/monorepo/pull/6247
  https://github.com/commonwarexyz/monorepo/pull/6248
  https://github.com/commonwarexyz/monorepo/pull/6249
- Through the December 14 sampling cutoff, 16 PR descriptions linked to one identical Claude Code session reference. The two cache changes discussed below share that reference. All six commits on their combined branch beyond the merge base carry Claude co-author attribution. One session link can cover many deliverables, and it does not expose any underlying child sessions.
  https://github.com/commonwarexyz/monorepo/pull/6243
  https://github.com/commonwarexyz/monorepo/pull/6244

The evidence supports substantial agent-assisted development and deliberate distribution of work. I could not verify a team-wide swarm launch date, a standard agent count, or use of Nanocode's board or Nanoevolve as the controller. The clearest descriptions of what agents actually do come from Commonware's testing partner and the experimental source below.

For a small team, I would borrow the review structure. Let independent workers investigate the contract, the measurements and the alternative explanation in parallel. Once two changes depend on the same new interface, put the interface first and have the next change name its exact base. Check the combined behavior after integration.

## 1. What runs on main

### Give agents a short entry point and detailed local contracts

In July, change `2b23ed6d7` reduced the main agent instruction file from 960 to 62 lines by my count. It moved material into contributor and component guides. The reviewed version has 79 lines. It tells an agent where to find runtime, networking, storage and conformance rules, and which build configurations a change needs. A failure needs a reproducer before assigning a cause.

https://github.com/commonwarexyz/monorepo/commit/2b23ed6d7e74374b89b0c15229b3b0e8c9f3d730

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/AGENTS.md

This is a useful alternative to deleting documentation. ArtGod already has a documentation map. The improvement to measure is whether a fresh agent can locate the correct contract and run the right narrow check without spending its initial context on unrelated subsystems.

### Keep exploration cheap and reproduction precise

Commonware's in-module `minifuzz` harness lets developers put a bounded set of generated examples beside a focused test. It records a reproduction token for failures. The Simplex test guide documents ordinary regression cases, a larger exploration sample and replay of a single reported case. The migration PR records retaining both the original failing case and a minimized counterpart.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/invariants/src/minifuzz.rs#L1-L46

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/fuzz/README.md#L39-L57

https://github.com/commonwarexyz/monorepo/pull/5774

A wider campaign serves a different purpose. Asymmetric Research's Denis Kolegov reported in June 2026 that its internal platform continuously exercised 90 targets, including validated agent-generated ones. He describes agents reconciling specifications with Rust code and proposing checks. A reproducible discrepancy goes to engineering review. In one example, review established that the input lay outside the function's contract. The team clarified the precondition and used it in later tests.

The partner explicitly classified broader requirement-guided and model-guided experiments as research. The 90-target figure is a historical count of test workloads. It tells us nothing about concurrent agent sessions.

https://asymmetric.com/blog/under-the-hood/

### Make different questions use different execution assumptions

The deterministic runtime schedules tasks from a seed and records a digest of observed runtime events. Recovery can preserve durable storage, time, random state and the auditor while recreating the runtime without outstanding tasks or network connections. A separate test helper makes a fresh runner from stored contents alone.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/deterministic.rs#L196-L226

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/deterministic.rs#L1011-L1049

Commonware changed its storage simulation in December to model behavior the real backends allow. Pending operations may complete in a different order, and dropping a future need not undo a storage operation. The exact behavior of unsynced changes on reopen is part of the scenario. Format conformance instead pins ordering so incidental scheduling cannot change a golden hash.

https://github.com/commonwarexyz/monorepo/pull/6087

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/TESTING.md

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/conformance/TESTING.md

A PR check also distinguishes additions to conformance fixtures from changes that remove existing lines. For the latter it looks for an explicit breaking-format or breaking-API label. That is a visible review signal for changed expectations. A label alone does not prove a new format correct.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/scripts/check_conformance_label.sh

ArtGod's QEMU workbench records an actual machine execution. Commonware controls scheduling inside an application runtime. Borrow the distinction between exploring varied outcomes and reproducing one execution. The two systems' seeds, timing and isolation guarantees are different.

## 2. A merged optimization worth studying

In Commonware's interrupted database synchronization test, the expensive source and replica histories used to be created for every interruption position. There were three distinct histories but 716 builds. The authors report 170 attempts for an up-to-date replica and 188 for one catching up.

The replacement creates the durable source once and creates each replica once. Each attempt gets an independent copy and a fresh runner. Fault counting begins after reopening the source. In the test of the helper itself, deleting a stored object in one copy leaves the next copy intact.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/deterministic.rs#L486-L496

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/runtime/src/deterministic.rs#L2348-L2365

The decisive checks occur at multiple times. On interrupted reopen, the recovered operation root, database root and a key's value must match the same recorded commit. The test then retries, reopens again and requires the canonical root. The catch-up scenario must recover at a genuinely intermediate commit at least once. This last assertion prevents a run that silently skips the hard part from qualifying.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/storage/src/qmdb/current/sync/tests.rs#L802-L900

PR 5832 reports 18.44 seconds before and 5.03 after on macOS with one test thread, excluding compilation. That is a 72.7% reduction. I checked the merged test and the arithmetic. I did not rerun those timings.

https://github.com/commonwarexyz/monorepo/pull/5832

**ArtGod application.** Measure how much time is spent preparing repeated disposable SQLite fixtures before changing the workbench. Reuse only state known to be complete at the chosen boundary, prove each copy is independent, and preserve the exact interruption positions. An experiment about startup itself must still run startup. A copied database cannot establish broker or whole-machine recovery.

## 3. How to tell whether the test itself is wrong

The separate `fuzzing` branch is especially useful. At the inspected revisions I counted 406 commits on that branch absent from main and 25 in the opposite direction. PRs merged into it describe a research environment. Check the destination branch before assuming a technique has shipped.

### A false stall caused by when the test looked

PR 6237 is the strongest example I found for ArtGod. A test checked that the application held no block, awaited three mailbox queries, then recorded how many blocks had been delivered. During the queries the application could receive the very block being awaited and hold it for acknowledgment. Its delivery then appeared in the baseline. Waiting for one more delivery produced a false stall.

The correction checks the application again after the queries, immediately before the next operation. It asks whether the next block is actually owed under the reported tip. An already processed duplicate does not count as progress. The source documents a remaining blind spot if the actor never reports a higher tip.

The decisive test is a second case using the same eligible setup. The test deliberately withholds the owed block and expects the specific stall check to fire. This shows that removing the false alarm preserved detection of a real failure within the modeled situation.

https://github.com/commonwarexyz/monorepo/pull/6237

https://github.com/commonwarexyz/monorepo/blob/49e1e2e2c8a5824f9545304de334f215de90f18d/consensus/fuzz/experimental/marshal/src/marshal/store.rs#L1302-L1365

https://github.com/commonwarexyz/monorepo/blob/49e1e2e2c8a5824f9545304de334f215de90f18d/consensus/fuzz/experimental/marshal/src/marshal/store.rs#L2718-L2765

The branch also carries a short guide to false alarms. Its key contribution is the review sequence. Preserve the input, identify the violated rule, correct the workload or the underlying assumption, and demonstrate that the original comparison still works. Avoid turning a rare failure into an exclusion.
https://github.com/commonwarexyz/monorepo/blob/49e1e2e2c8a5824f9545304de334f215de90f18d/consensus/fuzz/experimental/core/src/workloads/specs/design/false-alarm.md

**ArtGod application.** A worker can complete a validation between querying the active lease and examining the persisted proof. Require a coherent observation or a trace that orders those events. If progress already happened, waiting for the next completion can produce a false timeout. Conversely, an unrelated completion cannot satisfy a newer obligation.

## 4. StateLens contains the clearest agent recipe

**PR 4997 was still a draft against the research branch.** This is an executable prototype with prompts, templates, a controller and tests. The branch contains 23 Simplex and 15 marshal invariant records, plus five target-state descriptions. These counts indicate the amount of material in the prototype. They do not establish that all the properties have been exercised.

https://github.com/commonwarexyz/monorepo/pull/4997

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md

### Separate the claim from the setup

An invariant states what must hold and under which assumptions. A target-state description records a history the test should reach. Each event identifies who acts and what a later observer could use as evidence. The workflow asks for reviewed source references. It allows the analyst to return fewer claims than requested if the evidence runs out.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/templates/invariant.md

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/templates/target-state.md

The implementation distinguishes agents writing a scenario's setup from the existing runner that continues the scenario and judges behavior. In the target-state phase the controller limits edits to a module, checks changes outside it, builds the combined case and controls the replays. Follow-up attempts receive specific evidence about the stages reached. The controller can mark coverage unsupported when a later repair invalidates an earlier audit.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L210-L244

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L508-L528

### Put the setup to a counterfactual test

For a controllable history, remove one earlier event and repeat the exercise. The controller asks whether the ordinary run reached all required stages, whether the state still held when control passed back, and whether the changed run distinguished the intended event. It distinguishes an unreached setup, a partial history, unverified evidence and a reached state. Missing output or a failed run has its own disposition. A narrowly defined exception permits no control where there is no earlier harness event to withhold and the witnesses meet stricter conditions.

A timing coincidence can survive the ordinary run. A well-chosen control exposes it. If both runs reach the same state, another cause may be responsible. If the control never reached the preceding stages, it tells you little. Both deserve investigation before crediting the intended history.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7430-L7506

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7508-L7635

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/test_statelens.py#L7140-L7278

This scheme answers a different question from TempoLang's mutation cases. Withholding an event tests whether the scenario depends on it. Supplying an incorrect observation tests whether the evaluator would catch the wrong result. Both can be useful for the same ArtGod guarantee.

**Adoption boundary.** The upstream prototype expects a disposable environment and gives its campaign agent extensive machine access. I inspected its source without running it. For ArtGod I would use the record formats, independent review and control design with the existing workbench. No new orchestration service is needed for that exercise.

### An adjacent draft deliberately abandoned an optimization direction

In Sandblaster, draft PR 5176, a human reviews the laws, a lock records the accepted specification and agents can supply proof work. The authors describe removing an optimizer after it achieved about parity with the normal compiler on held-out and real code. The development effort moved toward verifying existing code. This is useful evidence that a campaign can succeed by deciding which direction to abandon.

https://github.com/commonwarexyz/monorepo/pull/5176

https://github.com/commonwarexyz/monorepo/blob/634fb1e2056725f79bc465ef0d922d787bd50378/sandblaster/README.md

## 5. What a real optimization series looks like

The cache-prefetch work provides a rare public example of an optimization objective changing in response to measurements. These were draft proposals at review. The authors used an Ethereum replay benchmark described in a separate draft. I checked their arithmetic and Git relationships. I did not run the benchmark.

https://github.com/commonwarexyz/monorepo/pull/4542

First, test a contrasting workload. PR 6224 reports two interleaved rounds with a 16 GiB cache in which warming byte spans reduced wall time from 389.4 to 349.8 seconds. An initial preloaded 64 GiB run moved in the opposite direction. The later repeat at that size measured 248.0 seconds without prefetching and 254.6 with it. A default that helps under pressure can add work when the useful pages are already present.

https://github.com/commonwarexyz/monorepo/pull/6224

Second, measure the cost of the apparent win. PR 6243 reports a 250,000-block workload from a five-million-block starting point, with a 16 GiB cache and two trials per configuration in one session. Prefetching reduced wall time from 392.9 to 352.6 seconds but increased storage reads from 48.29 to 55.20 GB. Changing cache admission and its budget yielded 346.1 seconds and 50.76 GB. This is a different comparison from PR 6224.

https://github.com/commonwarexyz/monorepo/pull/6243

Third, isolate the next change. PR 6244 builds on PR 6243 and adjusts how the first request for a prefetched page affects its eviction priority. Reads fell another 3.4% to 49.04 GB. The reported 0.8-second wall-time difference was smaller than the roughly two-second variation. The supportable claim is about bytes read.

https://github.com/commonwarexyz/monorepo/pull/6244

For ArtGod, pair time to the correct visible price with RPC calls, bytes read or written, pending work and a pre-warmed case. Compare the new candidate directly with its immediate predecessor on the same inputs. Declare which cost justifies the change if wall time is inconclusive.

## 6. Review and measurement under frequent integration

At inspection GitHub reported main as protected with 12 required status contexts. The repository names a reviewer team for every file. The Fast workflow runs on pull requests, merges in the queue and pushes to main. The Slow workflow reserves several large jobs for non-drafts and other triggers. The status called `Slow-Tests` is produced inside the Fast workflow. A status name alone can be misleading.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/CODEOWNERS

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/workflows/fast.yml#L679-L724

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/workflows/slow.yml

At the sampled revision, Fast had 95 successful jobs and one skipped cooldown job. Slow had 80 successful jobs, 34 of them fuzz jobs. These jobs can each run several targets. They do not correspond one-to-one to the testing partner's continuous workloads.

https://github.com/commonwarexyz/monorepo/actions/runs/49353335305

https://github.com/commonwarexyz/monorepo/actions/runs/49353335347

### A deliberately narrow performance comparison

I inspected the results artifact from the same revision. The tracked suite contained two storage variants. Each used two regression criteria, estimated cycles and storage blob reads, with a 10% tolerance on each. The result contained 159 and 235 blob reads respectively. Estimated cycles are a modeled quantity. Neither counter measures the user's elapsed wait.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/benchmark-tracking.toml

https://github.com/commonwarexyz/monorepo/actions/runs/49353335296

The PR comparison chooses the newest available main artifact. Change `9ad5cf85c` stopped newer main pushes from cancelling the in-progress baseline generation. That protects an input used by later reviews. It still leaves a gap between the latest available baseline and an exact parent-revision comparison.

A missing baseline loads as an empty set. An unmatched benchmark can complete with no regression recorded. For ArtGod, mark such a row **uncompared**. Before accepting a speedup, require the same workload, configuration, evaluator and intended comparison revision.

https://github.com/commonwarexyz/monorepo/commit/9ad5cf85c47fa208630d38818fa29e66b6e2382c

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/.github/workflows/performance.yml#L32-L65

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/bench/src/bin/results.rs#L44-L62

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/bench/src/bin/results.rs#L89-L151

## Scope and reproduction

I fetched the public monorepo over SSH with full history, all advertised branches and a size filter for file bodies. The study pins main to `c4cfe2a21`, the fuzzing branch to `49e1e2e2c`, and the StateLens and Sandblaster drafts to `69a9aaa00` and `634fb1e20`. During review, main advanced to `4db39c664` with a CI runner change. I kept the measured job counts with the revision that produced them.

The accompanying JSON stores the period definitions, PR numbers, co-author detection rule, observed branch settings, selected PR revisions, CI run IDs and benchmark values. I omitted private session addresses and raw discussion text. The sample includes closed, open and draft requests. Public PR descriptions are editable. Neither their attribution nor a co-author trailer is a complete record of work performed.

An additional high-level check covered the public Alto, Constantinople and benchmarks repositories. The detailed findings above are from the monorepo, linked PRs, GitHub Actions evidence and the partner's published account. I did not run upstream software, contact external project members or change ArtGod.
