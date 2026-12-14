# Operating a swarm

Use these controls across methods when an assignment outlives a session, workers share resources or a lead has to decide whether to keep delegating. The recommendations are synthesis. The examples identify what upstream actually implemented or measured.

## Give out work that can come back

A lead can assign a few questions directly. Give each session the shared objective and exact base, the decision it owns, permitted inputs and writes, dependencies, who will judge the result, a time or spend limit and the evidence to return. Ask for the result, artifact or witness, deviations, failed attempts, remaining uncertainty and the next blocked decision. Keep large logs accessible by reference. Cursor's workers return a single handoff to the requesting planner. Goempo's agents also talked directly to owners of needed interfaces. Pick the path that reaches the decision owner.

https://cursor.com/blog/self-driving-codebases

https://github.com/gakonst/goempo/blob/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794/docs/HOW-IT-WAS-BUILT.md

## Claims, interruptions and recovery

When workers pull from a changing pool, separate **who may work** from **what passed**.

1. Make only dependency-ready assignments claimable. Nanocode's `nc-board run` claims before launching inference, renews at one-third intervals and stops the child on renewal failure. It checks ownership again before closing. A hard-killed launcher can leave work waiting for lease expiry.
2. Choose completion semantics deliberately. The default launcher treats exit zero as done. The published agent example releases unresolved work on exit. Set bounded attempts and backoff for transient failures. A finished investigation with a rejected candidate is a legitimate result. Releasing it for endless retries hides that result.
3. Persist the claim, attempted revision, job identity and output location outside the conversation. On takeover, check whether execution survived, reconcile partial effects and retrieve results before retrying. If the outcome is uncertain, report it and pause dependent actions. Reject stale submissions from a former owner. Goempo's background replays survived a loss of agents. Nanocode explicitly warns against silently replaying dispatched work.
4. Allocate model sessions, builds, scarce evaluation slots and reviewer time separately. Stop starting workers when results pile up unchecked. A lease on a task does not protect shared files. Nanocode's history includes a reverted stale overwrite, with the actor unproven.

Board behavior, incident diffs and resource controls are in `research/2026-12-14-git-history.md` §3. This is a mechanism available in Nanocode. Use of that board by the other teams is unverified.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/SKILL.md#L22-L64

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L17

## Protect the decision

Keep the required cases, answer source, verdict logic, thresholds and evidence collection under independent control. A separate agent sharing the writer's editable evaluator gives weak protection. Read the actual verdict for each expected result. A missing result stays visible even when the launcher succeeds. If the evaluator is wrong, suspend selection, review the change separately, rerun the old candidate or known failure under the new rule, then compare afresh.

Nanocode's benchmark policy counts failed attempts and requires separate review of scoring changes. TempoLang had to fix a runner that silently lost expected results. These precedents matter when the same swarm can propose both code and a more permissive definition of success.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L41-L49

https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117

## Is the swarm helping?

**Compare against a capable single agent.** Give fresh sessions comparable tasks, the same evidence, tools, evaluator and acceptance authority. Try the strongest cheap intervention, such as asking one agent to probe the reference first. Compare at a fixed total spend and, separately, at a fixed deadline. Charge planning, workers, failed attempts, waiting, confirmation and integration to the swarm. Record actual models and harness revisions. Keep incomplete attempts visible and compare the same assigned cases.

Count distinct accepted outcomes, missed obligations and later reversals. Report time to a defensible result, total spend and reviewer minutes alongside them. If nothing qualified, report the spend and zero wins. Distinguish a faster submission from a faster accepted result. Expand only if another independent contribution can be judged and the gain matters under the binding constraint. Reduce or stop for duplication, contention, stalled acceptance, exhausted capacity or a broken judge.

- **Nanocode, December 4, preliminary.** On 49 common Terminal-Bench CPU tasks with GPT-6.2 Sol at max effort, disabling subagents scored 66.2% versus 64.1% stock. Reported arm costs per pass were $1.73 versus $3.18. The disabled arm had 181 of 260 trials. The article distinguishes common-task scores from differently sized runs. Avoid projecting a fixed saving.
  https://nanocode.xyz/experiments/measuring-the-harness
- **Repository construction.** On NL2Repo and ProgramBench, the small average gains in the entrypoint hid larger gains on hard cases. With GPT-5.6 Sol, prompting a solo agent to probe the reference recovered much of the advantage. Fresh sessions also improved early progress in extended runs. This makes context renewal a useful control for the effect of parallelism.
  https://arxiv.org/abs/2611.33893
- **Misleading scale.** Commonware's four nearly simultaneous PRs formed a dependency chain. Sixteen PR descriptions shared one session reference. Neither PR count nor co-author trailers measure parallel agents. See `research/2026-12-14-commonware.md` under “Assistant use, parallel work and organizational practice” and its linked Git evidence.
