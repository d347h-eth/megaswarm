# What must survive replay from fuzz input to invariant check?

December 16, 2026 · Evidence for [running a verification campaign](../methods/adversarial-verification.md#turn-evidence-into-assignments).

**Our synthesis.** A worker can preserve the input and lose the execution, preserve the execution and lose the observation, or preserve the observation and change which rule applies. Follow the disputed behavior across each handoff. This extends the [DST comparison](dst/synthesis.md) using source, fixtures and team reports. We ran no upstream workloads.

## Can fuzzing and deterministic simulation use the same case?

**Commonware source.** The Simplex Ed25519 fuzz target passes a structured input to the standard simulation. The decoder selects a network configuration, a progress target and other choices. It reserves remaining bytes, up to a limit, for `FuzzRng`. The deterministic runtime uses its random stream to order ready tasks. At the end, the harness extracts replica observations and checks invariants.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/fuzz/fuzz_targets/simplex_ed25519.rs#L3-L8

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/src/fuzz/simplex.rs#L466-L546

At this revision see `consensus/src/fuzz/simplex.rs:68–99,132–210,829–854` and `runtime/src/deterministic.rs:573–605`. The connected property tests and the general `consensus` fuzz target share a narrower plan. A regression test takes a reduced seed and varies term length and handoff (`consensus/src/fuzz.rs:10–30`, `consensus/src/fuzz/simplex/connected.rs:13–59`, `consensus/src/fuzz/simplex/schemes.rs:249–291`, `consensus/fuzz/fuzz_targets/consensus.rs:1–10`).

**What a second worker needs.** The standard simulation's panic handler prints the random bytes. Those bytes omit the decoded configuration. Save the [original input and target or property test and replay token](dst/commonware.md#what-gates-a-change). Similarly, replaying [TempoLang's generated document](2026-12-16-coverage-guided-fuzzing.md#did-the-test-exercise-the-writer) can exercise a reader while skipping the writer under investigation.

**Tempo proposal.** At the PR 9920 snapshot, the executor decodes the scenario, setup and operations before giving the remaining bytes to the deterministic runtime. One retained restart test has two commands and a final byte selecting the interleaving. It requires the same report twice, a restart, a prefix repair and progress through the expected height. An earlier implementation would decode [zero commands from those bytes](dst/tempo.md#why-the-first-simulator-misses-this-failure).

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus/src/dst/executor.rs#L342-L378

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/crates/consensus-dst-harness/src/tests.rs#L279-L305

**Implication for delegation.** Assign one explorer to vary operations and another to vary scheduling only if each can show which decision changed. An edit to the prefix can change where the random bytes start. A different schedule can change which operations are eligible. Verify the decoded steps, actual participants and order before attributing the difference. These implementations share Commonware machinery.

## Can the same observations require different verdicts?

**A paired checker test.** Commonware supplies two synthetic replica records with the same payload and different parents for view 3. With three faulty participants out of four, the test expects the checker to return normally. With one faulty participant, it requires a specific parent mismatch. The parent check depends on the quorum assumption. A different assertion failing would earn no credit.

https://github.com/commonwarexyz/monorepo/blob/c4cfe2a21a5281be721069f987417096edc3dc4a/consensus/src/fuzz/simplex/invariants.rs#L471-L517

**Can the simulator produce that pair?** The standard target above collects reports only from honest participants (`simplex.rs:478–514,539–546`). With three faulty participants out of four, the harness has just one reporter. The checker compares each later observation with the first for that view, so there is no pair to compare (`invariants.rs:52–94,334–400`). More seeds under that configuration cannot exercise the comparison. Give an explorer a configuration where two honest replicas can finalize the same view and ask a verifier to show that both actually did.

The [Tempo invariant study](2026-12-16-invariant-coverage.md#could-the-first-debit-overdraw-the-account) shows why even a recorded verdict needs scrutiny. The net change can be judged without the opening value needed to check an intermediate step. In the [stateful test study](2026-12-16-stateful-properties.md#can-the-model-predict-the-disputed-value), a model that copies a counter after an operation can check later stability while missing an incorrect increment. Give the independent verifier the pre-operation value and expected transition. More executions through the same observer leave both gaps open.

## Can a replay settle one claim and leave another open?

In [Tempo's corpus fixtures](2026-12-16-corpus-replay.md#what-can-the-swarm-reduce), a captured state supports the operation but omits an extra read the invariant needs. The recorded test expectation is one evaluation and zero verdicts. [Reacquiring a missing value](2026-12-16-corpus-replay.md#when-must-the-owner-reacquire-state) helps only if the conversion also carries it into the runner.

For a differential comparison the verifier also needs the same effect visible on both sides. In [TempoLang's saved driver case](2026-12-16-differential-fuzzing.md#what-can-a-matching-state-root-miss) the expected output shows a successful operation with an unchanged state root. The receipt distinguishes execution from omission. TempoLang documents additional [limits on comparison](2026-12-16-differential-fuzzing.md#which-observations-overlap). We could inspect the driver and fixtures but not Tuner's external adapter or verdict logic.

**Our split.** For a [mixed report](2026-12-16-corpus-replay.md#who-gets-a-mixed-result), one agent can recover missing state while a verifier checks a separate disagreement against the recorded prefix. If the second claim depends on the candidate having produced that prefix itself, wait for a clean run from the last trusted starting state. A diagnostic substitution can unlock exploration while leaving acceptance blocked.

## Which protection earned credit?

**TempoLang's historical defects.** The catalog assigns classes to workers, including stale reads to the records worker. At `d340ce2c`, “enforced” meant a compile-time rule rejected at least one real defect in that class. The authors distinguish detections by tests and evidence from planted examples alone. The later tree at `2bf936ba` held 320 mutation descriptions. Several can relate to one historical defect.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L47-L67

**A failure without a detection.** The [runner and job history](2026-12-14-git-history.md#2-tempolangs-tests-also-need-tests) show why the precise verdict matters. The runner records selected cases, checks for one result per case and clears inherited sharding for the inner test. Case `xe_seam_noacc_cc_refck` required a root mismatch. The sampled job at `2bf936ba` instead recorded compiler error 136 for an instruction budget.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/xe_seam_noacc_cc_refck.rev#L15-L22

**What can generate another assignment?** TempoLang's ledger asks contributors to add each measurement separately with a limit that subsequent changes must preserve. The non-blocking push workflow splits mutation cases across six shards. A separate nightly execution workflow can open an issue on failure. [Issue 1189 and the sampled runs](2026-12-14-git-history.md#which-integration-policy-is-current) document reporting. Automatic agent dispatch and resolution remain unverified.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L30-L49

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml#L80-L103

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml#L41-L59

## What evidence supports using more agents?

Tempo reports [integration conflicts across five sets of checks](2026-12-16-invariant-coverage.md#can-the-checks-be-written-in-parallel). Different rules still touched the same reader and registry. The report identifies no agent assignments. Asymmetric Research describes [agents proposing checks and engineers reviewing discrepancies](2026-12-14-commonware.md#keep-exploration-cheap-and-reproduction-precise). The division of labor in the guide is our recommendation. These accounts do not establish a single deployed workflow combining every technique, or a gain over one agent at equal spend.
