# Competitive implementation and evolutionary search

Ask isolated writers to pursue **different ways to achieve the same outcome**. Use this approach when a verifier can compare each with the current implementation. Keep the incumbent eligible. If the changes must work together, [split ownership](parallel-implementation.md#run-a-wave). If the judge can reward skipped work, [fix the comparison first](../operation.md#protect-the-decision).

## When do rival designs need separate writers?

Ask which observation would change what the lead funds next. A fixed case can rule out a design. A [small prototype](../research/2026-12-16-competing-architectures.md#what-can-the-prototype-decide) can establish whether an expensive stage is worth pursuing. Give one owner any prerequisite both approaches need. Let work common to both proceed while the choice stays open.

Assign isolated prototypes when each design has to demonstrate a different way of meeting the same obligation. Specify what the downstream caller must receive, under which load and resource limits, and which components must stay fixed. Give each writer responsibility for the supporting changes its design requires.

**How far does the result transfer?** A prototype that times computation but skips delivery can guide investment. To choose a replacement, trace the actual output into the consumer and include delivery and conversion costs. If one component must stay fixed, [test every contender against that version](../research/2026-12-16-competing-architectures.md#what-if-a-contender-needs-a-different-executor). If only the prototype evidence is affordable, stop at the funding decision.

## Run a bounded comparison

A lead can run one wave manually. This is Megaswarm's adaptation of [Nanoevolve's selection and review paths](../research/2026-12-16-swarm-topologies.md#competing-populations) and [published trials](../research/2026-12-16-competing-architectures.md). If the target uses [pairwise preferences](#preference-targets), check what the ranking can decide.

1. **Qualify the comparison.** Name the incumbent, minimum useful gain and total budget. Decide [which implementation rules bind every candidate](parallel-implementation.md#which-rules-belong-in-every-assignment). Give an independent evaluator the workload, hard correctness conditions and scoring. [Challenge the evaluator](../operation.md#protect-the-decision). Run the unchanged incumbent through the candidate path. Stop if ordinary variation hides the desired gain or confirmation is unaffordable.
2. **Plan a wave.** [Reserve review and confirmation capacity](../infrastructure.md#can-we-fund-the-next-wave). Give each writer a distinct hypothesis on the same base, permitted edits, public checks and time limit. Withhold sibling proposals and final cases. Record planned IDs and parents. Check prompts and planned costs before launch. Honor controller stops. Pause automatic promotion and new planning until review finishes.
3. **Account for attempts.** Record the outcome and cost of every attempt. Obtain the patch, rationale and observations from each writer who produced a candidate. [Locate surviving jobs](../operation.md#claims-interruptions-and-recovery) before retrying a silent worker. Match workloads and check that the verified output came from the scored execution. Distinguish a valid loss from a missing comparison. [Suspend affected selection](#when-the-evidence-changes) if earlier verdicts are doubtful.
4. **Review before reuse.** Remeasure plausible leaders against the incumbent. Give a separate reviewer the diff, observations and rules to check for shortcuts. Submit requested audits and check eligibility again. Discard plans that used disqualified entries. Stop if unresolved or rejected entries can still influence selection.
5. **Choose the next step.** Decide [whether another wave is justified](#is-another-wave-justified) and [which results writers should inherit](#when-agents-should-build-on-each-other). When the search ends, take a qualifying finalist through [integration and confirmation](#what-a-win-actually-establishes) or keep the incumbent. Report the qualified revision, gain, total spend, rejections and unresolved attempts even if nobody wins.

## What a win actually establishes

**What transferred?** Verify that the integrated build contains [the winning changes](../research/2026-12-16-competing-architectures.md#what-did-the-winner-actually-deliver) and actually uses them. Keep the unchanged build for comparison. If the winner needs another component, confirm the combination that will run. A successful transfer of settings alone can omit the winning code.

**Do the results hold?** Check required behavior and the whole workload on that revision. Inspect [the individual comparisons behind an apparent gain](../research/2026-12-14-repository-evidence.md#why-an-apparent-883-improvement-lost). A single exceptional run can dominate the average. Use reserved inputs for final confirmation only after the result survives review. Once disclosed, they become known to future workers.

**Can the lead combine winners?** Treat the [assembled changes as a new candidate](parallel-implementation.md#can-two-optimizations-land-together). [Separate trials](../research/2026-12-16-system-wide-optimization.md#what-did-two-accepted-changes-buy-together) can have different baselines even when the intermediate code is identical. Measure the combination directly before claiming a cumulative gain.

Promote only when the required checks and gain hold for the intended use. A narrower win can justify [retaining the implementation without enabling it](../operation.md#when-should-a-lead-reopen-an-approach). Hand the lead [the remaining constraint and the decision it could change](../operation.md#choose-the-next-assignment-from-measurements). If the choice is settled, [shift from competing designs to shared implementation](../coordination.md#when-should-the-lead-reorganize-the-swarm).

## When agents should build on each other

**Independent search.** Start writers from the same baseline and inspect [what each prompt actually includes](../research/2026-12-16-competing-architectures.md#what-if-a-contender-needs-a-different-executor). Omitting attempt history can still leave the parent's diff, previous lessons or another population's best idea in the prompt. Check both starting trees and prompts before claiming independent proposals.

**Refinement.** Give each writer a reviewed parent, evidence of its remaining bottleneck and a reason to expect improvement. If several candidates excel under different conditions, keep those options available. Nanoevolve’s MAP-Elites retains a high scorer per occupied feature combination in each population. Check whether the workload [actually occupies different cells](../research/2026-12-16-swarm-qualification.md#could-the-benchmark-distinguish-the-policies). [Separate populations can share winners](../research/2026-12-16-swarm-topologies.md#competing-populations).

### Is another wave justified?

**Would another improvement matter?** Check [how much of the original cost remains](../research/2026-12-17-swarm-convergence.md#which-assignment-has-run-out-of-value) on the integrated revision. If another writer removed the bottleneck, retire the assignment. If the work moved, [reassign it](../coordination.md#which-assignments-survive-the-change) only after confirming what still limits the result. [Reopen a rejected option](../research/2026-12-16-competing-architectures.md#when-should-the-lead-reopen-a-rejected-option) when a change to its limiting resource could reverse the decision. Honor controller stops.

### Can the controller enforce the comparison?

Trace one assignment from plan to eligibility. [TempoLang’s reviewed target](../research/2026-12-16-campaign-invalidation.md#before-borrowing-tempolangs-target) sets `max_programs = 0`. Nanoevolve’s native runner would stop after the baseline. Its external planner needs a caller to start writers. Verify which process launches writers and which parent and wave size a switch actually selects. Enforce the budget before dispatch. Match baseline and candidate cases. Treat visible cases as known. Repeating a known case leaves performance on unseen inputs open.

- **What triggers a stop?** Try a wave of valid ties, one with no eligible candidates and a return to a previous optimizer. Compare [what the controller counts](../research/2026-12-17-swarm-convergence.md#which-attempts-did-the-controller-count) with distinct attempts, valid comparisons and actual spend. Honor each stop. A spent budget or a failed search leaves the objective open unless the verifier confirms it.
- **Can timed-out work become a parent?** Decide before launch. [Interrupt a writer after a valid edit](../research/dst/nanoevolve.md#dst-20--simulating-the-search-controller). Inspect the next plan and charge the attempt even if the edit qualifies.
- **Can a score reverse later?** [Interrupt replay after an early success](../research/dst/nanoevolve.md#dst-21--candidate-acceptance-in-the-mev-example). Block ranking if the evaluator credits an incomplete run.
- **Which settings ran?** [Check what the simulator loaded](../research/dst/nanoevolve.md#dst-22--cross-chain-simulation-in-the-hl-mev-example). Plant a violation that depends on the changed value. [Test rejection through the actual acceptance path](deterministic-simulation.md#can-the-judge-catch-the-defect).
- **Can an unaudited candidate influence the next wave?** [Nanoevolve’s external path](../research/2026-12-16-swarm-topologies.md#competing-populations) can save an eligible candidate before requesting review. Withhold a required verdict and verify that the entry cannot be selected, promoted or passed on as an example.

## When the evidence changes

**What must stop?** Freeze selection, promotion and assignments that depend on the disputed result. [TempoLang withdrew results and reassigned measurements](../research/2026-12-16-campaign-invalidation.md#what-tempolang-withdrew). The wider checks below are our synthesis. Trace the suspect judge, input, baseline or binary through wins and losses, descendants, ratings, lessons and prompts. If the scope is unclear, pause the shared search and check everything since the last trustworthy comparison.

Withdraw affected verdicts. Preserve attempts, patches and spend. Cancel obsolete plans and [account for surviving jobs](../operation.md#claims-interruptions-and-recovery) before reusing slots. A recovered patch still needs a valid verdict. Check that automatic promotion stopped and tell downstream owners which copies need review. Independent work can continue.

**What can the evaluator recover?** [Test the repair](../operation.md#protect-the-decision) against the exposed failure and a known good case.

- **Rescore** complete observations tied to the exact run if only the judge changed. A wrong baseline score can invalidate every gain while leaving individual measurements useful.
- **Rejudge affected pairs.** Keep human labels only for the same question, criteria and answers shown. Exclude late replies to obsolete surveys and refit the ranking.
- **Rerun** affected comparisons in full if observations are missing or a faulty input, simulator or binary could have changed the work done. Move promising edits onto a verified base if necessary.

**Can agents use a parent again?** Independently confirm and review the whole candidate against the incumbent under the corrected rules. A descendant can qualify without rerunning every ancestor. Crediting its last edit requires a valid comparison with its parent. Count work guided by withdrawn lessons as an informed attempt. Use fresh workers and prompts if the comparison requires independence.

Rank only candidates with valid evidence. Rebuild [lessons for the next round](../coordination.md#what-should-the-next-round-inherit) and scheduling decisions from those results. Inspect the next parent, starting tree, prompt and wave size. If withdrawn evidence still drives them, start a separate search from a verified base with the remaining budget.

[A worked example from Nanoevolve’s code](../research/2026-12-16-campaign-invalidation.md#which-decisions-can-survive-a-corrected-score) shows how a corrected ranking could still leave the next wave oversized.

## Preference targets

[Nanoevolve’s Bradley–Terry implementation](../research/2026-12-16-campaign-invalidation.md#which-judgments-can-influence-a-preference-ranking) can give a model judge weight without human labels. A tie and two unacceptable answers both contribute 0.5 to the fit. The fixtures demonstrate the ranking mechanism. Its benefit for shipped products remains open.

If the swarm uses this ranking, check who judged each pair. Route close or disputed pairs to the owner. Keep an explicit veto and require independent acceptance before promotion. For successive critiques of one candidate, use [generator and evaluator](generator-evaluator.md).
