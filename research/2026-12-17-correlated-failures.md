# Correlated failures in parallel investigation and review

December 17, 2026 · Evidence for [parallel investigation and review](../methods/parallel-investigation.md#what-could-make-every-reader-wrong).

**Our synthesis.** Ask which mistake each reader could expose even if the others made it. Two sessions can reproduce a finding while inheriting the premise in dispute. Failing the same test alone cannot establish a shared cause. Give the next reader a way to challenge that premise. We selected three contrasting runs from [Li et al.](https://arxiv.org/html/2610.10263v1) to reconstruct decisions. They cannot establish frequency. We inspected records, source and history without running the projects.

## What did both readers inherit?

**A proposed fix inside the task.** In Django task 10999 the issue suggested a particular parser edit. Both the lead and its forked reviewer saw that proposal and the existing test for `-15:30`. The lead applied the patch before receiving the review. Both mixed-sign cases recommended in the reply were already in the patch. This corroborated coverage of the proposed edit. Neither case settled how far a leading minus sign should extend.

[Lead trace](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/swebench_verified/django__django-10999/codex/parallel/agent/codex/sessions/2026/08/12/rollout-2026-08-12T21-53-02-019ff7f6-ec4c-7573-b415-a329b4ec5c78.jsonl#L88-L94) (also lines 9, 28, 37 and 138–139) and [reviewer trace](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/swebench_verified/django__django-10999/codex/parallel/agent/codex/sessions/2026/08/12/rollout-2026-08-12T21-53-10-019ff7f7-0c8e-7172-81f9-0b57ef6bda8c.jsonl#L37-L58) (also lines 2–4).

**What was knowable?** For `-15:30` the old test expected −870 seconds. After restoring and patching the tests, the [official evaluator](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/swebench_verified/django__django-10999/codex/parallel/cell/evaluation/official-run/logs/run_evaluation/formal-codex-parallel-django__django-10999/uiuc-codex-parallel/django__django-10999/test_output.txt#L323-L352) expected −930 (see also lines 179–183). The traces show the conflicting expectation only at evaluation. At dispatch, a lead could ask one reader to distinguish the two interpretations using an authoritative caller or an owner ruling. We cannot infer that an isolated reviewer would have predicted the grading rule.

**When to hide the draft.** Konstantinou, Tambon and Papadakis compared fresh test generators with and without the candidate alongside the task description. All five models detected more faults from the description alone. Detection required a test to pass on the reference and fail on the candidate. They selected faulty programs with comparatively few failing tests and excluded execution failures. This supports deriving expected results before revealing an implementation. It leaves code review and ambiguous intent open.

https://arxiv.org/html/2607.05139v1 (§§IV–VI, Figure 2)

## Who challenges the shared design?

**Inspecting compliance.** Shopify reports that two isolated reviewers apply the same architecture guidelines to each Helix checkpoint. A separate visual reviewer can reject the comparison itself if the supplied views show different states. An engineer approves by default, with an autonomous option. This account leaves the cost and unique contribution of the second reviewer open.

https://shopify.engineering/helix (gates 2–4 and autonomous operation)

**Different symptoms, shared assumption.** In a manual analysis of generated implementations, Nogueira et al. report 16 failure patterns across 34 partially correct solutions to one problem. They attribute most to relying on aggregate counts that omit spatial arrangement. They selected problems by failure similarity. This illustrates how to challenge an abstraction, without estimating how often swarms miss such defects. Ask one reader for inputs the design treats as identical but a caller must distinguish.

https://arxiv.org/html/2607.02808v1 (§IV-D, p3685)

**Challenging the observation.** In TempoLang a [decode change](https://github.com/tempoxyz/tempolang/commit/45b7866f9557d17a55ebdc439f60c95f0cc4f9fb) appeared to break three of nine comparisons. The [partial revert](https://github.com/tempoxyz/tempolang/commit/5a1664df50aa87e7457b0a62c4a98565979ab4b7) reports matching roots and a gas discrepancy. At that point a lead could ask an investigator to trace the two observations before ruling out the design.

The team [instrumented the builder](https://github.com/tempoxyz/tempolang/commit/59b27e36c200ab8c15b54a858e855b5e67fb8bd3) and reported agreement with Rust on all nine under either design. Both sides of the driver's comparison applied the same conversion twice and read stale values. The repair distinguishes the input types. A [regression test](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/hdr_inner_twice.rev#L1-L15) restores the duplicate conversion. See `src-tl/node/import.tl:533–540` and `src-tl/drivers/node_valrpc.tl:209–222,254–257`.

Even after that repair, the [isolated speed comparison](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/PERF.md#L406-L407) remained inconclusive. The [later source comment](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/node/propose.tl#L1070-L1075) still attributes the discrepancy to decoding. Give the next lead the corrected comparison and separate performance verdict. The history establishes a shared observation error. Assigning a separate challenger is our proposal.

## When should investigators exchange findings?

**Return counterexamples outside the assigned scope.** On RepoZero Color test 11 a writer reported all 740 input triples matching on two builds. The [lead](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/repozero_c2rust/color-tests-test11.cpp/kimi/parallel/agent/kimi/sessions/wd_workspace_c52ddf65534b/session_37cd7fd7-c2d6-4510-8e28-322ee21e2221/agents/main/wire.jsonl#L34-L51) assigned three readers formatting, rounding and broader generated inputs. The formatting reader passed its category but flagged two range failures. All three reported range discrepancies. Only the broader report also identified accepted input formats and a sign difference in the output.

The lead sent three failure classes back to the original writer. The writer reported no mismatches on the subsequent checks and disclosed a remaining difference for extreme inputs. Both parallel and serial [passed 40/40](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/repozero_c2rust/color-tests-test11.cpp/kimi/review.json#L6-L21). This shows how findings changed the patch. It cannot establish which checks were necessary to pass. See the lead's `wire.jsonl:58–59` and sibling logs `agent-0/wire.jsonl:82–83,191,199` and `agent-3/wire.jsonl:48`.

**Silence is ambiguous.** On RepoZero Bencoder test 4 a [probe](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/repozero_py2js/bencoder-test4.py/codex/parallel/agent/codex/sessions/2026/08/07/rollout-2026-08-07T12-36-26-019fdc39-8a91-7572-af29-e0747888b748.jsonl#L169-L183) obtained the reference answer for duplicate keys (lines 66–70). The [lead](https://github.com/schwerli/Concurrency-Failures-Trajectory-Artifact/blob/d7e7b399958616c8e8940505c0d09934c4b97cb7/repozero_py2js/bencoder-test4.py/codex/parallel/agent/codex/sessions/2026/08/07/rollout-2026-08-07T12-34-21-019fdc37-a2ee-7b63-8a7c-c7109d65a034.jsonl#L249-L295) reported matching comparisons, interrupted the probe and sent a follow-up. The child later flagged a mismatch in a progress message. Its turn was aborted. We found no returned finding in the lead log. Send a consequential witness directly before attempting a repair. The record cannot establish what a timely reply would have changed.

## Would changing models cover more failures?

**Our calculation from Di Yang's [recovery records](https://github.com/IoET-y/failure-complementarity/blob/10658ed24aa667b13e6566c934a6a1e87ba81f6f/results/data/branches.csv).** We asked whether two attempts could supply at least one solution after Devstral Small 2 and GLM-4.7-Flash both failed. The [published pilot](https://ioet-y.github.io/blog/failure-complementarity/) measured individual recoveries. These pairings are ours.

1. Select the 37 of 60 tasks in `pilot_v2` where both primary agents failed. Take the 12 recovery rows per task with `context=none`. In each replicate (original, `pilot_v2_r2`, `pilot_v2_r3`), both models tried both failed workspaces in fresh sessions without handoff notes.
2. Within a task, pair every row with every row from a later replicate. Compare the repair model (`agent`) and the model that left the starting workspace (`primary_agent`) separately. Each combination of same or different repair model and same or different starting workspace has 12 pairs per task. Count a pair if either `eval_status` equals `SOLVED`.
3. Of 444 pairs per condition, 62 qualified when both stayed the same, 62 when only the model changed, 68 when only the workspace changed and 63 when both changed. Dropping the five tasks with any included `n_attempts > 1` leaves 36, 35, 37 and 35 of 384 respectively.

Changing the model alone added one successful pairing on each of two tasks and lost one on each of two others. Twenty-two tasks had no success in any of the twelve attempts.

**Limits.** The same runs contribute repeatedly. This calculation assumes perfect selection. It cannot measure a live team's performance, explain why two repairs failed or price the verification needed to recognize a winner. The starting workspaces need not differ in a consequential way. The comparison is sensitive to exclusions. We see little basis here for funding a switch on model identity alone.

At the data revision see `configs/pilot_v2_r2.yaml:1–34`, `configs/prompts/recovery_v0.md:1–9`, `configs/budgets.yaml:1–9` and `src/failure_complementarity/runner/branch.py:277–297`. Compare [changing the next repair worker](2026-12-16-model-allocation.md#who-should-get-the-next-attempt).

## What can disappear in review?

**Voting on findings.** Kodus reports a majority filter that retained 52 of 83 true positives and 159 of 294 false positives in one evaluation. That removed 31 real findings alongside 135 false alarms. Separately, merging finder outputs lost attribution, preventing analysis of how often each finding recurred. This report gives no measure of whether the voters shared a mistaken premise.

https://kodus.io/en/ai-code-review-recall/ (“Voting traded one metric for another”)

**Letting the reviewer rewrite.** Xiang et al. required reviewers to return the final program without running it. On 116 LiveCodeBench tasks completed in all conditions, Opus 4.7 reviewing GPT-5.5 drafts turned 26 failures into passes and lost five passes. The reverse gained three and lost 13. Opus alone passed 106 versus 104 with Opus reviewing GPT drafts. The study cannot separate reviewer diversity from capability. Preserve the draft and compare any replacement before accepting the reviewer's change.

https://arxiv.org/html/2607.21656v1 (§§3–5, Tables 2 and 4)
