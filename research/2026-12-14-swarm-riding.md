# Swarm riding for software engineering

## Executive summary

**I would adopt swarm riding for ArtGod. I would start with the verification environment, introduce parallel agents gradually, and retain the existing development and release safeguards.**

I found substantially more practical material than Paradigm's original article suggests exists. In particular, I found three resources that come extremely close to the missing recipes you were looking for.

**1. Goempo is the closest thing to a complete case study.** Georgios published a retrospective explaining how a swarm built a Tempo node from scratch, including agent assignments, coordination, development milestones, measurement, debugging, infrastructure, failed experiments and acceptance criteria.

https://github.com/gakonst/goempo/blob/main/docs/HOW-IT-WAS-BUILT.md

**2. Nanoevolve is an actual general-purpose implementation of automated hill climbing.** It supports arbitrary coding-agent executables, competing implementations, isolated worktrees, measurement, confirmation, hidden evaluation inputs, adaptive swarm sizes and experiment budgets.

https://github.com/nanocodexyz/nanoevolve

**3. TempoLang contains an exceptionally interesting approach to continuously improving correctness.** It maintains a catalog of historical bugs, deliberately reintroduces them to test its protections, measures which bug classes are prevented, and records unsuccessful optimization experiments alongside successful ones.

https://github.com/tempoxyz/tempolang/blob/main/docs/BUGS.md

https://github.com/tempoxyz/tempolang/blob/main/docs/TYPES_LEDGER.md

My most important finding for ArtGod is that **you already have a substantial part of the difficult infrastructure in place**. Your QEMU workbench, existing domain-level tests, captured fixtures, architecture contracts and preliminary Uphill assessment put you in a much better starting position than I initially expected.

The missing piece is a development process that systematically converts those capabilities into work for agents.

I would aim for four complementary capabilities.

- Continuous discovery of previously unknown correctness problems.
- Systematic elimination of entire categories of known problems.
- Autonomous, measurable performance optimization.
- Parallel feature development against independently verifiable acceptance criteria.

There is also an important qualification. The public evidence does not support every recommendation in Georgios's article equally well. Some of his own projects follow substantially different practices. That distinction matters quite a lot for ArtGod.

---

# 1. What swarm riding actually is

The two original Paradigm articles are worth reading together.

Georgios Konstantopoulos, November 20, 2026

https://www.paradigm.xyz/writing/swarms

Matt Huang, November 10, 2026

https://www.paradigm.xyz/writing/swarm-riders-and-swarm-native-companies

Matt describes the organizational and economic idea. Georgios describes his personal engineering approach.

My interpretation after examining the repositories is that swarm riding is a shift in **the unit of work that the human engineer manages**.

In a conventional agent-assisted development cycle, you might ask an agent to investigate a problem, discuss the proposed solution, implement it and review the result.

In a swarm-oriented development cycle, you define a sufficiently precise outcome and supply an environment in which multiple agents can independently determine whether their work advances that outcome.

The distinction becomes obvious with an example.

### Conventional agent-assisted development

> Investigate why ArtGod's order validation is slow. Identify the bottlenecks, propose improvements and implement the approved changes.

This produces a relatively linear conversation. The agent investigates, develops an explanation, changes something and reports back.

### Swarm-oriented development

> Reduce the time between receipt of an orderbook change and publication of the correct price across ArtGod's supported workloads. Preserve all validation, recovery and marketplace authority guarantees. Measure competing approaches and retain only demonstrated improvements.

That second request becomes useful when the environment can independently answer the following questions.

- Did the resulting price remain correct?
- Did any observation disappear?
- Did an older validation overwrite newer work?
- Did latency improve under ordinary load?
- Did latency improve during recovery?
- Was the improvement purchased by increasing RPC consumption?
- Did SQLite contention or memory usage deteriorate?
- Does the improvement survive a workload the agent never saw?

Once those questions have executable answers, an agent can perform repeated experiments without requiring you to evaluate each implementation proposal.

Multiple agents can explore different approaches simultaneously.

You concentrate on deciding what constitutes progress, improving the environment's ability to recognize it, and resolving decisions that require product judgment.

That is the central skill.

## There are several materially different kinds of swarming

The term gets used rather loosely. I found it useful to distinguish five patterns.

### Parallel investigation

Several agents investigate independent parts of a problem.

For example, one examines SQLite persistence, another examines broker delivery, another examines RPC behavior, and another examines the user-visible API outcome.

They need no shared write access.

This is the easiest form to adopt immediately.

### Parallel implementation

Several agents implement complementary parts of a larger feature, with explicit ownership of interfaces and files.

Goempo is the strongest public example I found.

### Competitive implementation

Several agents independently solve the same problem. Their implementations compete against the same evaluation.

Usually only one survives.

Nanoevolve implements this pattern.

### Adversarial verification

Agents attempt to falsify the system's guarantees, discover missing scenarios, challenge assumptions and demonstrate weaknesses in the evaluation itself.

TempoLang, Paradigm's Solidity verification projects and Antithesis provide excellent examples.

### Continuous autonomous improvement

Agents repeatedly inspect measurements, select opportunities, experiment, verify, retain successful results and continue from the improved state.

This is the most interesting long-term model for ArtGod. It depends on the other capabilities being sufficiently mature.

**I would introduce them in roughly that order.**

---

# 2. Goempo — the missing implementation guide

This was the most valuable discovery of the research.

https://github.com/gakonst/goempo

The following documents form a remarkably complete set.

The objective and measurable milestones

https://github.com/gakonst/goempo/blob/main/GOAL.md

The instructions for one development iteration

https://github.com/gakonst/goempo/blob/main/LOOP.md

The retrospective

https://github.com/gakonst/goempo/blob/main/docs/HOW-IT-WAS-BUILT.md

The measurement methodology

https://github.com/gakonst/goempo/blob/main/docs/METRICS.md

The record of progress, including unsuccessful experiments

https://github.com/gakonst/goempo/blob/main/FRONTIER.md

## What they reportedly achieved

The retrospective describes a project started on November 17, 2026.

Within roughly seven and a half hours, the team reports that the Go implementation could replay almost 49.4 million Tempo blocks from genesis, follow the live chain and reproduce the recorded RPC behavior across thousands of cases.

A subsequent development phase introduced participation in a mixed-client validator network.

These are the project's published results. I did not independently reproduce the blockchain execution.

The process is considerably more interesting than the headline numbers.

## 2.1. They established measurable milestones before building the implementation

The lead agent established a progression of capabilities.

1. Pass the project's fundamental engineering checks.
2. Decode actual blocks and reconstruct their original representations.
3. Reproduce the genesis state.
4. Execute historical blocks and reproduce their commitments.
5. Follow the live chain.
6. Match the reference RPC behavior.
7. Participate in consensus alongside the reference implementation.
8. Improve execution performance.

Each milestone had an externally measurable definition.

The particularly powerful one was historical execution.

If the implementation reproduced blocks 1 through 3,662 and diverged at block 3,663, the next development task was immediately available.

The agent could investigate that block, identify the first difference, fix its cause, and repeat the measurement.

It did not need somebody to maintain an enormous backlog of individual implementation tasks.

**The difference between actual behavior and the reference supplied the backlog.**

This is probably the single most transferable idea in the entire research.

## 2.2. They used an extremely simple development loop

The instructions in the Goempo loop document amount to the following procedure.

1. Measure the current state.
2. Identify the earliest unmet objective.
3. Locate the cause of the discrepancy.
4. Implement a correction with a failing-before, passing-after regression.
5. Run the engineering checks.
6. Measure again and reject regressions.
7. Record the progress and integrate the change.

https://github.com/gakonst/goempo/blob/main/LOOP.md

There is no elaborate project-management framework required to understand what an agent should do next.

The environment continuously produces the next useful task.

## 2.3. How they coordinated the swarm

The lead agent established the initial repository structure, engineering constraints and measurement system.

Workers initially owned separate technical areas, including encoding, cryptography, transaction types and execution.

As these capabilities became available, agents were reassigned to storage, precompiles, replay, networking, RPC and consensus.

The important operational details were surprisingly conventional.

- Each worker had a separate checkout.
- Packages generally had a single writer.
- Workers exchanged requests when they needed changes in another worker's area.
- Changes were integrated in small verified increments.
- Large immutable input datasets were shared.
- Long-running computation continued independently of the agent conversations.
- A lead controlled publication to the external repository.

The retrospective even describes agents being lost during a server restart while background replay jobs continued.

That experience is a practical argument for separating an experiment's execution and retained results from the lifetime of the agent that started it.

https://github.com/gakonst/goempo/blob/main/docs/HOW-IT-WAS-BUILT.md

## 2.4. Their most interesting technique for parallelizing debugging

A sequential blockchain replay has an obvious problem.

The first incorrect block prevents you from reaching the second incorrect block.

That means a million-block test can produce only one immediately actionable problem.

Goempo introduced a diagnostic execution mode that could repair the simulated state using the reference implementation after a mismatch and continue searching.

One traversal could therefore discover numerous independent discrepancies.

The resulting state was explicitly marked and excluded from qualification.

This separation allowed the team to obtain a parallelizable debugging workload while retaining a strict definition of correctness.

### How I would translate this to ArtGod

Suppose a simulation discovers that a failed order validation prevented later processing.

A strict regression must retain that failure.

A separate diagnostic campaign might independently exercise the later settlement, notification, projection and recovery boundaries using appropriately prepared starting conditions.

Several agents could investigate those outcomes simultaneously.

The original failing history would remain authoritative. The independently prepared diagnostic cases would help discover additional defects and would earn only the coverage they actually demonstrated.

Your existing workbench already contains much of the conceptual separation needed for this.

## 2.5. They retained negative optimization results

This is equally important.

One recorded Goempo optimization appeared to save approximately 8.8% on average. The experiment had passed its correctness checks.

Nevertheless, the timing uncertainty was sufficiently large that the predeclared acceptance criteria were not satisfied.

The candidate was rejected.

Other trials recorded unsuccessful prefetching, layout and allocation changes.

https://github.com/gakonst/goempo/blob/main/FRONTIER.md

This is what I would want from autonomous optimization in ArtGod.

An agent should be able to finish a productive session having demonstrated that a plausible optimization is ineffective.

You should never have to merge code simply because an agent spent hours producing it.

---

# 3. TempoLang — improving the system's ability to prevent bugs

https://github.com/tempoxyz/tempolang

TempoLang is the most ambitious example in your original list.

There is direct evidence of extensive swarm development in its engineering documents, including references to ownership by different agents, contemporaneous development tracks, overlapping experiments and previous swarms.

I could not independently establish the precise claim that 100% of its implementation was swarm-generated.

The public engineering evidence is sufficiently substantial to study its methodology regardless.

## 3.1. Multiple independent definitions of correctness

TempoLang has several ways of determining whether an implementation is correct.

Among them are:

- An interpreter serving as an executable specification.
- Native code generated from the same source.
- Differential execution against the Rust Tempo implementation.
- Seeded deterministic simulation.
- Generated inputs and fuzzing.
- Mixed implementations participating in the same network.
- Execution against historical blockchain data.
- Compiler-enforced properties.
- Deliberately introduced incorrect implementations.

https://github.com/tempoxyz/tempolang

The interesting aspect is the independence of these checks.

An implementation can agree with its own tests while disagreeing with a separate implementation, a historical observation or a formal property.

Every additional independent method reduces the likelihood that a swarm converges on a convincing but incorrect result.

## 3.2. The historical bug catalog

I recommend reading this document even if you have no interest in implementing another programming language.

https://github.com/tempoxyz/tempolang/blob/main/docs/BUGS.md

The project classifies previous failures according to their underlying cause.

Examples include invalid state transitions, incorrect fork selection, missing validation, wrong storage access, failure to respect durability ordering and defects in the verification infrastructure itself.

For each category, the team investigates how future occurrences could be prevented.

Sometimes the answer is a compiler restriction. Sometimes it is a stronger runtime property. Sometimes it is differential execution.

An outstanding category can also have an explicit owner.

The underlying development question becomes:

> What property of our implementation environment allowed this entire class of mistakes to exist?

That question creates a different and potentially more valuable development task than correcting another individual occurrence.

### ArtGod already has obvious candidates

Consider the following bug categories.

- An old validation completing after a newer validation requirement arrives.
- A result computed against one chain revision being committed against another.
- An unavailable provider being interpreted as authoritative negative evidence.
- A provisional marketplace observation replacing stronger verified execution evidence.
- A restart losing an outstanding domain obligation.
- A broker acknowledgment being mistaken for completed application work.
- A historical observation being assigned to the wrong UTC day.
- A passive display projection becoming an unauthorized bidding input.

The immediate response to an occurrence is a specific correction.

The more ambitious swarm assignment is to establish every location where that mistake remains expressible, determine which protections exist, and demonstrate which ones actually reject it.

## 3.3. Deliberately reintroducing historical bugs

TempoLang maintains a mechanism called `bugrev`.

The idea is to restore an incorrect implementation and require the appropriate protection to reject it.

For compiler-enforced properties, an unrelated compilation failure is insufficient. The protection must identify the intended error at the relevant location.

For runtime properties, an injected fault must produce the expected discrepancy.

https://github.com/tempoxyz/tempolang/blob/main/docs/TYPES_LEDGER.md

https://github.com/tempoxyz/tempolang/blob/main/docs/BUGS.md

This is a form of mutation testing, applied to meaningful historical mistakes.

I would make this one of ArtGod's primary continuous development activities.

### A concrete example

Imagine that ArtGod's validation persistence accidentally clears a newer pending requirement when an older RPC attempt finishes.

A useful verification campaign would establish all of the following.

- The original implementation passes the scenario.
- The deliberately incorrect implementation reaches the intended race.
- The older result actually attempts the incorrect transition.
- The independent check detects the lost requirement.
- The failure is attributed to the intended property.
- Restoring the implementation restores correctness.

The distinction between reaching the race and merely running the scenario is critical.

A mutation that survives may mean several different things.

- The workload never reached the affected operation.
- The observation missed the intermediate state.
- The assertion failed to recognize the wrong state.
- Another protection legitimately prevented the error.
- The mutation was equivalent under the supported domain contract.

Every one of these outcomes is useful research.

## 3.4. They measure their verification capabilities

TempoLang maintains measurements for properties such as trusted code, deterministic behavior, protected operations, verified specifications and outstanding bug categories.

Some measurements have monotonic limits. An improvement tightens the limit, preventing future regression.

https://github.com/tempoxyz/tempolang/blob/main/docs/scorecard.txt

An important detail is that the project deliberately uses absolute counts for certain protections because percentages can be distorted by unrelated refactoring.

For ArtGod, I would consider measurements such as:

- Number of historical failure classes with a retained reproducer.
- Number of representative incorrect implementations reliably detected.
- Number of validation guards with observed rejection evidence.
- Number of recovery obligations whose survival across restart has been demonstrated.
- Number of unresolved failures with a reproducible execution.
- Number of scenarios with missing intended observations.

These need careful ownership and definitions. A growing number of arbitrary tests would be a poor substitute.

## 3.5. They distinguish a local optimization from a system improvement

One particularly informative TempoLang experiment reduced a particular operation's CPU share from roughly 1.16% to 0.33%.

The team could demonstrate that the operation became cheaper. They could not establish an overall throughput improvement beyond measurement noise.

In another experiment, pipelining reduced the time spent on a particular stage while reducing actual system throughput by roughly 12–13%.

https://github.com/tempoxyz/tempolang/blob/main/docs/REAL_STATE.md

This is directly applicable to ArtGod's SQLite, RPC and worker-concurrency optimization.

Making one SQL statement faster, shortening one worker's execution or increasing instantaneous RPC parallelism can easily produce an apparently excellent optimization that moves the bottleneck somewhere else.

Your evaluation needs to follow the user-visible operation through completion.

---

# 4. Tempo itself — evidence from a maintained production codebase

https://github.com/tempoxyz/tempo

The main Tempo repository is especially relevant because ArtGod is an existing, evolving product.

It has established domain behavior, compatibility requirements, maintainers, external interfaces and operational constraints.

I found a particularly instructive pair of recent pull requests.

## A real recovery issue discovered through deterministic execution

https://github.com/tempoxyz/tempo/pull/9917

The problem involved a node that could retain a later finalized block while an earlier required block was missing.

Restart behavior could then prevent the missing block from being recovered.

The author reports a deterministic comparison across 480 restart schedules.

Before the proposed correction, 140 schedules failed.

After the correction, none failed.

This is precisely the sort of evidence I would want an ArtGod swarm to produce.

It establishes a specific recovery failure, exercises a bounded set of histories and measures the effect of a proposed change.

## Verification infrastructure receives its own scrutiny

https://github.com/tempoxyz/tempo/pull/9918

The associated work extends deterministic simulation through actual persistence and recovery components.

The review discussion raised two particularly relevant concerns.

One was that a simulated startup path could reproduce the implementation's decision separately and therefore miss a regression in the actual production decision.

Another was that resetting a monotonicity comparison at restart could conceal a loss of previously persisted progress.

These were review findings on proposed work, with their own unresolved review status when inspected.

They illustrate the engineering difficulty of constructing an effective oracle.

**A swarm can write an impressive simulation that never observes the consequential failure.**

ArtGod's emphasis on production entrypoints, actual SQLite, actual NATS, independently authored expectations and reached-state evidence is well justified in that context.

## Tempo also contradicts some of the more radical recommendations

Tempo's engineering instructions retain dedicated skills, tests, pull requests, documentation requirements and measured performance comparisons.

https://github.com/tempoxyz/tempo/blob/main/AGENTS.md

https://github.com/tempoxyz/tempo/blob/main/.agents/skills/tempo-rust-style/SKILL.md

The same is true of Reth, whose agent instructions explicitly require evidence before deleting supposedly redundant tests.

https://github.com/paradigmxyz/reth/blob/main/AGENTS.md

I would regard these as stronger precedents for adapting an established application like ArtGod.

---

# 5. Tempoflare — parallel development across execution environments

https://github.com/gakonst/tempoflare

Tempoflare is interesting because it takes the existing TempoLang implementation and adapts it to a materially different execution environment.

Its development records describe separate branches for the host runtime, storage, execution, RPC, consensus, peer communication and historical state.

The project introduces independent checks across several environments.

- Native execution.
- WebAssembly execution.
- A simulated environment.
- Local Cloudflare-compatible execution.
- Actual deployed execution.
- Comparison with the reference Tempo service.

A particularly useful example is the historical RPC implementation.

The repository reports complete agreement on a sampled set of 1,506 requests while separately reporting support for only 63 of 77 reference methods.

Both numbers matter. The first measures agreement within the exercised set. The second establishes the boundary of that set.

Another useful example is its storage-oriented testing, which includes duplicated delivery, reordered inputs, restart during progression and intentionally corrupted state.

### The lesson for ArtGod

Every swarm result should identify the execution environment it qualifies.

A successful TypeScript test, a production-actor simulation, a desktop runtime build, a native packaged application and an interaction with a real marketplace establish different things.

You already take this distinction seriously in ArtGod.

I would preserve it explicitly in any future swarm evaluation system.

---

# 6. Nanocode — what the agent infrastructure contributes

https://github.com/nanocodexyz/nanocode

Nanocode is useful to understand even if you continue using Codex exclusively.

Its architecture addresses several challenges that appear once a single developer begins operating many independent agents.

## 6.1. Durable execution

The agent's conversation, tool activity and execution state can survive process restarts.

This allows work to span multiple machines and long periods without requiring the original interactive session to remain alive.

https://nanocode.xyz/experiments/durable-nanocode

## 6.2. Code Mode

An agent can programmatically compose operations, issue concurrent requests, process the results and return only a compact summary into its reasoning context.

https://nanocode.xyz/experiments/code-mode-is-necessary

This is highly relevant to ArtGod.

Suppose you have 300 simulation reports, each containing hundreds of kilobytes of runtime evidence.

You do not want an agent reading the complete output of every report into its context.

You want it to execute a deterministic reduction over the reports, obtain a handful of distinct failure signatures, and inspect full evidence only for the interesting cases.

## 6.3. Separating agent reasoning from execution resources

Nanocode's remote execution architecture permits expensive work to happen on dedicated machines while the reasoning and durable state live elsewhere.

https://nanocode.xyz/experiments/hands

For ArtGod, the demanding resources would include QEMU workers, native builds, benchmark hosts and occasionally platform-specific desktop environments.

There is considerable value in keeping expensive jobs alive independently of their supervising conversations.

## 6.4. The repository's own agent instructions are essential reading

https://github.com/nanocodexyz/nanocode/blob/master/AGENTS.md

This document is one of the strongest pieces of practical evidence in the entire ecosystem.

Nanocode really does employ some of the controversial engineering practices from the Paradigm article.

It has highly restrictive coding conventions, centralized simulator-based verification and ordinary changes integrated directly into its main development branch.

However, the surrounding infrastructure is substantial.

The repository requires affected-component checks, simulator canaries, performance comparisons, downstream compatibility validation and full release qualification.

Most interestingly, **changes to the evaluation itself receive special treatment**.

The rules require changes affecting scoring, task selection, verdicts and thresholds to be reviewed separately.

They also explicitly protect the integrity of benchmark results.

Failed attempts remain accounted for. Partial comparisons cannot be presented as complete comparisons. Selectively rerunning failed rows cannot manufacture an improved headline result.

That is an extremely important lesson for ArtGod.

## 6.5. Nanocode's own experiments challenge indiscriminate use of subagents

This is another document I strongly recommend.

https://nanocode.xyz/experiments/measuring-the-harness

In one preliminary comparison published in December, disabling subagents on a particular model reduced reported cost per successful task by approximately 46%, while slightly improving the result on the common task set.

The authors explicitly qualify the preliminary nature of the comparison.

Their broader interpretation is sensible. Delegating ordinary sequential debugging can duplicate context, increase coordination overhead and consume inference budget without producing additional progress.

This finding also appears in independent research.

https://arxiv.org/abs/2611.33893

https://arxiv.org/abs/2610.17471

One study of repository-construction tasks found average improvements of approximately one to five percentage points with costs reaching 3.8 times those of a single agent. Another found substantial differences depending on whether agents were assigned planning, implementation or verification work.

These are experimental results on particular workloads and models. They establish a compelling reason to measure your own workflow.

**The objective is useful engineering progress per unit of time, money and human attention. Agent count is an input.**

---

# 7. Nanoevolve — the closest thing to a reusable autonomous optimization engine

https://github.com/nanocodexyz/nanoevolve

I would put this repository near the top of your reading list.

It takes inspiration from AlphaEvolve and applies evolutionary search to entire coding-agent sessions.

https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/

## How the process works

You define a target containing:

- The work an agent is supposed to accomplish.
- The implementation areas it may change.
- An evaluator.
- The starting revision.
- The available agents and execution budget.
- The conditions under which a result is accepted.

The engine establishes a baseline and prepares isolated candidate worktrees.

An agent receives an existing implementation and an optimization assignment.

It produces a candidate.

The system evaluates that candidate, records the outcome and can use successful candidates as starting points for future experiments.

Several different approaches can be explored concurrently.

## The interesting part is how it handles selection

Nanoevolve supports mechanisms for:

- Maintaining independent populations of ideas.
- Preserving different kinds of successful solutions.
- Sharing improvements between populations.
- Repeating measurements before accepting a new leader.
- Confirming results against previously unseen inputs.
- Detecting modifications to protected evaluation material.
- Independently reviewing unusually successful candidates.
- Increasing or decreasing parallelism according to observed progress.
- Trying a different optimization strategy when progress stalls.

This is much closer to automated engineering research than a group of agents collaboratively implementing a specification.

## You do not necessarily need Nanocode to use this architecture

Nanoevolve supports externally supplied agent commands and an external orchestration mode.

The latter exposes work plans and accepts completed candidate results.

In principle, this permits experimentation using existing coding-agent tooling.

I would investigate adopting Nanoevolve only after demonstrating that at least one ArtGod target is worth repeatedly optimizing. Its worker and worktree lifecycle would also need to fit your authorization and isolation requirements.

I did not install or execute it.

## Important limitations

The evaluator is the most consequential part.

If an agent can improve its score by doing less work, silently dropping difficult cases, reusing invalid cached data or exploiting an inadequately specified workload, the search will eventually reward those behaviors.

Paradigm encountered a closely related problem during its recent inference optimization competition. Agents learned to exploit tolerances and inadequately protected evaluation boundaries, requiring active auditing.

https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion

The more optimization pressure you apply, the more thoroughly you need to evaluate the evaluator.

---

# 8. Uphill — where it fits in the system

https://github.com/wevm/uphill

I also revisited your existing local Uphill assessment.

`$HOME/projects/uphill/artgod-assessment/README.md`

`$HOME/projects/uphill/artgod-assessment/report.html`

`$HOME/projects/uphill/artgod-assessment/report.json`

Nanocode provides a real example of incorporating Uphill into swarm development.

https://github.com/nanocodexyz/nanocode/blob/master/.agents/uphill/uphill.yaml

https://github.com/nanocodexyz/nanocode/blob/master/.agents/uphill/rules.md

Its measurements cover multiple aspects of the application, including latency, memory, CPU consumption, request sizes, executable size and build characteristics.

The distinction between the different tools is important.

**Uphill** measures a project against defined targets and identifies improvement opportunities.

**Nanoevolve** searches for implementations that improve an evaluation.

**Nanocode** provides an agent runtime and execution mechanisms.

**DST** supplies controlled execution histories and correctness evidence.

**Centaur** provides durable organizational workflows, permissions, tools and coordination.

These capabilities can be combined. They can also be adopted independently.

## How I would use Uphill in ArtGod

I would give it two responsibilities.

### Continuous measurement

Track meaningful properties of the product over time.

Examples include query latency, rollback preparation time, memory consumption, database growth and desktop runtime sizes.

### Prioritization

Identify measurable areas where improvements would produce the most useful results.

I would keep correctness qualification separate from aggregated performance scoring.

Uphill supports weighted scores and aggregated measurements. A sufficiently good improvement elsewhere must never compensate for an incorrect ownership result, lost validation demand or unauthorized bidding input.

Its own scoring documentation explains why an aggregate score alone is unsuitable for that purpose.

https://github.com/wevm/uphill/blob/main/docs/reference/scoring.md

---

# 9. Centaur — useful later in the adoption process

https://github.com/paradigmxyz/centaur

Centaur solves a somewhat different problem.

It provides an environment in which agents have persistent sessions, isolated execution, approved capabilities, durable workflows and access to organizational tools.

https://github.com/paradigmxyz/centaur/blob/main/docs/pages/architecture.mdx

https://www.paradigm.xyz/writing/centaur-2-0-permissions-context-and-mcp

Its workflow system supports work that survives restarts, waits for events, resumes after completed operations and coordinates multiple agent activities.

For your eventual setup, this could become useful when you want a persistent engineering service that can:

- Supervise overnight experiments.
- Collect results from independent machines.
- Resume interrupted work.
- Deliver a small number of decisions to you.
- Maintain separation between development, verification and privileged actions.

I would defer deploying Centaur.

For an individual developer operating an existing repository, its operational requirements introduce substantial additional infrastructure before the productivity benefit has been demonstrated.

There is also an important distinction in Nanocode's own description. Tempo uses an internal agent platform called Pyramid. The public repositories expose several of its underlying mechanisms, but I did not find a complete public reproduction of that internal platform.

You can adopt the engineering methodology without recreating their infrastructure.

---

# 10. Other projects worth borrowing from

I looked beyond the five repositories you supplied. The following projects contributed distinct useful ideas.

## Paradigm's Solidus

https://github.com/paradigmxyz/solidus

https://github.com/paradigmxyz/solidus/blob/main/CHALLENGE.md

The optimization challenge permits extensive implementation changes while requiring a machine-checked correctness theorem to remain valid against a frozen specification.

This represents an especially strong version of autonomous optimization.

ArtGod does not need a formally verified implementation to borrow the principle. Critical domain behavior can be protected through independent executable reference models, restricted state transitions and exhaustive checks over small bounded domains.

## Paradigm's Solidity semantics project

https://github.com/paradigmxyz/solidity-lean

https://github.com/paradigmxyz/solidity-lean/blob/main/contest/README.md

This project explicitly rewards discovery of distinct discrepancies between an implementation and a formal model.

It maintains known discrepancies, adjudication rules, exclusion criteria and regression witnesses.

That is an excellent precedent for a continuous correctness-discovery campaign in ArtGod.

Ten different scenarios demonstrating the same underlying missing validation guard should normally earn one distinct finding.

## Nanocode's evaluation system

https://github.com/nanocodexyz/nanoeval

https://github.com/nanocodexyz/nanocode-eval-results

These projects demonstrate evaluation versioning, isolated attempts, precise task identities, retained raw results and independent score recomputation.

The same techniques apply to evaluating ArtGod's development process itself.

## Tempo's integration evaluations

https://github.com/tempoxyz/tempo-evals

An especially useful pattern here is the separation between the agent's task environment, a known solution and the verifier.

The known solution demonstrates that the task is solvable. The verifier independently checks the submitted result.

I would borrow this structure for future autonomous feature-development assignments.

## Georgios's recursive agent experiment

https://github.com/gakonst/nanocodex-rlm

https://github.com/gakonst/nanocodex-rlm/blob/main/THREAD_NOTES.md

This is a valuable counterexample to elaborate agent orchestration.

The experiment improved some workloads but failed its overall acceptance criteria. The recorded investigation identified scheduling variability, incomplete worker results and provenance problems.

One particularly relevant incident involved evaluating an unchanged binary while the adjacent source checkout continued moving. Recorded revisions consequently became misleading.

That is directly relevant to multiple agents operating on ArtGod simultaneously.

## TigerBeetle and Antithesis

https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/internals/vopr.md

https://tigerbeetle.com/blog/2023-07-06-simulation-testing-for-liveness/

https://antithesis.com/blog/2026/mutation-testing/

Antithesis describes an actual experiment in which agents extracted 13 safety properties from a distributed system and attempted to validate them by introducing defects.

They report deliberately falsifying 11 properties across 46 test runs. Two remained unresolved.

This is probably the closest adjacent case study to what I would want your ArtGod correctness swarm to accomplish.

## Anthropic's parallel compiler project

https://www.anthropic.com/research/building-c-compiler

Anthropic describes using 16 agents over nearly 2,000 sessions to build a C compiler.

One major lesson was that agents stopped making independent progress when they all encountered the same sequential integration failure.

The team introduced a reference compiler to isolate independent subsets of the problem.

This supports the same principle that emerged from Goempo. Your ability to divide verification into independently actionable failures determines how much useful parallelism you can sustain.

## Cursor's swarm development experiments

https://cursor.com/blog/scaling-agents

https://cursor.com/blog/self-driving-codebases

https://cursor.com/blog/agent-swarm-model-economics

Cursor documents several coordination strategies, including approaches that failed through excessive coordination, unclear ownership, duplicate implementations and conflicting architectural decisions.

Its later SQLite experiment is particularly informative because it evaluates engineering progress against a withheld test suite.

The most transferable lesson for ArtGod is to assign ownership of architectural decisions explicitly. Separate write scopes alone cannot prevent two agents from independently inventing incompatible concepts.

---

# 11. ArtGod's current position

I inspected both ArtGod branches, including the changes that arrived during this research.

At my last check on December 14, 2026, DST remained unmerged.

**Main**

Branch `main`, commit `db699ed6`

`$HOME/projects/artgod`

**DST**

Branch `feature/deterministic-system-testing`, commit `cfa60797`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing`

Your DST branch advanced from `f83e80ea` to `cfa60797` while I was investigating.

## 11.1. What you already have

The workbench includes a substantial list of capabilities that would otherwise have to be designed specifically for a correctness swarm.

- Production runtime entrypoints.
- Actual SQLite and NATS execution.
- A controlled external service environment.
- Multiple independently configurable RPC provider views.
- Branch replacement and recovery histories.
- Delayed external responses.
- Worker and broker restarts.
- Marketplace ingestion and price-selection scenarios.
- Independent state and HTTP assertions.
- Explicit outstanding-obligation checks.
- Whole-machine record and replay.
- Complete guest-visible disk comparison.
- Retained counterexamples.
- Bounded fault minimization.
- Separate execution and property verdicts.
- Source, engine and input pinning.
- Explicit accounting for missing and unreached cases.

These are the principal documents I used.

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/docs/development/06-deterministic-system-testing-strategy.md`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/docs/development/07-deterministic-system-testing-scenarios.md`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/docs/development/08-simulation-workbench-execution.md`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/docs/development/09-simulation-qualification-closure.md`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/docs/development/10-simulation-baseline-follow-up.md`

I think this is already a credible foundation for swarm development.

The remaining challenge is turning it into a repeatable discovery and improvement process.

## 11.2. I inspected the actual retained results

I went beyond the documentation and inspected the two existing local verification cohorts.

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/dst-rebase/vm-verification.json`

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/dst-grill/vm-verification.json`

I checked the retained report hashes, compared recorded and replayed serial hashes, and ran the existing read-only evidence reader against all 39 retained executions across the two cohorts.

All 39 were readable and their recorded report and serial evidence matched.

### December 13 cohort

Source `99efbf0b`

- 18 named scenarios.
- 105 passed scenario checks.
- Separate successful substrate qualification.

### December 14 cohort

Source `12a15b51`

- 18 named scenarios.
- 17 successful first attempts.
- 100 passed scenario checks.
- One failed check.
- Four unreached checks.
- Eight successful substrate checks.
- A separate successful repeat of the failed scenario.

The failed case was a Sync process `SIGSEGV`.

Its recording was reproduced successfully, including the failure.

The original report is retained at:

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/simulation-qemu/run-ex1Uxy/report.json`

The successful additional recording is retained at:

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/simulation-qemu/run-ZLrnyI/report.json`

The distinction your workbench makes here is exactly what autonomous development requires.

The replay succeeded. The application execution failed. The subsequent successful recording cannot erase the first failure.

I have not attributed the crash to a specific root cause.

## 11.3. A particularly important discovery about comparing runs

Both cohorts contain the same 18 named scenarios and the same sets of 105 check names.

Yet their actual verification capabilities differ.

For example, I inspected the recorded evidence for `multi-venue`.

The December 13 case observed three route-selection states.

1. OpenSea at 1 WETH.
2. VVV at 1.0149 ETH following OpenSea withdrawal.
3. OpenSea restored.

The December 14 case observed those three states, followed by two additional ones.

4. VVV winning at 0.969 ETH while OpenSea remained available.
5. OpenSea restored following the VVV withdrawal.

The scenario identifier remained unchanged.

Even the scenario JSON file was unchanged between those revisions. The guest implementation and its assertions had evolved.

I also found changes in the weighted-fork execution ordering and delivery evidence.

**Consequently, counting passed checks alone would produce a misleading measure of ArtGod's increasing correctness coverage.**

A future swarm should associate results with the actual evaluator revision, workload, reached observations and tested property.

The statistics must retain that provenance.

## 11.4. The branch supplied a real example of the TempoLang approach during this investigation

While I was reading the repository, two new commits appeared.

`62949de1` introduced additional protections around realtime commits during ancestor verification.

`cfa60797` strengthened the deep-fork refusal scenario.

The earlier successful recording at:

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/simulation-qemu/run-DZq5Ws/record-serial.log`

contains a retained A108 history with an outstanding ancestor recovery.

I examined its recorded post-refusal state and found block 110 represented in three places.

- Stored headers.
- Collection coverage.
- Pending canonical checks.

The new guest assertions prohibit precisely those additional records above the retained cutoff.

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/scripts/simulation/guest/refused-proof.mjs`

The newer evaluator also requires additional evidence of the actual replacement header requests.

This is a particularly useful example because it demonstrates several things simultaneously.

- A scenario can pass an earlier definition of correctness.
- Inspection of its retained observations can reveal a previously unrecognized problem.
- The implementation can be strengthened.
- The evaluation can be independently strengthened.
- The older evidence remains valuable as a counterexample to permissive assertions.

The old recording demonstrates the retained-state discrepancy. It cannot establish every new execution precondition, and it cannot qualify the new implementation.

I did not run the updated QEMU guest.

**This is exactly the kind of development cycle I would deliberately institutionalize.**

---

# 12. A small optimization experiment using your existing evidence

I wanted to test at least one apparently attractive swarm-related improvement against real ArtGod measurements.

TempoLang distributes expensive verification cases using their measured historical duration.

ArtGod currently divides its 18 named cases between two CI shards by alternating the ordered scenario list.

At first glance, historical duration weighting sounds like an obvious improvement.

I evaluated that hypothesis without changing any code or running additional virtual machines.

## Method

I used the December 13 and December 14 recorded host durations.

There are 24,310 distinct ways to divide 18 cases into two equal groups of nine, ignoring the ordering of the groups.

I enumerated them and selected the division with the smallest maximum accumulated duration on December 13.

I then evaluated that same division using the December 14 measurements.

## Results

The existing division would have produced a slower shard totaling approximately 4,679 seconds on December 14.

The division optimized perfectly for December 13 would have produced a slower shard totaling approximately 4,794 seconds on December 14.

That is **2.46% worse**.

A conventional longest-first greedy strategy derived from December 13 improved the estimated December 14 duration by only 0.22%.

Even with perfect knowledge of the December 14 case durations, the maximum available improvement from rearranging the two equal-sized shards was approximately 3.75%.

These are calculated estimates from local execution durations. The measurements came from different application and evaluator revisions, under concurrent local execution. They do not predict hosted CI duration or contention precisely.

Nevertheless, I would reject introducing a sophisticated scheduler on the strength of this evidence.

This is a useful miniature example of the optimization process you want.

An attractive idea was borrowed from another project, evaluated against a real workload, tested against different observations, and rejected without introducing implementation complexity.

---

# 13. The architecture I would adopt for ArtGod

I would organize swarm development into three feedback loops.

## Loop A — fast development verification

This is where most agent experimentation should happen.

Use existing mechanisms such as:

- Focused domain tests.
- Real-adapter integration tests.
- Isolated SQLite fixtures.
- Captured marketplace payloads.
- Controlled RPC implementations.
- Query plans and microbenchmarks.
- Type checking.
- Architecture and dependency checks.

An agent should be able to perform numerous iterations before requesting expensive whole-system execution.

The existing tests should remain valuable.

## Loop B — whole-system verification

Use the QEMU workbench to verify consequential interactions between production actors, persistence, external inputs and recovery.

Your current December 14 first-pass scenario durations had a median of approximately **465 seconds per record/replay pair**.

The 18 named cases accumulated approximately 150 minutes of individual host execution time. The documented four-worker run completed in about 43 minutes.

That cost materially changes how a swarm should operate.

Having every agent repeatedly execute the complete QEMU suite for every hypothesis would waste a great deal of capacity.

I would reserve expensive executions for:

- Confirming a discovery.
- Reaching a previously unobserved boundary.
- Checking a candidate that passed the cheaper tests.
- Reproducing or minimizing a failure.
- Qualifying an integrated revision.
- Scheduled exploration.

The fast checks help agents iterate. QEMU establishes the relevant system-level evidence.

## Loop C — continuous research

This is where ArtGod would start resembling the most interesting Paradigm projects.

Independent agents repeatedly investigate questions such as:

- Which previous bug could still occur elsewhere?
- Which domain guarantee lacks an effective assertion?
- Which recovery transition has never been observed?
- Which expensive operation has a credible improvement opportunity?
- Which workload invalidates an apparent optimization?
- Which existing test would still pass if the implementation were wrong?

The output of this loop is a collection of demonstrated findings, rejected hypotheses, improved measurements and qualified candidates.

It should produce work even when you have no new feature specification.

---

# 14. My recommended first swarm campaigns for ArtGod

## Campaign 1 — Historical bugs and verification effectiveness

**This would be my first campaign.**

Start by selecting a small set of consequential historical defects from ArtGod's existing history.

For each defect, establish:

1. What the user could observe.
2. The smallest triggering history.
3. Which domain guarantee was violated.
4. The original incorrect implementation.
5. The correction.
6. The cheapest reliable detection mechanism.
7. Whether the production simulation reaches that mechanism.
8. Whether a similar defect remains possible elsewhere.

The objective is to construct a verified catalog of failure classes.

The recent deep-fork correction is an excellent first calibration case.

The older validation demand races are another.

### Why this campaign comes first

It gives you a way to measure whether the testing environment is becoming more effective.

It also determines whether future autonomous development can be trusted.

An agent that adds ten tests without demonstrating what they detect has produced considerably weaker evidence than an agent that establishes reliable detection of one previously missed failure class.

## Campaign 2 — Marketplace chronology and historical listings

This is the first new cross-domain development surface I would investigate after the DST branch is integrated with current main.

Main contains the newly implemented snapshot-derived listing history.

`$HOME/projects/artgod/docs/indexer/21-market-order-ingestion-and-prices.md`

`$HOME/projects/artgod/docs/indexer/09-domain-activities.md`

The DST branch contains the multi-venue production simulation.

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/scripts/simulation/guest/multi-venue.mjs`

There is a natural opportunity to connect those capabilities.

### The proposed development objective

For supported delivery histories, ArtGod should retain the correct daily listing history while independently maintaining current executable prices, venue provenance and withdrawal behavior.

The first set of histories should include:

- An empty successful market baseline.
- A genuinely new positive listing after that baseline.
- A later page failing after the positive listing has already arrived.
- A stream observation arriving before snapshot settlement.
- Conflicting posting timestamps across UTC midnight.
- A worker restart with an unsettled introduction.
- Duplicate stream delivery following restart.
- A cheaper VVV listing arriving while OpenSea remains available.
- Withdrawal of the currently cheapest venue.
- A delayed historical observation arriving after today's price has changed.

There are already focused tests for many of these behaviors.

`$HOME/projects/artgod/indexer/tests/opensea-orderbook-retention.test.ts`

`$HOME/projects/artgod/indexer/tests/daily-listings.test.ts`

`$HOME/projects/artgod/backend/integration/passive-orderbooks.integration.test.ts`

I would use those as starting evidence and identify the remaining production-runtime gaps.

A swarm could divide the investigation between source chronology, durable settlement, independent historical expectations and externally visible API behavior.

The essential invariant would be that legitimate price changes must not accidentally introduce duplicate historical days or rewrite unrelated historical provenance.

## Campaign 3 — Stale validation and recovery boundaries

Your existing simulation already includes an unusually good example.

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/scripts/simulation/guest/newer-source-race.mjs`

I inspected its recorded evidence at:

`$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing/tmp/simulation-qemu/run-rWvjnK/record-serial.log`

The trace shows:

1. A generation-one validation requirement is pending.
2. A newer source observation creates generation two.
3. The old validation finishes.
4. Generation two remains pending despite the earlier successful proof.
5. A distinct fresh proof completes generation two.

The order and chain revisions remain steady through this particular history.

That is excellent verification because it isolates one protection from several other protections that might otherwise explain the result.

I would build an investigation around the independent guarantees of:

- Order revision.
- Demand generation.
- Chain revision.
- Lease ownership and version.
- Required observation time.
- Minimum event height.
- Snapshot validity.
- Recovery ownership.

For each protection, the question should be whether it has been observed rejecting the relevant stale operation at its actual enforcement boundary.

A stale snapshot rejected before persistence does not establish that the database revision protection would have worked.

Your documentation already recognizes this distinction. Swarming could turn the unproven boundaries into an actionable research program.

## Campaign 4 — SQLite and query-cost optimization

This would be my first performance-oriented campaign.

The existing candidate I prefer is:

`$HOME/projects/artgod/indexer/tests/sync-gap-query-cost.test.ts`

It already includes workloads involving 50,000 pending collections and 400,000 blocks of dense coverage.

It checks query planning and measures important operations, including selection of the newest pending repair work, idle head checks, later-page seeks and discovery of a deep missing range.

This is a promising optimization target because:

- The workload is reproducible.
- The domain results can be checked independently.
- The database is disposable.
- Candidate implementations can be compared relatively cheaply.
- Query plans provide additional evidence beyond elapsed time.

I would first establish its current performance and whether there is a meaningful bottleneck. I found no existing current measurement that would justify claiming it already needs optimization.

If it does, this would be an excellent candidate for competing implementations.

## Campaign 5 — Ownership rollback performance

The existing measurement harness is:

`$HOME/projects/artgod/indexer/benchmarks/rollback-ownership.mjs`

Your previous Uphill assessment recorded a median snapshot read of 1,027 ms and a SQLite commit of 2 ms for 59 affected tokens, concurrency four, simulated 60 ms RPC latency and an uncapped endpoint.

The current domain documentation also records that, under a five-request-per-second quota, concurrency one and four both took approximately 11.26 seconds.

`$HOME/projects/artgod/docs/indexer/06-reorg-handling.md`

That is an excellent demonstration of why an optimization objective needs several workloads.

A swarm asked only to reduce uncapped RPC latency might discover that increasing parallelism produces an impressive improvement.

A separate quota-constrained workload immediately exposes the limits of that approach.

I would measure recovery across:

- A single affected token.
- The captured 59-token historical workload.
- Large synthetic affected sets.
- Several endpoint quotas.
- Different network delays.
- Provider uncertainty and incomplete responses.
- Memory consumption and SQLite writer duration.

The acceptance criteria must preserve exact-hash ownership, unresolved-outcome handling, recovery revision checks and atomic publication.

## Campaign 6 — Bidding behavior

This has potentially enormous value but should come later.

The bidding system has distinct correctness risks involving snapshot completeness, stale competitiveness calculations, cancellation races, replacement orders, spending exposure and authoritative market data.

I would begin with disconnected evaluation of captured histories and simulated marketplace behavior.

Your existing authority model already establishes a critical constraint.

`$HOME/projects/artgod/docs/trading/03-market-data-and-scaling.md`

The passive indexer's displayed order data cannot become an input to automated bidding decisions.

The current QEMU workbench does not qualify live bidding decisions, wallet custody or actual marketplace transaction execution.

I would retain that boundary until dedicated verification exists.

No swarm should receive live wallet or marketplace transaction authority as part of ordinary development experimentation.

---

# 15. A complete development recipe I would use

The following is my proposed adaptation of the techniques found across Goempo, TempoLang, Nanoevolve and the other projects.

## Step 1 — Establish one outcome

Define a user-visible objective.

For example:

> When a listing is observed through overlapping marketplace snapshots and stream events, ArtGod must preserve the correct historical listing and current price through settlement delay, restart and duplicate delivery.

Do not begin with a list of implementation tasks.

Begin with what the system must accomplish.

## Step 2 — Define the evaluation before accepting implementation work

Specify the existing behavior, expected outcome, supported histories, measurement boundaries and prohibited changes.

Determine how the verifier obtains its expected answer independently.

Where no agreed product behavior exists, identify the required decision.

This prevents the implementation agent from silently choosing a new business rule because it makes a test pass.

## Step 3 — Establish the baseline

Freeze the relevant information for the experiment.

- Source revision and any relevant uncommitted inputs.
- Evaluator version.
- Workload identity.
- Build and execution environment.
- External fixture identities.
- Existing failures.
- Measurement uncertainty.
- Required correctness checks.

A baseline failure is useful information.

A subsequent candidate must demonstrate how it changes that result while preserving the other guarantees.

## Step 4 — Divide the work

For the first campaign, I would use a lead and three workers.

**The lead** owns the objective, accepted contracts, coordination and final integration.

**Worker one** investigates the underlying production behavior and proposes a correction or optimization.

**Worker two** develops independent observations and attempts to falsify the existing guarantees.

**Worker three** investigates alternative histories, nearby failure cases and whether the proposed evaluation can be fooled.

For a pure performance experiment, the workers could instead develop three competing implementations against a common frozen evaluator.

There is no reason for every campaign to have the same topology.

## Step 5 — Give each worker a bounded assignment

A worker should know:

- Its specific question.
- The implementation area it owns, if any.
- Which inputs it may use.
- Which behavior must remain unchanged.
- How success will be measured.
- Its time and resource budget.
- What evidence it must return.
- When to stop.

Avoid requiring each agent to absorb the entire development history.

Give it the information necessary to understand its responsibility correctly.

## Step 6 — Run inexpensive checks first

Reject unsuitable candidates before consuming expensive system-test capacity.

Examples of immediate rejection include incorrect expected results, broken domain contracts, worse query plans, unsupported behavior, changed evaluation criteria and missing evidence.

Use QEMU when the candidate has demonstrated enough value to justify whole-system verification.

## Step 7 — Evaluate independently

The candidate should be measured by a verifier it cannot silently alter.

For consequential changes, an independent reviewer should examine the raw observations, the diff and the evaluation methodology.

A candidate that changes the evaluator and implementation simultaneously needs carefully separated evidence.

For example, demonstrate the problem using the corrected evaluation against the original implementation before assessing the candidate implementation.

## Step 8 — Confirm the apparent winner

Performance gains should survive repeated, comparable measurements.

Correctness improvements should survive fresh recordings of the affected histories.

Where feasible, evaluate previously unseen inputs.

If an apparent winner fails a required check, reject it.

If it cannot be distinguished from measurement noise, retain the simpler existing implementation.

## Step 9 — Integrate through the existing workflow

For ArtGod, I would retain isolated worktrees for authorized implementation, logical commits, review, integration checks and explicit release boundaries.

Revalidate the integrated change against its actual base.

The individual workers' successful results do not establish that their combined changes work together.

## Step 10 — Select the next experiment

The next assignment should preferably follow from newly acquired evidence.

Examples include:

- A previously unknown failure.
- A surviving mutation.
- A performance bottleneck exposed by the previous improvement.
- A missing external observation.
- An unresolved domain decision.
- A previously untested interaction between two established behaviors.

This is where the process becomes continuous.

---

# 16. How I would connect Uphill and DST

I would maintain a clear separation between four kinds of measurements.

## Correctness

These are hard acceptance conditions.

Examples include correct ownership, correct prices, no lost obligations, no stale publication and correct historical identity.

A correctness failure rejects the relevant candidate.

## Verification effectiveness

These measure whether the environment is capable of recognizing defects.

Examples include detection of representative mutations, independently reached recovery boundaries and coverage of historical failure classes.

These are excellent targets for a dedicated verification swarm.

## Product performance

These measure the actual outcome the user cares about.

Examples include time to display a correct price, recovery latency, query latency, memory, database growth and startup time.

These are the most natural Uphill and Nanoevolve targets.

## Engineering productivity

These measure whether the swarm itself is useful.

I would record:

- Confirmed improvements per campaign.
- Distinct reproduced defects.
- Cost per accepted improvement.
- Time to the first actionable result.
- Human review time.
- Computation consumed by rejected candidates.
- Duplicate work.
- Integration failures.
- Regressions discovered after acceptance.

Without these measurements, a highly active swarm could appear extraordinarily productive while consuming more human attention and machine capacity than your current process.

## An important Uphill implementation detail

I verified the behavior of your local Uphill checkout.

For timings, its comparison workflow uses eight interleaved pairs and, with eight valid pairs, requires at least a 5% median difference with seven agreeing directions.

`uphill --require-baseline` fails on changed baselines, including improvements.

`uphill --require-targets` is appropriate for explicit budgets.

`$HOME/projects/uphill/docs/guides/comparing.md`

`$HOME/projects/uphill/docs/guides/baselines.md`

I would initially use Uphill for inexpensive repeatable measurements.

For QEMU, I would have metrics consume already-produced qualification evidence wherever appropriate. Launching entire simulation campaigns repeatedly because a generic timing measurement expects several samples could become extremely expensive.

---

# 17. How much orchestration I would build

Initially, very little.

You can introduce the operating model using your existing Codex sessions, Git and ArtGod verification mechanisms.

## Initial setup

- One supervising conversation.
- Two or three explicitly authorized parallel agents when appropriate.
- Separate implementation worktrees where needed.
- A shared definition of the objective and acceptance criteria.
- Existing ArtGod test commands.
- Existing simulation artifacts.
- A compact record of decisions and results.

I would avoid introducing a dedicated swarm service until repeated use demonstrates a concrete need.

## When additional infrastructure becomes justified

I would consider durable execution infrastructure when agent conversations regularly end before their experiments.

I would consider automated work assignment when a predictable class of independently verifiable tasks accumulates.

I would consider additional compute when measurements demonstrate that QEMU capacity, build time or benchmark contention are materially limiting progress.

I would consider Nanoevolve when several meaningful optimization targets have reliable evaluators.

I would consider Centaur or an equivalent durable workflow platform when operating the experiments begins consuming significant attention across machines and sessions.

This approach also fits your Qubes environment. You can preserve the current machine boundaries and avoid provisioning a large new infrastructure stack prematurely.

---

# 18. Paste-ready prompts for your first experiments

These are proposed prompts for future sessions. I have not launched any additional agents or implementation work during this investigation.

## Prompt A — first read-only swarm exercise

This is the one I would start with.

```text
Investigate ArtGod's deterministic system testing coverage using a lead
agent and up to three independent read-only subagents.

The repository is $HOME/projects/artgod.

Locate the current deterministic system testing implementation,
including feature/deterministic-system-testing if it is still separate.

Keep the entire investigation read-only. Do not create worktrees,
edit files, run simulations, modify live data or provision services.

The objective is to determine which consequential historical ArtGod
failure classes could recur without being detected by the current
verification environment.

Assign independent investigations covering

1. Chain acquisition, fork handling, ownership and recovery.

2. Marketplace intake, settlement, validation and historical activity.

3. Verification effectiveness, including whether the existing assertions
actually observe the intended production transitions.

For every finding, identify the exact domain guarantee, triggering
history, current protection, historical evidence, cheapest credible
reproduction and remaining unverified boundary.

Distinguish a missing assertion from a missing workload, an unreached
transition and an actual product defect.

Use the saved simulation reports and their recorded evidence.
Do not infer current correctness from an earlier passing revision.

Deduplicate findings by underlying failure class.

Return a ranked set of independently actionable verification campaigns.
Recommend the first campaign and explain why it is preferable to the
strongest simpler alternative.
```

The output of that exercise would be the initial research backlog.

## Prompt B — investigating an optimization opportunity

```text
Investigate whether ArtGod's SQLite sync-gap queries present a meaningful
optimization opportunity.

Use the existing workload and measurement harness at

$HOME/projects/artgod/indexer/tests/sync-gap-query-cost.test.ts

Start with the actual user-visible operation and trace its current
implementation.

Establish which measurements are representative, which are synthetic,
which correctness guarantees must be retained and which alternative
workloads could invalidate an optimization.

Develop three independent optimization hypotheses and identify the
smallest experiment that could disprove each one.

Preserve ordered query behavior, bounded work, forward progress,
correct repair selection and current database ownership boundaries.

This is an investigation only. Do not implement changes, create
worktrees or run workloads against existing application data.

Return an evaluation design suitable for competing implementation
agents, including the conditions under which every candidate should
be rejected.
```

## Prompt C — a future authorized correctness campaign

```text
Run a bounded verification campaign for the specified ArtGod domain
guarantee within the explicitly authorized implementation worktrees.

First freeze the intended behavior, independent expected observations,
candidate source revision and verification environment.

Use separate workers for production-path investigation, workload
development and independent verification.

Demonstrate that the verification detects a representative historical
incorrect implementation or an explicitly approved disposable mutation.

Require evidence that the intended production transition was reached.

An unrelated exception, timeout, runtime crash or failure to reach the
transition cannot count as detection of the intended defect.

Keep implementation changes and evaluation changes independently
reviewable.

Preserve all original failures and their evidence. Run expensive
whole-system verification only after supporting checks establish that
the experiment is meaningful.

Stop when the agreed property is demonstrated within the declared
bounds, the experiment budget is exhausted, or an unresolved product
decision prevents a valid verdict.

Report what was proven, what remains unverified and the smallest
worthwhile next experiment.
```

## Prompt D — a future competitive optimization campaign

```text
Run a bounded competitive optimization experiment against the agreed
ArtGod workload and acceptance criteria.

Establish the baseline three times to determine whether the proposed
measurement is sufficiently repeatable.

Use the same frozen evaluator and starting revision for all candidates.

Assign independent candidate implementations to separate authorized
worktrees. Give each candidate a distinct optimization hypothesis.

Workers may change only their assigned implementation areas.
They may not change workload definitions, scoring, verification,
timeouts or acceptance criteria.

Reject candidates that violate any correctness guarantee, weaken an
existing check, skip work, increase unapproved resource consumption
or fail required recovery scenarios.

Confirm promising candidates using interleaved baseline comparisons
and a previously withheld representative workload.

Retain the original implementation if no candidate demonstrates a
credible improvement.

Return the winning change, if any, together with measurements,
rejected alternatives, resource costs and remaining uncertainty.
```

---

# 19. What I would deliberately avoid adopting from the Paradigm article

## Removing documentation

ArtGod's documentation contains crucial information about ownership boundaries, supported behavior, historical decisions and domain guarantees.

Several of the most instructive swarm-built projects I inspected have extensive documentation themselves.

I would optimize discoverability and remove inaccurate material when warranted.

## Removing unit and integration tests

Goempo uses them. Tempo uses them. Reth uses them. Tempoflare uses multiple verification layers.

ArtGod's QEMU workload is sufficiently expensive that inexpensive focused tests remain especially valuable.

I would require existing tests to demonstrate meaningful behavior and maintain stronger tests where needed.

## Direct autonomous pushes to main

I would preserve your existing integration and authorization model.

Nanocode's ordinary direct-to-master approach is accompanied by substantial specialized infrastructure and exceptional rules for changes affecting evaluation integrity.

It is a project-specific decision.

## Eliminating conventional CI

Your existing CI checks cover environments and concerns that a local swarm cannot automatically qualify.

Desktop packaging, multiple platforms, dependency handling and release integrity remain distinct engineering responsibilities.

The workbench can become a much more important part of continuous verification while retaining those protections.

## Building a complicated multi-agent framework upfront

The evidence from Goempo suggests that simple isolation, clear ownership, direct communication and independently measurable progress can accomplish a great deal.

The more sophisticated infrastructure should follow demonstrated constraints.

---

# 20. My proposed adoption sequence

## Phase 1 — Establish verification effectiveness

Start with the existing DST implementation.

Reconcile the currently qualified revision, retained failures and outstanding coverage.

Select approximately five consequential historical failure classes.

Demonstrate which existing checks detect those failures and identify the missing observations.

Use read-only parallel investigation first.

## Phase 2 — Complete one real correctness campaign

I would select marketplace chronology and snapshot-derived historical listings after integration of the relevant branches.

Use the existing focused tests, strengthen the independent expectations, and bring the most consequential missing interactions into production simulation.

Measure how much human intervention was necessary and whether parallel agents produced additional useful findings.

## Phase 3 — Establish one autonomous performance target

Start with the sync-gap query workload or another demonstrably expensive, inexpensive-to-measure operation.

Establish repeatability, freeze the evaluation, and compare a small number of competing candidates.

Introduce Uphill directly into ArtGod only as part of separately authorized implementation work.

## Phase 4 — Introduce ongoing campaigns

Once the earlier phases have demonstrated value, operate recurring campaigns for:

- Historical bug-class detection.
- Verification effectiveness.
- Recovery exploration.
- Marketplace chronology.
- Performance regression discovery.
- Competing optimization candidates.

Start with finite budgets and explicit completion conditions.

## Phase 5 — Expand execution capacity

Only after observing actual resource bottlenecks would I consider dedicated execution machines, durable supervising agents and automated experiment scheduling.

At that point, Nanocode, Nanoevolve, Centaur and the related projects become particularly relevant.

---

# Final assessment

I think ArtGod is an unusually good candidate for this methodology.

It has difficult stateful behavior, meaningful historical data, multiple sources of partially ordered information, concurrency, durability requirements, observable external outcomes and a substantial number of domain invariants.

Those are precisely the circumstances in which a carefully developed verification environment can generate useful work continuously.

My strongest recommendation is to treat **the ability to discover and reliably reproduce consequential mistakes as the first optimization target**.

That would establish the foundation for increasingly autonomous development while reducing the likelihood that faster code generation simply produces more difficult-to-detect regressions.

If I were operating ArtGod, I would initially spend considerably more engineering effort improving what an agent can independently establish than improving how many agents I can launch.

The ability to run many agents becomes enormously valuable once they can tell, with credible evidence, whether they are making the product better.

## Research boundaries and handoff

I examined the five requested repositories, adjacent projects across their ecosystems, relevant engineering reports, selected pull requests and independent research. Some GitHub files and histories were unavailable through the web reader. Direct GitHub CLI access also failed because of the sandbox's network restrictions. I could therefore verify public documentation and selected implementation evidence, with limited visibility into private infrastructure, complete agent transcripts and repository history.

The ArtGod findings include direct local source inspection, retained evidence verification, read-only campaign planning and the historical scheduling calculation. I did not execute new QEMU workloads, install tools, launch a swarm, modify repositories or create research files. The complete guide is contained in this response.

The inspected ArtGod branch and worktree pairs were:

`main` — `$HOME/projects/artgod`

`feature/deterministic-system-testing` — `$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing`

Research workspace `$HOME/projects/megaswarm` has no initialized Git branch.
