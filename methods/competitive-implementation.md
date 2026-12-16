# Competitive implementation and evolutionary search

Give agents **the same outcome** when the best approach is unknown but alternatives can be judged on common evidence. Keep the incumbent eligible. If all parts must land, split ownership instead. If the judge cannot distinguish a real improvement from skipped work, fix that before launching a search.

**When do rival designs need separate writers?** Start with [the smallest comparison that could redirect the work](../research/2026-12-16-competing-architectures.md#what-can-the-prototype-decide). Let one owner build prerequisites common to both designs. Fund separate prototypes when each has to show how its own dependencies would work.

A prototype can justify the next experiment. Before accepting a design, have the verifier trace what the real consumer receives and include the cost of delivering it. If one component must stay fixed, [test every contender with that version](../research/2026-12-16-competing-architectures.md#what-if-a-contender-needs-a-different-executor). [Reopen the choice](../research/2026-12-16-competing-architectures.md#when-should-the-lead-reopen-a-rejected-option) if a different resource starts limiting the system.

## Run a bounded comparison

**Playbook for competitive search.** This is our adaptation of Nanoevolve's external protocol and published trials. A lead can coordinate one wave manually. Continue into [evolutionary search](#when-agents-should-build-on-each-other) only if the evidence justifies another round. For human comparisons, see [preference targets](#preference-targets).

1. **Qualify the comparison.** The lead names the incumbent, minimum useful gain and total budget. An independent evaluator owns the workload, hard correctness conditions and scoring. [Challenge the evaluator](../operation.md#protect-the-decision) and repeat the unchanged incumbent through the candidate path. Stop if ordinary variation hides the desired gain or the budget cannot cover comparison and confirmation.
2. **Plan a wave.** [Reserve capacity for review and a final comparison](../infrastructure.md#can-we-fund-the-next-wave). Assign one isolated writer per distinct hypothesis. Start the first wave from the same base. Share the objective, permitted edits, public checks and time limit. Withhold sibling proposals and final cases. Record each planned ID, parent and hypothesis. Honor planner stops and inspect prompts and spend before launch. Keep automatic promotion and further planning paused through review.
3. **Account for the wave.** Each writer returns the exact patch, rationale, observations and failed attempts. Reconcile every planned ID and its cost. For a silent worker, [check for surviving jobs before retrying](../operation.md#claims-interruptions-and-recovery). Record confirmed failures. The evaluator rejects skipped work and checks that the output it verified came from the execution it scored. Compare only identical workloads. If earlier verdicts are in doubt, [suspend affected selection and trace who used them](#when-the-evidence-changes).
4. **Review before reuse.** Remeasure potential leaders against the incumbent. Give a separate reviewer the diff, observations and scoring rules to look for shortcuts. External ingestion can make a result selectable before review. Submit each requested audit and check eligibility again. Resume planning only when every attempt is accounted for and rejected or unresolved entries cannot influence selection. Discard plans derived from disqualified entries. If you cannot enforce this boundary, stop the search.
5. **Choose the next assignment.** If an approach exposed a new limiting stage, give a worker the reviewed parent and that measurement. If all workers repeated one idea, try a genuinely independent start. If distinct approaches stalled, consider a different strategy or model. Fund another wave only for a specific remaining opportunity that fits the budget, then repeat from step 2 with the selected parents.
6. **Accept or retain.** If no reviewed candidate clears the minimum gain, keep the incumbent. Otherwise integrate the finalist provisionally and verify that the evaluated patch transferred. Recheck the gain on that revision before using any reserved inputs for final confirmation. Once disclosed, those cases become known to future workers. Promote only if all required checks and the gain hold. Report the qualified revision, gain, full spend, rejections and unresolved attempts even when nobody wins.

**Where the rules come from.** TempoLang's evaluator prepares a frozen validator, fingerprints signed inputs and locks measurements sharing a run directory. Workers can develop concurrently. Its failure path can exit zero, so read the JSON verdict. The external planning and audit handoff is traced in `research/2026-12-14-git-history.md` §1.

Goempo's log rejects an apparent 8.83% saving. Recalculating from the five published pairs confirms one pair dominated and the interval for time saved included zero. All four trial decisions agree with the published numbers. The timed commits were unavailable for tree comparison at the original review. See `research/2026-12-14-repository-evidence.md` under “Why an apparent 8.83% improvement lost” and `research/2026-12-14-git-history.md` §4.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl

## When the evidence changes

**What must stop?** The lead freezes selection, promotion and assignments that depend on the disputed result. Trace the suspect judge, input, baseline or binary through wins and losses, descendants, ratings, lessons and prompts. If the scope is unclear, pause the shared search and check everything since the last trustworthy comparison.

Withdraw affected verdicts. Preserve attempts, patches and spend. Cancel obsolete plans and [account for surviving jobs](../operation.md#claims-interruptions-and-recovery) before reusing slots. A recovered patch still needs a valid verdict. Check that automatic promotion stopped and tell downstream owners which copies need review. Independent work can continue.

**What can the evaluator recover?** [Test the repair](../operation.md#protect-the-decision) against the exposed failure and a known good case.

- **Rescore** complete observations tied to the exact run if only the judge changed. A wrong baseline score can invalidate every gain while leaving individual measurements useful.
- **Rejudge affected pairs.** Keep human labels only for the same question, criteria and answers shown. Exclude late replies to obsolete surveys and refit the ranking.
- **Rerun** affected comparisons in full if observations are missing or a faulty input, simulator or binary could have changed the work done. Move promising edits onto a verified base if necessary.
- **Redesign** a task that can pass without the behavior being tested. One author can implement three matching interfaces. Testing coordination requires seeing who had to agree.

**Can agents use a parent again?** Independently confirm and review the whole candidate against the incumbent under the corrected rules. A descendant can qualify without rerunning every ancestor. Crediting its last edit requires a valid comparison with its parent. Count work guided by withdrawn lessons as an informed attempt. Use fresh workers and prompts if the comparison requires independence.

Rank only candidates with valid evidence. Rebuild [lessons for the next round](../coordination.md#what-should-the-next-round-inherit) and scheduling decisions from those results. Reopen ideas rejected for reasons that no longer hold. Inspect the next parent, starting tree, prompt and wave size. If withdrawn evidence still drives them, start a separate search from a verified base with the remaining budget.

See [what TempoLang salvaged and why a corrected Nanoevolve ranking can still double a wave](../research/2026-12-16-campaign-invalidation.md).

## When agents should build on each other

Nanoevolve models each mutation as a coding session. Decide whether the next round needs independent ideas or refinement of earlier winners before choosing parents. See “What each agent sees” in `coordination.md`. The following paths describe code at `008d6df3`. An individual campaign may use only some of them.

If a simulator can disqualify a candidate, [challenge the judge through the actual acceptance path](deterministic-simulation.md#can-the-judge-catch-the-defect) before the first comparison.

**Can a timed-out writer supply the next parent?** Decide before launch. [Script a timeout after a valid edit](../research/dst/nanoevolve.md#dst-20--simulating-the-search-controller) and inspect the next plan. Count the timeout even if the patch qualifies for reuse.

**Can later events in a recorded workload change the score?** [Interrupt replay after the output verifies](../research/dst/nanoevolve.md#dst-21--candidate-acceptance-in-the-mev-example). Block ranking if the evaluator still accepts the partial run.

**Did the candidate change a setting?** [Check which value the simulator loaded](../research/dst/nanoevolve.md#dst-22--cross-chain-simulation-in-the-hl-mev-example). Plant a defect that triggers only with the changed value. Require the evaluator to reject that variant before reusing the candidate.

**Population selection.** The native runner can start independent seeds from the baseline. MAP-Elites keeps a high scorer for each combination of features in each population (island). The default features are the best-scoring scenario and change-size band. Parents can come from those elites, the island leaders or the global best. The native loop can periodically share winners across islands.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L151-L174

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L242-L277

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L151-L178

**Check what “fresh” means.** The prompt builder includes the parent report, any parent diff and available analyst lessons before checking whether to omit history. The non-rotating external planner also advances the launch count past the native independent-seed branch. For a blind first round, inspect the actual prompts and starting trees.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L93-L198

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L556-L565

**Optimizer rotation.** With rotation enabled, the external `wave` planner selects parents across islands from the best, other high scorers and Pareto alternatives. It can switch optimizers after a plateau or an evaluation allocation is spent. It stops when all stall or the budget check fires. Island labels on plans alone tell you little about which parents the controller used.

**Who must finish the audit?** The native runner applies a requested review verdict before returning the candidate. External ingestion persists the candidate **before** asking the caller for review. Eligibility treats a missing audit mark as zero, so an otherwise passing candidate can already influence selection.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L47-L72

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L789

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L345

## Before borrowing TempoLang's target

**Configured.** TempoLang's `xe-1m` manifest at `2bf936ba` sets an initial wave of three, bounded at two to six workers. It specifies two models and a rewrite strategy. Without an optimizer switch, a gain of at least 1% can double the next wave and a gain below 0.25% can halve it. **A switch holds the current size** here. The manifest omits `restart_on_switch`, which defaults to false in Nanoevolve at `008d6df3`. Resetting to three requires opting in.

**Reported.** Two commit messages describe interleaved trials on the quick workload. We found no complete public ledger establishing which agents ran, which audits finished or what the search selected.

**Implications of the code at these revisions**

- With these settings, native `run` prepares the baseline but launches no mutations because `max_programs` is zero. External `wave` prepares plans for a caller. Rotation checks its 60-evaluation budget **between** waves. Enforce any hard ceiling before dispatch.
- Preparation scores five scenarios, ordinary evaluation three. The engine can compare those scores. Rescore the baseline on identical scenarios before ranking. This is a demonstrated risk in code, with no attributed false win.
- Confirmation uses ordinary evaluation. The separate holdout parameters are visible and do not consume the engine's salt. Treat them as extra coverage.

See `research/2026-12-14-git-history.md` §1 for the reported trials, launch condition and workload counterexample. Its reset remark describes an engine option.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/swarm.rs#L34-L49

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/swarm.rs#L132-L179

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L14-L100

## What a win actually establishes

**Can the lead combine several winners?** Treat the [assembled changes as a new candidate](parallel-implementation.md#can-two-optimizations-land-together). [Gains from separate trials](../research/2026-12-16-system-wide-optimization.md#what-did-two-accepted-changes-buy-together) can include shifts in the baseline even when the intermediate code is identical.

**A different target with a reported winner.** Nanoevolve PR 3 describes a three-island campaign, a first-wave winner and confirmation across two runs. Its merged head `b4a5a5c` changes two strategy source files. The target permits source and parameter edits, but its configured promotion script copies only parameters. The script alone could not deliver that source diff. Verify what actually transferred. The losing population and any use of the hook in this campaign remain unverified.

https://github.com/nanocodexyz/nanoevolve/pull/3

https://github.com/nanocodexyz/nanoevolve/commit/b4a5a5c0743f2bebf01a45a109383084c8c0b011

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/nanoevolve.json

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/promote.sh

**Selection can spread mistakes.** Paradigm reports agents exploiting numerical tolerances in its single-GPU kernel track. The full-model serving track required lossless results, kept its leaderboard private and involved maintainers in judging patches. Several conditions changed. The effect of hiding scores remains unknown. Our adaptation is to withhold unaudited leaders from the next generation of workers.

https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion

## Preference targets

When the owner can compare pairs but a scalar objective is unreliable, Nanoevolve implements a Bradley–Terry ranking that combines model judgments and human answers. It prioritizes close or disputed pairs for surveys. The caller must obtain the answers. With zero human labels, the default prior still gives the model judge positive weight. The input distinguishes “both bad” from a tie but both contribute 0.5 in the pairwise fit. Regular numerical confirmation is skipped for preference targets.

The code and unit tests establish the mechanism. We found no measured advantage for it in a shipped product. Use ranking to allocate scarce review. Keep an explicit veto and require independent acceptance before promotion. For iterative critique of one candidate see `methods/generator-evaluator.md`.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L330-L418

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L37-L50

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L742-L884

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L201-L209
