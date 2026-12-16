# Parallel investigation and review

Choose this when **learning** can be split even if editing cannot. Multiple agents examine different evidence or independently try to disprove a consequential claim. One lead adjudicates. When every agent needs the previous probe's answer, keep one investigator.

## Dispatch one pass

Synthesis from the review workflows and planning experiments below.

For a proposed redesign, [split the investigation by evidence](../research/2026-12-16-campaign-leadership.md#what-reached-the-next-swarm). One reader can check the reference system, another compare options under the project's constraints and a third trace the callers each design must serve. Have the lead reconcile conflicting assumptions before commissioning prototypes.

1. **Define what could change the decision.** For a black-box reference, split probes by independently observable behavior. For a disputed result, one reader can derive the obligation from the contract, another reconstruct the observed execution and another challenge the evaluator. Omit roles that cannot reveal distinct evidence.
2. **Give each reader its own session and the same pinned scope.** [Choose what readers can see](../coordination.md#what-each-agent-sees) according to whether they should discover an answer independently or cover different inputs together. Keep writes with one owner.
3. **Require a witness.** Return the claim, exact source or observation, strongest counterexample, what remains unknown and what would distinguish competing explanations. The lead checks the decisive evidence, groups duplicates by cause and preserves dissent. A vote cannot repair missing evidence.
4. **Account for every assignment.** Keep usable results if another worker fails. [Recover a missing answer](../operation.md#claims-interruptions-and-recovery) if it matters and budget remains. When two answers conflict, send one narrow discriminating probe. When intent is the only unknown, return that decision to its owner. Stop at an actionable answer, a named blocker or the review limit.

A useful pass can end with one writer implementing the result. [Split implementation](parallel-implementation.md#run-a-wave) only if the findings establish independently checkable changes. If the missing evidence is whether an agent-created history actually reached its target, [verify the handoff](adversarial-verification.md#did-the-agent-produce-the-intended-state).

## Discovery and validation need different context

**Discovery.** Bun's reviewers saw the proposed change without the implementer's reasoning and looked for discrepancies against shared rules. The author checked the reviewers' work and sampled the code directly.

**Validation.** Once a reviewer names a defect, give a fresh reader that precise claim to challenge. Anthropic's public plugin instructs four reviewers to work in parallel, two on instruction compliance and two on bugs. Step 5 specifically requests validation of the bug reviewers' findings before filtering.

https://github.com/anthropics/claude-plugins-official/blob/5d3e5a8b03bcf2b1bcac9e814d85779788f2871a/plugins/code-review/commands/code-review.md#L28-L59

**Hosted review.** Anthropic's March 2026 report describes varying the team size with the change, verifying and ranking findings, and leaving approval to humans. The share of its own PRs with substantive comments rose from 16% to 54% after adoption. This measures comment coverage. The report establishes neither a fixed four-agent topology nor a causal reduction in defects.

https://claude.com/resources/articles/code-review

**Check the actual handoff.** Bun attributes a reviewer catch in `parse_color_mix` to the subject of `90111846`. The diff changes six other files. The relevant change is in `b6024405`, two commits earlier under a different subject. The source corroborates the repair. The account supplies the reviewer attribution. Where agents commit concurrently, ask for the actual changed lines and tested tree before crediting a worker.

https://bun.com/blog/bun-in-rust (adversarial review examples)

https://github.com/oven-sh/bun/commit/90111846a14c6b4b31e77dba0753466e4bedb776

https://github.com/oven-sh/bun/commit/b60244054391f2a61a41ef043f5b04c534cc749c

## What supports this division?

**Measured planning.** In a ProgramBench study, workers could probe an executable before the lead wrote code. With GPT-5.6 Sol in both roles, delegating only planning yielded similar mean reward to allowing delegation at all stages at about half the cost. Both configurations used teams.

The size experiment paired a Sol lead with 2, 4, 8 or 16 Luna workers. Planning continued to benefit while implementation and verification plateaued beyond four workers. A separate messaging experiment found no clear reward gain from adding direct messages. These results give a reason to try parallel discovery when the reference hides important behavior. They establish no general worker limit or rule against communication.

https://arxiv.org/html/2610.17471v1 (sections 3, 5, 7 and 8, appendix C)

**Implemented review.** Centaur's `ctx.run_agents` names separate sessions, limits concurrent execution and returns an ordered outcome per request even on partial failure. The example assigns different review questions. The limits are runtime settings, with no evidence here that more reviewers improve quality. See `research/2026-12-14-git-history.md` §7 for the corresponding Rust implementation.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/extend/workflows.mdx#L133-L172
