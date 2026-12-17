# What can a new swarm learn from earlier campaigns?

December 17, 2026 · Evidence for [what the next round should inherit](../coordination.md#what-should-the-next-round-inherit).

**Our synthesis.** Keep the evidence the lead needs to audit a decision. Decide separately what a new worker should see. A required behavior can survive a rewrite while the check, implementation and explanation that once supported it each need a different decision.

We inspected engineering reports, Git history, source and test definitions. We ran no upstream code. The interventions below are ours unless attributed.

## Who challenges an inherited design?

**OpenAI's account.** Codex copied existing patterns, including ones the team wanted to remove. The engineers went from spending Fridays on cleanup to recording rules and assigning background agents to find deviations and propose repairs. They also assigned an agent to find documentation at odds with the code. They describe enforcing dependency directions and feeding review lessons back through lint diagnostics. The account leaves the long-term effect on architecture open.

https://openai.com/index/harness-engineering/ (repository knowledge, Enforcing architecture and taste, Entropy and garbage collection)

**Who checks the rule itself?** TempoLang's [architecture group](2026-12-16-architecture-discovery.md#which-review-findings-deserve-a-writer) asked the groups responsible for each finding to verify it and contest mistaken conclusions. Before spreading an inherited design to new writers, give a fresh reader the required behavior and ask which current caller would fail without the old mechanism. Ask its owner for the strongest remaining exception. If only a narrower case survives, narrow the rule and retest that case before releasing dependent work.

## Can a historical check still protect the next campaign?

**The same test lost the schedule that exposed the bug.** TempoLang recorded a defect found before landing. A stale entry could cause storage to reclaim a page while a reader still needed it. The team [added a test](https://github.com/tempoxyz/tempolang/commit/326f1c2353c505283dcdcb33fa0414ad62b83a8b) that planted the defect. A [later change](https://github.com/tempoxyz/tempolang/commit/9a2400b73dc27a1e3106090d30e9056cdb24e8b4) restarted readers when tree depth changed. The regression file has the same Git object ID in both revisions.

After the change, the test missed the planted defect. The team [bisected the history](https://github.com/tempoxyz/tempolang/commit/dc22a16f9d36dfb11526110ac6724a11a6185bfc). Restarting the storage workers renewed their claims before they could read the reclaimed page. A variant preserving long-lived readers reportedly exposed the planted defect on seeds 1 and 3 with one, two and four storage workers.

**Our source check.** At the [reviewed revision](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/tests/bugrev/v2_retired_reopen.rev#L1-L20), the test requests one seed. After the edit applies, a failing command and output matching `v2g FAIL file r3 R=2 seed 1` suffice. Four variants can print that prefix. Only one preserves the intended long-lived reader. Have the verifier confirm the variant and the checksum failure before crediting the check. We found no record of an unrelated failure earning credit.

See `tests/bugrev/run.sh:161–184`, `tests/store/v2g.sh:38–70,87–88,161–162` and `src-tl/store/drivers/v2g_dst.tl:739–748,883–891`. Substitute worker count 2 and seed 1 in the labels on lines 59, 60, 65 and 70 of `v2g.sh`.

**What if the implementation is gone?** One storage workstream [added five regression tests](https://github.com/tempoxyz/tempolang/commit/e4bdaf9152353962dff5081e308a55acfca34903) and the project [retired all five](https://github.com/tempoxyz/tempolang/commit/ffafbadba3ff1fa7b5272b96cc72f3255f9b12f6) when builds stopped using that path. A [subsequent change](https://github.com/tempoxyz/tempolang/commit/bf91db5bfcf7f151c159319cc97e62071abfb37a) restored two as checks on models reconstructed from Git. We matched the added and deleted case names against the [retired records](https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/BUGS.md#L427-L443) and `tests/conc/cases:414–428`. Keep those models as examples of failures to seek. Have a verifier test the replacement separately. We could trace changes to shared checks but could not identify individual agent assignments.
