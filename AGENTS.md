# Megaswarm research rules

These rules apply immediately to new work, including delegated investigations, examples, comparisons, citations and synthesis. Leave existing material in place unless the user requests a retrospective review.

## Strict allowlist

Only study or accept material from the teams, projects and researchers explicitly named in **Projects and teams** in `research/README.md` at commit `d2c5066c92113ea8d1cfe2d634cf07d0265ae9da`. Check that exact revision before investigating a source.

```sh
git show d2c5066c92113ea8d1cfe2d634cf07d0265ae9da:research/README.md | sed -n '/^## Projects and teams$/,/^## Using the studies$/p'
```

The list ends before **Using the studies**. Only the user can expand it explicitly. Later credits, existing citations, links from an approved source and the contents of local research checkouts do not expand it.

## Require direct use

For every technique, require primary evidence that an allowlisted team **used it directly** to build, run, verify or improve a coding swarm. Identify the team, what its agents or operators did and the record that demonstrates it. Cite the relevant commit, campaign log, run artifact or first-hand engineering report. Limit the claim to the use shown.

- Restrict discovery to the allowlisted sources' own records. Do not search the open web for additional teams or examples.
- A proposal, available feature, dependency, endorsement or citation alone cannot establish use. An outsider using an allowlisted model, tool or repository does not qualify.
- Research-only evidence must come from an allowlisted frontier AI lab that ran the experiment itself. Label the experiment and its limits. University research or theory alone does not qualify.
- Apply both requirements before reusing an archived claim in new guidance. Label Megaswarm's inferences separately from observed practice.

If eligibility or direct use cannot be verified, omit the claim and leave the question open.
