# Parallel investigation and review

Choose this when **learning** can be split even if editing cannot. Multiple agents examine different evidence or independently try to disprove a consequential claim. One lead adjudicates. When every agent needs the previous probe's answer, keep one investigator.

## Dispatch one pass

Synthesis from the review workflows and planning experiments below.

1. **Define what could change the decision.** For a black-box reference, split probes by independently observable behavior. For a disputed result, one reader can derive the obligation from the contract, another reconstruct the observed execution and another challenge the evaluator. Omit roles that cannot reveal distinct evidence.
2. **Give each reader its own session and the same pinned scope.** For an independent judgment, withhold the other readers' conclusions and the proposed answer until the first reports arrive. For complementary probes, share confirmed inputs and coverage boundaries immediately to avoid duplicate work. A separate session can still see shared files. Keep writes with one owner.
3. **Require a witness.** Return the claim, exact source or observation, strongest counterexample, what remains unknown and what would distinguish competing explanations. The lead checks the decisive evidence, groups duplicates by cause and preserves dissent. A vote cannot repair missing evidence.
4. **Account for every assignment.** Keep usable results if another worker fails. Retry only the missing question if it matters and budget remains. When two answers conflict, send one narrow discriminating probe. When intent is the only unknown, return that decision to its owner. Stop at an actionable answer, a named blocker or the review limit.

A useful pass can end with one writer implementing the result. Switch to parallel implementation only if the findings establish independently checkable changes. If the missing evidence is whether an agent-created history actually reached its target, use `methods/adversarial-verification.md`.

## Discovery and validation need different context

**Discovery.** Bun's reviewers saw the proposed change without the implementer's reasoning and looked for discrepancies against shared rules. The author checked the reviewers' work and sampled the code directly. The synthesis here is to share the obligation and original evidence, but withhold persuasive explanations until independent observations are recorded.

**Validation.** Once a reviewer names a defect, give a fresh reader that precise claim to challenge. Anthropic's public Claude plugin instructs four reviewers to search in parallel, then requests separate checks of bug findings and filters unvalidated reports. The hosted Code Review team separately reports parallel inspection, verification, severity ranking and human approval. Its March report describes an increase in PRs receiving substantive comments from 16% to 54%. That measures comment coverage. Neither the production agent count nor a causal defect reduction follows from the public prompt.

https://github.com/anthropics/claude-plugins-official/blob/5d3e5a8b03bcf2b1bcac9e814d85779788f2871a/plugins/code-review/commands/code-review.md#L28-L59

https://claude.com/resources/articles/code-review

**Check the actual handoff.** Bun attributes a reviewer catch in `parse_color_mix` to the subject of `90111846`. The diff changes six other files. The relevant change is in `b6024405`, two commits earlier under a different subject. The source corroborates the repair. The account supplies the reviewer attribution. Where agents commit concurrently, ask for the actual changed lines and tested tree before crediting a worker.

https://bun.com/blog/bun-in-rust (adversarial review examples)

https://github.com/oven-sh/bun/commit/90111846a14c6b4b31e77dba0753466e4bedb776

https://github.com/oven-sh/bun/commit/b60244054391f2a61a41ef043f5b04c534cc749c

## What supports this division?

**Measured planning.** In a controlled ProgramBench study, workers could discover behavior by probing an executable before the lead wrote code. With homogeneous GPT-5.6 Sol teams, directing delegation to planning matched the reward of allowing delegation across all stages at about half the cost. That comparison is between team configurations. In a separate team-size sweep, planning kept benefiting from additional probes while implementation and verification plateaued beyond four workers. Direct messaging brought no clear reward gain there. Hidden behavior gave investigators fresh information to collect. A fixed worker count or a general ban on messaging would exceed the evidence.

https://arxiv.org/html/2610.17471v1 (sections 3, 5, 7 and 8)

**Implemented review.** Centaur's `ctx.run_agents` names separate sessions, limits concurrent execution and returns an ordered outcome per request even on partial failure. The example assigns different review questions. The limits are runtime settings, with no evidence here that more reviewers improve quality. See `research/2026-12-14-git-history.md` §7 for the corresponding Rust implementation.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/docs/pages/extend/workflows.mdx#L133-L172
