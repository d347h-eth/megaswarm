# What changed the division of work?

December 17, 2026 · Evidence for [reorganizing a running swarm](../coordination.md#when-should-the-lead-reorganize-the-swarm).

We checked work records and Git history from Goempo and TempoLang alongside engineering reports from Cursor and OpenAI. Anthropic's lab experiment illustrates one way to divide authority. We did not rerun the campaigns. The guide's recommendations are our synthesis.

## How many repairs do the findings justify?

**Same symptom, different repairs.** Goempo's replay worker [sent a missing operation to the package owner](2026-12-16-agent-communication.md#when-can-a-worker-go-directly-to-a-peer). To see beyond the first failure, the team [substituted reference state during diagnostic runs](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L81-L87). One survey found 40 blocks with the same discrepancy of 100 gas. That suggested where to route the findings. It left the number of fixes open.

We checked the [progress record](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.md#L123-L152) against the commit ancestry. The [first fix](https://github.com/gakonst/goempo/commit/1d59deb1063e462917336a5cfc27460438ddaaa2) changed a validator operation. The team reports that build `04c516f` agreed through block 10,129,393. Its next mismatch needed a [different edit](https://github.com/gakonst/goempo/commit/c20e89f73e66bc3c3c7e69d5b20f195366992b6c) in rewards. The later record reports replay past both failures without substituting reference state, using successive binaries. It does not establish a clean run of one final binary.

**Shared observation error.** TempoLang [traced a disagreement to the comparison driver](https://github.com/tempoxyz/tempolang/commit/59b27e36c200ab8c15b54a858e855b5e67fb8bd3) after reverting part of a change. Both sides read stale values. If investigators all relied on one observer, give a verifier another way to see the effect before sending their findings to several writers.

## When can competitors start building together?

**One decision can settle before the system is ready.** TempoLang [specified a common output and a criterion for choosing an execution design](2026-12-16-competing-architectures.md#what-can-the-prototype-decide). Work on receipts could proceed under either choice. Its [decision record](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/xe_shard_exec.md#L303-L347) names owners for the interface, state roots and finalization. The alternative remained available for a different workload. The records establish work assignments and design scope. They do not identify the individual agents who changed roles.

In a separate comparison, the team [chose one pipeline to maintain](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/engine/disk3.md#L988-L1024) and left it disabled. The [later review](2026-12-16-campaign-leadership.md#did-the-new-conditions-change-the-decision) explains the limits on its measurements. Give the remaining verification work an owner even after competing development stops.

## Which decisions stay central?

**Separate assignment, design and acceptance.** Goempo's [package owners](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L53-L75) requested interface changes directly while the lead reassigned work and published the result. Cursor [removed a universal integration step](https://cursor.com/blog/self-driving-codebases) when it delayed unrelated changes. Its [later engineering report](https://cursor.com/blog/agent-swarm-model-economics) describes keeping shared design decisions with planners and bringing in a neutral agent on conflicts. These teams placed authority differently. Neither report establishes a staffing threshold.

**Frontier-lab experiment.** In [Anthropic's Lean run](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) the lead let free helpers claim work across groups. When one dependency dominated, the lead concentrated workers there while helpers continued subdividing it. Central priority and local assignment coexisted. This was a proof exercise with mechanical checking and a [budget extension](2026-12-17-planner-verification.md#when-should-the-lead-reopen-the-split).

## Should writers share more code or less?

**One file attracted unrelated changes.** [Cursor's engineering report](https://cursor.com/blog/agent-swarm-model-economics) distinguishes conflicting design decisions from repeated edits to an overgrown file. For the latter, workers flagged the file, the harness blocked new commits and an outside agent split it. Cursor changed several parts of the harness together. The reported reduction in conflicts cannot isolate the effect of splitting files.

**Three paths implemented one rule.** [TempoLang's architecture group](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L75-L96) recorded separate owners for duplicate receipt generation and a defect in the data passed to all three paths.

1. The team [fixed the upstream defect](https://github.com/tempoxyz/tempolang/commit/6abe7071cb18c70e491f9cf2f75be5f1632ebb8b) and [consolidated the encoders](https://github.com/tempoxyz/tempolang/commit/246c4347401f236b36c6048b0139e1950d281947). Comparing the callers alone could miss a wrong value supplied to all three.
2. A [shared input check](https://github.com/tempoxyz/tempolang/commit/7703172f63cb9846c1eadeab621982d9d211f376) followed. The team [updated the model checker](https://github.com/tempoxyz/tempolang/commit/f465c9523f22f18356281f7a00920c4e2fdc5e08) and [checked the value against the original bytes](https://github.com/tempoxyz/tempolang/commit/73be5c74692ebd0369a1100b6e736256d0cd90e8). The last commit reports detecting faults planted at two different stages.

We verified that order in Git. Individual session timing remains unknown. The [comparison of the version that landed](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/REAL_STATE.md#L1546-L1556) was interrupted, leaving its performance cost open.

**What should recur?** [OpenAI's Codex team](https://openai.com/index/harness-engineering/) assigned background agents to find violations of explicit rules and propose targeted changes. TempoLang let owners dispute review findings. The team [rejected a polling diagnosis and retired three unused or losing paths](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/EXEC_ENGINE.md#L77-L92). The [removal commit](https://github.com/tempoxyz/tempolang/commit/7692112ec4cb7657004a0858682f72cf0aa95d5f) kept two related features. Our synthesis is to repeat checks for demonstrated violations while letting owners challenge recommendations that would change a shared design.

## Recover the team or replace the assignments?

**Same milestone, interrupted workers.** A [server restart](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L60-L75) dropped Goempo agents while background replays survived. The team restarted workers against the existing milestones.

**Different milestone, different assignments.** Goempo's [earlier plan](https://github.com/gakonst/goempo/blob/1d59deb1063e462917336a5cfc27460438ddaaa2/GOAL.md#L10-L16) already required operation alongside reference validators. Simulation alone could not establish that. The [six-agent phase](https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md#L184-L218) assigned separate owners to the missing components, integration and the private network. The team reports that increasing Goempo's share of validators exposed a failure that the reference validators' votes had masked. The new assignments made a stronger check possible.

**A bad premise can have a narrower reach.** When TempoLang [withdrew results from faulty builds](2026-12-16-campaign-invalidation.md#what-tempolang-withdrew), it retained useful edits and reassigned verification. A replacement lead could use [the earlier handoff](2026-12-16-campaign-leadership.md#what-reached-the-next-swarm) to find prior work, then check what still runs. We found no field comparison establishing when replacing an entire swarm beats rebuilding just the affected assignments.
