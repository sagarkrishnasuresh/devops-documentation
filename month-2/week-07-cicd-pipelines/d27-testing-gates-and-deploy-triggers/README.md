# d27 — Automated Testing Gates & Deployment Triggers

| | |
| --- | --- |
| Session | 27 of 48 |
| Month | Month 2 |
| Week | Week 7 — CI/CD Pipelines |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d26 Building a Pipeline with GitHub Actions](../d26-github-actions-pipeline/README.md) · [Next: d28 Pipeline-as-Code & Artifact Management](../d28-pipeline-as-code-and-artifacts/README.md)

## Purpose

A gate decides whether later steps run. A trigger decides why the workflow started. This hour adds a test job that a publish job needs, and a separate trigger for a deliberate release.

## Outcomes

- Split test and publish into jobs, with publish needing the test job.
- Show a failing test skipping publish.
- Trigger a deploy-shaped job only on a tag or a manual run.
- Explain an environment protection rule in one sentence.

## Study

### needs

`needs: test` on the publish job means a failed or skipped test job blocks publish. Steps inside one job also stop by default when a step fails. Both are gates. Use the job split when you want the rule visible in the graph.

### Triggers

`on.push.branches` is integration. `on.push.tags` or `workflow_dispatch` is the release decision. Putting deploy on every push is continuous deployment. This program's default is a manual or tag trigger for anything that would change a shared environment.

### Environments

A GitHub environment can require a reviewer before jobs that name it will run. That is the human gate in a delivery pipeline. The secret for that environment stays on the environment, not in the YAML.

### What the test must be

The test runs the program. A step that only prints 'tests passed' is not a gate. Use the test command from d26 and make publish depend on it.

## This hour

1. Add a publish job that echoes the image tag it would push, and set `needs: test`.
2. Break the test and show publish did not run.
3. Add `workflow_dispatch` and run it from the Actions tab on a green commit.
4. Write down the tag scheme you will use: the git short SHA.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `needs` change in the job graph?
2. Which trigger matches a deliberate release in this program?
3. Where does a deployment secret belong?
4. What makes a step a real test gate?

## Resources

- [Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
