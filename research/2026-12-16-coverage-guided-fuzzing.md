# What should the swarm do with new coverage?

December 16, 2026 · [Adversarial verification](../methods/adversarial-verification.md#turn-evidence-into-assignments) · [Parallel investigation](../methods/parallel-investigation.md#dispatch-one-pass)

**Check which behavior ran before funding another worker.** In coverage-guided fuzzing, one runner can distribute the search for inputs that exercise new branches. We recommend adding an investigator when they can independently test a different claim, such as whether the checker would catch a formatting error.

We inspected TempoLang's source, fixtures and history. No upstream code ran. Source paths use this revision. `json.tl` means `src-tl/tests/fuzz/json.tl` and driver references point to `fuzz/libafl/src/main.rs`.

https://github.com/tempoxyz/tempolang/tree/2bf936ba925554f72f92a017c396aa3cfaeee8b7

## Did the test exercise the writer?

We counted 358 seed files across ten targets under `fuzz/corpus`. Of 36 JSON seeds, 16 begin with a byte of at least `0xf8`, which selects document generation. **Our prediction for `fuzz/corpus/json/gen06`** shows why a verifier needs the original bytes.

1. **Generate a value.** Of 204 bytes, the first eight determine the document. `0xfe` selects generation, `0x98` selects a quantity (152 mod 10 = 2) and `0x7c` selects five bytes (1 + 124 mod 8). The writer receives `05 07 43 4c 0a` as the integer 21,596,687,370. We expect the JSON string `"0x507434c0a"` (`json.tl:862–874,910–924,978–983,1026–1031,1398–1407,1435–1443`, `src-tl/node/rpc_json.tl:232–271`).
2. **Compare the effects.** The harness records the integer, calls `rj_qty` and parses its output in a child. Failure 21 flags the type or spelling. Either reader, `j_hex_u64` or `rq_qty`, can trigger failure 22. Capture which reader disagreed with the integer. Replaying the string alone skips the quantity writer and its comparison to that integer (`json.tl:5–28,876–887,1232–1258,1422–1449,1472–1483`).
3. **Challenge independence.** The writer and the check for minimal lowercase text share `hex_nib`. The pinned helper emits lowercase. If it switched to uppercase, both could agree on `"0x507434C0A"`. Both readers accept those digits. We propose comparing against the independently derived lowercase literal and requiring the uppercase control to fail (`json.tl:1099–1139`, `src-tl/node/rpc_json.tl:183–185,246–255,730–768,777–795`, `src-tl/node/hex.tl:5–16,124–129`, `src-tl/lib/json.tl:177–188,1543–1558`).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/src-tl/tests/fuzz/json.tl#L1232-L1258

## What does the runner reward?

**Inputs.** The same source list supplies three builds, one plain, one with counters and one with counters and memory checks. The JSON dictionary includes quantities and the generation marker. Appending strings and constants from source can fail silently. Record the dictionary actually loaded. The driver mixes byte and token mutations, loading seeds separately and generating eight random inputs if its initial queue stays empty (`src-tl/tests/fuzz/json.files:1–10`, `scripts/fuzz-build.sh:15–34`, `fuzz/dict-from-src.py:145–176,190–206`, `fuzz/dict/json.dict:19–24,45`, driver 114–127,418–422,448–465,483–491).

**Feedback.** Under `TL_COV` the compiler adds byte counters to function entries, conditional arms, loop bodies and exits. It skips `ct_` and `fz_` functions except `fz_one`. A new hit in the shared map can come from the generator or checker alone. Compare counts within one build. IDs follow code order and start over after 262,143 sites. We found no evidence this target reached the limit (`src-tl/tl0c/gen.tl:10341–10367,10534–10547,10636–10640,10683–10686,11733–11737`, `src-tl/tl0c/san.tl:43–46,136–198,298–306`).

**Retention.** The LibAFL 0.16.1 driver groups hit counts into ranges. A new maximum range for one counter can earn an input a place in the queue. Coverage, length and execution time inform which queued inputs get further mutations. Crashes and timeouts share a separate coverage filter. Two failures with identical counts can leave just one file, even with different property codes. One cause can yield several files. Corpus minimization skips crashes and timeouts and favors short inputs covering each counter and hit-count bucket. Keep confirmed regressions separately (`fuzz/libafl/Cargo.toml:15–17`, driver 275–283,390–427,576–636).

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/fuzz/libafl/src/main.rs#L390-L415

## What evidence survives?

**Reports and tests.** The authors report about a minute to find a planted abort in a C stand-in (`fuzz/libafl/README.md:31–33`, `fuzz/libafl/tests/fs_target.c:48–82`). On December 1, `a2dadf72` reported matching exit codes against main across each harness's corpus for plain and sanitizer builds. The corpus tree matches the study revision. The JSON harness changed at `3d4cf5c3` and the linked RPC source changed later. We found no matching LibAFL queue, crash archive, per-case verdicts or agent handoff in the pinned tree. The benefit of adding agents remains unmeasured.

https://github.com/tempoxyz/tempolang/commit/a2dadf72193d8b4e95ce89e4cd4cc0a4c54ec7ed

https://github.com/tempoxyz/tempolang/commit/3d4cf5c3f164b57d59c7d9d54773797bf7dfa7d2

**Replay changes conditions.** A persistent child can process up to 1,000 cases. `repro` starts fresh per file with a ten-second default timeout. Search defaults to one second. Replay counts signals and timeouts as failures but only prints ordinary exit codes. It can succeed after a raw JSON rejection that skipped the check (`src-tl/tests/fuzz/fz_rt.tl:63–93,362–400`, driver 128–140,174–185,677–738).

## Should the lead fund another round?

**Count completed checks.** In a separate test on `tests/gen0/fp.tl`, TempoLang reports 5,460 successful comparisons of final state in 30,000 trials. It filters operation pairs by declared storage accesses and requires both orders to succeed on a stub. The script flags a zero comparison count. By inspection, seeds 2 and 3 both initialize this generator to 3 (`docs/HILLCLIMB.md:1296–1308`, `tests/gen0/fz.tl:1–16,32–39,292–341`, `tests/gen0/fp.sh:46–61`).

**Reported agent work elsewhere.** In [Asymmetric Research's June account](2026-12-14-commonware.md#keep-exploration-cheap-and-reproduction-precise), agents proposed checks from specifications and Rust code. Engineers traced one reproducible discrepancy to an input outside the function's contract. They clarified the precondition for future tests.

**Megaswarm's recommendation.** Reserve replay and review time before [extending the search](../operation.md#choose-the-next-assignment-from-measurements).

- Add cores while new cases exercise distinct parts of an unresolved rule. Cap total time. Each client gets its own iteration budget, and one iteration can run many mutations (`fuzz/libafl/README.md:25–36`, driver 131–149,467–491,501–521).
- If only the queue grows, find the last completed check. Ask one investigator to show which quantities reached the writer. If most cases were rejected as raw text, check the actual seeds and generation mode. A reviewer can independently [challenge the comparison](../methods/adversarial-verification.md#would-the-protection-reject-the-wrong-behavior) on the fixed example. If both need the same missing document, assign its capture first.
- Give the verifier the bytes, generated document, build and harness revisions, arguments, timeout, relevant preceding cases and first differing values. Confirm the preconditions with the contract owner and require independent reproduction. Assign one repair owner per confirmed cause. After integration, require the same check to accept the original and reject the deliberately wrong control.

Stop when the rule is settled, one missing observation blocks every case or review capacity runs out.
