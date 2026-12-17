# When can an agent's proposed invariant decide acceptance?

December 16, 2026 · [Discovering work](../discovery.md#where-to-look-first) · [Assigning verification](../methods/adversarial-verification.md#turn-evidence-into-assignments)

**Our synthesis.** A report can guide exploration immediately. Before using a proposed invariant to reject work, ask one reader which participant must do what, under which assumptions and at what observable event. Give a different reader the source and ask for a legitimate history that the proposed rule would reject. If they disagree about intended behavior, keep the observation for discovery and send the distinguishing case to the owner.

We inspected pinned source, fixtures, Git changes and team reports. We ran no upstream code. Commonware's [StateLens PR 4997](2026-12-14-commonware.md#4-statelens-contains-the-clearest-agent-recipe) was a draft at review. StateLens paths start in `statelens/` at `69a9aaa`. Its controller is `scripts/statelens.py`.

## What should each reader return?

**StateLens instructions.** The controller combines a shared analyst prompt, subsystem assumptions and instructions for one source kind. It accepts several sources of that kind. When given a limit, the analyst should prioritize consequential violations. It may return zero rules. It separates the requirement from suggestions for observing it (controller lines 1846–1862, 2040–2074, 2196–2226 and `scripts/test_statelens.py:1026–1044`).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/prompts/analyst.md#L7-L32

The instructions under `prompts/` vary by source.

- **Issue or fix.** Reconstruct the triggering state, forbidden effect and expected response. Extract a rule that would catch variants elsewhere (`analyst-issue.md:9–28`).
- **Design or code comment.** Look for assumptions the argument needs. A production assertion can reveal one. Skip descriptions of mechanics alone (`analyst-design.md:3–9`, `analyst-comment.md:3–13`).
- **Specification or paper.** Preserve action guards and modeling assumptions. Flag uncertain transfer to the implementation for human review (`analyst-spec.md:3–13`, `analyst-paper.md:6–11`).
- **Prior finding.** Recheck the current code. An invalidated report needs separate support for the rule. During a campaign a finding can guide a state probe. To make it an assertion, first extract a rule for human review (`analyst-kb.md:10–28`, `instrument-beacons.md:112–113`).

**What does the controller filter?** An in-scope finding marked invalid can still reach an invariant analyst. The prompt puts the burden of corroboration on that reader. The separate scenario workflow excludes invalid findings even if marked fixed. Its fixture requires rejection if a writer cites one anyway (controller lines 1978–2037, 2264–2276, 2420–2472 and `scripts/test_statelens.py:1752–1777`).

**Who approves?** Humans own approval, yet files carry no approval status. Lint checks IDs, fields and pinned excerpts. It cannot settle meaning. An extraction can flag an error after the agent has written files. By default the next campaign takes every record in its selected registries and can continue after a lint warning (controller lines 1152–1270, 1727–1752, 2228–2263, 2292–2304, 8420–8439).

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/docs/PRD.md#L82-L91

**Our division of work.** Isolate parallel drafts. Give one owner the accepted registry. Two authors starting from the same registries would both receive the same next ID (controller lines 1764–1772). Compare statements by actor, trigger, obligation and exceptions before finalizing IDs. Reconcile contradictory assumptions on one concrete history. Merge duplicate claims while keeping their sources.

## Which claims deserve separate checks?

**Our recount.** The tracked `invariants/` registries contain 23 Simplex and 15 marshal invariants. We counted 16 labelled `comment`, 11 `spec`, ten `issue` and one `human`. All 11 `spec` entries refer to Rust source documentation. The labels alone cannot establish that a formal model was read.

**One issue can yield different obligations.** At `2e56fa856e`, the authors report that Claude and Codex each produced records from issue 2070 that passed lint. Nine entries at the reviewed pin (`INV-0002` through `INV-0010`) cite the issue or its fix. One covers discarding a repeated vote. Another covers the certificate assembled from retained votes. We cannot attribute individual entries to either agent.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/invariants/simplex/INV-0006.md#L9-L30

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/docs/SPEC.md#L49-L59

**A shared prerequisite, two assignments.** Simplex `INV-0045` forbids requesting certification too early. `INV-0047` requires requesting it by the end of the next completed dispatch pass once eligible, subject to its exceptions. The former cites protocol documentation and the latter a code comment. At `33dbd26` both relied on a broad exemption for the start of a term. The next commit narrowed that exemption without changing the voter or dispatch code. When the incoming leader votes early for its own proposal, certification of that proposal must wait until its parent is certified or finalized.

https://github.com/commonwarexyz/monorepo/commit/69a9aaa00eb42e809b51dc4acbf35709695dfad5

**What would distinguish the rules?** In one four-participant test, the proposal at view 6 with an uncertified parent at view 1 is ready at once. In a single-participant handoff, only the parent at view 5 should be ready first. The test expects its child at 6 after the parent certifies. These tests vary several conditions and stop at candidate selection. The application call comes later.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/consensus/src/simplex/actors/voter/state.rs#L7632-L7665

See also `consensus/src/simplex/actors/voter/state.rs:1831–1865,4130–4161,7128–7156` and `actor.rs:1252–1271` alongside it. Under `invariants/simplex/` see `INV-0045.md:9–14,35–51` and `INV-0047.md:9–18,39–66`.

**Our handoff.** Give the verifier the votes, leader, parent results and attempt history. Derive eligibility independently of the production readiness helper. In a handoff with no prior attempt, restored result or intervening finalization, challenge `INV-0045` with an early request and `INV-0047` with an omitted request after the parent succeeds. A correct wait followed by a timely request should pass both. Have the [scenario author reach the disputed state](../methods/adversarial-verification.md#did-the-agent-produce-the-intended-state) and the verifier observe the application call through the completed dispatch pass. We found no matching campaign trace for this pair.

## What reaches the campaign?

**Source prediction.** The controller assigns rules in batches of up to eight per registry. For a clean public checkout the default marshal campaign would generate three Simplex batches and two marshal batches. It asks agents to bind the rules to assertions and later audits those same groups. These are sequential invocations using the same agent configuration and different prompts. They establish neither session continuity nor independent approval.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/statelens.py#L8569-L8606

See controller lines 171, 450–471, 953–960, 1775–1783, 8623–8660 and `docs/SPEC.md:170`. One fixture changes a shared helper during a later batch. The test expects `READY` with earlier coverage `UNVALIDATED` (`scripts/test_statelens.py:3995–4015`). [Recheck the affected sites](2026-12-16-simulation-campaigns.md#what-should-the-next-agent-try) before trusting those verdicts.

**Reported campaigns.** A nine-rule Simplex run listed five full bindings and four partial ones. Leaked checker state between seeds caused 26 false alarms on one rule. The team reports a test that passed with one seed and failed with two. After resetting state between runs, all 242 tests passed (`docs/SPEC.md:55–59`). Before splitting a burst of alarms among repair agents, replay one case alone and after its predecessor.

A review found a supposedly complete check missing a handler that committed the action. The audit asks agents to enumerate those sites again from the original statement (`prompts/instrument-audit.md:14–33,84–91`).

In a separate October 5 run at `86eed8302c`, Claude extracted ten local QMDB invariants from findings. Two audit batches added 18 checks without changing the reported coverage statuses. Of 2,289 tests, one failed. The authors reproduced the file-descriptor failure without instrumentation.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/docs/SPEC.md#L104-L122

**Our check before reassignment.** The reviewed QMDB registry has no public rules. Without local files that campaign would add probes only. Give a replacement worker the authorized inputs, then compare the selected rules and audited revision before pooling results (`README.md:100–113`, `scripts/test_statelens.py:1101–1116,1204–1226`).

## How many assignments does a defect ledger imply?

**TempoLang's alternative.** The team maps missed defects to the group responsible for the protection. Each group is asked to update the rule and regression as work lands. At `2bf936ba` we recounted 103 rows across nine groups. The meter treats a blank or dash in the regression column as open. We found 69 open rows. We counted 44 references of the form `bugrev/NAME` or `harness/NAME` in the other 34 rows, naming only 36 distinct cases (`docs/TYPES_LEDGER.md:504–608`, `scripts/meter.d/corpus.sh:10–22`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/TYPES_LEDGER.md#L460-L480

**One owner can still owe several verdicts.** Three rows (558, 574, 575) share `harness/generic_env`. The team reports closing them with one rule about scripts inadvertently taking inputs from the host. Its regression has two controls. The first requires rejection for a named reason at a specific file. The second accepts any failing exit. Give one worker the shared rule. Have the verifier require [the intended rejection](../methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior) for each distinct effect before closing the assignments.

https://github.com/tempoxyz/tempolang/commit/cdc542581b5495e48db230a986f5a1130e5c5fb1

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/harness/guards.sh#L189-L200

These records support allocating work by rule and checking each distinct outcome separately. They leave simultaneous staffing, worker timing and any gain over one agent open.
