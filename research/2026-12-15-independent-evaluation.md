# Would the judge catch a shortcut?

December 15, 2026 · SW-02 · Supports “Protect the decision” in `operation.md`.

**What may this judge decide for the swarm?** Our synthesis is to follow one obligation from the assignment to the final selection. Can the verifier establish independently what work was required, what the candidate actually did and whether the selector saw that verdict? A check that answers only part of the question can still guide a writer. Reserve the remaining decision for another check or an accountable reviewer.

**Would a cheaper shortcut win?** Hold the worker's apparent success fixed and change the observed effect. Then remove a required input or result. The verifier should reject the wrong effect for the expected reason and the selector should withhold approval when evidence is missing. If full evaluation is expensive, try these controls on one representative case before dispatching a wave.

This follows up on §10 of `research/2026-12-14-swarm-riding.md`. We inspected source and published accounts without running upstream code.

## One transaction, three recipients

Tempo asks for 0.01 tokens per recipient in one testnet transaction. The worker gets the prompt and runtime and writes the project in `/app`. Tempo says it withholds the public reference solution from workers. That solution reads the list, creates and funds a sender, builds one call per recipient, waits for success and writes the payer and transaction hash.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/transfer-batched/instruction.md#L4-L53

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/transfer-batched/solution/src/index.ts#L17-L48

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/README.md#L19-L42

**What crosses the boundary.** The task specifies a separate verifier environment that receives `/app` excluding `node_modules`, plus the agent trajectory. The verifier removes old output, records the starting block and runs installation and the submitted script with inherited environment variables. Write protection for verifier files and logs against that submitted process remains unverified.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/transfer-batched/task.toml#L1-L40

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/index.js#L31-L109

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/submission.js#L30-L66

**Wrong answer.** Paying just two recipients can produce valid JSON and a successful receipt. The verifier requires a later block and the reported sender, then checks both calls and transfer events for the configured token, recipients and amount. A missing call fails. The upstream one-recipient test goes further. It holds the request fixed, expects acceptance for matching delivery and rejection when the event shows a different recipient.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/tempo.js#L37-L63

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/cases/transfer-batched.js#L9-L78

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/test/transfer-batched.test.js#L34-L85

**Remove the expected work.** The task supplies three distinct recipients. If `TEMPO_RECIPIENTS` is absent or an empty string, the verifier defaults to an empty list. Both `every` checks succeed without examining a payment. The reference rejects an empty list, while a partial batch with an otherwise valid result and fresh receipt could qualify for a positive reward. This is a configuration risk. We found no evidence of worker control over that setting or of this happening in a run.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/config.js#L4-L54

## Follow the verdict into the report

**Check both status and score.** Limits are 900 seconds for the worker, 300 for the verifier and 180 per submission command. When the grader records a command timeout or missing submission output as a zero reward, the shell check exits 1. The outer Python wrapper sees the scores file, writes zero scores, skips quality grading and exits 0. The suite guide says missing quality configuration produces no reward. The wrapper and tests specify a file containing zero scores and exit 1, just as for a grader failure without internal scores. How Harbor handles that exit or a killed verifier remains unverified.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/tempo/verifier/src/result.js#L65-L73

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/transfer-batched/tests/correctness/verify-tempo.sh#L37-L73

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/transfer-batched/tests/test.sh#L1-L9

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/global/rewardkit-lib/stable_bench_rewardkit/tempo/verifier.py#L45-L92

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/tasks/tempo-v1/README.md#L43-L51

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/tempo_reward_schema_test.py#L56-L122

**Check for fallback scores.** After functional success and successful grading, correctness is one and reward averages the static code and aggregate quality scores. The exporter uses correctness for a Tempo pass, falling back to primary reward if correctness is missing. A lone reward of one could therefore count as a pass in a malformed record.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/shared/global/rewardkit-lib/stable_bench_rewardkit/common/tempo_reward.py#L23-L36

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/export_results.py#L966-L991

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/export_results.py#L1253-L1254

**Reconcile planned IDs.** The exporter counts parsed trials. In a hypothetical pair, losing the failed result file raises the reported pass rate from 1/2 to 1/1. The production launcher requests up to four retries by default. The optional export flag `--replace-errors` can replace execution errors one for one with later matching trials.

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/export_results.py#L1750-L1779

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/export_results.py#L1500-L1579

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/export_results.py#L1430-L1465

https://github.com/tempoxyz/tempo-evals/blob/dc04576312835b6f9060abca42be8e57f7fb427f/scripts/run_benchmark.py#L978-L1003

## What to check in other runners

**Coverage.** Nanorust classifies partial native execution as `ok` and records skipped targets in the detail. If every target matters, require that detail.

https://github.com/nanocodexyz/nanorust/blob/e14ead20c838ed6e62a6a0d3bb73130e58c636b8/bin/nanorust-sim/src/ir/check.rs#L233-L251

**Permissions.** Nanoevolve's staging step restores tracked edits outside permitted prefixes and in protected paths. With a snapshot, scoring checks the harness and watched paths for changes. Removing an assertion in an editable test can leave the diff scanner's count of test markers intact.

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/worktree.rs#L86-L109

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/evaluate.rs#L67-L102

https://github.com/nanocodexyz/nanoevolve/blob/008d6df3d7333a3adafb9ef68c57fb6ec7e0e864/src/guard.rs#L79-L136

**Retries.** Nanoeval can retain a valid reward after an agent timeout. A verifier timeout discards it. Its authors report a scripted local run with 7 passes in 24 attempts. On retry, 4 of 10 failures and 1 of 7 errors passed. Their combined comparison replaced the retried rows, yielding 12/24 after 41 attempts. The combined view also excludes the original costs of replaced attempts. Nanocode's instructions separately require counting every attempt and rerunning a whole arm on one build to replace a score.

For a lead asking which cases still need work, the latest results can guide reassignment. For a lead comparing swarm strategies, preserve the first attempts and all costs. The five additional successes show what retries recovered in this example. They establish no improvement in first-attempt performance.

https://github.com/nanocodexyz/nanoeval/blob/e6180b8ab86b78a77760545524cea34925d9c53a/src/Verdict.ts#L167-L223

https://github.com/nanocodexyz/nanoeval/blob/e6180b8ab86b78a77760545524cea34925d9c53a/src/Result.ts#L106-L111

https://github.com/nanocodexyz/nanoeval/blob/e6180b8ab86b78a77760545524cea34925d9c53a/src/Compare.ts#L149-L161

https://github.com/nanocodexyz/nanoeval/blob/e6180b8ab86b78a77760545524cea34925d9c53a/src/Compare.ts#L168-L245

https://github.com/nanocodexyz/nanoeval/blob/e6180b8ab86b78a77760545524cea34925d9c53a/DECISIONS.md#L3363-L3377

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L39-L48
