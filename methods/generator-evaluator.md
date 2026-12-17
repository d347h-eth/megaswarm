# Generator and evaluator

Use this loop when an independent agent can challenge a writer's diagnosis or patch and return a specific reason to revise it. If the reviewer can only repeat the writer's checks, keep one writer and the project's required approvals.

## First establish who can judge

Give the verifier the obligation, the exact revision and the evidence needed to decide. Keep approval with the authorized owner. If the expected behavior is disputed, ask that owner for a ruling before another revision.

## What teams tried

- [Bun's rewrite](../research/2026-12-16-swarm-topologies.md#parallel-reviews-and-shared-checks) used one agent to propose a repair, two to review it and one to apply feedback. [Reviewers saw the rules and the change](../research/2026-12-16-swarm-topologies.md#independent-review-and-validation) without the writer's reasoning.
- In [OpenAI's Performance Factory](../research/2026-12-16-autonomous-campaigns.md#from-alert-to-recovery), a separate session challenges the diagnosis. If the symptom persists after a supposed recovery, the investigation reopens.
- [Anthropic's Claude Code team](../research/2026-12-16-autonomous-campaigns.md#when-review-keeps-restarting) reports that fixes could trigger fresh reviews. The team suppressed repeated findings and narrowed later passes to changed work.

## Adapt the loop

This is Megaswarm's synthesis of those workflows.

1. Give one writer the failed case. Require a proposal, the revision checked and the evidence for the claimed effect.
2. Have a separate reviewer verify the effect at the caller. Return an input and observed discrepancy for each objection. Preserve conflicting evidence for the decision owner.
3. Give one fixer the confirmed findings. Recheck the original failure and affected interactions after the repair. If a shared instruction caused several failures, [resolve it once](../operation.md#reviewers-keep-finding-the-same-mistake).
4. Stop when the authorized owner accepts the result, the review budget runs out or the same objection returns without new evidence. [Account for pending retries](../operation.md#claims-interruptions-and-recovery) before closing the loop.
