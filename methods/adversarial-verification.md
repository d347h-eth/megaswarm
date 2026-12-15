# Adversarial verification and continuous discovery

Use agents to find **which claims can be broken** or **which protections would miss a break**. Split by property, history or plausible defect class. Several agents waiting for one unreproducible trace will rarely help. First establish a replayable witness, controllable setup or independent observations that can settle the dispute.

## Turn evidence into assignments

This division of labor is synthesis. A runner can perform the independent check. Each responsibility need not consume another model session.

1. One owner fixes the claim, permitted histories and independent observations. Give each explorer a distinct gap in that evidence. Request a traceable scenario, historical defect or challenge to the existing check. Accept “unsupported” when evidence runs out.
2. Have an independent runner establish both **what happened** and **which rule judged it**. Retain the original case, exact execution identity and a compact reproducer for the next worker. A successful replay can reproduce a failure.
3. Route an unreached state back to the scenario author. Route a reached state with missing observations to the evaluator owner. Route an independently reproduced violation to one implementation owner. If the input was outside the contract or the checker was wrong, correct that assumption and retain the counterexample.
4. After a repair, revisit the original failure and check that a deliberately wrong case still loses for the right reason. Deduplicate by underlying protection or cause. Start the next round with surviving defects, unobserved boundaries or newly exposed assumptions. Stop when the agreed scope is supported, further attempts repeat evidence, or replay, review or budget runs out.

## Did the agent produce the intended state?

**Commonware's StateLens was a draft against the research branch `fuzzing` at review.** The prototype assigns setup to an agent and checks edits against a permitted module. The controller builds and replays the case, checks stage witnesses and returns progress evidence for repair. The existing runner takes over after setup. The edit checks describe a division of responsibility, with no guarantee of sandbox isolation.

For a controllable history, withhold one earlier harness event in a matched replay. Check that preceding stages agree and that the target still holds at the ordinary handoff. If the control reaches that state for the same entities, the proposed cause is unproven. If it misses a prerequisite, the comparison is inconclusive. StateLens allows a narrow exception when no earlier harness event exists and witnesses meet stronger requirements.

Read the specific verdict. `REACHED` judges the setup. Separately, the instrumentation campaign can finish `READY` after building targets and running its test gate, before fuzzing. A repair that changed audited files can leave coverage `UNVALIDATED`. Require a fresh audit before crediting those checks.

https://github.com/commonwarexyz/monorepo/pull/4997

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L210-L244

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/README.md#L507-L528

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7430-L7635

**Separate Commonware examples.** PR 5832 merged into main. Its storage test copies prepared state and the authors report 358 interruption attempts. This illustrates how to give explorers independent starting copies. It supplies no evidence of StateLens deployment or swarm speedup.

https://github.com/commonwarexyz/monorepo/pull/5832

PR 6237 merged into `fuzzing`. A checker could wait for a delivery that had already happened. The authors added a case that withholds a genuinely owed delivery and expects the specific stall alarm. The check still depends on the actor reporting a high enough tip. See `research/2026-12-14-commonware.md` §§2–4 for the code and branch history.

https://github.com/commonwarexyz/monorepo/pull/6237

## Would the protection reject the wrong behavior?

**TempoLang's bugrev** turns old mistakes into repeatable challenges. Its catalog assigns classes to workers, including stale reads to the records worker. A class marked “enforced” needs at least one real historical defect rejected at compile time. Other instances can escape. The catalog distinguishes test-only and planted-only evidence. Its results describe `d340ce2c`. The later tree at `2bf936ba` contains 320 mutation descriptions, which can overlap.

- Establish the normal result, reinstate the specific error in isolation and demand its expected rejection. Restore the original and recheck. In the push run at `2bf936ba`, case `xe_seam_noacc_cc_refck` expected a root mismatch. The job log records compiler error 136 for an instruction budget. That gives no credit for detecting the intended violation.
- If a mutation survives, distinguish an unreached path, invisible effect, weak rule, equivalent change or a different protection intercepting it. Give the next worker that question. Withholding an event probes the **setup**. Injecting the wrong behavior probes the **detector**.
- Check the campaign itself. TempoLang records selected cases before dispatch, demands one named verdict per case and clears inherited sharding for the inner check. A lost worker or omitted test could otherwise mimic successful coverage.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L47-L67

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/run.sh#L283-L300

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/xe_seam_noacc_cc_refck.rev#L15-L22

https://github.com/tempoxyz/tempolang/actions/runs/49313535977/job/151737226187

## Keep generating useful work

TempoLang's ledger asks contributors to add each measurement in a separate file with a ratchet, a limit that future contributions must preserve. The non-blocking push workflow splits mutation cases across six shards. A separate nightly execution workflow can open an issue on failure. Issue 1189 records such a failure. Automatic dispatch to agents and resolution remain unverified.

**Synthesis.** Give the class owner the surviving example and the specific protection that should catch it. Ask a different worker to find another occurrence the new rule still misses. Tighten the recorded limit only after a confirmed improvement. If the check itself failed, restore trustworthy verdicts before distributing product fixes. See `research/2026-12-14-git-history.md` §2 for the sampled failures and issue.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L30-L49

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml#L80-L103

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml#L41-L59

**Separate agent experiment.** Antithesis reports one agent adapting mutations, workloads and checks on deliberately faulty rqlite variants. Across 19 injections and 46 runs, it exposed violations of 11 of 13 inferred properties. Two remained unresolved. This measures an iterative campaign. It gives neither a fixed suite's detection rate nor a comparison of parallel versus solo investigators.

https://antithesis.com/blog/2026/mutation-testing/
