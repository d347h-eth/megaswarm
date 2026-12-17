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

## Which incidents need attention first?

**Reported workflow.** When agents found more than engineers could read, OpenAI's Performance Factory began linking related incidents, grouping them by metric and ranking them by estimated impact. Engineers could inspect traces and CPU profiles alongside a fix. The team evaluated diagnoses and summaries separately. Automatic release of low-risk fixes remained a proposal.

https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/ (Zed and Forbes, November 19, 2026, “Fixing the regression is the hard part” and “What we learned”)

## Can the rider take on more?

**Personal practice.** Georgios Konstantopoulos describes handling one decision at a time in an inbox. His performance display was still in development.

https://www.paradigm.xyz/writing/swarms (November 20, 2026, “Experiment with new ways to interact.”)

**Separate implementation.** In Beads, `bd gate create --type=human` sets the wait type and supplies no `human` label. Even `bd human list --status=all` requires that label. The list can miss an unlabeled gate. We inspected the December 15 source without running it. Sehn used an earlier version.

https://github.com/gastownhall/beads/tree/4c21ddec803fe9c9c36e23d4605b0eade98af753 (`cmd/bd/gate.go:588–603,647–672`, `cmd/bd/human.go:182–196`, `cmd/bd/human_test.go:212–222`, `internal/storage/sqlbuild/filter.go:192–197`)
