# Should a replacement start the job again?

December 15, 2026 · SW-05 · Supports “Claims, interruptions and recovery” in `operation.md`.

**Our synthesis.** The deciding question is what two attempts could do to each other. Keep one writer when either attempt could overwrite the other's checkpoint. Independent checks can overlap when the time saved justifies the cost and the lead can reconcile both results. A timing comparison can need exclusive capacity even with separate outputs. We inspected the pinned trees below without running upstream code.

## Goempo's surviving replays and a later rollback

https://github.com/gakonst/goempo/tree/1e6bc8be2d4563e5fb9f62d864d6fc1d85dad794

**Team report.** A server restart at 04:00 UTC on November 17 dropped agents while background replays continued. The team reports respawning workers at 04:05 and 05:00, including the climber responsible for long replays. Runs had logs and result JSON. The timeline puts disk checkpoints at 04:06. It leaves open which processes survived and how replacements found them (`docs/HOW-IT-WAS-BUILT.md:53-75,139-146`).

**Reported rollback.** At block 35,816,049 a state root disagreed with the reference. The bad state had reached disk. The team returned to checkpoint 35,500,000 and replayed with corrected runtime files. The final score names `10eefed` at height 49,399,999. The retrospective and progress log credit seven successive binaries carrying state forward without reference corrections. Qualifying the final binary over the entire range would require a fresh replay (`docs/HOW-IT-WAS-BUILT.md:83,115`, `FRONTIER.md:160-162`, `FRONTIER.jsonl:27-28`).

**Source check.** On resume the pinned replayer compares a nonzero saved head's root with the cached block. It skips the final flush after a commit or state root failure (`cmd/goempo-dev/replay_store.go:45-75,109-130`). An interrupt can stop the loop below target with no mismatch and exit zero. Check the fresh result's `height`, `target` and `mismatch` against the assignment (`cmd/goempo-dev/main.go:10-31`, `cmd/goempo-dev/replay.go:33-42,101-149,185-203,236-261`).

**Capacity.** The team reports the last replay leg on four cores. For a separate speed comparison it interleaved runs on the same eight hardware threads of a shared build host with fresh copies of the starting state. Running the pair concurrently would change the test (`FRONTIER.md:162`, `docs/METRICS.md:73-80`).

## How one Nanocode check could run twice

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Source walkthrough.** Take the `agents_board` simulation in `bin/nanocode-sim/cfo.sh:173`. Assume a supplied `--tasks` file with just `pass/agents_board/0` and `pass/agents_board/1`, one seed each, two remote hosts with one leased core each and no timing history. Line numbers in this example refer to `scripts/fanout`.

1. **Launch.** The controller takes `nc-build` leases, ships or reuses the simulator and script, then starts a guard and worker over SSH. Equal costs split the seeds across the hosts. Each worker streams a result by task ID. A pass job succeeds on exit zero (83–93, 114–179, 405–455, 458–540, 649–661).
2. **If a lease renewal fails,** the controller stops the local connection process group and excludes that host from retries. The remote guard tries to stop the worker session on input closure or heartbeat timeout. Another host can pick up missing IDs. A reported failure, including a task timeout, already counts as received (121–138, 197–248, 377–383, 544–561, 585–607).
3. **If a worker is merely slow,** the same retry can create a duplicate. Suppose seed 1 passes and its worker exits while seed 0 is running. Half the hosts are idle, so the controller can send seed 0 to the freed host (582–607).
4. **Verdict.** If the second copy passes first, both IDs now have results. Collection ends. The run can report green even with the original failure queued behind that pass. Given both rows, the merger keeps the failure. Missing IDs fail the batch. The controller writes its optional results file only after collection, so it can crash before saving any rows (290–318, 596–617).

**Why supply the tasks?** The manifest builder skips `pass:16` and would fail converting the suffix of `canary:16:16` to one integer before printing tasks (`scripts/fanout:251-287,458-469`, `bin/nanocode-sim/cfo.sh:182-183`). The regular `scripts/check` follows a different path. With `CARGO_BUILD_JOBS` unset and the host listed by `nc-build`, it requests 16 cores by default and can settle for fewer. Its Rust engine parses the extra fields and launches local simulator processes (`scripts/check:28-68`, `crates/runtime/build-opt/src/check.rs:284-335`, `bin/nc-build/src/check.rs:506-544`).

## Which claim does the replacement hold?

**Admission.** The simulator uses a scripted model and posts `hosted-0` with no dependencies and the label `dispatch=subagent`. Even a failed worker can satisfy its placement check (`bin/nanocode-sim/src/agents.rs:316-327,768-852,2786-2816`). The hosted defaults allow four agents per member and eight per project. The registry can refuse or queue a spawn at a configured limit on child turns. This fixture uses the unlimited default (`crates/runtime/subagents/src/hosting.rs:17-69`, `crates/runtime/subagents/src/lib.rs:60`, `crates/runtime/subagents/src/tools.rs:1155-1179`, `crates/runtime/subagents/src/runtime.rs:5732-5737`, `crates/runtime/subagents/src/capacity.rs:64-90,107-139`).

**Launch precedes the work claim.** For ready, unassigned `hosted-0`, the dispatcher can claim a separate launch record, `dispatch/hosted-0/0`, and start the child (`crates/core/dispatch/src/lib.rs:213-242,394-435,487-519`, `crates/runtime/dispatcher/src/lib.rs:332-370`, `crates/runtime/subagents/src/pool.rs:95-125`).

The host then tries to claim the task. It can submit the holder's output on completion or release the claim on interruption. If a worker disappears without release, expiry makes the task claimable while its phase remains `Claimed`. The host issues fresh claims only for `Open` and handles claimed tasks only for matching workers. A replacement could start without acquiring that lapsed task through this helper. This is a prediction from source (`docs/board.md:30-34,84-86`, `crates/runtime/subagents/src/pool.rs:137-165`, `crates/runtime/subagents/src/hosting.rs:309-417`, `crates/core/board-fold/src/stage.rs:34-45,76-81`, `crates/core/board-fold/src/lib.rs:504-540,629-700`).

**Who can stop what?** To cancel a board task, the caller must see it and either have management rights or be able to act as the poster of that task or an ancestor. The registry lets the root interrupt a subtree and limits child agents to their descendants (`crates/core/board-fold/src/access.rs:133-139,352-357,495-513`, `crates/core/board-fold/src/watch.rs:382-390`, `crates/runtime/subagents/src/task_tree.rs:95-109`, `crates/runtime/subagents/src/runtime.rs:3160-3169,9186-9206`).

The separate `nc-board run` launcher claims work before starting a command and renews every third of the lease. On renewal failure it signals its direct child and waits for exit. Detached jobs can survive. The build CLI tells operators to stop only jobs under their own lease. Giving back a lease removes its record. Stopping processes depends on the supervisor (`bin/nc-board/SKILL.md:22-55`, `bin/nc-board/src/cli.rs:1275-1339,1371-1465`, `bin/nc-build/src/cli.rs:39-41`, `crates/runtime/build-opt/src/slots.rs:960-969`).

Expiry permits takeover. Until another claim replaces it, the old ID can still pass the holder check. The launcher's default treats exit zero as done if the claim still holds. Its agent example releases unresolved claims instead. These rules govern the board. They cannot establish that a patch is current or that the requested work finished. See the claim checks above and the [earlier incident history](2026-12-14-git-history.md#two-integration-failures-visible-in-git), which leaves the actor unknown.

## What a restored session can tell you

Nanocode's delegation guide describes how a runtime with durability enabled can resume children from checkpoints and retain accepted replies (`crates/runtime/subagents/src/runtime/restore.rs:70-100`, `crates/runtime/subagents/src/durable.rs:1759-1769`).

https://nanocode.xyz/docs/guides/subagents

The remote execution report describes a disconnect mid-command leaving the outcome unknown. The Hand router distinguishes refusal before execution from uncertainty after dispatch. It can return saved tool output by session and call ID. This lookup lives in memory and a new router starts empty (`crates/runtime/hands/src/router.rs:67-102,214-305,474-499`).

https://nanocode.xyz/experiments/hands

**Limits.** We found no automatic path from hosted assignments through this router to `fanout`, no evidence Goempo used these components and no basis to reconstruct Tempo's private Pyramid workflow.
