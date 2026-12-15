# Which handoffs can the lead retire?

December 15, 2026 · SW-13 · Supports [adapting a running swarm](../operation.md#spending-rises-while-accepted-progress-stalls).

**Our test.** Name the failure the split prevented. Give the smaller team a case that exposed it. A miss can disqualify the change. A pass warrants a comparison on fresh work under the same constraints.

## Could the writer also find the fault?

**AutoCodeRover, April 2024.** In `django-13933`, the retrieval agent traced an invalid choice error to `ModelChoiceField.to_python`. It passed that location, code and analysis to a second agent. The writer included the invalid value in the error message. The authors report that the patch passed the developer's tests.

https://arxiv.org/html/2404.05427v1 (sections 3 and 4.1)

**Sonar, November 14, 2025.** Haifeng Ruan explains why the AutoCodeRover team had split the work. In early trials a solo agent sometimes lost evidence or failed to write a patch. The team revisited that decision with newer models that handled longer contexts better. Sonar Foundation Agent kept the stages as instructions. One agent could now decide when to search, edit and test.

Ruan reports that the two-stage workflow solved about 58% of issues on SWE-bench Verified and the replacement solved 70% with the same model. Tool use and testing instructions changed alongside the handoff. The later 75% result also involved a prompt change. The report gives no matched spending comparison or solo replay of that Django case.

https://www.sonarsource.com/blog/introducing-sonar-foundation-agent/ (Figure 1 and the three workflow and prompt comparisons)

## Which findings disappeared?

**HoneyBook, June 1, 2026.** Yaniv Aharon reports that giving each reviewer profile its own agent caught patterns a single pass lost. Eight reviewers flagged the same accessibility bug. The team found the cost too high for routine use. It filtered rules by changed paths, bundled the profiles, varied models by role and kept three parallel reviewers plus a critic.

On the same 469-line pull request, reported cost fell from $20.79 to $2.99. The smaller group recovered ten of twelve earlier findings and added seven. The account gives no independent verdict on the two omissions or seven additions. The comparison leaves open whether the smaller group caught every blocker.

https://honeybook.engineering/we-accidentally-built-an-ai-code-reviewer-that-thinks-like-us-411f7c083629 (This is when we got greedy and The redesign)

## Does a verdict need any exploration?

**Gitar, March 10, 2026.** Explaining a suppressed review comment required tracing three agents checking duplication, content and relevance. Gitar moved to one judge, then replaced that agent with a single structured model call as volume and cost rose. This change covered message filtering within a larger review system.

A production audit found more than twice the target rate of discarded messages. An acknowledgment at the start of a detailed reply could suppress the whole reply. Gitar narrowed that rule. Our check would pair such a reply with a brief acknowledgment that really ends the conversation and verify both decisions.

https://www.sonarsource.com/blog/guardrails-for-a-multi-agent-system/ (How we built and scaled the Judge and One API call)

## What the starting evidence establishes

[Cursor](../coordination.md#recursive-planners-and-workers) dropped a central integrator while planners kept assigning workers. The Sandblaster draft removed an optimizer and canceled proposed pilots. The [recursive calibration](2026-12-15-evidence-reduction.md#when-the-records-need-judgment) missed its target. The pinned runner still offers both stock and recursive execution. None establishes that a team stopped using a swarm.

https://github.com/commonwarexyz/monorepo/blob/634fb1e2056725f79bc465ef0d922d787bd50378/sandblaster/README.md#L42-L53

https://github.com/gakonst/nanocodex-rlm/blob/36be57b5eeacbb57ef5c8b226043abf50f3df3a9/src/strategies/mod.rs#L12-L17

We checked the published accounts and pinned source without running upstream code. The three replacements above are team reports. Their results establish no general advantage for fewer agents.
