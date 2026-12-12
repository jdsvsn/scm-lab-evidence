# Session 2 Reflection

**Name:** Jude Paru Laurence

## Q1. How do Issues and pull requests together support change control?

The issue records the reason for a change and the acceptance criteria before any work starts, like issue #1 describing why a traceability template was needed. The pull request carries the actual change from a branch, along with the review discussion and the automatic checks. Because PR #2 contained `Closes #1` and the commits said `refs #1`, anyone can follow the chain from the reason to the code to the merge commit 93fe45c. When the PR was merged, GitHub closed the issue automatically, so the record of what was requested and what was delivered stays linked.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

`branch-a` and `branch-b` were both created from the same commit (7380866), and both changed the same line of `session2/conflict-demo.md` in different ways, one to "staging" and one to "production". After `branch-a` was merged, Git could not decide which version of that line was correct, so it stopped and asked me to choose. A team can reduce conflicts by pulling often, keeping branches small and short-lived, merging `main` into their branch regularly, and agreeing who owns which files or decisions. Talking about a shared setting, like the deployment target, before two people both change it would have avoided this one completely.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review step, so mistakes or secrets could go straight into the version everyone depends on. The link between a change and its reason would be lost, because there would be no PR description with `Closes #1` and no place where the discussion happened. Automatic checks like the GitHub Skills bot or CI tests would also not run before the change reached `main`. Later, a maintainer would see only commits, with no record of who reviewed them or why they were accepted.
