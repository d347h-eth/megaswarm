# What did the next worker inherit?

December 16, 2026 · Supports [Keep the session, fork it or start fresh?](../coordination.md#keep-the-session-fork-it-or-start-fresh)

**Our synthesis.** A faithful summary can preserve misplaced priorities. Exact replay can omit an acknowledged ruling. Preserve the requirements and let a fresh investigator reconsider priorities.

## When did a restart help?

**Reported comparison.** On three selected ProgramBench tasks with two Sol generations, researchers resumed a solo agent with automatic compaction or started a chain of fresh sessions from the same code, clearing the conversation every three hours. All six comparisons favored fresh sessions after one hour. Five ended close.

The exception was GPT-6.1 Sol on `delta`. In one hour the resumed agent replayed syntax highlighting in 52 of 55 comparisons and passed no additional hidden tests. Two fresh sessions read the notes and manual, checked more features and passed 19 and 48 more tests. The focus had narrowed before compaction. At $153 total estimated cost using GPT-5.6 Sol rates, the fresh chains scored 91.7% and 89.3% against 82.5% for the continuation.

**What went missing?** Restoring only the workspace omitted a reference copy saved elsewhere. In four of eleven takeovers of solo work, a build overwrote the remaining reference. The authors restored the copy and verified it survived the reruns.

https://arxiv.org/html/2611.33893v1 (§§5.1 and 8, appendices B, E.3 and G.2)

**A narrower use for retention.** Nanocodex RLM keeps successful workers. Its instructions reserve follow-ups for malformed or inconsistent reports. The tool accepts another task by ID. Classification case `17000206` still failed with bounded inputs. The team reports success after clarifying the classification rules. The [full calibration](2026-12-15-evidence-reduction.md#when-the-records-need-judgment) missed its target. No comparison isolated retention.

https://github.com/gakonst/nanocodex-rlm/tree/36be57b5eeacbb57ef5c8b226043abf50f3df3a9

`src/config.rs:9-22`, `src/tools/spawn_agent.rs:158-212,327-366,419-451`, `THREAD_NOTES.md:280-281,313-376`.

## Does a fresh session give independent judgment?

**Configured rewrite.** TempoLang's `opus-rewrite` sets `inherit_history` false. The task itself suggests parallelizing execution. With Nanoevolve's external `wave`, the first worker of a fresh optimizer epoch starts from the best program. The prompt includes its report, any diff against the baseline and available analyst lessons before omitting the list of prior attempts. We found no delivered campaign prompt.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/nanoevolve.json#L63-L92

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/evolve/xe-1m/task.md#L22-L23

https://github.com/nanocodexyz/nanoevolve/tree/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864

`src/engine.rs:80-135,568-582,617-645,675-735`, `src/rotation.rs:339-348`.

## Can the brief lose a correction?

The remaining paths refer to Nanocode. Bare filenames use the preceding directory. We inspected source and test definitions and calculated the example without running upstream code.

https://github.com/nanocodexyz/nanocode/tree/7cf552eee843cf9b06a1258b0f3ab511665b9c13

**Which route?** The hosted board dispatcher budgets 8,000 estimated tokens at four bytes each for the brief alone. It tries to block a task if the brief fails. The pool supplies the text as the task. Direct `spawn_agent` uses its supplied task by default. The separate board policy for rewriting it starts unset. We found no Rust caller of `set_brief`.

`crates/runtime/dispatcher/src/lib.rs:17-20,373-393,446-460`, `crates/runtime/subagents/src/hosting.rs:34-43,96-105,273-312`, `pool.rs:95-106`, `board.rs:356-386`, `brief.rs:5-48`, `runtime.rs:3733-3740`, `tools.rs:1319-1329,1593-1606,1773-1822`, `bin/nanocode-sim/src/agents.rs:768-795`.

**Two states of one task.** Suppose task, labels and terms occupy 31,968 bytes. A pending instruction rendered as `\n# Steer 7 from lead\nRead v1 and v2. Write only v2.\n` adds 52 bytes. The builder refuses at 8,005 estimated tokens. Once a holder acknowledges through 7, the instruction leaves the queue. Unless recorded elsewhere, the ruling disappears from the next brief. The 32 spare bytes cannot hold the 38-byte omission marker. A longer optional parent goal or prior result can disappear with only an omitted-byte count, which the pool leaves behind.

`crates/core/board-fold/src/brief.rs:14-21,49-73,84-163`, `steer.rs:87-90,144-185`.

**Simulator coverage.** The board scenario compares repeated calls, snapshot restore and log replay. Mutations exceed the budget, drop a pending instruction or leak a marker in parent replies. The expected set excludes acknowledged instructions. These checks can all hold after the ruling disappears. The simulated fork size adds generated replies and omitted bytes to brief length.

`bin/nanocode-sim/cfo.sh:455-459`, `bin/nanocode-sim/src/board_brief.rs:200-209,259-276,307-380`.

## Which history survives?

**Fork and restart.** Direct spawn and `start_fork_agent` both tell the worker it has no inherited conversation. The Codex backend publishes a checkpoint before a model call. A fork copies the latest available checkpoint, including conversation. A correction still queued at that point can miss the fork. Both paths clear the parent's optional pre-compaction hook. Reopening an acknowledged fork without a recorded first turn fails the child because the inherited history is lost. The simulator expects zero prompts in that case.

`crates/runtime/subagents/src/tools.rs:924-927,998-1010,1061-1081,1214-1224,1319-1331`, `model.rs:312-322`, `crates/backends/codex/src/agent/driver/branch.rs:76-92,235-259,290-323,481-496`, `mod.rs:85-90,1466-1490`, `crates/backends/codex/src/model/run/turn.rs:912-934,1013-1061`, `bin/nanocode-sim/src/writeset/real_subagents.rs:2775-2779,3278-3332`.

**Compaction.** The Codex backend's local summary prompt asks for constraints and blocked work. Separate code retains selected recent messages within an estimated 20,000 tokens locally or 64,000 remotely. Tests expect local compaction to strip media and a remote overflow to exclude an older user message. The summary might still convey the information.

**One explicit obligation.** For an Astra 6.3 root in persistent mode, mid-turn compaction reconstructs a deadline reminder. The simulator checks the stored deadline before renewal and the new one afterward. Hiding the history from this helper would reset the deadline early. This checks reminder text. Enforcement and arbitrary task corrections remain unproven.

`crates/backends/codex/client/src/session/compaction.rs:22-57,352-392,445-480,884-1060`, `crates/backends/codex/client/src/openai/config.rs:321-326`, `crates/backends/codex/src/model/input.rs:263-310`, `crates/backends/codex/src/model/run/lifecycle.rs:175-195,501-510,569-588`, `turn.rs:958-974`, `bin/nanocode-sim/src/harness_bisect.rs:290-365`.

**What does reuse save?** Two simulator checks increment `cache_hits` after comparing sibling prompt prefixes or cache keys. With per-session keys, the fork shares its parent's key and the clean child has its own. Neither check measures provider reuse. Compare billed input, repeated probes, time and accepted progress on the same work. [Reducing logs in code](2026-12-15-evidence-reduction.md#what-one-script-can-do) changes what reaches the agent regardless of caching.

`bin/nanocode-sim/src/prompt_cache/runtime.rs:1239-1270,1293-1358`, `codex.rs:2132-2189`.
