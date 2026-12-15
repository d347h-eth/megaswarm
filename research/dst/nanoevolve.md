# Nanoevolve

## DST-20 — Simulating the search controller

**Can a timed-out writer supply the next parent?** Our recommendation is to decide separately how the swarm scores the session and whether anyone may reuse its patch. A timeout can leave a valid improvement on disk. Script one interruption after the edit, let the real controller judge the result and inspect the next assignment. That can test a fixed rule in two jobs.

**When is simulation worth the work?** If a retry arriving before a review could change which patch gets copied or whether another job gets funded, let a tester vary deadlines and completion order. Keep the real planning, accounting and eligibility code. Replaying recorded worker outputs saves model calls but requires keeping the simulation in sync with the worker protocol. Check process cleanup, checkout reuse and actual charges separately.

### Two jobs that distinguish the policies

Static review, December 15, 2026. No upstream code ran. Bare Rust filenames refer to `src/`.

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

**Native code.** The subprocess runner tries to stop the process group on timeout and returns `timed_out=true`. A missing cost file defaults to zero. The job records the flag and still stages changes. With changed lines it can commit, score and request review. Eligibility requires a passing evaluation and an audit value below one, defaulting to zero. The timeout flag has no veto. Even the separate `AttemptStats::classify_program` checks eligibility before timeout (`agent.rs:179–218,233–235`, `db.rs:98–118,150–153`, `pool.rs:153–179`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L15-L71

**Source-derived prediction.** Start from a baseline with one worker, one island, no independent seeds and the default MAP-Elites selector. Suppose the first writer times out after a unique edit that clears every gate and beats the baseline. Allow a second launch. The only island candidate, only elite and global best are now the same patch. Every parent choice gives it to writer two. With no editable change the first result is `noop` and the baseline remains the parent (`config.rs:218–224,239–244`, `run.rs:99–164`, `engine.rs:171–199`, `db.rs:225–264`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

### One timeout in the simulator

**Calculated from source.** The CLI parses positional counts and returns before loading a target. Use `nanoevolve dst 4 1` for four seeds of one tick each. Following the module comment with `dst --seeds 4 --ticks 1` would request 25 seeds of four ticks (`main.rs:72–85`, `dst.rs:1–7,188–201`).

1. **Draw.** Each seed starts with a fresh two-island archive containing a zero-score baseline. The fourth seed is `15755400384260043840`. The generator sets the low bit and discards one draw. The next draw, `6663832982193383260`, gives zero modulo ten, selecting `AgentTimeout`. The following draw picks island zero (`util.rs:56–76`, `dst.rs:61–87,103–125`).
2. **Account.** At tick zero the operator bandit picks its first untried arm, Mutate. The simulator assigns `TimedOut`, score zero. In `AttemptStats`, one attempt equals zero passes plus one failure. Mutate gets one pull with zero reward and no win. Only the baseline stays in the archive. The timeout satisfies the assertions and the CLI can print a digest (`pool.rs:17–38,68–79,116–146`, `bandit.rs:78–139,150–174`).
3. **Replay.** FNV-1a covers the tick, class, score bits, operator, island, fault, running attempts and passes, then the final counters. The CLI combines seeds by XOR. The expected `4 1` digest is `7f9961957c62eae7`. XOR with the `3 1` result `62f515aaf6f4e54a` isolates the fourth seed's `1d6c743f8a960fad` (`dst.rs:18–59,164–201`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/dst.rs#L103-L196

**What actually runs?** Each tick finishes before the next begins. In longer runs the bandit selects each operator index once before balancing reward against exploration with UCB1. The simulator never executes a mutation. Island choice is random. The island and model bandits sit idle. After insertion `ArchivePool` checks bounds and the eligibility of its reported best. It supplies no parents (`pool.rs:393–418,454–472,893–903`, `bandit.rs:78–110,142–180`).

The first three seeds above all draw “migration”, which inserts a passing entry with a score below 0.5 and moves nothing. “Collapse” simply records an agent error. A guard rejection and worktree conflict become `Disqualified` and `SetupError` directly (`dst.rs:126–162`).

**What stays outside?** No agent, clock, worktree or evaluator participates. The native loop fills free slots against reported spend, records returning jobs and replans using `Db` and `select`. External wave sizing also reads recorded results. Neither scheduler runs here. An evaluator killed by a signal with no output file gets one retry under the same ID in native execution. The simulator turns `EvalCrash` directly into `EvalFailed` (`run.rs:94–164`, `engine.rs:171–199,617–651`, `select.rs:22–61`, `db.rs:298–311`, `evaluate.rs:21–65`).

### What can a verifier trust?

**Tests.** CI requests `cargo test`. Tests compare repeated digests and vary seeds. They pin no expected digest. A separate loop counts 50 synthetic attempts. In `run_seed`, omitting a call to `record` can leave both sides of the accounting equality balanced. Even removing all insertions after the baseline could preserve the digest because it omits archive contents and the pool never drives the next tick (`.github/workflows/ci.yml:13–21`, `dst.rs:203–257`, `tests/evolve_alloc.rs:138–147`).

**A stronger check for rejection.** A retained test runs the binary against a toy Git repository with shell agents. A reviewer disqualifies the first edit. The next worker repeats it and the test requires stage `duplicate`. Production compares Git trees. The simulator labels a duplicate `Noop` without comparing anything (`tests/e2e.rs:17–46,58–97`, `evaluate.rs:290–331`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/tests/e2e.rs#L168-L180

**Team instructions.** Mutation agents may never change their evaluator. Count timeouts as failures, keep rejected rows, replace a whole benchmark cell on rerun and review scoring or retry changes separately. Someone else must recompute surprising wins. The instructions also call for synthetic benchmarks before changing defaults (`AGENTS.md:5–23`).

**Reported runs.** The team reports synthetic comparisons over eight seeds of 80 programs each. With real agents, it found circle packing too easy to distinguish variants. Both benchmarks use the native binary. The driver logs a nonzero binary exit and excludes that run from means while printing the requested seed count. I found no evidence that this affected those results. The shallow snapshot yielded no saved controller DST trace or agent handoff (`bench/bench.py:48–82,110–125,177–200`).

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/README.md#L180-L207

### Proposed handoff

For a digest mismatch, keep the revision, binary, seed index and tick count. The CLI prints only the aggregate. Isolate a seed by comparing successive prefixes, then trace the first differing tick's draws, class, operator and counters on the same build. Record the archive separately.

For the two-job test, have an independent verifier retain the build and manifest, planned IDs, edits, completion order, costs and expected parent. Reconcile each launch and each evaluator invocation, including retries, against the recorded verdicts. Deliberately omit the timeout from a copy of the results and require the verifier to name the missing ID.

Give one controller writer the shortest reproducible violation of the agreed reuse rule. Keep the judge with the verifier. Require the original case, the no-edit control and detection of the omission after integration. If the rule is unclear, withhold the patch from later workers until the project owner decides.
