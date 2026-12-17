# Can another writer clear a quality finding?

December 17, 2026 · Supports [choosing the next assignment](../operation.md#choose-the-next-assignment-from-measurements).

**Our synthesis.** Give one reviewer the original cases before assigning a batch. A score can improve because a peer added unrelated code or worsen because a new check finally counted existing defects. Keep an agreed aggregate target as a team goal. Require a separate verdict for each individual repair the team claims.

## Which target did the writer inherit?

Nanocode directs agents to a generated file. The project imports correctness and style from Uphill's TigerStyle pack. That leaves out the pack's configuration rule against runtime dependencies. The Rust pack contributes a rule asking writers to justify new dependencies.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/uphill.yaml#L114-L119

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/rules.md#L83-L91

**What reaches the rules file?** We traced the Uphill CLI and engine at the revision Nanocode pins for its packs. We could not confirm the CLI version used by its agents. Uphill renders the selected metrics' descriptions with their targets. `uphill check` flags a stale rules file only if it can read it. A missing file escapes that comparison. Even current rules omit any metric without a description.

https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/crates/engine/src/rules.rs#L52-L99

At this revision see `crates/engine/src/config.rs:477–512`, `crates/cli/src/rules.rs:61–98`, `crates/cli/src/check.rs:127–152`, `packs/tigerstyle/uphill.yaml:49–51` and `packs/rust/uphill.yaml:121–125`.

**Two measures named `dependencies`.** The Rust pack counts distinct nonmember package IDs in a workspace build. Nanocode sets no target for that count. Its separate `size` category counts distinct package labels in the Nanocode CLI's dependency tree, including workspace packages. This metric lacks a description. Its saved baseline of 122 and target of 101 are absent from the rules. Before assigning removals, identify which build, which packages and which cost the lead wants reduced. A change confined to another workspace member may leave the CLI unchanged.

https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/packs/rust/metrics/Cargo.ts#L90-L105

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/.agents/uphill/metrics/size.py#L59-L67

See Uphill's `packs/rust/metrics/rust.ts:59–60,218–225` and Nanocode's `.agents/uphill/uphill.yaml:62–69`, `.agents/uphill/uphill.baseline.yaml:106–139` and `TIGER_STYLE.md:44–49`.

## Would a higher score demonstrate a repair?

Nanocode asks writers to pair assertions across a boundary. Its generated rules also ask for two assertions per function on average. The pack divides assertion calls by the number of named production functions in each measured file. It recognizes both Rust's `assert!` and `debug_assert!`.

**Uphill's test.** The fixture inserts two copies of the same TypeScript assertion in one function. It expects the metric to score 90 and `--require-targets` to succeed. With zero assertions it expects a score of zero and failure. The fixture tests counting. Two identical checks by the producer tell us nothing about what the consumer verifies. If separate agents own each side, ask the verifier to show which disagreement the new check catches.

https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/tests/packs/tigerstyle.test.ts#L311-L351

**Our calculation.** Suppose one file averages zero assertions per function and eight files average two each. The default for this metric selects the lowest of the nine. A peer adds a file averaging two. The selected value becomes the second lowest of ten, meeting the target of two without changing the first file. The engine sorts by value divided by target, then selects position `n − ceil(9n/10)` counting from zero. The compact list of missed targets uses the selected value. The original file still appears in the measurements.

**What else can disappear?** The pack skips untracked files. A parse error removes that file from the density calculation and fails `source-coverage`. That check has zero weight, so Uphill omits it from the ranked opportunities. Its failure still counts under `--require-targets`. Have one investigator account for missing files before retiring work on the strength of that improvement.

https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/packs/tigerstyle/metrics/tigerstyle.ts#L151-L170

https://github.com/wevm/uphill/blob/2ac5afb68086f0914aebdd49d352b7fcaad64dc0/crates/engine/src/score.rs#L493-L527

See `packs/tigerstyle/metrics/tigerstyle.ts:8–34,102–110`, `packs/tigerstyle/metrics/syntax.ts:82–89,310–325,349–363`, `packs/tigerstyle/uphill.yaml:8–25`, `crates/engine/src/config.rs:834–843`, `crates/engine/src/score.rs:205–214,407–444,584–586`, `crates/engine/tests/score.rs:235–265`, `crates/engine/src/report.rs:118–183` and `crates/cli/src/score.rs:318–328,382–398`.

**What blocks acceptance?** At this revision a target miss alone fails the scoring command only with `--require-targets`. Nanocode prescribes compact comparisons, separate review for changes to scoring and independent recounts of surprising gains. We found no evidence of mandatory density checks or automatic dispatch from the scores.

https://github.com/nanocodexyz/nanocode/blob/7cf552eee843cf9b06a1258b0f3ab511665b9c13/AGENTS.md#L22-L48

See also `AGENTS.md:3–5`, `TIGER_STYLE.md:7–12`, `.agents/uphill/rules.md:50–54` and `.agents/uphill/uphill.baseline.yaml:234–235`.

## Did the swarm introduce the regression?

**TempoLang's correction.** The team reports that counting additional build modes raised its duplicate count from 11 to 39. We checked the commit's changed paths. Only the scorecard script and two documents changed. The team reset the baseline. It reports that deliberately omitting one mode exposed 16 uncounted files. Treat the newly visible cases as leads. Remeasure the previous code with the same coverage before attributing a regression to any writer.

https://github.com/tempoxyz/tempolang/commit/0af1e5b43e228acc15178ea31442164a5ff16e52

**One project, different decisions.** The later node scorecard checks for missing inputs and rejects percentage thresholds. Replacing several checked copies with one helper can lower the fraction of lines checked. A separate meter over a broader source tree still enforces a minimum checked share. Ask which threshold applies to the combined change before sending a writer back to undo a simplification.

https://github.com/tempoxyz/tempolang/blob/2bf936ba925554f72f92a017c396aa3cfaeee8b7/docs/scorecard.txt#L1-L25

See `scripts/scorecard.sh:173–192,415–435`, `scripts/meter.sh:1–19,363–374` and `AGENTS.md:7–12`. We inspected source, fixtures and Git history. We ran no upstream workloads.
