# Who can turn a worker's report into a decision?

December 15, 2026 · SW-06 · Supports [“Where should delegation stop?”](../coordination.md#where-should-delegation-stop).

**Our synthesis.** Suppose a writer asks a helper to reproduce a migration failure on an old file. The writer can use the answer immediately. If compatibility determines whether to release, have the release owner commission the final check. Follow both the assignment going to the helper and the action triggered by its reply.

We inspected the pinned sources below. The migration is an illustration. We ran no upstream programs and observed no deployed grants or publication events.

## Can the writer change the review?

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

Paths here start in `crates/runtime/subagents/src/` unless given from the repository root.

**Dispatch.** When `spawn_agent` starts a child immediately, the registry places the helper under the calling writer. The writer supplies the task and output schema. With budgets enabled, the runtime rejects a requested child budget above the smallest recorded limit on the caller or its ancestors (`tools.rs:1138-1166,1283-1335,1611-1638,1799-1832`, `runtime.rs:2634-2654,5982-6004,6048-6056`).

**Control.** A registered writer can replace the helper's assignment with a delivered `delegate` message. The same operation targeting a sibling fails the descendant check. The registry lists agents across the tree and can include completed outputs. Moving the judge to a sibling prevents this reassignment while leaving peer reports visible (`task_tree.rs:95-109,152-161`, `runtime.rs:2763-2784,2862-2878,2932-2947,3032-3050`, `tools.rs:2478-2500,2556-2585`).

**Return.** The child's `submit_result` checks the active turn, instruction revision and output schema. At completion the runtime can also accept a final message that fits the schema. The writer can receive the completed output through `wait_agent`. Neither path opens the old file to verify the claim (`runtime.rs:2505-2580,3108-3122,9612-9641,9676-9689`, `runtime/lifecycle.rs:163-193`, `tools.rs:444-463,2699-2714`).

**Which rights travel together?** `RootAgentAuthority` rejects registered children. The operator's budget control uses its own root check (`authority.rs:36-46`, `runtime.rs:5908-5914`, `runtime/focus.rs:116-124`, `runtime/focus/control.rs:29-39`). The optional board coordinator records claims and finishes under one identity, the principal `nanocode:subagents`, with a profile per session. When the coordinator charters a fresh board, that principal owns it (`runtime.rs:3645-3664`, `board.rs:42,163-174,307-314,761-778,1050-1054,1071-1089,1438-1454,1609-1624`).

The board checks `Manage` to grant rights and `Label` to claim or finish work. The owner's profiles share its channel permissions. Finishing still requires the current claim and an actor representing its holder. If both use profiles, the names must match ignoring case (`crates/core/board-fold/src/access.rs:133-140,318-349,376-395,418-423,466-494,572-598`, `crates/core/board-fold/src/lib.rs:629-635,680-688`).

**Instructions and team practice.** The child prompt warns of a shared workspace and asks agents to preserve peers' edits (`model.rs:282-293`). Nanocode's `AGENTS.md:31-35,39-49` calls for concurrent direct pushes and separately requires reviewed changes to scoring. [Goempo reports](../coordination.md#lead-and-designated-owners) that only its lead published externally. The actual access of each worker remains unverified.

## Can a worker publish through its reply?

https://github.com/paradigmxyz/centaur/tree/bddd52b7f4aa008427df1603b952d52085e85c57

**Caller.** Centaur's scheduler and workflow tests illustrate a scheduled summary of open incidents. For an author-owned task, the scheduler checks the destination and supplies the author's principal and channel. A separate branch supports a channel principal. The workflow limits API starts to Console. The scheduler starts runs in process (`crates/centaur-console-db/tests/scheduled_tasks.rs:264-292`, `crates/centaur-console-db/src/scheduled_tasks.rs:164-170,280-345`, `crates/centaur-api-server/src/scheduled_tasks.rs:21-31,55-64`, `crates/centaur-api-server/src/routes.rs:1417-1431`, `workflows/console_workflow.py:8-11`).

**Child.** The workflow passes the principal to `ctx.agent_turn`. The prompt tells the agent to avoid creating or changing schedules. The runtime resolves the named principal and the store rejects a different binding on the same session (`workflows/console_workflow.py:20-33,145-178`, `crates/centaur-workflows/src/lib.rs:3335,3394-3416,4141-4185`, `crates/centaur-session-runtime/src/lib.rs:1323-1335,1420-1427`, `crates/centaur-session-sqlx/src/lib.rs:1776-1815`).

**Consumer.** A failed or cancelled execution returns an error. On success the workflow retains the execution ID and text. A trailing `NO_UPDATE` suppresses delivery. Otherwise the workflow sends the text or a notice of an empty response to Slack. Its test expects the agent result followed by the post. This path gives the agent control over content without an independent approval step (`crates/centaur-workflows/src/lib.rs:3922-3960,4187-4230`, `workflows/console_workflow.py:45-76,179-208`, `workflows/tests/test_console_workflow.py:78-128`).

**What changes with several judges?** Centaur's `ctx.run_agents` creates distinct session keys and returns individual outcomes. Each turn can name a principal. The workflow host has its own optional principal setting. Centaur documents direct grants and grants inherited through roles. Separate reviewers can still have the same permissions (`docs/pages/extend/workflows.mdx:88-103,133-187`, `docs/pages/security.mdx:106-110`, `crates/centaur-workflows/src/lib.rs:239-253,280-293,3561-3625`).

**A different design.** Centaur's release example gives the receiving workflow responsibility for checking the approver and action before requesting deployment (`docs/pages/extend/workflows.mdx:228-245,268-294`). That is a documented example. For a real release, look for the check tying that approval to the exact build and destination before letting a report trigger publication.
