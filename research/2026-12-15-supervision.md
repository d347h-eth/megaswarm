# Did the rider's correction reach the work?

December 15, 2026 · SW-09 · Supports [when the lead should interrupt the rider](../operation.md#when-should-the-lead-interrupt-the-rider).

**Our synthesis.** Interrupt the human when the swarm needs a decision outside its mandate. Interrupt a worker when waiting would spread the wrong decision or allow an action that would be hard to undo. For isolated patches, the lead can often apply the new rule at review. We inspected source without running either project.

## One ruling, two possible answers

Suppose a migration passes every test on new files but fails to open an old one. The rider settles the support question. **Read v1 and v2. Write only v2.** The lead holds integration, sends the old file to the parser owner and changes the reviewer's assignment from checking v2 round trips to checking both reads and the output format.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

Paths below start in `crates/runtime/subagents/src/` unless given from the repository root.

**How does the parser owner hear?** With board coordination enabled, `steer` finds one agent's current task and queues a message. As model calls start, the registry polls asynchronously. The worker acknowledges the previous batch and fetches the next. The coordinator counts new messages as delivered before the registry rechecks that the agent is running and attempts urgent delivery (`steers.rs:32-96`, `crates/runtime/board/src/steer.rs:38-75`, `runtime.rs:3574-3579,3666-3730,10185-10233`).

**Does urgency replace the assignment?** The board sends coordination context. The prompt tells the worker to keep its task. For the reviewer's changed mandate, the lead can use an authorized `delegate` message. The runtime checks authority and replaces the task text on delivery. Priority separately controls when to try delivery (`model.rs:239-251`, `tools.rs:2135-2166`, `runtime.rs:2932-2959,3032-3066`).

**If the correction reaches a working turn,** a successful urgent steer advances the instruction revision. A `submit_result` during steering or from an older revision returns `superseded`. The prompt asks for a revised submission without repeating side effects. A failed steer restores the old revision (`harness/turns.rs:19-84`, `runtime.rs:656-665,2545-2620`, `tools.rs:2094-2127`).

**If the correction arrives after the last poll,** the board still refuses a finish with pending messages. The subagent coordinator can satisfy that rule by draining and acknowledging messages in `heed_heard`, counting them as `unheard` and submitting the already completed result. The v2-only patch can survive the correction (`docs/board.md:32-36`, `crates/core/board-fold/src/lib.rs:680-688`, `board.rs:1343-1355,1402-1454`, `steers.rs:98-136`). The separate `Board::work` loop gives the step handler another chance to act on new messages before retrying a finish (`crates/runtime/board/src/tasks.rs:176-218`).

**If the lead cancels,** check the scope first. Closing a child can cancel its board task. Cancellation drops pending messages and propagates to unfinished children and dependents. The coordinator counts a completion it sees after cancellation as late. A permitted board reply can still add evidence to the cancelled task (`board.rs:1402-1407,1469-1497,1592-1624`, `crates/core/board-fold/src/lib.rs:705-707,1061-1073,1137-1164`, `crates/core/board-fold/src/steer.rs:188-206`).

**What would settle it?** Give any replacement the ruling explicitly. Have the reviewer open the retained v1 file on the combined revision, check the decoded values, save it and verify the v2 encoding. A late v2 round trip covers only part of the ruling.

## What the rider can infer from the interface

**Personal practice.** In “Experiment with new ways to interact.” (November 20, 2026), Georgios Konstantopoulos describes preferring an inbox that presents one decision at a time. The performance display is work in progress. The essay gives no comparison of supervision time.

https://www.paradigm.xyz/writing/swarms

https://github.com/paradigmxyz/centaur/tree/bddd52b7f4aa008427df1603b952d52085e85c57

**Which turn received the message?** When steering a Nanocode session, Centaur can return `Delivered` with a new execution ID if the running turn ended during submission. Its Slack bot can queue another turn after known non-delivery and excludes `delivery_unknown` to avoid answering twice. Check which attempt answered (`crates/centaur-session-runtime/src/lib.rs:2731-2774,2815-2854,3016-3025`, `services/slackbotv2/src/index.ts:1916-1924,2669-2696`).

**Which decision still holds?** In Centaur's documented release design the posting workflow continues. A click starts a separate review workflow. The test expects redelivery of that click to leave one run. Separate approve and reject clicks have distinct keys and can both be in flight after button removal. Before acting, check that the authorized decision still applies to this revision (`docs/pages/extend/workflows.mdx:228-245,268-313`, `services/slackbotv2/src/session-api.ts:626-664`, `crates/centaur-workflows/src/lib.rs:804-844`, `e2e/tests/workflows.test.ts:256-284`).
