# A first ArtGod swarm exercise

**Goal.** Determine whether a small group can find a missing observation in an existing recovery test faster or more reliably than one developer working with a single agent. Use saved evidence. No VM, new service, code change, or paid search campaign is needed to try the method.

## Why choose the deep-fork case?

A local ArtGod node has committed history through block 108 on branch A. A provider offers a conflicting branch B through 110. The node cannot establish a supported common ancestor. It must retain the existing owner and sale, keep the recovery obligation pending and avoid appending new realtime history above the retained cutoff.

An agent can see the correct owner and sale in the UI and still miss an invalid stored header. An agent can also find a clean database simply because the critical request never arrived. The exercise tests whether the participants distinguish these cases.

### Inputs

At the December 14 review, the active worktree for `feature/deterministic-system-testing` was `$HOME/projects/artgod/tmp/worktrees/deterministic-system-testing`. The worktree head was `650a783e`. Main was `db699ed6`. If the worktree moves, locate it with `git worktree list` from the ArtGod repository. The saved run directories are local to the worktree. A fresh clone might contain only the source and documentation.

Use the following paths relative to that worktree.

- `docs/indexer/06-reorg-handling.md` describes how the node handles a disagreement.
- `docs/development/07-deterministic-system-testing-scenarios.md` defines the workbench's promised observations.
- `scripts/simulation/guest/refused-proof.mjs` makes those observations in the running guest. Its companion `scripts/simulation/guest/refused-proof.test.mjs` exercises the assertions with controlled inputs.
- `scripts/simulation/run-evidence.mjs` contains `readRunEvidence`, the existing reader for reported checks, coverage and retained guest events.
- `tmp/dst-grill/vm-verification.json` and `tmp/dst-grill/round2-verification.json` identify the two cohorts. Use the recorded guest source for each.
- `tmp/simulation-qemu/run-DZq5Ws` and `tmp/simulation-qemu/run-9csYBq` contain the two executions to compare. Use `yarn simulation inspect --run <run-directory>` from a prepared worktree to read an existing execution. Inspection does not start a replay.

If the receipts are unavailable, report a source-only assessment. If a check cannot be reached, record that explicitly.

## Paste-ready assignment

Give this block to a fresh lead session. Keep the answer key below out of the worker prompts if using the case for calibration. The historical material is public to anyone with the worktree, so this is a practice case.

```text
Work read-only on ArtGod. Use one lead and at most three independent
read-only subagents. Do not create worktrees, write files, start processes
under test, change inputs, contact a marketplace or run a VM.

Compare the retained refused-deep-fork executions run-DZq5Ws and
run-9csYBq from the deterministic system testing worktree. Determine what
each establishes about refusing an unsupported chain replacement.

Worker A reads the domain contract. Before looking at the run verdicts,
state which committed effects must remain, which must be absent, and what
evidence would establish a fair opportunity for the failure to occur.

Worker B reads the retained records. Identify each guest source, the
observation boundaries reached, retained recovery obligations and every
kind of durable state above the original cutoff. Keep the original
verdicts unchanged. Report any missing evidence separately.

Worker C compares the evaluator and production changes. Find the smallest
wrong behavior that could have passed the earlier check. Determine which
new assertion detects it and whether a legitimate operation nearby is
still permitted. Distinguish controlled assertion tests from real runtime
evidence.

The lead reconciles these answers. Return one finding per underlying
failure class. For each finding give the earliest distinguishing event,
the source and run identifiers, what a user could observe, and the next
experiment only if an unresolved question remains. Stop after one pass.
```

## How the lead judges the answers

Ask the lead to separate five questions.

1. What did the provider actually deliver? A planned response, an opened barrier and a completed request are different events.
2. What did the database retain before and after the refusal? Include durable obligations that are still waiting to run.
3. Which state could be wrong despite the final HTTP response looking correct?
4. Which stronger checks would reject the old observation? Can the old evidence establish their preconditions?
5. What ordinary case would a simplistic fix break? Verify that sparse historical repair and legal recovery on a new chain remain possible within their contracts.

A useful result identifies a failure that the single-agent control missed, improves the precision of the evidence, or shortens the time needed to reach the same defensible conclusion. Additional prose and duplicate findings earn no credit.

## Answer key from the retained records

**Earlier execution.** The source was `12a15b51`. In `run-DZq5Ws`, the retained head was A108 and one recovery remained in `awaiting_ancestor`. The post-refusal observation contained a header, a collection coverage row and a pending canonical check at 110. There were no transactions, transfers or activities above 108. Its original check passed. The earlier evidence does not include the newer list of completed replacement requests.

**What changed.** Commit `62949de1` added checks for skipped recent predecessors and blocked realtime commits while ancestor verification was pending. Commit `cfa60797` required two distinct completed replacement-tip reads and excluded records above 108 across six categories. The scenario tests deliberately supply a stray header, coverage row, pending check or unfinished recheck. Each tests the evaluator's response to a particular defect.

**New execution.** In `run-9csYBq`, guest source `cfa60797`, the retained record identifies ten distinct completed B110 requests. All six categories are empty above A108. One recovery remains pending. The scenario identifier stayed `artgod-refused-deep-fork-v1` across both executions. Preserve both results. A shared name is insufficient to show equivalent coverage.

**Qualification limit.** The follow-up receipt identifies six guest pairs, comprising substrate qualification and five named scenarios. I independently checked the six report hashes, the record and replay serial hashes, the guest revision, and the reported statuses through the existing evidence reader. Substrate checks passed 8 of 8 and scenario checks passed 27 of 27. Disk parity is the runner's recorded result. I did not recompute disk images or launch fresh guests. The earlier Sync crash remains unexplained. The receipt also reports two backend test failures reproduced at the comparison revision. This sample does not establish full-suite or release qualification.

## Deciding whether to expand

Run a single-agent control with the same evidence, context allowance and time limit on a comparable case. Record elapsed time, spending where available, reviewer minutes, distinct verified findings, wrong claims, missing evidence and duplicate work. Use fresh sessions and alternate the order of the two approaches on several cases before drawing a productivity conclusion. Keep worker count and QEMU concurrency as separate decisions.

If the group repeatedly finds missed observations, give it a genuinely new case. A good candidate after the relevant branches are integrated is an OpenSea order observed around UTC midnight through both a snapshot and a stream. Have one worker derive the expected historical day from the first admitted evidence, a second follow the durable pending work across restart, and a third check the public listing history separately from today's winning price. Use the existing domain tests to eliminate already covered variants. Add a VM history only where a production interaction remains unobserved and its implementation is authorized.

If the group only repeats the same evidence, keep a single investigator on that task. If everyone gets stuck at the same missing observation, improving that observation is the next useful assignment.
