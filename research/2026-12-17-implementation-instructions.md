# Did the writer and reviewer get the same rule?

December 17, 2026 · Evidence for [what each agent sees](../coordination.md#which-implementation-rules-reach-each-role).

**Our synthesis.** Before sending the same correction to several writers, compare what one writer, a reviewer and the agent making repairs actually received. They can agree on the project revision and still apply different rules. A second request with new instructions can still point to a completed review.

We inspected instructions, Git history, source and test definitions. We ran no upstream code and observed no live sessions. The checks proposed below are ours.

## Which review comments should change future assignments?

**Start with a repeatable decision.** Tempo reports building its Rust skill from 1,803 human review comments over three months across Tempo, Zones and Reth. We verified that the commit added the skill and made `CLAUDE.md` and `.claude/skills` symbolic links to `AGENTS.md` and `.agents/skills`. We could not verify the comment count or the effect on review effort. The root guide directs both writers and reviewers to load the skill.

https://github.com/tempoxyz/tempo/commit/8a4b2ff0069ccac5c180c058edf616dcc1a03b8e

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/AGENTS.md#L5-L7

**Preserve the exception.** A later commit says one failing case hid subsequent results. It changed the skill and 50 Rust files without changing the root guide. We counted paths in the parent diff with rename detection off. The skill tells agents to separate independent cases and keep together steps that share state or an expensive setup. We matched the resulting skill to the December 12 checkout by Git blob ID. Splitting a sequence can destroy the shared state needed to expose a failure.

https://github.com/tempoxyz/tempo/commit/f2513d6000427ca551e558de2b127f61c4a375fe

https://github.com/tempoxyz/tempo/blob/c4e6bd50f78e30d66920787ca54aad77da151231/.agents/skills/tempo-rust-style/SKILL.md#L77-L91

See `crates/chainspec/src/network_identity.rs:71–90` for independent cases and `crates/zones/node/tests/it/network_chaos_e2e.rs:868–897` for one account used across outages. Give a new reviewer a failing group of independent cases and a valid shared sequence without the writer's explanation. Check whether the reviewer preserves the exception while catching the original mistake.

## Can each worker find the governing instructions?

**Follow ownership across directories.** Centaur gives service instructions precedence within a service. Its API guide requires persisting state changes before reporting them. The implementation lives under `crates/`, outside the guide's `services/api-rs/` subtree. A lead dividing work by file path alone could omit the rule for both the writer and the reviewer. The shared service guide asks for checks on both sides of a changed contract or one that crosses it.

https://github.com/paradigmxyz/centaur/tree/bddd52b7f4aa008427df1603b952d52085e85c57

`AGENTS.md:3–7,29–30,63–70`, `services/AGENTS.md:3–12,21–23`, `services/api-rs/AGENTS.md:5–16,24–34`.

**Try the actual launch directory.** Nanocode's native Codex backend without a supplied execution environment selects project instructions along the path from the Git root to the workspace. With Nanocode's root as the workspace, this lookup would miss the guide under `crates/patches/psh/`. That guide tells the agent to run its checks **from the root**. Give the worker the guide separately. Changing the working directory to find it also changes how its commands run.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

`crates/patches/psh/AGENTS.md:1–18`, `crates/core/home/src/project.rs:50–59,81–119,135–153,168–177`, `crates/core/home/src/scoped.rs:3–7`. Under `crates/backends/codex/src/` see `agent/context_source/native.rs:88–97`, `agent/context_source/agents_md.rs:12–26` and `model/run/turn.rs:600–635`.

**A fresh worker can inherit old guidance.** Two sessions in the same process can share a cached result for 15 seconds if both use the same workspace path, even after a file changes. A continuing session can reuse the selected text without consulting that cache again. An agent can still read the current file explicitly.

`crates/core/home/src/instructions.rs:19–20`, `crates/core/sync/src/map.rs:91–99,150–163`. Under the same Codex directory see `model/context.rs:58–83` and `model/run/turn.rs:502–512,585–608,677–681`.

## What happens when a lead customizes several roles?

At the Centaur revision above, the GitHub bot takes separate instructions for issue work, review and repairs after review. A custom issue or review prompt **replaces** that role's default. Extra guidance for the repair agent **precedes** the built-in action. The session request places the resulting text before the specific task in a user message.

Setting the review and repair prompts to a request for evidence alone would remove the reviewer's default prohibition on pushing. The repair agent still gets the built-in instruction to push. Neither prompt establishes [actual permission](../coordination.md#where-should-delegation-stop). Compare the assembled messages for the actions each role must perform or refuse.

Under `services/githubbot/src/` see `issue-manager.ts:116–145`, `review.ts:152–182`, `review-prompt.ts:27–33`, `pr-manager.ts:652–683,714–725,748–749`, `turn.ts:185–215,431–444`, `session-api.ts:213–226,513–539,780–827,861–876`.

## Did the corrected review run?

**Predicted from Centaur's sandbox path.** Suppose a new review request for the same pull request and commit has a new webhook delivery ID and revised instructions.

1. The bot can accept the new delivery. The execution key still names the same review thread and commit, regardless of prompt changes.
2. For an existing execution with a nonempty saved request, the store preserves the original input. If still queued, the runtime reloads it. If already complete, the runtime returns the previous execution.
3. Before releasing dependent work, check the execution ID and the rule behind the verdict. If a new decision is required, commission a distinct authorized review and [retire the obsolete verdict](../operation.md#when-should-the-lead-interrupt-the-rider).

The storage test repeats one key with different input and expects to retain the original request. It uses a Slack example and can skip without a store. We found no record of this happening on a pull request. Centaur routes Nanocode sessions separately.

https://github.com/paradigmxyz/centaur/blob/bddd52b7f4aa008427df1603b952d52085e85c57/crates/centaur-session-runtime/src/lib.rs#L2271-L2350

`services/githubbot/src/review.ts:49–55,98–104,126–143,259–295`, `services/githubbot/src/session-api.ts:513–539`, `crates/centaur-api-server/src/routes.rs:315–316,892–922`, `crates/centaur-session-sqlx/src/lib.rs:473–517,2778–2847`.

## Where does a temporary exception end?

Commonware's [StateLens draft](2026-12-16-invariant-discovery.md#what-should-each-reader-return) suspends specified repository conventions for a disposable experiment. The scenario writer may expose state for observation. The controller keeps replay and the verdict. Any proposed production change would need a separate assignment under the project's normal rules.

A test comment describes a generated scenario that placed a block directly in a replica's buffer, bypassing the required channel, and reported success. The tests check for prohibitions in both the common prompt and the subsystem instructions. They cannot establish that a generated scenario complies. Give the reviewer the actual diff and require evidence of how the state was reached.

https://github.com/commonwarexyz/monorepo/blob/69a9aaa00eb42e809b51dc4acbf35709695dfad5/statelens/scripts/test_statelens.py#L2326-L2358

Under `statelens/` see `prompts/synthesize.md:14–22,109–121,368–378,472–474`, `prompts/subsystems/marshal-synthesize.md:165–173` and `README.md:556–560`.

The controller saves the combined prompt and supplies it as the agent command's input. A prompt-only change can leave the reported campaign base unchanged. Compare the saved instructions for the actual attempts before interpreting different outcomes as differences between agents.

`scripts/statelens.py:1017–1022,1045–1051,1100–1103,9528–9539,9619–9651,10543–10587,10788–10790` and `scripts/test_statelens.py:10535–10548`. The fixture changes documentation. The prompt change is our inference from the same path check.
