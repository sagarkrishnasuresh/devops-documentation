# d26 — Building a Pipeline with GitHub Actions

| | |
| --- | --- |
| Session | 26 of 48 |
| Month | Month 2 |
| Week | Week 7 — CI/CD Pipelines |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d25 CI/CD Concepts: Build, Test, Deploy Automation](../d25-cicd-concepts/README.md) · [Next: d27 Automated Testing Gates & Deployment Triggers](../d27-testing-gates-and-deploy-triggers/README.md)

## Purpose

GitHub Actions runs a workflow file from the repository. This hour adds a workflow that checks out the code and runs a test on every push to `main`.

## Outcomes

- Add `.github/workflows/` and one workflow YAML file.
- Trigger it on push to `main` and on pull requests.
- Use `actions/checkout` and run a command on the runner.
- Read a failed log and point at the step that failed.

## Study

### Where it lives

The workflow is source. `.github/workflows/ci.yml` is committed. A pipeline that exists only in a website form is outside this program.

### Trigger and job

`on: [push, pull_request]` starts it. A job has `runs-on` and `steps`. The runner is a fresh VM. Nothing from your laptop is there unless the workflow checks it out or installs it.

### The first steps

`actions/checkout` clones the commit that triggered the run. The next step installs what the test needs and runs the test. Pin third-party actions to a major version you have read, or to a commit SHA when you are being strict.

### Proof

A green check on the commit is the outcome. Open the log once while it is green so a later red log is familiar. Re-run is not a fix. A fix is a new commit.

## This hour

1. Create a repository with one Python function and one test.
2. Add a workflow that installs the interpreter and runs the test on push.
3. Push a commit that fails the test, read the log, then push the fix.
4. Show the green run on the commit you would merge.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why is the workflow file in the repository?
2. What does the runner contain before the first step?
3. Which step fails when the test fails?
4. Why is re-running a red workflow not the same as fixing it?

## Resources

- [GitHub Actions](https://docs.github.com/en/actions)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
