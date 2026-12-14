# Parallel investigation and review

Choose this when **learning** can be split even if editing cannot. Multiple agents examine different evidence or independently try to disprove a consequential claim. One lead adjudicates. When every agent needs the previous probe's answer, keep one investigator.

## Dispatch one pass

A synthesis from Centaur's batch primitive, controlled planning experiments and the historical exercises.

1. **Define what could change the decision.** For a black-box reference, split probes by independently observable behavior. For a disputed result, one reader can derive the obligation from the contract, another reconstruct the observed execution and another challenge the evaluator. Omit roles that cannot reveal distinct evidence.
2. **Give each reader its own session and the same pinned scope.** For an independent judgment, withhold the other readers' conclusions and the proposed answer until the first reports arrive. For complementary probes, share confirmed inputs and coverage boundaries immediately to avoid duplicate work. A separate session can still see shared files. Keep writes with one owner.
3. **Require a witness.** Return the claim, exact source or observation, strongest counterexample, what remains unknown and what would distinguish competing explanations. The lead checks the decisive evidence, groups duplicates by cause and preserves dissent. A vote cannot repair missing evidence.
4. **Account for every assignment.** Keep usable results if another worker fails. Retry only the missing question if it matters and budget remains. When two answers conflict, send one narrow discriminating probe. When intent is the only unknown, return that decision to its owner. Stop at an actionable answer, a named blocker or the review limit.

A useful pass can end with one writer implementing the result. Switch to parallel implementation only if the findings establish independently checkable changes. If the missing evidence is whether an agent-created history actually reached its target, use `methods/adversarial-verification.md`.

## What supports this division?

**Measured planning.** In a controlled ProgramBench study, workers could discover behavior by probing an executable before the lead wrote code. With homogeneous GPT-5.6 Sol teams, directing delegation to planning matched the reward of allowing delegation across all stages at about half the cost. That comparison is between team configurations. In a separate team-size sweep, planning kept benefiting from additional probes while implementation and verification plateaued beyond four workers. Direct messaging brought no clear reward gain there. Hidden behavior gave investigators fresh information to collect. A fixed worker count or a general ban on messaging would exceed the evidence.

https://arxiv.org/html/2610.17471v1 (sections 3, 5, 7 and 8)

**Implemented review.** Centaur's `ctx.run_agents` names separate sessions, limits concurrent execution and returns an ordered outcome per request even on partial failure. The example assigns different review questions. The limits are runtime settings, with no evidence here that more reviewers improve quality. See `research/2026-12-14-git-history.md` §7 for the corresponding Rust implementation.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/extend/workflows.mdx#L133-L172
