# What should the next agent do after a product disagreement?

December 15, 2026 · SW-12 · Supports [“Would another critic help?”](../methods/generator-evaluator.md#would-another-critic-help).

**Our synthesis.** If the dispute concerns what users should be able to do, ask the owner to settle it before paying for another review. A ruling can turn a judgment into a repeatable check. When the choice depends on how several parts work together, reserve review time for the actual combination.

## Two reviewers agreed on the wrong behavior

Denis Stetskov reports shipping 17 pull requests with Claude Code. Two subagents reviewed changes in parallel for architecture and TypeScript conventions. The chat redesign took four rounds of code review. The reviewers caught a margin change that affected every mobile user. Both accepted one `readOnly` condition hiding Copy and reactions from signed-out readers.

Stetskov reviewed each diff himself. He told the agent to separate local copying from saving feedback. The same model implemented the split. Copy appeared for nonempty messages. Reactions required a saved message outside read-only mode. The browser agent's checklist included showing Copy and hiding reactions for signed-out readers.

Stetskov reports passing tests across the batch. He supplies the revised conditions and the checklist. We lack a release record or a browser trace for this change. The comparison of prompting methods comes from an earlier study.

Denis Stetskov, September 1, 2026, “Where the Bugs Actually Die”, “When Both Reviewers Are Wrong”, “The Browser Gets a Vote” and “The Stack Behind It”.

https://techtrenches.dev/p/shipping-ai-written-code

## Product reviewers kept finding mistakes after merge

At Atlassian a planner, coder and reviewer built a prototype. The team reports at least 100 review rejections and at least ten escalations to a human. Integrating real dependencies exposed incorrect assumptions in the mocks. The team kept changing the end-to-end tests alongside the code.

The engineers narrowed the work to one feature and prepared tickets for parallel work. Product reviewers still found incorrect behavior after merge, forcing repeated fixes. The team then discussed edge cases together, answered an interactive planner's questions and refined the Jira tickets that directed the coding agents.

A Bitbucket agent reviewed changes first. Human reviewers could question a separate assistant about large changes. People retained product and architecture decisions and approval of risky work.

Atlassian reports deploying the revised product to users in about five months. The account traces the change in how agents received assignments without publishing an individual corrected ticket. Its productivity comparison used another product built conventionally two years earlier.

Anand Shastri, August 26, 2026, chapters 1–2 on the prototype, 3 and 6 on assignments and review, 4–5 on delivery and authority.

https://www.atlassian.com/blog/jira/ai-built-prototype-to-production

## Which design won?

Flowtivity reports four working page designs scored by four agents playing different roles. Tide had the highest mean score at 7.58. Three judges ranked Thread first despite its lower mean of 7.25. A synthesis agent proposed a new version called Throughline combining Thread's ribbon with Tide's alternating backgrounds and components.

AJ Awan approved Throughline, settled wording about the length of the first consultation and tried the private prototype on desktop and phone. One agent implemented Throughline in Next.js for Home, Services and Contact. Awan reports all three went live September 25.

We added the interrupted and resumed concept runs. The reported 1,857,086 and 3,410,688 subagent tokens total **5,267,774** for building options, judging and synthesis. That excludes the coordinator and subsequent revisions. The single-agent production build used an already chosen design.

AJ Awan, September 25, 2026, updated October 30, “How did we choose a new design direction?”, “What did it take, stage by stage?” and “Where did the humans come in?”

https://flowtivity.ai/blog/rebuilt-design-system-claude-opus/

**Limits.** These are firsthand reports. We did not inspect private sessions or verify deployments. None measures user preference or compares the same assignment against one writer with the same budget.
