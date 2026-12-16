# Where did the rider change the agents' work?

December 16, 2026 · Evidence for [which work deserves the rider's attention](../operation.md#which-work-deserves-the-riders-attention).

## Which gains were worth keeping?

**Team account.** Anthropic engineers shared over 150 simultaneous Slack threads, each with one benchmark or user journey and a named human owner. They inspected recordings or screenshots, combined overlapping efforts and decided when to stop. On a 900-line proposal, a reviewer judged 2 ms per send too small a saving for the cost of maintaining a build plugin.

A frame counter in another recording prompted Raymond Wang to ask for smoother streaming at 120 Hz. Claude stepped through long replies frame by frame against an 8.33 ms budget and moved work off the main thread. The team reports that long replies blocked the main thread for about 200 ms in total, down from 750 ms. The new benchmark ran nightly. The authors reconstruct the exchanges and report human approval on every change.

https://claude.dev/blog/how-we-made-claude-ai-faster/ (Wang, Attard and Issac G., September 23, 2026, “The loop, thread by thread”, “Guardrails”, “Steering” and “An 8-millisecond budget”)

**Staging authority.** Before the [Claude Docs launch](2026-12-16-autonomous-campaigns.md#one-start-for-two-weeks-of-work), Vivek Nair chose stress scenarios, required fast opening and preservation of acknowledged edits, and let Claude deploy reversible fixes to staging. He reserved schema decisions.

https://claude.dev/blog/chaos-loop-claude-docs-launch/ (November 17, 2026, “The chaos loop”)

## What did the benchmark leave out?

**Operator account.** Tim Sehn used Gas Town to build DoltLite features in parallel. SQLite acceptance tests passed. Larger `sysbench` runs exposed crashes. Sehn switched to debugging with the coordinator, deferred side issues and requested a comparison with Dolt. The agent found that DoltLite lacked in-place edits. Sehn checked the first pass, found a two-level tree limit and pressed for another iteration.

Sehn later reported that agents had optimized for integer keys inside transactions. Adding autocommit and text-key workloads led to two more fixes. He also saw Claude abandon refactors when many tests failed.

https://www.dolthub.com/blog/2026-03-24-a-week-in-gas-town/ (March 24, 2026, days 1–5)

https://www.dolthub.com/blog/2026-05-05-agents-need-tests-doltlite/ (May 5, 2026, “New Test Suites Drive Progress…” and “…But Lock In Implementation”)

**Changing the tools.** Anthony Shew reviewed eight unattended Turborepo sessions and describes a 97% microbenchmark gain worth 0.02% in use. He made profiles readable in Markdown, had an agent locate bottlenecks, selected proposals and checked changes end to end. He abandoned an attempt to automate the loop after repeated mistakes.

https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans (March 30, 2026, “Starting with unattended agents”, “Building LLM-friendly profiles” and “The iterative loop”)

## Why were agents waiting?

**Field record.** Two authors operated agents while building yoars. They report 148 hours spent waiting for coordinator checks across 45 release sequences. For release 0.99.0 the agent could not read its own CI results. A coordinator in a human session relayed failures, spotted a cancelled run and confirmed all 47 jobs passed on rerun.

The operators added feature coordinators and a direct route to development deployments. Humans approved every production release. A simpler intervention clarified that dates were deadlines. Five of sixteen responding agents moved ready work forward within ten minutes.

One model classified the team's field records without human cross-checks. The waits measure elapsed time. Human effort and the effect of each remedy remain unknown.

https://arxiv.org/html/2611.00689v1 (Granitzer et al., October 31, 2026, §§7.1–7.6, figure 8b and §10)

**Reported workflow.** When agents found more than engineers could read, OpenAI's Performance Factory began linking related incidents, grouping them by metric and ranking them by estimated impact. Engineers could inspect traces and CPU profiles alongside a fix. The team evaluated diagnoses and summaries separately. Automatic release of low-risk fixes remained a proposal.

https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/ (Zed and Forbes, November 19, 2026, “Fixing the regression is the hard part” and “What we learned”)

## Can the rider take on more?

**Personal practice.** Georgios Konstantopoulos describes handling one decision at a time in an inbox. His performance display was still in development.

https://www.paradigm.xyz/writing/swarms (November 20, 2026, “Experiment with new ways to interact.”)

**Separate implementation.** In Beads, `bd gate create --type=human` sets the wait type and supplies no `human` label. Even `bd human list --status=all` requires that label. The list can miss an unlabeled gate. We inspected the December 15 source without running it. Sehn used an earlier version.

https://github.com/gastownhall/beads/tree/4c21ddec803fe9c9c36e23d4605b0eade98af753 (`cmd/bd/gate.go:588–603,647–672`, `cmd/bd/human.go:182–196`, `cmd/bd/human_test.go:212–222`, `internal/storage/sqlbuild/filter.go:192–197`)

**Workplace observations.** Across eleven developers, checking agent replies occupied 6.6% to 59.4% of recorded time. Participants described setting timers to revisit tasks and keeping notes to restore context. Meeting-free windows of about 90 minutes reveal little about a full workday or depth of review.

https://arxiv.org/html/2610.33588v1 (Chou et al., October 24, 2026, §§3.4, 4.1–4.2, P6 and P9)

**Tool comparison.** In a counterbalanced trial, 16 participants averaged 5.69 of six tickets implemented with ParallelPilot and 4.19 without. The tool combined planning, isolation and monitoring. Participants reported finding it easier to notice when agents needed them. The study found no significant improvement in perceived success redirecting agents. The 20-minute blocks required no code review or merge.

https://arxiv.org/html/2609.33113v1 (Long et al., September 27, 2026, §§6.2–6.4, 7.1–7.3 and 9)

**Session comparison.** With five coding sessions available, 24 participants averaged 399.4 points for passing milestones and 0.96 fully completed tasks per block. With ten, they averaged 400.2 points and 0.46 completions. The 12-minute blocks used different Python tasks. More sessions offered more points, and people had to relay requirements. The comparison cannot establish a sustainable number of campaigns per rider.

https://arxiv.org/html/2612.16094v1 (Savelieva et al., December 10, 2026, §§IV-B–C, V-A, VI-B and table III)
