# Deterministic simulation comparisons

## DST-29 — Antithesis as an external execution environment

**Which check earned the result?** Our synthesis is to test the judge locally on a valid history, then change one outcome to violate the promise. If both pass, investigate what the judge missed. Consider hosted exploration when the remaining question is which ordering of real processes and permitted faults can produce the disputed history.

### What changed during the rqlite campaign?

**Antithesis report, September 25, 2026.** An agent inferred properties, configured three voters and a read replica, tracked acknowledged writes and checked reads. Antithesis scheduled workloads under network faults and crashes and offered logs and replay. The agent revised planted defects, workloads, checks and fault settings.

The authors report 19 injections over 46 runs of 15–60 minutes each, about 24 cumulative hours against a 100-run ceiling. They count 11 of 13 properties falsified, three only after changes to drivers or checks.

https://antithesis.com/blog/2026/mutation-testing/

**Our recount of the interactive results.** Four properties show a catch on the first displayed attempt and eleven on the last. The 42 attempts reference 19 variants and 39 distinct run IDs. Three runs appear under two properties each. The diagram alone cannot verify the 46-run total.

- **Workload.** With variant `m06`, run `9acfb172` caught disagreement between replicas while the intended snapshot check never ran. After the driver tracked which nodes rebuilt, `25453b1a` showed the variant's marker in the failing history. Four nodes, one rebuilt, held three versions of the data.
- **Judge.** For `m13`, doubling the duration yielded 7,627 passes (`7c829c2f`). In `96ae333c` a new internal check comparing announced and stored progress failed 1,652 times. Both original external checks still passed, 474 and 314 times. That comparison alone cannot show a client lost an acknowledged write after failover.
- **Two unresolved claims.** Five targeted reads returned HTTP 503, leaving freshness open. Testing durability after cluster loss remained inconclusive because container kills still allowed disk writes to finish. The authors suggest storage faults.

### What should another agent accept?

**Published instructions, September 23, 2026.** Antithesis suggests one agent per property to predict failures. It requires a causal explanation and evidence that the variant's marker preceded the failure in the same history. If only variants changed, rerun those variants. Changes to the application, workload or checks require a fresh baseline and a full sweep. The report template separates catches after assertion changes. These instructions cannot establish which steps the campaign followed.

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/static-validation.md#L92-L114

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/sweep-and-verdicts.md#L207-L240

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/sweep-and-verdicts.md#L282-L293

https://github.com/antithesishq/antithesis-skills/blob/1fd8470d36a9629a75bda4619a5589d679a40d7c/antithesis-mutation-testing/references/evidence-and-report.md#L257-L261

**Tempo at `7587e586`.** In [DST-14](tempo.md#dst-14--antithesis-and-reth-state-root-checks) the command can succeed after the server rejects a proof request. In [DST-15](tempo.md#dst-15--antithesis-and-multi-node-zones) the check matches payments to ledger entries by recipient and amount. The host can pause instrumented threads. The project still needs to show which proof the judge checked or which request a payment satisfied. Tempo's workflows specify image publication. Neither launches a hosted run.

**Proposed handoff.** Have an independent verifier freeze the original check and reserve a second faulty case. Let an explorer vary the workload and return image digests, configuration, run ID, replay reference, fault order, inputs, observations and first failing assertion. The verifier replays on the same build and investigates the first differing event. If the check changes, compare both versions on the same histories. Keep the regression and test the reserved case before crediting broader detection.

We reviewed the report and source only. Raw histories, platform internals and any advantage from parallel agents remain unverified.
