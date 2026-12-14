# Swarm riding in the Git history

Reviewed December 14, 2026. The first study is preserved in `research/2026-12-14-swarm-riding.md`. This follow-up answers the questions in `research/2026-12-14-repository-evidence.md` and corrects the current workflow descriptions where the repository history changes the answer.

**Start with one named failure and a way to tell when it is gone.** Let several agents propose explanations or compete on implementation. Give a separate evaluator control over what counts. TempoLang has a particularly useful example of running candidate development in parallel while measuring one candidate at a time. It also has a comparison error worth understanding before borrowing its setup.

For ArtGod, the first practical exercise is in `playbooks/artgod-first-campaign.md`.

## What the investigation established

I fetched non-shallow Git histories over SSH for the five original projects, Goempo, Nanoevolve and Uphill. I inspected the source and history of selected paths, fetched four Tempo pull request heads, and checked public Actions runs and job logs through the authenticated GitHub API. The clones used Git object filters to avoid transferring unused content. The links below pin source files and diffs to commits.

Public records distinguish what a project tells agents to do, what its code enforces, and what a particular run achieved. I did not access private agent sessions or execute upstream projects. A repository containing agent instructions cannot establish what percentage of the code agents wrote.

## 1. TempoLang's optimization recipe

There are two related projects in the same repository. The `hillclimb` design explores how the compiler can prove which reorderings preserve behavior. The `evolve/xe-1m` directory is a runnable target specification for optimizing one block builder. Read its three files in this order.

- The assignment defines the performance goal, the parts of execution included in the timer, the allowed changes and the feedback expected from a worker.
  https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/task.md
- The manifest determines the work allocation, confirmation, strategy rotation and review policy.
  https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json
- The evaluator implements preparation, correctness checks, the fast trial, the scored trial and a separate additional scenario.
  https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh

The compiler design and the target have different maturity levels. The prototype directory describes proposed syntax alongside a derivation experiment.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/hillclimb/README.md

### The worker's assignment

The ambition is a million transactions per second on one machine. The score concerns an offline block builder processing a particular transfer workload. A score on this target cannot establish live network throughput.

Three starting areas give the workers different hypotheses. One attacks serial per-transaction work. Another investigates roots, sealing and finalization. The third looks at admission and intake. In the evolutionary strategy, the planner distributes focus by slot. The fresh rewrite strategy can drop prior experiment history.

The manifest configures three initial workers, three populations, 45 minutes per agent, and waves of two to six candidates. A gain of at least 1% can double the next wave. A gain below 0.25% can halve it. Rotation can also reset the size. The rotation budget is checked between waves against 60 evaluations, so it should not be treated as a strict spend limit. A model change or a fresh rewrite is available when progress stalls.
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/swarm.rs
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L305

### How they keep the work comparable

The evaluator takes an exclusive file lock in the run directory. Workers can develop alternatives simultaneously, while evaluations sharing that directory run serially. This is a small, reusable solution to benchmark interference.

The fast path uses 200,000 transactions. Each scored workload uses 400,000, with different numbers of accounts, transactions per account and delivery patterns. The runner preserves signed-input fingerprints from preparation, checks admission and completion counts, rejects dropped work and verifies the output using a validator prepared from the starting revision. The validator uses a different root calculation. Stage measurements tell the next worker where time went.

One instruction is particularly important for a coding agent. The evaluator can **exit successfully while reporting a failed candidate in its output JSON**. Read the verdict and expected scope. A process exit alone cannot decide correctness.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L14-L64
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L69-L100

Two earlier changes explain why the evaluator does this.

- Change `8e8395e94` made the benchmark compare the block hashes of the timed execution with the chain supplied to the validator. Otherwise evidence about a different execution could support the performance claim.
  https://github.com/tempoxyz/tempolang/commit/8e8395e9468f081d4f184013859fb4e5e853b3e1
- Change `32f60a76a` fixed a validation input limit. A 400,000-transaction input exceeded the buffer and the validator consumed only a prefix. The mismatch was visible at the benchmark level. The fix enlarged the buffer, exposed truncation and made the benchmark identify that failure explicitly.
  https://github.com/tempoxyz/tempolang/commit/32f60a76a90ca4e29d1a057cead1f59fd4fe8bc3

For ArtGod, the equivalent is to retain the accepted market observations and compare them with the exact settlement or projection being timed. A faster result obtained by consuming fewer changes fails that test.

### How much of this actually ran?

Commit `7ba94f711` introduced the target on December 8. The subsequent sender-recovery change reports three interleaved quick measurements with a frozen validator, improving roughly 97,200 to 111,200 transactions per second on its five-CPU host. Another commit reports an interleaved quick comparison for a mempool change on a different machine. Those are author-reported measurements of the quick workload. They cannot be compared directly across hosts.
https://github.com/tempoxyz/tempolang/commit/7ba94f711f0da9e3bb33cfbb2c12720a8de20225
https://github.com/tempoxyz/tempolang/commit/8a79f54cdb87fbee518ae6ba402abac7421a7e99
https://github.com/tempoxyz/tempolang/commit/329daa256b8a6b1c93e92a040aa585dfd80be092

I found evidence of the target being used. I did not find a complete public candidate ledger showing that the entire configured rotation ran, which agents it launched, or which final patches a search selected. Nanoevolve keeps run state outside the target repository by design.

### Three details a reproduction must handle

**The default command would launch zero mutations with this manifest.** The target sets `max_programs` to zero. The native runner prepares the baseline and stops launching when the number already launched reaches this value. The external `wave` command follows a different path. It calculates the wave size, prepares worktrees and writes plans for an outside caller. I checked the same native stop condition in the December 7 engine revision as well as the reviewed head.
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L74-L131
https://github.com/nanocodexyz/nanoevolve/blob/92f839292ab9650180a3b3c85bc70aca8c0ccdb9/src/run.rs#L74-L105
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L652

**The default baseline and candidate scores cover different workloads.** In this target, `prepare` runs five scenarios including the quick and additional workloads. The evaluator scores everything in the selected list. Ordinary `eval` scores three. Nanoevolve saves the preparation result as program zero, then compares eligible scores without matching the scenario sets. A new run using these defaults can start from an inconsistent baseline.

Here is a synthetic counterexample. Suppose the baseline produces 100 on each of the three shared workloads and 50 on each extra workload. Its five-way geometric mean is 75.79. A candidate producing 90 on all three shared workloads scores 90. It appears 18.76% better despite being 10% worse on every comparable workload. This is arithmetic illustrating the code path. I have no evidence that a particular upstream result was selected incorrectly.

Prepare all necessary fixtures, then score the baseline and candidates on identical inputs. Reject comparisons if the scenario identities or evaluator versions differ.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L45-L99
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L387-L410
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L225-L240
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L290-L314

**The additional workload is public and confirmation uses ordinary evaluation.** The manifest selects `eval` for confirmation. The separate `holdout` mode has fixed, visible parameters. The engine supports fresh salts for evaluators that use them. This evaluator does not consume that salt. For a genuinely withheld ArtGod test, keep the final workload outside the candidate workspace and disclose the behavior being judged.

### A usable external loop

1. Prepare one pinned revision and run a baseline with the same scoring path as a candidate. Re-evaluate an unchanged build to estimate noise.
2. Ask the planner for one wave. Record every planned ID before starting any workers. Stop on a stop decision.
3. Run one bounded session per plan in its own prepared directory. Keep the plan, reply, cost, duration and revision together.
4. Ingest every result, including failures. Stop the wave on an integrity failure. A failed attempt stays in the experiment record.
5. Complete any requested audits before generating another wave. External ingestion saves the candidate before returning the audit request. The caller must actually submit the review.
6. Recheck the winner on matched workloads and then on independent evidence. Integrate only the smallest accepted change. Stop if the baseline wins, the budget is spent, or the evaluator cannot distinguish the candidates.

This is my operating recommendation based on the public protocol. It does not reconstruct a private controller.
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/main.rs#L118-L170
https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L748-L789

## 2. TempoLang's tests also need tests

The original runner at `8e8bc4647` could skip a case with no result file. A file without any explicit failure also left the failure count unchanged. A worker dying before reporting could disappear from a successful run.

The correction at `056e1c9cc` records the selected cases first and checks each expected result. The reporting function requires exactly one verdict for the named case. It also runs on an early exit where shell cleanup can still execute. The current runner retains this logic. I found no dedicated mutation file for this reporting error among the reviewed cases.
https://github.com/tempoxyz/tempolang/commit/8e8bc464718beda404421eb6669cc75af17f5cee
https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/run.sh#L283-L300

The reviewed tree contains 320 mutation descriptions. I counted 113 classified as out-of-order state, 43 as resource lifecycle, and 20 each as missing validation and capacity. These counts describe the test corpus. Some are deliberately planted examples and several can relate to one historical bug.

One historical example traces from a change in what an absent account record means, through a mutation restoring part of the prior behavior, to a test expecting a very specific disagreement in a state root.
https://github.com/tempoxyz/tempolang/commit/bd7bd9d74cd2a5bbb5e035689bb71e2db1b38124
https://github.com/tempoxyz/tempolang/commit/a36576aec0f3fbd3ac538cc6c461f0ab45f5f9a0
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/xe_seam_noacc_cc_refck.rev

A separate planted example removes a durability operation. It earns credit only when recovery returns a block older than the acknowledged one. The runner also clears an inherited sharding variable before executing a case's inner test. Otherwise the outer distribution of work could omit the exact test needed to catch the mutation.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/crash_ack_nosync.rev
https://github.com/tempoxyz/tempolang/commit/f8a779dc3697ab99785790eb7e54d034f9a565e5

**Count what the test actually caught.** In the December 14 push run, the historical account mutation above failed to qualify because compilation reported an instruction-budget error. The intended root disagreement was not demonstrated. A policy that rewarded any failed command would have credited the wrong protection.
https://github.com/tempoxyz/tempolang/actions/runs/49313535977/job/151737226187

### Which integration policy is current?

The root README describes a pull request and squash process. The later December 2 agent instructions retire the queue and direct workers to update from main, run the affected local checks and push directly. For compiler changes they also require rebuilding the bootstrap compiler. The instructions are unambiguous even though the README still describes an older routine.
https://github.com/tempoxyz/tempolang/commit/f2383a2e96aa1ed8261cf90bb5127476462304c7
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/README.md

An independent check of the history is consistent with the change. In the 349 first-parent commits immediately before the policy commit, 166 subjects ended in a parenthesized pull request number. In the 349 after it through `2bf936ba9`, two did. Commit subjects provide only a proxy for the integration method. Reviews may happen elsewhere. The comparison uses equal numbers of commits over different time spans.

CI remained active. The push workflow checks meters, the scorecard, tree consistency, concurrency, mutations, storage and selected execution cases. A scheduled workflow runs a wider execution suite and can open an issue on failure.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml

At inspection, GitHub reported the default branch as unprotected. The latest five sampled push runs of the light gate and the latest five scheduled execution runs had failed. At the pinned head, 12 of 20 push jobs failed. The sampled nightly run at `f397fd18b` had 6 failures among 23 jobs, including the successful reporting job. Issue 1189 links that nightly run. These results establish failed verification at those revisions. They do not establish twelve distinct product defects.
https://github.com/tempoxyz/tempolang/actions/runs/49313535977
https://github.com/tempoxyz/tempolang/actions/runs/49275685608
https://github.com/tempoxyz/tempolang/issues/1189

For ArtGod I would retain the existing review and release boundaries. A useful practice to adopt is the claims ledger. Its 33 entries distinguish 16 formally proved claims, four checked by the compiler, two validated by translation checks, six exercised by tests and five assumptions. Each has a reproduction field. The evidence for a property belongs next to the boundaries of that property.
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/claims.list
https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/scripts/audit.sh

## 3. Nanocode assigns work before spending inference

The initial board guide at `8de833d6f` describes an agent claiming work. The later change at `78dc87c26` moves the claim ahead of agent startup. A waiting launcher can now discover that there is nothing to do without starting a model session. The same revision adds retry terms and guidance for isolated checkouts.
https://github.com/nanocodexyz/nanocode/commit/8de833d6fbb61617c20782e13f40b347722e7b09
https://github.com/nanocodexyz/nanocode/commit/78dc87c26b21a3634025675bdd61a8d382d1c272
https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/SKILL.md

The launcher renews a lease at one-third intervals, stops the child after a failed renewal and checks ownership again before recording the result. Its default completion policy interprets exit zero as done. The published agent example instead selects release on exit, so an agent that exits without explicitly resolving a claim leaves it available again.
https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L1263-L1282
https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/src/cli.rs#L1370-L1465

This matters when combined with the TempoLang example. A runner that marks success solely from an evaluator's exit status could mark a rejected candidate done. In a development workflow, a task can legitimately finish with the conclusion that its candidate lost. Record both the completed assignment and the rejected candidate.

The project also allocates build capacity separately from agent sessions. Its check script describes private build outputs per worktree and an optional CPU allocation scheme on participating machines. The simulator has ordinary scenarios and deliberately failing canaries. This gives a concrete reason to schedule researchers, builds and benchmarks separately.
https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/scripts/check
https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nanocode-sim/cfo.sh

### Two integration failures visible in Git

On November 20, `7020faf85` recorded an empty tree. The next commit restored the exact tree of the commit preceding the empty tree. On December 4, `175237f0c` changed 17 paths. The subsequent correction describes stale whole-file overwrites. I compared Git tree IDs and confirmed the restoration returned all tracked contents to the pre-change tree in both pairs.
https://github.com/nanocodexyz/nanocode/commit/7020faf857310234bf23c05250267cd951246f66
https://github.com/nanocodexyz/nanocode/commit/af474f21ac25b4f34166ae15ecc37a0952d03488
https://github.com/nanocodexyz/nanocode/commit/175237f0c535d53dd20376fc579fc735d4a2c8a7
https://github.com/nanocodexyz/nanocode/commit/9411da76c0c48d6f61231661534776a5e66df405

The history does not establish who or what caused either incident. It does show why an ArtGod integration owner should inspect unexpected deletions and compare a worker's patch against the current base before accepting it. A valid lease on a task does not guarantee that a checkout is current.

## 4. Goempo's progress record against the actual changes

The initial commit already has the goal, loop, score history, checker budget and verification script. The historical scaffold also included a GitHub workflow. The following day's dependency and local verification change removed it.
https://github.com/gakonst/goempo/commit/27353d189406221eed2a91bd29fafd56405d6dd3
https://github.com/gakonst/goempo/commit/3c41c3997c3cfdd563adcbadea7efa91367dd922

The replay score moved from 3,857 at `2529d0d` to 3,864 at `6ebe692`. Nine commits separate those points when counting the second endpoint and excluding the first. One added token creation to the precompile implementation. Another changed executor behavior. The seven-block improvement belongs to the combined revision.
https://github.com/gakonst/goempo/commit/2cacc69ad81e90fef16f119468167a5ed0f3cb8b
https://github.com/gakonst/goempo/commit/6ebe6927c9be76f93f00516349b4fab4344f1c12

The next four commits include a diagnostic survey, a keychain implementation and an executor change. The published score then advances to 836,358. The survey can continue after mismatches by applying reference corrections. The application records that intervention on disk, and the actual node startup path refuses to use a marked data directory.
https://github.com/gakonst/goempo/commit/e84bda4f6665b95b429a03365e29e06df286eb12
https://github.com/gakonst/goempo/commit/9d90b3bca0d5e21eedfd1e0445d8c9bb58de76f8
https://github.com/gakonst/goempo/commit/752eb25d1bba7dfd8379cadf8639ac8109e57a52
https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/cmd/goempo-dev/replay_store.go#L133-L169
https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/internal/node/node.go#L105-L115

I recomputed the four paired trials from the Git copy of the measurement log. All four results agree with the preceding study. The four measured candidate commits were absent from the fetched branch histories and the authenticated GitHub commit-object requests returned HTTP 404 for all four. The accepted landing revision `e1540477` is present. The log says only evidence files differ between the measured candidate and that landing. The missing measured object prevents independent comparison of those two trees.
https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl
https://github.com/gakonst/goempo/commit/e15404771d956a01d43554f57c1c2bd13e0427de

For ArtGod, retain the actual tested patch or reachable commit, plus the input and evaluator identities. A hash identifies a missing artifact but cannot reconstruct it.

## 5. Tempoflare exercised several different meanings of end to end

The history resolves an ambiguity in the original research. A result labeled end to end can cover different combinations of the host, core and external world.

- On November 30, `1fb1978` exercised the Worker host under local workerd with a toy core. The team added a forced restart check at `818a2ec` and a toy core built by their compiler at `2e20cac`.
  https://github.com/gakonst/tempoflare/commit/1fb1978daf9426d422e038beaf16d303559779da
  https://github.com/gakonst/tempoflare/commit/2e20cac2a23fe7884d46f8d717f0e51310ed3a91
- The follower work entered the deployment branch in `243e1a1`. Merge `92b9601` reunited that host work with the follower development. These commits establish integration in the source tree. They do not establish when a successful deployment first occurred.
  https://github.com/gakonst/tempoflare/commit/243e1a116e6fce5593b43e3b303804d78954c3d6
  https://github.com/gakonst/tempoflare/commit/92b96017b99c7ac53c1940d25e30aa8e4a7b4c59
- The project records an actual full-state snapshot import in local workerd, including resumption after interruption. Its separate RPC component matched 92 recorded requests before and after restarting the local host.
  https://github.com/gakonst/tempoflare/commit/60820f46c2d7541927e2b1914201df55fcb1141d
  https://github.com/gakonst/tempoflare/commit/a1e7f7a70c7e469bc93abc796d93ce95f4566c02
- The full-state implementation and block ingestion came together in `b8566ef`. The RPC implementation joined in `1078741`. Commit `2829999` made the combined core a named build and added a replay gate.
  https://github.com/gakonst/tempoflare/commit/b8566efc7ed66bab1f2240d33c30445958ab3614
  https://github.com/gakonst/tempoflare/commit/10787418acfac361ac1cf1970438c6f82966f862
  https://github.com/gakonst/tempoflare/commit/2829999ddb5a3d6462e4feca0c8f0233afa67a0e

At the reviewed revision, the optional `E2E=1` path still selects a toy core for the host exercise. The combined core's regression instead runs under Node with SQLite, a recorded snapshot and 420 blocks. It checks normal execution, reopening and deferred commits with repeated restarts. The deployed Cloudflare measurements are a third evidence source.
https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/scripts/test.sh
https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/tests/cf/full_rpc_replay.sh
https://github.com/gakonst/tempoflare/blob/acbcd49d930def407e5e31c7b3da532532581d2a/docs/E2E.md

Consider the reported inline compiler runs. At 64 blocks per commit, median verification took 3 ms while median durability took 4,244 ms. At one block per commit the two medians coincided at 37 ms. The runs used different block ranges and excluded some upstream time. They illustrate why each latency needs a start and end event. For ArtGod, separate intake, settlement, first correct HTTP visibility and persistence after restart.

## 6. Tempo's recovery work is a stack of experiments

The four reviewed changes were open on December 14. I fetched their pull request heads and checked them against GitHub metadata. These findings describe proposed code.

- PR 9917 targets main with the startup repair. PR 9918 builds on the existing simulation series and carries the repair in its own history. Counting these as two independently discovered defects would be misleading.
  https://github.com/tempoxyz/tempo/pull/9917
  https://github.com/tempoxyz/tempo/pull/9918
- PR 9919 distinguishes an engine accepting a target from its persisted markers actually advancing. A restart should observe the latter.
  https://github.com/tempoxyz/tempo/pull/9919
- PR 9920 introduces a four-validator simulation. Its bridge builds empty blocks, the execution layer is in memory, and a journal restart affects the selected consensus engine. The description makes these limits explicit.
  https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus-dst-harness/README.md#L204-L265

I checked the two earlier review concerns against PR 9918. The simulation calls the production repair predicate. It constructs its own startup selection around that predicate, leaving production wiring outside this particular check. The restart path also replaces its previous cursor with the recovered floor before later progress comparisons. Those comparisons alone cannot detect every rollback across a restart. This is a coverage limit. It does not demonstrate that the production implementation lost progress.
https://github.com/tempoxyz/tempo/blob/5fcb18e822f4a370a3df29b793b3220d47eb9324/crates/consensus/src/alias.rs#L207-L230
https://github.com/tempoxyz/tempo/blob/5fcb18e822f4a370a3df29b793b3220d47eb9324/crates/consensus/src/dst/executor/marshal.rs#L343-L365
https://github.com/tempoxyz/tempo/blob/5fcb18e822f4a370a3df29b793b3220d47eb9324/crates/consensus/src/dst/executor/marshal.rs#L681-L717

An ArtGod recovery check should retain the observation immediately before stopping the process, inspect what reopened before background refresh can mask a loss, and then test convergence after healing. Each observation answers a different question.

## 7. Centaur has a concrete parallel-review primitive

Centaur's workflow API exposes `ctx.run_agents`. The Python layer submits one batch. The Rust implementation checks names, imposes a concurrency limit, gives each member a distinct session identity and returns an outcome per input in order. In this revision a batch can contain up to 32 requests, with four concurrent by default and a maximum of 16.
https://github.com/paradigmxyz/centaur/commit/8497953890239793ae0878603d2aac1dd6e1f7d1
https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/extend/workflows.mdx#L133-L178
https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-workflows/src/lib.rs#L3426-L3459
https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-workflows/src/lib.rs#L3561-L3626

This makes it possible to preserve a useful result when another worker fails. It still leaves the engineering decision to the caller. If the persistence reviewer is missing, two successful reviews of a different concern cannot answer the persistence question.

Centaur also has a process for testing prompt revisions in separate sessions without deploying them. This is a useful precedent for comparing instructions on a fixed case before changing every future session.
https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/.agents/skills/prompt-iteration/SKILL.md

## 8. Smaller examples worth reusing

- **A verifier owns the question.** The public Swarms Proofs repository checks a proposed proof against a statement supplied independently, pins the toolchain and records the checked inputs. For a software task, keep the expected behavior and evidence collector outside the worker's editable area.
  https://github.com/gakonst/swarms-proofs/blob/acb6f80bcceb692f36173655918ecddb0cfa8f01/README.md
- **An unsupported case stays visible.** Nanorust gives unsupported inputs an explicit outcome and has a fallback. A successful build can therefore coexist with incomplete native compiler coverage. Track comparable fallback counts for ArtGod when a cheaper path can bypass the behavior being optimized.
  https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/AGENTS.md
- **Benchmark improvements are separate from acceptance.** Uphill's reviewed comparison guide requires a median difference of at least 5% and seven of eight agreeing directions for a timing change. A comparison by itself does not fail a run. ArtGod should choose separate hard requirements for correctness and resource limits.
  https://github.com/wevm/uphill/blob/a70548c6661b0cda189a37cc7208735c6f2cc4d2/docs/guides/comparing.md#L74-L104
- **Metrics are implementation specific.** Nanocode maintains separate probes for command latency, CPU, requests, memory, leaks, payload and build costs. Use the owner of the workload to emit measurements, with Uphill presenting them.
  https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/uphill.yaml

## Audit scope

I counted commits reachable from each default branch at the fetched revision, including merge ancestors. This is a measure of the history available for inspection. It does not estimate sessions or developer productivity. I used non-shallow bare clones of the eight primary repositories, with all advertised branch heads and filtered file bodies. I examined selected files and revisions. I also enumerated the public non-fork repositories owned by the four requested accounts and sampled additional related projects.

- tempoxyz/tempolang on `main`, 3,890 reachable commits.
  https://github.com/tempoxyz/tempolang/tree/2bf936ba925554f72f92a017c396aa3cfaeee8b7
- gakonst/tempoflare on `main`, 161 reachable commits.
  https://github.com/gakonst/tempoflare/tree/acbcd49d930def407e5e31c7b3da532532581d2a
- tempoxyz/tempo on `main`, 4,845 reachable commits.
  https://github.com/tempoxyz/tempo/tree/2f636c428357a2826bfb9be7b4d55bea2866c18a
- nanocodexyz/nanocode on `master`, 9,719 reachable commits.
  https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13
- nanocodexyz/nanoevolve on `main`, 96 reachable commits.
  https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864
- paradigmxyz/centaur on `main`, 1,627 reachable commits.
  https://github.com/paradigmxyz/centaur/tree/bddd52b7f4aa008427df1603b952d52085e85c57
- gakonst/goempo on `main`, 287 reachable commits.
  https://github.com/gakonst/goempo/tree/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794
- wevm/uphill on `main`, 159 reachable commits.
  https://github.com/wevm/uphill/tree/a70548c6661b0cda189a37cc7208735c6f2cc4d2

The Tempo pull request references, Actions results and branch settings were separate API observations. Their status can change. GitHub returned 404 for the four Goempo experiment objects identified in section 4. That does not establish that nobody retained those source trees elsewhere. No private thread, internal service, wallet, live marketplace or production deployment was accessed.
