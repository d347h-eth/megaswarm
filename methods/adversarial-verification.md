# Adversarial verification and continuous discovery

Use agents to find **which claims can be broken** or **which protections would miss a break**. Split by property, history or plausible defect class. Several agents waiting for one unreproducible trace will rarely help. First establish a replayable witness, controllable setup or independent observations that can settle the dispute.

## Turn evidence into assignments

This division of labor is synthesis. A runner can perform the independent check. Each responsibility need not consume another model session.

1. One owner fixes the claim, permitted histories and independent observations. Give each explorer a distinct gap in that evidence. Request a traceable scenario, historical defect or challenge to the existing check. Accept “unsupported” when evidence runs out.
2. Have an independent runner establish both **what happened** and **which rule judged it**. Retain the original case, exact execution identity and a compact reproducer for the next worker. A successful replay can reproduce a failure.
3. Route an unreached state back to the scenario author. Route a reached state with missing observations to the evaluator owner. Route an independently reproduced violation to one implementation owner. If the input was outside the contract or the checker was wrong, correct that assumption and retain the counterexample.
4. After a repair, revisit the original failure and check that a deliberately wrong case still loses for the right reason. Deduplicate by underlying protection or cause. Start the next round with surviving defects, unobserved boundaries or newly exposed assumptions. Stop when the agreed scope is supported, further attempts repeat evidence, or replay, review or budget runs out.

## Did the agent produce the intended state?

**Commonware's StateLens is a draft against a research branch.** Its target-state agent writes setup within a restricted module. A controller inspects edits, builds the case, controls replay, checks stage witnesses and hands control back to the existing runner for judgment. Repair attempts receive progress evidence. A later edit can invalidate an earlier audit.

For a controllable history, have the controller withhold one earlier event in a matched run. Require evidence of the preceding stages in the control and that the target still holds at the ordinary handoff. If both reach the state, the proposed cause is unproven. If the control never reached the prerequisite, the comparison is inconclusive. The prototype has a narrow exception when there is no earlier controllable event and stronger witness requirements hold. Missing output and partial histories cannot earn full coverage.

**Execution capacity.** Commonware's merged storage test reused prepared state across 358 interruption attempts. For a swarm, share expensive preparation only if each explorer gets an independent copy and a repeatable starting point. This optimization gives no evidence of StateLens deployment or swarm speedup.

https://github.com/commonwarexyz/monorepo/pull/4997

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L7430-L7635

See `research/2026-12-14-commonware.md` §§2–4 for the merged test, control logic and a separate false alarm. In PR 6237 on the research branch, the checker waited for a delivery that could already have happened. Withholding a genuinely owed delivery showed the corrected checker could still detect a stall.

https://github.com/commonwarexyz/monorepo/pull/6237

## Would the protection reject the wrong behavior?

**TempoLang's bugrev** turns old mistakes into repeatable challenges. Its catalog groups defects by cause and names a worker for classes still missing a rule. For example, the records worker owns stale reads. A class marked “enforced” needs at least one real historical defect rejected at compile time. That leaves room for other instances to escape. The catalog separately identifies test-only and planted-only evidence. The reviewed tree's 320 mutation descriptions include overlapping cases.

- Establish the normal result, reinstate the specific error in isolation and demand its expected rejection at the relevant boundary. Restore the original and recheck. In one sampled run a compiler budget error prevented an intended root mismatch. That is missing evidence for the property.
- If a mutation survives, distinguish an unreached path, invisible effect, weak rule, equivalent change or a different protection intercepting it. Give the next worker that question. Withholding an event probes the **setup**. Injecting the wrong behavior probes the **detector**.
- Check the campaign itself. TempoLang records selected cases before dispatch, demands one named verdict per case and clears inherited sharding for the inner check. A lost worker or omitted test could otherwise mimic successful coverage.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L47-L67

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/run.sh#L283-L300

## Keep generating useful work

TempoLang gives each line of work its own measurement file and ratchet, a limit that future contributions must preserve. The non-blocking push workflow runs the mutation cases across six shards. A separate nightly execution workflow can open a failure issue. These are sources of assignments. The evidence stops short of automatic dispatch and resolution by agents.

**Synthesis.** Give the class owner the surviving example and the specific protection that should catch it. Ask a different worker to find another occurrence the new rule still misses. Tighten the recorded limit only after a confirmed improvement. If the check itself failed, restore trustworthy verdicts before distributing product fixes. See `research/2026-12-14-git-history.md` §2 for the sampled failures and issue.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L30-L49

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/light-gate.yml#L80-L103

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/.github/workflows/xe-nightly.yml#L41-L59

**Separate agent experiment.** Antithesis reports 19 injections across 46 runs, falsifying 11 of 13 inferred properties on deliberately defective variants. Two remained unresolved. This supports the feedback loop. It supplies no comparison of parallel versus solo investigators.

https://antithesis.com/blog/2026/mutation-testing/
