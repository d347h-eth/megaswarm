# What can a new swarm learn from earlier campaigns?

December 17, 2026 · Evidence for [what the next round should inherit](../coordination.md#what-should-the-next-round-inherit).

**Our synthesis.** Keep the evidence the lead needs to audit a decision. Decide separately what a new worker should see. A required behavior can survive a rewrite while the check, implementation and explanation that once supported it each need a different decision.

We inspected Git history, source, test definitions and published comparisons. We ran no upstream workloads. The interventions below are ours unless attributed.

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

## Should every worker receive the lesson?

**A condition on use.** Wang et al. collected lessons when an agent reran a failed check after an edit and it passed. In a controlled S-Code study, agents started a suggested procedure on 6 of 30 similar tasks outside its scope. Removing the applicability condition raised that count to 23. On the 48 applicable tasks, keeping the whole lesson led to 34 completed checks against 14 with a simple summary. Completion includes failures. Each setting ran once per constructed task. The study leaves the effect on task success uncertain.

**Testing other recipients.** A separate experiment used two evaluator accounts distinct from the publisher. Both improved their totals with the sorting lesson, but one went from four passes in five attempts to none on a single task. That loss blocked release. Two other lessons reached new consumers. Against a summary of the same source experience, they won 13 times and lost nine in 72 comparisons. That is four extra passes and 22 changed verdicts. The authors report p = 0.52. All roles used Sonnet 4.5. Separate accounts establish neither model diversity nor general benefit.

https://arxiv.org/html/2612.07455v1 (§§4.3, 4.6, 4.8, Figure 6, Tables 7–8, Appendices B.3 and B.7–8)

**Which version reached the worker?** The paper used research builds. We found a different mechanism in the [public October snapshot](https://github.com/sai-foundation/s-code/blob/63645d8c89cd9157403d9b026dc2a9d8577236a4/crates/storage/src/lib.rs#L8546-L8607). There, ordinary skill installation stores the reviewed instructions and refuses a changed version under the same installed ID. For a matching prompt with dependencies available, context assembly can offer that saved copy after the original file changes. A test expects disabling the skill to stop even explicit selection. Check the version offered to a new worker after withdrawing a lesson. This source trace cannot verify the paper's sharing experiment.

See `crates/storage/src/lib.rs:8658–8678` and `crates/daemon/src/lib.rs:4772–4795,17362–17420,37774–37846`.

## What should a fresh search team keep?

**The best candidate.** Tan et al. compared two continuations from the same stalled contest run. Four agents shared candidates and scores. Each agent made 30 more proposals. Fresh sessions starting from the best candidate and score gained 9.2% on average versus 1.4% with the prior sessions and search history. Reported spend per repeat was $15.32 versus $24.67. Both arms started from one AHC014 checkpoint, with three repeats each. The reset changed both history and sessions. In a separate kernel run a new approach first lost, then tied, then improved from the incumbent's 1,201 cycles to 1,136 after the writer borrowed a peer's change. The report cannot show what that writer would have done alone.

https://arxiv.org/pdf/2610.20563v1 (§§3–5, Table 3, Appendix B)

**The whole workspace.** Cai et al. started four branches from the current workspace and continued with the strongest branch. We compared the last two columns of Table 3. Clearing chat at forks gave a higher mean score than keeping it on nine of eleven tasks, with five runs per variant per task. On job scheduling, retaining chat led 10.43 to 10.33. The authors scheduled forks by budget. Neither study compared keeping the whole workspace with keeping only the incumbent under the same conditions.

https://arxiv.org/html/2610.07447v1 (§§4–5 and Appendix A)

**One reviewer's advice.** In AgentDiscover a separate agent can review earlier search sessions and change the next searcher's strategy. On transaction scheduling, the authors copied each of five runs at three points, keeping its database and workspace. After two more iterations, the branch given one extra analysis pass had the higher best score in ten of fifteen comparisons, tied twice and lost three times. The comparisons share histories and the guided arm gets additional model work. The return at equal spend remains open.

https://arxiv.org/html/2610.05334v2 (§4.2, Figure 5 and Appendices D.3, G.2–4)
