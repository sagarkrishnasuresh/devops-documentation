# d12 — Pull Requests, Code Review & Branching Strategies

| | |
| --- | --- |
| Session | 12 of 48 |
| Month | Month 1 |
| Week | Week 3 — Git & GitHub |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d11 Remote Repositories & GitHub Basics](../d11-remotes-and-github/README.md) · [Next: d13 Bash Scripting: Variables, Loops & Conditionals](../../week-04-scripting-and-agile/d13-bash-variables-loops-conditionals/README.md)

## Purpose

A pull request is a review of a branch before it lands on the branch you deploy from. This hour opens one and names the branching rule this program will use.

## Outcomes

- Open a pull request from a feature branch into `main`.
- Read a diff the way a reviewer does: intent, then lines.
- Name one comment that asks for a change, and apply that change with a new commit.
- State the difference between merging and squashing for this program's lab repos.

## Study

### The request

A pull request compares a head branch to a base branch. The description says what changed and how to tell it works. The reviewer looks at the diff, not at a screenshot alone.

### Review

A useful comment points at a line and a consequence. 'Fix this' is not a review. For these labs, one reviewer pass is enough: a partner, or your own second pass the next morning.

### Strategies you will actually meet

Trunk-based work means short branches into `main`. Git Flow adds long-lived `develop` and release branches. This program uses short branches into `main`. You should be able to say why a second long-lived branch is extra machinery for a one-person lab.

### Merge commits and squash

A merge keeps the branch commits. A squash replaces them with one commit on `main`. Squash when the branch history is noise. Merge when the individual commits are already meaningful.

## This hour

1. Push a branch that fixes something small in the fundamentals repo and open a pull request.
2. Write the test plan in the pull request body as three checks.
3. Add one commit in response to a review comment, and show that the pull request picked it up.
4. Merge it and delete the branch on the remote.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is the base branch in the pull request you opened?
2. What belongs in the pull request body besides a restatement of the diff?
3. When is a squash the better merge button for a lab branch?
4. Why is Git Flow more structure than this program needs right now?

## Resources

- [GitHub pull requests](https://docs.github.com/en/pull-requests)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
