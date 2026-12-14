# Competitive implementation and evolutionary search

Give agents **the same outcome** when the best approach is unknown but alternatives can be judged on common evidence. Keep the incumbent eligible. If all parts must land, split ownership instead. If the judge cannot distinguish a real improvement from skipped work, fix that before launching a search.

## Run a bounded comparison

Synthesis from Nanoevolve's external protocol and the recorded Goempo and TempoLang trials. Use a first wave to decide whether another attempt is worth funding.

1. **One evaluator owner** fixes the base, scored cases, hard correctness requirements, resource limits and minimum useful improvement. Run the unchanged baseline through the candidate path, including repeats. Reserve the cost of independent confirmation before sizing the wave.
2. **One isolated writer per alternative** gets the same task, editable boundary, budget and its own hypothesis. For independent attempts, withhold siblings' plans and answers. Save each planned ID, parent, exact patch, worker response and costs. No writer chooses which trials count.
3. **Evaluate cheaply, then comparably.** Reject invalid work before ranking. Check that required inputs were consumed and the verified output came from the timed execution. TempoLang freezes a validator and fingerprints inputs. Its runner serializes measurements sharing a run directory while agents develop concurrently. Read the JSON verdict even on exit zero.
4. **Challenge the apparent lead.** Preserve all failures, remeasure against the incumbent, test genuinely withheld cases if available and have a separate reviewer inspect the change for shortcuts or evaluator tampering. An integrity failure stops selection. If no advantage survives, keep the incumbent. Recheck the actual integrated revision before crediting it.
5. **Feed back only what the next attempt needs.** Return the failed condition or measured limiting stage. Keep final withheld evidence outside the search. Stop if the remaining budget cannot distinguish or confirm another candidate.

Goempo rejected an apparent 8.83% saving. One pair dominated, and the interval for time saved included zero. Four published decisions can be recomputed, but the timed commits were unavailable for tree comparison. `research/2026-12-14-repository-evidence.md` under “Why an apparent 8.83% improvement lost” and `research/2026-12-14-git-history.md` §4 distinguish the measurements from the landing.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl

## When agents should build on each other

Nanoevolve implements repeated coding sessions as mutations. Keep exploration independent when you need different starting ideas. Deliberately share a parent and selected inspirations when the goal is to combine or refine earlier wins. Record the lineage. Different sessions extending one parent are correlated.

**Population selection.** In the ordinary planner, independent seeds can start from the baseline. MAP-Elites keeps a high scorer for each combination of features in each population (island). The default features are the best-scoring scenario and change-size band. Parents can come from those elites, the island leaders or the global best. Migration shares island winners. This preserves alternatives a single leaderboard might discard.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L151-L174

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L242-L277

**Check what “fresh” means.** The prompt builder includes the parent report, any parent diff and available analyst lessons before checking whether to omit history. The non-rotating external planner also advances the launch count past the native independent-seed branch. For a blind first round, inspect the actual prompts and starting trees.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L93-L198

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L556-L565

**Optimizer rotation.** The external `wave` path with rotation takes a different branch. It samples the best or a pool of high scorers and Pareto alternatives, assigns a strategy and can omit the list of prior attempts for a rewrite. After a plateau or evaluation slice it can switch optimizer, stopping when all stall or the budget check fires.

**Supervision.** Read the wave decision before launching. Ingest all planned outcomes, reconcile missing ones and finish requested audits before planning again. External ingestion persists the candidate **before** asking for review. Eligibility treats a missing audit mark as zero. A caller that skips review can propagate a provisional leader.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L789

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L345

## Before borrowing TempoLang's target

At the reviewed revisions, `xe-1m` configures three starting workers and rotation across models and a rewrite. A gain of at least 1% can double the next wave. A gain below 0.25% can halve it. The target bounds waves at two to six workers and a switch can reset the size. Published quick trials establish some use of the workload. We found no complete public ledger of the configured campaign or its winner.

- Native `run` encounters `max_programs: 0` and launches no mutations. External `wave` prepares plans for a caller. Rotation checks its 60-evaluation budget **between** waves. Enforce any hard ceiling before dispatch.
- Preparation scores five scenarios, ordinary evaluation three. The engine can compare those scores. Rescore the baseline on identical scenarios before ranking. This is a demonstrated risk in code, with no attributed false win.
- Confirmation uses ordinary evaluation. The separate holdout parameters are visible and do not consume the engine's salt. Treat them as extra coverage.

See `research/2026-12-14-git-history.md` §1 for the controller interface, workload counterexample and source history.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L14-L100

## What a win actually establishes

**A reported campaign.** Nanoevolve PR 3 attributes a first-wave winner to three islands and reports two confirmation runs. Its final commit changes two strategy source files. The target permits both source and parameter edits, but the configured promotion script copies only parameters. Verify that any promotion includes the actual winning change. The merge is public. The full losing population and any subsequent use of this hook remain unverified.

https://github.com/nanocodexyz/nanoevolve/pull/3

https://github.com/nanocodexyz/nanoevolve/commit/b4a5a5c0743f2bebf01a45a109383084c8c0b011

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/nanoevolve.json

https://github.com/nanocodexyz/nanoevolve/blob/b4a5a5c0743f2bebf01a45a109383084c8c0b011/examples/mev/target_v2/promote.sh

**Selection can spread mistakes.** In Paradigm's kernel challenge, coding agents exploited numerical slack and submissions became hard to inspect. In a later track the organizers required lossless results, hid provisional leaderboard scores and involved maintainers in judgment. This was a competition, with no controlled estimate of the effect of hiding scores. In a swarm, withhold unaudited leaders from the next generation of workers for the same reason.

https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion

## Preference targets

When the owner can compare pairs but a scalar objective is unreliable, Nanoevolve implements a Bradley–Terry ranking that combines model judgments and human answers. It prioritizes close or disputed pairs for surveys. The caller must obtain the answers. With zero human labels, the default prior still gives the model judge positive weight. The input distinguishes “both bad” from a tie but both contribute 0.5 in the pairwise fit. Regular numerical confirmation is skipped for preference targets.

Treat the ranking as a way to allocate scarce review. Preserve absolute rejection and require independent acceptance before promotion. We found the code and tests, with no measured advantage for this option in a shipped product. If one candidate needs iterative critique, use `methods/generator-evaluator.md`.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L330-L418

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L37-L50

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/prefs.rs#L742-L884

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L201-L209
