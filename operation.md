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
3. Persist the claim, attempted revision, job identity and output location outside the conversation. On takeover, check whether execution survived, reconcile partial effects and retrieve results before retrying. If the outcome is uncertain, report it and pause dependent actions. Keep outputs separate by attempt. At acceptance check the current claim and tested revision together.
4. Allocate model sessions, builds, scarce evaluation slots and reviewer time separately. Stop starting workers when results pile up unchecked. A lease on a task does not protect shared files. Nanocode's history includes a reverted stale overwrite, with the actor unproven.

**Expiry allows takeover.** In Nanocode's board, a lapsed claim is eligible for replacement. It can also still finish under its current ID, subject to the other checks. Once a new claim takes over, the old ID fails the holder check. This protects board completion. A detached job can still write elsewhere. Checking its actual output at acceptance is our recommendation.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/bin/nc-board/SKILL.md#L22-L64

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/board-fold/src/stage.rs#L76-L81

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/crates/core/board-fold/src/lib.rs#L629-L700

**Session recovery and job recovery differ.** Goempo's “The agents and how they coordinated” records background replays surviving a loss of agents (`research/2026-12-14-swarm-riding.md` §2.3). Nanocode keeps the model loop and journal on the controller and dispatches calls to remote machines. Its “Crash Semantics” describes an interrupted command returning an unknown outcome. Resuming the conversation cannot decide whether that command took effect. For the separate board, incident diffs and compute controls see `research/2026-12-14-git-history.md` §3. Use of this board by Goempo is unverified.

https://nanocode.xyz/experiments/hands

## Protect the decision

Keep the required cases, answer source, verdict logic, thresholds and evidence collection under independent control. A separate agent sharing the writer's editable evaluator gives weak protection. Read the actual verdict for each expected result. A missing result stays visible even when the launcher succeeds. If the evaluator is wrong, suspend selection, review the change separately, rerun the old candidate or known failure under the new rule, then compare afresh.

Nanocode's benchmark policy counts failed attempts and requires separate review of scoring changes. TempoLang had to fix a runner that silently lost expected results. These precedents matter when the same swarm can propose both code and a more permissive definition of success.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L41-L49

https://github.com/tempoxyz/tempolang/commit/056e1c9cc71c5904eb423fd118ae22a22e8c4117

## Is the swarm helping?

**Compare against a capable single agent.** Give fresh sessions comparable tasks, the same evidence, tools, evaluator and acceptance authority. Try the strongest cheap intervention, such as asking one agent to probe the reference first. Compare at a fixed total spend and, separately, at a fixed deadline. Charge planning, workers, failed attempts, waiting, confirmation and integration to the swarm. Record actual models and harness revisions. Keep incomplete attempts visible and compare the same assigned cases.

Count distinct accepted outcomes, missed obligations and later reversals. Report time to a defensible result, total spend and reviewer minutes alongside them. If nothing qualified, report the spend and zero wins. Distinguish a faster submission from a faster accepted result. Expand only if another independent contribution can be judged and the gain matters under the binding constraint. Reduce or stop for duplication, contention, stalled acceptance, exhausted capacity or a broken judge.

- **Repository construction.** On random NL2Repo and ProgramBench tasks, solo matched or led at equal spend. In 10 of 30 ProgramBench cases the sign of the gain changed on a repeat with GPT-5.6 Sol. Probing the reference recovered much of that model's advantage from delegation. On three selected hard tasks with extended budgets, fresh solo contexts helped early and teams could pull ahead late. Try repeat runs before buying more workers.
  https://arxiv.org/html/2611.33893v1 (findings 1–3)
- **Nanocode, December 4, preliminary.** On 49 common Terminal-Bench CPU tasks with GPT-6.2 Sol at max effort, disabling subagents scored 66.2% versus 64.1% stock. Reported arm costs per pass were $1.73 versus $3.18. The disabled arm had 181 of 260 trials. The later public Sol run has 200 passes, 109 failures and one error over 310 slots (recounted). It supplies no paired on/off arms to settle the earlier comparison.
  https://nanocode.xyz/experiments/measuring-the-harness
  https://github.com/nanocodexyz/nanocode-eval-results/blob/69c8a2938515cecd828bb4acededd970a3b6958d/data/nanoeval/runs/731a3429-nanocode-gpt-6.2-sol/attempts.jsonl
- **Leave time to combine results.** In Konstantopoulos's recursive harness calibration, even 30 of 31 workers returning could earn zero when the lead ran out of time. Three cases exhausted its budget. An unchanged binary was attributed to changing source trees. This was a failed long-context calibration, with no held-out coding result. Budget for the slowest necessary reply and reconciliation.
  https://github.com/gakonst/nanocodex-rlm/blob/36be57b5eeacbb57ef5c8b226043abf50f3df3a9/THREAD_NOTES.md#L336-L376
- **Misleading scale.** Commonware's four nearly simultaneous PRs formed a dependency chain. Sixteen PR descriptions shared one session reference. Neither PR count nor co-author trailers measure parallel agents. See `research/2026-12-14-commonware.md` under “Assistant use, parallel work and organizational practice” and its linked Git evidence.
