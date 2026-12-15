# Competitive implementation and evolutionary search

Give agents **the same outcome** when the best approach is unknown but alternatives can be judged on common evidence. Keep the incumbent eligible. If all parts must land, split ownership instead. If the judge cannot distinguish a real improvement from skipped work, fix that before launching a search.

## Run a bounded comparison

Synthesis from Nanoevolve's external protocol and the recorded Goempo and TempoLang trials. Use a first wave to decide whether another attempt is worth funding.

1. **One evaluator owner** fixes the base, scored cases, hard correctness requirements, resource limits and minimum useful improvement. Run the unchanged baseline through the candidate path, including repeats. Reserve the cost of independent confirmation before sizing the wave.
2. **One isolated writer per alternative** gets the same task, editable boundary, budget and its own hypothesis. For independent attempts, withhold siblings' plans and answers. Save each planned ID, parent, exact patch, worker response and costs. No writer chooses which trials count.
3. **Evaluate cheaply, then comparably.** Reject invalid work before ranking. Check that required inputs were consumed and the verified output came from the timed execution. TempoLang's evaluator prepares a frozen validator, fingerprints signed inputs and locks measurements sharing a run directory. Workers can develop concurrently. Read the JSON verdict even on exit zero.
4. **Challenge the apparent lead.** Preserve all failures, remeasure against the incumbent, test genuinely withheld cases if available and have a separate reviewer inspect the change for shortcuts or evaluator tampering. An integrity failure stops selection. If no advantage survives, keep the incumbent. Recheck the actual integrated revision before crediting it.
5. **Feed back only what the next attempt needs.** Return the failed condition or measured limiting stage. Keep final withheld evidence outside the search. Stop if the remaining budget cannot distinguish or confirm another candidate.

Goempo's log rejects an apparent 8.83% saving. Recalculating from the five published pairs confirms one pair dominated and the interval for time saved included zero. All four trial decisions agree with the published numbers. The timed commits were unavailable for tree comparison at the original review. See `research/2026-12-14-repository-evidence.md` under “Why an apparent 8.83% improvement lost” and `research/2026-12-14-git-history.md` §4.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl

## When agents should build on each other

Nanoevolve models each mutation as a coding session. Decide whether the next round needs independent ideas or refinement of earlier winners before choosing parents. See “What each agent sees” in `coordination.md`. The following paths describe code at `008d6df3`. An individual campaign may use only some of them.

**Population selection.** The native runner can start independent seeds from the baseline. MAP-Elites keeps a high scorer for each combination of features in each population (island). The default features are the best-scoring scenario and change-size band. Parents can come from those elites, the island leaders or the global best. The native loop can periodically share winners across islands.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L151-L174

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L242-L277

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/run.rs#L151-L178

**Check what “fresh” means.** The prompt builder includes the parent report, any parent diff and available analyst lessons before checking whether to omit history. The non-rotating external planner also advances the launch count past the native independent-seed branch. For a blind first round, inspect the actual prompts and starting trees.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L93-L198

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L556-L565

**Optimizer rotation.** With rotation enabled, the external `wave` planner selects parents across islands from the best, other high scorers and Pareto alternatives. It can switch optimizers after a plateau or an evaluation allocation is spent. It stops when all stall or the budget check fires. Island labels on plans alone tell you little about which parents the controller used.

**Who must finish the audit?** The native runner applies a requested review verdict before returning the candidate. External ingestion persists the candidate **before** asking the caller for review. Eligibility treats a missing audit mark as zero, so an otherwise passing candidate can already influence selection. When supervising externally, record every planned outcome and finish requested audits before planning another wave.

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
