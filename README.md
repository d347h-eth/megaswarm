# Megaswarm

This is a research notebook about using several coding agents on the same engineering problem. ArtGod is the first case study.

## Start here

**Try the first exercise** in `playbooks/artgod-first-campaign.md`. It includes a ready-to-use assignment, an answer key from two recorded ArtGod runs, and a way to compare the result with a single agent.

**For Commonware's approach**, read `research/2026-12-14-commonware.md`. It separates merged practice from research prototypes, follows a false stall through its correction and checks what a real performance run measured. The follow-up exercise in `playbooks/artgod-validation-control.md` asks whether a second marketplace observation actually caused new work.

**For the Paradigm and Tempo repositories**, read `research/2026-12-14-git-history.md`. It follows the published TempoLang optimization target into Nanoevolve's code, examines CI runs and traces specific changes in Nanocode, Tempo, Goempo, Tempoflare and Centaur. Use this follow-up for the December 2 change in TempoLang's integration policy.

**For the original guide**, read `research/2026-12-14-swarm-riding.md`. Section 2 explains Goempo's build process. Sections 11 and 12 cover the first ArtGod observations and scheduling experiment. Sections 14 through 18 cover candidate projects, development workflows and prompts. The branch state and test results are historical.

**For an example of rejecting an apparent win**, read `research/2026-12-14-repository-evidence.md`. It reconstructs four optimization decisions from published timings.

## What to look for in a case study

Start with a specific failure or measurement. Identify who set the goal, how workers divided the work, which check distinguished success from failure, and what the team did with the result. Keep unsuccessful experiments when they help explain a decision.

When the evaluator changes, record what the old check could miss. Keep the original result attached to its original workload and record a fresh result for the new one.

## Source history

The portable guide uses `$HOME` for local paths and omits the chat client's memory citation footer. The byte-for-byte original is in the local archive at `archive/2026-12-14-swarm-riding.md`. The archive is excluded from Git. New evidence and corrections belong in dated notes so the original findings remain identifiable.
