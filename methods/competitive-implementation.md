# Competitive implementation and evolutionary search

Give agents **the same outcome** when the best approach is unknown but alternatives can be judged on common evidence. Keep the incumbent eligible. If all parts must land, split ownership instead. If the judge cannot distinguish a real improvement from skipped work, fix that before launching a search.

## Run a bounded comparison

Synthesis from Nanoevolve's external protocol and the recorded Goempo and TempoLang trials. One wave is enough to test whether a larger search is worthwhile.

1. **One evaluator owner** fixes the base, scored cases, hard correctness requirements, resource limits and minimum useful improvement. Run the unchanged baseline through the candidate path, including repeats. Reserve the cost of independent confirmation before sizing the wave.
2. **One isolated writer per alternative** gets the same task, editable boundary, budget and its own hypothesis. For independent attempts, withhold siblings' plans and answers. Save each planned ID, parent, exact patch, worker response and costs. No writer chooses which trials count.
3. **Evaluate cheaply, then comparably.** Reject invalid work before ranking. Check that required inputs were consumed and the verified output came from the timed execution. TempoLang freezes a validator and fingerprints inputs. Its runner serializes measurements sharing a run directory while agents develop concurrently. Read the JSON verdict even on exit zero.
4. **Challenge the apparent lead.** Preserve all failures, remeasure against the incumbent, test genuinely withheld cases if available and have a separate reviewer inspect the change for shortcuts or evaluator tampering. An integrity failure stops selection. If no advantage survives, keep the incumbent. Recheck the actual integrated revision before crediting it.
5. **Feed back only what the next attempt needs.** Return the failed condition or measured limiting stage. Keep final withheld evidence outside the search. Stop if the remaining budget cannot distinguish or confirm another candidate.

Goempo rejected an apparent 8.83% saving because a single pair dominated the result. Four published decisions can be recomputed, but the timed commits were unavailable for tree comparison. `research/2026-12-14-repository-evidence.md` under “Why an apparent 8.83% improvement lost” and `research/2026-12-14-git-history.md` §4 distinguish the measurements from the landing.

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/FRONTIER.jsonl

## When agents should build on each other

Nanoevolve implements repeated coding sessions as mutations. Keep exploration independent when you need different starting ideas. Deliberately share a parent and selected inspirations when the goal is to combine or refine earlier wins. Record the lineage. Different sessions extending one parent are correlated.

- **Population selection.** In the ordinary planner, independent seeds can start from the baseline. The default MAP-Elites path retains a high scorer per feature cell on an island, by default the best-scoring scenario and change-size band. Parents can come from those elites, the island leaders or the global best. Migration shares island winners. This preserves alternatives a single leaderboard might discard.
- **Optimizer rotation.** The external `wave` path with rotation takes a different branch. It samples the best or a pool of high scorers and Pareto alternatives, assigns a strategy and can omit prior history for a rewrite. Omission still leaves the parent code. After a plateau or evaluation slice it can switch optimizer, stopping when all stall or the budget check fires. Wave size responds to gains. These are configurable mechanisms, not evidence that more workers always help.
- **Supervision.** Read the wave decision before launching. Ingest all planned outcomes, reconcile missing ones and finish requested audits before planning again. External ingestion persists the candidate **before** asking for review. Eligibility treats a missing audit mark as zero. A caller that skips review can propagate a provisional leader.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/select.rs#L71-L89

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L151-L174

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/db.rs#L242-L277

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/engine.rs#L617-L789

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/rotation.rs#L263-L345

## Before borrowing TempoLang's target

At the reviewed revisions, `xe-1m` configures three starting workers, waves of two to six and rotation across models and a rewrite. The published quick trials establish some use of the workload. No complete public ledger establishes the configured campaign or its winner.

- Native `run` encounters `max_programs: 0` and launches no mutations. External `wave` prepares plans for a caller. Rotation checks its 60-evaluation budget **between** waves. Enforce any hard ceiling before dispatch.
- Preparation scores five scenarios, ordinary evaluation three. The engine can compare those scores. Rescore the baseline on identical scenarios before ranking. This is a demonstrated risk in code, with no attributed false win.
- Confirmation uses ordinary evaluation. The separate holdout parameters are visible and do not consume the engine's salt. Treat them as extra coverage.

See `research/2026-12-14-git-history.md` §1 for the controller interface, workload counterexample and source history.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/evaluate.sh#L14-L100
